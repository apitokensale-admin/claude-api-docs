# Use the Claude API in VS Code

> Free VS Code agents like Cline and Continue accept any Anthropic-compatible endpoint, so you can code with Claude inside VS Code on discounted balance.

## Cline

```
# Cline → Settings
API Provider : Anthropic
Base URL     : https://api.apitoken.sale
API Key      : sk-pool-•••
Model        : claude-opus-4-8
```

## Continue

```
// ~/.continue/config.json
{
  "models": [{
    "title": "Claude via apiToken.sale",
    "provider": "anthropic",
    "apiBase": "https://api.apitoken.sale",
    "apiKey": "sk-pool-•••",
    "model": "claude-opus-4-8"
  }]
}
```

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Which extension and troubleshooting

Cline is a strong default for autonomous edits; Continue is lighter and good for inline chat and completions. Both are free and use your prepaid balance.

- 401 Unauthorized: the API key or base URL is wrong.
- Model not found: use a current ID such as claude-sonnet-5 or claude-opus-4-8.
- Slow or 429: reduce concurrency and respect Retry-After.

## Frequently asked questions

### Which VS Code extensions work?

Any extension that supports an Anthropic-compatible endpoint, including Cline and Continue, works with an apiToken.sale key.

### Do I need a paid extension?

No. Cline and Continue are free; you only pay for the Claude API usage against your prepaid balance.

## Related guides

- [Claude API Key for Cursor](./claude-api-key-for-cursor.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)
- [Claude API Setup in Two Minutes](./claude-api-quick-setup.md)
- [Use Claude Code Without a Subscription](./claude-code-without-subscription.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-for-vs-code](https://apitoken.sale/docs/learn/claude-api-for-vs-code) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
