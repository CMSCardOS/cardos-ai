# CardOS — project instructions for Claude Code

This project integrates CardOS (virtual card issuing). Follow the agent guide in [AGENTS.md](./AGENTS.md) and the [`cardos` skill](./skills/cardos/SKILL.md).

Key rules:
- Use the `cardos` npm SDK (or the `cardos-mcp` server if connected) — don't hand-roll HTTP.
- API key (`CARDOS_API_KEY`) is server-side only; `cms_sk_test_…` = sandbox. Default to sandbox; confirm before live money actions.
- Money ops are idempotent; never display/log full card numbers (use hosted reveal/session links); verify webhook signatures with the raw body.
