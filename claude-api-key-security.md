# Keep your Claude API key secure

> Your key spends real balance, so treat it like a credential. apiToken.sale gives you controls to limit blast radius if a key ever leaks.

## Controls that limit risk

- Set a lifetime spending limit for the key.
- Choose an expiration date when temporary access should end automatically.
- Issue a separate, clearly named key per tool or environment.
- To replace a key, create the replacement, update the client, then revoke the old key.

## Basic hygiene

- Never commit keys to git or paste them into chats.
- Store keys in environment variables or a secret manager.
- Revoke and rotate immediately if a key is exposed.

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Frequently asked questions

### How do I limit damage if a key leaks?

Use a lifetime spending limit and expiration date, keep separate named keys per client, and revoke the exposed key immediately.

### Where should I store my key?

In environment variables or a secret manager — never committed to git or shared in chats.

## Related guides

- [Claude API Best Practices](./claude-api-best-practices.md)
- [Claude API Rate Limits](./claude-api-rate-limits.md)
- [Set Up Claude Code with an API Key](./claude-code-api-key.md)
- [How Billing Works on apiToken.sale](./how-billing-works.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-key-security](https://apitoken.sale/docs/learn/claude-api-key-security) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
