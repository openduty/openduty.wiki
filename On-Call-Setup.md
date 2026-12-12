# On-Call Setup

## Schedules

A schedule answers *who is on call right now*. It is made of **layers**. Each layer is a rotation: a kind, a shift length, a handoff time and the people in turn. Where layers overlap, **the higher layer wins**, so a later layer can cover a gap or an exception in the one below. Overrides win over all layers.

The **On-call** page shows, for every schedule, who is on call now and the next 14 days of shifts; \`GET /api/v1/oncall\` and \`GET /api/v1/schedules/{id}/shifts\` give the same by API.

## Escalation policies

A policy is a list of steps. Each step names who to page (a schedule, a person) and how long to wait for an acknowledgement before the next step. A policy can also **repeat** from the first step a set number of times if nobody answers. End it with someone who will always answer.

Because a service points at a policy, changing who gets paged is a change to the policy, not to every service. A service can be moved to another policy later (Services → Edit, or `PATCH /api/v1/services/{id}`): new incidents use the new policy, incidents already open keep the one they were paged with.

## Not paging everyone for one outage

When a shared service (a database, an auth provider) fails, every service that depends on it fails too. In **Services → Edit**, tick what a service **depends on**. While one of those has an incident that someone is being paged for, new failures of the dependent service are **recorded but not paged** (state *held*, with the reason on the timeline). When the upstream recovers, each failure that is still open is paged once; ones that recovered never page. After the **longest hold** (default 30 minutes, up to a day) a failure is paged anyway. Cycles are refused. Details and limits: [Service dependencies guide](https://github.com/openduty/openduty/blob/main/guides/dependencies.md).

## Retiring a service

A service with any incident or alert cannot be deleted, because the history is kept. **Archive** it instead (Services → Archive, or `PATCH /api/v1/services/{id}` with `{"archived": true}`): it disappears from lists and pickers, refuses new alerts with a clear `409`, and its checks and heartbeats are paused. History stays readable, and **Unarchive** puts everything back as it was. It is refused while the service has an open incident. [Archiving guide](https://github.com/openduty/openduty/blob/main/guides/archiving-services.md).

## Changing the schedule for a while

- **Overrides** (administrators): "Sam covers Tuesday". One person on call for a window, whatever the rotation says; shown with an Override badge and removable.
- **Shift swaps** (any responder): hand part or all of *your own* future shift to a colleague. Nothing changes until they accept, and OpenDuty re-checks you are still on call for that window at that moment. It does not message the colleague, so tell them.
- **Calendar feed**: a private iCal address (My settings) so on-call shifts show in your calendar. Replacing the address stops the old one.
- **Shift reminders**: a quiet, low-urgency message before your shift starts, on a channel you choose.

Details: [On-call guide](https://github.com/openduty/openduty/blob/main/guides/oncall.md).

## How people are reached

Each person owns their **contact methods** and **notification rules**. A rule says "after N minutes, for this urgency, use this method". This is per person: the escalation policy decides *who*, the person's rules decide *how*.

Two guard rails exist on purpose:
- A **push** method (browser or phone) cannot be someone's only method, because a push can be missed. Add an email, SMS or chat rule first.
- Deleting someone's last non-push method is refused while a push rule depends on it.

## Roles

| Role | Can |
|---|---|
| viewer | read everything |
| responder | acknowledge, snooze, resolve; manage own contact methods and rules |
| admin | configure schedules, policies, services, checks, rules, members |
| owner | everything an admin can |

## Good defaults

- Two steps at least, and the second goes to a different person or channel.
- Review the on-call load in the analytics page: if one person takes most pages, the schedule is the problem.
