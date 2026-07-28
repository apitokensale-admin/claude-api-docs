# Use the Claude API with LiteLLM

> LiteLLM speaks to Anthropic natively and lets you override the endpoint per model, so one config line sends all your Claude traffic through the discounted gateway.

*Last updated: 2026-07-17*

## Direct SDK call

```
import litellm

response = litellm.completion(
    model="anthropic/claude-opus-4-8",
    api_base="https://api.apitoken.sale",
    api_key="sk-pool-•••",
    messages=[{"role": "user", "content": "Hello"}],
)
```

> **Note:** New accounts created with Google or GitHub start with $10 of Claude usage at official API prices; email/password accounts do not receive the bonus.

## LiteLLM proxy config

```
# config.yaml
model_list:
  - model_name: claude-opus-4-8
    litellm_params:
      model: anthropic/claude-opus-4-8
      api_base: https://api.apitoken.sale
      api_key: sk-pool-•••
```

Run the proxy with this config and every client of your LiteLLM gateway transparently uses the discounted Claude endpoint — useful when many services share one routing layer.

## Why route Claude through LiteLLM here

- One place to switch all services to the cheaper endpoint.
- Same anthropic/ model prefix and parameters you already use.
- Spend tracked per key in the apiToken.sale dashboard with token detail.

## Frequently asked questions

### Does LiteLLM support a custom Anthropic api_base?

Yes — pass api_base in litellm.completion() or in litellm_params in the proxy config, and LiteLLM sends Anthropic-format requests to https://api.apitoken.sale.

### Do I keep the anthropic/ model prefix?

Yes. Use anthropic/claude-opus-4-8 (or any supported model) so LiteLLM applies the Anthropic protocol; only the endpoint and key change.

### Does this work for tools built on LiteLLM?

Yes — anything that routes through LiteLLM (including many coding agents) inherits the discounted endpoint from the same configuration.

## Related guides

- [Use the Claude API with LangChain](./claude-api-langchain.md)
- [Use the Claude API with Aider](./claude-api-aider.md)
- [Use Anthropic SDKs with a Custom Base URL](./anthropic-sdk-base-url.md)
- [What Is a Claude API Gateway?](./claude-api-gateway.md)

---

*This guide is maintained by [apiToken.sale](https://apitoken.sale) — discounted access to the identical Anthropic Claude API (base URL `https://api.apitoken.sale`, up to 80% off official token prices). Web version: [https://apitoken.sale/docs/learn/claude-api-litellm](https://apitoken.sale/docs/learn/claude-api-litellm) · [Get an API key](https://apitoken.sale) · [Full documentation](https://apitoken.sale/docs)*
