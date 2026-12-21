# VRF (Verifiable Random Function)

VRF provides provably fair randomness for games, lotteries, and any application requiring verifiable randomness.

The request transaction and randomness callback are separate executions. A successful request means
the oracle accepted the work; the application outcome exists only after the authenticated callback
updates state.

## Contents

- [Dependencies](#dependencies)
- [Request randomness](#request-randomness)
- [Consume randomness callback](#consume-randomness-callback)
- [Two required macros](#two-required-macros)
- [Oracle queue constants](#oracle-queue-constants)
- [Request lifecycle and recovery](#request-lifecycle-and-recovery)
- [Non-Anchor programs](#non-anchor-pinocchio--native-programs)
- [Key points](#key-points)

## Dependencies

In SDK 0.17 and later (snapshot `0.18.2`, verified 2026-12-14), VRF is exposed through the
main SDK behind its `vrf` feature: `ephemeral_rollups_sdk::vrf` and
`anchor::{vrf, vrf_callback}` do not exist without it. Anchor programs do not need a direct
`ephemeral-vrf-sdk` dependency (the SDK re-exports `ephemeral-vrf-sdk` at the same version).

```toml
[dependencies]
ephemeral-rollups-sdk = { version = "0.18.2", features = ["anchor", "vrf"] }
```

Use the scoped API below: `ephemeral_rollups_sdk::vrf`,
`create_request_randomness_ix_const`, `#[vrf]`, and `#[vrf_callback]`.

VRF requires SDK `0.18.2+` on the 0.18 line or `0.20.1+` on the 0.20 line. On `0.18.0`, `0.18.1`,
and `0.20.0`, `#[vrf_callback]` derives the identity PDA at runtime inside its `address` constraint
(hundreds of thousands of CU), which exceeds the oracle's callback budget, so callbacks can fail
after the request fee is paid. `0.20.0` also fails to compile `#[vrf]` (`error[E0433]: cannot find
slot_hashes in sysvar`). Fixed in
[v0.18.2](https://github.com/magicblock-labs/ephemeral-rollups-sdk/releases/tag/v0.18.2) (#357) and
[v0.20.1](https://github.com/magicblock-labs/ephemeral-rollups-sdk/releases/tag/v0.20.1) (#358).
Pinocchio programs need `0.18.3+` / `0.20.2+`: earlier `RequestRandomnessCpi` signs for any
`vrf_program` (#372, #373; see [Pinocchio request handlers](#non-anchor-pinocchio--native-programs)).

**The request function names swapped in SDK 0.17.0.** In 0.16.x, `create_request_randomness_ix` was
the deprecated *legacy global-identity* request and `create_request_scoped_randomness_ix` was the
scoped one. In 0.17.x, `create_request_scoped_randomness_ix` is removed, `create_request_randomness_ix`
is the *scoped* regular-priority request, and the legacy global-identity request is
`create_request_legacy_randomness_ix` (deprecated). Code that called `create_request_randomness_ix`
on 0.16 compiles on 0.17 but switches to the scoped identity, so its callback must validate the scoped
identity (`#[vrf_callback]`). `create_request_high_priority_scoped_randomness_ix` is unchanged.
SDK `0.18.0` (PR #301) deprecates `create_request_randomness_ix` and
`create_request_high_priority_scoped_randomness_ix` in favour of `create_request_randomness_ix_const`
and `create_request_high_priority_scoped_randomness_ix_const`. These take the requester identity as a
compile-time constant, `vrf::consts::program_identity_pubkey(&crate::ID)`, instead of deriving it at
runtime. The old names still compile on 0.18 with a deprecation warning; on 0.17.x use them without
`_const`.

Reference example: `magicblock-engine-examples/rewards-delegated-vrf/anchor`
(`create_request_high_priority_scoped_randomness_ix` with `#[vrf_callback]`; on 0.18 use the
`_const` variant). Do not copy the VRF callback in `gachapon-example` or
`00-LEGACY_EXAMPLES/roll-dice`: both trust the hardcoded legacy global identity
`9irBy75QS2BN81FUgXuHcjqceJJRuc9oDkAe8TKVvvAw`, which examples PR #134 removed from
`rewards-delegated-vrf`. That check rejects every scoped `#[vrf]` fulfillment. PR #134 called it
exploitable; on the deployed VRF program (tested 2026-11-19) the known attack paths fail closed, but
the pattern is deprecated.

## Imports

```rust
use ephemeral_rollups_sdk::{
    anchor::{vrf, vrf_callback},
    vrf::{
        self,
        consts::program_identity_pubkey,
        instructions::{create_request_randomness_ix_const, RequestRandomnessParams},
        types::SerializableAccountMeta,
    },
};

// Requester identity PDA, derived at compile time (SDK 0.18+).
const PROGRAM_IDENTITY: Pubkey = program_identity_pubkey(&crate::ID);
```

## Request Randomness

```rust
// Longer than the oracle's normal fulfillment time. Unix time works on base and on an ER alike.
pub const REQUEST_TIMEOUT_SECS: i64 = 600;

pub fn roll_dice(ctx: Context<DoRollDiceCtx>, client_seed: u8) -> Result<()> {
    let now = Clock::get()?.unix_timestamp;
    let nonce = {
        let player = &mut ctx.accounts.player;
        // One live request per player blocks rerolls until its callback lands. A request with no
        // callback after the timeout (for example one the oracle purged) can be replaced; the
        // nonce check in the callback then rejects its late callback.
        if player.pending_nonce != 0 {
            require!(
                now >= player.pending_since.saturating_add(REQUEST_TIMEOUT_SECS),
                DiceError::RollPending
            );
        }
        player.next_nonce += 1;
        player.pending_nonce = player.next_nonce;
        player.pending_since = now;
        player.pending_nonce
    };
    // Callback args are appended after `randomness` and decoded in order: nonce (u64 LE), seed.
    let mut callback_args = nonce.to_le_bytes().to_vec();
    callback_args.push(client_seed);

    let params = RequestRandomnessParams {
        payer: ctx.accounts.payer.key(),
        oracle_queue: ctx.accounts.oracle_queue.key(),
        callback_program_id: ID,
        callback_discriminator: instruction::CallbackRollDice::DISCRIMINATOR.to_vec(),
        caller_seed: [client_seed; 32],
        // Accounts the callback needs
        accounts_metas: Some(vec![SerializableAccountMeta {
            pubkey: ctx.accounts.player.key(),
            is_signer: false,
            is_writable: true,
        }]),
        // Extra args forwarded to the callback
        callback_args: Some(callback_args),
        ..Default::default()
    };
    let ix = create_request_randomness_ix_const(params, PROGRAM_IDENTITY);

    ctx.accounts
        .invoke_signed_vrf(&ctx.accounts.payer.to_account_info(), &ix)?;
    Ok(())
}

#[vrf] // Injects VRF accounts + invoke_signed_vrf
#[derive(Accounts)]
pub struct DoRollDiceCtx<'info> {
    #[account(mut)]
    pub payer: Signer<'info>,
    #[account(mut, seeds = [PLAYER, payer.key().to_bytes().as_slice()], bump)]
    pub player: Account<'info, Player>,
    /// CHECK: Production oracle queues only (test queues are forgeable, see below)
    #[account(
        mut,
        constraint =
            oracle_queue.key() == vrf::consts::DEFAULT_QUEUE ||
            oracle_queue.key() == vrf::consts::DEFAULT_EPHEMERAL_QUEUE
    )]
    pub oracle_queue: UncheckedAccount<'info>,
}
```

## Consume Randomness Callback

```rust
pub fn callback_roll_dice(
    ctx: Context<CallbackRollDiceCtx>,
    randomness: [u8; 32],
    nonce: u64,      // matches the callback_args passed in the request
    client_seed: u8,
) -> Result<()> {
    let player = &mut ctx.accounts.player;
    // Reject unsolicited, duplicate, and superseded (timed-out) callbacks.
    require!(
        player.pending_nonce != 0 && nonce == player.pending_nonce,
        DiceError::NoPendingRoll
    );
    player.pending_nonce = 0;
    let rnd_u8 = vrf::rnd::random_u8_with_range(&randomness, 1, 6);
    player.last_result = rnd_u8;
    player.rollnum = player.rollnum.saturating_add(1);
    Ok(())
}

#[vrf_callback] // Injects the scoped VRF identity signer check
#[derive(Accounts)]
pub struct CallbackRollDiceCtx<'info> {
    #[account(mut)]
    pub player: Account<'info, Player>,
}
```

`Player` carries `next_nonce: u64`, `pending_nonce: u64` (0 means no live request), and
`pending_since: i64`; `DiceError` is the program's error enum. Without the pending request a user can
re-request (reroll) until they like the result. The nonce ties each callback to one request, and the
timeout lets only the player (the `payer` the `player` PDA is derived from) replace a request the
oracle never answered, so a purged request cannot block the player forever. Keep the callback
unable to fail for a valid request (no extra accounts the player controls, no checks the player can
trip): a failed callback can still expose the randomness on chain, and the timeout would then let the
player discard an outcome they saw. See
[Request lifecycle and recovery](#request-lifecycle-and-recovery).

## Two required macros

Both contexts require a macro:

- **`#[vrf]`** on the *request* context — injects the `program_identity`, `vrf_program`,
  `slot_hashes`, and `system_program` accounts plus the `invoke_signed_vrf` helper. Omit it and
  `invoke_signed_vrf` does not exist, so the program will not compile. `invoke_signed_vrf` CPIs to
  the instruction's `program_id`, which the SDK builders set to `VRF_PROGRAM_ID`. If you declare any
  of these fields yourself, the macro skips injecting it (for `vrf_program`, the typed
  `Program<VrfProgram>`), so keep your declaration typed and constrained.
- **`#[vrf_callback]`** on the *callback* context — injects a `vrf_program_identity: Signer` bound
  to this program's scoped identity PDA. Omit it and the struct still
  compiles, but the callback has no identity check and accepts spoofed randomness. Do not declare
  `vrf_program_identity` yourself: the macro then leaves your field untouched and adds no `Signer` or
  `address` constraint, so the callback is spoofable. If you must declare it, make it a `Signer` with
  `address` set to a `const` built as `Pubkey::new_from_array(scoped_vrf_identity_const(&crate::ID).0)`
  (the function returns `([u8; 32], u8)`; this is what the macro itself does).

## Oracle Queue Constants

The `oracle_queue` is a state account. Like every Solana account it lives on
Solana, but a delegated queue is directly writable only from inside an
ephemeral rollup, while a non-delegated queue is directly writable on the base
layer. Request randomness from the queue that matches where the transaction
runs — the base-layer queue from Solana, or the delegated queue from inside the
ephemeral rollup. Prefer the `ephemeral_rollups_sdk::vrf::consts` constants over
hardcoding addresses.

| Constant | Queue | Address |
|----------|-------|---------|
| `DEFAULT_QUEUE` | Base-layer queue | `Cuj97ggrhhidhbu39TijNVqE74xvKJ69gDervRUXAxGh` |
| `DEFAULT_EPHEMERAL_QUEUE` | Delegated queue (ephemeral rollup) | `5hBR571xnXppuCPveTrctfTU7tJLSN94nq7kv7FRK5Tc` |
| `DEFAULT_TEST_QUEUE` | Base-layer queue, localnet | `GKE6d7iv8kCBrsxr78W3xVdjGLLLJnxsGiuzrsZCGEvb` |
| `DEFAULT_EPHEMERAL_TEST_QUEUE` | Delegated queue, localnet | `Sc9MJUngNbQXSXGP3F67KvKwVnhaYn6kcioxXNVowYT` |

Queues by network:

| Network  | Base-layer queue    | Delegated queue (ephemeral rollup) |
| -------- | ------------------- | ---------------------------------- |
| Mainnet  | `DEFAULT_QUEUE`     | `DEFAULT_EPHEMERAL_QUEUE`           |
| Devnet   | `DEFAULT_QUEUE`     | `DEFAULT_EPHEMERAL_QUEUE`           |
| Localnet | `DEFAULT_TEST_QUEUE`| `DEFAULT_EPHEMERAL_TEST_QUEUE`      |

Mainnet and Devnet share the same default queue addresses — only the cluster
differs. Localnet uses dedicated test queues that the local validator clones
from Devnet.

Never accept the test queues in production code. The test oracle's private key is committed publicly
in `solana-vrf` (`program/tests/fixtures`), so anyone can fulfill test-queue requests themselves and
know each outcome before it lands. Accept `DEFAULT_TEST_QUEUE` / `DEFAULT_EPHEMERAL_TEST_QUEUE` only behind a
localnet/test feature or `cfg` (for example `#[cfg(feature = "localnet")]`) that release builds
leave off.

## Non-Anchor (Pinocchio / native) programs

VRF is also supported outside Anchor via the `ephemeral-rollups-pinocchio` crate
(`ephemeral_rollups_pinocchio::vrf` — `RequestRandomness` / `RequestRandomnessCpi`,
`scoped_vrf_identity_const`, `random_u8_with_range`). The flow is the same
(request → oracle callback), but the callback validates the VRF identity manually instead of
relying on the `#[vrf_callback]` macro. Compare against a `const`, and require the signer flag:
the address is public, so only its signer privilege proves the VRF program invoked the callback.

```rust
use ephemeral_rollups_pinocchio::vrf::scoped_vrf_identity_const;

const VRF_PROGRAM_IDENTITY: Address =
    Address::new_from_array(scoped_vrf_identity_const(&crate::ID).0);

if vrf_program_identity.address() != &VRF_PROGRAM_IDENTITY {
    return Err(ProgramError::InvalidSeeds);
}
if !vrf_program_identity.is_signer() {
    return Err(ProgramError::MissingRequiredSignature);
}
```

**Pinocchio request handlers: use SDK `0.18.3` / `0.20.2` or later, and check the queue.**
Through `0.18.2` / `0.20.1`, `RequestRandomnessCpi::invoke_signed` CPIs into whatever `vrf_program`
account the caller passed, signed with your program's identity PDA. An attacker can pass their own
program as `vrf_program`, receive the identity signature, and use it to request randomness for your
program with any callback discriminator, accounts, and args. `0.18.3` and `0.20.2` return
`IncorrectProgramId` unless `vrf_program` is `VRF_PROGRAM_ID` (#372, #373). On older versions,
require `vrf_program.address() == &VRF_PROGRAM_ID` yourself before invoking. On every version,
require that `oracle_queue` is an allowlisted production queue
(`DEFAULT_QUEUE` / `DEFAULT_EPHEMERAL_QUEUE`); the SDK does not check it. Anchor's `#[vrf]` is not affected (see
[Two required macros](#two-required-macros)).

The Pinocchio `roll-dice` examples in the engine examples repo show the callback checks, but their
request handlers lack the queue check and predate the SDK `vrf_program` check: do not copy them as-is.

## Request Lifecycle and Recovery

Program behaviour, verified 2026-11-13 against SolanaVrf v1.0 (`solana-vrf` commit `4c6c97d`, the
build deployed on Mainnet and Devnet; program ID, queues, and PDAs are unchanged). The lifecycle,
fees, and TTL were re-run on the deployed mainnet and devnet binaries on 2026-11-19:

- A request becomes purgeable 121–124 seconds after creation (the queue clock); the purge itself runs later. `QUEUE_TTL_SECONDS` is 120, but
  `created_at` is stored in 4-second units (a `u16`, which wraps about every 72.8 hours), so the cut-off
  depends on rounding. Expiry does not invalidate it: `ProvideRandomness` does not check request age, so
  the oracle can still fulfill it until the queue's oracle runs `PurgeExpiredRequests`, which it does
  on its own retry schedule rather than at a fixed time. A purged request's fee goes to the
  oracle; there is no refund. Fees
  are `VRF_LAMPORTS_COST` 500,000 lamports (regular) and `VRF_HIGH_PRIORITY_LAMPORTS_COST` 800,000
  (high priority); the delegated ephemeral queue is fee-exempt.
- A paused queue rejects new requests with `QueuePaused` (custom error `15`).
- For legacy global-identity requests only, the callback is rejected if any callback account is a
  program (executable, or owned by a BPF or native loader) unless it is on the allowlist: System,
  Token, Token-2022, Associated Token, Metaplex Token Metadata, MPL Core, Delegation, and Magic
  programs. Scoped requests (the default in SDK 0.17) skip this check and may pass other program
  accounts to the callback.

A "timed out" request is not final after about two minutes. If the application lets the user retry, record
the new request as current and have the callback reject any fulfillment for a superseded request (match
the request's identity, for example a stored request seed or pending-request ID), so a late callback
for the old request and the retry cannot both settle.

Persist enough state to correlate one request with one permitted callback. Use this state machine:

`idle → requested(request identity/nonce) → fulfilled` with an explicit timeout/retry or cancel path.

- Reject a second live request unless the product intentionally supports concurrency.
- Bind callback effects to the expected request/user/object, not only to a valid VRF signer.
- Make callback processing idempotent: a duplicate callback must not pay, mint, advance, or settle twice.
- Decide when a request is considered timed out and who may retry it.
- If retrying creates a new request, invalidate or distinguish the old request so late delivery cannot
  satisfy the new operation.
- Keep the callback's account list and compute small enough to execute reliably. Move unrelated work to
  a later user action or a deliberately designed Magic Action/commit path.
- Record request and fulfillment identifiers/timestamps needed for support and reconciliation.

A callback failure is not repaired merely because the request transaction succeeded. Monitor callback
transactions and expose a product state such as “randomness pending” rather than showing a final result.

Validate the request path, authenticated callback, spoofed callback, duplicate callback, two concurrent
requests, timeout, late callback after retry, callback program error, wrong queue/runtime, and recovery.

MagicSVM `0.3.0` covers the request and callback paths in process: its VRF program accepts requests on
the default and test queues, charges the base-queue fee, and fulfills each request in the slot after it
through `warp_to_slot`, with the VRF identity as account 0 and the legacy callback allow-list;
`set_vrf_randomness` pins the value. See [local-development.md](local-development.md#magicsvm) and the
`roll-dice` and `rewards-delegated-vrf` examples' `tests-magicsvm-rs/`. It doesn't model proofs, purging,
or the real oracle, so keep a Devnet check for those.

## Key Points

- VRF provides cryptographically verifiable randomness.
- The callback pattern ensures randomness is delivered asynchronously.
- Apply **both** `#[vrf]` (request) and `#[vrf_callback]` (callback) — see above.
- Use `DEFAULT_EPHEMERAL_QUEUE` when requesting from inside the ephemeral rollup (the queue is delegated to the ER).
- Use `DEFAULT_QUEUE` when requesting from the base layer (Solana).
- `caller_seed` adds client-side entropy; `callback_args` forwards extra data to the callback.
- Treat request acceptance and callback fulfillment as separate observable states.
- Bind one callback to one request and make its economic effects idempotent.
- Requests become purgeable 121–124 seconds after creation and are not refunded once purged, but can still be
  fulfilled until the purge runs; reject late callbacks for superseded requests. Legacy requests
  reject non-allowlisted program accounts in the callback list.

Docs: [Solana VRF](https://docs.magicblock.gg/pages/verifiable-randomness-functions-vrfs/introduction/solana-vrf)
(the older `why-verifiable-randomness-onchain` URL redirects there).
