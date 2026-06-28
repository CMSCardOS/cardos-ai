---
name: cardos
description: Issue and manage virtual cards with CardOS — create cards for users, top up balances, pull transactions, set spend controls, handle disputes/KYC, and verify webhooks. Use when the user mentions CardOS, virtual cards, card issuing, or asks to issue/freeze/top-up a card.
---

# CardOS — virtual card issuing

Operate the [CardOS](https://cardos.dev) API to issue and manage virtual cards. Two ways to call it — pick by context:

- **This project has the `cardos-mcp` server connected** → use its MCP tools (`issue_card`, `get_balance`, …). Prefer this when available.
- **Otherwise, write code with the `cardos` SDK** (`npm install cardos`). Typed, zero-dependency, idempotent.

## Setup

A key is required: `CARDOS_API_KEY` in the server environment. `cms_sk_test_…` = sandbox (no real money), `cms_sk_live_…` = production. If it's missing, point the user to <https://cardos.dev/partner/developers>. **Never** write the key into source or commits.

## Safety rules (always)

1. **Default to sandbox.** Use a `cms_sk_test_…` key unless the user explicitly asks for live. Confirm before any live money action.
2. **Money ops are idempotent.** `cards.issue` / `deposits.create` carry an `Idempotency-Key` — never retry a money call without it.
3. **Never display or log full card numbers.** Use the hosted `reveal` / `session` links to show details to the end user; don't fetch or store raw PAN/CVV.
4. **Verify webhooks** with `verifyWebhookSignature` using the raw body.
5. Amounts are integer minor units / decimal strings — never floats.

## Typical task: issue a card for a user

```ts
import { CardOS } from 'cardos';
const cardos = new CardOS({ apiKey: process.env.CARDOS_API_KEY! });

const products = await cardos.products.list();
const product = products.find((p) => !p.kyc_required) ?? products[0];

// (sandbox) fund first, then issue
const dep = await cardos.deposits.create({ externalUserRef: '123456', amount: '100' });
if (cardos.mode === 'test') await cardos.deposits.confirmSandbox(dep.deposit_id);

const card = await cardos.cards.issue({ externalUserRef: '123456', product: product?.product_code });
const session = await cardos.cards.session(card.card_id!); // give session.manage_url to the user
```

## Reference

Full API surface, error handling and webhook details: see [REFERENCE.md](./REFERENCE.md). For deeper integration guidance, read the project's `AGENTS.md` if present.
