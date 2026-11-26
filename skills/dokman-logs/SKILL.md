---
name: dokman-logs
description: "Read and interpret Dokploy logs through Dokman. Use when the user asks for service logs, deployment logs, an error trace, or what happened during a deploy."
---

# Read Dokploy logs

This is a read-only workflow.

## 1. Resolve the target

- If the user gives a service name, call `dokman_list_services` with `query`, then `dokman_get_service` to confirm
  the ID.
- If the user gives a deployment ID, use it directly with `dokman_get_deployment_logs`.
- If the user gives a service ID, confirm it with `dokman_get_service` before reading logs.

## 2. Choose the log source

| The user wants | Tool |
|---|---|
| The log of one deployment | `dokman_get_deployment_logs` with `deploymentId` |
| Recent logs from a running service | `dokman_get_service_logs` with `serviceId` |

Use a `tail` of 500 by default. The maximum is 2000. If the result has `truncated: true`, say so and offer to read
a larger tail.

## 3. Summarize

- Report errors and warnings first, with timestamps when present.
- Group repeated lines instead of listing every occurrence.
- Quote only the short lines that matter.
- Say what the log does not show when the evidence is inconclusive.
- If there are no errors, say what the log does show and whether it looks healthy.

## Rules

- Never modify anything.
- Never dump the full log into the conversation.
- Never guess a service or deployment ID.
- `NO_ACCESS` means the target is outside the user's Dokploy permissions. Explain that boundary.
- `DOKPLOY_UNREACHABLE` means the user's Dokploy server is down or unreachable. Stop and report it.
- Never expose secrets, environment variables, API keys, or credentials.
