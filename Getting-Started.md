# Getting Started

You will start OpenDuty on one machine, create the minimum needed to page someone, send a test alert and watch it escalate.

## 1. Start it

You need Docker with Compose.

```sh
git clone https://github.com/openduty/openduty && cd openduty
OPENDUTY_ADMIN_EMAIL=you@example.com OPENDUTY_ADMIN_PASSWORD='choose-a-long-one' docker compose up --build
```

Open <http://localhost:8080/login> and sign in with that email and password. The admin account is created on first start only.
This starts Postgres, the core (`api,web,timer` roles) and a notify worker.

> Compose is for trying it out. For anything real set `OPENDUTY_SIGNING_SECRET` (otherwise links in messages stop working at every restart)
> and read [Deployment](Deployment).

## 2. Say how you want to be reached

**My settings → Contact methods.** Add at least one *non-push* method: email (needs SMTP, see [Configuration Reference](Configuration-Reference)),
SMS, Telegram, ntfy, Pushover, a chat webhook and so on. Then add a **notification rule** ("immediately, high urgency, use this method").
A browser or phone push is never allowed to be your only method, because a push can be missed.

## 3. Create what a page needs

In the web app (or the [API](API-Overview)), create in this order:

1. **Schedule**: who is on call and when. One layer with yourself is enough to start.
2. **Escalation policy**: steps such as "page the schedule; after 10 minutes page the next person".
3. **Service**: the thing that breaks (`checkout`). It points at an escalation policy.
4. **Ingest token** for that service (Services → tokens). This is the routing key alerts carry.

## 4. Send an alert

```sh
curl -XPOST http://localhost:8080/v2/enqueue -d '{
  "routing_key": "<ingest token>",
  "event_action": "trigger",
  "dedup_key": "disk-full-db1",
  "payload": {"summary": "disk full on db1", "source": "db1", "severity": "critical"}
}'
```

An incident appears, the policy's first step fires, and the notify worker delivers the page to the contact method from step 2.
Send the same `dedup_key` again: no second incident. Send `"event_action": "resolve"` with that key: it resolves.

## 5. Respond

Acknowledge, snooze or resolve from the incident page, from the link in the message, or from Slack and Telegram buttons once linked
([Notifications and Chat-ops](Notifications-and-Chat-ops)). The timeline records who did what and when.

## Next

- Get real alerts in: [Sending Alerts](Sending-Alerts)
- Make the schedule realistic: [On-Call Setup](On-Call-Setup)
- Add checks and heartbeats: [Monitoring and Checks](Monitoring-and-Checks)
- Put it somewhere permanent: [Deployment](Deployment)
