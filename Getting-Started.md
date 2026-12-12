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

> Compose is for trying it out. Its file ships **development values** for the database passwords and for `OPENDUTY_SIGNING_SECRET`
> (the secret that signs the links in messages), so everything works with no configuration, but anyone who has read the file knows
> them. For anything real, set your own private values in a `.env` file next to `compose.yaml` (or in the environment), keep that file
> out of version control, and read [Deployment](Deployment). The "random secret at every restart" behaviour described there applies
> only when a core process is started with *no* signing secret at all, which the bundled Compose file never does.

## 2. Say how you want to be reached

**My settings → Contact methods.** Add at least one *non-push* method: email (needs SMTP, see below), SMS, Telegram, ntfy, Pushover,
a chat webhook and so on. Then add a **notification rule** ("immediately, high urgency, use this method").
A browser or phone push is never allowed to be your only method, because a push can be missed.

### Email with Docker Compose, tested end to end

The base `compose.yaml` does **not** pass any SMTP setting to the `notify` service (the worker that sends email), so putting
`OPENDUTY_SMTP_*` in your shell or `.env` alone does nothing: with no SMTP address the email adapter is simply not enabled.
Add the settings with an override file, without editing `compose.yaml`. This one also starts [Mailpit](https://mailpit.axllent.org),
a test mailbox that catches everything and sends nothing out:

```yaml
# compose.override.yaml  (Compose reads it automatically next to compose.yaml)
services:
  mailpit:
    image: axllent/mailpit
    ports:
      - "127.0.0.1:8025:8025"          # the inbox, in your browser
  notify:
    environment:
      OPENDUTY_SMTP_ADDR: mailpit:1025   # host:port of your SMTP server
      OPENDUTY_SMTP_FROM: openduty@example.test
```

Start (or recreate) the stack and check that the worker enabled email:

```sh
docker compose up -d --build
docker compose logs notify | grep "adapters enabled"     # the list must include: email
```

For a real mail server replace the address, and add the login the same way, taken from the environment so nothing is committed:

```yaml
  notify:
    environment:
      OPENDUTY_SMTP_ADDR: smtp.example.com:587
      OPENDUTY_SMTP_FROM: oncall@example.com
      OPENDUTY_SMTP_USER: ${SMTP_USER}
      OPENDUTY_SMTP_PASSWORD: ${SMTP_PASSWORD}
```

(put `SMTP_USER` and `SMTP_PASSWORD` in your untracked `.env`). Then do steps 3 and 4 below, with an **email** contact method
and a notification rule for it, and open <http://localhost:8025>: the message `[OpenDuty HIGH] disk full on db1` is in the inbox. The
incident's timeline shows `triggered`, `escalated` and `notification_sent (email)`. If the inbox stays empty, see
[Troubleshooting](Troubleshooting#email-never-arrives).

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
