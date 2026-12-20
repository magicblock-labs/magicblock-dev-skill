# Cranks (Hydra Scheduled Tasks)

Cranks let an Ephemeral Rollup (ER) execute recurring instructions without an application-operated
cron server or per-tick user signatures. On MagicBlock, use **Hydra cranks**
(`ephemeral_rollups_sdk::crank::hydra`, SDK `0.18.1+` on 0.18 or `0.20.1+` on 0.20; `0.20.0` fails to build `crank`). Legacy Magic Program cranks
(`ScheduleTask` / `CancelTask` / `crank_signer_pda`) are **deprecated**: do not use or recommend them
for new code (see [Deprecated: Legacy Magic Program cranks](#deprecated-legacy-magic-program-cranks)).

Product logic must still separate **crank created**, **iteration triggered**, and **desired state
reached / settled**.

## Contents

- [When to use](#when-to-use)
- [How Hydra cranks work](#how-hydra-cranks-work)
- [SDK setup and program IDs](#sdk-setup-and-program-ids)
- [Lifecycle](#lifecycle)
- [Creating and cancelling a crank](#creating-and-cancelling-a-crank)
- [Verifying the crank caller](#verifying-the-crank-caller)
- [Cranker operation and economics](#cranker-operation-and-economics)
- [Design for retries and failure](#design-for-retries-and-failure)
- [Validation checklist](#validation-checklist)
- [Deprecated: Legacy Magic Program cranks](#deprecated-legacy-magic-program-cranks)

## When to use

Use Hydra cranks for repeated ER-local work such as game ticks, auctions, queue processing, periodic
commits, or maintenance. Prefer a user transaction when work only needs to happen after an explicit
user action. Prefer an external service when the trigger depends on off-chain data or cross-system
orchestration the on-chain state cannot observe.

Cranks do not make a non-idempotent instruction safe, do not guarantee an exact wall-clock execution
time (schedules run by ER slots), and do not automatically settle changed state to Solana.

## How Hydra cranks work

Hydra (`magicblock-labs/hydra`, crate `hydra-api`) is MagicBlock's permissionless crank program. A
program creates a crank account storing a slot schedule and up to 16 scheduled instructions. When a
crank is due, a cranker submits a single transaction containing a top-level Hydra `Trigger`
instruction followed contiguously by the crank's scheduled instructions. `Trigger` byte-matches
those follow-up instructions against the template stored on the crank account, pays any tip, and
advances `next_exec_slot`. The scheduled instructions execute top-level, not through CPI.

## SDK setup and program IDs

Build Hydra crank CPIs and caller verification with the SDK's `crank` feature (`0.18.1+` on the
0.18 line or `0.20.1+` on the 0.20 line; `0.20.0`'s Rust `crank` build is broken and fixed in
`0.20.1`; the `crank` module does not exist without the feature) plus `hydra-api` for `ScheduledIx`, `SchedMeta`, and
rent-sizing helpers:

```toml
# Anchor 1.x
ephemeral-rollups-sdk = { version = "0.18.2", features = ["anchor", "crank"] }
hydra-api = "0.2"
# Anchor >=0.28,<1.0: use this line instead (0.18.x and earlier; 0.20 removed anchor-compat)
# ephemeral-rollups-sdk = { version = "0.18.2", features = ["anchor-compat", "crank"] }
```

Keep only the line that matches the program's existing Anchor version; enabling both `anchor` and
`anchor-compat` fails to compile. Native/Pinocchio programs get the same `crank::hydra` creation,
cancellation, PDA, and verification helpers from `ephemeral-rollups-pinocchio` (`0.18.1+` on 0.18 or `0.20.1+` on 0.20).

| Program | Address | Last deployed (verified 2026-11-13) |
|---|---|---|
| Ephemeral (crank lives as an ephemeral account on the ER) | `eHyd5BU8QffvHi4GnXwxrK4WpS7pM2x9UGKHBWii7mf` | 2026-08-26 (Mainnet and Devnet) |
| Base | `Hydra17i1feui9deaxu6d1TzSQMRNHeBRkDR1Awy7zea` | 2026-05-01 (Mainnet and Devnet) |

- **Base deployment caveat:** The base program has not been redeployed since 2026-05-01, so
  multi-instruction cranks (hydra #6) and the payer-bound crank PDA (#30) in `hydra-api` 0.2.x are
  not live on base. Do not use `crank::hydra::base` against the deployed base program until it is
  redeployed. Use `crank::hydra::ephemeral` for ER cranks.
- **Limits:** Up to 16 scheduled instructions per crank (`MAX_INSTRUCTIONS`) and 1,024 data bytes.
  `hydra-api` 0.2.2+ raised `MAX_ACCOUNTS` per scheduled instruction from 32 to 64 (hydra #37);
  verify against the deployed program before exceeding 32 accounts.

## Lifecycle

1. Initialize your program accounts on Solana and fund the delegated sponsor PDA with enough
   lamports to cover both its own rent-exempt minimum and the crank's ephemeral rent
   (`ephemeral_rent(crank_account_size(region_len_for(metas.len(), data.len())) as u32)`).
2. Delegate every writable account needed by the scheduled instructions (including the sponsor PDA)
   to the ER.
3. On the ER, derive the sponsor-bound crank PDA with `find_ephemeral_crank_pda(&sponsor.to_bytes(), &seed)`
   and call `ephemeral_rollups_sdk::crank::hydra::ephemeral::create` with `start_slot` based on the
   ER's `Clock::get()?.slot`, `interval_slots`, `remaining`, `authority`, and `scheduled`. Store the
   crank address on your program state.
4. Keep preflight on when submitting create/cancel transactions to the ER: on the ER,
   `skipPreflight: true` does not skip simulation, it only returns before execution and hides errors.
5. When due, MagicBlock's public cranker (or your own `hydra-cranker`) submits `[Trigger, ...scheduled]`.
   Each privileged handler authenticates the caller with `require_hydra_crank`.
6. Cancel early via `ephemeral_rollups_sdk::crank::hydra::ephemeral::cancel` (signed by `authority`)
   or let a finite `remaining` count reach 0, then commit/undelegate separately when state must settle
   to Solana. `remaining: 0` at creation means run forever, not zero runs.

Target accounts must remain delegated and writable on that ER for every iteration. Undelegating or
closing them while a crank is active causes predictable trigger failures; cancel first or make the
scheduled instruction handle terminal state safely.

## Creating and cancelling a crank

- **Derive sponsor-bound PDAs:** Always use `ephemeral_rollups_sdk::crank::hydra::find_ephemeral_crank_pda`
  (seeds `[b"crank", sponsor, seed]`, re-exported from `hydra_api::state::find_ephemeral_base_crank_pda`).
  Do not use the legacy unscoped `ix::find_crank_pda(seed)` helper for new cranks.
- **Set `start_slot` from the ER clock:** `start_slot` is an absolute slot, not a delay. Fetch
  `Clock::get()?.slot` on the ER (or `rollup_slot` from the ER RPC off-chain) and set e.g.
  `Clock::get()?.slot + args.interval_slots`. Passing `0` makes the crank immediately overdue (so
  iterations fire back-to-back or become eligible for stale cleanup).
- **Validate `remaining`:** Hydra converts `remaining: 0` on create to `REMAINING_INFINITE`
  (`u64::MAX`), so the crank runs forever. For a finite crank, require `iterations > 0` and an upper
  bound before passing it through.
- **Set `authority` explicitly:** Record a cancellation authority so you can cancel the crank with
  `crank::hydra::ephemeral::cancel` and control cleanup refunds.
- **No signers and no crank PDA in scheduled metas:** Hydra rejects any signer meta in a scheduled
  instruction (`HydraError::SignerInScheduledIx`). Do not list the crank PDA itself in a scheduled
  instruction's accounts: `Trigger` promotes the crank account to writable for the transaction,
  which breaks Hydra's byte-match. Pass `Instructions::id()` as a read-only account instead.
- **Do not expose open-ended scheduling:** Do not let an arbitrary caller schedule arbitrary program
  instructions. Construct the permitted `ScheduledIx` inside your program and validate its accounts.

```rust
use anchor_lang::solana_program::sysvar::SysvarId;
use ephemeral_rollups_sdk::crank::hydra::{
    ephemeral as hydra_cpi, find_ephemeral_crank_pda, CreateArgs,
};
use hydra_api::instruction::{SchedMeta, ScheduledIx};

let (expected_crank, _) = find_ephemeral_crank_pda(&sponsor.key().to_bytes(), &seed);
require_keys_eq!(crank.key(), Pubkey::new_from_array(expected_crank.to_bytes()));
// `remaining: 0` means infinite; bound finite cranks.
require!(
    iterations > 0 && iterations <= MAX_ITERATIONS,
    CrankError::InvalidIterations
);

hydra_cpi::create(
    &sponsor,
    &crank,
    &vault,
    &magic_program,
    &CreateArgs {
        seed,
        authority: payer.key().to_bytes(),
        start_slot: Clock::get()?.slot + interval_slots,
        interval_slots,
        remaining: iterations,
        priority_tip: 0,
        cu_limit: 0,
        scheduled: &[ScheduledIx {
            program_id: crate::ID.to_bytes(),
            metas: &[
                SchedMeta::writable(target.key().to_bytes()),
                SchedMeta::readonly(Instructions::id().to_bytes()),
            ],
            data: &ix_data,
        }],
    },
    &[&[SPONSOR_SEED, &[sponsor_bump]]],
)?;
```

## Verifying the crank caller

Hydra crank creation and triggering are permissionless: anyone can create a crank that calls your
instruction. Seeing "any Hydra `Trigger`" is **not** authorization.

In SDK `0.18.1+` on 0.18 or `0.20.1+` on 0.20 (and `ephemeral-rollups-pinocchio`, excluding `0.20.0`), authenticate privileged scheduled
handlers with `require_hydra_crank`:

```rust
use ephemeral_rollups_sdk::crank::hydra::require_hydra_crank;

pub fn increment(ctx: Context<Increment>) -> Result<()> {
    // `0` = 0-based index of this instruction in the crank's `scheduled` list.
    require_hydra_crank(
        &ctx.accounts.instructions_sysvar.to_account_info(),
        &ctx.accounts.counter.crank,
        0,
    )?;
    // ...
    Ok(())
}
```

What `require_hydra_crank(instructions_sysvar, expected_crank, position)` checks:

1. `instructions_sysvar` is the Solana instructions sysvar (`ProgramError::UnsupportedSysvar` otherwise).
2. The current instruction is top-level (`sol_get_stack_height == 1` on-chain), blocking CPI spoofing.
3. The instruction at `current_index - 1 - position` belongs to `hydra_api::base::ID` or
   `hydra_api::ephemeral::ID` with data starting with `ix::TRIGGER`.
4. That `Trigger`'s account 0 equals `expected_crank` (`ProgramError::IncorrectAuthority` otherwise).

Rules for safe verification:

- **Use fixed `position`, never scan backwards:** Because `Trigger` only byte-verifies the crank's
  contiguous scheduled tail, scanning back to the nearest `Trigger` lets an attacker append an
  unbound instruction after a legitimate crank run and pass the check. Pass your handler's exact
  0-based position in `scheduled`, and ensure `expected_crank` actually schedules more than
  `position` instructions.
- **Bind `expected_crank` to a crank your program controls:** Store the sponsor-bound crank address
  in program state at creation time, or re-derive it with `find_ephemeral_crank_pda` from a sponsor
  PDA your program signs for.
- **`hydra_crank_caller(instructions_sysvar, position)`** is the lower-level helper returning
  `Result<Option<Pubkey>, ProgramError>` when a handler accepts more than one known crank; compare
  the returned pubkey against your allowlisted crank(s) before proceeding.

## Cranker operation and economics

- **Live ERs (Devnet and Mainnet):** MagicBlock operates a public cranker that watches due ER cranks
  and submits `[Trigger, ...scheduled]` transactions.
- **Self-hosted cranker:** You can also run `hydra-cranker` (`@magicblock-labs/hydra-cranker-<platform>`,
  pass `--ephemeral` for ER cranks) if you want dedicated trigger infrastructure or custom tips.
- **Local stack (validator 2.0):** Run `mb-stack --cranker` with `MB_STACK_CRANKER_KEYPAIR` set to
  a keypair funded on the ER.
- **Incentives:** On base layer, each trigger pays the cranker 10,000 lamports plus `priority_tip`
  from the crank's balance. On the ER, the flat reward is `0`, so `priority_tip` is the only
  per-trigger tip if you use third-party crankers.

## Design for retries and failure

Scheduled instructions should be idempotent or monotonic. Good patterns include "advance to the next
unprocessed slot," "settle item if pending," or "return success if already complete." Fragile
patterns include "pay again whenever called" without an execution marker.

Define:

- how late execution may be before it is skipped or caught up;
- whether missed intervals are coalesced or replayed (note that Hydra advances `next_exec_slot` by
  `interval_slots` per trigger, so overdue cranks catch up slot-by-slot);
- the maximum iterations (`remaining`) and who renews or cancels them;
- what state records the last successful logical execution;
- behavior when accounts are missing, no longer delegated, underfunded, or locked;
- alerting and manual recovery after repeated failures;
- commit frequency and sponsorship cost if crank-driven mutations settle to base.

Do not assume exactly-once semantics. Application state must prevent duplicate economic effects.

## Validation checklist

Test:

- sponsor PDA funding on base, delegation, crank creation on the ER, and scheduled executions;
- direct call to the scheduled handler without a Hydra `Trigger` (must fail with `IncorrectAuthority`);
- CPI call to the scheduled handler (must fail with `IncorrectAuthority`);
- trigger before `start_slot` / before the next interval is due (must fail);
- instruction appended after the crank's scheduled run (must fail with `IncorrectAuthority`);
- trigger from a different crank PDA created by another payer (must fail with `IncorrectAuthority`);
- authorized cancel by `authority`, unauthorized cancel rejection, and absence of later mutations;
- duplicate execution / idempotency, finite iteration exhaustion (`remaining` reaching 0), and
  rejection of `iterations == 0` for a finite crank;
- account undelegation or closure while scheduled;
- commit/undelegation after the crank stops.

Working example: `magicblock-engine-examples/crank-counter/anchor`. It demonstrates sponsor rent
top-up, `hydra_cpi::create`, `require_hydra_crank`, and an in-process MagicSVM test suite
(`tests-magicsvm-rs/`) that loads `fixtures/hydra_ephemeral.so` and submits `[Trigger, increment]`
transactions (because MagicSVM `0.3.1` does not run Hydra cranks automatically yet; see
[local-development.md](local-development.md#magicsvm)).

## Deprecated: Legacy Magic Program cranks

**Do not use or recommend legacy Magic Program cranks for new code.** As of SDK `0.18.1`, the
entire Magic Program crank flow is deprecated in favor of Hydra:

- `MagicBlockInstruction::ScheduleTask` and `CancelTask` on the Magic program (`ScheduleCrankCpi`,
  `CancelCrankCpi`, `ScheduleTaskArgs`) are `#[deprecated]` in favor of
  `crank::hydra::ephemeral::{create, cancel}`.
- `crank_signer_pda(&authority)` (seeds `[b"crank-executor", authority]` under
  `CRANK_PROGRAM_ID` / `Crank11111111111111111111111111111111111111`) is deprecated in favor of
  `crank::hydra::require_hydra_crank` with the instructions sysvar.
- Do not add a direct `magicblock-magic-program-api = "0.10.1"` + `bincode` dependency for cranks.

**Migration steps (from Magic Program cranks to Hydra):**

1. Upgrade to `ephemeral-rollups-sdk = { version = "0.18.2", features = ["anchor", "crank"] }` (or
   `anchor-compat`) and add `hydra-api = "0.2"`.
2. Pre-fund a delegated sponsor PDA on base for the crank's ephemeral rent and replace
   `ScheduleCrankCpi` / `CancelCrankCpi` with `crank::hydra::ephemeral::{create, cancel}` using
   `find_ephemeral_crank_pda` and `start_slot: Clock::get()?.slot + interval_slots`.
3. Remove all signer metas (including `crank_signer_pda`) from scheduled inner instructions and add
   `Instructions::id()` as a read-only account.
4. Replace the `crank_signer: Signer<'info>` check with
   `require_hydra_crank(&ctx.accounts.instructions_sysvar.to_account_info(), &expected_crank, position)?`.

**Maintenance notes for untouched legacy deployments only:**

- The MagicBlock docs changelog sets **30 May 2027** as the end of support for Magic Program cranks
  ([docs commit `48800a5`](https://github.com/magicblock-labs/docs/commit/48800a5a94)). Migrate
  before then.
- Every public ER now runs validator 2.x (`getVersion` reports `core 2.1.2` on devnet and mainnet,
  including both TEE ERs, checked 2026-12-14). On validator 2.0 (verified on `v2.0.0`),
  `ExecuteCrank` and `crank_signer_pda` are removed. Legacy `ScheduleTask` is forwarded to an
  unscoped Hydra crank (`[b"crank", sha256(task_authority ‖ task_id.to_le_bytes())]`) with the ER
  validator as header authority, and any signer meta in the scheduled instruction fails with
  `MissingRequiredSignature`.
- Only a local validator `1.1.1` (`getVersion` reports `magicblock-core 1.1.1`) still runs existing
  `ScheduleTask` tasks under the built-in scheduler, where `task_id` is validator-global across
  programs and apply/cancel happen asynchronously. No public ER runs 1.x any more. MagicSVM `0.3.x`
  models this legacy `1.1.1` `ScheduleTask` behavior natively.
