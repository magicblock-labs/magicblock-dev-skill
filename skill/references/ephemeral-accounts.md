# Ephemeral Accounts

Ephemeral Accounts are created, used, resized, and closed only inside an Ephemeral Rollup. They never
settle to Solana. Use them for high-frequency or temporary state whose loss at ER teardown is an
accepted product property, such as chat messages, transient match state, caches, or session-local data.

## Durability boundary

An ordinary delegated account begins on Solana and can commit back. An Ephemeral Account is born in
the ER and dies there. Therefore:

- it is inexpensive and fast to mutate;
- it cannot be the durable source of truth for ownership, balances, rewards, or final settlement;
- anything that must survive must be summarized or settled into a durable delegated/base account
  before the Ephemeral Account is closed or the ER state is discarded.

Choose Ephemeral Accounts for their ER-only lifecycle, not only for lower initialization cost.

## Account roles

The Anchor `#[ephemeral_accounts]` context macro recognizes:

- `sponsor` inside `#[account(...)]`: the account that pays ER rent. A context requires exactly one.
- `eph` inside `#[account(...)]`: an account managed as ER-only state.

```rust
#[ephemeral_accounts]
#[derive(Accounts)]
pub struct CreateTemporary<'info> {
    #[account(mut, sponsor)]
    pub sponsor: Signer<'info>,
    /// CHECK: Managed by the generated helper; seeds let the program sign creation.
    #[account(
        mut,
        eph,
        seeds = [b"temporary", sponsor.key().as_ref()],
        bump,
    )]
    pub temporary: AccountInfo<'info>,
}
```

The sponsor pays `32 lamports` per allocated byte, with a `60-byte` overhead per Ephemeral Account in
the current documented model. Verify current pricing before production sizing.

The macro generates four lifecycle helpers on the context, named after each `eph` field (for the
example above, `ctx.accounts.create_ephemeral_temporary(len)`):

| Helper | Use |
|---|---|
| `create_ephemeral_<field>(data_len)` | Allocate a new ER-only account of an explicit length |
| `init_if_needed_ephemeral_<field>(data_len)` | Create only when the current data length is zero (it does not check ownership or contents) |
| `resize_ephemeral_<field>(new_data_len)` | Add or remove capacity; the sponsor pays or receives the rent difference |
| `close_ephemeral_<field>()` | Delete it and refund the remaining sponsored rent to the sponsor |

Creation allocates bytes; the application is still responsible for writing a valid discriminator and
serialized data. Do not assume allocation automatically initializes an Anchor account value.

## Authorization and routing

- The sponsor must be delegated to the target ER first, must sign the lifecycle operation, and must
  have enough ER-available lamports for the requested size. A wallet `Signer` is a valid sponsor. A
  PDA sponsor is also supported when the context supplies its seeds. Fund and top up either form as
  needed before creating or growing Ephemeral Accounts.
- Creation, mutation, resize, and close transactions go to that ER endpoint.
- The Ephemeral Account **must sign creation** to prevent address squatting: an oncurve account signs
  the transaction directly, while a PDA uses the seeds declared on its `eph` field so the generated
  helper invokes with those seeds. The Ephemeral Account does not sign resize or close. The sponsor
  must sign every lifecycle operation, directly or through its own declared PDA seeds.
- An `#[account(..., eph)]` field is managed by the generated lifecycle helper; do not combine it with ordinary
  Anchor `init`/`init_if_needed` constraints.

Application authorization remains separate. Being the rent sponsor does not automatically make the
sponsor the owner of the temporary content; encode and check the product's authority rules.

## Design checklist

Before choosing an Ephemeral Account, answer:

1. What exact information is allowed to disappear?
2. What durable summary, if any, must be committed elsewhere?
3. Who funds growth and who may resize or close the account?
4. What is the maximum byte size and resulting sponsor cost?
5. What happens when the sponsor is underfunded?
6. Can duplicate create/resize/close requests occur, and what is the idempotency policy?
7. Which ER owns the sponsor and all accounts touched by the operation?

Do not store custody balances, durable entitlements, irreplaceable user content, or the only copy of a
settlement result in an Ephemeral Account.

## Validation

Test create, repeated create where supported, serialization, resize up/down, maximum size, sponsor
underfunding, unauthorized mutation, close/refund, and the loss boundary. Validate on a live ER because
ordinary Solana test validators do not prove ER-only lifecycle behavior.

`magicsvm` `0.3.0` processes `CreateEphemeralAccount`, `ResizeEphemeralAccount`, and
`CloseEphemeralAccount` and moves rent between the sponsor and the ephemeral vault like the validator:
the sponsor pays the rent on create and on a resize that grows the account, and receives the difference
on a resize that shrinks it and the remaining rent on close. Create/resize/close logic, sponsor
underfunding, and both refunds can be covered in fast in-process tests (see [local-development.md](local-development.md#magicsvm)). The loss boundary and
live commit behavior still need a live ER.

SDK PR #313 renames this feature to Magic Accounts (`#[magic_accounts]`, a `magic` field marker,
`create/init_if_needed/resize/close_magic_<field>`), keeping the current names as deprecated aliases.
It shipped in `0.20.0`, the validator 2.0 line. `0.20.1` adds a temporary migration bridge so
`#[ephemeral_accounts]` accepts both the legacy Magic program (`Magic11111111111111111111111111111111111111`)
and the dedicated Magic Account program (`EphSystem1111111111111111111111111111111111`) via Anchor's
`Interface` type while clients migrate; once all clients pass the new program ID, switch to
`#[magic_accounts]` (the bridge will be removed in a future release). `0.18.0` already exports
`#[magic_accounts]` behind the optional `magic-accounts` feature for validator 2.0's dedicated
program (see [delegation.md](delegation.md)); its default `ephemeral_accounts` names stay the route
for 1.x validators. No public ER runs 1.x any more: every devnet and mainnet ER reports `core 2.1.2`
(checked 2026-12-14). Use the names that the target SDK version and validator support.

Working example: `magicblock-engine-examples/ephemeral-account-chats/anchor`.

Sources: [MagicBlock Ephemeral Accounts docs](https://docs.magicblock.gg/pages/ephemeral-rollups-ers/introduction/ephemeral-accounts) and
[engine examples](https://github.com/magicblock-labs/magicblock-engine-examples).
