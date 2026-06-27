# Ship-Safe Harness

Your AI app passed its demo. It has zero tests around the parts that fail in production. Before you scale, wrap a harness around it. Same blind spot behind the Air Canada chatbot ruling (Feb 2024) and a 4-week silent trace outage on a system I run in prod (case studies below).

> **Want the full kit?** 40 harness-builder skills, 12 .cursorrules, 1 MCP config + 5 CLI recipes, 25 adversarial gate-review prompts, 10 case studies. 5-minute install. **$10 flat.**
>
> → **[rishabhvaai.gumroad.com/l/shipsafeharness](https://rishabhvaai.gumroad.com/l/shipsafeharness)**

---

A test suite is something you write. A harness is something you wrap around code that already ships. Its job is to turn the failures you only find in production into refusals you hit before deploy.

Most vibe-coded AI apps have neither. They have a green `/health` check and a prayer. A green health check tells you the container is up. It does not tell you the traces are landing, the messages are sending, the agent is staying inside its budget, or that today's model version still answers the way last week's did. Those are the things that break silently, and silence is the whole problem.

This is two things in one repo:

1. **A 40-point harness-readiness checklist** to assess what you have. Run it. Every item you cannot tick is an ungated failure class.
2. **5 generator skills** that build the missing gates around *your* codebase, in any language, using an AI coding agent (Claude Code / Cursor). You do not adopt my harness. You generate yours.

Not a SaaS. Not a framework you install. Markdown files you run through an agent that point at your repo and leave working gates behind.

---

## The 40-Point Harness-Readiness Checklist

**Your demo works. That is not the question. The question is: what happens the first time it quietly stops working, and how long until you notice?**

Tick what is true. Every unticked item is a failure class with no gate in front of it.

### Failure classes (do you even know what breaks?) — 7 items

- [ ] **1.** You have a *written* list of how this system has actually failed: real incidents, dead-letter rows, support tickets. Not a guessed list.
- [ ] **2.** Each known failure class maps to exactly one gate that would refuse it before deploy. An unmapped failure is an ungated failure.
- [ ] **3.** You can name the single highest-blast-radius failure (revenue, or customer-facing) and point to the test that covers it.
- [ ] **4.** You distinguish *existence* checks from *arrival* checks. A green `/health` is not "traces are landing," "messages are sending," or "jobs are draining."
- [ ] **5.** Silent failures have a freshness watchdog (last-trace timestamp, dead-letter count > 0, age of last successful job), not just an up/down ping.
- [ ] **6.** You know which parts are AI/LLM (non-deterministic) and which are deterministic, and they are tested differently.
- [ ] **7.** Every "it works" claim is backed by a command a stranger can run and get the same answer.

### Determinism & seams — 6 items

- [ ] **8.** The harness reads each service's *real* lint/test/build/deploy commands from one declarative file (a registry), not hardcoded per script.
- [ ] **9.** Every gate reads that registry through one injectable seam (an env var or config path), so it can be pointed at a throwaway fixture.
- [ ] **10.** Gates run hermetically. No gate needs network or production access in order to be tested.
- [ ] **11.** LLM calls are pinned to an exact model version, never a floating alias (`gpt-4o`, `claude-3-5-sonnet-latest` drift under you silently).
- [ ] **12.** Tests are deterministic, or explicitly marked stochastic. A stochastic check that runs once and passes is not a test.
- [ ] **13.** Time, randomness, and IDs are injectable, so a failing run can be reproduced exactly.

### Golden datasets & evals — 7 items

- [ ] **14.** You have at least one versioned golden dataset (inputs + expected behavior) checked into the repo as code.
- [ ] **15.** Golden cases come from real production failures and support queues, not synthetic generation.
- [ ] **16.** There is a holdout split you never tune against.
- [ ] **17.** Deterministic graders (string / JSON / exit-code) cover everything checkable without judgment. LLM-as-judge is used only for genuinely subjective criteria.
- [ ] **18.** Any LLM-as-judge is fenced (user data delimited as untrusted), pinned to a version, returns a structured verdict, and defaults to **FAIL** on empty or garbled output.
- [ ] **19.** The eval gates on an absolute pass-rate threshold **and** a per-baseline regression delta (a baseline score persisted in the repo).
- [ ] **20.** A known-failing case is in the suite and asserted to fail, proving the grader can actually fail.

### The gates — 8 items

- [ ] **21.** **verify**: deterministic checks (lint / type / unit) run from the registry's real commands. No "unified test" fiction that does not match how each service actually tests.
- [ ] **22.** **eval**: the golden suite runs and gates on threshold + regression on every change to AI behavior.
- [ ] **23.** **e2e**: the real end-to-end path is default-deny. It must be explicitly enabled (`--confirm`); the literal default is off.
- [ ] **24.** **deploy**: only SHAs reachable from `origin` deploy (ancestry check), never the working tree. Dry-run is the default; shipping is opt-in.
- [ ] **25.** **deploy**: fails closed when offline or when a required tool is missing. `gitleaks` not installed means *refuse*, not *skip*.
- [ ] **26.** **deploy**: a secret scan runs and refuses on any hit, before anything ships.
- [ ] **27.** **agent-safety** (if you run agents): a kill-switch exit code, a cost/attempt ceiling, bounded retries, and an always-valid-JSON trace of what the agent did.
- [ ] **28.** **post-deploy**: a "healthy but broken" check that asserts the new code actually serves correct responses, not just that the container came up.

### Self-testing the harness — 4 items

- [ ] **29.** Every gate has a self-test that builds a throwaway fixture, points the seam at it, and asserts the exit code + output.
- [ ] **30.** Stateful gates test *every* exit path (pass / fail / kill / ceiling), not just the happy path.
- [ ] **31.** The whole self-test suite runs with one command and prints "N passed, 0 failed."
- [ ] **32.** A gate with no self-test is documented as "untested" and is not claimed as a control. An untested gate is a wish.

### CI & production feedback — 6 items

- [ ] **33.** Deterministic gates run on every commit (pre-commit hook or CI), not when someone remembers.
- [ ] **34.** The full eval runs on PR / merge and blocks the merge on failure.
- [ ] **35.** A weekly canary re-runs the eval against production behavior, to catch drift no PR introduced (model updates, data shift).
- [ ] **36.** Production failures auto-nominate new golden cases. The loop closes.
- [ ] **37.** The harness itself is under version control with a real commit history. If your deploy gate checks SHAs, the harness cannot live in an untracked folder.
- [ ] **38.** Migrations have a gate, or at minimum an explicit acknowledged reminder, before deploy. Not silent.

### The two that matter most — 2 items

- [ ] **39.** The harness fails closed by default, everywhere. An unknown or unhandled state *refuses*. It never passes by accident.
- [ ] **40.** You have run the whole harness end to end at least once, and it caught at least one real problem you did not already know about.

---

### Before you scale

1. You ticked all 40.
2. You watched the harness refuse at least once on a real failure (item 40), not just pass.
3. The harness is committed (item 37), so its own claims are reproducible.

**If you cannot tick all 40, you do not have a harness. You have a health check and optimism. That is fine for a demo and expensive in production.**

---

## 5 Free Generator Skills

These build the missing gates around your codebase. They are in `5-free-skills/`. Drop them into `.claude/skills/` and run with `/skill <name>` in Claude Code (or paste into Cursor). Each one reads your repo and writes working files, in your language.

| Skill | What it builds |
|---|---|
| `5-free-skills/detect-failure-classes.md` | Mines your logs, dead-letter tables, and incident history into the ranked list of failure classes the harness must gate. Start here. |
| `5-free-skills/find-seams.md` | Finds the one injectable seam (env var / config path) that lets every gate be tested hermetically, with no prod access. |
| `5-free-skills/scaffold-golden-suite.md` | Generates a versioned golden dataset + a deterministic grader + a regression baseline, from your real production failures. |
| `5-free-skills/build-deploy-gate.md` | Generates a fail-closed deploy gate: deploys only origin-reachable SHAs, dry-run by default, refuses on secret-scan hits or when offline. |
| `5-free-skills/selftest-the-harness.md` | Generates hermetic self-tests for every gate you built, so the harness proves itself instead of claiming it. |

---

## 2 Free Case Studies

| Case Study | What went wrong |
|---|---|
| `free-case-studies/connectivitycx-otlp-404.md` | A production LLM agent's distributed tracing was dead for ~4 weeks. Health was green the whole time. Existence check passed; arrival check did not exist. One-line cause. |
| `free-case-studies/air-canada-chatbot.md` | Air Canada's support chatbot invented a refund policy. A tribunal held the airline liable. No eval, no guardrail, no harness around the one thing the bot did. |

---

## What This Is NOT

Not a SaaS. Not a test framework you `npm install`. Nothing phones home.

These are static markdown files. You run them through an agent against your own repo, the agent writes gates in your stack, you commit them. There is no dashboard, no runtime, no dependency on me. The harness is yours and lives in your repo.

This also is not a substitute for real testing discipline if you are in a regulated domain (health, finance). It covers the failure classes that show up constantly in AI apps that were shipped from a working demo. It does not cover everything.

---

## Want the Full Kit?

The checklist and 5 generator skills are free. The kit has 40 skills across the full harness lifecycle, including 14 that are AI/LLM-specific: LLM-as-judge calibration against a human baseline, RAG retrieval eval (recall / precision / context-faithfulness), multi-tenant isolation tests, agent *trajectory* eval (not just final answer), flakiness quarantine, cost-ceiling metering, and characterization tests for legacy code with no tests at all.

Also included: 12 Cursor rules, 1 MCP config + 5 CLI recipes (pre-commit gate, GitHub Actions eval-on-PR, canary cron, gitleaks deploy gate, freshness watchdog), and 10 case studies with full root-cause analysis, including the one where floating model aliases silently regressed a production agent's accuracy and no eval was watching.

No SaaS. No subscription. Markdown files that live in your repo.

**$10 flat. → [rishabhvaai.gumroad.com/l/shipsafeharness](https://rishabhvaai.gumroad.com/l/shipsafeharness)**

---

## Topics

`claude-code` `cursor` `llm` `evals` `testing` `ci` `mcp` `vibe-coding` `ai-agents` `observability` `regression-testing` `harness`

---

If this saved you from scaling something that fails silently, star the repo. Then send it to whoever on your team shipped an AI feature straight from the demo.
