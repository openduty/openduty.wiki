# Sending Alerts

Everything that can raise an alert ends up in the same incident engine, so the rules below apply to all of it.

## Ways in

| Source | How |
|---|---|
| Events API v2 compatible | `POST /v2/enqueue` with a `routing_key`. Existing integrations that speak this protocol need only a new URL. |
| Native alerts | `POST /api/v1/alerts` with a service ingest token |
| Alertmanager | `POST /api/v1/alertmanager` (webhook receiver) |
| Named inbound mappings | `POST /api/v1/inbound/{name}`: map any JSON webhook onto an alert without code ([Alert rules guide](https://github.com/openduty/openduty/blob/main/guides/alert-rules.md)) |
| GitHub Actions | Failed workflow runs via the GitHub App webhook, routed by repository (`/api/v1/github/routes`) |
| Heartbeats | `GET /ping/<token>`: a missing ping becomes an alert ([Monitoring and Checks](Monitoring-and-Checks)) |
| Checks | HTTP, TCP, TLS, DNS, host and external checks run by core or by agents |
| SLO burn | A burn-rate alert on an error budget ([SLOs guide](https://github.com/openduty/openduty/blob/main/guides/slos.md)) |
| Change events | Not alerts: deploys shown next to incidents ([Changes guide](https://github.com/openduty/openduty/blob/main/guides/changes.md)) |

## The fields that matter

```json
{
  "routing_key": "<ingest token>",
  "event_action": "trigger",
  "dedup_key": "db1-disk",
  "payload": { "summary": "disk full on db1", "source": "db1", "severity": "critical" }
}
```

- **`event_action`**: `trigger`, `acknowledge` or `resolve`.
- **`dedup_key`**: alerts with the same key belong to one incident. Choose it to mean "the same problem". If you omit it, a fingerprint is derived from the content.
- **`severity`**: `critical`, `error`, `warning` or `info` (default `critical`). It is information shown with the incident.
- **`urgency`**: `high` (default) or `low`. This is what decides how loudly people are reached: notification rules can wake someone for high and only email for low. It is separate from severity, so set both if you care.
- **`summary`**: the title people read at 03:00. Put the cause in it.

## Alert rules

Rules run before an alert becomes an incident. Per service or organization-wide they can:

- **drop** noise (matching text, labels, source),
- **route** an alert to a different service,
- **re-prioritise** (raise or lower urgency),
- **group** related alerts into one incident.

Test a rule against a sample before enabling it. See the [Alert rules guide](https://github.com/openduty/openduty/blob/main/guides/alert-rules.md).

## Maintenance windows

Create a maintenance window for one service, or for every service, to stop paging while you work. During the window incidents are **recorded but not paged**; an incident that is still open when the window ends is paged then. Windows can be cancelled early and can recur.

## Checklist for a new integration

1. Use one ingest token per source so you can revoke one without touching the rest.
2. Send a `trigger` and confirm the page; send the matching `resolve` and confirm it closes.
3. Send the same `dedup_key` twice and confirm one incident.
4. Decide what "urgent" means and set `urgency` (and `severity`) to match.
