# Account & Payment Security

Achylo uses **one wallet address per account**. Payment links always pay that
address.

You do not need to manage a second address. When you sign in, Achylo verifies
and links your account wallet automatically.

## Payment links

Create a link with:

```http
POST /api/payment-links
X-API-Key: achylo_...
Content-Type: application/json

{
  "amount": "10000000",
  "description": "Order #1234",
  "expiresInMinutes": 1440
}
```

The payment goes to your account wallet. You do not send a destination address
when creating a link.

`receiver` is optional and deprecated. If you send it, it must match your
account wallet or the request is rejected with `403 RECEIVER_NOT_OWNED`.

| Error | Meaning |
|---|---|
| `403 RECEIVER_NOT_OWNED` | The address you sent is not your account wallet |
| `403 WALLET_MISMATCH` | The API Key belongs to a different wallet |
| `409 WALLET_NOT_BOUND` | Sign in again so Achylo can verify your account wallet |

## API Keys

Each API Key belongs to an agent owned by your account. Payment links created
with the key always pay your account wallet.

Keys created before this security update must be re-authenticated from the
dashboard; there is no legacy fallback.

## Widgets

`payoutAddress` must be your account wallet. Achylo checks it when the widget is
created and again at checkout. Widgets with an old, different payout address are
blocked.

## Payment lifecycle

| Status | Meaning |
|---|---|
| `pending` | Awaiting payment |
| `escrow_funded` | Escrow funded and payment submitted |
| `paid` | Payment completed |
| `reclaimed` | Seller reclaimed the escrow |
| `expired` / `cancelled` | No longer payable |

Direct payments are confirmed only by the on-chain payment event. Escrow links
close only when the buyer submits payment. There is no client endpoint that marks
a link as paid.

## Removed endpoints

```text
POST /api/payment-links/:id/execute
```

Do not confirm payments by sending `txHash` or `payerAddress`.

## Wallet session

Your login session and your ability to sign transactions are related but not
identical:

- If the app asks you to sign in again, complete the login.
- If a transaction says the wallet session expired, sign in again.
- Do not clear browser data unless support asks you to.
