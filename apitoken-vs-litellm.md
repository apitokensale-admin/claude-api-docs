# apiToken.sale vs LiteLLM

> LiteLLM is great if you want to self-host a proxy across many providers. apiToken.sale is the opposite trade-off: nothing to run, and the Claude balance comes discounted.

## Self-hosted vs hosted

- LiteLLM: you run and maintain the proxy, and you still fund each provider yourself.
- apiToken.sale: fully hosted native Anthropic endpoint, no infrastructure to manage.
- apiToken.sale adds a 60–80% discount on Claude spend that a bare proxy cannot.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## When to choose each

- apiToken.sale — you want a hosted, discounted Claude endpoint with nothing to run.
- LiteLLM — you want to self-host a unified proxy across many providers you fund yourself.
- You can even put LiteLLM in front of an apiToken.sale key to keep the discount underneath.

## Frequently asked questions

### Does LiteLLM discount Claude?

No. LiteLLM routes to providers you fund yourself; the discount comes from apiToken.sale's pooled prepaid balance.

### Do I need to host anything with apiToken.sale?

No — it is a hosted endpoint. You only change your base URL and key.

## Related guides

- [apiToken.sale vs Portkey for Claude](./apitoken-vs-portkey.md)
- [apiToken.sale vs OpenRouter for Claude](./apitoken-vs-openrouter.md)
- [What Is a Claude API Gateway?](./claude-api-gateway.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/apitoken-vs-litellm](https://apitoken.sale/docs/learn/apitoken-vs-litellm) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
