# Use Codex CLI with apiToken.sale

> OpenAI's Codex CLI speaks the Responses API, not Chat Completions. Point it at apiToken.sale with a separate provider profile and every GPT model on your key works in the terminal — your normal Codex login stays untouched.

*Last updated: 2026-08-10*

## Set up a separate profile

Codex reads providers from `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` on Windows). Keeping apiToken.sale in its own profile means your existing ChatGPT login and default settings are never overwritten.

```toml
model = "gpt-5.6-sol"
model_provider = "apitoken"

[model_providers.apitoken]
name = "apiToken.sale"
base_url = "https://router.apitoken.sale/v1"
wire_api = "responses"
env_key = "APITOKEN_API_KEY"
```

Then export the key and start Codex:

```bash
export APITOKEN_API_KEY=sk-pool-•••

codex
```

Two details decide whether the connection works:

- `base_url` must end in `/v1` — exactly `https://router.apitoken.sale/v1`.
- `wire_api` must be `"responses"`. Codex requires a full Responses API; a Chat Completions adaptation is not enough. (`responses` is also the default when the field is omitted.)

## Models

Pass any GPT model ID your key can reach:

- `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna` — the current flagship line.
- `gpt-5.5` — the everyday default for coding sessions.
- `gpt-5.4` — the cheaper option for high-volume, simpler edits.

Switch models with `model = "…"` in the profile, or with `codex --model gpt-5.5`.

## Web search

Codex ships with its hosted web search tool enabled by default (`cached` mode). That tool is executed by OpenAI's own servers and billed per call, so the apiToken.sale endpoint does not run it: the declaration is accepted and ignored, and the model simply has no web search tool. Everything else — file edits, shell commands, `apply_patch`, plan updates, sub-agents — works normally.

If you want Codex to stop offering the tool at all, add one line at the **top level** of `config.toml` (not inside a `[model_providers.*]` table, or TOML will silently attach it to that table):

```toml
web_search = "disabled"
```

## Supported Codex versions

Codex CLI 0.146 and 0.147 are both supported. The two releases describe their tool set differently on the wire — 0.147 groups the local tools inside a `functions` namespace — and the endpoint accepts both shapes, so you do not need to pin an older version.

## Frequently asked questions

### Do I need an OpenAI account?

No. The key from apiToken.sale is the only credential involved, and Codex reads it from `APITOKEN_API_KEY` in your shell.

### Will this break my existing Codex setup?

No. A named provider profile only applies when it is selected. Your default profile and any ChatGPT login stay exactly as they were.

### Does streaming work?

Yes. Codex streams by default, and the endpoint serves the Responses event stream natively.

### Can I use the same key for Claude and Gemini?

Yes. One key covers every model on the account; only the base URL and wire format differ per client. See the other guides in this repository for Claude Code, Cursor, Aider and the SDKs.

### The CLI reports an error right after the first prompt — what do I check?

In order: the key is exported in the shell you launched Codex from; `base_url` ends in `/v1`; `wire_api = "responses"`; the model ID is one of those listed above; and your balance is positive.

---

Get a key at [apitoken.sale](https://apitoken.sale).
