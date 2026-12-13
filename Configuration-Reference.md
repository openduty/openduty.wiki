# Configuration Reference

Everything is configured by environment variables. A variable that is not listed here is not read. Descriptions are kept short; follow the guide for the feature when you need the detail. Where a feature needs more than one variable, all are listed together.

## Core

| Variable | Meaning |
|---|---|
| `OPENDUTY_DATABASE_URL` | **Required.** Postgres URL for the *app* role. |
| `OPENDUTY_CLAIM_DATABASE_URL` | Required for the `timer` role. URL for the *claim* role. |
| `OPENDUTY_OWNER_DATABASE_URL` | Used by `openduty migrate` only. Keep it out of long-running processes. |
| `OPENDUTY_LISTEN_DATABASE_URL` | Optional separate URL for Postgres LISTEN (for example when the main URL goes through a pooler). |
| `OPENDUTY_LISTEN` | HTTP listen address. Default `:8080`. |
| `OPENDUTY_GRPC_LISTEN` | Agent gRPC listen address. Default `:9090`. |
| `OPENDUTY_BASE_URL` | Public address, used in every link. Default `http://localhost:8080`. |
| `OPENDUTY_SIGNING_SECRET` | Signs links and subscriber tokens, derives the two-factor key. **Set it and use the same value on every replica.** |
| `OPENDUTY_SECRETS_KEY` | Encrypts stored check credentials (falls back to the signing secret). |
| `OPENDUTY_ADMIN_EMAIL`, `OPENDUTY_ADMIN_PASSWORD` | Create the first admin on first start. |
| `OPENDUTY_METRICS_TOKEN` | Bearer token required for `/metrics`. |
| `OPENDUTY_MULTI_TENANT` | `true` for a service with many organizations: signups, per-organization status URLs. Default is single-organization. |
| `OPENDUTY_BLOCK_PRIVATE_NETS` | `true` makes outbound calls (webhooks, push, checks) refuse private and loopback addresses. Use it when others can supply URLs. |
| `OPENDUTY_TRUST_PROXY_HEADERS` | `true` to trust forwarded client addresses from your proxy (status pages). |
| `OPENDUTY_PASSWORD_LOGIN` | `false` turns password sign-in off (needs single sign-on configured). |

## Sign-in (OIDC single sign-on)

`OPENDUTY_OIDC_ISSUER_URL`, `OPENDUTY_OIDC_CLIENT_ID`, `OPENDUTY_OIDC_CLIENT_SECRET`, `OPENDUTY_OIDC_SCOPES`, `OPENDUTY_OIDC_LABEL` (button text), `OPENDUTY_OIDC_ALLOWED_DOMAINS`, `OPENDUTY_OIDC_AUTO_CREATE`, `OPENDUTY_OIDC_DEFAULT_ROLE` (role of accounts it creates: viewer by default, responder or admin), `OPENDUTY_OIDC_TRUST_UNVERIFIED_EMAIL`. See the [authentication guide](https://github.com/openduty/openduty/blob/main/guides/authentication.md).

## Delivery channels

| Channel | Variables |
|---|---|
| Email | `OPENDUTY_SMTP_ADDR`, `OPENDUTY_SMTP_FROM`, `OPENDUTY_SMTP_USER`, `OPENDUTY_SMTP_PASSWORD` |
| SMS and voice (Twilio) | `OPENDUTY_TWILIO_ACCOUNT_SID`, `OPENDUTY_TWILIO_AUTH_TOKEN`, `OPENDUTY_TWILIO_FROM` |
| SMS and voice (Vonage) | `OPENDUTY_VONAGE_API_KEY`, `_API_SECRET`, `_APPLICATION_ID`, `_FROM`, `_PRIVATE_KEY_FILE`, `_SIGNATURE_SECRET`, `_SIGNATURE_METHOD` |
| Telegram | `OPENDUTY_TELEGRAM_BOT_TOKEN` (sending), `OPENDUTY_TELEGRAM_WEBHOOK_SECRET` (buttons and `/link`) |
| Slack buttons and commands | `OPENDUTY_SLACK_SIGNING_SECRET` |
| Slack incident channels (single-organization installs) | `OPENDUTY_SLACK_BOT_TOKEN` (scopes `channels:manage`, `channels:read`, `chat:write`); `OPENDUTY_SLACK_API_URL` optional |
| Matrix | `OPENDUTY_MATRIX_HOMESERVER`, `OPENDUTY_MATRIX_ACCESS_TOKEN` |
| Pushover | `OPENDUTY_PUSHOVER_APP_TOKEN` |
| Custom webhook signing | `OPENDUTY_WEBHOOK_SECRET` |
| Web Push | `OPENDUTY_WEBPUSH_KEY_FILE` **or** `OPENDUTY_WEBPUSH_KEY` (not both), `OPENDUTY_WEBPUSH_SUBJECT`, `OPENDUTY_WEBPUSH_EXTRA_HOSTS` |
| Mobile push relay | `OPENDUTY_PUSH_RELAY_URL`, `OPENDUTY_PUSH_INSTANCE_ID`, `OPENDUTY_PUSH_KEY_FILE`; the relay itself: `OPENDUTY_RELAY_LISTEN`, `_STATE`, `_FCM_SERVICE_ACCOUNT_FILE`, `_APNS_KEY_FILE`, `_APNS_KEY_ID`, `_APNS_TEAM_ID`, `_APNS_TOPIC` |

Discord, Teams, Google Chat, Mattermost, ntfy and Slack webhooks need no server configuration: the address is the URL.
A half-configured Web Push setup stops the process at start rather than quietly turning the channel off.

## Agents and hosted locations

| Variable | Meaning |
|---|---|
| `OPENDUTY_SERVER` | (agent) core's gRPC address, `host:port`. |
| `OPENDUTY_ENROL_TOKEN` | (agent) single-use enrolment token. |
| `OPENDUTY_STATE_DIR` | (agent) directory for identity, assignments and the result buffer. Default `/var/lib/openduty-agent`. |
| `OPENDUTY_INSECURE` | (agent) `true` connects without TLS. Local development or a private in-cluster network only. |
| `OPENDUTY_HOSTED_LOCATIONS` / `_LOCATIONS_FILE` | Catalog of shared locations, inline or a file that reloads every 5 s. A bad edit is ignored and logged; the first load must succeed. |
| `OPENDUTY_HOSTED_MAX_LOCATIONS`, `_MAX_CHECKS`, `_MAX_DOMAINS` | Per-organization limits (1 to 1000; defaults 5, 25, 20). |
| `OPENDUTY_HOSTED_VERIFY_DOMAINS` | `false` turns off DNS ownership proof. Leave on. |
| `OPENDUTY_HOSTED_API`, `OPENDUTY_HOSTED_TOKEN`, `OPENDUTY_HOSTED_LOCATION` | (operators only, on a shared hosted agent) core's HTTP base URL, that location's token, and its slug for logs. |

See [hosted locations](https://github.com/openduty/openduty/blob/main/guides/hosted-locations.md) and [agents](https://github.com/openduty/openduty/blob/main/guides/agents.md).

## Integrations and AI (all optional)

| Variable | Meaning |
|---|---|
| `OPENDUTY_GITHUB_APP_ID`, `_GITHUB_APP_KEY_FILE`, `_GITHUB_WEBHOOK_SECRET`, `_GITHUB_API_URL` | GitHub Actions failures and change events. |
| `OPENDUTY_LLM_ENABLED`, `OPENDUTY_LLM_ENDPOINT`, `_LLM_MODEL`, `_LLM_API_KEY` | Plain-language explanation of an incident from a model you choose. |
| `OPENDUTY_LLM_RCA` | `true` enables root-cause *drafts* (needs endpoint and model; independent of the explanation switch). |
| `OPENDUTY_INVESTIGATOR_URL`, `_INVESTIGATOR_SECRET`, `_INVESTIGATOR_LABEL` | Call an external investigator when an incident opens. |

## Watching OpenDuty itself

`OPENDUTY_WATCHDOG_ORG_ID` (required for the watchdog role), `OPENDUTY_STALL_AFTER` (default one minute), `OPENDUTY_SELF_HEARTBEAT_URL`, `OPENDUTY_SELF_HEARTBEAT_INTERVAL`.
