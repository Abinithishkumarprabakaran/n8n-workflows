# 02 · Site uptime monitor

Checks [nithishkumar.dev](https://nithishkumar.dev) every 30 minutes for HTTP status, expected page content and response time. It alerts Slack **once** when the site goes down and **once** when it recovers, with how long it was down. It never posts on every check.

![Workflow canvas](canvas.png)

```
Schedule (every 30 min) → Code "Start timer" → HTTP Request (GET homepage)
  → Code "Evaluate + remember state" → If "Send alert?" ── true  → Slack alert
                                                        └─ false → No Operation "Healthy, no change"
```

## Design choices

- **Alert on state changes, not on every check.** Up/down status, the failure count and when it started live in workflow static data (`$getWorkflowStaticData('global')`). Alerts fire only on the transitions *up → down* and *down → up*.
- **Two strikes before alerting.** One failed check is treated as a blip. The DOWN alert fires after two in a row (`FAILS_BEFORE_ALERT = 2`).
- **Check content, not just status.** A broken deploy can return `200` with an error page, so the check also requires expected text in the HTML.
- **Latency is measured, not guessed.** The HTTP Request node doesn't report timing, so a Code node records the start time and the evaluation step subtracts it.
- **Network failures are data.** The HTTP node runs with *Never Error* and *On Error: Continue*, so timeouts and DNS failures reach the evaluation step as problems instead of crashing the run.
- **No retries.** Retrying the request would hide real outages. The two-strike rule handles transient failures instead.
- **Quota-aware schedule.** 30 minutes is about 1,440 executions a month, which fits a small plan alongside the other workflows.

## Tested

- A healthy run: `statusCode 200`, content check passed, `alert: false`, nothing posted.
- The target pointed at a page that returns 404: the DOWN alert below.

![DOWN alert in Slack](slack-down-alert.png)

Static data is only saved for production executions, not manual test runs. Testing the *down → recovered* transition therefore needs the published workflow on a short schedule.

## Setup

Change `url` in **Start timer**, the expected text in **Evaluate + remember state**, and `SLOW_MS` to suit your site. Credentials needed: **Slack**.
