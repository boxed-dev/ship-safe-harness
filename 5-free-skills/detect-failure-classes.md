---
name: detect-failure-classes
description: Mine a codebase's real production failure history (logs, dead-letter tables, incident notes, error trackers) into a ranked list of failure classes the harness must gate. The first step of building any harness. Start here.
trigger: "build a harness" | "what should I test" | "failure modes" | "where does this break"
category: discovery
output: FAILURE-CLASSES.md (ranked list, each row mapped to a future gate)
---

# Detect Failure Classes

## Why this matters

A harness built from theory tests the wrong things. It checks what the framework's tutorial checks, not what your system actually breaks on. Every gate worth having traces back to a real failure: a customer who got a wrong answer, a job stuck in a dead-letter queue, a deploy that shipped the working tree, a trace pipeline that died and nobody noticed for a month.

So you do not start by writing tests. You start by finding the failures that already happened. Let the failure modes emerge from evidence, then build one gate per class. Vendor-default metrics ("accuracy", "latency") are where teams start and why their evals pass while their product fails users. Production has already told you what to test. Read what it said.

## What this builds

A `FAILURE-CLASSES.md` at the repo root: a ranked table of distinct failure classes, each with the evidence that it is real, its blast radius, and the gate that will close it. This file is the input to every other skill in the kit.

## Intake: where the evidence lives

Find and read, in this order (skip what does not exist, note what you skipped):

1. **Incident / postmortem notes.** Search the repo and docs for `INCIDENT`, `postmortem`, `outage`, `RCA`, `CLAUDE.md` war stories.
   ```bash
   grep -rniE "incident|postmortem|outage|rca|root cause|broke in prod|hotfix" \
     --include="*.md" . | head -40
   ```
2. **Dead-letter / failure tables.** Look for queue tables, retry tables, `*_failed`, `*_dlq`, `status = 'failed'`.
   ```bash
   grep -rniE "dead.?letter|dlq|_failed|retry_count|status.*failed" \
     --include="*.sql" --include="*.py" --include="*.ts" --include="*.go" . | head -40
   ```
3. **Error tracker config.** Find Sentry / Rollbar / Bugsnag init, then ask the user for the top 10 issues by event count from the last 90 days (you cannot read their dashboard; ask).
4. **Log error patterns.** If you have access to logs, grep for repeated errors. If not, ask the user to paste the output of their log aggregator's "top errors" view.
   ```bash
   # if logs are local / dockerized:
   docker logs <container> 2>&1 | grep -iE "error|exception|failed|timeout|404|500" \
     | sed -E 's/[0-9]{4}-[0-9]{2}-[0-9]{2}[T ][0-9:.]+//' | sort | uniq -c | sort -rn | head -30
   ```
5. **Support / churn signal.** Ask the user: what is the last thing a customer complained about that turned out to be a bug?
6. **The silent class (most important, hardest to find).** For every external dependency the system *writes to* (a trace sink, a webhook, a queue, an analytics pipeline), ask: is there any check that data is *arriving*, or only that the endpoint is *reachable*? An unmonitored write path is a silent failure class by default. (See the OTLP-404 case study.)

## Generate: the ranked table

Produce `FAILURE-CLASSES.md`. One row per *distinct* class. Rank by `blast_radius / detection_time`: a revenue failure that takes a month to notice ranks above a cosmetic bug caught in seconds.

```markdown
# Failure Classes — <system name>

Pinned: <repo SHA>. Evidence sources read: <list>. Sources unavailable: <list>.

| # | Failure class | Evidence (real, cited) | Blast radius | Detection today | Gate that closes it | Layer |
|---|---|---|---|---|---|---|
| 1 | Trace pipeline writes to wrong path, 404s silently | `docker logs`: 404 every 10s; last trace 4wk old | All prod observability blind | None (health stays green) | freshness watchdog on last-trace timestamp | post-deploy |
| 2 | Working-tree deploy ships uncommitted code | git history shows deploys ahead of origin | Unreviewed code in prod | None | deploy-gate: origin-ancestry check | deploy |
| 3 | Agent gives wrong answer on case X | support ticket #1234 | Customer-facing, liability | None | golden case + eval gate | eval |
```

Rules for the table:
- **No invented rows.** Every class needs a citation a reader can check. If you suspect a class but have no evidence, put it in a separate "Suspected, unverified" section, do not rank it as real.
- **One class per row.** Three symptoms of the same root cause are one class.
- **Name the detection gap honestly.** "Detection today: none" is the most valuable cell in the table. It is why the gate is worth building.
- **Map every class to exactly one gate and one harness layer** (verify / eval / e2e / deploy / post-deploy / agent-safety). Unmappable class means you do not understand it yet.

## Self-check

Before you finish:
- Is the #1 row actually the highest `blast_radius / detection_time`, or just the easiest one you found? Re-rank.
- Is there at least one *silent* class (green health, broken reality)? If not, you have not looked at the write paths. Go back to intake step 6.
- Could a stranger verify each evidence cell from the repo or from a command? If not, it is an anecdote. Cut it or downgrade to suspected.

## Next

Feed `FAILURE-CLASSES.md` to `find-seams` (to make the gates testable) and `scaffold-golden-suite` (to build the eval gate for the AI-behavior classes).

## Reference

- Michael Feathers, *Working Effectively with Legacy Code* — characterization tests: pin what the system does today before changing it.
- Hamel Husain, "Your AI Product Needs Evals" — start evals from production failures, not benchmarks.
- See `free-case-studies/connectivitycx-otlp-404.md` for a worked example of the silent class.
