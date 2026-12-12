# Migrating

OpenDuty can import from two systems that are being retired. Both importers work from a bundle you assemble, run as a **dry run first**, and report warnings for anything that does not map cleanly.

## From Grafana OnCall

Export users, schedules, escalation chains and integrations, assemble the bundle, then dry run, read the warnings, apply, and cut over (point integrations at OpenDuty and watch both side by side for a while). [Step-by-step guide](https://github.com/openduty/openduty/blob/main/guides/migrate-grafana-oncall.md).

## From Opsgenie

Same flow with its own bundle format and a table of what maps and what does not. [Step-by-step guide](https://github.com/openduty/openduty/blob/main/guides/migrate-opsgenie.md).

## Moving integrations

Anything that speaks the Events API v2 protocol only needs the new URL and a service ingest token. Alertmanager has a native receiver. For other webhooks, an **inbound mapping** turns arbitrary JSON into an alert without code.

## A safe cut-over

1. Import in a dry run and fix warnings.
2. Send test alerts to each new service and confirm the page arrives on every contact method.
3. Keep the old system receiving alerts in parallel for a week.
4. Move integrations one at a time, lowest risk first.
5. Retire the old system once an on-call rotation has completed on OpenDuty.
