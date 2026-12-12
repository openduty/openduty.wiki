# API Overview

The web app is a client of the same REST API you can use. Base path `/api/v1`, JSON in and out.

## Authenticating

```sh
TOKEN=$(curl -s -XPOST $OD/api/v1/auth/login -d '{"email":"you@example.com","password":"..."}' | jq -r .token)
curl -H "Authorization: Bearer $TOKEN" $OD/api/v1/incidents
```

(If two-factor is on, login answers with a challenge; finish it at `/api/v1/auth/login/2fa`.) A person who belongs to several organizations selects one with the `X-OpenDuty-Org` header; a non-member gets 403.
Machine callers use narrower tokens: a **service ingest token** (alerts), a **check token** (one external check's results), a **heartbeat token** (a ping URL), an **agent enrolment token**. Each can only do its one job.

Errors are JSON with a message. Mutating calls are written to the audit log.

## Areas

| Area | Routes |
|---|---|
| Ingest | `POST /v2/enqueue`, `POST /api/v1/alerts`, `POST /api/v1/alertmanager`, `POST /api/v1/inbound/{name}`, `GET /ping/{token}` |
| Incidents | `GET /api/v1/incidents`, `GET .../{id}`, `POST .../{id}/ack`, `/snooze`, `/resolve`, `GET/PUT .../{id}/review`, `GET/POST .../{id}/rca-draft` |
| Services and policies | `/api/v1/services`, `/escalation-policies`, `POST /services/{id}/tokens` (list, create, patch, delete where it makes sense; deleting is refused with a list of what blocks it) |
| On-call | `/api/v1/schedules` (+ `/layers`, `/shifts`, `/overrides`, `/swaps`), `GET /api/v1/oncall`, `/api/v1/swaps/{id}/accept\|decline\|cancel` |
| Checks | `/api/v1/checks` (+ `/history`, `/result`, `/rotate-token`, `/baseline`), `/api/v1/heartbeats`, `/api/v1/slos`, `/api/v1/agents` (+ `/enrolments`, `/revoke`) |
| Rules | `/api/v1/alert-rules`, `/maintenance-windows`, `/inbound-mappings` (+ `/test`), `/github/routes` |
| Status pages | `/api/v1/status-pages` (+ components, posts, domains, subscribers, publish) |
| People | `/api/v1/me` and its `contact-methods`, `notification-rules`, `two-factor`, `ical`, `shift-reminder`, `slack`, `telegram`, `webpush`; `/api/v1/members` |
| Insight | `/api/v1/analytics`, `/api/v1/audit`, `/api/v1/changes` |
| Hosted | `/api/v1/hosted/locations`, `/hosted/domains` (+ `/verify`); operator: `/hosted/v1/tenants` |
| Chat and phone callbacks | `/webhooks/slack`, `/webhooks/telegram`, `/webhooks/github`, `/webhooks/sms`, `/webhooks/voice`, `/webhooks/vonage/*` (called by the providers, signature-checked) |
| Health | `GET /healthz`, `GET /metrics` (with token) |

## For AI agents

The [agent playbook](https://github.com/openduty/openduty/blob/main/guides/agent-playbook.md) is written for an AI agent that configures OpenDuty: rules for what to ask first, the order to create objects in, tested request bodies and a verification checklist. `llms.txt` in the repository root indexes the docs for models.
