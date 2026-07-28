# What a Claude API gateway is

> A gateway is a thin layer between your code and the model provider. A good Claude gateway is invisible to your tools while improving access, price and control.

## What a gateway does

- Presents the standard Anthropic Messages API so tools work unchanged.
- Handles access and billing — here, prepaid balance at a discount.
- Adds per-key lifetime spending limits, optional expiration and usage visibility.

## Native, not a translation layer

apiToken.sale is Anthropic-native: point any client at https://api.apitoken.sale/v1/messages and it behaves exactly like api.anthropic.com — plus your discount and dashboard controls.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## What to look for in a gateway

- Native Anthropic API, so tools and SDKs work unchanged.
- Transparent per-token billing you can audit in a dashboard.
- Per-key controls: an optional lifetime spending limit and expiration date.
- No lock-in — prepaid balance that never expires.

## Frequently asked questions

### Does a gateway change the API?

No. A native Claude gateway speaks the standard Anthropic Messages API, so your tools and SDKs are unchanged.

### Why use a gateway instead of Anthropic directly?

For a discount, instant access without an Anthropic account, and optional lifetime spending limits and expiration dates for individual keys.

## Related guides

- [apiToken.sale vs Anthropic Direct](./apitoken-vs-anthropic-direct.md)
- [Securing Your Claude API Key](./claude-api-key-security.md)
- [Cheapest Claude API — Up to 80% Discount](./cheapest-claude-api.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-gateway](https://apitoken.sale/docs/learn/claude-api-gateway) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
