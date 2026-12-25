# MCP servers

Run `fish mcp/setup.fish` to register the servers below with each client.

| File | Contents |
|------|----------|
| `servers.json` | stdio servers |
| `local-servers.json` | local HTTP servers |
| `remote-servers.json` | remote HTTP/SSE servers |

## Adding a server

Copilot and Codex configs are also managed by chezmoi, which overwrites whatever `setup.fish` writes there.
Keep these three in sync:

- `mcp/servers.json` (or the local/remote variant)
- `dot_copilot/mcp-config.json`
- `dot_codex/modify_private_config.toml`

To skip a client for a stdio server, add `"exclude_clients"` to its entry (`desktop`, `copilot`, `codex`, `agy`).

## Environment variables

Secrets are not stored in config; servers read them from the environment of the client that launches them.

| Client | Behavior |
|--------|----------|
| Claude Code | Inherits the launching shell's environment |
| Codex | Passes only a default allowlist (HOME, PATH, ...); list extra names in `env_vars` |
| Copilot | Not documented; pass explicitly via `env` with `${VAR}` expansion |
| Claude Desktop | GUI app, does not see shell variables |

## playwright-login

A visible Chrome on a dedicated profile, for sites that need a login. Registered with Claude Code only.
Use `playwright-mcp` (headless, no login) for everything else.

- The profile lives in `~/.local/share/agent-browser/profile` on each machine and holds live sessions. Never commit, sync, or copy it.
- Log in by hand in the window the agent opens. The session persists across restarts.
- Log in only to sites where a mistaken action is harmless. Keep mail, payments, cloud consoles, password managers, and SSO parent accounts out.
- Launching the browser and opening a new tab take window focus, so ask the agent to stay in one tab.
- Only one session can use the profile at a time.

## grafana

[mcp-grafana](https://github.com/grafana/mcp-grafana) (installed via Nix). Works with Amazon Managed Grafana using a service account token (max TTL 30 days).
Not registered with Claude Desktop.

Set the variables before starting the client:

```fish
set -x GRAFANA_URL https://g-xxxx.grafana-workspace.<region>.amazonaws.com
set -x GRAFANA_SERVICE_ACCOUNT_TOKEN glsa_xxxx
claude
```

If they are unset, only the grafana server fails to connect.
