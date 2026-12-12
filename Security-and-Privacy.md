# Security and Privacy

## Isolation between organizations

Every table that holds organization data has a **row-level-security policy**. The application connects as a role that the database itself restricts to the current organization, so a query that forgot a filter returns nothing, not another tenant's data. Tables that are not tenant data (sign-in links for chat, subscriber tokens) are *deny-all* and reached only through narrow, purpose-built database functions. A test registers every table and fails if one lacks a policy.

## People and access

- Roles: viewer, responder, admin, owner. A button in a chat app acts as a **linked OpenDuty member** with their role, never as "whoever is in the channel".
- Passwords are hashed. **Two-factor** (TOTP with recovery codes) and **OIDC single sign-on** are available. See the [authentication guide](https://github.com/openduty/openduty/blob/main/guides/authentication.md).
- Everything that changes configuration is written to the **audit log** with the actor, including chat accounts.
- Session tokens are bearer tokens; keep OpenDuty behind TLS.

## Links and callbacks

- Acknowledge/snooze/resolve links are **signed and expire**. Opening one shows a confirm page; only the click acts, so link previews cannot.
- Inbound webhooks (Slack, Telegram, SMS, voice, GitHub) are **signature-checked**; Slack requests are replay-protected.
- A browser's push subscription can be renewed by its own service worker with a token that works for **one device only** and dies at the first renewal.

## Outbound calls

Webhooks, push endpoints and checks use addresses people supply. Push endpoints must belong to a real push service. With `OPENDUTY_BLOCK_PRIVATE_NETS=true` every outbound connection refuses private, loopback and link-local addresses at connect time. Chat adapters make alert text inert (no `@channel`, no markup injection).

## Secrets

- Stored check credentials are encrypted with a key from `OPENDUTY_SECRETS_KEY` or the signing secret.
- Secrets in check results and in AI prompts are **redacted**.
- Contact addresses are masked in API answers.
- Nothing secret belongs in Helm values; use a Secret.

## Agents

An agent holds a scoped token, connects outbound, cannot listen on a port, spawn a process, load a plugin or read the database. Core cannot send it code. This is enforced by a build-time test on the agent's dependencies.

## No telemetry

The binaries do not phone home, and a test fails if a telemetry library appears among the dependencies. The web app loads no remote fonts, scripts or analytics. Optional features (a language model, push relay, SMS provider) send data only to the endpoint **you** configure.

## Supply chain

Releases are signed with keyless cosign, images carry provenance and an SBOM, and CI runs a vulnerability scan on each shipped binary.
