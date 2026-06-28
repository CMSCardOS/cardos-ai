# CardOS API reference (for the `cardos` skill)

Base URL `https://cardos.dev/api/v1` · Auth `Authorization: Bearer <CARDOS_API_KEY>` · Money = minor units (cents) / decimal strings.

## SDK surface (`cardos`)

| Namespace | Methods |
|-----------|---------|
| `products` | `list()`, `ratesByMerchant(merchant)` |
| `balance` | `get(externalUserRef)` |
| `cards` | `issue({externalUserRef, product?})` ⟳, `get(id)`, `freeze(id)`, `unfreeze(id)`, `close(id)`, `setPin(id, pin)`, `setControls(id, controls)`, `reveal(id)`, `session(id)`, `transactions(id, {limit?})` |
| `deposits` | `create({externalUserRef, amount, method?})` ⟳, `confirmSandbox(id)` |
| `statements` | `get(externalUserRef, {days?})` |
| `analytics` | `spending(externalUserRef, {days?})` |
| `disputes` | `file({transactionId, reason, note?})`, `list({...})`, `get(id)`, `update(id, {...})` |
| `kyc` | `start({externalUserRef, sort?})`, `status(uuid)` |
| `webhooks` | `register({url, events?})`, `list()` |
| `sandbox` | `simulateTransaction(id, {type?, amount, merchant?, mcc?, country?})` |

⟳ = idempotent (carries `Idempotency-Key`). Top-level: `cardos.mode` → `'test' | 'live'`.

## MCP tools (`cardos-mcp`)

Same operations as snake_case tools: `list_products`, `get_balance`, `issue_card`, `get_card`, `freeze_card`, `unfreeze_card`, `close_card`, `set_card_pin`, `set_card_controls`, `reveal_card`, `create_card_session`, `list_card_transactions`, `create_deposit`, `confirm_deposit_sandbox`, `simulate_transaction_sandbox`, `get_statement`, `get_spending_analytics`, `file_dispute`, `list_disputes`, `get_dispute`, `update_dispute`, `start_kyc`, `get_kyc_status`, `register_webhook`, `list_webhooks`.

## Errors

`CardOSError` with `status`, `code`, `message`. Common: `401` invalid key · `404` not found · `409` invalid state (e.g. card closed) · `422` validation · `429` rate limit (SDK retries automatically).

## Webhooks

Header `X-CardOS-Signature: t=<unix>,v1=<hex>`, where `v1 = HMAC_SHA256(secret, "<t>.<raw_body>")`. Verify with the raw body:

```ts
import { verifyWebhookSignature } from 'cardos';
const ok = verifyWebhookSignature(endpointSecret, signatureHeader, rawBody); // checks HMAC + freshness
```

Event types: `transaction`, `balance`, `issued`, `card_status`, `kyc`. Treat webhooks as notifications — re-fetch via the API for the source of truth before crediting anything.
