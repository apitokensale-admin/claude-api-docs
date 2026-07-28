# Understanding Claude API rate limits

> Rate limits keep the gateway stable and your balance safe. Handling them well means smoother tools and no wasted spend.

## Traffic limits and spending guardrails

apiToken.sale does not publish a fixed RPM table. A 429 can represent a gateway or upstream capacity limit. The dashboard does not configure request throughput: its per-key guardrails are an optional lifetime spending limit and expiration date.

## Handling a 429

- Respect the Retry-After header and back off exponentially.
- Reduce concurrency rather than hammering the endpoint.
- Contact support if you need sustained higher throughput.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Frequently asked questions

### What are the Claude API rate limits?

apiToken.sale does not publish a fixed RPM number. If you receive a 429, honor Retry-After, back off and reduce concurrency; contact support when you need sustained higher throughput.

### What should I do on a 429?

Respect Retry-After, back off, and reduce concurrency; contact support for sustained higher limits.

## Related guides

- [Claude API Best Practices](./claude-api-best-practices.md)
- [Streaming with the Claude API](./claude-api-streaming.md)
- [How Billing Works on apiToken.sale](./how-billing-works.md)
- [Securing Your Claude API Key](./claude-api-key-security.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-rate-limits](https://apitoken.sale/docs/learn/claude-api-rate-limits) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
