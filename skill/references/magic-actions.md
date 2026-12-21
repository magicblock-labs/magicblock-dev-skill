# Magic Actions (Post-Commit Actions)

For instructions attached to base-layer delegation and run on the ER after cloning, see
[post-delegation actions](delegation-actions.md).

Magic Actions are base-layer instructions scheduled inside an ER transaction.
Within each attempted base-layer transaction, the commit and actions execute
atomically. If any BaseAction fails, however, the committor removes all BaseActions in that affected
`TransactionStrategy` and retries its remaining commit strategy. That removal does not include actions
in other transaction or finalize strategies. Magic Actions let an ER-side instruction trigger base-layer
work — updating a leaderboard, distributing rewards, transferring SPL
tokens — without a separate user transaction or external relayer.

The ER submission, commit sealing, and visible base-layer side-effect are different observation points.
Do not report the action complete from the ER signature alone.

## Contents

- [When to use](#when-to-use)
- [Action handler instruction](#action-handler-instruction-target-of-the-call)
- [Verify the caller in the handler](#verify-the-caller-in-the-action-handler)
- [Schedule a commit and action](#schedule-a-commit--action-from-the-er)
- [Multiple actions](#multiple-actions)
- [Commit-and-undelegate](#commit-and-undelegate-with-actions)
- [PDA-signed actions](#pda-signed-actions-escrow-authority)
- [Field reference](#callhandler-field-reference)
- [Common errors](#common-errors)
- [Failure, observation, and recovery](#failure-observation-and-recovery)
- [Implementation checklist](#implementation-checklist)

## When to use

- After committing ER state, request a follow-up base-layer instruction (e.g., update a global
  leaderboard once a player's score is committed), then observe whether it actually ran.
- Attempt commit + undelegate + side-effects in one base-layer transaction, with recovery if an action
  failure causes every BaseAction in that transaction strategy to be removed before commit retry.
- PDA-driven flows where a delegated account needs to dispatch base-layer
  side-effects without a user signature.

To commit state without a base-layer follow-up, use `MagicIntentBundleBuilder.commit(...)` without
actions. See [delegation.md](delegation.md).

## Imports

```rust
use ephemeral_rollups_sdk::anchor::{action, commit};
// FoldableIntentBuilder provides build_and_invoke / build_and_invoke_signed on the builders.
use ephemeral_rollups_sdk::ephem::{CallHandler, FoldableIntentBuilder, MagicIntentBundleBuilder};
use ephemeral_rollups_sdk::{ActionArgs, ShortAccountMeta};
```

## Action Handler Instruction (target of the call)

Mark the base-layer instruction that the action will invoke with the
`#[action]` attribute on its accounts context. This declares the instruction
as callable from a post-commit action. The delegation program's `CallHandlerV2`
passes the target instruction its accounts in this order: the scheduled
`ShortAccountMeta` accounts, then `source_program`, `escrow_auth`, and `escrow`.
The macro appends only `escrow_auth` and `escrow` when the context lacks them, so
declare `source_program` yourself as the field immediately before them; without it
every appended name binds one slot off. Do not add any of the three to the
`ShortAccountMeta` list.

```rust
pub fn update_leaderboard(ctx: Context<UpdateLeaderboard>) -> Result<()> {
    // The authenticated suffix must sit in the named slots, not be shifted out.
    require!(ctx.remaining_accounts.is_empty(), MyError::Unauthorized);
    let leaderboard = &mut ctx.accounts.leaderboard;
    let counter_info = &mut ctx.accounts.counter.to_account_info();
    let mut data: &[u8] = &counter_info.try_borrow_data()?;
    let counter = Counter::try_deserialize(&mut data)?;

    if counter.count > leaderboard.high_score {
        leaderboard.high_score = counter.count;
    }
    Ok(())
}

#[action]
#[derive(Accounts)]
pub struct UpdateLeaderboard<'info> {
    #[account(mut, seeds = [LEADERBOARD_SEED], bump)]
    pub leaderboard: Account<'info, Leaderboard>,
    /// CHECK: owner differs between delegated and undelegated states, so the
    /// seeds pin the canonical counter instead of an owner check.
    #[account(seeds = [COUNTER_SEED], bump)]
    pub counter: UncheckedAccount<'info>,
    /// CHECK: program that scheduled the action; `#[action]` does not add it.
    #[account(address = crate::ID @ MyError::Unauthorized)]
    pub source_program: UncheckedAccount<'info>,
    /// CHECK: this program's action-authority PDA. Only this program can sign for it
    /// on the ER, so this binding authenticates the scheduler.
    #[account(seeds = [ACTION_AUTHORITY_SEED], bump)]
    pub escrow_auth: UncheckedAccount<'info>,
    /// CHECK: signer proves the delegation program dispatched the call
    /// (explained in the next section). 255 is the `ActionArgs::new` default index.
    #[account(
        signer @ MyError::Unauthorized,
        address = ephemeral_rollups_sdk::pda::ephemeral_balance_pda_from_payer(
            &escrow_auth.key(),
            255,
        ) @ MyError::Unauthorized,
    )]
    pub escrow: UncheckedAccount<'info>,
}
```

Declare `escrow_auth` and `escrow` yourself with these constraints; if you leave them to `#[action]`
they are unchecked `UncheckedAccount`s. The leaderboard is shared state, so `escrow_auth` is bound to
the program's `ACTION_AUTHORITY_SEED` PDA and the scheduler signs with it
([Schedule a Commit + Action](#schedule-a-commit--action-from-the-er)). The next section explains why
the escrow pair alone is not enough.

## Verify the Caller in the Action Handler

### What `escrow` and `escrow_auth` are, and why they exist

An action is a delegation-program instruction the committor runs on the base layer
after a commit; the validator pays its transaction fee. The handler may still need
an on-chain payer for any **rent** the action creates (for example, initializing an
ATA). For that the delegation program uses an **ephemeral balance escrow**: a
SOL-holding PDA derived from
`[b"balance", escrow_auth, escrow_index]`, funded ahead of time. The `#[action]`
macro injects two accounts for it:

- `escrow_auth` — the authority that owns/funds that balance (the *payer
  identity*): the user's wallet for user-paid actions, a program PDA for
  program-paid actions.
- `escrow` — the SOL balance PDA itself. When the delegation program runs the
  action it **signs `escrow` via `invoke_signed`**, so the handler can spend it
  for rent.

That escrow signature is also the security anchor: only the delegation program can
sign for `escrow`, so its presence as a `signer` proves the delegation program
dispatched an action for `escrow_auth` somewhere up the call stack. It does not
prove the delegation program called your handler directly: signer privileges pass
through CPI, so a program that the delegation program invoked can forward the
`escrow` signer into your handler with accounts it chose.

### Why the check is required

A `#[action]` handler is an **ordinary base-layer instruction** — whatever work
it does (writing a PDA it owns, updating a leaderboard, minting, settling,
transferring tokens; no action type is special here). The attribute makes it
*callable from* a post-commit action; it
does not make it callable *only* that way. Anyone can invoke it directly with a
wallet. `seeds`, `owner`, and `#[account(address = crate::ID)]` constraints only
pin *which* accounts are passed — they never authenticate *who* called. Whatever
authority the handler wields (writing a PDA it owns, signing a transfer with a
program PDA), an unauthenticated caller wields too. A comment that says "only
reachable via the post-commit machinery" is wrong unless the context enforces it.

### The check

**Always**, on every `#[action]` context: require `escrow` as `signer` and pin it
to `ephemeral_balance_pda_from_payer(escrow_auth, 255)` (`ActionArgs::new`
defaults `escrow_index` to `255`). This proves only that escrow authority
`escrow_auth` authorized *some* post-commit action. It does not prove *your*
program scheduled it, or that the accounts came from the delegation program: the
validator only requires `escrow_authority` to sign the ER transaction, and the
`escrow` signer can be forwarded through an intermediary program (see above).
What that means for the handler:

- **Effects only your program should trigger** (anything under a program-owned PDA,
  shared state, payouts): bind `escrow_auth` to that program PDA, as shown below.
  Only your program can sign for its own PDA on the ER, so this is the check that
  authenticates the scheduler.
- **User-paid actions** (`escrow_auth` is the user's wallet): treat the call as
  authorized by that user and nothing more. Limit the handler to effects the user
  could perform directly, and bind the accounts it changes to `escrow_auth` (for
  example seeds that include `escrow_auth.key()`).
- **`source_program == crate::ID` and an empty `ctx.remaining_accounts`** are cheap
  defense in depth against misrouted or padded dispatches (DLP appends
  `source_program`/`escrow_auth`/`escrow` after the scheduler's accounts, and
  Anchor passes surplus accounts through as `remaining_accounts`). Neither
  authenticates the caller: an intermediary can pass your program's account as
  `source_program` and build an exact-length account list.

```rust
pub const ACTION_ESCROW_INDEX: u8 = 255; // ActionArgs::new default

pub fn update_leaderboard(ctx: Context<UpdateLeaderboard>) -> Result<()> {
    // The authenticated suffix must sit in the named slots, not be shifted out.
    require!(ctx.remaining_accounts.is_empty(), MyError::Unauthorized);
    // ... read the counter and update the leaderboard as above
    Ok(())
}

#[action]
#[derive(Accounts)]
pub struct UpdateLeaderboard<'info> {
    #[account(mut, seeds = [LEADERBOARD_SEED], bump)]
    pub leaderboard: Account<'info, Leaderboard>,
    /// CHECK: owner differs between delegated and undelegated states, so the
    /// seeds pin the canonical counter instead of an owner check.
    #[account(seeds = [COUNTER_SEED], bump)]
    pub counter: UncheckedAccount<'info>,

    /// CHECK: program that scheduled the action; must sit right before `escrow_auth`.
    #[account(address = crate::ID @ MyError::Unauthorized)]
    pub source_program: UncheckedAccount<'info>,

    /// CHECK: this program's action-authority PDA. Only this program can sign for it
    /// on the ER, so this binding authenticates the scheduler.
    #[account(seeds = [ACTION_AUTHORITY_SEED], bump)]
    pub escrow_auth: UncheckedAccount<'info>,
    /// CHECK: only the delegation program can sign for this PDA, so `signer`
    /// proves the call arrived through the real post-commit path.
    #[account(
        signer @ MyError::Unauthorized,
        address = ephemeral_rollups_sdk::pda::ephemeral_balance_pda_from_payer(
            &escrow_auth.key(),
            ACTION_ESCROW_INDEX,
        ) @ MyError::Unauthorized,
    )]
    pub escrow: UncheckedAccount<'info>,
}
```

The `seeds = [ACTION_AUTHORITY_SEED], bump` constraint on `escrow_auth` is the binding. Use a
dedicated PDA that your program signs for only in its own action-scheduling calls to the magic program.
Do not reuse a vault or other authority PDA that your program also passes as a signer into other
programs: the magic program accepts any escrow authority that signed the call, so a program that
receives that signer through CPI could schedule actions under it.

Only your program can sign for its own PDA on the ER, so this binding, with a PDA kept to that one
signing path, is what limits which program can schedule into the handler. For user-paid actions
`escrow_auth` is the user's wallet and there is no fixed PDA to bind against, so a
foreign program can drive the handler on that user's behalf: keep such handlers to
effects the user is allowed to cause, scoped to accounts bound to `escrow_auth`.

### Making the handler callable directly too

Putting the escrow checks in `#[account(...)]` constraints makes the instruction
**action-only** — a direct caller cannot satisfy the escrow signer. When the same
logic must also run outside a post-commit action (an admin settlement, or the
user acting for themselves), the default is **two thin instructions over one
shared function**: keep the `#[action]` entrypoint with its declarative escrow
checks, add a normal `Signer`-authorized entrypoint, and have both call the same
internal `fn`.

```rust
#[action]
#[derive(Accounts)]
pub struct DoWorkAction<'info> {
    #[account(mut)] pub state: Account<'info, State>,
    /// CHECK: program that scheduled the action.
    #[account(address = crate::ID @ MyError::Unauthorized)]
    pub source_program: UncheckedAccount<'info>,
    /// CHECK: the dedicated action-authority PDA this program schedules its actions with.
    #[account(seeds = [ACTION_AUTHORITY_SEED], bump)]
    pub escrow_auth: UncheckedAccount<'info>,
    /// CHECK: only the delegation program can sign for this PDA.
    #[account(
        signer @ MyError::Unauthorized,
        address = ephemeral_rollups_sdk::pda::ephemeral_balance_pda_from_payer(
            &escrow_auth.key(), ACTION_ESCROW_INDEX) @ MyError::Unauthorized,
    )]
    pub escrow: UncheckedAccount<'info>,
}

#[derive(Accounts)]
pub struct DoWorkDirect<'info> {
    // `authority` is whatever direct-caller policy your program defines — the
    // state's owner, an admin, an allowlisted key. `has_one` is one way to
    // express it; swap in your own check (e.g. `constraint = ...`).
    #[account(mut, has_one = authority)] pub state: Account<'info, State>,
    pub authority: Signer<'info>,
}

pub fn do_work_action(ctx: Context<DoWorkAction>) -> Result<()> {
    require!(ctx.remaining_accounts.is_empty(), MyError::Unauthorized);
    work(&mut ctx.accounts.state)
}
pub fn do_work_direct(ctx: Context<DoWorkDirect>) -> Result<()> { work(&mut ctx.accounts.state) }
fn work(state: &mut State) -> Result<()> { /* the real logic, once */ Ok(()) }
```

Each entrypoint carries exactly the authentication it needs, the action path keeps
its hard declarative constraints, and there are no positional/optional-account
pitfalls.

**Single entrypoint (only if you must).** Declare `escrow_auth`/`escrow` yourself as
`Option<...>` (the macro then leaves them alone) plus an optional `authority`. Declare
`source_program` as a plain `UncheckedAccount`, not `Option`: Anchor reads an optional
account whose key equals the program ID as `None`, and on the action path
`source_program` *is* your program ID. Move the checks into the handler body, and
require **exactly one** path —
`via_action ^ via_direct`, never `||`. Validate imperatively, not via
`#[account(signer, address = ...)]` (which would force the action-only path).
Injected and optional accounts are positional and the delegation program appends
`source_program`, `escrow_auth`, `escrow` last, so keep those three at the end in
that order and line the scheduled `CallHandler.accounts` up with the optional slots —
fiddly and version-sensitive, which is why two instructions is the default.


## Schedule a Commit + Action from the ER

Build a `CallHandler` describing the base-layer instruction, then attach it
to a `MagicIntentBundleBuilder` via `add_post_commit_actions`:

```rust
pub fn commit_and_update_leaderboard(
    ctx: Context<CommitAndUpdateLeaderboard>,
) -> Result<()> {
    let instruction_data =
        anchor_lang::InstructionData::data(&crate::instruction::UpdateLeaderboard {});
    let action_args = ActionArgs::new(instruction_data);
    let action_accounts = vec![
        ShortAccountMeta {
            pubkey: ctx.accounts.leaderboard.key().to_bytes().into(),
            is_writable: true,
        },
        ShortAccountMeta {
            pubkey: ctx.accounts.counter.key().to_bytes().into(),
            is_writable: false,
        },
    ];
    // The program PDA is the escrow authority, so the handler can tell this program
    // scheduled the action. The builder copies `is_signer` from the AccountInfo, so mark
    // the PDA as a signer and sign for it with its seeds below.
    let mut action_authority = ctx.accounts.action_authority.to_account_info();
    action_authority.is_signer = true;
    let action = CallHandler {
        destination_program: crate::ID,
        accounts: action_accounts,
        args: action_args,
        escrow_authority: action_authority,
        compute_units: 200_000,
    };
    let authority_seeds: &[&[u8]] = &[ACTION_AUTHORITY_SEED, &[ctx.bumps.action_authority]];

    MagicIntentBundleBuilder::new(
        ctx.accounts.payer.to_account_info(),
        ctx.accounts.magic_context.to_account_info(),
        ctx.accounts.magic_program.to_account_info(),
    )
    .commit(&[ctx.accounts.counter.to_account_info()])
    .add_post_commit_actions([action])
    .build_and_invoke_signed(&[authority_seeds])?;
    Ok(())
}

#[commit]
#[derive(Accounts)]
pub struct CommitAndUpdateLeaderboard<'info> {
    // Only the configured admin may commit the shared counter; otherwise anyone could
    // spend its sponsored commits. Use `has_one = authority` for per-user accounts.
    #[account(mut, address = ADMIN @ MyError::Unauthorized)]
    pub payer: Signer<'info>,

    #[account(mut, seeds = [COUNTER_SEED], bump)]
    pub counter: Account<'info, Counter>,

    /// CHECK: Leaderboard PDA — writable flag is set inside the action accounts list.
    #[account(seeds = [LEADERBOARD_SEED], bump)]
    pub leaderboard: UncheckedAccount<'info>,

    /// CHECK: program PDA used as the action's escrow authority; signed with its seeds.
    #[account(seeds = [ACTION_AUTHORITY_SEED], bump)]
    pub action_authority: UncheckedAccount<'info>,

    /// CHECK: Destination program for the scheduled base-layer action.
    #[account(address = crate::ID)]
    pub program_id: UncheckedAccount<'info>,
}
```

The destination program must be present in the outer commit context so the ER transaction can supply
it while scheduling the action, even though it is not one of the target instruction's data accounts.

`ACTION_AUTHORITY_SEED` is any fixed seed of your program (for example `b"action-authority"`). The
admin restriction on `payer` limits who can spend sponsored commits; it does not authenticate the
base-layer handler, which anyone can call directly. The PDA escrow authority is what does. If the
handler spends escrow lamports (for rent), fund `ephemeral_balance_pda_from_payer(action_authority, 255)`
on base first.

## Multiple Actions

`add_post_commit_actions` takes an `IntoIterator` — pass a slice or array
literal. Actions execute sequentially in the order passed.

```rust
MagicIntentBundleBuilder::new(
    ctx.accounts.payer.to_account_info(),
    ctx.accounts.magic_context.to_account_info(),
    ctx.accounts.magic_program.to_account_info(),
)
.commit(&[
    ctx.accounts.counter.to_account_info(),
    // ... additional committed accounts
])
.add_post_commit_actions([action_1, action_2, action_3])
// `_signed` because the actions use the action-authority PDA as escrow authority.
.build_and_invoke_signed(&[authority_seeds])?;
```

## Commit-and-Undelegate with Actions

Actions can be chained onto undelegation as well. Each base-layer attempt applies the counter commit,
undelegation, and actions atomically, but one action failure can cause all BaseActions in the affected
transaction strategy to be removed before the committor retries its remaining commit strategy.

```rust
MagicIntentBundleBuilder::new(
    ctx.accounts.payer.to_account_info(),
    ctx.accounts.magic_context.to_account_info(),
    ctx.accounts.magic_program.to_account_info(),
)
.commit_and_undelegate(&[ctx.accounts.counter.to_account_info()])
.add_post_commit_actions([action])
.build_and_invoke_signed(&[authority_seeds])?; // action-authority PDA, as above
```

Post-commit actions run **before** the undelegation in the base-layer transaction (validator
`v2.1.3` committor task builder), so the account is still owned by the Delegation Program when they
execute. A payout or other action that needs the account's original owner restored must use
`add_post_undelegate_actions` on the commit-and-undelegate builder instead (SDK `0.18.2` and
`0.20.1`), and the product must still verify its base-layer effect independently:

```rust
// payout_action.escrow_authority is the program's action-authority PDA with
// is_signer = true, as in "Schedule a Commit + Action"; the payout handler binds
// escrow_auth to that PDA.
.commit_and_undelegate(&[ctx.accounts.counter.to_account_info()])
.add_post_undelegate_actions([payout_action])
.build_and_invoke_signed(&[authority_seeds])?;
```

## PDA-Signed Actions (escrow authority)

When the action's `escrow_authority` is a PDA (not a user wallet), use
`build_and_invoke_signed` and pass the PDA's seeds. This pattern is common
when the ER-side caller is itself a PDA dispatching base-layer side-effects
on behalf of users. As with any intent bundle, the **payer** and the
**committed accounts** are independent — they may be the same PDA (as in
the example below, where the reward distributor pays for and commits its
own state) or different accounts entirely. The payer PDA and the action's escrow authority
are separate signers: keep the escrow authority the dedicated action-authority PDA (see
[Verify the Caller](#verify-the-caller-in-the-action-handler)) and pass both seed groups.

```rust
let payer_seeds: &[&[u8]] = &[REWARD_LIST_SEED, distributor_key.as_ref(), &[bump]];
let authority_seeds: &[&[u8]] = &[ACTION_AUTHORITY_SEED, &[action_authority_bump]];
// `action` was built with escrow_authority = the action-authority PDA, is_signer = true.

MagicIntentBundleBuilder::new(
    reward_list.to_account_info(),                       // payer (PDA)
    magic_context.to_account_info(),
    magic_program.to_account_info(),
)
.magic_fee_vault(magic_fee_vault.to_account_info())      // see fees-and-commit-economics.md
.commit(&[reward_list.to_account_info()])                // committed account(s) — can differ from payer
.add_post_commit_actions([action])
.build_and_invoke_signed(&[payer_seeds, authority_seeds])?;
```

## CallHandler Field Reference

| Field | Type | Description |
|---|---|---|
| `destination_program` | `Pubkey` | Program ID that will execute the action on base layer. Almost always your own `crate::ID`. |
| `accounts` | `Vec<ShortAccountMeta>` | Accounts the action needs. Set `is_writable: true` for any account the action mutates. |
| `args` | `ActionArgs` | Encoded instruction data — typically `ActionArgs::new(anchor_lang::InstructionData::data(&...))`. |
| `escrow_authority` | `AccountInfo` | Signer that pays transaction fees for the action from an escrow PDA. Use the user's wallet for user-paid flows; use a PDA + `build_and_invoke_signed` for program-paid flows. |
| `compute_units` | `u32` | Base-layer compute budget for this action. `200_000` is a reasonable default; increase for heavy actions. |

## Common errors

### `#[action]` is required on the target instruction's accounts context

Without `#[action]`, the SDK cannot dispatch into the instruction from a post-commit action.

### An `#[action]` handler must authenticate its caller

The attribute only makes the instruction dispatchable from a post-commit action;
it does not restrict who may call it. Require the injected `escrow` account as
`signer` and pin it to `ephemeral_balance_pda_from_payer(escrow_auth, 255)`, and
for any effect only your program should trigger, bind `escrow_auth` to your
program PDA. The escrow signer alone proves only that `escrow_auth` authorized some
action, and it can be forwarded through CPI; a user-paid handler acts with that
user's authority and no more. Constraining `source_program` to `crate::ID` and
requiring empty `ctx.remaining_accounts` are defense in depth, not authentication.
Address/seed/`owner` constraints do not authenticate the caller — anyone can
supply matching accounts in a direct base-layer transaction. See
[Verify the caller in the handler](#verify-the-caller-in-the-action-handler).

### `is_writable` must match the action's actual writes

`ShortAccountMeta { is_writable: true }` for any account the action mutates,
even if the same account also appears in the outer `#[commit]` context with a
different mutability. The two contexts are independent — the action accounts
list is what the base-layer transaction sees.

### Use `[action]` (slice/array) not `vec![action]`

`add_post_commit_actions` takes `IntoIterator<Item = CallHandler>`. Array
literals are the cleaner form: `.add_post_commit_actions([action])`.

### PDA escrow authority needs `build_and_invoke_signed`

If `escrow_authority` is a PDA, the outer call must provide PDA seeds via
`build_and_invoke_signed(payer_seeds)`. Calling `build_and_invoke()` (without
`_signed`) fails on the ER when the action is scheduled (`MissingRequiredSignature`), so
nothing is committed or executed. When the
PDA is not also the builder's payer, set `is_signer = true` on its `AccountInfo`
before passing it: the builder copies the flag into the instruction, and the magic
program rejects an escrow authority that did not sign.

### Compute units are per-action, not per-bundle

Each action gets its own compute budget. If you chain three actions at
200,000 CU each, the declared total is 600,000. Increase the budget if any individual
action does heavy work.

### Action callbacks need a delegated payer and the fee vault

On validator `1.1.1`, `AddActionCallback` expects the payer at account index `0`, the magic context at
`1`, and the validator-scoped `magic_fee_vault` at `2`. The payer must sign and be delegated, and the
vault must be writable and delegated. Otherwise the instruction fails with `MissingRequiredSignature`,
`MissingAccount`, or `IllegalOwner`. Each attachment charges the flat callback fee described in
[fees-and-commit-economics.md](fees-and-commit-economics.md#4-magic-action-and-callback-charges).

`AddActionCallback` attaches to the **latest** intent scheduled in the current transaction; it takes
only an action index, not an intent ID. If a program schedules intents A and B and then attaches A's
callback, the callback lands on B's action at that index. Attach each intent's callbacks immediately
after scheduling it and before scheduling the next one. The validator also rejects the attachment
unless the payer matches that intent's payer, the CPI caller is the action's source program, the
intent was scheduled with `ScheduleIntentBundle` in the same slot and blockhash, and the action has
no callback yet (`InvalidAccountData` / `InvalidInstructionData`).

The callback is an ordinary instruction in your program, so authenticate it. The validator executes
it through the callback executor program (`CALLBACK_PROGRAM_ID`,
`CaLLback11111111111111111111111111111111111`), which signs as `CALLBACK_SIGNER`: the PDA of
`[b"callback-executor"]` under `CALLBACK_PROGRAM_ID`, exported as
`magicblock_magic_program_api::pda::CALLBACK_SIGNER` (crate `magicblock-magic-program-api` `0.10.1`
and `2.0.0`; `ephemeral_rollups_sdk` `0.18.2` / `0.20.1` do not re-export it). Include
`CALLBACK_SIGNER` in the callback's account list, and in the receiving instruction require that
account as a signer **and** pin its address, as eSPL's `ExecuteTransferCallback` does. That is not
enough on its own: `CALLBACK_SIGNER` is shared by every program's callbacks, and the program receiving
one can forward the signer into yours through CPI. The validator sends `ExecuteCallback` as a top-level
instruction that invokes the destination directly, so also require direct dispatch with
`get_stack_height() == TRANSACTION_LEVEL_STACK_HEIGHT + 1` (both from
`solana_program::instruction`, `anchor_lang::solana_program::instruction` in Anchor); a forwarded
call runs at least one level deeper. Then correlate
the response with a pending operation your program recorded when it scheduled the action (an
operation ID or receipt PDA carried in the payload and checked against stored state), and reject
callbacks for unknown or already-settled operations.

## Failure, Observation, and Recovery

Magic Actions express a commit-plus-action intent. In any one base-layer attempt, the actions run after
the commit and an action failure reverts that transaction. The committor may then remove every
BaseAction in the affected `TransactionStrategy` and retry that strategy's remaining commit work.
Other transaction/finalize strategies are separate. A successful ER scheduling transaction—or a later
successful commit—is not proof that any originally scheduled action ran.

- Define success as the committed account state plus every required base-layer action effect, and model
  commit-without-actions as a distinct recovery state.
- Record/correlate the ER signature, commitment signature or base transaction, committed accounts, and
  action target. Base settlement transactions are v1 transactions, and validator 2.0 changes how the
  commitment is reported; see the `GetCommitmentSignature` notes in
  [delegation.md](delegation.md#implementation-checklist).
- Make the target instruction idempotent or guarded by a durable operation ID. A recovery attempt must
  not distribute a reward or apply a settlement twice.
- Validate insufficient escrow funding, wrong account metas, missing signer seeds, compute exhaustion,
  target-program error, and one failing action in a multi-action bundle.
- Do not implement an independent client retry that executes only the base action unless the product has
  a reconciliation protocol proving whether the original bundle applied.
- Expose “settling” separately from “settled” in user-facing state, with timeout/alerting and a manual
  reconciliation owner.
- Reconcile every originally scheduled action, including actions whose attempted execution was reverted
  and then removed only because another BaseAction in the same transaction strategy failed.
- Verify both per-attempt rollback and whole-strategy BaseAction removal in the target environment
  whenever an action affects money or irreversible entitlements.

Keep multiple actions only when they share one intended business outcome. Independent side-effects are
easier to observe and recover when modeled as separate operations.

## Implementation checklist

### Required

- Use Magic Actions for commit-linked base-layer follow-ups whose delivery is observed and reconciled
- Keep `escrow_authority` consistent — user wallet for user-paid, PDA for program-paid
- Pair `add_post_commit_actions` with `commit_and_undelegate` when the
  follow-up should run as part of the release path; post-commit actions still run
  before the undelegation, so use `add_post_undelegate_actions` when the action
  needs the account's original owner restored, and verify its effect independently
- On every `#[action]` context, declare `source_program` before the injected
  `escrow_auth`/`escrow` (or every name binds one slot off), require the `escrow`
  signer, and bind `escrow_auth` to your program PDA for effects only your program
  should trigger
- Require the `CALLBACK_SIGNER` signer, direct dispatch
  (`get_stack_height() == TRANSACTION_LEVEL_STACK_HEIGHT + 1`), and a matching pending operation in
  every action-callback instruction
- Set realistic `compute_units` — match the action's actual work
- Observe the base-layer effect before marking the product operation settled
- Give economic actions a durable idempotency key and reconciliation path

### Avoid

- Using Magic Actions for ER-only state changes; `MagicIntentBundleBuilder.commit(...)` is sufficient
- Omitting `#[action]` from the target instruction's accounts context
- Reusing `is_writable` assumptions between the outer `#[commit]` context and the action account list;
  they describe different transactions
- Calling `build_and_invoke()` when the escrow authority is a PDA
- Authenticating an `#[action]` handler with only seed/`owner`/`address = crate::ID` constraints instead of the injected `escrow` signer — the instruction is directly callable on the base layer and can be driven by anyone
- Treating the `escrow` signer, `source_program`, or an exact account count as proof that your program scheduled the action — any ER program can schedule a user-paid action, and the `escrow` signer can be forwarded through CPI; only an `escrow_auth` bound to your program PDA proves your program scheduled it
