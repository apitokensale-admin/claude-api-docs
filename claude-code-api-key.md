# Use Claude Code with an apiToken.sale key

> Claude Code reads two environment variables. Point them at apiToken.sale and you keep every feature while billing against discounted prepaid balance.

## Two variables

```
export ANTHROPIC_BASE_URL=https://api.apitoken.sale
export ANTHROPIC_API_KEY=sk-pool-•••

# then just run
claude
```

That is the whole setup. Use claude-opus-4-8 for hard work and claude-sonnet-5 for everyday coding.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Verify and choose a model

Run a small prompt first to confirm the key works, then set your default model. If Claude Code reports an auth error, re-check both environment variables and restart your shell so they are exported.

- Everyday coding: claude-sonnet-5.
- Hard refactors and long sessions: claude-opus-4-8.
- See per-request token usage in the dashboard to track spend.

## Frequently asked questions

### How do I point Claude Code at apiToken.sale?

Set ANTHROPIC_BASE_URL and ANTHROPIC_API_KEY to your apiToken.sale endpoint and key, then run claude.

### Do I keep all Claude Code features?

Yes — only billing changes, from subscription to discounted prepaid usage.

## Related guides

- [Use Claude Code Without a Subscription](./claude-code-without-subscription.md)
- [Claude API Key for Cursor](./claude-api-key-for-cursor.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)
- [Best Claude Model for Coding](./best-claude-model-for-coding.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-code-api-key](https://apitoken.sale/docs/learn/claude-code-api-key) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
