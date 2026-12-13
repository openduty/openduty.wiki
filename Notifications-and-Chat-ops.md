# Notifications and Chat-ops

## Channels

| Kind | Address | Needs on the server | One-tap actions |
|---|---|---|---|
| `email` | address | `OPENDUTY_SMTP_*` | links |
| `sms`, `voice` | E.164 number | `OPENDUTY_TWILIO_*` or `OPENDUTY_VONAGE_*` | reply / keypress |
| `telegram` | chat id | bot token and webhook secret | buttons (linked members) |
| `slack_dm` | https incoming webhook | `OPENDUTY_SLACK_SIGNING_SECRET` for buttons | buttons and `/openduty` |
| `discord`, `teams`, `gchat`, `mattermost` | webhook URL | nothing | link buttons |
| `matrix` | room id | homeserver and access token | links |
| `ntfy`, `pushover` | topic URL / user key | pushover app token | links |
| `webpush`, `push` | browser / device | Web Push key, or the relay | buttons |
| `webhook` | https URL | optional signing secret | your receiver |

Retries, leases and exactly-once claiming are the worker's job; an adapter makes one outbound call. Chat apps that cannot carry buttons get **links** to OpenDuty confirm pages: opening a link shows a button and only that click acts, so a link preview can never acknowledge an incident. Alert text cannot ping `@everyone`/`@channel` in chat adapters.

Build your own channel with the delivery webhook: a signed, versioned request, retried on timeouts. See the [integrations guide](https://github.com/openduty/openduty/blob/main/guides/integrations.md).

## Slack chat-ops

Buttons on a message, and `/openduty` commands, act as the **OpenDuty member who pressed them**, with their role:

1. In Slack type `/openduty link`; you get a one-time code.
2. In OpenDuty, My settings → Slack, enter the code.

Afterwards pressing Acknowledge, Snooze or Resolve replaces the message (buttons gone, a line says who did what). Requests are signed, replay-protected and checked against a link between a Slack person and an account. Limits: other copies of the same alert, and actions taken outside Slack, do not update the Slack message. Not yet tried against a live workspace. [Slack chat-ops guide](https://github.com/openduty/openduty/blob/main/guides/slack-chatops.md).

## Telegram buttons

Same idea: send `/link` to the bot **in a private chat** (the bot refuses in groups, where everyone would see the code), enter the code in My settings → Telegram. An unlinked press does nothing and tells the person how to link; a viewer is refused; the timeline names the member. [Telegram guide](https://github.com/openduty/openduty/blob/main/guides/telegram-chatops.md).

## Web Push and the installable app

The web app is installable and can receive pushes in the browser, with Acknowledge and Snooze on the notification where the browser allows. A browser that replaces its push subscription is re-registered by the service worker automatically.
Honest limits: a web page **cannot ring through Do Not Disturb**, delivery is up to the push service and the phone, iOS needs the app added to the Home Screen and shows no action buttons, and it has been tried on desktop Chrome only. That is why push is never your only method. Helm users can mount the key from a Secret. [Push guide](https://github.com/openduty/openduty/blob/main/guides/push-and-mobile.md).

## SMS and voice

Twilio or Vonage. Reply to an SMS to acknowledge; answer a call and press a key. Inbound webhooks are signature-checked. [Notifications guide](https://github.com/openduty/openduty/blob/main/guides/notifications.md).

## Optional: explanations and root-cause drafts

If you configure a language model endpoint, an incident can show a plain-language explanation and a **draft** root-cause note built from the timeline and evidence, with secrets redacted and every claim tagged to its source. It is clearly labelled as a draft, never changes an incident, and nothing is sent anywhere unless you set it up. [Root-cause drafts](https://github.com/openduty/openduty/blob/main/guides/root-cause-drafts.md).

## Slack incident channels

A service can open a public Slack channel for each qualifying incident (opt in per service, High urgency only or any). The channel gets the title, urgency, service name and links back, never alert details or notes, and the resolution is posted to it. It runs on the timer worker, so Slack problems never delay paging; failures are shown on the incident with a Try again button. [Slack incident channels](https://github.com/openduty/openduty/blob/main/guides/slack-incident-channels.md).
