# Ephemeral SPL Token Lifecycle: Deposit, Transfer, App-Program CPI, Undelegate, Withdraw

Use this reference when a project needs SPL tokens inside an Ephemeral Rollup:
depositing tokens into the ER, transferring them at ER speed (directly or through
an app program), and withdrawing them back to base-layer token accounts.
For the hosted Payments HTTP API (deposits, transfers, withdrawals, swaps as a
service, with auth) use [private-payments.md](private-payments.md) instead.

Sources of truth:

1. **Upstream program repo**: `https://github.com/magicblock-labs/ephemeral-spl-token`
   — program behavior, instruction data, account metas, PDA seeds, state layouts.
2. **TypeScript SDK**: `@magicblock-labs/ephemeral-rollups-sdk` — high-level
   `delegateSpl` / `transferSpl` / `undelegateIx` / `withdrawSpl` helpers plus
   per-instruction builders and PDA derivations.
3. **Working example**: `magicblock-engine-examples/spl-tokens/anchor` — end-to-end Anchor
   program + tests exercising the full lifecycle. As of `main` on 2026-11-13 its Rust program pins
   SDK `0.16.2`, its root TS package pins `0.16.2`, and its app pins `0.17.2` (with a Magic ATA
   demo); treat those as example provenance, not as the dependency snapshot below.
   `gasless-starter/anchor` (2026-11-11) shows gasless deposits and withdrawals through the Payments
   API (a tip jar that charges a 0.20 USDC relay fee).

SDK version example: Rust `ephemeral-rollups-sdk` **0.18.2** (crates.io, verified 2026-12-14) with Anchor **1.0.2** for modern Anchor
programs. This file's TypeScript snippets use `@magicblock-labs/ephemeral-rollups-sdk` **0.18.2**
(npm dist-tag `legacy`, verified 2026-12-14). 0.18.x supports validator 1.x and 2.x; the registries'
`latest` (0.20.1) is the 2.x-only line, and its `GetCommitmentSignature` fails on 1.x logs. Every
public ER, devnet and mainnet, runs 2.x (`core 2.1.2`, checked 2026-12-14), so both lines work
against them (see [resources.md](resources.md#sdk-lines)). Magic ATA
destinations, the encrypted-destination private base→ephemeral route, and `magicAtaSource`
withdrawals first shipped in **0.17.1**, so older TS pins build the legacy cleartext routes. Preserve
an existing target repo's compatible versions unless the task explicitly requests an upgrade; see
[resources.md](resources.md).

Program ID (all clusters): `SPLxh1LVZzEkX99H6rqYizhytLWPZVV296zyYDPagv2`

## Deployment status

Verified by dumping the deployed program on each cluster and matching its executable hash
(`solana-verify get-executable-hash`) to the upstream `Propose Program Upgrade` workflow runs.
Devnet and mainnet use the same program ID and both run `41476b7`. Before you promise
that a feature works on a cluster, re-check with
`solana program show SPLxh1LVZzEkX99H6rqYizhytLWPZVV296zyYDPagv2 -u devnet` (and `-u mainnet-beta`)
and compare the last deploy slot with the merge dates below.

| Cluster | Last deploy | Program source it matches |
|---|---|---|
| Devnet | slot `519326342`, 2026-11-06 | `main` at `41476b7` (everything through #161) |
| Mainnet | slot `471767058`, 2026-11-20 | `main` at `41476b7` (everything through #161) |

Neither build enables the `logging` feature, so neither emits `Instruction: …` logs. Both deployed
binaries are newer than the `v0.1.0` release tags (`5051c28`).

| Feature (upstream PR) | Devnet | Mainnet |
|---|---|---|
| Core balances, PER permissions, shuttles, transfer queues, stealth pools, sponsored SOL, private swap delivery (ix `0`–`32`) | ✅ | ✅ |
| Group-receipt ACL permissions on queued transfers (#129) | ✅ | ✅ |
| Magic fee vault account for delegated eATA owners on undelegate (#136) | ✅ | ✅ |
| `CloseLamportsPda` recovery, ix `33` (#139) | ✅ | ✅ |
| Magic ATA destinations, ix `34`–`36` (#127); also needs ER validators ≥ `v0.16.0` (every public ER runs `2.1.2`, checked 2026-12-14) | ✅ | ✅ |
| `ExecuteScheduledPrivateTransfer` (ix `30`) checks that its accounts and data match the instruction stored in its Hydra crank (#150) | ✅ | ✅ |
| Gasless withdrawal with the fee taken from the ER balance, ix `37` (#147) | ✅ | ✅ |
| Recipient ATA created only by the sponsored private base→base route (#157) | ✅ | ✅ |
| Refund for failed deliveries of transfers queued without a receipt permission (#158) | ✅ | ✅ |
| Sponsored setup fees raised to the delegation session fee, 3,000,000 lamports (#161) | ✅ | ✅ |
| Delivery callbacks on validators that do not hold the mint's global vault (#171, merged 2026-11-27); see [Queued Private Settlement](#queued-private-settlement) | ❌ | ❌ |

Hosted API features (`payments.magicblock.app`, one deployment that serves every cluster through
`cluster`): gasless deposits and withdrawals (#140), eATA `delegation` in balance responses (#135),
wallet-bound auth tokens (#127), x402/MPP merchant checkouts (#143), the 31-day `maxDelayMs` cap
(#148), and `feeBalance: "ephemeral"` withdrawals (#147) are live. The API's `fees.lamports` field
reports the post-#161 setup fees (`SPONSORED_SHUTTLE_SETUP_LAMPORTS = 3_000_000n` in
`api/src/lib/solana.ts`). If it disagrees with the program, trust the program constants for the
cluster's deployed commit (`e-token-api/src/consts.rs` at `41476b7`; `interface/src/consts.rs` on
`main` since #169).
See [private-payments.md](private-payments.md).

## Contents

- [Deployment status](#deployment-status)
- [Integration models](#integration-models)
- [Model A: SDK lifecycle](#model-a-sdk-lifecycle)
- [Model B: direct program surface](#model-b-direct-program-surface)
- [Queued private settlement](#queued-private-settlement)
- [Magic ATAs](#magic-atas)
- [Public instruction groups](#public-instruction-groups)
- [Native SOL and WSOL](#native-sol-and-wsol)
- [Recovery map](#recovery-map)
- [Implementation checklist](#implementation-checklist)

## Integration models

**Model A — SDK lifecycle (default).** Clients drive the whole lifecycle with
SDK helpers: `delegateSpl` (deposit + delegate), `transferSpl`, `undelegateIx`,
`withdrawSpl`. On the ER, the delegated balance materializes as a **normal SPL
token account at the owner's canonical ATA address** — clients read it with
`getAccount(erConnection, ata)`, and app programs move it with a plain SPL
Token CPI. You never derive an eATA or vault PDA, and your program never calls
the Ephemeral SPL Token program. Use this for games, payments, and any app
that needs token balances on the ER.

**Model B — direct program surface.** A smart contract (or bespoke client)
talks to the Ephemeral SPL Token program itself: derive the **eATA PDA**
(seeds `[owner, mint]`) and per-mint **global vault PDA** (seeds `[mint]`),
build instruction data from the `ephemeral-spl-api` crate, and wire exact
account metas. Use this only when Model A's helpers cannot express the flow:
on-chain deposit/withdraw orchestration, transfer queues, shuttles, or custom
vault logic.

Both models share the same base-layer state: deposited tokens are locked in
the global vault, the user's balance is recorded in the eATA, and the eATA is
delegated to the delegation program. Withdrawal releases tokens from the vault
to the owner's real ATA, either through the default shuttle builder or through
an explicit legacy undelegate, base confirmation, and direct withdrawal. The
difference between the models is which incompatible integration surface you touch: canonical ATAs + SDK helpers
(A) versus explicit eATA/global-vault PDAs + program instructions (B). Canonical-ATA guidance in this
file applies only to Model A.

---

# Model A: SDK Lifecycle

### Lifecycle and Endpoint Routing

| Step | Helper | Endpoint | Signers |
|---|---|---|---|
| Create mint / ATAs / fund | standard `@solana/spl-token` | Base | payer |
| Deposit + delegate | `delegateSpl(...)` | Base | owner (+ payer) |
| Transfer inside ER | `transferSpl(...)` or app program | ER | from-owner |
| Read ER balance | `getAccount(erConnection, ata)` | ER | — |
| Default withdrawal | `withdrawSpl(...)` | Base | owner (+ payer) |
| Legacy undelegate | `undelegateIx(owner, mint)` | ER | owner |
| Legacy commit extraction/confirmation | `GetCommitmentSignature(...)`, then base confirmation | ER read, then Base | — |
| Legacy withdrawal | `withdrawSpl(..., { idempotent: false })` | Base | owner |

## Client Integration (TypeScript)

### Dependencies

```json
{
  "dependencies": {
    "@coral-xyz/anchor": "0.32.1",
    "@magicblock-labs/ephemeral-rollups-sdk": "0.18.2",
    "@solana/spl-token": "^0.4.14"
  }
}
```

### Imports and Connections

```typescript
import {
  delegateSpl,
  transferSpl,
  undelegateIx,
  withdrawSpl,
  deriveRentPda,
  deriveEphemeralAta,
  deriveVault,
  EPHEMERAL_SPL_TOKEN_PROGRAM_ID,
  GetCommitmentSignature,
} from "@magicblock-labs/ephemeral-rollups-sdk";
import { getAccount, getAssociatedTokenAddressSync } from "@solana/spl-token";
```

Use the standard dual-connection setup (see
[typescript-setup.md](typescript-setup.md)): one provider on the base layer,
one on the ER endpoint for the validator you delegate to.

### Prerequisites

- The owner's ATA for the mint must exist on base layer before delegating
  (or pass `initAtasIfMissing: true`).
- The global **rent PDA** (`deriveRentPda()`) sponsors shuttle rent for the
  deposit flow. On a fresh/local cluster, fund it before delegating (the
  example transfers 0.2 SOL to it during setup):

```typescript
const [rentPda] = deriveRentPda();
// SystemProgram.transfer(payer → rentPda, 0.2 * LAMPORTS_PER_SOL) on base layer
```

### Choosing the Validator

**Recommended: resolve one validator up front and pass the same `validator` to
every `delegateSpl` in the flow.** Balances can only interact in one ER
transaction if they live on the same ER, and the program's transfer queue is
scoped per `[mint, validator]` — so keep the validator consistent across all
delegations for a mint. Encrypted private transfers additionally hard-require
it (the SDK throws `"validator is required for encrypted private transfers"`).

Technically `validator` is optional — omitting it delegates unpinned
(`DelegateConfig { validator: None }` on-chain, the same default as ordinary
account delegation) and the account's ER is discovered afterwards via router
`getDelegationStatus`. If you go that way, verify all interacting accounts
report the same `fqdn` before sending joint ER transactions.

`validator` takes the ER validator's **identity pubkey**, and you need it
*before* delegating — router `getDelegationStatus` only returns an `fqdn` for
accounts that are already delegated. Resolve the identity of the ER endpoint
you plan to use with JSON-RPC `getIdentity` (this is how the upstream API
resolves it when the request omits `validator`; `web3.js`'s `Connection` does
not wrap this method):

```typescript
const res = await fetch(ER_ENDPOINT, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ jsonrpc: "2.0", id: 1, method: "getIdentity", params: [] }),
});
const validator = new PublicKey((await res.json()).result.identity);
```

The example's devnet tests default to validator
`mAGicPQYBMvcYveUZA5F5UNNwyHvfYh5xkLS2Fr1mev`, but on 2026-10-20 `getIdentity` on
`https://devnet-as.magicblock.app/` returned `MAS1Dt9qreoRMQ14YQuhg8UTZMMzDdKhmkZMECCzk57`
(devnet-eu `MEUGGrYPxKk17hCr7wpT6s8dtNokZj5U2L57vjYMS8e`, devnet-us
`MUS3hc9TCw4cGC12vHNoYcCGzJG1txjgQLZWVoeNHNd`, devnet-tee
`MTEWGuqxUpYZGFJQcp8tLN7x5v9BSeoFHYWQQ3n3xzo`). Identities change, so always resolve via
`getIdentity` rather than hard-coding one.

### Deposit + Delegate (base layer)

```typescript
const delegateOpts = {
  validator,                    // ER validator pubkey
  idempotent: false as const,   // choose the legacy deposit builder for this example
  payer: admin.publicKey,
};

// Initialize the shared vault if absent. Each builder decides whether
// repeated initialization is idempotent; inspect existing state first.
const ixs = await delegateSpl(owner.publicKey, mint, 50n, {
  ...delegateOpts,
  initVaultIfMissing: true,
});
await baseProvider.sendAndConfirm(new Transaction().add(...ixs), [owner, admin], {
  commitment: "confirmed",
});
```

`DelegateSplOptions`: `payer?`, `validator?`, `initIfMissing?`,
`initVaultIfMissing?`, `initAtasIfMissing?`, `shuttleId?`, `escrowIndex?`,
`idempotent?`, `private?`.

### Transfer Inside the ER

```typescript
const transferIxs = await transferSpl(fromOwner.publicKey, toOwner.publicKey, mint, 2n, {
  visibility: "public",
  fromBalance: "ephemeral",
  toBalance: "ephemeral",
});
await erProvider.sendAndConfirm(new Transaction().add(...transferIxs), [fromOwner], {
  commitment: "confirmed",
});

// Balances on the ER live at the canonical ATA addresses:
const erBalance = (await getAccount(erConnection, ata)).amount;
```

For ephemeral→ephemeral public transfers this builds a plain SPL transfer
between the canonical ATAs — which is why an app program can do the same via
CPI (next section). Routes in `transferSpl` (TS SDK 0.17.3):

| Visibility | From → To | What the helper builds | Submit to |
|---|---|---|---|
| public | base → base | Plain SPL transfer | Base |
| public | ephemeral → ephemeral | Plain SPL transfer; with `initIfMissing`, prepends `EnsureMagicAtaDestination` (ix `36`) so a missing destination is created as a Magic ATA | ER |
| private | ephemeral → ephemeral | Same as public: ix `36` (with `initIfMissing`) + SPL transfer | ER |
| private | base → base | Delegated shuttle with merge + queued private transfer (ix `25`) | Base |
| private | base → ephemeral | **Default:** `DepositAndDelegateShuttleWithMergeToEncryptedDestination` (ix `34`); the destination stays encrypted and is created as a Magic ATA on the ER. `legacyCleartextDestination: true` builds the old ix `24` route, which sets up the destination eATA on base in cleartext | Base |
| private | ephemeral → base | `DepositAndQueueTransfer` (ix `16`) into the `[mint, validator]` queue; `validator` is required. Never creates the recipient's base token account (see [Queued Private Settlement](#queued-private-settlement)) | ER |

Public base→ephemeral and public ephemeral→base do not exist. The SDK helper throws an ordinary
`Error` for an unsupported combination; `UNSUPPORTED_TRANSFER_ROUTE` is an HTTP Payments API error code,
not an SDK guarantee. Private variants use
`privateTransfer: { minDelayMs, maxDelayMs, split, exactOut, clientRefId }`. The program sets no
maximum delay; the hosted API caps `maxDelayMs` at 31 days.

### Withdrawal Paths

The default `withdrawSpl(...)` builder uses the delegated-shuttle withdrawal path. Submit those
instructions on base; the helper builds the shuttle orchestration and does not require a preceding
`undelegateIx` call.

If the ER balance sits in a **Magic ATA** (funded by ix `34`/`36`, with no eATA behind it yet), pass
`magicAtaSource: true`. The helper then skips the eATA init/delegate instructions and drains the
Magic ATA through the shuttle, and the validator closes the Magic ATA once it is empty. Detect this
case by running `isMagicAtaTokenAccount(accountInfo.data)` on the ER account. `magicAtaSource` works
only with the default shuttle builder, and combining it with `idempotent: false` throws.

Use the legacy path when the application explicitly needs the direct eATA lifecycle shown below:

```typescript
// 1. Undelegate on the ER — ONE owner per transaction (combined undelegates
//    in a single tx are flaky). Keep the ER signatures: settlement is checked from them.
const erSignatures: string[] = [];
for (const owner of owners) {
  erSignatures.push(
    await erProvider.sendAndConfirm(
      new Transaction().add(undelegateIx(owner.publicKey, mint)),
      [owner],
      { commitment: "confirmed" },
    ),
  );
}

// 2. Check every settlement before any withdraw. Withdraw needs each eATA to be owned
//    by the eSPL program again on base; racing a pending commit fails with InvalidAccountOwner.
//    confirmTransaction resolves (does not throw) when the transaction failed, so check value.err.
let settledSlot = 0;
for (const erSignature of erSignatures) {
  // SDK 0.18.x: GetCommitmentSignature extracts the base signature from the ER logs
  // (validator 2.x outbox format included). On 0.20.x, whose GetCommitmentSignature
  // ignores receipt errors, replace the rest of this loop body with this, keeping the
  // outer settledSlot:
  //   const receipts = await waitForSettlement(erSignature, erConnection);
  //   if (receipts.length === 0) throw new Error("No settlement receipt");
  //   for (const receipt of receipts) {
  //     if (receipt.result.errorMessage !== null || receipt.signatures.length === 0) {
  //       throw new Error(`Settlement failed: ${receipt.result.errorMessage ?? "no base signature"}`);
  //     }
  //     for (const signature of receipt.signatures) {
  //       const { context, value } = await baseConnection.confirmTransaction(signature, "confirmed");
  //       if (value.err) throw new Error(`Base commit failed: ${JSON.stringify(value.err)}`);
  //       settledSlot = Math.max(settledSlot, context.slot);
  //     }
  //   }
  const baseSignature = await GetCommitmentSignature(erSignature, erConnection);
  const { context, value } = await baseConnection.confirmTransaction(baseSignature, "confirmed");
  if (value.err) throw new Error(`Base commit failed: ${JSON.stringify(value.err)}`);
  settledSlot = Math.max(settledSlot, context.slot);
}

// 3. Withdraw on base layer back to each owner's real ATA, only once that owner's
//    eATA is owned by the eSPL program again. Ownership can flip in a later settlement
//    transaction, so poll with a deadline (waitForBaseOwner in typescript-setup.md).
for (const owner of owners) {
  const [eata] = deriveEphemeralAta(owner.publicKey, mint);
  await waitForBaseOwner(eata, EPHEMERAL_SPL_TOKEN_PROGRAM_ID, settledSlot);
  const withdrawIxs = await withdrawSpl(owner.publicKey, mint, amount, {
    idempotent: false,
  });
  await baseProvider.sendAndConfirm(new Transaction().add(...withdrawIxs), [owner], {
    commitment: "confirmed",
  });
}
```

### Builder Selection: `idempotent` Flag

`idempotent` is a per-call builder selector; the helper does not write that choice into account state.
`delegateSpl(...)`
independently chooses the default shuttle deposit builder or the legacy direct builder when
`idempotent: false`. `withdrawSpl(...)` independently chooses the default shuttle withdrawal builder
or the legacy direct withdrawal builder when `idempotent: false`. `undelegateIx(owner, mint)` has no
mode flag; it is the explicit undelegation step used before the legacy direct withdrawal. Do not infer
a stored account mode from a prior helper call.

## App Program Over Delegated Token Accounts (Anchor)

Use this when your program enforces custom rules while moving tokens on the ER.
This is still Model A: the program never touches the Ephemeral SPL Token
program — it receives the canonical ATAs (materialized as normal token
accounts on the ER) and CPIs into the SPL Token Program. Verbatim from the
working example (Anchor 1.0.2):

```rust
use anchor_lang::prelude::*;
use anchor_spl::token::{self, Token, TokenAccount, Transfer as SplTransfer};
use ephemeral_rollups_sdk::anchor::ephemeral;

#[ephemeral]
#[program]
pub mod spl_tokens {
    use super::*;

    pub fn transfer(ctx: Context<TransferTokens>, amount: u64) -> Result<()> {
        require!(amount > 0, ErrorCode::InvalidAmount);

        let cpi_accounts = SplTransfer {
            from: ctx.accounts.from.to_account_info(),
            to: ctx.accounts.to.to_account_info(),
            authority: ctx.accounts.payer.to_account_info(),
        };
        // Anchor 1.0.x: CpiContext::new takes the program key
        let cpi_ctx = CpiContext::new(ctx.accounts.token_program.key(), cpi_accounts);
        token::transfer(cpi_ctx, amount)?;
        Ok(())
    }
}

#[derive(Accounts)]
pub struct TransferTokens<'info> {
    #[account(mut)]
    pub payer: Signer<'info>,
    #[account(
        mut,
        constraint = from.owner == payer.key() @ ErrorCode::InvalidTokenOwner,
        constraint = from.mint == to.mint @ ErrorCode::MintMismatch
    )]
    pub from: Account<'info, TokenAccount>,
    #[account(mut)]
    pub to: Account<'info, TokenAccount>,
    pub token_program: Program<'info, Token>,
}

#[error_code]
pub enum ErrorCode {
    #[msg("amount must be > 0")]
    InvalidAmount,
    #[msg("from token account is not owned by payer")]
    InvalidTokenOwner,
    #[msg("from and to token accounts must have the same mint")]
    MintMismatch,
}
```

Cargo dependencies (snapshot):

```toml
anchor-lang = { version = "1.0.2", features = ["init-if-needed"] }
anchor-spl = { version = "1.0.2" }
ephemeral-rollups-sdk = { version = "0.18.2", features = ["anchor"] }
```

Calling it from the client — the transaction targets the **ER endpoint**, so
build it with the ER blockhash:

```typescript
const tx = await program.methods
  .transfer(new BN(2))
  .accounts({ payer: sender.publicKey, from: ataSender, to: ataReceiver })
  .transaction();
tx.recentBlockhash = (await erConnection.getLatestBlockhash()).blockhash;
tx.sign(sender);
const sgn = await erConnection.sendRawTransaction(tx.serialize());
const { value } = await erConnection.confirmTransaction(sgn, "confirmed");
if (value.err) throw new Error(`ER transfer failed: ${JSON.stringify(value.err)}`);
```

Both `from` and `to` must already be delegated (via `delegateSpl`) before this
instruction is sent. Delegation, undelegation, and withdrawal are orchestrated
client-side around the app program.

---

# Model B: Direct Program Surface

Use this only when Model A's helpers cannot express the flow. Everything
here works in terms of the program's own PDAs, not canonical ATAs.

### State Model

| Account | Seeds (program `SPLxh1...agv2`) | Holds |
|---|---|---|
| Ephemeral ATA (eATA) | `[owner, mint]` | owner, mint, `amount` (the ER-side balance), bump |
| Global vault | `[mint]` | mint, vault token account address, bump |
| Vault token account | ATA of `(vault, mint)` | the actual locked SPL tokens for the whole mint |
| Rent PDA | `[b"rent"]` | lamports sponsoring shuttle/queue rent |
| Transfer queue | `[b"queue", mint, validator]` | queued delayed transfers |

## Queued Private Settlement

Private and cross-layer transfers cannot always complete as one synchronous token movement. They use
a validator-scoped queue so timing/splits can obscure the direct sender→recipient link and so work that
must cross runtime boundaries can be scheduled safely.

The observable lifecycle is:

1. The source transaction validates and escrows/debits the amount, creates a group receipt for the
   requested splits, and enqueues transfers with randomized ready timestamps.
2. The recurring queue crank observes a ready entry and schedules a standalone settlement action.
3. The queue entry is popped **when execution is scheduled**, before the payout result is known. Queue
   absence therefore does not prove recipient credit.
4. The authenticated callback records a `TransferReceipt` in the temporary `GroupReceipt`.
5. A failed payout enters the current refund/recovery path. Retry limits are implementation- and
   version-specific; inspect the pinned program before promising an exact count.
6. When every split callback has been recorded, the group receipt is closed. Treat destination state,
   callback logs/receipts, and refund state—not queue length alone—as settlement evidence.

`minDelayMs`/`maxDelayMs` choose when a split becomes eligible to be scheduled. They are not a strict
completion SLA: scheduler availability, action execution, callbacks, and retries can add time. Product
UIs need pending, settled, and refunded/failed states plus a reconciliation path.

For multi-split payments, do not mark the group settled after the first credit. Correlate every split
with its group/client reference and reconcile the total amount.

`DepositAndQueueTransfer` (ix `16`) also accepts an optional permission-account pair for the group
receipt (#129). Pass both accounts or neither, because a partial pair fails early. Only the Payments
API and TS SDK ≥ 0.18.0 add the pair: `depositAndQueueTransferIx` builds 14 accounts from 0.18.0
(#307, released in 0.18.0 and 0.20.0) and the 12-account shape without it on 0.17.x. On a program
without #158 (mainnet before its 2026-11-20 upgrade), a failed delivery of a transfer queued without the pair cannot
refund: its callback still marks the missing permission writable, the ER rejects it
(`InvalidWritableAccount`), and the refund is rolled back. With the pair, the mainnet binary's refund
tests pass. #158 records `QUEUED_TRANSFER_FLAG_NO_RECEIPT_PERMISSION` on such transfers and gives them
a 13-account callback that refunds. Until the target cluster runs #158, build queued ephemeral→base
transfers with TS SDK 0.18.x (0.20.x only against validator 2.0, because its `GetCommitmentSignature` fails on 1.x) or the Payments API, not 0.17.x. Checking beforehand that every
recipient has a base token account does not make the 0.17.x path safe: the recipient can close or freeze that account after the transfer is
queued, and the failed delivery's refund is still rolled back.

**Known issue until #171 is deployed.** The deployed build (`41476b7`) lists the mint's global vault
token account and the sender's ATA as writable in the delivery callback. Only the validator that holds
the global vault's eATA can write the vault account, so on any other ER the callback is rejected: a
failed delivery is not refunded (the funds strand), and the group receipt stays open even after a
successful payout. Upstream's test names a TEE queue on mainnet as this case. #171 (`be53b7b`, merged
2026-11-27) fixes it but is not deployed. Until it is, refunds work only on the validator that holds
the mint's global vault: check router `getDelegationStatus` on the vault's eATA
(Rust: `let (vault, _) = GlobalVault::find_pda(&mint); let (vault_eata, _) = EphemeralAta::find_pda(&vault, &mint);`
TS SDK: `const [vault] = deriveVault(mint); const [vaultEata] = deriveEphemeralAta(vault, mint);`). Private
transfers must stay on the TEE validator: if the
vault is elsewhere, hold the transfer until #171 is deployed or accept that a failed delivery can
strand funds, and never route it to a public validator. Confirm the deployed build (see [Deployment status](#deployment-status)) before you rely on refunds.

Who creates the recipient's base token account (#157):

- Only the sponsored private base→base route does. The queue sets the create-ATA flag on the one split
  it delivers first, and only when the rent PDA signs, as an optional 15th account. Create-ATA flag
  bits in caller instruction data are stripped.
- A direct ephemeral→base `DepositAndQueueTransfer` never creates it. A split addressed to an owner
  without one fails delivery and gets a refund attempt to the sender's existing base token account (subject to
  #158 and the #171 known issue above; the refund can fail permanently with `RefundPermanentlyFailed`). Refunds never create the sender's token account either.
- With a stealth pool that uses `splitAcrossKeys`, splits routed to keys after the first need an
  existing token account.

## Magic ATAs

A Magic ATA is a token account at the owner's **canonical ATA address** that exists only inside the
ER. The validator creates it through the Magic program (`CreateMagicAta`) before any base-layer
state exists, and marks it by setting `close_authority` to the rent sysvar
(`MAGIC_ATA_CLOSE_AUTHORITY`). Because of this, a private transfer can fund a recipient who has no
delegated eATA without the recipient ever appearing on base in cleartext.

- **ix `34` `DepositAndDelegateShuttleWithMergeToEncryptedDestination`** (base): shuttle
  setup, deposit, and delegate, with the destination owner and ATA carried only as encrypted
  post-delegation actions (80-byte ciphertexts each). On the ER, the first action runs ix `35`, and
  the second undelegates and closes the shuttle. On top of the sponsored-shuttle setup fee
  (`SPONSORED_SHUTTLE_DELEGATION_SETUP_LAMPORTS`: 3,000,000 lamports since #161, deployed on both
  clusters), it charges an extra flat 1,539,280 lamports for the ER-side Magic
  ATA creation and merge (0 when the program is built with `no-fees`).
- **ix `35` `MergeShuttleIntoMagicAta`** (ER only): fired as ix `34`'s decrypted action, never called
  directly. It idempotently creates the destination Magic ATA, then moves the whole shuttle wallet
  ATA balance into it.
- **ix `36` `EnsureMagicAtaDestination`** (ER only, no data): idempotently creates the destination
  as a Magic ATA, so a plain SPL transfer later in the same ER transaction can fund it.

A funded Magic ATA takes precedence over a base delegation of the same ATA, and the two merge only
after the Magic ATA has been drained through the shuttle. Read balances with
`getAccount(erConnection, ata)` as usual. Use `isMagicAtaTokenAccount` to tell the two apart before
choosing a withdrawal builder. TS helpers: `magicAtaAddress`, `createMagicAtaInstruction`,
`closeMagicAtaInstruction`, `isMagicAtaTokenAccount`, `ensureMagicAtaDestinationIx`, and
`depositAndDelegateShuttleWithMergeToEncryptedDestinationIx`. Rust SDK ≥ 0.17.1 has the same helpers
in `ephemeral_rollups_sdk::ephem`: `create_magic_ata_ix`, `close_magic_ata_ix`,
`is_magic_ata_token_account`, and `MAGIC_ATA_CLOSE_AUTHORITY`. The ER validator must support Magic
ATA materialization (magicblock-validator ≥ `v0.16.0`). If it does not, use
`legacyCleartextDestination: true`.

A Magic ATA cannot be committed or undelegated. Validator 1.1.1 rejects it with "is a Magic ATA and
cannot be committed or undelegated; use the shuttle withdrawal flow", so its balance leaves the ER
only through `withdrawSpl(..., { magicAtaSource: true })`.

### Rust CPI via `ephemeral-spl-api`

Depend on the upstream API crate — `ephemeral-spl-api`, in the `e-token-api/`
directory of the program repo. It is not on crates.io, so use a git dependency pinned to an exact
rev, preferably the deployed build so CPI layouts match the program:
`rev = "41476b7"` (see [Deployment status](#deployment-status)). The `v0.1.0` tag
(`ephemeral-spl-api@v0.1.0`) predates ix `37` (#147). Do not use an open-ended "at or after" pin:
`main` has since renamed the crate and its variants. The names below are those of revs before
`580fe65`, including `41476b7`. On `main`:

- #169 (`580fe65`) moved the crate to `interface/` as `ephemeral-spl-interface`
  (`ephemeral_spl_interface::…`) and renamed the `instructions` module to `args`.
- #120 (`77a00b2`) renamed long variants, e.g. ix `11` `InitializeShuttle`, `13` `DelegateShuttle`,
  `14` `AsyncShuttleClose`, `15` `SweepShuttleBalance`, `20` `AsyncLamportsTransfer`, `24`
  `AsyncShuttleTransfer`, `25` `AsyncQueuedPrivateTransfer`, `26` `AsyncShuttleWithdraw`, `28`
  `AsyncTransferQueueRefill`, `34` `AsyncDirectPrivateTransfer`, `35` `SweepShuttleBalanceToMagicAta`,
  `37` `AsyncShuttleWithdrawWithFee`, and their args structs (e.g. `AsyncDirectPrivateTransferArgs`,
  `AsyncLamportsTransferArgs`). #117 removed ix `31`.

The on-chain program is Pinocchio-based, but the API crate is framework-agnostic.
Use its exports instead of copying bytes:

- Program ID: `ephemeral_spl_api::ID`; delegation program:
  `ephemeral_spl_api::program::DELEGATION_PROGRAM_ID`.
- Discriminators: `ephemeral_spl_api::instruction::ESplInstruction` —
  `to_vec()` for no-arg instructions, `with_data(&args.encode()...)` for
  argument payloads.
- Args: `ephemeral_spl_api::instructions::{DepositArgs, WithdrawArgs,
  DelegateArgs, InitializeTransferQueueArgs, DepositAndQueueTransferArgs,
  AmountAndSaltArgs, DepositAndDelegateShuttleWithMergeToEncryptedDestinationArgs, ...}`
  (encoded via `wheels::layout::Encodable`).
- State + PDAs: `state::ephemeral_ata::EphemeralAta` (`find_pda(owner, mint)`,
  `seeds`, `signer_seeds`), `state::global_vault::GlobalVault`
  (`find_pda(mint)`), `state::transfer_queue::TransferQueue`.
- Errors: `EphemeralSplError`.

```rust
use ephemeral_spl_api::instruction::ESplInstruction;

// No-arg instruction
let data = ESplInstruction::InitializeEphemeralAta.to_vec();

// Amount payload (little-endian u64 after the discriminator)
let mut data = ESplInstruction::DepositSplTokens.to_vec();
data.extend_from_slice(&amount.to_le_bytes());
```

### Core Instruction Account Metas

Verify against `e-token/tests/` when wiring; `(w)` = writable, `(s)` = signer.

| Instruction | Accounts (in order) |
|---|---|
| `InitializeEphemeralAta` | eATA PDA (w), payer (s), owner, mint, system program |
| `InitializeGlobalVault` | vault PDA (w), payer (s), mint, vault eATA (w), vault token account (w), token program, ATA program, system program |
| `DepositSplTokens` | owner eATA (w), vault, mint, source token account (w), vault token account (w), owner authority (s), token program |
| `WithdrawSplTokens` | owner (s), owner eATA (w), vault, mint, vault token account (w), destination token account (w), token program |
| `DelegateEphemeralAta` | payer (s), eATA (w), owner program, delegation buffer (w), delegation record (w), delegation metadata (w), delegation program, system program |
| `CloseEphemeralAta` | owner (s), eATA (w), rent destination (w) |

`UndelegateEphemeralAta` (ix `5`) accepts an optional sixth account: the executing validator's
magic fee vault (writable). Pass it only when a program drives the undelegation through CPI and the
eATA owner is itself a delegated account (#136). The program requires that account to be owned by
the delegation program, and rejects a seventh account or a read-only vault. Wallet-signed REST/SDK
undelegations omit it.

The program exposes a much larger surface (shuttle flows, transfer queues,
sponsored lamports transfers, stealth pools, scheduled private transfers) —
consult the upstream repo's README and `e-token/tests/` at the pinned rev (`program/tests/` on
`main`) for those. Never call
the internal automation discriminators (196+, e.g. `UndelegationCallback`)
from an app program; they are callbacks fired by the delegation/magic programs.

### Low-Level TypeScript Builders

The SDK also exposes Model B client-side, mirroring the raw instructions
(module `instructions/ephemeral-spl-token-program`):

- PDAs: `deriveEphemeralAta(owner, mint)`, `deriveVault(mint)`,
  `deriveVaultAta(mint, vault)`, `deriveRentPda()`,
  `deriveLamportsPda(payer, destination, salt)`,
  `deriveShuttleEphemeralAta(owner, mint, shuttleId)`.
- Instructions: `initEphemeralAtaIx`, `initVaultIx`, `initVaultAtaIx`,
  `initRentPdaIx`, `depositSplTokensIx`, `delegateEphemeralAtaIx`,
  `withdrawSplIx`, `undelegateIx`, `mergeShuttleIntoAtaIx`,
  `depositAndDelegateShuttleWithMergeToEncryptedDestinationIx`, `ensureMagicAtaDestinationIx`,
  `lamportsDelegatedTransferIx` (see [lamports-topup.md](lamports-topup.md)),
  and eATA permission builders (`createEataPermissionIx`,
  `delegateEataPermissionIx`, `resetEataPermissionIx`,
  `undelegateEataPermissionIx`).
- State decoders: `decodeEphemeralAta`, `decodeGlobalVault`.

## Public Instruction Groups

The checked-in IDL or an old copied discriminator list can lag the program. Use the
`ESplInstruction` enum and tests at the rev you pin (`ephemeral_spl_api` at `41476b7`;
`ephemeral_spl_interface` on `main`, with the #120 names). The present public surface is
grouped as follows (discriminator `18` is unused; `196` and `201+` are internal callbacks/actions;
the public range ends at `37`). Every public instruction is deployed on devnet and mainnet. See
[Deployment status](#deployment-status).

| Group | Instructions | Typical use |
|---|---|---|
| Core balance | `0`–`5`, `10` | Initialize eATA/vault, deposit, withdraw, delegate, undelegate, close |
| PER permissions | `6`–`9` | Create, delegate, undelegate, or reset an eATA permission |
| Shuttle lifecycle | `11`, `13`–`15`, `24`–`26`, `32` | Single-use accounts for cross-layer deposit/merge/withdraw and permissionless recovery |
| Transfer queues | `12`, `16`, `17`, `19`, `27`, `28` | Initialize/delegate/grow/refill a queue and enqueue delayed transfers |
| Sponsored SOL | `20`, `23`, `33` | Fund delegated destinations, initialize the rent sponsor, and recover a stranded lamports PDA |
| Stealth pools | `21`, `22` | Ensure/delegate a pool and update its ER-local destination set |
| Private swap delivery | `29`–`31` | Schedule, execute, and clean up stash-based private transfer delivery |
| Magic ATA destinations | `34`–`36` | Encrypted-destination private base→ephemeral transfer; ER-side Magic ATA creation (see [Magic ATAs](#magic-atas)) |
| Gasless withdrawal | `37` | `WithdrawThroughDelegatedShuttleWithFee`: ix `26` with the delegated transfer queue appended and a trailing `fee: u64` (`0 < fee < amount`). In the same ER transaction it moves `fee` from the owner's ER balance into the queue's vault ATA, then withdraws `amount - fee` |

`35` and `36` execute only on the ER. `35` runs only as ix `34`'s post-delegation action. Ix `37` is
what the Payments API builds for `POST /v1/spl/withdraw` with `feeBalance: "ephemeral"`. TS SDK 0.17.3
has no builder for it.

High-level SDK/API helpers are the default because these instructions have exact ordered accounts,
encryption payloads, PDAs, and callback assumptions. Direct CPI is appropriate only when the product
requires orchestration the helper does not expose.

## Native SOL and WSOL

The SPL routes represent SOL with the native WSOL mint
`So11111111111111111111111111111111111111112`. The current Payments API prepares the owner's WSOL
ATA, transfers missing lamports into it, and syncs the account when a SOL deposit or supported private
base-source transfer lacks enough wrapped balance. It also tops up the rent PDA when required.

Current settlement behavior is route-sensitive:

- A legacy-builder (`idempotent: false`) API withdrawal appends a close of the owner's WSOL ATA so the
  withdrawn value returns as native SOL.
- A queued WSOL payout attempts native-lamport delivery when the recipient is a System Program account
  and the transfer can satisfy account-creation rent rules. Otherwise it preserves token delivery.
- Public swaps can request wrap/unwrap behavior, but the private-swap path rejects
  `nativeDestinationAccount`.

Always observe whether the chosen route delivered wallet lamports or WSOL. Do not model them as the
same balance, and do not promise direct native delivery without checking route eligibility.

## Recovery Map

| Incomplete state | Evidence | Recovery owner/action |
|---|---|---|
| Deposit/delegation transaction failed | Base signature/logs; source/vault/eATA unchanged | Rebuild from current accounts and deliberately select the appropriate deposit builder |
| Shuttle delegated but merge/cleanup incomplete | Router status plus shuttle metadata/eATA/wallet ATA | Use the current SDK/API shuttle merge or undelegate-and-close path; never guess seeds/account order |
| Shuttle already undelegated but funds/accounts remain | Base ownership plus nonzero shuttle eATA or wallet ATA | Public instruction `32` permissionlessly settles both balances to an owner-controlled token account and closes the shuttle accounts |
| Queue item scheduled but destination not credited | Missing payout callback/destination delta; queue item may already be gone | Follow group/client reference, callback logs, and automatic refund path; escalate after retry exhaustion |
| Ephemeral→base split to a recipient with no base token account | Delivery failed; refund expected at the sender's base token account | On a program with #158 a refund is attempted automatically, but it is not guaranteed: it can fail permanently after its retries (`RefundPermanentlyFailed`), and until #171 is deployed it only works when the queue's validator holds the mint's global vault (see the known issue in [Queued Private Settlement](#queued-private-settlement)). Confirm the sender's balance, and escalate with the group reference if it did not arrive. Without #158 and without the receipt permission pair, the refund callback is rolled back (`InvalidWritableAccount`); escalate with the group reference |
| Scheduled private-swap stash times out | Stash/stash ATA still funded; timeout callback result | Current instruction `30` refunds stash ATA balance to the user's ATA after timeout; reconcile cleanup via `31` |
| Sponsored lamports transfer stranded (post-delegation actions failed, PDA rescue-undelegated with the principal inside) | Lamports PDA `[b"lamports", payer, destination, salt]` is program-owned on base and holds more than rent | Permissionless ix `33` `CloseLamportsPda` (base only, data = `salt`) refunds the excess to the payer, returns rent to the rent PDA, and closes the PDA. A still-delegated PDA is rejected |
| Balance sits in a Magic ATA, not an eATA | `isMagicAtaTokenAccount` is true on the ER account | Withdraw with `withdrawSpl(..., { magicAtaSource: true })` (shuttle builder), not the legacy eATA path |
| eATA undelegated but withdrawal fails | Base owner restored; vault and destination balances unchanged | After confirming the commit, retry the legacy direct withdrawal with `idempotent: false` |
| Rent/fee sponsor depleted | Rent PDA or fee vault balance and failed action logs | Refill through the documented sponsor path, then retry only an idempotent operation |

Persist operation identifiers and every base/ER signature outside temporary group receipts. Group
receipts close after all callbacks, so they are execution coordination—not durable payment history.

---

## Implementation checklist

- **Check [Deployment status](#deployment-status) for the target cluster** before relying on a
  feature merged after the last deploy, and re-verify the deploy slot if the table is old.
- **Pin the same `validator` across a flow** — one ER transaction can only
  write accounts delegated to its own validator, and the transfer queue is
  scoped per `[mint, validator]`. Resolve it once via `getIdentity` on the ER
  endpoint and pass it to every `delegateSpl`. If you delegated unpinned
  (default config), confirm via router `getDelegationStatus` that all
  interacting accounts share the same `fqdn` first.
- **Treat `initVaultIfMissing` as builder-specific initialization** — inspect whether the shared vault
  exists. The shuttle deposit builder can use its initialization path; the legacy deposit builder may
  require later delegations to pass `false`. Do not promise an exactly-once call rule.
- **Fund the rent PDA before delegating** on fresh/local clusters — shuttle
  rent is sponsored from `deriveRentPda()`; an unfunded rent PDA fails the
  deposit flow.
- **One undelegate per transaction, per owner** — combining undelegations in
  one transaction is flaky.
- **Wait for every undelegation commit before withdrawing** — withdraw runs on
  base and requires the eATA to be program-owned again; racing a pending
  commit fails with `InvalidAccountOwner`. Use `GetCommitmentSignature` (TS SDK
  0.18.x, which reads both validator lines) on the ER signature and confirm that
  signature on the base connection, or on 0.20.x check every `waitForSettlement`
  receipt; then poll until the eATA's base owner is the eSPL program.
- **Blockhash must come from the connection you send to** — ER transactions
  need `erConnection.getLatestBlockhash()`; mixing endpoints produces
  blockhash-not-found or stale-state errors.
- **Scope `skipPreflight` narrowly** — preserve preflight for supported base delegation/deposit
  transactions. On the ER, `skipPreflight: true` does not skip a simulation: the transaction still
  executes and is recorded, but `sendTransaction` returns before execution and hides the error.
  Check the ER signature status and logs when you use it.
- **Choose each lifecycle builder deliberately** — the default withdrawal is a shuttle flow. The
  legacy flow is explicit `undelegateIx` on the ER, base confirmation of its commit, then
  `withdrawSpl(..., { idempotent: false })` on base. `undelegateIx` has no stored mode to match.
- **Verify balances against the right endpoint** — ER balances via the ER
  connection, base balances via the base connection; the other side is stale
  by design until commit.
- **Token vs Token-2022**: keep the token program consistent across mint,
  ATAs, vault, and CPIs.
- **Native SOL is represented as WSOL** — distinguish wallet lamports from the native-mint ATA and
  define who unwraps after withdrawal or delivery.
- **Private transfers settle later, not immediately** — the delay window controls
  eligibility for scheduling, not guaranteed completion. Do not assert destination
  balances right after sending; observe all split callbacks/destination credits or refund state.
- **Queue removal is not payout completion** — a ready item is popped when its action is scheduled.
  Reconcile with receipts, destination state, callbacks, and refunds.
- **Ephemeral→base recipients need a base token account** — the direct route never creates one. Until
  #171 is deployed, failed deliveries are refunded only on the validator that holds the mint's global
  vault; private transfers still stay on the TEE validator (see the known issue above). On a program without #158, build queued ephemeral→base transfers with TS SDK 0.18.x (0.20.x only on validator 2.0) or the Payments API
  (both add the receipt permission pair); a pre-check of the recipient's account is not a substitute, because it can be closed or frozen before delivery.
- **Do not mix models** — an app program in Model A should never derive eATA or
  vault PDAs; a Model B contract must not assume canonical-ATA balances exist
  on base layer.
