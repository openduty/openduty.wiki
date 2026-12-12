# Troubleshooting

Start with the question: **where did it stop?** The path is short: alert → incident → timer → notification → provider.

## No incident appeared

- Did the request succeed? `/v2/enqueue` and `/api/v1/alerts` answer 202 when accepted. A 401/403 means a wrong or revoked token.
- Is the service inside a **maintenance window**? Incidents are recorded there but not paged.
- Did an **alert rule** drop or re-route it? Test the rule against the sample.
- Is it joining an existing incident? The same `dedup_key` while an incident is open adds to it.

## An incident opened but nobody was paged

- Open the incident **timeline**: it lists each escalation step and each notification with its result.
- Does the person on call have a **contact method and a notification rule** for that urgency? A person without a rule is not reached.
- Is a notify worker running? `openduty-notify` is a separate process; with none running, rows wait in Postgres.
- Is the page *late* rather than missing? Check the watchdog and `/metrics` for stalled timers or notifications.

## A channel fails

| Symptom | Likely cause |
|---|---|
| Email never arrives | `OPENDUTY_SMTP_ADDR` / `_FROM` not set on the **notify** process. With Docker Compose, `compose.yaml` does not pass them on, so use an override file: [Getting Started](Getting-Started#email-with-docker-compose-tested-end-to-end). Check `docker compose logs notify \| grep "adapters enabled"` lists `email`. |
| SMS or voice rejected | Twilio/Vonage variables missing on notify; number not E.164 |
| Telegram button says "not linked" | The person has not linked yet: send `/link` to the bot in a private chat |
| Telegram buttons do nothing at all | Webhook secret not set, or webhook not registered with `allowed_updates` including `message` and `callback_query` |
| Slack buttons say expired/invalid | Signing secret missing or wrong; request older than five minutes |
| Mattermost/Discord/Teams refuse | Address is not the provider's webhook URL shape; a 4xx answer is permanent and not retried |
| Web Push test says "try again in a minute" | A subscription made moments ago may not have propagated; wait |
| Web Push not delivering | Key changed (every browser must enable again), the device is offline, or notifications are blocked for the site |

Permanent failures (bad address, rejected by the provider) are not retried; 429 and 5xx are.

## Links in messages do not work

Almost always `OPENDUTY_SIGNING_SECRET` is unset or differs between replicas: with none, a random secret is used per process and links stop working at every restart.
Also check `OPENDUTY_BASE_URL` is the address people can actually reach.

## A check is stuck in `unknown`

- Is an agent enrolled and connected, and does its **label** match the check's selector? Look at the agents page.
- A `host` check must select **exactly one** agent.
- An older agent does not know newer kinds (for example load averages): upgrade the agent.
- `icmp` on Linux needs the agent's group inside `net.ipv4.ping_group_range`.

## Core refuses to start

It says why and stops, on purpose: a missing `OPENDUTY_DATABASE_URL`, the timer role without the claim URL, a half-configured Web Push key, an invalid hosted-locations file on first load, a bad hosted limit. Fix the setting; it will not run in a quietly degraded state.

## Checks look right but incidents pile up

Group, drop or re-prioritise with alert rules, and use maintenance windows for planned work. Review the analytics page for the noisiest services.

## Still stuck

Open an issue in the repository with: what you sent, what the timeline shows, the version, and the relevant log lines (remove secrets first).

### Email never arrives

See the table above, and the [Compose email example](Getting-Started#email-with-docker-compose-tested-end-to-end).
