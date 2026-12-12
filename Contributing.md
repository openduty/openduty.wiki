# Contributing

OpenDuty is built in public. Issues and pull requests are welcome.

## Run the tests

```sh
make test      # unit tests
make itest     # integration tests; need OPENDUTY_TEST_OWNER_URL, _APP_URL and _CLAIM_URL
```

The integration tests need a Postgres with the three roles from `deploy/bootstrap.sql`; run the whole suite with `go test -race -p 1 ./...`. The web app lives in `web/` (Next.js, static export embedded in the core binary); there `npm test` runs the service-worker tests, and `npx tsc --noEmit`, `npx eslint src` and `npm run build` should be clean.

## Rules the build enforces

- **Package boundaries** (`internal/archtest`): the agent must not link the database driver, notification code, schedule code or process-spawning packages; telemetry libraries are forbidden everywhere.
- **Every new table** must be registered in the tenancy test with a row-level-security policy.
- **The web app** loads no remote fonts, scripts or analytics.
- **The guides are checked** by a test: a broken link or heading anchor in the README, the guides or `llms.txt` fails the build.

## How we work

- Small, reviewable commits; tests with the change; mutation-test the tricky parts (break the code on purpose and confirm a test fails).
- Be honest in docs: say what was tested and what was not (for example "not yet tried against a live Slack workspace").
- An issue per idea. Check the open issues first; a partly done one says what is left.

## Good first areas

Notification adapters (each is a single file with a validator and tests), check kinds (a probe plus a validated config), guides, and importers.
