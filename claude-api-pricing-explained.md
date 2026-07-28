# How Claude API pricing works

> Claude is billed per token — separately for input and output — with discounts for cached content. apiToken.sale keeps those mechanics identical and layers a discount on top.

*Last updated: 2026-07-17*

## Tokens, input and output

Every request is metered by tokens in (your prompt and context) and tokens out (the model's reply). Output tokens usually cost more than input, and larger models cost more per token.

## Caching and thinking

- Cache writes and cache reads are metered separately, and cache reads are much cheaper.
- Thinking tokens count toward output on reasoning-heavy calls.
- Streaming and non-streaming requests are billed the same way.

## The apiToken.sale discount

Each call is converted to official Anthropic spend, then your discount is subtracted: B2C starts at 60% off and progresses to 80% off as cumulative top-ups grow. Every request is visible in your dashboard with token-level detail.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Claude API token pricing by model

Larger models cost more per token: Opus is the premium tier, Sonnet is the balanced default, and Haiku is the cheapest. Your discount applies to all of them, so the ranking stays the same but every price is lower.

| Model | Official in / out ($ per 1M) | Here from (−60%) | Best (−80%) |
|---|---|---|---|
| Claude Opus 4.8 | $5 / $25 | $2 / $10 | $1 / $5 |
| Claude Opus 4.7 | $5 / $25 | $2 / $10 | $1 / $5 |
| Claude Sonnet 5 | $3 / $15 | $1.20 / $6 | $0.60 / $3 |
| Claude Sonnet 4.6 | $3 / $15 | $1.20 / $6 | $0.60 / $3 |
| Claude Haiku 4.5 | $1 / $5 | $0.40 / $2 | $0.20 / $1 |

➜ [Per-model pages with cache rates and context windows](https://apitoken.sale/models)

## Frequently asked questions

### How is the Claude API priced?

Per token, split into input and output, with separate cheaper rates for cache reads. Larger models cost more per token.

### How does the discount apply?

Official spend is calculated first, then your B2C discount (60% up to 80%) is subtracted before it touches your balance.

### How are Claude API tokens priced?

Per token, split into input and output, with cheaper cache reads. apiToken.sale applies your 60–80% discount on top of the official token rates.

## Related guides

- [Cheapest Claude API — Up to 80% Discount](./cheapest-claude-api.md)
- [How to Save Tokens on the Claude API](./save-tokens-on-claude-api.md)
- [How Billing Works on apiToken.sale](./how-billing-works.md)
- [apiToken.sale vs Anthropic Direct](./apitoken-vs-anthropic-direct.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-pricing-explained](https://apitoken.sale/docs/learn/claude-api-pricing-explained) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
