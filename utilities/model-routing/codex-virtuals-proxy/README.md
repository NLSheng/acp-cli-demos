# Codex Virtuals Proxy

Local Responses API adapter for using Virtuals Chat Completions models from Codex.

Codex custom providers call `/v1/responses`. The Virtuals community endpoint currently exposes `/v1/chat/completions`. This utility runs a local server that translates Codex Responses requests to Virtuals Chat Completions requests, then translates the result back to a Responses-shaped payload.

For full Codex and Claude setup guidance, see [`../../../docs/agent-setup.md`](../../../docs/agent-setup.md).

## Run

Requires Node.js 22 or newer.

```bash
cd utilities/model-routing/codex-virtuals-proxy
cp .env.example .env
VIRTUALS_API_KEY=... npm start
```

The proxy listens at `http://127.0.0.1:8787/v1` by default.

## Codex Config

Add this to `~/.codex/config.toml`:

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

If you set `VIRTUALS_PROXY_API_KEY`, also add `env_key = "VIRTUALS_PROXY_API_KEY"` to the provider block and export the same value in the shell that starts Codex.

Use the path to `codex-model-catalog.json` from the same checkout that runs the proxy. The checked-in catalog includes the Codex-facing metadata for slugs such as `openai-gpt-55-pro`.

## Environment

- `VIRTUALS_API_KEY` - required upstream Virtuals API key.
- `VIRTUALS_BASE_URL` - optional Virtuals API root, defaults to `https://compute.virtuals.io/v1`.
- `VIRTUALS_PROXY_HOST` - optional bind host, defaults to `127.0.0.1`.
- `VIRTUALS_PROXY_PORT` - optional bind port, defaults to `8787`.
- `VIRTUALS_PROXY_API_KEY` - optional local bearer token required by the proxy.
- `VIRTUALS_PROXY_FORWARD_MAX_TOKENS=1` - optional passthrough for token caps. Leave unset for broad Virtuals model compatibility.

## Notes

This utility is meant for local development. It intentionally avoids storing credentials, and it does not replace a full hosted OpenAI-compatible proxy.

### macOS launchd

On macOS, prefer a user `launchd` service so builders can run `codex` directly without manually keeping `npm start` open in another terminal.

Create `~/Library/LaunchAgents/com.example.codex-virtuals-proxy.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.example.codex-virtuals-proxy</string>

  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/node</string>
    <string>server.mjs</string>
  </array>

  <key>WorkingDirectory</key>
  <string>/ABSOLUTE/PATH/TO/acp-cli-demos/utilities/model-routing/codex-virtuals-proxy</string>

  <key>RunAtLoad</key>
  <true/>

  <key>KeepAlive</key>
  <true/>

  <key>StandardOutPath</key>
  <string>/Users/USERNAME/Library/Logs/codex-virtuals-proxy.log</string>

  <key>StandardErrorPath</key>
  <string>/Users/USERNAME/Library/Logs/codex-virtuals-proxy.err.log</string>
</dict>
</plist>
```

Load it:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.codex-virtuals-proxy.plist
```

Unload it:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.example.codex-virtuals-proxy.plist
```

### Troubleshooting

- If Codex warns that model metadata was not found, verify `model_catalog_json` points at this directory's `codex-model-catalog.json` and that the configured `model` slug exists in that file.
- If Codex reaches `http://127.0.0.1:8787/v1/responses` but receives upstream `403 Forbidden`, verify the running proxy process was started from the same checkout and `.env` file you just configured. Multiple local copies of `acp-cli-demos` can leave a stale proxy process running with the wrong `VIRTUALS_API_KEY`.
- On macOS, prefer a `launchd` user service for this proxy so builders can launch `codex` directly without manually running `npm start` each session.
