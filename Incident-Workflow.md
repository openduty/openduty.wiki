# Incident Workflow

## While it is happening

An incident has a state: **triggered** (someone must act), **acknowledged** (someone is on it, escalation paused), **resolved**.

| Action | Effect | Where |
|---|---|---|
| Acknowledge | Stops escalation; the incident is yours | incident page, message link, Slack / Telegram button, SMS reply, push action |
| Snooze | Pauses for a period (for example one hour), then it pages again | same |
| Resolve | Closes it | same, or the source sends `resolve` |

Every action is attributed to a person and appears on the **timeline** with the escalation steps, notifications sent (and whether they were delivered), alerts that joined the incident, deploy/change events near the time, and notes. Message links are signed, expire, and show a confirm page, so a chat link preview cannot act by itself.

If nobody acknowledges after the **whole** policy has run, OpenDuty raises a separate alert, so silence is never the outcome.

## Context for the responder

- **Runbook link** on the service: shown beside the incident title (set it with \`PATCH /api/v1/services/{id}\`). It is never sent in notifications or shown on public status pages.
- **Evidence** attached by investigators. An external investigator (for example [OpenSRE](https://github.com/openduty/openduty/blob/main/guides/opensre.md)) can post findings; they are shown as evidence and never change the incident.
- **Change events**: recent deploys appear next to the incident. Managers can add or delete one by hand, and they expire after 90 days by default ([Changes guide](https://github.com/openduty/openduty/blob/main/guides/changes.md)).
- **Optional AI**: a plain-language explanation, and a *draft* root-cause note with every statement tagged to evidence, secrets redacted, clearly labelled. Off unless you configure a model. [Root-cause drafts](https://github.com/openduty/openduty/blob/main/guides/root-cause-drafts.md).

## After it

- **Review**: *Start review* opens a Markdown editor pre-filled from the incident: a table of facts (service, severity, urgency, when it started, time to acknowledge and resolve), the timeline in UTC, and empty sections for Summary, Impact, Root cause, What went well, What went wrong and Action items. A draft from the AI helper can be added as a *proposal*; it never overwrites a finished review. [Runbooks and reviews](https://github.com/openduty/openduty/blob/main/guides/runbooks-and-reviews.md).
- **Analytics**: response times, alert volume and on-call load. Maintenance and flapping incidents are counted in totals but kept out of the response-time figures. [Analytics guide](https://github.com/openduty/openduty/blob/main/guides/analytics.md).
- **Status page**: post updates and move the stage (Investigating, Identified, Monitoring, Resolved); subscribers are told.
- **Audit log**: every change to configuration, including which person (or chat account) did it.

## Habits that help

1. One service per thing that can page independently.
2. A summary that says the symptom *and* the system.
3. Review noisy services monthly: drop, group or re-prioritise rules beat tired people.
