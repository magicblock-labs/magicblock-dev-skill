# Private Payments API

The MagicBlock Private Payments API builds unsigned SPL token transactions for deposits, transfers,
withdrawals, swaps, and mint initialization across Solana and MagicBlock ERs. It also provides balance
queries and wallet challenge/login authentication for private reads and protected Private-ER routes.

The transaction-builder endpoints never sign as the user's wallet. They return a serialized transaction
for the caller to sign; gasless flows may already contain the configured sponsor's signature. After the
required user signatures are added, the client may submit directly to the declared RPC or use the API's
`POST /v1/transaction/send` endpoint.

**Base URL (mainnet):** `https://payments.magicblock.app`

**Hosted contract snapshot:** endpoint fields, routes, defaults, auth behavior, and fees below were
verified against the live `/doc` OpenAPI document (`SPL Private Payments API` `0.1.0`) on
**2026-10-20**, with the withdraw, challenge, and fee fields re-checked on **2026-11-13**. This
service is mutable. Re-fetch
`https://payments.magicblock.app/doc` before implementation and treat any field with no declared schema
default as unspecified rather than inferred. Exception: `exactOut` has no schema default, but the API
and SDK treat a missing value as `true` (unsigned builds decoded on 2026-11-19).

## Deployment status

One hosted deployment serves every network. Select the network per request with `cluster`
(`mainnet`, `devnet`, `mainnet-private`, `devnet-private`, or a custom base RPC URL).

**Privacy needs a `-private` cluster.** `mainnet` and `devnet` route to the public ER: unsigned
private transfer builds on 2026-11-19 named validator `MAS1Dt9…`, the public `as` / `devnet-as`
identity. Only `mainnet-private` and `devnet-private` route to the TEE (`MTEWGuqx…`). A
`visibility: "private"` transfer or private deposit on `mainnet` or `devnet` therefore runs on a
publicly readable ER. Pass a `-private` cluster on every call when privacy matters.

**Private swaps are different.** `POST /v1/swap/swap` has no `cluster` field, and its `validator`
defaults to `MAS1Dt9…`, the public `as` ER. A `visibility: "private"` swap therefore queues its delivery
on the public ER unless you set `validator` to the TEE validator identity (resolve it with router
`getRoutes` or `getIdentity` on the TEE endpoint). Set `validator` explicitly, and confirm that the swap
queue runs on that ER before you rely on it for privacy.

On 2026-10-20
everything on upstream `main` through #148 was live for both devnet and mainnet:

| Feature (upstream PR) | Live? | Evidence |
|---|---|---|
| eATA `delegation` object on balance endpoints (#135) | ✅ | `/doc` balance response schema |
| Gasless deposits and withdrawals (#140) | ✅ | `gasless` on `/v1/spl/deposit` and `/v1/spl/withdraw` |
| Magic ATA routes: private base→ephemeral emits ix `34`; private and public ephemeral→ephemeral with `initIfMissing` emits ix `36` (#127) | ✅ | Devnet builder responses decoded |
| Wallet-bound auth tokens and `403 TOKEN_IDENTITY_MISMATCH` (#127) | ✅ | `/doc` 403 responses |
| x402 / MPP merchant checkouts (#143) | ✅ | `/v1/x402/supported` lists `mainnet`, `mainnet-private`, `devnet`, `devnet-private` |
| `maxDelayMs` cap of 31 days (`2678400000`) for transfers and private swaps (#148) | ✅ | `2678400001` is rejected; `600001` is accepted |

Also live on 2026-11-13: `feeBalance: "ephemeral"` gasless withdrawals (#147, eSPL ix `37`, deployed on
both clusters). Devnet and mainnet both run program build `41476b7` (everything through #161), and
the API's `fees.lamports` reports the post-#161 setup fees. Neither cluster has #171, so failed
deliveries of queued transfers can strand funds off the mint's global-vault validator (see
[Queued private settlement](ephemeral-spl-token.md#queued-private-settlement)). Check the deployed
program before relying on a feature; see the program table in
[ephemeral-spl-token.md](ephemeral-spl-token.md#deployment-status).

## Contents

- [Deployment status](#deployment-status)
- [Authentication](#authentication)
- [Typical workflow](#typical-workflow)
- [Response and submission contract](#common-response-format)
- [SPL endpoints](#endpoints)
- [Swap endpoints](#get-v1swapquote)
- [Queued settlement and confirmation](#queued-settlement-and-confirmation)
- [Merchant checkouts (x402 / MPP)](#merchant-checkouts-x402--mpp)
- [MCP endpoint](#mcp-endpoint)

## Authentication

Endpoints that read private data inside the Private Ephemeral Rollup require a bearer token issued by a wallet challenge/login flow:

1. `GET /v1/spl/challenge?pubkey=<wallet>&cluster=<mainnet-private|devnet-private>` — returns a `challenge` string
2. The wallet signs the challenge
3. `POST /v1/spl/login` with `{ pubkey, challenge, signature, cluster }` — returns a `token`
4. Pass `Authorization: Bearer <token>` on:
   - `GET /v1/spl/private-balance` (**required**)
   - `POST /v1/spl/stealth-pool` (**required**)
   - `POST /v1/spl/transfer` (**optional** — only when the request needs to connect to the Private Ephemeral Rollup)
   - `POST /v1/spl/withdraw` (**optional** — when the withdrawal reads a private ER balance)
   - `POST /v1/spl/undelegate-ephemeral-ata` (**optional** — route-dependent when the request uses the Private Ephemeral Rollup)
   - `POST /v1/transaction/send` (**optional** — required when submitting/confirming through an authenticated private ER)

The auth service runs only on the TEE validators. Use a `-private` cluster for the challenge, the
login, and every gated request, and keep the whole flow on that cluster, because tokens are scoped
per validator. Without a `-private` cluster, `/v1/spl/challenge` returns a challenge prefixed with
`MOCK:`. That challenge cannot be used for real private reads.

Tokens are bound to the wallet that signed the challenge. `login` issues `{pubkey}.{token}`, and only
the inner token is forwarded to the ER. Address-scoped endpoints (private balance, shielded-source
transfer, withdraw, eATA undelegation) reject a token issued for a different wallet with
`403 TOKEN_IDENTITY_MISMATCH`. Treat the whole token as an opaque bearer string.

## Typical Workflow

```
1. GET  /health                      Health check
2. POST /v1/spl/initialize-mint      One-time per mint+validator
3. GET  /v1/spl/challenge            Get challenge to sign (read-private flows)
4. POST /v1/spl/login                Exchange signed challenge for bearer token
5. POST /v1/spl/deposit              Deposit to ER → sign → send to "base"
6. GET  /v1/spl/private-balance      Check ER balance (auth required)
7. POST /v1/spl/stealth-pool         Initialize a stealth handle (auth required)
8. POST /v1/spl/transfer             Public or private transfer (auth when Private ER is used)
9. POST /v1/spl/undelegate-ephemeral-ata  Build eATA undelegation (auth when Private ER is used)
10. GET  /v1/swap/quote              Quote a swap between two mints
11. POST /v1/swap/swap               Build swap (public or private)
12. POST /v1/spl/withdraw            Build withdrawal → sign
13. POST /v1/transaction/send        Submit a signed builder response to its declared RPC
14. GET  /v1/spl/balance             Check base balance
```

## Common Response Format

SPL transaction-building endpoints (`deposit`, `transfer`, `withdraw`, `initialize-mint`, eATA
undelegation, and stealth-pool setup) use this common response shape:

```json
{
  "kind": "deposit" | "withdraw" | "transfer" | "initializeMint" | "undelegateEphemeralAta" | "stealthPool",
  "version": "legacy" | "v0",
  "transactionBase64": "<base64-encoded unsigned transaction>",
  "sendTo": "base" | "ephemeral",
  "sendRpcEndpoint": "<exact ER RPC when sendTo is ephemeral>",
  "from": "base" | "ephemeral",
  "recentBlockhash": "<blockhash>",
  "lastValidBlockHeight": 284512337,
  "instructionCount": 3,
  "requiredSigners": ["<pubkey>"],
  "validator": "<pubkey>",
  "fees": { "lamports": "0", "tokens": "0" }
}
```

Private `base → base` transfers may return `version: "v0"` when a useful lookup table is configured (set `legacy: true` to force a legacy transaction). All other flows return `legacy`.

The client must:
1. Deserialize `transactionBase64`
2. Decode and verify the server-built transaction against the user's intent before signing: program
   IDs, fee payer, signer set, destinations, amounts, and any fee transfers. Reject anything
   unexpected. Upstream `api/src/payments/client.ts` (`paymentTransaction`) does this for checkout
   payments. For a private deposit, transfer, or swap, also check placement now, before signing: the
   validator checks under [Constraints and defaults](#constraints-and-defaults), and the submission
   target, derived from your own request rather than the response. A private transfer with
   `fromBalance: "ephemeral"` goes to the ER; every other private transfer, every private swap, and
   every private deposit goes to base. Reject a response whose `sendTo` differs, and reject any `sendRpcEndpoint` on a base
   target (the API itself rejects that combination). For an ER target, `sendRpcEndpoint` must be
   exactly the TEE endpoint pinned in your own config
   (`https://mainnet-tee.magicblock.app` or `https://devnet-tee.magicblock.app`). Do not trust an
   endpoint because the server returned it, or because it answers `getIdentity` with the TEE identity:
   any server can return that string. Confirm the source token account is delegated to the TEE
   identity (router `getDelegationStatus`). For a private deposit, if the owner's eATA is already
   delegated, it must be delegated to the TEE identity, or the deposit lands on that other ER. If any
   check fails, do not sign.
   Check the recipient wherever it is in cleartext: ephemeral→base passes it as an account of
   `depositAndQueueTransferIx`, and ephemeral→ephemeral transfers to its token account. Routes that
   carry it as `encryptedDestination` instead (for example private base→ephemeral ix `34` and ix `29`
   swaps) cannot be checked in a server-built transaction: a builder can swap the ciphertext and keep
   every visible field correct. For those routes, when you do not run or trust the builder, build the
   transaction yourself with the TS SDK, which encrypts the destination on the client. For private swaps, either
   build ix `29` yourself with the SDK's `schedulePrivateTransferIx` (it also encrypts the destination
   on the client) and append it to the swap transaction, or use only an API deployment you trust with
   the recipient.
   Private swaps also differ in shape: the response carries `swapTransaction` and diagnostic
   `privateTransfer` metadata, without `sendTo` or `requiredSigners`. Deserialize `swapTransaction`,
   check its fee payer and signers are the user's wallet (plus `payer` if you set one: for private
   swaps it defaults to `userPublicKey`, and a different `payer` must be a key you control, because it
   signs the stash ATA creation), check the ix `29` validator argument is the
   TEE identity, then sign with the user's wallet (and with `payer`, if different) and submit it
   yourself over your own base RPC.
3. Sign with each key in `requiredSigners`
4. Send to the target checked in step 2: base through your own base RPC, ER through the
   `sendRpcEndpoint` checked there (for private routes, the pinned TEE endpoint). Submit private
   deposits, transfers, and swaps yourself over those connections, not through `POST /v1/transaction/send`:
   that relay picks the RPC server-side, so your endpoint check would not bind it. Public routes may submit directly or call
   `POST /v1/transaction/send` with the signed transaction.

`from` is transfer-specific. Builder responses share `fees` (operation fees, excluding network fees
and rent; may be omitted) and include `sendRpcEndpoint` whenever `sendTo` is `ephemeral`. Fee strings
are in lamports or token base units and return `"0"` when not charged. Do not calculate user totals from `amount` alone when fees are present.

The `/v1/swap/swap` endpoint has its own response shape (see Swap section).

## Error Responses

**400 (Build/Query error):**
```json
{ "error": { "code": "<string>", "message": "<string>", "details": {} } }
```

Common 400 codes: `MISSING_AUTH_TOKEN`, `UNSUPPORTED_TRANSFER_ROUTE`.

**422 (Validation error):**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "<string>",
    "issues": [{ "code": "<string>", "message": "<string>", "path": ["field"] }]
  }
}
```

## Endpoints

### GET /health

Returns `{ "status": "ok" }`.

---

### POST /v1/transaction/send

Submit a **signed** serialized transaction to the target returned by a builder endpoint. Send
`transactionBase64`, `sendTo`, and the builder's `sendRpcEndpoint` when targeting an ER. To request
confirmation, send `confirm: true` together with the returned `recentBlockhash` and
`lastValidBlockHeight`.

An ephemeral transaction sent without `cluster` or `sendRpcEndpoint` goes to the rollup it was built
for; when the API cannot match it to one it returns `502`. Private routes should not use this relay
at all (see the client steps above).

The response includes `signature`, `confirmed`, `confirmationRpcEndpoint`, and
`confirmationRequiresAuthToken`. If confirmation requires auth, pass the bearer token as a header;
never log or persist a tokenized RPC URL.

---

### GET /v1/spl/challenge

Generate a challenge string for a wallet to sign as part of the login flow.

**Query params:**

| Field | Type | Required | Description |
|---|---|---|---|
| pubkey | string (pubkey) | Yes | Wallet that will read private data |
| cluster | string | No | Not auto-routed: pass `"mainnet-private"` or `"devnet-private"` for a real challenge (see [Authentication](#authentication)); other values, or omitting it, return a `MOCK:` challenge |

```json
{ "challenge": "1234567890" }
```

---

### POST /v1/spl/login

Exchange a wallet-signed challenge for a bearer token.

| Field | Type | Required | Description |
|---|---|---|---|
| pubkey | string (pubkey) | Yes | The wallet that signed the challenge |
| challenge | string | Yes | Challenge string returned by `/v1/spl/challenge` |
| signature | string | Yes | Wallet signature over the challenge |
| cluster | string | No | Not auto-routed: pass the same `-private` cluster as the challenge |

```json
{ "token": "1234567890" }
```

Returns `403` if signature verification fails.

---

### POST /v1/spl/initialize-mint

Build an unsigned base-chain transaction that initializes and delegates a validator-scoped transfer queue for a mint. One-time setup per mint+validator pair.

| Field | Type | Required | Description |
|---|---|---|---|
| payer | string (pubkey) | Yes | Transaction fee payer |
| mint | string (pubkey) | Yes | SPL mint address |
| cluster | string | No | Cluster selection |
| validator | string (pubkey) | No | Validator override |

Response extends the standard format with:
- `transferQueue`: pubkey of the created transfer queue
- `rentPda`: pubkey of the rent PDA

---

### GET /v1/spl/is-mint-initialized

Check whether a mint has a validator-scoped transfer queue on the ephemeral RPC.

**Query params:** `mint` (required), `cluster` (optional), `validator` (optional)

```json
{
  "mint": "<pubkey>",
  "validator": "<pubkey>",
  "transferQueue": "<pubkey>",
  "initialized": true
}
```

---

### POST /v1/spl/deposit

Deposit SPL tokens from Solana into an ephemeral rollup.

| Field | Type | Required | Description |
|---|---|---|---|
| owner | string (pubkey) | Yes | Wallet address |
| amount | integer (>=1) | Yes | Base-unit token amount |
| cluster | string | No | `"mainnet"`, `"devnet"`, `"mainnet-private"`, `"devnet-private"`, or custom RPC URL. When omitted, routes to the rollup that already holds the owner's balance, else mainnet (#183). Pass it explicitly |
| mint | string (pubkey) | No | Defaults to USDC (mainnet: `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, devnet: `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`) |
| validator | string (pubkey) | No | Defaults to ephemeral RPC identity via `getIdentity`, else the public `MAS1…` ER (see [Constraints and defaults](#constraints-and-defaults)). For private deposits pass the TEE identity and check the built transaction delegates to it before signing |
| initIfMissing | boolean | No | Initialize the owner's eATA when missing |
| initVaultIfMissing | boolean | No | Auto-initialize vault if missing |
| initAtasIfMissing | boolean | No | Auto-initialize ATAs if missing |
| idempotent | boolean | No | Per-request selector for the default shuttle deposit builder (`true`) or legacy deposit builder (`false`) |
| private | boolean | No | Defaults to `true`; add the private eATA permission instruction when enabled |
| gasless | boolean | No | Defaults to `false`. See [Gasless deposits and withdrawals](#gasless-deposits-and-withdrawals) |

```json
{
  "owner": "3rXKwQ1kpjBd5tdcco32qsvqUh1BnZjcYnS5kYrP7AYE",
  "amount": 1,
  "initIfMissing": true,
  "initVaultIfMissing": true,
  "initAtasIfMissing": true,
  "idempotent": true,
  "private": true,
  "cluster": "mainnet-private",
  "validator": "MTEWGuqxUpYZGFJQcp8tLN7x5v9BSeoFHYWQQ3n3xzo"
}
```

---

### POST /v1/spl/transfer

Transfer SPL tokens publicly or privately through an ephemeral rollup.

**Optional header:** `Authorization: Bearer <token>` — required only when the request needs to connect to the Private Ephemeral Rollup.

| Field | Type | Required | Description |
|---|---|---|---|
| from | string (pubkey) | Yes | Sender address |
| to | string (pubkey or initialized stealth handle) | Yes | Recipient owner or exact stealth handle |
| mint | string (pubkey) | Yes | SPL mint address |
| amount | integer (>=0) | Yes | Base-unit amount. Zero is reserved for supported private base→ephemeral setup flows; ordinary value transfers should be positive |
| visibility | `"public"` \| `"private"` | No | Defaults to `"private"`. TEE privacy also needs a `-private` `cluster` |
| fromBalance | `"base"` \| `"ephemeral"` | No | Source balance location; set it explicitly |
| toBalance | `"base"` \| `"ephemeral"` | No | Destination balance location; set it explicitly |
| cluster | string | No | Cluster selection |
| validator | string (pubkey) | No | Validator override |
| initIfMissing | boolean | No | Initialize the relevant eATA when missing |
| initAtasIfMissing | boolean | No | Auto-initialize ATAs |
| initVaultIfMissing | boolean | No | Auto-initialize vault when requested |
| memo | string | No | Appends a Memo Program instruction with this UTF-8 message |
| minDelayMs | string (numeric) | No | Private only. Min delay in ms. Defaults to `"0"` |
| maxDelayMs | string (numeric) | No | Private only. Max delay. Defaults to `"0"` or `minDelayMs` |
| clientRefId | string (numeric) | No | Private only. Encrypted client reference ID for confirming a payment |
| split | integer (1-15) | No | Private only. Split into N sub-transfers. Defaults to 1. Cannot exceed `amount` |
| exactOut | boolean | No | Private fee policy: `true` deducts fees from sender; `false` deducts them from recipient amount. The live schema declares no default, but omitted means `true` |
| platformFeeBps | integer (0-10000) | No | Token-denominated platform fee supported only for base-source transfers |
| platformFeeAccount | string (token account pubkey) | When fee > 0 | Initialized token account for the transferred mint |
| gasless | boolean | No | When `true`, the API uses the configured sponsor as fee payer and prepends a relay-fee token transfer to the sponsor ATA |
| legacy | boolean | No | Force a legacy transaction (skip lookup-table compilation). Defaults to `false` |

```json
{
  "from": "3rXKwQ1kpjBd5tdcco32qsvqUh1BnZjcYnS5kYrP7AYE",
  "to": "Bt9oNR5cCtnfuMmXgWELd6q5i974PdEMQDUE55nBC57L",
  "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
  "amount": 1000000,
  "visibility": "private",
  "cluster": "mainnet-private",
  "validator": "MTEWGuqxUpYZGFJQcp8tLN7x5v9BSeoFHYWQQ3n3xzo",
  "fromBalance": "base",
  "toBalance": "base",
  "initIfMissing": true,
  "initAtasIfMissing": true,
  "initVaultIfMissing": false,
  "memo": "Order #1042",
  "minDelayMs": "0",
  "maxDelayMs": "0",
  "clientRefId": "42",
  "split": 1,
  "gasless": true
}
```

Supported routes in the current SDK-backed API are public base→base, public
ephemeral→ephemeral, and private base→base, base→ephemeral, ephemeral→ephemeral, or
ephemeral→base. Other combinations return `UNSUPPORTED_TRANSFER_ROUTE`.

Private base→ephemeral builds ix `34`. The recipient travels only in encrypted post-delegation
actions and is credited in a **Magic ATA** that exists only inside the ER, so the destination never
appears on base in cleartext. With `initIfMissing`, ephemeral→ephemeral transfers prepend ix `36`
(`EnsureMagicAtaDestination`) so a recipient without an ER token account can still be funded.
Zero-amount setup transfers and native SOL stay on the legacy cleartext route. See
[ephemeral-spl-token.md](ephemeral-spl-token.md#magic-atas).

Only private base→base settlement creates a missing recipient token account on base (for the first
delivered split). A private ephemeral→base split to an owner without a base token account gets a refund attempt
to the sender's existing base token account instead. The refund is not guaranteed: it can fail
permanently after its retries (`RefundPermanentlyFailed`), so reconcile the sender's balance; refunds never create that account, so the sender
must keep one for the mint. On a program without eSPL #158 (mainnet before its 2026-11-20 upgrade),
the refund of a transfer queued without the receipt permission pair is rolled back; the API and TS
SDK ≥ 0.18.0 add the pair. Until eSPL #171 is deployed, a queued transfer on a validator other than the
one holding the mint's global vault is not refunded when delivery fails, so its funds can strand
(router `getDelegationStatus` on the global vault's eATA shows which validator holds it). A private
transfer must still queue on the TEE validator. If the vault sits on a different validator, never move
a private transfer to that validator to keep refunds working: hold it until #171 is deployed, or send it
on the TEE knowing a failed delivery can strand funds. Confirm the deployed build before relying on
refunds. With a `splitAcrossKeys` stealth pool, keys after the first need an existing
token account. See [ephemeral-spl-token.md](ephemeral-spl-token.md#queued-private-settlement).

The live request schema accepts `amount: 0` for specific private base→ephemeral setup/delegation flows;
do not generalize zero as a meaningful payment amount for other routes.

Every private base→base transfer also pays a 0.1% (10 bps) fee in the transferred token
(`PRIVATE_TRANSFER_FEE_BASIS_POINTS = 10`, eSPL ix `25`). With `exactOut: true`, the default, the
recipient receives `amount` and the sender pays the fees in addition: a 1,000,000-unit transfer
returns `fees.tokens: "1000"` and moves 1,001,000 out of the sender's token account (verified
2026-11-19). That debit is without gasless mode: with `gasless: true`, as in the example above, the sender also pays the 0.2 USDC/USDT relay fee (200,000 base units) to the sponsor. A sender balance check of `amount` alone fails. With `false`, the fees are deducted from
the recipient amount. Gasless mode (eSPL API #184) requires a configured sponsor (otherwise
`503`), an approved stablecoin mint (mainnet USDC/USDT or devnet USDC), a `mainnet`/`devnet` cluster
(private ones included; a custom RPC URL is rejected), at least 0.5 USDC/USDT, and a sender or owner
other than the sponsor. It charges a 0.2 USDC/USDT relay fee. Rejections are `400`
`INVALID_GASLESS_<TRANSFER|DEPOSIT|WITHDRAW>_<AMOUNT|MINT|CLUSTER|OWNER>`. If a transfer's `from`
is an off-curve PDA owner, gasless mode is ignored (no sponsor is used); deposits and withdrawals
reject an off-curve owner (`_OWNER`), as does a gasless owner equal to the sponsor. When the sponsor
is not signing the request (no gasless), its address cannot be the fee payer or any instruction
account (`400 INVALID_SPONSOR_ACCOUNT`).

For a stealth handle destination, first initialize it through `POST /v1/spl/stealth-pool`. Handle bytes
are exact and case-sensitive; the service does not trim, lowercase, or normalize them. A handle may map
to one to ten destination owners, with optional split distribution. Handle transfers are private
base→base flows: set `visibility`, `fromBalance`, and `toBalance` explicitly rather than relying on
undeclared balance-location defaults. Stealth-pool initialization requires bearer authorization. Treat
pool authority, rotation, ER update completion, and user-visible canonicalization as product security
decisions.

---

### POST /v1/spl/withdraw

Withdraw SPL tokens from an ephemeral rollup back to Solana.

| Field | Type | Required | Description |
|---|---|---|---|
| owner | string (pubkey) | Yes | Wallet address |
| mint | string (pubkey) | Yes | SPL mint on Solana |
| amount | integer (>=1) | Yes | Base-unit amount |
| cluster | string | No | Cluster selection |
| validator | string (pubkey) | No | Validator override |
| initIfMissing | boolean | No | Initialize the owner's eATA when missing |
| initAtasIfMissing | boolean | No | Auto-initialize ATAs |
| escrowIndex | integer (>=0) | No | Escrow index |
| idempotent | boolean | No | Per-request selector for the default shuttle withdrawal builder (`true`) or legacy direct withdrawal builder (`false`) |
| gasless | boolean | No | Defaults to `false`. See [Gasless deposits and withdrawals](#gasless-deposits-and-withdrawals) |
| feeBalance | `"base"` \| `"ephemeral"` | No | Defaults to `base`. With `gasless: true` and `ephemeral`, the relay fee is taken from the ER balance (eSPL ix `37`). Requires the shuttle flow |

When the owner's ER balance is held in a Magic ATA, the withdraw builder detects it, skips the eATA
init/delegate instructions, and closes the Magic ATA after shuttle settlement.

```json
{
  "owner": "3rXKwQ1kpjBd5tdcco32qsvqUh1BnZjcYnS5kYrP7AYE",
  "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
  "amount": 1000000,
  "idempotent": true
}
```

### Gasless deposits and withdrawals

Add `"gasless": true` to a deposit or withdrawal to make the configured sponsor pay transaction fees
and instruction payer costs. The response still has `sendTo: "base"` and already carries the
sponsor's signature, so the owner adds their signature without changing the message or blockhash.

- Supported mints: mainnet and `mainnet-private` USDC or USDT, and devnet and `devnet-private` USDC
  (`4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`). Custom clusters and off-curve owners are rejected.
- `amount` must be at least `500000` (0.5 tokens). A relay fee of `200000` (0.2 tokens) is charged
  upfront from the owner's **existing base-chain ATA** by default. Depositing 1 USDC needs 1.2 USDC on
  base. Withdrawing 1 USDC the default way needs 0.2 USDC on base plus 1 USDC on the ER.
- A withdrawal can instead take the fee from the ER balance with `"feeBalance": "ephemeral"` (#147).
  The owner then needs no SOL, tokens, or ATA on base: the sponsor creates the base ATA, the program
  moves the fee into the mint's transfer-queue vault in the same ER transaction (ix `37`), and the
  owner receives `amount - 200000`. It requires the shuttle flow (`idempotent` omitted or `true`) and a
  readable ER balance of at least `amount`. Otherwise the API returns `INSUFFICIENT_EPHEMERAL_BALANCE`,
  or `INVALID_GASLESS_WITHDRAW_FEE_BALANCE` without `gasless` or with `idempotent: false`. Each
  request uses its own shuttle. A request whose amount the ER balance no longer covers when it runs
  fails in the ER and leaves the balance untouched.
- Responses report `fees.tokens: "200000"` and `fees.lamports` (sponsor-paid shuttle delegation, or
  `"0"` with `idempotent: false`). Neither figure includes network fees or rent. Both clusters charge
  3,000,000 lamports for shuttle setup since eSPL #161, and the API reports that value. If they ever
  disagree, treat the program constants as the source of truth.
- On shuttle flows the relay fee is collected when the base transaction succeeds. With
  `"feeBalance": "ephemeral"` it is instead collected by ix `37` in the ER transaction, so record the
  fee only after that ER transaction executes, not when the base transaction lands. Either way, a later
  settlement failure does not refund it automatically.
- If the sponsor is unavailable, the API returns `503`.

---

### GET /v1/spl/balance

Get the base-chain SPL token balance for an address. Reads the owner's ATA on the base RPC.

**Query params:**

| Field | Type | Required | Description |
|---|---|---|---|
| address | string (pubkey) | Yes | Owner wallet pubkey |
| mint | string (pubkey) | Yes | SPL mint pubkey |
| cluster | string | No | Cluster selection |

```json
{
  "address": "<pubkey>",
  "mint": "<pubkey>",
  "ata": "<pubkey>",
  "location": "base",
  "balance": "1000000",
  "delegation": {
    "status": "delegated",
    "validator": "MAS1Dt9qreoRMQ14YQuhg8UTZMMzDdKhmkZMECCzk57",
    "endpoint": "https://..."
  }
}
```

`balance` is a base-unit string. `delegation` (optional) comes from the base-layer delegation record
of the owner's eATA. `status` is `delegated` or `undelegated`. `validator` is present when the eATA is
delegated. `endpoint` appears only when it can be resolved statically (TEE validators), because no
router call is made. Check `validator` before you send a base-layer payment, so that a recipient on
another ER is refused or re-routed before funds move. `/v1/spl/private-balance` returns the same
object.

---

### GET /v1/spl/private-balance

Get the ephemeral-rollup SPL token balance for an address. Reads the owner's ATA on the ephemeral RPC.

**Required header:** `Authorization: Bearer <token>` (from `/v1/spl/login`)

**Query params:** same as `/v1/spl/balance` (`address`, `mint`, optional `cluster`).

Response has `"location": "ephemeral"`. Returns `400 MISSING_AUTH_TOKEN` if the header is absent,
`balance: "0"` with `delegation: { status: "undelegated" }` when the eATA is not delegated, and
`400 EATA_DELEGATED_ELSEWHERE` when it is delegated to a validator other than this rollup's.

---

### GET /v1/swap/quote

Get a swap quote between two SPL mints. Proxies the configured Triton Metis Swap API. The quote response can be passed as-is into `POST /v1/swap/swap`.

**Query params:**

| Field | Type | Required | Description |
|---|---|---|---|
| inputMint | string (pubkey) | Yes | Input token mint |
| outputMint | string (pubkey) | Yes | Output token mint |
| amount | string (numeric) | Yes | Raw amount before decimals |
| slippageBps | integer | No | Slippage in basis points |
| swapMode | `"ExactIn"` \| `"ExactOut"` | No | Defaults to `ExactIn` |
| dexes | string | No | Comma-separated DEX labels to include |
| excludeDexes | string | No | Comma-separated DEX labels to exclude |
| restrictIntermediateTokens | boolean | No | Restrict intermediates to a stable set |
| onlyDirectRoutes | boolean | No | Single-hop only |
| asLegacyTransaction | boolean | No | Request legacy-compatible route |
| platformFeeBps | integer | No | Platform fee in bps |
| maxAccounts | integer | No | Approximate max account budget |
| instructionVersion | `"V1"` \| `"V2"` | No | Instruction format |
| dynamicSlippage | boolean | No | Compatibility flag |
| forJitoBundle | boolean | No | Exclude routes incompatible with Jito bundles |
| supportDynamicIntermediateTokens | boolean | No | Allow dynamic intermediate selection |

The response is a Jupiter-style quote containing fields such as `inputMint`, `inAmount`, `outputMint`,
`outAmount`, `otherAmountThreshold`, `swapMode`, `slippageBps`, `priceImpactPct`, and `routePlan`. Pass
the complete response as `quoteResponse` to `/v1/swap/swap`.

---

### POST /v1/swap/swap

Build an unsigned swap transaction from a quote.

**Visibility modes:**

- **`visibility: "public"`** (default) — passes the request and response through Jupiter/Metis.
- **`visibility: "private"`** — routes Jupiter's output to a program-owned stash ATA derived from
  `(userPublicKey, quoteResponse.outputMint)`, prepends an idempotent ATA creation, and appends a
  `schedule_private_transfer` instruction for a one-shot Hydra crank. The crank invokes the on-chain
  private-transfer flow to deliver the tokens to `destination` under the requested delay/split policy.

| Field | Type | Required | Description |
|---|---|---|---|
| userPublicKey | string (pubkey) | Yes | Wallet that will sign the swap |
| quoteResponse | object | Yes | Quote response from `/v1/swap/quote` |
| visibility | `"public"` \| `"private"` | No | Defaults to `"public"` |
| destination | string (pubkey) | If private | Final private-transfer recipient |
| minDelayMs | string (numeric) | If private | Min delay in ms |
| maxDelayMs | string (numeric) | If private | Max delay in ms. Must be ≤ 2678400000 (31 days) |
| split | integer (1-14) | If private | Number of queue splits |
| clientRefId | string (numeric) | No | u64 correlation id attached to each split |
| validator | string (pubkey) | No | Defaults to `MAS1Dt9qreoRMQ14YQuhg8UTZMMzDdKhmkZMECCzk57` (public `as` ER). There is no `cluster` field: set the TEE validator here for a private swap |
| payer | string (pubkey) | No | Optional fee payer override; defaults to `userPublicKey`. A different `payer` must also sign |
| wrapAndUnwrapSol | boolean | No | Wrap/unwrap native SOL when needed |
| useSharedAccounts | boolean | No | Allow shared accounts for routing |
| feeAccount | string (pubkey) | No | Token account to collect platform fees |
| destinationTokenAccount | string (pubkey) | No | Output token account. Server-controlled when `visibility="private"` — must match the derived stash ATA or returns `400` |
| asLegacyTransaction | boolean | No | Not allowed when `visibility="private"` |
| dynamicComputeUnitLimit | boolean | No | Auto compute unit limit |
| computeUnitPriceMicroLamports | integer | No | Exact compute unit price |
| prioritizationFeeLamports | integer \| object | No | Priority fee config |
| nativeDestinationAccount | string (pubkey) | No | Native SOL output account for supported public swaps; rejected for private swaps |
| trackingAccount | string (pubkey) | No | Public key used for downstream tracking |
| skipUserAccountsRpcCalls | boolean | No | Skip extra RPC checks for user accounts |
| dynamicSlippage | boolean | No | Allow the upstream builder to overwrite slippage |
| blockhashSlotsToExpiry | integer (>=0) | No | Number of slots until the transaction blockhash expires |
| positiveSlippage | object `{ bps: integer >=0, feeAccount?: string }` | No | Positive-slippage configuration; `bps` is required and `feeAccount` is optional |

**Public response:**
```json
{
  "swapTransaction": "<base64 unsigned transaction>",
  "lastValidBlockHeight": 318120000
}
```

**Private response** (adds diagnostic `privateTransfer` block):
```json
{
  "swapTransaction": "<base64 unsigned v0 transaction with appended ATA-create + schedule_private_transfer>",
  "lastValidBlockHeight": 318120000,
  "privateTransfer": {
    "stashAta": "<pubkey>",
    "hydraCrankPda": "<pubkey>",
    "shuttleId": 2147483647
  }
}
```

The returned transaction is unsigned — the client signs with `userPublicKey` and submits.

```json
{
  "userPublicKey": "3rXKwQ1kpjBd5tdcco32qsvqUh1BnZjcYnS5kYrP7AYE",
  "quoteResponse": { /* from /v1/swap/quote */ },
  "visibility": "private",
  "destination": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
  "minDelayMs": "0",
  "maxDelayMs": "60000",
  "split": 1,
  "validator": "<TEE validator identity from getRoutes / getIdentity>"
}
```

## Queued Settlement and Confirmation

Confirmation has two layers:

1. `POST /v1/transaction/send` with `confirm: true` (or direct RPC confirmation) proves that the source
   transaction was accepted on its declared runtime.
2. A private queued transfer or private swap delivery is complete only after every scheduled split has
   credited the destination or entered the refund/recovery path.

The delay window controls when work becomes eligible for scheduling, not a guaranteed completion time.
Queue entries are removed when settlement actions are scheduled, before payout callbacks report their
result. Therefore source transaction confirmation and an empty queue are both insufficient evidence of
recipient payment.

Use `clientRefId` to correlate a private payment, then reconcile destination/private balance and the
relevant callback/receipt or refund evidence. The current public HTTP surface does not provide a single
general “final settlement status” endpoint, so applications that promise payment completion must own
this observation and support pending, settled, and refunded/failed states. For splits, reconcile the
full group total, not only the first credit.

When settlement takes longer than the configured delay, keep the payment `pending`, keep reconciling
by `clientRefId`, and escalate with the source signature, `clientRefId`, and observed balances after an
application-chosen deadline. Do not resend the payment or mark it failed until the refund/recovery
evidence says so; a resend can pay twice.

## Merchant Checkouts (x402 / MPP)

The same service sells API access, credits, and products for **already-delegated USDC**, using
custom MagicBlock payment methods: x402 v2 scheme `exact-magicblock` and MPP method `magicblock` with
intent `charge`. Stock Solana x402/MPP clients do not understand delegated accounts or ER routing.
The full contract is in upstream `api/PAYMENTS.md`.

- **Merchant registration:** `POST /v1/merchants/challenge` → wallet signs the message (UTF-8,
  standard padded base64 signature) → `POST /v1/merchants` returns `merchantId` and an `apiKey`.
  `POST /v1/merchants/rotate-key` rotates the key. Merchant calls send
  `Authorization: Bearer <apiKey>` plus `X-Merchant-Id: <wallet>`. Keep `apiKey` on the merchant
  server; never ship it to the browser or a client bundle.
- **Checkouts:** `POST /v1/payments` creates an order, idempotent per `externalReference`; changed
  terms return `409 PAYMENT_ORDER_CONFLICT`. Reusable offers use `POST /v1/payment-links` and
  `POST /v1/payment-links/{merchantId}/{linkId}/checkouts`. Link checkouts require an
  `Idempotency-Key` header (UUIDv4): generate one per purchase with `crypto.randomUUID()`, persist it,
  and reuse it on retries, because a fresh key creates a new purchase. Treat it as a secret, since it
  recovers that checkout. The response's `accessToken` authorizes the buyer. Keep it out of URLs and
  logs.
- **Pay:** `POST /v1/payments/{id}/prepare` returns one SPL transfer plus a `payment:<id>` memo. The
  buyer signs and pays the fee, which must be exactly zero. Settle with
  `POST /v1/payments/{id}/settle`, or through `POST /v1/x402/payments/{id}/pay`
  (`PAYMENT-SIGNATURE`) or `POST /v1/mpp/payments/{id}/pay` (`Payment-Authorization`).
  `/v1/x402/supported`, `/verify`, and `/settle` serve merchant middleware.
- Both buyer and merchant eATAs must already be delegated to the same validator. Checkout performs
  no deposit, withdrawal, sponsorship, or account creation.
- `cluster` defaults to `mainnet-private`. Use `devnet-private` explicitly for devnet testing.
  `paid` means **ER confirmation, not L1 commitment**. Fulfill an order only after
  `GET /v1/payments/{id}` reports `paid`. A pending result is not a payment, so poll it rather than
  re-signing.

## MCP Endpoint

### POST /mcp

Stateless Streamable HTTP MCP endpoint (JSON-RPC 2.0). Each request creates a fresh server with no session state.

**Headers:** `Content-Type: application/json`, `Accept: application/json`

**Registered MCP tools** (subset of the REST surface):

| Tool name | Description |
|---|---|
| `spl.deposit` | Build an unsigned base-chain deposit transaction |
| `spl.withdraw` | Build an unsigned ER → base withdraw transaction |
| `spl.transfer` | Build an unsigned public or private SPL transfer |
| `spl.getBalance` | Read the owner ATA balance on the base RPC |
| `spl.getPrivateBalance` | Read the owner ATA balance on the ephemeral RPC |

`initialize-mint`, `is-mint-initialized`, `challenge`, `login`, and the swap endpoints are **not** exposed as MCP tools — call them via REST.

**Initialize:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": { "name": "my-client", "version": "1.0.0" }
  }
}
```

**Tool call:**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "spl.deposit",
    "arguments": {
      "owner": "3rXKwQ1kpjBd5tdcco32qsvqUh1BnZjcYnS5kYrP7AYE",
      "amount": 1,
      "initIfMissing": true,
      "initAtasIfMissing": true,
      "initVaultIfMissing": false,
      "idempotent": true,
      "cluster": "mainnet-private",
      "validator": "MTEWGuqxUpYZGFJQcp8tLN7x5v9BSeoFHYWQQ3n3xzo"
    }
  }
}
```

MCP responses include `result.structuredContent` with the same fields as the REST response.

`GET /mcp` returns a human-readable info document and `GET /.well-known/mcp.json` returns the MCP discovery document.

## Constraints and defaults

- Amounts are always in base units (e.g., 1 USDC = 1,000,000 with 6 decimals)
- `mint` defaults to USDC when omitted on deposit
- `validator` defaults to the ephemeral RPC identity resolved via `getIdentity` when omitted, and falls back to `MAS1Dt9qreoRMQ14YQuhg8UTZMMzDdKhmkZMECCzk57` (public `as` ER) when that lookup fails or returns nothing; swaps, which have no `cluster` field, always get `MAS1…` by default. A `-private` cluster alone does not guarantee private placement: for any private deposit, transfer, or swap pass the TEE validator identity (`MTEWGuqxUpYZGFJQcp8tLN7x5v9BSeoFHYWQQ3n3xzo` on devnet-tee and mainnet-tee) as `validator`, and fail closed unless the built transaction routes to it. The validator is often not a named account, so check the route: queued routes (base→base, ephemeral→base) must use the transfer queue `deriveTransferQueue(mint, TEE_IDENTITY)[0]`, and every validator the transaction delegates to (the shuttle's delegation and the validator encoded in private base→ephemeral ix `34`) must be the TEE identity. Private swaps schedule through eSPL ix `29` (`SchedulePrivateTransfer`), which takes the queue's validator as an instruction argument (`SchedulePrivateTransferArgs.validator`) rather than an account: decode it and require the TEE identity. If you cannot decode a field, build the transaction yourself with the TS SDK and `validator` set to the TEE identity instead of signing the server-built one. Every private route submitted to an ER (ephemeral→ephemeral and ephemeral→base; private swaps execute on base and only their delivery is queued) must also go only to the TEE endpoint pinned in your own config, never one taken from the response or trusted because of its `getIdentity` answer, with the source token account (and for ephemeral→ephemeral an existing destination) delegated to the TEE identity (router `getDelegationStatus`). A destination that does not exist yet is created inside the ER by ix `36` (`EnsureMagicAtaDestination`, with `initIfMissing`); it has no delegation to look up, so accept it only when the transaction is sent to the pinned TEE endpoint. Run all of these checks before signing
- `cluster` accepts `"mainnet"`, `"devnet"`, `"mainnet-private"`, `"devnet-private"`, or a custom `http(s)` base RPC override. When omitted, SPL requests route to the rollup that already holds the account, else mainnet (#183); pass it explicitly. `challenge` and `login` are not auto-routed and need a `-private` cluster
- Private transfers and private swaps support `split` and `minDelayMs`/`maxDelayMs` for timing obfuscation. Transfers allow `split` 1–15; swaps allow 1–14. Both cap `maxDelayMs` at `2678400000` (31 days); the program itself sets no upper bound. These delays control scheduling eligibility, not guaranteed settlement time
- Set `initIfMissing`, `initAtasIfMissing`, and `initVaultIfMissing` all to `true` for the simplest deposit integration
- `initIfMissing` initializes an eATA, not the validator-scoped transfer queue; mint initialization is a
  separate endpoint
- `idempotent` selects a builder for that deposit or withdrawal request; the request does not establish
  an account-level lifecycle setting. Deposit and withdrawal choose independently. The SDK's explicit
  `undelegateIx` has no mode flag
- SPL SOL routes use the native WSOL mint `So11111111111111111111111111111111111111112`. The API can wrap a deficient base-source balance, but WSOL token balance and wallet lamports remain distinct; private swaps do not accept `nativeDestinationAccount`
- Transfer platform fees require `platformFeeAccount`, are charged in the transferred token, and are supported only when `fromBalance` is `"base"`
- `gasless` transfers, deposits, and withdrawals require a configured sponsor, an approved stablecoin, a `mainnet`/`devnet` cluster (no custom RPC URL), at least 0.5 USDC/USDT, and a sender or owner other than the sponsor, and charge a 0.2 USDC/USDT relay fee. Off-curve senders do not get gasless handling on transfers, and deposits and withdrawals reject them. Without gasless, the sponsor's address cannot be the fee payer or any instruction account (`INVALID_SPONSOR_ACCOUNT`)
- A transfer whose eATA is delegated to a validator other than the one selected fails with `400 EATA_VALIDATOR_MISMATCH` before funds move
- Deposits and withdrawals accept an optional `Authorization: Bearer <token>`, used only to find a balance held by the Private Ephemeral Rollup when `cluster` is omitted
- Auth: `/v1/spl/private-balance` and `/v1/spl/stealth-pool` always require `Authorization: Bearer <token>`. `/v1/spl/transfer`, `/v1/spl/undelegate-ephemeral-ata`, and `/v1/transaction/send` require it when their route or confirmation uses the Private ER; ordinary public builder routes do not
