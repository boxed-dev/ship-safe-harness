---
name: selftest-the-harness
description: Generate hermetic self-tests for every gate in the harness, so the harness proves it works instead of claiming it. Builds throwaway fixtures, points the seam at them, asserts exit codes and output, and tests every exit path of stateful gates.
trigger: "test the harness" | "self-test" | "prove the gates work" | "is my harness trustworthy"
category: meta
output: test/selftest.sh that prints "N passed, 0 failed"
---

# Self-Test the Harness

## Why this matters

If you've never seen a gate fail, you don't actually know it works — you're trusting it. Harnesses usually lie by passing for the wrong reason: a check that exits 0 because its input was empty, a "fail-closed" branch that quietly falls through, a regression gate reading a baseline file that doesn't exist and treating the missing "0" as fine. You catch these only by feeding each gate a known-bad input and asserting it refuses.

That's the gap between "I built gates" and "here's a suite of assertions, all green, that you can run yourself in two seconds with no production access." The second one is what makes the harness credible, and it's what keeps it safe to change: edit a gate, and the self-test tells you right away if you broke its refusal.

## What this builds

`test/selftest.sh`: a single runnable file that, for each gate, constructs a fixture, runs the gate against it through the `$HARNESS_REG` seam, and asserts the result. It prints a count and exits non-zero if any assertion fails.

## Intake

For each gate built (`verify`, `eval`, `deploy-gate`, `e2e`, `envelope`/agent-safety, plus any preflight checks):
1. List its **refusal conditions** (every input that must make it exit non-zero).
2. List its **pass condition** (the one input that must make it exit 0).
3. For stateful gates, list **every exit path** (e.g. an agent envelope: normal-0, propagate-last-rc, kill-switch, cost-ceiling). Each is a separate assertion.

## Generate: the harness

```bash
#!/usr/bin/env bash
# selftest.sh — hermetic. no network, no prod.
set -uo pipefail
pass=0; fail=0
ok()   { pass=$((pass+1)); }
bad()  { fail=$((fail+1)); echo "  FAIL: $1"; }

# assert a command exits with an expected code
expect_rc() { # <desc> <want_rc> <cmd...>
  local desc="$1" want="$2"; shift 2
  "$@" >/dev/null 2>&1; local got=$?
  [ "$got" = "$want" ] && ok || bad "$desc (want rc $want, got $got)"
}
# assert output contains a substring
expect_out() { # <desc> <needle> <cmd...>
  local desc="$1" needle="$2"; shift 2
  "$@" 2>&1 | grep -q "$needle" && ok || bad "$desc (missing '$needle')"
}

tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT

# --- deploy-gate refusals ---
printf '{"services":{"x":{"dir":"%s","deploy_type":"wat"}}}' "$tmp" > "$tmp/bad.json"
expect_rc "deploy-gate refuses unknown deploy_type" 1 \
  env HARNESS_REG="$tmp/bad.json" ./lib/deploy-gate.sh x --confirm

git -C "$tmp" init -q; : > "$tmp/f"; git -C "$tmp" add f
git -C "$tmp" -c user.email=t@t -c user.name=t commit -qm x
printf '{"services":{"x":{"dir":"%s","deploy_type":"docker"}}}' "$tmp" > "$tmp/noremote.json"
expect_rc "deploy-gate refuses commit not on origin" 1 \
  env HARNESS_REG="$tmp/noremote.json" ./lib/deploy-gate.sh x

# --- eval gate: regression + known-failing ---
printf '0.95' > "$tmp/s.baseline"
expect_out "eval refuses on regression below baseline" "regress" \
  env HARNESS_REG="$tmp/bad.json" SCORE_OVERRIDE=0.80 ./lib/eval.sh s

# --- agent envelope: every exit path (if you run agents) ---
expect_rc "envelope normal path exits 0"        0  ./lib/envelope.sh true
expect_rc "envelope propagates inner failure"   1  ./lib/envelope.sh false
expect_rc "envelope kill-switch exits 99"       99 env KILL=1 ./lib/envelope.sh true
expect_rc "envelope cost ceiling exits 98"      98 env MAX_USD=0 ./lib/envelope.sh true

# --- registry seam fails closed ---
expect_rc "any gate refuses a missing registry" 1 \
  env HARNESS_REG=/no/such/file ./lib/deploy-gate.sh x

echo "────────────────────────────"
echo "selftest: $pass passed, $fail failed"
[ "$fail" = 0 ] && { echo "SELFTEST PASS"; exit 0; } || { echo "SELFTEST FAIL"; exit 1; }
```

Adapt the assertions to the gates you actually built. The pattern is fixed: **build a fixture, override the seam, assert the refusal.**

## Rules

- **Every gate gets at least one refusal assertion and one pass assertion.** Test only the happy path and you've barely tested it.
- **Stateful gates: one assertion per exit path.** If an envelope has four exits, that's four assertions. Three means one path is untested.
- **Fixtures are throwaway and built in-test** (`mktemp -d`, in-line JSON, a real `git init` for git checks). Never point a self-test at a real service or the network. If a test needs prod, the seam is wrong, go back to `find-seams`.
- **A gate you cannot self-test gets documented as untested**, not claimed. Add it to a "Not yet self-tested" list in `HARNESS.md` so the honesty is on the record.

## Self-check

- Temporarily break one gate (make its `*)` case `exit 0`). The self-test must go red. If it stays green, the assertion for that path is missing, add it.
- Run it with wifi off. It must still pass. If it doesn't, a gate is reaching for the network or prod, and the seam is wrong.
- Count: does "N passed" equal the number of refusal + pass paths across all gates? If it is lower, you have untested paths.

## Wire it in

- Run `test/selftest.sh` in pre-commit and in CI. The harness that gates your code must itself be gated.
- Put the green count in your README or report. "27 passed, 0 failed, hermetic" is the single most credible line you can publish about a harness.

## Reference

- The pattern mirrors a real harness whose self-test runs 27 hermetic assertions (build fixture, override seam, assert exit code), including all four exit paths of its agent envelope.
- Michael Feathers — characterization tests pin current behavior; here you pin each gate's *refusal* behavior.
