# Dokman for Claude

Dokman connects Claude to your self-hosted Dokploy. Ask Claude which services are unhealthy, what failed in the
last deployment, or what a container logged. With your approval, Claude can also deploy, rebuild, restart, or
cancel a deployment for services your Dokploy account can already access.

This plugin is a thin package of skills and one remote MCP server reference. It contains no local server, scripts,
hooks, or telemetry. The only network destination the plugin configures is `https://mcp.dokman.dev/mcp`. The
browser sign-in page for OAuth is served by `https://app.dokman.dev`.

## What it adds

Three skills teach Claude the safe Dokman workflow:

- **`dokman-deploy`** resolves the service, confirms the target and action, calls the right deploy/rebuild/restart
  or cancel tool, polls `pending` deployments, and reports the real result.
- **`dokman-triage`** checks server health, finds failed or running deployments, reads the relevant logs,
  correlates recent notifications, and summarizes the likely cause. It never deploys during triage.
- **`dokman-logs`** reads service or deployment logs, keeps the tail within limits, and summarizes errors and
  truncation instead of dumping the whole log.

## Requirements

- A Dokman account with a connected Dokploy workspace.
- A Claude plan that supports connectors.
- The Deploy toggle on the consent screen only if you want Claude to change services.

## Install in Claude apps

Once Dokman is listed in the Claude directory, open **Settings → Connectors**, find **Dokman**, and connect it.

To use it before the listing is available, add a custom connector:

1. Open **Settings → Connectors → Add custom connector**.
2. Paste `https://mcp.dokman.dev/mcp`.
3. Sign in to Dokman and approve the workspace.
4. Leave **Deploy** on for deploy access, or turn it off for read-only.

For a connection that can never change anything, use `https://mcp.dokman.dev/mcp/readonly` instead.

## Install in Claude Code

Once the plugin is in the directory, open `/plugin`, find **Dokman**, and install it. Then run `/mcp` and connect
the Dokman server.

You can also install it directly from this repository's marketplace:

```bash
/plugin install dokman --marketplace nativewit/dokman-claude-plugin
```

To add the server manually:

```bash
claude mcp add --transport http dokman https://mcp.dokman.dev/mcp
```

Then run `/mcp` and complete the browser sign-in.

## Tools

Read tools:

- `dokman_list_projects`
- `dokman_list_services`
- `dokman_get_service`
- `dokman_list_deployments`
- `dokman_get_deployment_logs`
- `dokman_get_service_logs`
- `dokman_server_health`
- `dokman_list_notifications`

Deploy tools, listed on the full endpoint and callable only with the `deploy` scope:

- `dokman_deploy_service`
- `dokman_rebuild_service`
- `dokman_restart_service`
- `dokman_cancel_deployment`
- `dokman_rebuild_compose`

The exact parameters and result shapes are in the
[tool reference](https://docs.dokman.dev/mcp-tools).

## Safety

Deploy tools are destructive. Claude is instructed to confirm the service and action before calling one, but the
check that matters is your OAuth grant: a client with the Deploy scope can act on any service you can act on.
Turn Deploy off on the consent screen, or use the read-only endpoint, when Claude should never change anything.

Dokman keeps the same permissions as your Dokploy account. It cannot reach a workspace you have not connected, a
project you are not a member of, or another team. Every tool call is audited; bodies and secrets are not stored.

## Data and privacy

Claude sends tool calls to Dokman. Dokman talks to your Dokploy with the access key you already gave it and
returns only the data the tool asked for. The assistant's provider receives the result so it can answer you;
their terms and privacy policy also apply.

Dokman keeps the client name, workspace, granted scopes, and a short audit record of tool calls. It does not keep
the content the client reads or sends. Access passes last 1 hour, refresh tokens up to 30 days, and audit records
about 90 days.

Read the [Privacy Policy](https://dokman.dev/privacy) and [Terms of Service](https://dokman.dev/terms).

## Troubleshooting

| Symptom | Fix |
|---|---|
| The connection failed | Remove and re-add the connector. The access pass may have expired. |
| Claude can read but deploys are refused | Reconnect with the Deploy toggle on. |
| Deploy tools are missing | The client is on `/mcp/readonly`. Reconnect using the full endpoint. |
| "Invalid authorization request" or "State already used" | Start the connection again from Claude. |
| `429` | The per-token rate limit was reached. Wait and retry. |

More help is in [Support](https://docs.dokman.dev/support).

## License

MIT. The Dokman name and logo are trademarks of Nativewit. See [LICENSE](./LICENSE).
