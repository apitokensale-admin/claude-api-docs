# apiToken.sale vs Portkey

> These tools solve different problems. Portkey sits in front of provider keys you already own; apiToken.sale is where the Claude key and discounted balance come from.

## Different jobs

Portkey adds routing, caching, and observability on top of API keys you bring. It does not sell you Claude access or a discount — you still need a funded Anthropic account behind it.

apiToken.sale is the source of the key and balance: a native Anthropic endpoint at https://api.apitoken.sale with up to 80% off, no Anthropic account required.

## They can even combine

If you like Portkey's observability, you can point it at an apiToken.sale key as the Anthropic provider and get the discount underneath.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Frequently asked questions

### Does Portkey give me a Claude discount?

No — Portkey is a gateway over keys you already own. apiToken.sale is what provides the discounted Claude key and balance.

### Can I use both together?

Yes. Use an apiToken.sale key as Portkey's Anthropic provider to keep observability while paying less.

## Related guides

- [apiToken.sale vs OpenRouter for Claude](./apitoken-vs-openrouter.md)
- [What Is a Claude API Gateway?](./claude-api-gateway.md)
- [Cheapest Claude API — Up to 80% Discount](./cheapest-claude-api.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/apitoken-vs-portkey](https://apitoken.sale/docs/learn/apitoken-vs-portkey) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
