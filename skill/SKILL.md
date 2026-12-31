---
name: magicblock
description: Build and debug MagicBlock apps on Solana. Covers Ephemeral Rollups for gasless, real-time, low-latency, high-frequency transactions (games, trading, payments, social); private execution and private SPL payments (PER/TEE); verifiable randomness (VRF); price feeds; Hydra cranks and scheduled tasks; session keys; and delegate, commit, and undelegate flows. Use when a Solana app needs gasless or high-throughput transactions, an onchain game, private or confidential transfers, onchain randomness, or automation, even if MagicBlock is not named. Also use for MagicBlock integration, settlement, and production troubleshooting.
---

# MagicBlock Development Skill

## Pair with the `solana-dev` skill

Use this skill for MagicBlock-specific concerns: ER/PER, delegation, oracles, Session Keys, cranks, VRF,
Magic Actions, eSPL, and private payments. For general Solana or Anchor work such as scaffolding, PDAs,
account layouts, SPL tokens, clients, wallets, or LiteSVM/Mollusk testing, also load `solana-dev`.

## Key Concepts

**Ephemeral Rollups** enable high-performance, low-latency transactions by locking a delegated
account on the base layer while an ER clone continues to execute under the account's original program
owner. They are useful for gaming, real-time apps, and fast transaction throughput.

**Ephemeral Accounts** are born, used, and closed only inside an ER. They are useful for temporary
high-frequency state, but they never commit to Solana and therefore cannot be the only copy of durable
ownership, balances, rewards, or settlement results.

**Delegation** temporarily assigns the base-layer account to the Delegation Program and clones it into
the ER with its original program owner. Normal program ownership, signer, authority, and account
constraints still apply on the ER; delegation status is a routing and lifecycle concern, not a new
application authorization rule.

**Post-delegation actions** attach instructions to a base-layer delegation with
`delegate_account_with_actions`. The Delegation Program stores them in the delegation record; the
validator runs them on the ER after cloning. Base-layer delegation success does not prove that the
action ran. For public or encrypted payloads, signer handling, and recovery, read
[delegation-actions.md](references/delegation-actions.md). These are distinct from post-commit
Magic Actions, which run on the base layer.

**Delegation debugging invariant**: a properly delegated account looks owned by
the delegation program on base, owned by the original program on the ER endpoint
returned by router `getDelegationStatus`, and reported `isDelegated: true` by
`getDelegationStatus` sent to that ER endpoint itself.

With the SDK `0.18.x` pin (and 0.17.x), use **MagicIntentBundleBuilder** to
schedule commit and commit-and-undelegate intents. Do not use the deprecated
free functions `commit_accounts` and `commit_and_undelegate_accounts`.

**Private Ephemeral Rollups (PER)** gate a delegated account inside a TEE-backed validator with an ER-local `EphemeralPermission`. Delegate only the data account on the base layer, then create, update, and close its permission on the ER with `CreateEphemeralPermissionCpi`, `UpdateEphemeralPermissionCpi`, and `CloseEphemeralPermissionCpi`. For new code, do not create or delegate a separate base-layer permission account. That is application guidance, not a protocol rule: the legacy v1 base-layer permission path still works (see [delegation.md](references/delegation.md#private-ephemeral-rollups-per-er-local-permissions)).

**Magic Actions** are base-layer instructions scheduled inside an ER transaction via
`MagicIntentBundleBuilder.add_post_commit_actions(...)`. Each attempted base-layer transaction applies
its commit and actions atomically. If any BaseAction fails, the committor removes every BaseAction in
that affected `TransactionStrategy` before retrying its remaining commit strategy; actions in other
transaction/finalize strategies are outside that removal scope. Observe and reconcile every originally
scheduled action: scheduling or eventual commit success alone does not prove that any of them ran.
Action handlers receive `[your accounts.., source_program, escrow_auth, escrow]`; `#[action]` injects
only the escrow pair, so declare `source_program` or every name binds one slot off. Only an
`escrow_auth` bound to your program PDA proves your program scheduled the action (see
[magic-actions.md](references/magic-actions.md)).

**Commit fees and limits** span the Delegation Program and validator. Without the fee-vault path,
a plain commit fails with `0xA0000000` once the account's commit nonce reaches 10, so commit 11
fails when commits land one at a time. On 1.x the check reads the last landed nonce, so commits
queued before earlier ones land are not counted yet; 2.0 counts queued commits. That is a hard cap
until the account is undelegated; commit-and-undelegate stays allowed so it can exit. Re-delegating resets the count but
does not make commits free: the delegation deposit pays a 3M session fee plus 1M per commit after the
first at undelegation. For short seeds without actions the deposit is about 2.8M–3.3M lamports, so
nothing is refunded once a session has committed twice; longer seeds or actions raise the deposit
and can leave a refund. With a delegated
payer and validator-scoped `magic_fee_vault`, commit 26 onward debits `1_000_000` lamports per
committed account (measured on the former live 1.x head `8886db2` and unchanged in validator
`v2.1.2`; the `v1.1.1` tag charged `100_000`). Validators refuse to commit an account larger than
10,240 bytes (`MAX_PERMITTED_DATA_INCREASE`, verified at `v2.1.2`), so do not delegate accounts you
will need to commit above that size. Read
[fees-and-commit-economics.md](references/fees-and-commit-economics.md) first for fee, refund,
sponsorship, cost-estimation, or fee-payer funding questions.

**Lamports top-up**: when a delegated account (e.g. a delegated fee payer) needs more lamports on the ER side, use `lamportsDelegatedTransferIx` from the SDK. The transaction is submitted on **base layer** — the Ephemeral SPL Token program creates a single-use lamports PDA, funds it, and delegates it so the ER credits the destination.

**Ephemeral SPL Token** has two surfaces. In the SDK lifecycle model, clients use
`delegateSpl`/`transferSpl`/`undelegateIx`/`withdrawSpl`, and the ER balance appears as a normal SPL token
account at the owner's canonical ATA address, so Anchor programs can use plain SPL Token CPI. In the
direct-program model, contracts use `ephemeral-spl-api` and explicitly work with the eATA/global-vault
PDAs; do not apply the canonical-ATA model to that raw surface. Private base→ephemeral transfers now
credit an ER-only **Magic ATA** (TS SDK ≥ 0.17.1). Before you promise that an eSPL feature works on
a cluster, check the devnet/mainnet deployment table in
[ephemeral-spl-token.md](references/ephemeral-spl-token.md#deployment-status).

**Pricing Oracle** republishes Pyth Lazer feeds into accounts updated on the ER. Read them on the
ER only: the base-layer copies are delegated and stale (mainnet SOL/USD was 462 days old on
2026-11-19). The stored `exponent` is `+8` on every feed, so take the exponent from the feed list.
Feeds are `PriceUpdateV3` accounts owned by `PriCems…`; `Account<PriceUpdateV2>` rejects them. A safe
integration verifies the feed account and owner, upstream publish-time freshness, value domain,
checked arithmetic, and user price bounds; successful deserialization alone is not price validation.
See [pricing-oracle.md](references/pricing-oracle.md).

**Session Keys** authorize a temporary signer for constrained application actions. Session validity is
separate from SPL token authority: token spending also requires an explicit, bounded token delegate
allowance.

**Architecture**:
```
┌─────────────────┐     delegate      ┌─────────────────────┐
│   Base Layer    │ ───────────────►  │  Ephemeral Rollup   │
│    (Solana)     │                   │    (MagicBlock)     │
│                 │  ◄───────────────  │                     │
└─────────────────┘    undelegate     └─────────────────────┘
     ~400ms                                  ~10-50ms
```

## Default stack

### Programs

Use Anchor with `ephemeral-rollups-sdk`; native and Pinocchio are also supported.

- Use the target repo's existing `ephemeral-rollups-sdk` / Anchor versions unless the task is an explicit upgrade
- The SDK feature flag selects the Anchor range: `anchor` for Anchor 1.x programs, or `anchor-compat` for Anchor >=0.28,<1.0 programs (SDK 0.18.x and earlier). SDK 0.20.0 removed `anchor-compat` (#317), so new code should target Anchor 1.x
- Product features are opt-in: `access-control` (PER), `spl` (eSPL), `vrf`, and `crank`

**Required macros:**

- `#[ephemeral]` on the program module, **before** `#[program]` — injects the `process_undelegation` callback (the delegation program CPIs into it to return the account) and the commit/undelegate intent builders. Commit and undelegation require it; delegation itself does not. Include it on any program that delegates so its accounts can later be undelegated.
- `#[delegate]` and `#[commit]` on the respective delegation/commit account contexts.
- `#[vrf]` on a VRF *request* context **and** `#[vrf_callback]` on the VRF *callback* context — the
  callback macro authenticates fulfillment. Enable the `vrf` feature on `ephemeral-rollups-sdk`.
  SDK 0.17+ re-exports VRF behind that feature, so new Anchor code does not need a direct
  `ephemeral-vrf-sdk` dependency. In 0.17, `create_request_randomness_ix` is the scoped request
  (0.16 called it `create_request_scoped_randomness_ix`); 0.18 deprecates it in favour of
  `create_request_randomness_ix_const`. Use at least `0.18.2` (0.18 line) or `0.20.1` (0.20 line):
  on `0.18.0`, `0.18.1`, and `0.20.0` the callback identity check can exceed the callback compute
  budget, so paid requests fail, and `0.20.0` does not compile `#[vrf]`. Pinocchio programs need
  `0.18.3` / `0.20.2`, where `RequestRandomnessCpi::invoke_signed` rejects any `vrf_program` other
  than `VRF_PROGRAM_ID`; on older versions check it yourself. Either way, allowlist the oracle queue. See
  [vrf.md](references/vrf.md).

**Non-Anchor programs:** use the
`ephemeral-rollups-pinocchio` crate (delegation, commit, and VRF have Pinocchio equivalents). The
engine examples repo ships Anchor and Pinocchio variants of `roll-dice`; use Pinocchio when
the target program is native rather than Anchor.

Versions in this skill are known-good snapshots or compatibility markers. Before changing dependencies,
inspect the target repository's manifests, toolchain files, lockfiles, and relevant upstream sources.
See [resources.md](references/resources.md) for the dated snapshot and source links.

**Validators (checked 2026-12-14).** Every public ER now runs validator 2.x: devnet-us, devnet-eu,
devnet-as, devnet-tee, and the mainnet ERs (as, as-tyo, eu, sa, us, mainnet-tee) report
`core 2.1.2` (commit `a568b50`, the `v2.1.2` tag). `v2.1.2` is the GitHub Latest release and npm
`@magicblock-labs/ephemeral-validator` `latest` is `2.1.2`. No public ER runs 1.x any more, so the
1.x commit receipt log and the `8886db2` fee/limit differences only matter for a local 1.x
validator; see [fees-and-commit-economics.md](references/fees-and-commit-economics.md). SDK `0.18.1`
deprecates legacy Magic Program cranks (`ScheduleTask` / `crank_signer_pda`) in favor of Hydra
cranks with `require_hydra_crank`, and validator 2.0 changes the commit receipt log
([cranks.md](references/cranks.md), [delegation.md](references/delegation.md)). This skill's 2.x commit-fee, commit-limit, and 10 KiB account-size rules are verified through
[v2.1.2](https://github.com/magicblock-labs/magicblock-validator/releases/tag/v2.1.2) (`a568b50`);
scheduling and intent lifecycle behavior was verified on `v2.0.0` (`9456c18`). Releases through
`v2.1.2` change settlement retry, undelegation, shutdown order, and history RPC encoding
(`getBlock` and `getTransaction` now honor the requested encoding and error above the base58 limit
instead of falling back to base64, `getTransaction` omits placeholder `transactionIndex: 0`, and
new self-hosted leaders must run `magicblock setup-validator` to provision the fee vault). Check
`getVersion` on the target ER: 2.x reports `core`, 1.x reports `magicblock-core`.

**SDK lines.** `0.18.x` of `ephemeral-rollups-sdk` (Rust) and `@magicblock-labs/ephemeral-rollups-sdk`
(npm dist-tag `legacy`, now `0.18.2`) supports validator 1.x and 2.x and stays backwards compatible
with older Anchor versions. Use `0.18.x` if the project is on Anchor `< 1.2.2` (Anchor `>=0.28,<1.0`
via `anchor-compat` or pinned Anchor `1.0.x`), an existing 0.18 integration, or a local 1.x
validator. `0.20.x` (crates.io and npm `latest`, now `0.20.1`) is the 2.x line (anchor-lang ≥ 1.2.2,
no `anchor-compat`, kit `^8`). Since every public ER runs 2.x, 0.20.x now works against all of them.
`0.20.1` fixes `#[vrf]` compilation with Anchor 1.x (0.20.0 failed with `E0433` `slot_hashes`) and
the Rust `crank` feature build. Its TS `GetCommitmentSignature` still throws on 1.x logs, and
0.17.x's throws on 2.x logs, which now means every public ER. `cargo add` without a version and npm
`@latest` resolve to 0.20. See [resources.md](references/resources.md#sdk-lines).

### Connections

- Base layer connection for initialization and delegation:
  `https://rpc.magicblock.app/devnet` or `https://rpc.magicblock.app/mainnet`
- Router connection for delegation status:
  `https://devnet-router.magicblock.app/` or `https://router.magicblock.app/`
- Ephemeral rollup connection for operations on delegated accounts:
  use the `fqdn` returned by router `getDelegationStatus`

### Transaction routing

- Delegate transactions → Base Layer
- Operations on delegated accounts → Ephemeral Rollup
- Undelegate/commit transactions → Ephemeral Rollup

## Operating procedure

### 0. Plan architecture when the design is not fixed

For a new application, integration design, migration, or implementation plan, read
[architecture-planning.md](references/architecture-planning.md) before writing code. Decide whether MagicBlock
is needed, select the smallest product set, map accounts and transaction routing, define settlement
and recovery, and choose validation environments. Ask at most three material questions per round;
otherwise proceed with explicit assumptions.

### 1. Classify the operation type

- Account initialization (base layer)
- Delegation (base layer)
- Post-delegation action (scheduled on base layer; executed on the ER after cloning)
- Operations on delegated accounts (ephemeral rollup)
- Commit state (ephemeral rollup)
- Undelegation (ephemeral rollup)
- ER-only Ephemeral Account lifecycle (ephemeral rollup; never commits)
- Asynchronous service work (VRF callback, crank, queued transfer, or Magic Action)
- Hosted API transaction construction followed by client signing/submission

### 2. Pick the right connection

- Base layer: `https://rpc.magicblock.app/devnet` or `https://rpc.magicblock.app/mainnet`
- Router: `https://devnet-router.magicblock.app/` or `https://router.magicblock.app/`
- Ephemeral rollup: the `fqdn` returned by router `getDelegationStatus` for the account

### 3. Implement with MagicBlock-specific correctness

For each implementation, record:
- Which connection to use for each transaction
- Router `getDelegationStatus` checks before operations
- PDA seeds matching between delegate call and account definition
- Preserving preflight for supported base transactions. On the ER, preflight is not a simulation:
  the transaction executes and is recorded either way, and `skipPreflight: true` only makes
  `sendTransaction` return before execution, so it hides the execution error. If you skip it,
  check the ER transaction status and logs
- Waiting for state propagation after delegate/undelegate
- For Ephemeral SPL Token flows, selecting the deposit and withdrawal builders independently: use the
  default shuttle withdrawal, or explicitly run `undelegateIx`, wait for its base commit, and call the
  legacy `withdrawSpl(..., { idempotent: false })`; use `ephemeral-spl-api` exports (not copied bytes
  or guessed seeds) for direct CPI
- For oracle flows, feed identity, maximum age, numeric conversion, user limits, and stale-feed behavior
- For Session Keys, scope, expiry, optional one-time signer lamports top-up, revocation, application-
  enforced spending limits, and any separate SPL delegate allowance
- For asynchronous flows, the difference between acceptance/scheduling and completion, plus observation,
  idempotency, timeout, retry, refund, and reconciliation

For security-sensitive designs, reviews, and implementations, read [security.md](references/security.md). Separate
protocol guarantees from required integration validation, application policy, and ordinary Solana
security. Do not present an application recommendation as a MagicBlock protocol guarantee. In a
review, report each finding with its runtime, product state, label, source, consequence, and test,
using the template in [security.md#review-output](references/security.md#review-output).

Before a mainnet deploy or upgrade, apply the [security.md](references/security.md) checks to the exact
build being deployed, including the SDK version it compiles. Custom, native, and vendored undelegation
callbacks need the [canonical buffer check](references/security.md#undelegation-callbacks-must-verify-the-canonical-buffer).

### 4. Debug live delegation/routing failures

For `InvalidWritableAccount`, missing private balances, validator mismatch, or
"account is delegated but ER rejects it" reports:
- Start from the exact signature or account pubkey.
- Query router `getDelegationStatus` and use its `fqdn` for ER reads/transactions.
- Compare base ownership, router status, ER ownership, and recent ER transaction logs.
- Treat base ownership by the delegation program as expected for a delegated account.
- Base-layer settlement transactions are v1 transactions: fetch them with
  `maxSupportedTransactionVersion: 1`.
- "Commit tracking stopped working": if `GetCommitmentSignature` throws
  `ScheduledCommitSent signature not found` on a 2.0 ER or
  `Settlement outbox address not found in scheduling logs` on a 1.x ER, the TS SDK line does not
  match the ER's validator version (0.18.x reads 1.x and 2.x, 0.20.x only 2.x, 0.17.x only 1.x).
  Every public ER runs 2.x since the 2.1.2 rollout (checked 2026-12-14), so 0.17.x fails on all of them.
  Its other errors, such as multiple intents in one transaction, need a different fix.
- See [debugging.md](references/debugging.md) for the full runbook.

### 5. Diagnose possible service-side failures

For unexpected RPC, routing, oracle, or transaction errors that could be service-side:
- Always fetch current data; do not answer from remembered status. Use the direct JSON API `https://status.magicblock.app/api/services` as the source of truth.
- Select the same network the code uses: JSON keys are `mainnet` and `devnet`.
- Match the affected endpoint to the right region/server and service:
  - Regions are `asia`, `europe`, `usa`, and `tee`; mainnet also has `asia-tyo` and `southamerica`.
  - Service IDs are listed in `.meta.services`; currently `er` (Ephemeral Rollup), `rpc_router`, `pricing_oracle`, and `vrf_oracle`.
  - Use the server entries under `.environments[network].regions[region].servers`; for mainnet Asia this includes `as.magicblock.app`.
- Interpret `.live_status[service]`: `true` = Operational, `false` = Down, missing/undefined = N/A.
- Interpret `.metrics[service]` as downtime minutes per day aligned with `.meta.days` in UTC.
- When reporting findings, include the network, region, endpoint, service status, and relevant date range. Distinguish live status from historical downtime.
- For direct ER RPC endpoints, optionally correlate with JSON-RPC `getHealth` or `getVersion`, but do not let a single RPC probe replace the status API.

### 6. Add appropriate features

- Hydra cranks for recurring automated transactions (SDK `0.18.1+` on 0.18 or `0.20.1+` on 0.20 `crank` feature with `require_hydra_crank`; `0.20.0`'s Rust `crank` build is broken; do not use deprecated Magic Program cranks, see [cranks.md](references/cranks.md))
- VRF for verifiable randomness in games/lotteries
- Private payments API for private transfers and swaps
- Pricing Oracle for verified external market data
- Session Keys for repeated low-friction user actions
- Ephemeral Accounts for temporary state that is explicitly allowed to disappear

When combining products, read [composition-patterns.md](references/composition-patterns.md) and keep authority,
token control, oracle validity, ER execution, base settlement, and asynchronous completion as separate
guarantees.

### 7. Deliverables expectations

When you implement changes, provide:
- Exact files changed + diffs
- Commands to install/build/test
- Risk notes for anything touching delegation/signing/state commits

## Progressive disclosure (read when needed)

- Architecture planning, output templates, and validation-environment selection: [architecture-planning.md](references/architecture-planning.md)
- Cross-product selection and boundary design: [composition-patterns.md](references/composition-patterns.md)
- MagicBlock-specific security boundaries and source standards: [security.md](references/security.md)
- Debugging ER/delegation failures: [debugging.md](references/debugging.md)
- Core delegation patterns: [delegation.md](references/delegation.md)
- Post-delegation ER actions, including private payloads: [delegation-actions.md](references/delegation-actions.md)
- Fees, commit limits, delegation refunds, action charges, and fee-vault economics: [fees-and-commit-economics.md](references/fees-and-commit-economics.md)
- Ephemeral Accounts (ER-only temporary state): [ephemeral-accounts.md](references/ephemeral-accounts.md)
- Magic Actions (post-commit base-layer instructions): [magic-actions.md](references/magic-actions.md)
- Topping up a delegated account with lamports: [lamports-topup.md](references/lamports-topup.md)
- Ephemeral SPL Token lifecycle (deposit, transfer, app-program CPI, undelegate, withdraw, Magic ATAs, devnet/mainnet deployment status): [ephemeral-spl-token.md](references/ephemeral-spl-token.md)
- TypeScript frontend setup: [typescript-setup.md](references/typescript-setup.md)
- Hydra cranks (scheduled tasks; legacy Magic Program cranks deprecated): [cranks.md](references/cranks.md)
- VRF (randomness): [vrf.md](references/vrf.md)
- Pricing Oracle (feed identity, freshness, and safe consumption): [pricing-oracle.md](references/pricing-oracle.md)
- Session Keys (scoped temporary authority): [session-keys.md](references/session-keys.md)
- Private Payments API (incl. gasless, x402/MPP merchant checkouts, live-feature status): [private-payments.md](references/private-payments.md)
- Local development, in-process MagicSVM tests (ER lifecycle, cranks, VRF callbacks), and environment-specific validation: [local-development.md](references/local-development.md)
- Reference links & versions: [resources.md](references/resources.md)

## Terminal Self-Heal Proposal

Before the final response, review the entire run against this skill's intended workflow.

Check:
- expected vs actual user-visible outputs
- command, script, validation, and artifact results
- missed coverage or skipped workflow steps
- stale instructions or brittle wording
- unexpected script/output mismatches
- verification gaps
- fallback or impromptu behavior

If gaps are found, report them with evidence and request explicit approval for a separate maintenance
task. Treat installed skill files as read-only during normal execution.
