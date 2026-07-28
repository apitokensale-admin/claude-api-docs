# Cutting costs with Claude prompt caching

> If you send the same large context repeatedly — system prompts, files, tool definitions — caching turns those tokens from expensive to nearly free.

## How caching saves money

Cache writes and cache reads are metered separately, and cache reads cost a fraction of fresh input tokens. Stable, reused context is the ideal candidate.

## It stacks with your discount

Caching lowers the token count; your apiToken.sale discount lowers the price per token. Together they compound into a much smaller bill, and every cache line is visible in your usage breakdown.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Frequently asked questions

### How much does prompt caching save?

Cache reads cost a fraction of fresh input tokens, so repeated large context becomes far cheaper.

### Does caching work with the discount?

Yes — caching reduces token count and the discount reduces price per token, so the savings multiply.

## Related guides

- [How to Save Tokens on the Claude API](./save-tokens-on-claude-api.md)
- [Claude API Pricing Explained](./claude-api-pricing-explained.md)
- [Cheapest Claude API — Up to 80% Discount](./cheapest-claude-api.md)
- [How Billing Works on apiToken.sale](./how-billing-works.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-prompt-caching](https://apitoken.sale/docs/learn/claude-api-prompt-caching) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
