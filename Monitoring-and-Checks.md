# Monitoring and Checks

Checks, heartbeats and SLOs are *producers of alerts*: when one fails, it opens an incident through the same engine as everything else, and the same escalation pages people. There is deliberately **no metrics store**: each probe is one reading compared with a limit and kept in the check's history. This is threshold alerting, not a graphing system.

## Check kinds

| Kind | Target | What it proves |
|---|---|---|
| `http` | URL | The expected status code(s) (\`expect_status\`) and a response-time limit (\`max_response_ms\`) |
| `tcp` | `host:port` | The port accepts connections |
| `tls` | `host:port` | The TLS handshake and certificate |
| `dns` | name | The name resolves |
| `icmp` | host or IP | Echo replies, loss and round-trip time (unprivileged sockets only) |
| `smtp` | `host:port` | The server greets and answers EHLO (never sends mail) |
| `grpc` | `host:port` | `grpc.health.v1` reports SERVING |
| `postgres`, `redis` | `host:port` | The server speaks its protocol (no login) |
| `domain` | bare domain | Registration expiry from RDAP |
| `host` | `cpu`, `memory`, `swap`, `disk:/path`, `inodes:/path`, `load`, `load5`, `load15` | Resource use of the machine an agent runs on (Linux and macOS). **Monitor this machine** on the Agents page creates CPU, memory, disk and load checks in one step |
| `journey` | base URL | An ordered list of HTTP steps with a cookie jar: log in, then check what needs the login. Values from one response feed later requests; credentials are encrypted secret variables. [Journeys guide](https://github.com/openduty/openduty/blob/main/guides/journeys.md) |
| `external` | n/a | Any script or job reports its own result ([External checks](https://github.com/openduty/openduty/blob/main/guides/external-checks.md)) |

Each check has an interval (\`interval_seconds\`) and a confirm quorum (how many agents must agree before it counts), and may be paused, resumed and deleted. A check that is still \`unknown\` after two intervals deserves a look. Results can be **ok, warning or critical**, so one check can warn before it pages.

## Agents: checking from somewhere else

`openduty-agent` runs checks from another place, so one network's bad day does not page you.

- It **dials out** over gRPC: no inbound ports, no database credentials.
- It cannot spawn processes or load plugins; a test fails the build if it ever could. Upgrade it by replacing the binary or image: there is no remote update channel.
- Give an agent **labels** when enrolling it and select agents by label on a check. The **confirm quorum** ("2 of 3 locations failed") avoids paging on one vantage point's trouble.
- If an agent loses core it keeps checking from cached assignments and buffers results; on return they become history, never a live page.
- A `host` check must name exactly one agent (`agent_selector: {"host": "db1"}`), because one healthy machine's OK must not resolve another's breach.

Guides: [Check agents](https://github.com/openduty/openduty/blob/main/guides/agents.md), [capacity](https://github.com/openduty/openduty/blob/main/guides/check-capacity.md).

## Heartbeats

A heartbeat is a dead-man switch for a scheduled job: the job calls `GET /ping/<token>` when it finishes; if no ping arrives within the expected period plus grace, an alert opens. Pings are cheap and need no login. Clicking a heartbeat in the web app opens it for editing. [Heartbeats guide](https://github.com/openduty/openduty/blob/main/guides/heartbeats.md).

## Hosted locations

An operator can run shared agents in several regions and offer them to every organization to check *public* sites. Organizations prove they own a domain (DNS record) before checking it, and limits (locations, checks, domains) are set by the operator. The location list reloads from a file without a restart. [Hosted locations guide](https://github.com/openduty/openduty/blob/main/guides/hosted-locations.md).

## SLOs

Define an objective on a service (for example 99.9% over 30 days); OpenDuty tracks the error budget and can alert on burn rate, so you are paged for "we will miss the objective" rather than every blip. [SLOs guide](https://github.com/openduty/openduty/blob/main/guides/slos.md).

## Bring your own checks

Anything can report as an **external check**, and you can write small plugins in the language of your choice (shell, Python, Node, Go, Kubernetes jobs, GitHub Actions, Lambda). See [Building Plugins](Building-Plugins).

## Latency baseline preview

On a check's page, a read-only preview shows what a learned latency range (same hour of the week, robust to past outliers, a 7-day learning period) would have flagged over the last weeks, next to a fixed limit you type in: regular peaks are expected, sustained regressions are flagged with their range and reason, sparse and missing hours are never judged. It raises no alert. [Latency baseline preview](https://github.com/openduty/openduty/blob/main/guides/latency-baseline-preview.md).

## Plugin runner

`openduty-plugins` is a separate program that runs Nagios-style plugins (exit 0 ok, 1 warning, 2 critical; first output line is the message; text after `|` is performance data) on a schedule and reports each outcome to an external check. It runs only plain file names from one directory the operator names, with no shell, an empty environment, a timeout that stops the plugin and its helpers, and a 64 KiB output cap. The agent never runs external code and cannot link it. [Plugin runner](https://github.com/openduty/openduty/blob/main/guides/plugin-runner.md).

## Weekly reliability report

A deterministic digest, no AI: page volume by service (with shares and denominators), what repeats, error budgets read at the end of the period, after-hours load in a chosen time zone, and a plain list of what the numbers do not cover. Preview any period under Weekly report; an administrator can switch on a weekly email (day, hour, time zone) and each member opts in with an email address. The report holds counts only; per-person load is shown to administrators on request and never emailed. [Weekly reliability report](https://github.com/openduty/openduty/blob/main/guides/weekly-reliability-report.md).

## Browser journeys

A page can load while a broken button stops checkout. `openduty-browser` is a separate program that drives headless Chrome through steps (open, type, click, expect text) and posts each result to a *Pushed result* check, so incidents, silence detection and history work as for any external check. A failed run shows each step with its timing and the failure, and responders can open a screenshot of the failed step: password fields and listed selectors are blacked out, only failures are captured, and screenshots expire with the organization's evidence retention. If the runner stops, OpenDuty raises "has not reported". [Browser journeys](https://github.com/openduty/openduty/blob/main/guides/browser-journeys.md).

## Status pages

Publish a status page for selected services, post updates, and let your customers subscribe by email or SMS (nothing is subscribed until the person confirms through a link, and every update carries an unsubscribe link). Maintenance windows can be shown publicly with a note. [Status page subscribers](https://github.com/openduty/openduty/blob/main/guides/status-subscribers.md).

A page can instead be **members only**: readable by signed-in members of your organization, with no subscribers, and invisible to everyone else (the same 404 as a page that does not exist). Choose it per page; existing pages stay public. [Private status pages](https://github.com/openduty/openduty/blob/main/guides/private-status-pages.md).

## Not covered yet

Checks for blockchain networks (Cosmos, Celestia, Commonware) are proposed in [issue 93](https://github.com/openduty/openduty/issues/93). Swap and inode checks for hosts are tracked as well.
