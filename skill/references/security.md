# MagicBlock Security Boundaries

Use this guide for security reviews, architecture decisions, and implementation work involving one or
more MagicBlock products. Pair it with the relevant product guide and with a general Solana security
review. This file covers only MagicBlock-specific boundaries.

## Review output

Write every finding or recommendation in this shape, one row or block per finding:

| Field | What to write |
| --- | --- |
| Runtime | base, public ER, or PER |
| Product and state | the product and lifecycle state (for example, "VRF, callback pending") |
| Label | exactly one of: protocol guarantee, integration validation, application policy, general Solana practice (see [Source standard](#source-standard)) |
| Source | the pinned source or documentation page; if none exists, write "inference" or "application policy" |
| Consequence | what goes wrong if the check is missing |
| Test | the test that demonstrates the expected behavior |

Label each finding in the output itself; do not only classify it while reasoning.

## Source standard

Classify every security statement before presenting it:

1. **Protocol guarantee** — enforced by current on-chain code or explicitly documented behavior.
2. **Integration validation** — a check the application must perform to use that guarantee safely.
3. **Application policy** — a product-specific limit, recovery rule, or risk decision.
4. **General Solana practice** — signer, owner, PDA, token-authority, arithmetic, and account-validation
   rules that apply whether MagicBlock is used or not.

Use pinned official program source first, then the matching SDK source, official documentation, and
published audits. Label inferences and application policies explicitly. Do not turn generic defensive
advice into a claimed MagicBlock protocol invariant.

## Delegation is not a new authorization boundary

During delegation, the base-layer account is locked under the Delegation Program while its ER clone
retains the original program owner. Code executing on the ER therefore uses the same application-level
ownership, signer, authority, PDA, and account constraints as the program uses on Solana.

- Use base owner, router `getDelegationStatus`, and ER owner as routing and lifecycle evidence.
- Do not authorize an application action merely because an account is delegated.
- Do not add a special ER ownership rule when the program's ordinary ownership validation already
  applies.
- Distinguish current ER state from state already committed to base. Require base-layer settlement only
  when the product outcome depends on base-layer visibility or composability.

Sources: [transaction lifecycle](https://github.com/magicblock-labs/docs/blob/f1d1e0cc60b825e332ed4e897b7dffe3d811828b/pages/ephemeral-rollups-ers/introduction/transactions.mdx),
[SDK delegation resolver](https://github.com/magicblock-labs/ephemeral-rollups-sdk/blob/32c7f748e06387d422756bc2f6b874f0a0d165a6/rust/resolver/src/account.rs), and
[ER architecture](https://docs.magicblock.gg/pages/ephemeral-rollups-ers/introduction/ephemeral-rollup).

## Magic Action attempts are atomic, but retries may omit a strategy's actions

Within one attempted base-layer transaction, post-commit actions execute after the commit and an action
failure reverts that transaction. The committor can then remove all BaseActions in the affected
`TransactionStrategy` and retry that strategy's remaining commit work. Actions in other transaction or
finalize strategies are outside that removal scope. A later successful commit therefore does not prove
that any originally scheduled action in the affected strategy ran.

- Validate action discriminators, ordered account metas, writable flags, signer derivations, escrow
  funding, and per-action compute budgets.
- Treat the ER scheduling signature as intent acceptance, not proof that the base-layer transaction is
  already visible.
- Observe the base transaction and every originally scheduled effect before marking the product
  operation settled; reconcile even an action whose attempted execution was reverted before the whole
  strategy's BaseActions were removed, and treat commit-without-actions as a recoverable product state.
- Never retry the base action independently unless reconciliation proves the original action effect did
  not apply. Use a durable operation identity for economic effects.

Source: [Magic Actions troubleshooting and atomicity](https://docs.magicblock.gg/pages/ephemeral-rollups-ers/magic-actions/troubleshooting).

## Post-commit action handlers must authenticate the caller

*Integration validation.* A `#[action]` handler is a normal base-layer
instruction; the attribute makes it dispatchable from a post-commit action, not
exclusively so. Anyone can invoke it directly with a wallet. Address/seed/`owner`
constraints (including `address = crate::ID` on a `source_program`) only pin the
accounts passed — they do not prove who called it.

- Require the injected `escrow` account as `signer` and pin it to
  `ephemeral_balance_pda_from_payer(escrow_auth, 255)` (the `ActionArgs::new`
  default index). Only the delegation program can sign for that PDA, so this
  proves the call came through the real post-commit path.
- When the handler signs with a program-owned PDA to move the program's assets,
  additionally bind `escrow_auth` to that PDA — otherwise a foreign program can
  schedule an action into your handler with its own escrow authority.
- Apply to every handler that mutates authoritative state or moves value —
  leaderboard writes, status flags, mints, settlements, token/NFT transfers
  alike. No action type is exempt.

Failure mode to avoid: a post-commit handler that authenticates with only
`source_program == crate::ID` and account seed/`owner` constraints — never the
escrow signer — can be invoked directly by any wallet, which then wields whatever
authority the handler carries (writing the program's state, or signing with a
program PDA to move its assets).

Source: [Magic Actions — action handler instruction](https://docs.magicblock.gg/pages/ephemeral-rollups-ers/magic-actions/implementation).

## Undelegation callbacks must verify the canonical buffer

*Integration validation.* The undelegation callback recreates a program account from the buffer's
bytes, and it is an ordinary instruction that anyone can call. A buffer signature and Delegation
Program ownership do not prove that the Delegation Program started the undelegation; the buffer's
address does.

- Use `ephemeral-rollups-sdk` or `ephemeral-rollups-pinocchio` `0.16.2` or later. Their undelegation
  helpers, and the callback that `#[ephemeral]` generates, check the canonical buffer address.
- In a custom callback, require all three: the buffer is a signer, it is owned by the Delegation
  Program, and its address is the PDA of `["undelegate-buffer", delegated_account]` under the
  Delegation Program (`undelegate_buffer_pda_from_delegated_account`).
- Check the SDK code that is actually compiled: the lockfile version, `vendor/` copies, path or git
  dependencies, and `[patch]` entries. A version bump does not update a vendored copy.
- Redeploy after upgrading. A dependency change does not fix the program that is already live.
- Test the callback with a direct call whose buffer signs and is owned by the Delegation Program but sits
  at another address, with every other input valid. It must fail on the address check (`InvalidSeeds`
  in the SDK helpers) and create no account. A buffer that fails the signer or owner check does not
  exercise this rule.

Sources: [SDK `undelegate_account`](https://github.com/magicblock-labs/ephemeral-rollups-sdk/blob/v0.20.2/rust/sdk/src/cpi.rs) and
[Pinocchio `undelegate`](https://github.com/magicblock-labs/ephemeral-rollups-sdk/blob/v0.20.2/rust/pinocchio/src/instruction/undelegate.rs).

## A signer proves an identity, not the caller

*Integration validation.* A program that receives a signer can forward it to another program by CPI. A
handler that checks only the signer can therefore be reached through a program you do not control.

- Action handlers: for effects only your program may trigger, bind `escrow_auth` to your program PDA in
  addition to requiring the `escrow` signer. A user's `escrow_auth` does not prove that your program
  scheduled the action, and neither does `source_program`.
- Action callbacks: `CALLBACK_SIGNER` is shared by every program. Also require
  `get_stack_height() == TRANSACTION_LEVEL_STACK_HEIGHT + 1`, match a pending operation in your own
  state, and consume it once. Take the amount and recipient from that record, not from the caller (see
  [magic-actions.md](magic-actions.md#action-callbacks-need-a-delegated-payer-and-the-fee-vault)).
- Test each handler with a direct call, a call relayed through another program, and a replay.

## Sponsors must not pay for caller-controlled value

*Application policy.* A sponsor's signature authorizes every role that key holds in the transaction,
not only the fee payment.

- Reject requests in which the sponsor is also the owner, source, or token authority. Apply the same
  mint and cluster allowlists to custom RPC URLs.
- Limit sponsored account creation per user. The owner of a sponsored token account can close it and
  keep the rent, then ask for it again.

## Session Keys require application-defined limits

The session token binds a temporary signer to a wallet authority, target program, and validity period.
The target program validates the token. Fine-grained instruction, value, or transaction-count limits
are application policy unless the application explicitly implements them.

- Validate the expected authority, session signer, target program, expiry, and revocation state on
  every session-enabled path.
- Keep recovery, withdrawals, permission changes, and other high-impact paths wallet-only unless the
  application deliberately authorizes them.
- Treat an SPL token delegate as a separate authority. Bound and revoke its allowance independently of
  the session token.
- Treat browser-held session secrets as temporary hot keys and minimize their lifetime and reach.
- Use `SessionTokenV2`. Anyone can revoke an active V1 `SessionToken` without the authority's
  signature; an active V2 token needs it. The two versions do not interoperate (see
  [session-keys.md](session-keys.md#current-integration-shape)).

Sources: [Session Keys security](https://docs.magicblock.gg/pages/tools/session-keys/security),
[Session Keys lifecycle](https://docs.magicblock.gg/pages/tools/session-keys/how-do-session-keys-work), and
[session program source](https://github.com/magicblock-labs/session-keys/blob/91c631eef184afa5cbfe81ea478de46232bd6420/programs/gpl_session/src/lib.rs).

## VRF callbacks must be scoped and correlated

A successful VRF request is not fulfillment. The application outcome exists only after the callback.

- Use the current scoped callback identity for the consuming program. In Anchor, apply
  `#[vrf_callback]` and do not declare `vrf_program_identity` yourself; in native/Pinocchio code,
  compare against a `const` built from the returned tuple's address,
  `scoped_vrf_identity_const(&crate::ID).0` (wrapped with `Pubkey::new_from_array` in native code,
  `Address::new_from_array` in Pinocchio; see vrf.md), and require the signer flag: the `is_signer` field on native `AccountInfo`,
  `is_signer()` in Pinocchio (the address is public; the signer privilege is the proof).
- In Pinocchio request handlers, use SDK `0.18.3` / `0.20.2` or later, whose
  `RequestRandomnessCpi::invoke_signed` rejects any `vrf_program` other than `VRF_PROGRAM_ID`; on older
  versions it signs with your identity PDA for whatever `vrf_program` is passed, so check it yourself.
  On every version, require an allowlisted production oracle queue before invoking (see
  [vrf.md](vrf.md#non-anchor-pinocchio--native-programs)).
- Never gate a callback on a hardcoded global VRF identity such as
  `9irBy75QS2BN81FUgXuHcjqceJJRuc9oDkAe8TKVvvAw`. That check rejects every scoped (`#[vrf]`)
  fulfillment, and adding it as a `vrf_program_identity` field also disables the scoped check
  `#[vrf_callback]` would inject. Any program can make a legacy request delivered under that
  identity. On the deployed VRF program (tested 2026-11-19) the two known ways to route such a
  fulfillment into another program fail (requester identity check, legacy callback allowlist), so the
  pattern fails closed rather than being exploitable today. It is still deprecated.
  `gachapon-example` and `00-LEGACY_EXAMPLES/roll-dice` use it; examples PR #134 removed it from
  `rewards-delegated-vrf`. Do not copy those callbacks.
- Bind the callback to the expected request and application object, and consume each request once.
- Prevent user-controlled seed grinding when the result has economic value.
- Represent pending, fulfilled, timed-out, and superseded requests explicitly so a late callback cannot
  satisfy a newer request.

Sources: [VRF security](https://docs.magicblock.gg/pages/verifiable-randomness-functions-vrfs/introduction/security),
[VRF best practices](https://docs.magicblock.gg/pages/verifiable-randomness-functions-vrfs/how-to-guide/best-practices),
[VRF program source](https://github.com/magicblock-labs/solana-vrf/blob/8397569bd47388f400e7f2f32360fbb5dcac165b/program/src/provide_randomness.rs), and
[scoped identity source](https://github.com/magicblock-labs/solana-vrf/blob/8397569bd47388f400e7f2f32360fbb5dcac165b/api/src/state/mod.rs), and
the [Zenith (2025-08) and ARDA (2026-09) VRF audit reports](https://github.com/magicblock-labs/solana-vrf/tree/4c6c97d/security_audits).

## Pricing Oracle consumers validate identity and freshness

Successful deserialization does not establish that a price is the expected or current price.

- Read the ER copy of the feed; the base-layer copies are delegated and stale (mainnet SOL/USD was
  462 days old on 2026-11-19).
- Validate the canonical feed account and its owner `PriCems…`, then decode with
  `try_deserialize_unchecked`: the accounts are `PriceUpdateV3`, so `Account<PriceUpdateV2>` rejects
  them. Check the expected feed ID (the stored `feed_id` is the account address), `posted_slot > 0`,
  a sensible value, and freshness. Initialization itself sets
  `VerificationLevel::Full` on a zero-value placeholder with `posted_slot = 0`, so `Full` alone does
  not prove the authenticated MagicBlock republisher posted the current value. The account exposes no
  separate provenance field; these checks establish consistency with the authorized update path, not
  independent verification of an upstream Pyth/Stork proof.
- Enforce maximum age using the upstream `publish_time`, not only the local posted slot.
- Take the exponent from the feed list: the stored field is `+8` on every feed, and Pyth-convention
  math on it sold a $1.00 item for 1 lamport. Validate the value domain with checked arithmetic.
- Treat confidence rules, price-deviation limits, slippage, and stale-feed fallback as explicit
  application policy.

Source: [current Pricing Oracle program](https://github.com/magicblock-labs/real-time-pricing-oracle/blob/81169435300c136c37fe9f991e24c4fc46159c53/program/ephemeral-oracle/programs/ephemeral-oracle/src/lib.rs),
plus live account reads and runs of the deployed oracle on 2026-11-19.

## PER permissions and TEE trust are separate checks

- Grant only the required visibility and interaction flags, and retain at least one trusted permission
  authority so the application cannot lock itself out.
- Treat publishing a permissioned account as a confidentiality change, not a routine configuration
  update.
- `verifyTeeRpcIntegrity` verifies a fresh genuine TDX quote bound to its challenge, but it does not
  compare MRTD, RTMR, or configuration values to an expected workload allowlist. Perform that separate
  allowlist check when workload identity matters, and do not claim that the helper proves which code is
  running. It resolves `void` and throws on failure; do not test its return value.
- Authenticate the client through the documented signed challenge flow before trusting a private
  endpoint.
- Keep application authorization independent from PER visibility. Permission to see or submit against
  private state does not by itself authorize a business action.
- Know the default visibility. In the PER query-filtering service v0.2.0, an account with no
  permission PDA is public, except an SPL or Token-2022 token account, which only its owner can read.
  Mints are public. An account owned by a token program that decodes as neither is denied. A
  permission record is visible only to its members. So reading a delegated token account on a TEE
  endpoint needs the owner's auth token even without an explicit permission. MagicSVM `0.3.0` does
  not model this rule (it shows such a token account to any viewer), so test it against a TEE.
- Listing the System Program as a member of a program-restricted permission lets any program act
  under it (#101). Do not add it unless that is intended.
- Expect filtering beyond account reads: signature lists, notifications, and `simulateTransaction`
  account readback are filtered for unauthorized callers. The service can screen transaction signers
  against an AML provider and reject risky ones.
- The challenge accepts a custom `template` (`/auth/challenge?pubkey=…&template=…`). The template
  must contain `{pubkey}`, or the request returns `400`, and `{timestamp}` renders as
  `Timestamp: <n>`. Login rejects executable accounts. The `/permission` endpoint is gone (`404` on
  2026-11-13), and JSON-RPC batch requests are rejected with `400`.

Sources: [PER access control](https://docs.magicblock.gg/pages/private-ephemeral-rollups-pers/how-to-guide/access-control),
[PER quickstart: authorize](https://docs.magicblock.gg/pages/private-ephemeral-rollups-pers/how-to-guide/quickstart#4-authorize),
[SDK `verifyTeeRpcIntegrity` source](https://github.com/magicblock-labs/ephemeral-rollups-sdk/blob/v0.18.0/ts/web3js/src/access-control/verify.ts), the
query-filtering service v0.2.0 release (default visibility), and probes of `devnet-tee` on 2026-11-13.

## Private Payments separate authentication, signing, and settlement

- Use the documented challenge-sign-login flow for private reads and routes, and scope the bearer token
  to the wallet that authenticated.
- Inspect the builder response, sign with every key listed in `requiredSigners`, and submit to its declared `sendTo`
  runtime or exact `sendRpcEndpoint`.
- Do not interpret source transaction confirmation as final settlement for a queued private transfer.
- Treat token storage, browser persistence, and log redaction as general credential-handling policy,
  not protocol guarantees supplied by the Payments API.

Sources: [Private Payments API](https://docs.magicblock.gg/pages/private-ephemeral-rollups-pers/api-reference/per/introduction) and
[challenge/login flow](https://docs.magicblock.gg/pages/ephemeral-spl-token/api-reference/login).

## Ephemeral SPL Token queues expose multiple completion states

Queued private and cross-runtime transfers separate source acceptance, scheduling, payout callback, and
refund/recovery. A queue item can be removed when its settlement action is scheduled, before the payout
result is known.

- Use the public SDK/API builders rather than copying discriminators, account order, or PDA seeds.
- Expose pending, settled, and refunded/failed states; do not use queue absence as payment proof.
- Correlate every split through its group/client reference and reconcile the full amount.
- Treat the eSPL queue tick's permissionless invocation as a property of that instruction, not a rule
  that all MagicBlock cranks are permissionless.

Sources: [enqueue transfer](https://github.com/magicblock-labs/ephemeral-spl-token/blob/c789b93850e206f185ed321140df1b5cb81eed5a/e-token/src/processor/deposit_and_queue_transfer.rs),
[queue tick](https://github.com/magicblock-labs/ephemeral-spl-token/blob/c789b93850e206f185ed321140df1b5cb81eed5a/e-token/src/processor/transfer_queue_tick.rs), and
[authenticated callback](https://github.com/magicblock-labs/ephemeral-spl-token/blob/c789b93850e206f185ed321140df1b5cb81eed5a/e-token/src/processor/execute_transfer_callback.rs).

## Do not generalize product-specific mechanics

- Hydra crank creation and triggering are permissionless: seeing any preceding Hydra `Trigger` is not
  authorization. Authenticate privileged scheduled handlers with
  `ephemeral_rollups_sdk::crank::hydra::require_hydra_crank(instructions_sysvar, expected_crank, position)`
  (SDK `0.18.1+` on 0.18 or `0.20.1+` on 0.20), using a sponsor-bound crank PDA and the handler's fixed 0-based `position`. Do not
  scan backwards for the nearest `Trigger` (an attacker can append unbound instructions after a crank
  run), and do not use deprecated `crank_signer_pda` checks for new code.
- Verify a scheduler's authority, retry, and cancellation behavior from the pinned implementation; do
  not claim every crank is exactly-once.
- Supplying `magic_fee_vault` changes commit-fee handling. Validate the canonical writable/delegated
  vault and delegated, non-confined payer required by the current program. The payer is debited and
  the validator-scoped vault is credited; treat user budgets and spending caps as
  application/operator policy. Read [fees-and-commit-economics.md](fees-and-commit-economics.md) before
  assessing thresholds, refunds, or failure behavior.
- Keep generic Solana signer, account-owner, PDA, executable-program, token-authority, and arithmetic
  checks in the Solana review. Repeat them here only when a MagicBlock product defines a specific
  identity or cross-runtime relationship.

Sources: [Magic Program fee handling](https://github.com/magicblock-labs/magicblock-validator/blob/v1.1.1/programs/magicblock/src/schedule_transactions/mod.rs) and
[MagicBlock security audits](https://docs.magicblock.gg/pages/overview/additional-information/security-and-audits).
