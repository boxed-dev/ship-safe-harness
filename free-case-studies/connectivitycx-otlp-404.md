# Case Study: The 4-Week Silent Trace Outage (Existence vs. Arrival)

> **Summary:** A production LLM SMS agent's distributed tracing was dead for roughly four weeks. The health check was green the entire time. The exporter was correctly configured and erroring on every single batch. The cause was one wrong character in a URL path. The lesson is the whole reason this kit exists: a check that something *exists* is not a check that data *arrives*.

This is from a system I run in production, not a public CVE. The numbers below are from a live read-only audit of the running containers and the trace database, not a reconstruction.

## What happened

A Python FastAPI SMS RAG agent (`milo-agent`) exports OpenTelemetry traces to a Langfuse instance for LLM observability: every prompt, retrieval, token count, and latency, the data you need to debug why the agent gave a bad answer. It was wired up correctly. The environment variable was set, the keys were valid, the exporter was running.

It had been failing on every export for about four weeks. `docker logs milo-agent-api` showed, every ~10 seconds, continuously:

```
opentelemetry.exporter.otlp...trace_exporter: Failed to export span batch code: 404, reason: Not Found
```

The trace database confirmed it: Langfuse's ClickHouse `traces` table held 31,490 rows, and the newest one was timestamped `2026-05-26`. Four weeks of nothing after that. Distributed LLM tracing, the thing you reach for the moment a customer says "the bot said something wrong," had been dead for a month and no one knew.

## Root cause

One wrong path segment.

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://langfuse.milo.connectivity.cx
```

The OTLP HTTP exporter POSTs spans to `<endpoint>/v1/traces`. But Langfuse's OTLP ingestion lives under `/api/public/otel`. So every batch went to a path that returned 404. The exporter did exactly what it was told, to the wrong door, forever.

The fix was one line:

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://langfuse.milo.connectivity.cx/api/public/otel
```

Redeploy, and traces start landing again. Roughly two minutes of work. The expensive part was the four weeks before anyone looked.

## Why nothing caught it

This is the important part, and it is the pattern behind most silent production failures in AI systems.

- **The container was healthy.** `/health` returned 200 the whole time. The process was up, serving SMS, answering customers. By every *existence* check, the system was fine.
- **The write path had no *arrival* check.** Nothing anywhere asked "did a trace actually land in the last 24 hours?" The only signal that tracing was dead lived in a log line that scrolled past every 10 seconds, which is to say, nowhere anyone was looking.
- **The error storm hid other errors.** The 404 spam was so constant it would have buried a genuine error in the noise. So the silent failure also degraded the detection of *loud* failures.

A green health check told the truth about the wrong question. The container existed. The data did not arrive. There was no gate that knew the difference.

## How Ship-Safe Harness catches this

- **`5-free-skills/detect-failure-classes.md`**, intake step 6, exists specifically for this. It forces the question "for every external dependency the system *writes to*, is there a check that data is arriving, or only that the endpoint is reachable?" An unmonitored write path is logged as a silent failure class before it bites.
- **The readiness checklist, items 4 and 5**, are this incident turned into a tickbox: distinguish existence from arrival; put a freshness watchdog on every silent write path.
- **The harness `post-deploy` gate** (`deploy_assert` slot) is where the arrival check lives: after a deploy, assert the new code actually produces the side effect it is supposed to, not just that it booted.

The freshness gate it would generate is about five lines:

```bash
# freshness watchdog: traces must have arrived in the last 24h
newest=$(clickhouse-client -q \
  "SELECT max(timestamp) FROM traces" 2>/dev/null)
age_h=$(( ( $(date +%s) - $(date -d "$newest" +%s) ) / 3600 ))
[ "$age_h" -lt 24 ] \
  || { echo "REFUSE/ALERT: newest trace is ${age_h}h old. Pipeline is dead."; exit 1; }
```

Five lines, run on a cron, would have turned a four-week blind spot into a page within a day.

## Lessons

1. **"Configured correctly" is not "working."** The exporter was configured *perfectly*. It was also failing 100% of the time. Configuration is an existence fact; delivery is an arrival fact. Test the arrival.
2. **Every write path needs a freshness check.** Traces, webhooks, queue drains, analytics, anything your system sends *out* and assumes lands. If nothing asserts arrival, you will find out it stopped only when you go looking during an unrelated fire.
3. **A log line is not an alert.** "It's in the logs" means "no one knows." If it matters, it gates a deploy or it pages someone. The middle ground is a four-week outage.
4. **Loud errors mask other loud errors.** A constant error storm is not just its own bug; it is a detector for every other bug you have turned off.

The broader pattern, the same one in every case study in this kit: AI systems are built to pass the demo. The demo proves the happy path *exists*. Production failures live in the paths where something was supposed to *arrive* and quietly stopped. The harness exists to assert arrival, on a schedule, fail-closed, before and after every deploy.

## Sources

- Live read-only production audit: `docker logs milo-agent-api`, Langfuse ClickHouse `traces` table (`SELECT max(timestamp)`), container `inspect` of `OTEL_EXPORTER_OTLP_ENDPOINT`.
- OpenTelemetry OTLP/HTTP exporter spec: traces POST to `<endpoint>/v1/traces`.
- Langfuse OTLP ingestion path: `/api/public/otel`.
