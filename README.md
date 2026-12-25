# Getting Started with Achylo Protocol

> **IMPORTANT:** Before you begin, please read the **TERMS OF USE**.

---

### Available Network
* **Base Mainnet**.
* **Note:** Before sending USDC to your wallet, always verify the available network.

---

## Introduction
This guide walks you step by step so you can use the **Achylo** dApp (Base Network). Take your time and follow the instructions in order.

## What Can You Do with Achylo?
Achylo is a Web3 platform with these core superpowers:

### 1. P2P Marketplace (Decentralized and Anonymous)
* **Buy/Sell:** Exchange USDC using local fiat currencies.
* **No intermediaries:** The smart escrow keeps funds safe until both parties confirm.
* **Referral program:** Invite active traders to unlock Gold status and 0% protocol fees ([Referrals Guide](p2p/referrals.md)).
* **Order types:**
    * **Public:** Visible to all merchants.
    * **Private:** Only for your trusted counterparty.

### 2. Mint/Redeem APAY (Stablecoin backed by USDC)
* **Conversion:** Swap `USDC ↔ APAY` at any time.
* **Discounts:** Get lower P2P fees when operating with APAY.
* **Utility:** Ideal for users who want to move across the *on-chain* world in a yield-bearing stablecoin.

### 3. Payment Links (For Merchants and Developers)
* **API Base URL (production):** `https://api.achylo.com`
* **Programmatic collections:** Create USDC payment links on Base and share them with your customers.
* **No customer wallet required:** The payer only needs a Base-compatible wallet.
* **Flexible authentication:** Use your wallet session in the Achylo app or an API Key for backend integrations. Full API Key endpoint map + curls: [API Keys](/developers/api-keys).
* **Verified receiver:** Payment links always pay the wallet address linked to your account; no arbitrary `receiver` is accepted. See [Account & Payment Security](/security/account-security).
* **Configurable expiration:** Set `expiresInMinutes` (`15`, `60`, `360`, `720`, `1440`; default 15).
* **Custom reference:** Include your own order ID in `description` for reconciliation.

```bash
# Quick example (production API)
curl -X POST https://api.achylo.com/api/payment-links \
  -H "X-API-Key: achylo_<your_key>" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": "10000000",
    "description": "order-001",
    "expiresInMinutes": 1440
  }'
```

Full documentation: [Payment Links](/developers/payment-links)

### 4. Payment Widgets ("Pay with Crypto" Button)
* **No-code integration:** Copy and paste a simple HTML button into any website.
* **For everyone:** Drop-in HTML button or full JavaScript SDK when you need more control.
* **JavaScript SDK:** Full control with events, theme customization, and dynamic amounts.
* **Domain security:** Domain whitelist to protect your Widget ID.
* **Ideal for:** Online stores, landing pages, donation buttons, and digital services.

```html
<!-- Quick example: Widget -->
<script async src="https://www.achylo.com/widget.js?v=2.0.4"></script>

<achylo-button widget-id="wgt_YOUR_WIDGET_ID"></achylo-button>
```


> ⚠️ `achylo:payment-success` is a client-side notification, not payment proof. Verify payments server-side via the signed webhook (`X-Achylo-Signature`) or `GET /api/payment-links/:id` before fulfilling an order. The legacy `achylo.js` SDK is retired.
>
> No-backend embeds are suitable only for low-risk donation/UI feedback. Sales, digital goods and any fulfilment require server-side verification.

Full documentation: [Payment Widgets](/developers/payment-widgets-v2)

---

### 5. Webhooks
* **Real-time notifications:** Receive a `POST` on your server when a payment link is paid.
* **Signature verification:** Each delivery includes `X-Achylo-Signature` (HMAC-SHA256) to validate authenticity.
* **Automatic retries:** The system retries up to 3 times if your endpoint fails.
* **Manual test:** You can trigger a test delivery from the API.

```ts
// Verify signature (TypeScript)
import crypto from 'crypto';
const sig = crypto.createHmac('sha256', webhookSecret)
  .update(rawBody).digest('hex');
if (sig !== req.headers['x-achylo-signature']) throw new Error('Invalid signature');
```

Full documentation: [Webhooks](/developers/webhooks)

---

### 6. APAY Staking
* **Yield:** Earn interest by holding your APAY on the network.
* **Status:** *(In development)*.

---

### 7. On-Chain Price Oracle (Chainlink Compatible)

**Summary:** Fiat/USDC rates from real Achylo P2P settlements — not DEX spot flashes — published on Base for DeFi and payment rails.

**Details:**
* **Real P2P pricing:** Decentralized exchange rates generated directly from completed, liquidated escrows.
* **Institutional safety:** VWAP volume weighting, median sorting, circuit breakers, anti-wash trading, and staleness checks.
* **Chainlink standard:** Compatible with `AggregatorV3Interface` for lending markets, vaults, AMMs, and payment processors.
* **Native interface:** `IAchyloPriceOracle` for VWAP, Median, ring-buffer observations, and feed status.

Full documentation: [Price Oracle (On-Chain)](/developers/price-oracle)

---

### 8. Achylo MCP & P2P automation (Developers)

**Summary:** Remote MCP server (`https://mcp.achylo.com/mcp`) and Automation REST (`/api/v1/automation`) for AI hosts and backends.

**Details:**
* **Dashboard setup:** create an API Agent + bound key, enable on-chain Forwarder actions (create / accept / confirm / cancel / dispute / **update** / **release** / **reclaim**).
* **Auth:** `X-API-Key` or OAuth 2.1 + PKCE.
* **Tools:** reads + writes (payment links + full P2P lifecycle). Async writes return `202` — poll `get_operation`.
* **Security:** MCP is a thin adapter; scopes and Forwarder grants stay in Achylo Server / your wallet.

Full documentation: [Achylo MCP (Agentic Payments)](/developers/mcp)