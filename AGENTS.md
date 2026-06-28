# Working with CardOS — agent guide

This file teaches an AI coding agent how to integrate and operate **[CardOS](https://cardos.dev)** — a virtual-card issuing platform — correctly and safely. It follows the [AGENTS.md](https://agents.md) convention and is read by Cursor, Claude Code, Codex, and other agents. Drop it into a project that uses CardOS.

## What CardOS is

A REST API to **issue and manage virtual cards** for end users: products, balances, card lifecycle (issue / freeze / close / PIN / controls / reveal), transactions, deposits, statements, analytics, disputes, KYC, and signed webhooks.

- **Base URL:** `https://cardos.dev/api/v1`
- **Auth:** `Authorization: Bearer <CARDOS_API_KEY>`
- **Sandbox vs live:** the key prefix decides. `cms_sk_test_…` → sandbox (no real money). `cms_sk_live_…` → production.
- Get a key: <https://cardos.dev/partner/developers>

## How to call it (prefer these, in order)

1. **TypeScript / JS → use the SDK** `cardos` (npm). Typed, zero-dependency, handles idempotency + retries.
   ```ts
   import { CardOS } from 'cardos';
   const cardos = new CardOS({ apiKey: process.env.CARDOS_API_KEY! });
   const card = await cardos.cards.issue({ externalUserRef: '123456' });
   ```
2. **Inside an AI assistant → use the MCP server** [`cardos-mcp`](https://github.com/CMSCardOS/cardos-mcp). Exposes every operation as a tool.
3. **Other languages → raw REST.** See <https://cardos.dev/reference> and `openapi.yaml`.

Do **not** hand-roll an HTTP client in TypeScript when the SDK exists — it already encodes the safety rules below.

## Non-negotiable rules

- **Never put the API key in client-side code or commits.** It lives in server-side env / secret storage. A `cms_sk_live_…` key in a browser bundle is a critical leak.
- **Money operations are idempotent** — `cards.issue` and `deposits.create` carry an `Idempotency-Key`. When you retry, reuse the operation; never loop "until it works" without idempotency, or you'll double-issue / double-charge.
- **Default to sandbox.** Develop and test with `cms_sk_test_…`. Only switch to a live key when the human explicitly asks, and confirm before any live money action.
- **Never log or display full card numbers.** Card details come back masked. Full PAN/CVV are delivered only through the one-time hosted link from `cards.reveal(...)` — surface that link to the end user; never fetch, store, or print raw card data yourself.
- **Verify webhook signatures.** Use `verifyWebhookSignature(secret, header, rawBody)` from the SDK with the **raw** body. Reject unverified or stale deliveries.
- **Money math is integer.** Amounts are minor units (cents) / micro-USD strings — never parse them into floats.

## Common flows

**Issue a card for a user**
```ts
const products = await cardos.products.list();
const product = products.find((p) => !p.kyc_required) ?? products[0];
const card = await cardos.cards.issue({ externalUserRef, product: product?.product_code });
// Show the user their card via a hosted screen, not raw data:
const session = await cardos.cards.session(card.card_id!);   // session.manage_url
```

**Top up a balance (sandbox)**
```ts
const dep = await cardos.deposits.create({ externalUserRef, amount: '100' });
if (cardos.mode === 'test') await cardos.deposits.confirmSandbox(dep.deposit_id);
```

**Handle a webhook (Express-style)**
```ts
app.post('/cardos/webhook', express.raw({ type: '*/*' }), (req, res) => {
  if (!verifyWebhookSignature(SECRET, req.header('x-cardos-signature'), req.body.toString())) return res.sendStatus(400);
  const event = JSON.parse(req.body.toString());
  // event.type: 'transaction' | 'balance' | 'issued' | 'card_status' | 'kyc'
  res.sendStatus(200);
});
```

## Errors

Every non-2xx throws a typed `CardOSError` (`status`, `code`, `message`). Handle `401` (key), `409` (state, e.g. card closed), `429` (rate limit — the SDK already retries).

## Links

- Docs <https://cardos.dev/docs> · Reference <https://cardos.dev/reference> · OpenAPI <https://cardos.dev/openapi-v1.yaml>
- SDK <https://github.com/CMSCardOS/cardos-sdk> · MCP <https://github.com/CMSCardOS/cardos-mcp>
