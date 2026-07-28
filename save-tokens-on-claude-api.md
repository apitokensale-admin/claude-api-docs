# How to save tokens on the Claude API

> Your discount lowers the price per token; these tactics lower the number of tokens. Together they compound into a much smaller bill.

## Use prompt caching

Long, stable context — system prompts, large files, tool definitions — should be cached. Cache reads cost a fraction of fresh input tokens, so repeated context becomes cheap.

## Pick the right model

Do not send every request to Opus. Route cheap or high-volume work to Haiku, keep everyday coding on Sonnet, and reserve Opus for genuinely hard reasoning.

## Trim context

- Send only the files and history a task actually needs.
- Summarize long threads instead of resending them in full.
- Cap max_tokens to what the response really requires.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Frequently asked questions

### What is the single biggest token saver?

Prompt caching for large, repeated context, combined with choosing the cheapest model that can do the job.

### Do these tips stack with the discount?

Yes. The discount lowers price per token; these tactics lower token count, so the savings multiply.

## Related guides

- [Claude API Pricing Explained](./claude-api-pricing-explained.md)
- [Cheapest Claude API — Up to 80% Discount](./cheapest-claude-api.md)
- [Claude Haiku API Access](./claude-haiku-api.md)
- [Claude Opus vs Sonnet — Which to Use](./claude-opus-vs-sonnet.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/save-tokens-on-claude-api](https://apitoken.sale/docs/learn/save-tokens-on-claude-api) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
