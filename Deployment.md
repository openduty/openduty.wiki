# Deployment

## Pick a path

| You have | Use |
|---|---|
| One machine, to try it | `docker compose up` (see [Getting Started](Getting-Started)) |
| One machine, for real | the systemd units in `deploy/systemd` |
| Kubernetes | the Helm chart in `deploy/helm/openduty` |
| A remote place to check from | `openduty-agent` alone (systemd unit, or the chart's `agent` option) |

## The database: three roles

Postgres is **not** bundled in the chart. Create three roles once with `deploy/bootstrap.sql`:

| Role | Used by | Why separate |
|---|---|---|
| owner | `openduty migrate` only | Owns the schema. Kept out of long-running processes. |
| app | core, notify | Subject to row-level security: cannot see other organizations' rows. |
| claim | timer role | Narrow rights to claim due timers across organizations. |

Run `openduty migrate` with the owner URL before starting a new version (the chart does this as a hook; systemd has `openduty-migrate.service`).

## Roles of the core binary

`openduty --role=api,web,timer` (comma separated). For more than one replica, run `api,web` on N replicas behind any load balancer and `timer` on **at least two** so one can fail. Add as many `openduty-notify` workers as you need. Sessions, timers and notifications live in the database, so any replica serves any request. Listen ports: HTTP `:8080`, agent gRPC `:9090` (agents must reach it over TLS from outside).

## Kubernetes (Helm)

```sh
helm install od deploy/helm/openduty \
  --set existingSecret=od-secrets --set baseURL=https://od.example.com
```

The Secret holds `database-url`, `claim-database-url`, `owner-database-url`, `signing-secret`, and optionally `admin-email` / `admin-password` (first boot only), `metrics-token`, `twilio-*`, `llm-api-key`. Nothing secret lives in values.

Web Push key from a Secret:

```sh
kubectl create secret generic od-webpush --from-file=webpush.pem=./webpush.pem
helm upgrade --install od deploy/helm/openduty --set existingSecret=od-secrets \
  --set webpush.existingSecret=od-webpush --set webpush.subject=mailto:ops@example.com
```

`deploy/helm/test.sh` renders every Web Push case and runs in CI.

## Settings you must not skip

- `OPENDUTY_BASE_URL`: the public address. Links in messages use it.
- `OPENDUTY_SIGNING_SECRET`: signs links and subscriber tokens. Without it a random per-process secret is used and **links stop working at every restart** (and status-page subscribing is off). Use the same value on every replica.
- `OPENDUTY_SECRETS_KEY` (or the signing secret): encrypts stored check credentials. With neither, credentials are disabled.
- TLS: terminate at your load balancer or ingress. Not tested by the project.

The full list is in the [Configuration Reference](Configuration-Reference).

## Backups and upgrades

- **Back up Postgres.** It is the only state. A restore brings back incidents, schedules, history and configuration.
- Upgrade by running `openduty migrate` and then replacing binaries/images. Core accepts agents up to **two protocol minor versions** old; the agents page shows who is behind.
- Replacing the Web Push key signs every browser out of push (subscriptions are bound to the key).

## Staying alive

- **Watchdog**: a separate role that alarms through its own path when timers or notifications stall, even from its last snapshot if the database is down.
- **Self-heartbeat**: core can ping an external URL every minute so an outside service notices silence.
- `/metrics` (Prometheus format) is protected by `OPENDUTY_METRICS_TOKEN`.

## Verifying releases

Binaries, images and the Helm chart are signed with keyless cosign; each binary has a `.sigstore.json` bundle and a `SHA256SUMS` file. Images are multi-arch (amd64, arm64), distroless and non-root, with provenance and an SBOM. The first release's Helm chart was not signed. See the [install guide](https://github.com/openduty/openduty/blob/main/guides/install.md) for the commands.

## High availability: what is tested

Replica loss, concurrent duplicate alerts, competing timer and notify workers, a worker killed mid-send, a poison timer, agent reconnection and a skewed agent clock are all covered by named tests (see the README). **Not claimed:** Postgres failover itself (use your database's replication), network partitions across machines, and TLS termination.
