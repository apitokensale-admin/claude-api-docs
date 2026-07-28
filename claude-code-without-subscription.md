# Claude Code without the $200/month plan

> Claude Code does not have to mean a fixed monthly plan. Point it at an API key with prepaid balance and you pay per token — ideal if your usage is spiky or you just want to try it.

## Two environment variables

```
export ANTHROPIC_BASE_URL=https://api.apitoken.sale
export ANTHROPIC_API_KEY=sk-pool-•••

# then just run
claude
```

That is the entire change. Claude Code keeps every feature — it simply bills against your prepaid balance at a discount instead of a subscription.

## When pay-as-you-go wins

- Occasional or bursty usage where a flat monthly fee is wasteful.
- Trying Claude Code before committing to a plan.
- Keeping several tools on one balance and one key.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Frequently asked questions

### Does Claude Code work with a custom API key?

Yes. Set ANTHROPIC_BASE_URL and ANTHROPIC_API_KEY and Claude Code uses your key and balance directly.

### Do I lose any features?

No. Claude Code behaves identically; only billing changes from a subscription to prepaid per-token usage.

## Related guides

- [Claude API Key for Cursor](./claude-api-key-for-cursor.md)
- [Cheapest Claude API — Up to 80% Discount](./cheapest-claude-api.md)
- [Claude Opus API Access](./claude-opus-api.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-code-without-subscription](https://apitoken.sale/docs/learn/claude-code-without-subscription) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
