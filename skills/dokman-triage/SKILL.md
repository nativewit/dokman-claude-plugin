---
name: dokman-triage
description: "Diagnose a failing Dokploy service or deployment through Dokman. Use when the user asks what is broken, why a deploy failed, whether the server is healthy, or what recent alerts mean."
---

# Triage a Dokploy workspace

This is a read-only workflow. Do not deploy, rebuild, restart, or cancel anything unless the user explicitly asks
after the diagnosis.

## 1. Check the server

Call `dokman_server_health`. If it returns `DOKPLOY_UNREACHABLE`, stop and tell the user their Dokploy server is
down or unreachable. Do not guess at causes beyond that.

## 2. Find recent failures

Call `dokman_list_deployments` with `status: "failed"` and `limit: 20`. Then call it with `status: "running"` and
`limit: 10`. Use the newest-first order as the timeline.

If the user named a service, resolve it with `dokman_list_services` and `dokman_get_service`, then filter the
deployment list by that `serviceId`.

## 3. Read the evidence

For up to three failed deployments, call `dokman_get_deployment_logs` with `tail: 200`. Extract the first real
error and the step that failed. Do not paste the whole log.

If the user named a service and there is no failed deployment, call `dokman_get_service_logs` with `tail: 300`
and look for errors, restarts, OOM kills, timeouts, or connection failures.

## 4. Correlate alerts

Call `dokman_list_notifications` with `limit: 20` and `since` set to 48 hours ago. Match alerts to the deployment
timeline where possible.

## 5. Summarize

Report:

- what is affected, with service and project names
- when it started, using the deployment timestamps
- the evidence: the first meaningful error lines, quoted briefly
- the likely cause, clearly marked as a hypothesis when it is one
- the recommended next action

Ask before making any change. If there are no failures, say so and report the health and notification findings.

## Rules

- Never modify anything during triage.
- Never guess a service or deployment ID; resolve it through the list tools.
- `NO_ACCESS` means the target is outside the user's Dokploy permissions. Explain that boundary; do not retry
  with another ID.
- Keep the answer shorter than the logs. Quote only the lines that support the diagnosis.
- Never expose secrets, environment variables, API keys, or full log bodies.
