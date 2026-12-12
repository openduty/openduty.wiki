# Core Concepts

## The path of a page

```
alert arrives ──► core: fingerprint → incident → timer → escalate → who is on call
                         (one process, one transaction)
                              │  writes notification rows
                              ▼
                          Postgres
                              │  claimed by
                              ▼
                    openduty-notify ──► SMS / email / chat / push / voice
```

One process boundary, one queue. When a page is late you look at one table.

## Things you create

| Thing | What it is |
|---|---|
| **Organization** | A tenant. People, services and data belong to exactly one. A person can belong to several and switch between them. |
| **Member / role** | *Owner* and *admin* manage configuration, *responder* can acknowledge, snooze and resolve, *viewer* can only read. |
| **Schedule** | Layers of rotations that answer "who is on call right now". Overrides and swaps change it for a while. |
| **Escalation policy** | Ordered steps: who to page, and how long to wait before the next step. |
| **Service** | Something that can break. Alerts are addressed to a service; a service has one escalation policy. |
| **Incident** | A service in trouble. Opened by the first alert with a given fingerprint, closed by resolve. |
| **Contact method** | One way to reach one person: phone number, email, chat webhook, browser push. |
| **Notification rule** | *When* a person uses a contact method (delay, urgency). |
| **Check** | A probe OpenDuty runs: HTTP, TCP, TLS, DNS, host resources and more. Failures become alerts. |
| **Heartbeat** | A dead-man switch: a job must ping on schedule or an alert opens. |
| **Agent** | A process in another place that runs checks and reports back. |

## From alert to incident

1. An alert arrives (API, Alertmanager, a check, a missed heartbeat, a failed GitHub Action).
2. **Alert rules** may drop it, route it to another service, change its urgency or group it.
3. It gets a **fingerprint**. The same fingerprint while an incident is open adds to that incident instead of opening a second one. This is enforced by a unique index in the database, so ten replicas receiving the same alert at once still open exactly one incident.
4. A new incident starts its escalation **timer**. If nobody acknowledges before it fires, the next step runs.
5. Acknowledging stops escalation. Resolving closes the incident. A snooze pauses it for a while.

## Delivery guarantees

Each timer fires once and each notification is claimed by one worker, even with many workers racing. A worker that dies mid-send loses its lease and another takes over.
Delivery to providers is **at least once**: a crash after a provider accepted a message but before the database recorded it can send that one page twice, never zero times.

## Tenancy

Every tenant table has a row-level-security policy. The application connects as a role that cannot see another organization's rows even if a query forgot to filter.
The details are in [Security and Privacy](Security-and-Privacy).

## What never happens

- A model never decides anything. Optional AI features only draft text for a person to review.
- Agents never receive database credentials, and core cannot push code to an agent.
- Nothing phones home.
