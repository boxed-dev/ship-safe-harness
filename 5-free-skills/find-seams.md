---
name: find-seams
description: Find or create the one injectable seam (an env var or config path) that lets every harness gate be tested hermetically, against a throwaway fixture, with no network or production access. The decision that makes a harness testable.
trigger: "make tests hermetic" | "test the harness" | "no prod access in tests" | "registry seam"
category: architecture
output: a registry file (services.json or equivalent) + a documented seam env var
---

# Find the Seam

## Why this matters

A gate that can only be tested by running it against production is not a gate you will test. It is a gate you will run once, eyeball, and trust forever. The single decision that separates a harness that proves itself from one that merely claims things is a **seam**: one place you can swap real inputs for a fixture without editing the gate.

Feathers defines a seam as "a place where you can alter behavior without editing in that place." For a harness, the cleanest seam is one environment variable that points at the registry of what to check. In production it points at the real registry. In a self-test it points at a throwaway fixture you built two lines earlier. Same gate code, controlled input. That is what lets 20+ gate tests run in milliseconds with no prod, no network, no secrets.

If you skip this step, every later skill produces gates you cannot test, and the harness fails its own item 29.

## What this builds

1. A **registry file** (e.g. `services.json`) describing each service's real commands and deploy facts, as data, not code.
2. One **seam env var** (e.g. `HARNESS_REG`) that every gate reads the registry through, defaulting to the real file and overridable to a fixture.

## Intake

1. List the services/components the harness will cover (from `FAILURE-CLASSES.md` and the repo layout).
2. For each, find the *real* commands, by reading the files, not guessing:
   ```bash
   # the truth lives in these, per service:
   cat package.json | grep -A20 '"scripts"'     # node
   cat Makefile justfile Taskfile.yml 2>/dev/null
   cat pyproject.toml | grep -A20 '\[tool'        # python
   cat .github/workflows/*.yml                    # what CI actually runs
   cat Dockerfile docker-compose*.yml 2>/dev/null # how it builds/deploys
   ```
3. Note how each service deploys (git push to a platform, docker build + run, scp, GH Action). The deploy gate will branch on this.

## Generate: the registry

One declarative entry per service. Put only facts, no logic.

```json
{
  "services": {
    "api": {
      "dir": "services/api",
      "lint": "ruff check .",
      "typecheck": "mypy .",
      "test": "pytest -q",
      "known_failing": ["tests/test_flaky_payment.py"],
      "build": "docker build -t api .",
      "deploy_type": "docker",
      "deploy_ref": "git-tag",
      "health_url": "https://api.example.com/health",
      "deploy_assert": []
    },
    "web": {
      "dir": "apps/web",
      "lint": "pnpm lint",
      "test": "pnpm test",
      "deploy_type": "coolify",
      "deploy_ref": "origin/main"
    }
  }
}
```

Field rules:
- `known_failing` is the honest bucket: tests that fail today and are not yet fixed. The verify gate skips these *loudly* (prints them) instead of either failing forever or pretending they pass.
- `deploy_assert` is the business-invariant slot: commands that must pass *after* deploy to prove the new code actually serves (the "healthy but broken" guard). Empty for now; populate it for revenue paths first.
- `deploy_ref` records what a deploy is allowed to ship from. `git-tag` or `origin/main`, never "working tree."

## Generate: the seam

Every gate begins by resolving the registry through the seam:

```bash
# top of every lib/*.sh gate
REG="${HARNESS_REG:-services.json}"
[ -f "$REG" ] || { echo "REFUSE: registry not found at $REG"; exit 1; }
```

```python
# python equivalent
import os, json, sys
reg_path = os.environ.get("HARNESS_REG", "services.json")
if not os.path.exists(reg_path):
    sys.exit("REFUSE: registry not found at %s" % reg_path)
registry = json.load(open(reg_path))
```

That single `HARNESS_REG` lookup is the seam. Document it in `HARNESS.md`: "every gate reads the registry through `$HARNESS_REG`; default `services.json`; override to a fixture to test a gate."

## Self-check

- Can you point a gate at a fixture with one line, no code edit?
  ```bash
  printf '{"services":{"x":{"deploy_ref":"working-tree"}}}' > /tmp/_bad.json
  HARNESS_REG=/tmp/_bad.json ./lib/deploy-gate.sh x   # must REFUSE
  ```
  If that does not work, your seam is not real yet.
- Does the registry contain only data? If a gate has logic hardcoded that differs per service, move that fact into the registry.
- Does every gate fail closed when `$HARNESS_REG` points at a missing or malformed file? Test both.

## Next

With the seam in place, `build-deploy-gate` and `scaffold-golden-suite` produce gates that read through it, and `selftest-the-harness` can test all of them hermetically.

## Reference

- Michael Feathers, *Working Effectively with Legacy Code*, ch. 4, "The Seam Model."
- Twelve-Factor App, factor III (config in the environment) — the seam is config, not code.
