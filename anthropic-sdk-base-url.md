# Point the Anthropic SDK at apiToken.sale

> The official Anthropic SDKs let you override the base URL, so switching to apiToken.sale is a one-line change — your model IDs and message code stay exactly the same.

## Python

```
from anthropic import Anthropic

client = Anthropic(
    base_url="https://api.apitoken.sale",
    api_key="sk-pool-•••",
)
msg = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

## TypeScript

```
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "https://api.apitoken.sale",
  apiKey: "sk-pool-•••",
});
const msg = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello" }],
});
```

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## Verify the switch worked

After changing the base URL, make one request and confirm you get a normal Anthropic response. Streaming, tool use and system prompts all behave exactly as with api.anthropic.com — only the billing endpoint changed.

- A 401 means the key or base URL is wrong — re-check both.
- Keep the same model IDs; no code around messages needs to change.
- Read usage per request in the dashboard to confirm spend and your discount.

## Frequently asked questions

### Can I keep using the official Anthropic SDK?

Yes. Set base_url (Python) or baseURL (TypeScript) to apiToken.sale and everything else stays the same.

### Do model IDs change?

No. Use the same model IDs such as claude-opus-4-8 and claude-sonnet-5.

## Related guides

- [Claude API Setup in Two Minutes](./claude-api-quick-setup.md)
- [Claude API in VS Code (Cline, Continue)](./claude-api-for-vs-code.md)
- [Use Claude Code Without a Subscription](./claude-code-without-subscription.md)
- [Claude API Key for Cursor](./claude-api-key-for-cursor.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/anthropic-sdk-base-url](https://apitoken.sale/docs/learn/anthropic-sdk-base-url) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
