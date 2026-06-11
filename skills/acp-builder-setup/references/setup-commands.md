# ACP Builder Setup Commands

## Symlink Skills For Local Development

```bash
scripts/install-local-skills.sh --mode symlink --target both
```

## Copy Skills For One-Off Installs

```bash
scripts/install-local-skills.sh --mode copy --target both
```

## Codex Virtuals Proxy

```bash
cd utilities/model-routing/codex-virtuals-proxy
cp .env.example .env
VIRTUALS_API_KEY=... npm start
```

Add to `~/.codex/config.toml`:

```toml
model = "openai-gpt-55-pro"
model_provider = "virtuals_proxy"
model_reasoning_effort = "xhigh"
model_context_window = 1000000
model_catalog_json = "/ABSOLUTE/PATH/TO/acp-cli-demos/utilities/model-routing/codex-virtuals-proxy/codex-model-catalog.json"

[model_providers.virtuals_proxy]
name = "Virtuals via local Responses proxy"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
```

Use the absolute path from the same checkout that started the proxy. Do not mix multiple local copies of `acp-cli-demos`.

If Codex warns that model metadata was not found, confirm `model_catalog_json` points at the checked-in catalog file and that the selected `model` slug exists in that file.

If Codex reaches `http://127.0.0.1:8787/v1/responses` but gets upstream `403 Forbidden`, the most common cause is a stale proxy process started from a different checkout with a different `.env`. Restart the proxy from the intended checkout and re-test.

### Optional: macOS launchd

On macOS, prefer a `launchd` user service so builders can run `codex` directly without manually keeping `npm start` open in another terminal.

## Claude Code Virtuals Router

```bash
npm install -g @anthropic-ai/claude-code
npm install -g @musistudio/claude-code-router

mkdir -p "$HOME/.claude-code-router"
cp utilities/model-routing/claude-virtuals-router/config.example.json \
  "$HOME/.claude-code-router/config.json"

export VIRTUALS_API_KEY=...
ccr code
```

## Claude Desktop Upload

Upload these ZIPs from Claude settings:

- `packages/claude-desktop/acp-builder-setup.zip`
- `packages/claude-desktop/acp-paid-subscription-checkout.zip`

After upload, enable each skill in Claude's Skills settings.
