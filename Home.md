# OpenDuty

Self-hosted on-call, incident paging and monitoring. **Postgres is the only datastore and the only bus.** One short path
from "something broke" to "a phone rang": an alert becomes an incident, a timer escalates it, a worker delivers the page.
No broker, no cache tier, no telemetry.

| | |
|---|---|
| **New here?** | [Getting Started](Getting-Started) gets a page from an alert to your phone in about ten minutes. |
| **How does it fit together?** | [Core Concepts](Core-Concepts) |
| **Send alerts in** | [Sending Alerts](Sending-Alerts) |
| **Who gets paged** | [On-Call Setup](On-Call-Setup) |
| **How people are reached** | [Notifications and Chat-ops](Notifications-and-Chat-ops) |
| **Watch your systems** | [Monitoring and Checks](Monitoring-and-Checks) |
| **During and after an incident** | [Incident Workflow](Incident-Workflow) |
| **Run it** | [Deployment](Deployment), [Configuration Reference](Configuration-Reference), [Security and Privacy](Security-and-Privacy) |
| **Integrate** | [API Overview](API-Overview), [Building Plugins](Building-Plugins) |
| **Something is wrong** | [Troubleshooting](Troubleshooting) |
| **Coming from elsewhere** | [Migrating](Migrating) |
| **Help build it** | [Contributing](Contributing) |

## What it is made of

Four small programs, one Go module, one version:

- **`openduty`**: the API, the web app and the timers. Run several copies behind any load balancer.
- **`openduty-notify`**: delivery workers. Any number, competing for work in Postgres.
- **`openduty-agent`**: runs checks from another place (a second site, a customer network). It dials out, needs no database credentials and cannot run anything it was not built with.
- **`openduty-relay`** (optional): push notifications for the mobile app.

## Principles

1. **Few places a page can get stuck.** One database. One queue to look at when a page is late.
2. **The pager is the product.** Probing is a feature; paging at 03:00 when everything else is broken is the job.
3. **Compatible ingest.** Events API v2, Alertmanager, native alerts, GitHub Actions failures and heartbeats all converge on one incident engine.
4. **Boring storage.** Postgres, nothing else.
5. **Multi-tenant everywhere.** Isolation is enforced by the database (row-level security), not by hoping the application remembered.
6. **No telemetry.** Not opt-out: none. The web app loads no remote fonts or scripts either.
7. **Inference never decides.** An optional model may *draft* an explanation; it never opens, closes or routes an incident.
8. **Degrade loudly.** If OpenDuty cannot page, it says so through a channel that does not depend on it.

## What is and is not verified

The automated tests cover the engine, tenancy, delivery, high availability (killed replicas, competing workers, stalled queues) and
every integration against mocks of the provider. **Not yet exercised against the real services:** Slack, Telegram, Mattermost,
Web Push on real phones, SMS/voice carriers, a real language model for root-cause drafts. Each guide says so where it applies.
Postgres failover is your database's job; OpenDuty resumes when it is reachable again.

The long-form guides live in the repository: [guides folder](https://github.com/openduty/openduty/blob/main/guides). The wiki is the map; the guides are the detail.
