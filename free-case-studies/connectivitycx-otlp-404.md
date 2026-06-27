# The 4-week trace outage nobody saw (health was green the whole time)

31,490 traces in the database. Newest one stamped `2026-05-26`. Then four weeks of nothing.

This is from a system I run in production, not a public CVE. The numbers are from a live read-only audit of the running containers and the trace database.

## What happened

`milo-agent` is a Python FastAPI SMS agent that exports OpenTelemetry traces to Langfuse: every prompt, retrieval, token count, latency. The stuff you need when a customer says "the bot told me something wrong." It was wired up right. Env var set, keys valid, exporter running.

And it had been failing on every single export for about four weeks. `docker logs milo-agent-api` showed this, every ~10 seconds, nonstop:

```
opentelemetry.exporter.otlp...trace_exporter: Failed to export span batch code: 404, reason: Not Found
```

Langfuse's ClickHouse `traces` table: 31,490 rows, newest `2026-05-26 06:33`. A month of dead tracing. The thing you reach for the moment a customer complains had been off for weeks and nobody knew.

## The cause: one wrong path segment

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://langfuse.milo.connectivity.cx
```

The OTLP HTTP exporter POSTs to `<endpoint>/v1/traces`. Langfuse's OTLP ingestion lives under `/api/public/otel`. So every batch hit a 404. The exporter did exactly what it was configured to do, against a URL that was never going to accept it.

The fix was one line:

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://langfuse.milo.connectivity.cx/api/public/otel
```

Redeploy, traces land again. Two minutes of work. The expensive part was the month before anyone looked.

## Why nothing caught it

This is the part worth your attention, because it's the shape of most silent failures in AI systems.

The container was healthy. `/health` returned 200 the entire time. The process was up, serving SMS, answering customers. Every up/down check said fine.

But nothing checked that traces were *arriving*. Nobody had asked "did a trace land in the last 24 hours?" The only evidence tracing was dead was a log line scrolling past every 10 seconds. Nobody reads those.

And the 404 spam made it worse. It was so constant that a real error would've drowned in it. So the silent failure was also actively degrading detection of the loud ones.

A green health check answered a question correctly — "is the container up?" — that wasn't the question that mattered.

## What would have caught it

A freshness check. Five lines on a cron:

```bash
# traces must have arrived in the last 24h
newest=$(clickhouse-client -q "SELECT max(timestamp) FROM traces" 2>/dev/null)
age_h=$(( ( $(date +%s) - $(date -d "$newest" +%s) ) / 3600 ))
[ "$age_h" -lt 24 ] || { echo "ALERT: newest trace is ${age_h}h old. Pipeline is dead."; exit 1; }
```

Five lines would've turned a four-week blind spot into a page within a day.

In this kit:
- `5-free-skills/detect-failure-classes.md`, intake step 6, makes you ask the exact question that was missing here: for everything the system *writes to* — a trace sink, a webhook, a queue — is there a check that data arrives, or only that the endpoint is reachable?
- Checklist items 4 and 5 are this incident as a tickbox: existence isn't arrival; put a freshness watchdog on every write path.
- The harness `post-deploy` gate is where that arrival check belongs — after a deploy, prove the code does the thing, not just that it booted.

## What I'd tell you over a coffee

- "Configured correctly" and "working" are different facts. This exporter was configured perfectly and failing 100% of the time. Test delivery, not config.
- Every path your system writes *out* of — traces, webhooks, queue drains, analytics — needs a freshness check. Without one, you find out it stopped during some unrelated fire weeks later.
- If something matters, it gates a deploy or it pages someone. "It's in the logs" means nobody knows.
- A constant error storm isn't just its own bug. It's a detector you've switched off for every other bug.

Same pattern as every story in this kit: AI systems get built to pass the demo. The demo proves the happy path exists. The failures live where something was supposed to arrive and quietly stopped.

## Sources

- Live read-only production audit: `docker logs milo-agent-api`, Langfuse ClickHouse `traces` (`SELECT max(timestamp)`), container inspect of `OTEL_EXPORTER_OTLP_ENDPOINT`.
- OpenTelemetry OTLP/HTTP spec: traces POST to `<endpoint>/v1/traces`.
- Langfuse OTLP ingestion path: `/api/public/otel`.
