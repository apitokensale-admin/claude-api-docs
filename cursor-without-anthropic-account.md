# Run Claude in Cursor without an Anthropic account

> If you cannot or would rather not create an Anthropic account, apiToken.sale issues its own key that Cursor accepts as an Anthropic provider.

## Why this works

Cursor talks to the Anthropic Messages API. apiToken.sale exposes exactly that API, so Cursor cannot tell the difference — it just uses your key and base URL.

## Set it up

```
# Cursor → Settings → Models → Anthropic API
Base URL : https://api.apitoken.sale
API key  : sk-pool-•••
Model    : claude-opus-4-8
```

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## What you keep

- The full Claude line — Opus, Sonnet and Haiku — on one key.
- Standard Anthropic behaviour: streaming, tool use, system prompts.
- An optional lifetime spending limit and expiration date per key, plus token-level usage in the dashboard.

Nothing about how you use Cursor changes; you simply source the key from apiToken.sale instead of Anthropic.

## Frequently asked questions

### Do I need an Anthropic account for this?

No. apiToken.sale provides the key and balance, so no Anthropic account is required.

### Is the integration official Anthropic API?

Cursor uses the standard Anthropic Messages API; apiToken.sale serves that same API at a discount.

## Related guides

- [Claude API Key for Cursor](./claude-api-key-for-cursor.md)
- [Claude API from Russia and Restricted Regions](./claude-api-for-russia.md)
- [How to Buy a Claude API Key](./how-to-buy-claude-api-key.md)
- [apiToken.sale vs Anthropic Direct](./apitoken-vs-anthropic-direct.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/cursor-without-anthropic-account](https://apitoken.sale/docs/learn/cursor-without-anthropic-account) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
