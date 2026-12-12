# Building Plugins

OpenDuty **never runs your code**. A "plugin" is anything of yours that reports a result, so it can be written in any language and run anywhere you already run jobs. The agent cannot load plugins, by design.

## The contract

1. Create an **external check** (Checks → New check → Pushed result) with the interval you expect a result.
2. Copy its token (shown once; it can only post results to that check).
3. Post a result whenever your code has an answer:

```sh
curl -X POST https://od.example.com/api/v1/checks/$CHECK_ID/result \
  -H "Authorization: Bearer $CHECK_TOKEN" \
  -d '{"status":"ok","message":"backup finished","latency_ms":734000,"details":{"bytes":18203311}}'
```

| Field | |
|---|---|
| `status` | required: `ok`, `warning` or `critical` |
| `message` | optional, up to 500 characters, shown in the incident |
| `latency_ms` | optional, 0 to 600000, drawn in the history |
| `details` | optional JSON object up to 4096 bytes; secret-looking keys are redacted |

`ok` resolves an open incident; `warning` opens a low-urgency one; `critical` a high-urgency one. **Silence is a failure:** no result for twice the interval marks the check down. At most one result per second per check.

## Recipes

The [building plugins guide](https://github.com/openduty/openduty/blob/main/guides/building-plugins.md) has complete, tested recipes for shell, Python, Node, Go, a Kubernetes CronJob, a GitHub Actions workflow and a Lambda, plus testing and security advice. A Nagios-style plugin runner is proposed in the issue tracker.

## Heartbeats are simpler

If all you need is "did the job run", use a [heartbeat](https://github.com/openduty/openduty/blob/main/guides/heartbeats.md): the job requests a URL when it finishes.
