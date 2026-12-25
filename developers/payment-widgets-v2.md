# Payment Widgets

Add a **"Pay with Crypto"** button to any website with the new server-driven architecture. More secure, flexible, and fully server-driven.

> ⚠️ **Client-side events are not payment proof.** `achylo:payment-success` is a UI notification and can be influenced by the browser. Never mark an order as paid or deliver goods solely from this event.
>
> **No-backend embeds are only suitable for low-risk donation/UI feedback.** Any sale, digital delivery, license, credit, subscription, invoice, or other fulfillment requires server-side verification (webhook or API check).
>
> Verify server-side before fulfilment using the signed webhook (`X-Achylo-Signature`) or `GET /api/payment-links/:id` and confirm the payment is in a paid/final state.
>
> The legacy `achylo.js` SDK is retired. Use `widget.js?v=2.0.4` (or newer); old `achylo.js` embeds are not supported.

> See [Backend vs. no-backend integrations](#backend-vs-no-backend-integrations) before choosing a no-backend embed.

> **Cache note:** the legacy `achylo.js` file was served with a 4-hour cache (`max-age=14400`). It is being removed from the CDN; old embeds must be deleted after the cache is purged. `widget.js` is versioned by query string (`?v=2.0.4`), so update the embed version after security patches.


## Base URL (API)

```
https://api.achylo.com
```

All API paths in this guide (e.g. `/api/v1/widgets`) are relative to that host unless a full URL is shown.

---

## What is it for?

| Ideal for | Example |
|------------|---------|
| **Online stores** | Wix, Shopify, WooCommerce, PrestaShop |
| **Landing pages** | Sales pages, conversion funnels |
| **Donation buttons** | NGOs, content creators |
| **Digital services** | SaaS, courses, subscriptions |

---

## Server-Driven Architecture

V2 uses a **server-driven** approach for maximum security:

- **SDK only accepts `widget-id`** — no payment configuration exposed in frontend
- **Product and values loaded from backend** — impossible to manipulate on client
- **Your account wallet as receiver** — payments go to the wallet address linked to your Achylo account

---

## Dashboard Location

Products and Widget are managed only from the **Payment Links** page (`/payment-links`) — not under Stats, and not as the primary flow in User Profile.

1. Go to [achylo.com](https://achylo.com) and log in
2. Open **Payment Links** (Tools menu, or the Links entry in the app nav)
3. Select the **Widgets** tab

Inside that tab you can manage **Products** and **Widgets** (V2), including embed codes and domain whitelists.

**Typical dashboard flow:** create or reuse a **Product** → **New Widget** → select that product → optional origins → generate. One product can power many widgets.

> **Note:** Manage products and widgets from **Payment Links → Widgets**. API keys are managed under **User Profile → Agents & API keys**.

---

## Step 1 – Create a Product

The dashboard creates widgets by **reusing an existing product**. Create the product first (Products sub-tab), then link it from the Widgets wizard. If you have no products yet, the wizard blocks the next step until you create one.

> **API tip:** To create a product and a widget in a single HTTP call (without using the dashboard), use the [bundle endpoint](#create-widget--product-in-one-request-api).

### Via Dashboard

1. Go to **Payment Links → Widgets**
2. Open the **Products** sub-tab
3. Click **"New Product"**
4. Fill in:
   - **Name**: Product name (e.g., "Monthly Subscription")
   - **Description**: Optional description
   - **Amount**: Fixed amount in USDC (e.g., `29.99`) — leave empty if you enable custom amount
   - **Allow Custom Amount**: Check for tips/donations (payers enter the amount)
   - **Fundraising goal (USDC)** *(optional)*: Only when custom amount is on — enables the donation progress bar
5. Click **Create Product** and copy the **Product ID** (starts with `prod_`) if you need it for the API

### Via API

```javascript
const response = await fetch('https://api.achylo.com/api/v1/products', {
  method: 'POST',
  headers: {
    'X-API-Key': 'YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: 'Monthly Subscription',
    description: 'Full platform access',
    amount: '29.99',
    currency: 'USDC',
    allowCustomAmount: false,
    billingInterval: 'monthly' // or 'one_time', 'weekly', 'yearly'
  })
});

const product = await response.json();
console.log('Product ID:', product.id); // prod_abc12345
```

---

## Step 2 – Create the Widget

In the dashboard, pick an existing product (or payment link) and generate the widget. Via API you can either link an existing product (`POST /api/v1/widgets`) or create product + widget together ([bundle](#create-widget--product-in-one-request-api)).

### Via Dashboard

1. Go to **Payment Links → Widgets**
2. Open the **Widgets** sub-tab
3. Click **"New Widget"**
4. **Step 1 — Choose source**
   - **Use Product**: Select a product from your list. If you have none, create one in the wizard (required before continuing).
   - **Use Payment Link**: Paste an existing Payment Link ID.
5. **Step 2 — Allowed origins** *(optional)*: Add domains where the widget may be embedded. Leave empty for a public widget (any domain).
   - `https://yourstore.com`
   - `https://www.yourstore.com`
   - `https://checkout.yourstore.com`
6. **Step 3 — Widget settings**: Confirm payout address and optional webhook URL, then click **Generate widget**
7. Copy the **Widget ID** (starts with `wgt_`) and the **Embed Code**

> You no longer redefine product fields inside the widget wizard — amounts, custom amount, and goals live on the product. Edit them under **Products**.

### Via API

```javascript
const response = await fetch('https://api.achylo.com/api/v1/widgets', {
  method: 'POST',
  headers: {
    'X-API-Key': 'YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    resourceType: 'product',
    resourceId: 'prod_abc12345',                              // Product ID
    originWhitelist: ['https://yourstore.com', 'https://www.yourstore.com'],
    payoutAddress: '0x...YOUR_WALLET_ADDRESS',     // Required — must match your account wallet
    webhookUrl: 'https://yourserver.com/webhooks/achylo',     // Optional
    webhookSecret: 'whsec_your64hexcharsecret'                // Optional — required if webhookUrl is set
  })
});

const widget = await response.json();
console.log('Widget ID:', widget.id); // wgt_def67890
```

**Request body parameters:**

| Field | Required | Description |
|-------|----------|-------------|
| `resourceType` | Yes | `"product"` or `"payment_link"` |
| `resourceId` | Yes | Product ID (`prod_...`) or Payment Link ID |
| `originWhitelist` | — | Optional array of allowed domains. Omit, send `[]`, or leave empty to allow embedding from any domain (public widget). |
| `payoutAddress` | Yes | Your account wallet address. It must match the wallet linked to your account; mismatch → `403 RECEIVER_NOT_OWNED`. |
| `webhookUrl` | — | HTTPS endpoint to notify on payment confirmation |
| `webhookSecret` | — | Secret to sign webhook payloads. If `webhookUrl` is set but this is omitted, a secret is auto-generated |

---

## Create Widget + Product in One Request (API)

If you do not need a standalone product in the dashboard first, use the **bundle** endpoint. It creates the product and the widget in a single API request.

> The Achylo dashboard links widgets to products you already created (or creates a product first, then links it). Bundle is the **API shortcut** for backends that want one round-trip.

### Via API

```javascript
const response = await fetch('https://api.achylo.com/api/v1/widgets/bundle', {
  method: 'POST',
  headers: {
    'X-API-Key': 'YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    resourceType: 'product',
    productDetails: {
      name: 'Monthly Subscription',
      description: 'Full platform access',
      amount: '29.99',
      allowCustomAmount: false
    },
    originWhitelist: ['https://yourstore.com', 'https://www.yourstore.com'],
    payoutAddress: '0x...YOUR_WALLET_ADDRESS',     // Required — must match your account wallet
    webhookUrl: 'https://yourserver.com/webhooks/achylo',     // Optional
    webhookSecret: 'whsec_your64hexcharsecret'                // Optional — required if webhookUrl is set
  })
});

const { widget, product } = await response.json();
console.log('Widget ID:', widget.id);   // wgt_def67890
console.log('Product ID:', product.id); // prod_abc12345 (created automatically)
console.log('Embed code:', widget.embedCode);
```

**When to use each endpoint:**

| Endpoint | Use case |
|----------|----------|
| `POST /api/v1/products` + `POST /api/v1/widgets` | Dashboard flow / reuse one product across many widgets |
| `POST /api/v1/widgets/bundle` | API-only: create a new product and widget in one request |

**Bundle request body parameters:**

| Field | Required | Description |
|-------|----------|-------------|
| `resourceType` | Yes | `"product"` or `"payment_link"` |
| `productDetails` | Required* | Product fields when `resourceType` is `"product"` (*omit when linking an existing payment link) |
| `productDetails.name` | Yes | Product name |
| `productDetails.description` | — | Optional description |
| `productDetails.amount` | Required* | Fixed amount in USDC (*required unless `allowCustomAmount` is `true`) |
| `productDetails.allowCustomAmount` | — | Allow payer to enter amount (default `false`) |
| `productDetails.goalAmount` | — | Fundraising goal in USDC — enables donation progress bar |
| `resourceId` | Required* | Payment Link UUID when `resourceType` is `"payment_link"` |
| `payoutAddress` | Yes | Your account wallet address |
| `originWhitelist` | — | Optional array of allowed domains. Omit, send `[]`, or leave empty to allow embedding from any domain (public widget). |
| `webhookUrl` | — | HTTPS endpoint to notify on payment confirmation |
| `webhookSecret` | — | Secret to sign webhook payloads (max 64 chars) |

**Response (201):**

```json
{
  "widget": {
    "id": "wgt_def67890",
    "merchantId": "0x...",
    "resourceType": "product",
    "resourceId": "prod_abc12345",
    "originWhitelist": ["https://yourstore.com"],
    "webhookUrl": null,
    "active": true,
    "createdAt": "2025-06-19T00:00:00.000Z",
    "embedCode": "<script async src=\"https://www.achylo.com/widget.js?v=2.0.4\"></script>\n<achylo-button widget-id=\"wgt_def67890\"></achylo-button>"
  },
  "product": {
    "id": "prod_abc12345",
    "name": "Monthly Subscription",
    "amount": "29.99",
    "currency": "USDC",
    "allowCustomAmount": false,
    "active": true
  }
}
```

---

## Donation Widget (Progress Bar)

Turn any product into a **donation / fundraising widget** by giving it a **goal** (`goalAmount`). When a product has a goal, the widget automatically renders a **progress bar** showing how much has been raised versus the goal, plus a **Donate** button — no extra configuration needed.

**[Live demo →](https://achylo.com/donate)** — try the donation widget on [achylo.com/donate](https://achylo.com/donate).

<p align="center">
  <img src="/assets/images/donation-widget-card.png" alt="Donation widget — progress card with goal, raised amount, and Donate Now button" width="42%" />
</p>

<p align="center">
  <img src="/assets/images/donation-widget-modal.png" alt="Donation widget — amount entry modal with orange description and payment preview" width="42%" />
</p>

**Visual style (matches the Home screen):**

- Typography: **DM Sans** — product description as a label above the amounts, bold raised amount, larger modal title
- Colors: text `#1a1a1a` / `#6b6b6b`, accent **orange** `#ff7f41` on raised amount, progress percentage, description, and CTA
- Card: white background, rounded corners, progress bar, and orange pill **Donate Now** button
- Modal: orange product description (e.g. "Support our cause"), orange **USDC** badge, and payment preview
- "Raised" is computed automatically from confirmed (paid) payments generated by the widget
- Combine with `allowCustomAmount: true` so donors can enter any amount (**required** when `goalAmount` is set — the widget prompts for the amount before checkout)

### Create a donation product + widget (API bundle)

From the dashboard: create the donation product under **Products** (custom amount + goal), then **New Widget → Use Product** and select it.

Via API in one request:

```javascript
await fetch('https://api.achylo.com/api/v1/widgets/bundle', {
  method: 'POST',
  headers: { 'X-API-Key': 'YOUR_API_KEY', 'Content-Type': 'application/json' },
  body: JSON.stringify({
    resourceType: 'product',
    productDetails: {
      name: 'Help us reach our goal',
      description: 'Support the campaign',
      allowCustomAmount: true,   // donors choose the amount
      goalAmount: '80000'        // fundraising goal in USDC → enables the progress bar
    },
    originWhitelist: ['https://yourcause.org'],
    payoutAddress: '0x...YOUR_WALLET_ADDRESS'
  })
});
```

> `goalAmount` is optional. If omitted (or `null`), the widget behaves as a normal payment button with no progress bar. When set, **`allowCustomAmount` must be `true`** — enforced in the dashboard and API. You can also set/clear the goal later via `PUT /api/v1/products/:id`.

### Dashboard

Set **"Fundraising goal (USDC)"** on the product (custom amount must be enabled):

- **Payment Links → Widgets → Products** — create or edit the product
- **Payment Links → Widgets → Widgets → New Widget** — if you have no products yet, the wizard asks you to create one (including an optional goal) before you can continue

When `goalAmount` is set, the embed shows the donation progress bar automatically.

### Progress data (public resolve)

When a product has a goal, `GET /api/payment-links/widget-v2/:widgetId` returns extra fields inside `product`:

```json
{
  "widgetId": "wgt_def67890",
  "resourceType": "product",
  "product": {
    "name": "Help us reach our goal",
    "currency": "USDC",
    "allowCustomAmount": true,
    "goalAmount": "80000",
    "isDonation": true,
    "raisedAmount": "23505.00",
    "progressPercent": 29.4
  }
}
```

The SDK reads these to render the bar (`progressPercent`), the amounts (`raisedAmount` / `goalAmount`), and refreshes after a successful donation.

---

## Step 3 – Install on Your Site

### Embed Code

```html
<!-- Achylo Widget -->
<script async src="https://www.achylo.com/widget.js?v=2.0.4"></script>

<achylo-button widget-id="wgt_def67890"></achylo-button>
```

### Wix (Detailed step-by-step)

1. **In Wix Editor**, click the **"+ Add"** button
2. Select **"Embed"** → **"Embed HTML"** or **"HTML Code"**
3. Click **"Enter Code"**
4. Paste the code:

```html
<script async src="https://www.achylo.com/widget.js?v=2.0.4"></script>
<achylo-button widget-id="wgt_def634956"></achylo-button>
```

5. Click **"Apply"** or **"Update"**
6. Position the button where you want on the page
7. **Publish** the site

---

## Step 4 – Customization

### Available Attributes

| Attribute | Required | Description |
|-----------|----------|-------------|
| `widget-id` | Yes | V2 widget ID (`wgt_...`) |
| `label` | — | Button text (default: product name) |
| `color` | — | Hex color (default: `#ff7f41`) |

### Custom Example

```html
<achylo-button 
  widget-id="wgt_def67890"
  label="Subscribe Now"
  color="#10b981">
</achylo-button>
```

---

## V2 Payment Flow

1. **Customer clicks button**
2. **SDK opens Achylo's hosted checkout** for the `widget-id`
3. **Hosted checkout loads the public widget configuration**; for variable-amount products it asks for the amount
4. **Achylo creates or opens the Payment Link** associated with the product
5. **Payment page opens** with the correct data
6. **Payment goes to the merchant's wallet address**
7. **Success event** is fired on the frontend

---

## Advanced Security


### Client events are not payment proof

`achylo:payment-success` and `achylo:payment-error` are browser UI events. The SDK verifies both the checkout origin and the exact checkout window/iframe that emitted the message, but the event still runs in the customer's browser and is not a server-side payment confirmation.

Before fulfilling an order or delivering digital goods, verify **server-side**:

- the signed webhook (`X-Achylo-Signature`, see [Webhooks](/developers/webhooks)), or
- `GET /api/payment-links/:id` and confirm the payment is in a paid/final state for the flow.

Do not use the frontend event alone as proof of payment.

### Backend vs. no-backend integrations

A backend is **mandatory whenever the event is used to grant value or fulfil an order**. The browser event can be forged by the customer and is not an authoritative payment record.

| Scenario | Backend required? | Recommended approach |
|---|---|---|
| Donation button, tip jar, thank-you message, donation progress UI | Not strictly — best-effort only | Use the event for UI; do not use it as a receipt or accounting record |
| Donation receipts, tax records, donor CRM, leaderboard with value | Yes | Signed webhook or server-side API check |
| Physical goods, digital downloads, licenses, credits, subscriptions, invoices, any order fulfilment | **Yes — mandatory** | Signed webhook or server-side API check before fulfilment |
| High-value payments or delivery of paid content/credentials | **Yes — mandatory** | Signed webhook, idempotency, and server-side order binding |

**Why no-backend is not secure for sales:** any visitor can run JavaScript in their browser and dispatch a synthetic `achylo:payment-success` event. The widget cannot stop merchant code from listening to that event. Without a server there is also no reliable order binding, replay protection, or authoritative payment record.

If you do not want to run a dedicated server, a **Cloudflare Worker**, Lambda function, or similar serverless endpoint is sufficient to receive and verify the signed webhook. You can keep the storefront static while the serverless function performs the payment verification.

**Rule of thumb:** no backend → donations/UI feedback only. Sales and any fulfilment → backend or serverless verification.

### Server-Driven Configuration

- **No values exposed in frontend** — everything comes from backend
- **Impossible to manipulate values** via JavaScript
- **Product validated on server** before creating payment link

### Wallet address receiver

- **Payments go to your Achylo wallet address**
- **Payout address is validated** against your account wallet at creation and again at checkout. Old widgets with a different payout are blocked.

### Payout errors

| HTTP | Code | Cause |
|---|---|---|
| 409 | `WALLET_NOT_BOUND` | Sign in again so Achylo can verify the account wallet |
| 403 | `RECEIVER_NOT_OWNED` | `payoutAddress` differs from your account wallet |
| 403 | `RECEIVER_NOT_OWNED` | Checkout widget payout no longer matches the binding |

### Origin Whitelist

The `originWhitelist` field is **optional**. When omitted, empty (`[]`), or stored as `null`, the widget is **public** and can be embedded from any domain.

When one or more domains are configured, checkout requests are validated against that list. Unauthorized origins receive `403 Origin not allowed`.

**Examples:**

| `originWhitelist` | Behavior |
|-------------------|----------|
| *(omitted)* | Public — any domain |
| `[]` | Public — any domain |
| `["https://yourstore.com"]` | Restricted — only listed domains |

Supported patterns: exact HTTPS URLs (e.g. `https://yourstore.com`), wildcards (e.g. `*.yourstore.com`), and `http://localhost:*` for local development.

### Payment Link Expiration

Widget uses a **15-minute checkout window** for auto-generated links. The countdown starts when the link is **created**, not when the customer opens the payment page.

| Widget type | When the link is created | Duration |
|-------------|--------------------------|----------|
| **Product widget** | After the customer confirms in Achylo's hosted checkout | **15 minutes** (fixed) |
| **Payment Link widget** | When you created the linked payment link (before embedding) | Whatever you set in `expiresInMinutes` (min **15m**, max **24h**) |

### What happens if the link expires?

If the customer does not pay before the link expires, they can click the button again to generate a fresh link. For Payment Link widgets, create a new link (or choose a longer `expiresInMinutes`) if you need more time.

Expiry blocks new checkout attempts. It does not discard funds already sent to the payment address: the settlement worker reconciles funded addresses for a late-settlement window (default 24 hours) and records the payment as `paid` with `latePayment: true`.

When creating payment links via API or dashboard, `expiresInMinutes` must be one of: `15`, `60`, `360`, `720`, `1440` (default: **15**).

---


## Framework Examples

> The event handlers below are for UI feedback only. Do not fulfil an order solely from `achylo:payment-success`; verify it server-side as described above.


### React

```jsx
import { useEffect, useRef } from 'react';

export function ProductButton({ widgetId, label }) {
  const containerRef = useRef(null);

  useEffect(() => {
    const btn = document.createElement('achylo-button');
    btn.setAttribute('widget-id', widgetId);
    if (label) btn.setAttribute('label', label);

    btn.addEventListener('achylo:payment-success', (e) => {
      console.log('Payment successful:', e.detail);
    });

    containerRef.current.appendChild(btn);
    return () => btn.remove();
  }, [widgetId, label]);

  return <div ref={containerRef} />;
}

// Usage
<ProductButton 
  widgetId="wgt_def67890" 
  label="Subscribe Now" 
/>
```

### Vue

```vue
<template>
  <div ref="widgetContainer" />
</template>

<script setup>
import { ref, onMounted } from 'vue';

const props = defineProps({ 
  widgetId: String, 
  label: String 
});
const widgetContainer = ref(null);

onMounted(() => {
  const btn = document.createElement('achylo-button');
  btn.setAttribute('widget-id', props.widgetId);
  if (props.label) btn.setAttribute('label', props.label);

  btn.addEventListener('achylo:payment-success', (e) => {
    console.log('Paid:', e.detail);
  });

  widgetContainer.value.appendChild(btn);
});
</script>
```

### Next.js

```tsx
'use client';

import { useEffect, useRef } from 'react';

export function AchyloWidgetButton({ 
  widgetId, 
  label 
}: { 
  widgetId: string; 
  label?: string; 
}) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!ref.current || typeof window === 'undefined') return;

    const btn = document.createElement('achylo-button');
    btn.setAttribute('widget-id', widgetId);
    if (label) btn.setAttribute('label', label);

    ref.current.appendChild(btn);
    return () => btn.remove();
  }, [widgetId, label]);

  return <div ref={ref} />;
}
```

---

## API Reference

Base: `https://api.achylo.com`

### Create Product

```http
POST https://api.achylo.com/api/v1/products
X-API-Key: YOUR_API_KEY

{
  "name": "Monthly Subscription",
  "description": "Full access",
  "amount": "29.99",
  "currency": "USDC",
  "allowCustomAmount": false,
  "billingInterval": "monthly"
}
```

### Create Widget (link existing product)

```http
POST https://api.achylo.com/api/v1/widgets
X-API-Key: YOUR_API_KEY

{
  "resourceType": "product",
  "resourceId": "prod_abc12345",
  "originWhitelist": ["https://yourstore.com"],
  "payoutAddress": "0x...YOUR_WALLET_ADDRESS",
  "webhookUrl": "https://yourserver.com/webhooks/achylo",
  "webhookSecret": "whsec_your64hexcharsecret"
}
```

### Create Widget + Product (bundle)

Creates a new product and widget in a single request. No prior `POST /api/v1/products` call needed.

```http
POST https://api.achylo.com/api/v1/widgets/bundle
X-API-Key: YOUR_API_KEY

{
  "resourceType": "product",
  "productDetails": {
    "name": "Monthly Subscription",
    "description": "Full access",
    "amount": "29.99",
    "allowCustomAmount": false
  },
  "originWhitelist": ["https://yourstore.com"],
  "payoutAddress": "0x...YOUR_WALLET_ADDRESS",
  "webhookUrl": "https://yourserver.com/webhooks/achylo",
  "webhookSecret": "whsec_your64hexcharsecret"
}
```

**Response:** `{ "widget": { ... , "embedCode": "..." }, "product": { ... } }`

> `payoutAddress` is **required** on the bundle endpoint. `webhookUrl` and `webhookSecret` are optional.

### Public Widget SDK (no auth)

The SDK opens `https://www.achylo.com/widget-checkout/:widgetId`. That hosted checkout resolves the public widget configuration and then creates or opens the payment link.

The SDK receives a short-lived, widget-bound embed token from the public configuration endpoint. The hosted checkout uses it to preserve the configured origin whitelist. A direct hosted-checkout URL without that token is rejected when the widget has a whitelist.

```http
GET https://api.achylo.com/api/payment-links/widget-v2/:widgetId
```

Resolves public widget configuration (product name, amount, donation progress, etc.).

```http
POST https://api.achylo.com/api/payment-links/widget-v2/:widgetId/checkout
Content-Type: application/json

{ "amount": "15.00" }
```

Used by the hosted checkout after its verification step. For fixed-amount products, send an empty body `{}`. The hosted checkout receives the final checkout URL and opens the payment page.

### List Widgets

```http
GET https://api.achylo.com/api/v1/widgets
X-API-Key: YOUR_API_KEY
```

---

## Troubleshooting V2

### Widget doesn't appear
- Check `widget.js?v=2.0.4` loaded in console
- Confirm correct `widget-id` (`wgt_...`)
- Product exists and is active

### "Domain not authorized"
- Add domain to widget whitelist
- Include full `https://` prefix

### "Product not found"
- Check `resourceId` in widget
- Confirm product is `active=true`

### Popup doesn't open (variable amount)
- Check popup blockers
- Click must be direct user action

---

## Related Resources

- [Payment Links API →](/developers/payment-links) – Programmatic payment links
- [Webhooks →](/developers/webhooks) – Real-time notifications
- [API Keys →](/developers/api-keys) – Manage API keys
