---
name: dokman-deploy
description: "Deploy, rebuild, restart, or cancel a Dokploy service through Dokman. Use when the user asks to ship code, redeploy, rebuild, restart, roll back, or check whether a deployment succeeded."
---

# Deploy a Dokploy service

Use the Dokman MCP tools. Resolve the service first and never guess an ID.

## 1. Resolve the target

- If the user named a service, call `dokman_list_services` with `query` and, if known, `kind`.
- If there is no match or several matches, call `dokman_list_projects` and `dokman_list_services`, then ask the
  user which service they mean. Show the name, project, and kind for each candidate.
- Use `dokman_get_service` to confirm the chosen service, its project, and its kind.
- If the user gave an ID, confirm it with `dokman_get_service` before acting.

## 2. Choose the action

| User intent | Tool | Notes |
|---|---|---|
| Pull the latest code and deploy | `dokman_deploy_service` | `serviceId` |
| Rebuild the currently deployed source | `dokman_rebuild_service` | `serviceId`, no new code |
| Rebuild a Compose stack from its current source | `dokman_rebuild_compose` | `composeId` |
| Restart without deploying | `dokman_restart_service` | `serviceId`, synchronous |
| Cancel a running deployment | `dokman_cancel_deployment` | `deploymentId` |

Do not substitute one action for another. A rebuild is not a deploy; a restart is not a deploy.

## 3. Confirm once

Before a destructive call, state the service, project, action, and whether new code will be pulled. Ask for a
clear yes unless the user's last message already names the service and action unambiguously. Do not ask twice.

## 4. Call and follow up

- If the result has `pending: true`, poll `dokman_list_deployments` with `serviceId` and `limit: 5` every 5-10
  seconds, for up to about 2 minutes. If it is still pending, report that and tell the user to poll again; do not
  claim success.
- If a `deploymentId` is returned, call `dokman_get_deployment_logs` with `tail: 200` and read the result.
- If the deployment failed, identify the first real error and the step that failed.
- If the deployment succeeded, confirm the final status from `dokman_list_deployments` when possible.

## 5. Report

Keep the answer short:

- service and project
- action taken
- deployment ID, or the pending state
- final status and duration when known
- the first meaningful error line, if any
- the next action, if one is needed

## Rules

- Never deploy during triage or as an unrequested side effect.
- Never retry a `NO_ACCESS` call with a different ID. Explain the Dokploy permission boundary instead.
- `NOT_FOUND` means the service or deployment does not exist or is outside this workspace. Re-read the list.
- `REQUIRES_REAUTH` means the Dokploy connection needs the user to sign in to Dokman again.
- `DOKPLOY_UNREACHABLE` means the user's Dokploy server is down or unreachable. Stop and report it.
- `insufficient_scope` means the grant is read-only. Tell the user to reconnect with the Deploy toggle on or use
  the full `/mcp` endpoint.
- Never request, repeat, or expose passwords, API keys, environment variables, or secrets.
