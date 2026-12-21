# TypeScript Frontend Setup

## Dependencies

SDK version example, verified 2026-12-14 against npm `0.18.2` (dist-tag `legacy`), the line that
reads both validator log formats. npm `latest` is `0.20.1`, the validator 2.x line, whose
`GetCommitmentSignature` throws on 1.x logs. Every public ER, devnet and mainnet, now runs 2.x
(`core 2.1.2`, checked 2026-12-14), so `@latest` also works against them; only a local 1.x
validator still needs 0.18.x. Keep the target repo's existing compatible package line unless the
task is an explicit migration; see [resources.md](resources.md#sdk-lines).

```json
{
  "dependencies": {
    "@coral-xyz/anchor": "0.32.1",
    "@magicblock-labs/ephemeral-rollups-sdk": "0.18.2",
    "@solana/web3.js": "^1.99.0"
  }
}
```

Changes from `0.15.x` to `0.17.3` in this package are additive: Magic ATA helpers, lookup-table size
calculation, and an optional `template` argument on `getAuthToken` (it must contain `{timestamp}`;
the TEE also requires `{pubkey}`). The 0.17.3 package depends on `@solana/web3.js ^1.98.0`.
`GetCommitmentSignature` in `0.18.0` reads both the 1.x log (`ScheduledCommitSent signature`) and the
2.0 outbox log; 0.17.x reads only the first and 0.20.x only the second (verified against captured
validator logs on 2026-11-19).

### `@solana/kit` codebases

`@magicblock-labs/ephemeral-rollups-kit` is the `@solana/kit` flavour of this SDK, published with
the same version numbers. `0.17.x` depends on `@solana/kit ^4`; `0.18.0` and `0.20.0` depend on
`^8`. It is not a drop-in replacement: `Connection.create(...)`
is async, and its `sendTransaction` defaults to `skipPreflight: true`, so pass
`skipPreflight: false` to keep preflight. As of 2026-11-13, fixes for escrow PDA derivation
(escrow top-ups fail with `InvalidSeeds`, PR #310), the `schedulePrivateTransfer` layout (fails with
`NotEnoughAccountKeys`, PR #311), and router writable-account lists that omit the fee payer (PR #308)
are open and unreleased. Keep the web3.js package for
Anchor TypeScript clients, which use web3.js anyway; use the kit package only in a codebase that is
already on `@solana/kit`, and avoid those three paths until a release includes the fixes.

## Imports

```typescript
import { AnchorProvider, Program, Wallet } from "@coral-xyz/anchor";
import {
  Connection,
  PublicKey,
  SolanaJSONRPCError,
  SolanaJSONRPCErrorCode,
  Transaction,
} from "@solana/web3.js";
import {
  DELEGATION_PROGRAM_ID,
  GetCommitmentSignature,
} from "@magicblock-labs/ephemeral-rollups-sdk";
// SDK 0.20.x only; 0.18.x does not export it, so add this line only on 0.20.x:
// import { waitForSettlement } from "@magicblock-labs/ephemeral-rollups-sdk";
```

## Dual Connections

```typescript
// One network setting drives the base RPC and the router, so they can never disagree.
// No default: a silent devnet fallback would pair mainnet code with devnet endpoints.
const NETWORK = process.env.SOLANA_NETWORK;
if (NETWORK !== "devnet" && NETWORK !== "mainnet") {
  throw new Error('Set SOLANA_NETWORK to "devnet" or "mainnet"');
}
const baseRpcEndpoint = process.env.SOLANA_RPC_ENDPOINT;
if (!baseRpcEndpoint) throw new Error(`Set SOLANA_RPC_ENDPOINT to a ${NETWORK} RPC URL`);
const baseConnection = new Connection(baseRpcEndpoint);

// Prove the RPC is on the network the router lookups use.
const GENESIS_HASH = {
  devnet: "EtWTRABZaYq6iMfeYKouRu166VU2xqa1wcaWoxPkrZBG",
  mainnet: "5eykt4UsFv8P8NJdTREpY1vzqKqZKvdpKuc147dw2N9d",
} as const;
if ((await baseConnection.getGenesisHash()) !== GENESIS_HASH[NETWORK]) {
  throw new Error(`SOLANA_RPC_ENDPOINT is not a ${NETWORK} RPC`);
}

// Build the base provider from the verified connection, never from separate config.
const wallet = new Wallet(keypair); // your payer Keypair
const baseProvider = new AnchorProvider(baseConnection, wallet, { commitment: "confirmed" });
const program = new Program<MyProgram>(idl, baseProvider); // your program's IDL and type

// The PDA must use the same seeds as the program's delegate context
// (delegation.md: [b"seed", uid, payer]).
const uid = "my-account";
const [pda] = PublicKey.findProgramAddressSync(
  [Buffer.from("seed"), Buffer.from(uid), wallet.publicKey.toBuffer()],
  program.programId,
);

// Router per network. getDelegationStatus is defined in "Check Delegation Status" below.
const ROUTER_ENDPOINTS = {
  devnet: "https://devnet-router.magicblock.app/",
  mainnet: "https://router.magicblock.app/",
} as const;

// Ephemeral rollup connection: the ER that holds this account, from the router's
// getDelegationStatus result.fqdn on the same network. No env or hard-coded fallback.
// The router has no ER for an account until it is delegated, so call this after the
// delegate transaction confirms; it polls briefly while the delegation propagates.
async function erConnectionFor(
  account: PublicKey,
  network: keyof typeof ROUTER_ENDPOINTS,
  timeoutMs = 30_000,
): Promise<Connection> {
  const deadline = Date.now() + timeoutMs;
  while (Date.now() < deadline) {
    const { fqdn } = await getDelegationStatus(account, network);
    if (fqdn) return new Connection(fqdn);
    await new Promise((resolve) => setTimeout(resolve, 1_000));
  }
  throw new Error("No ER endpoint: the router reports no ER for this account");
}

// Not at startup: a fresh account has no ER until its delegate transaction confirms.
// The Delegate section below calls this right after delegation.
```

## Transaction Flow Summary

| Action | Send To | Provider |
|--------|---------|----------|
| Initialize account | Base Layer | `provider` |
| Delegate | Base Layer | `provider` |
| Operations on delegated | Ephemeral Rollup | `providerER` |
| Commit (keep delegated) | Ephemeral Rollup | `providerER` |
| Undelegate | Ephemeral Rollup | `providerER` |

## Check Delegation Status

```typescript
type DelegationStatus = {
  isDelegated: boolean;
  fqdn?: string;
  delegationRecord?: {
    authority: string;
    owner: string;
    delegationSlot: number;
    lamports: number;
  };
};

// Pass the network explicitly so mainnet code never queries the devnet router.
// ROUTER_ENDPOINTS is declared with the connections above.
async function getDelegationStatus(
  account: PublicKey,
  network: keyof typeof ROUTER_ENDPOINTS,
): Promise<DelegationStatus> {
  const routerEndpoint = ROUTER_ENDPOINTS[network];
  const response = await fetch(routerEndpoint, {
    method: "POST",
    signal: AbortSignal.timeout(10_000),
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "getDelegationStatus",
      params: [account.toBase58()],
    }),
  });
  const body = await response.json();
  if (body.error) throw new Error(body.error.message);
  return body.result;
}

function baseOwnerShowsDelegated(accountOwner: PublicKey): boolean {
  return accountOwner.equals(DELEGATION_PROGRAM_ID);
}

const delegationStatus = await getDelegationStatus(pda, NETWORK);
const baseAccountInfo = await baseConnection.getAccountInfo(pda);
const baseOwnerIsDelegationProgram = baseAccountInfo
  ? baseOwnerShowsDelegated(baseAccountInfo.owner)
  : false;
```

Router `isDelegated: true` plus base ownership by the delegation program is
expected. Use `delegationStatus.fqdn` for ER reads and transactions; on that ER,
the account should be owned by the original program.

## Delegate Transaction (Base Layer)

```typescript
async function buildDelegateTx(payer: PublicKey, uid: string): Promise<Transaction> {
  const instruction = await program.methods
    .delegate(uid)
    .accounts({ payer })
    .instruction();

  const tx = new Transaction().add(instruction);
  tx.feePayer = payer;
  return tx;
}

// Send to BASE LAYER
const delegateTx = await buildDelegateTx(baseProvider.wallet.publicKey, uid);
const delegateSig = await baseProvider.sendAndConfirm(delegateTx, [], {
  commitment: "confirmed",
});

// Only now does the router know which ER holds the account.
const erConnection = await erConnectionFor(pda, NETWORK);
const erProvider = new AnchorProvider(erConnection, baseProvider.wallet, {
  commitment: "confirmed",
});
```

## Execute on Delegated Account (Ephemeral Rollup)

```typescript
let executeTx = await program.methods
  .myInstruction()
  .accountsPartial({ myAccount: pda })
  .transaction();

// Use the ephemeral rollup connection.
executeTx.feePayer = erProvider.wallet.publicKey;
executeTx.recentBlockhash = (await erConnection.getLatestBlockhash()).blockhash;
executeTx = await erProvider.wallet.signTransaction(executeTx);

const executeSig = await erProvider.sendAndConfirm(executeTx, []);
```

These examples preserve preflight. On the ER, preflight is not a simulation: the transaction
executes and is recorded either way, and `skipPreflight: true` only makes `sendTransaction` return
before execution, so the execution error is not returned. If you skip it, check the ER signature
status and logs.

## Undelegate Transaction (Ephemeral Rollup)

```typescript
async function buildUndelegateTx(payer: PublicKey, pda: PublicKey): Promise<Transaction> {
  const instruction = await program.methods
    .undelegate()
    // accountsPartial: the typed .accounts() rejects fixed-address accounts such as
    // magicProgram and magicContext, which Anchor resolves on its own.
    .accountsPartial({
      payer,
      myAccount: pda,
      magicProgram: new PublicKey("Magic11111111111111111111111111111111111111"),
      magicContext: new PublicKey("MagicContext1111111111111111111111111111111"),
    })
    .instruction();

  const tx = new Transaction().add(instruction);
  tx.feePayer = payer;
  return tx;
}

// Send to EPHEMERAL ROLLUP
const undelegateTx = await buildUndelegateTx(erProvider.wallet.publicKey, pda);
const undelegateSig = await erProvider.sendAndConfirm(undelegateTx, []);

// SDK 0.18.x: extract the base signature from the ER transaction/logs. This returns
// only the first receipt signature and does not confirm the base transaction.
// On 0.20.x use the waitForSettlement block below instead of these lines.
const commitTxHash = await GetCommitmentSignature(undelegateSig, erConnection);
// confirmTransaction resolves, not throws, when the transaction failed.
const { context, value } = await baseConnection.confirmTransaction(commitTxHash, "confirmed");
if (value.err) throw new Error(`Base settlement failed: ${JSON.stringify(value.err)}`);
const settledSlot = context.slot;

// Undelegation is done only when the base account is owned by your program again.
// Until then, do not treat funds or state as released. Ownership can flip in a later
// settlement transaction, so poll with a deadline instead of reading once. Reads must be
// at or after the settlement slot: a lagging RPC node can still return the owner the
// account had before it was delegated, which is the same program.
await waitForBaseOwner(pda, program.programId, settledSlot);

async function waitForBaseOwner(
  account: PublicKey,
  expectedOwner: PublicKey,
  minContextSlot: number,
  timeoutMs = 60_000,
): Promise<void> {
  const deadline = Date.now() + timeoutMs;
  while (Date.now() < deadline) {
    // Bound each RPC call too, so a stalled request cannot outlive the deadline.
    let timer: ReturnType<typeof setTimeout> | undefined;
    try {
      // getAccountInfoAndContext keeps the typed RPC error; getAccountInfo rewraps it as a plain Error.
      const { value: info } = await Promise.race([
        baseConnection.getAccountInfoAndContext(account, { commitment: "confirmed", minContextSlot }),
        new Promise<never>((_, reject) => {
          timer = setTimeout(() => reject(new Error("RPC timeout")), Math.max(deadline - Date.now(), 0));
        }),
      ]).finally(() => clearTimeout(timer));
      if (info?.owner.equals(expectedOwner)) return;
    } catch (error) {
      // A node that has not reached minContextSlot yet is behind, not wrong: retry it.
      const behind =
        error instanceof SolanaJSONRPCError &&
        error.code === SolanaJSONRPCErrorCode.JSON_RPC_SERVER_ERROR_MIN_CONTEXT_SLOT_NOT_REACHED;
      if (!behind) throw error;
    }
    await new Promise((resolve) => setTimeout(resolve, 2_000));
  }
  throw new Error(`${account.toBase58()} is not yet owned by ${expectedOwner.toBase58()} on base`);
}
```

On `0.20.x`, use `waitForSettlement(undelegateSig, erConnection)` instead, which returns one
`SettlementReceipt` per intent the ER transaction scheduled, and check every receipt before the
owner check above. Do not use the `0.20.x` `GetCommitmentSignature` for this: it returns the first
receipt's first signature without checking `result.errorMessage`.

```typescript
const receipts = await waitForSettlement(undelegateSig, erConnection);
if (receipts.length === 0) throw new Error("No settlement receipt for the undelegate transaction");
let settledSlot = 0;
for (const receipt of receipts) {
  if (receipt.result.errorMessage !== null || receipt.signatures.length === 0) {
    throw new Error(`Settlement failed: ${receipt.result.errorMessage ?? "no base signature"}`);
  }
  for (const signature of receipt.signatures) {
    const { context, value } = await baseConnection.confirmTransaction(signature, "confirmed");
    if (value.err) throw new Error(`Base settlement failed: ${JSON.stringify(value.err)}`);
    settledSlot = Math.max(settledSlot, context.slot);
  }
}
await waitForBaseOwner(pda, program.programId, settledSlot);
```

Since `0.17.1`, `GetCommitmentSignature` throws `Transaction failed; commitment was not scheduled`
when the ER transaction errored, instead of returning a signature from an earlier instruction's
log. Base settlement transactions are v1 transactions, and validator 2.0 changes the commit log
format; see the `GetCommitmentSignature` notes in
[delegation.md](delegation.md#implementation-checklist) before fetching or parsing them.

## Key Program IDs

```typescript
const DELEGATION_PROGRAM_ID = new PublicKey("DELeGGvXpWV2fqJUhqcF5ZSYMS4JTLjteaAMARRSaeSh");
const MAGIC_PROGRAM_ID = new PublicKey("Magic11111111111111111111111111111111111111");
const MAGIC_CONTEXT_ID = new PublicKey("MagicContext1111111111111111111111111111111");
const LOCALNET_VALIDATOR = new PublicKey("mAGicPQYBMvcYveUZA5F5UNNwyHvfYh5xkLS2Fr1mev");
```

## Localnet Requires Validator Identity

```typescript
// mb-stack binds 127.0.0.1, so match both loopback spellings (or pass the
// validator from explicit config instead of sniffing the URL).
const { hostname } = new URL(endpoint);
const isLocalnet = hostname === "localhost" || hostname === "127.0.0.1";
const remainingAccounts = isLocalnet
  ? [{ pubkey: LOCALNET_VALIDATOR, isSigner: false, isWritable: false }]
  : [];
```

## React Native Buffer Issues

Anchor's `program.account.xxx.fetch()` may fail in React Native. Manually decode:

```typescript
const accountInfo = await connection.getAccountInfo(pda);
const isDelegated = accountInfo.owner.equals(DELEGATION_PROGRAM_ID);
const data = manuallyDecodeAccount(accountInfo.data);
```
