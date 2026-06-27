---
name: build-deploy-gate
description: Generate a fail-closed deploy gate that ships only origin-reachable commits, dry-runs by default, scans for secrets and refuses on any hit, and refuses when offline or when a required tool is missing. Stops the working-tree-deploy and secret-in-prod failure classes.
trigger: "deploy gate" | "safe deploy" | "stop deploying working tree" | "prevent secret leak on deploy"
category: deploy
output: lib/deploy-gate.sh (or equivalent) + a preflight secret scan
---

# Build a Deploy Gate

## Why this matters

Two failure classes ship constantly from vibe-coded projects. First, deploying the working tree: code that was never committed, never reviewed, never on `origin`, now running in production, impossible to reproduce. Second, a secret riding along in that deploy because nothing scanned for it. Both are invisible until the incident.

A deploy gate makes the unsafe deploy the one that takes extra effort. The default is a dry-run. Shipping requires `--confirm`. It refuses to deploy anything that is not reachable from `origin`. It scans for secrets first and refuses on any hit. And critically, it **fails closed**: if it is offline, or `gitleaks` is not installed, it refuses rather than waving the deploy through. A gate that skips its check when a tool is missing is not a gate.

## What this builds

`lib/deploy-gate.sh` (adapt to your stack) with: an origin-ancestry check, a default-deny `--confirm` flag, a fail-closed secret scan, and a deploy branch per `deploy_type` from the registry.

## Intake

1. Read `deploy_type` and `deploy_ref` for each service from the registry (`find-seams`).
2. Confirm the deploy mechanism per service (git push to platform, docker build+run, scp, GH Action dispatch).
3. Check whether `gitleaks` is available: `command -v gitleaks`. If your team does not have it, the gate must still refuse, not skip.

## Generate: the gate

```bash
#!/usr/bin/env bash
# deploy-gate.sh <service> [--confirm]
set -euo pipefail
REG="${HARNESS_REG:-services.json}"
svc="$1"; shift || true
CONFIRM="false"; [ "${1:-}" = "--confirm" ] && CONFIRM="true"

jqr() { jq -er ".services.\"$svc\".$1" "$REG"; }
dir=$(jqr dir);  deploy_type=$(jqr deploy_type);  deploy_ref=$(jqr deploy_ref)

# 1. fail closed if offline (cannot verify origin == cannot deploy)
git -C "$dir" ls-remote origin >/dev/null 2>&1 \
  || { echo "REFUSE: cannot reach origin (offline?). Failing closed."; exit 1; }

# 2. never deploy the working tree
if ! git -C "$dir" diff --quiet || ! git -C "$dir" diff --cached --quiet; then
  echo "REFUSE: uncommitted changes in $dir. Commit and push first."; exit 1
fi

# 3. only deploy a commit reachable from origin (ancestry, not exact-match,
#    so a fast-forwarded origin still passes)
git -C "$dir" fetch origin --quiet
head=$(git -C "$dir" rev-parse HEAD)
if ! git -C "$dir" merge-base --is-ancestor "$head" "origin/HEAD"; then
  echo "REFUSE: HEAD $head is not reachable from origin. Push it first."; exit 1
fi

# 4. secret scan, fail closed even if the scanner is missing
if command -v gitleaks >/dev/null 2>&1; then
  gitleaks detect --source "$dir" --no-banner \
    || { echo "REFUSE: gitleaks found secrets. Not deploying."; exit 1; }
else
  echo "REFUSE: gitleaks not installed; cannot verify no secrets. Failing closed."; exit 1
fi

# 5. default-deny: dry-run unless explicitly confirmed
if [ "$CONFIRM" != "true" ]; then
  echo "DRY-RUN ok: $svc @ $head would deploy via $deploy_type. Re-run with --confirm."
  exit 0
fi

# 6. branch per deploy mechanism
case "$deploy_type" in
  coolify|gh-actions) echo "Triggering $deploy_type for $svc @ $head"; : ;;  # platform owns build-from-git
  docker)             echo "Building+shipping docker for $svc @ $head"; : ;;
  scp)                echo "Checksum-verified scp for $svc @ $head"; : ;;     # verify sha256 after copy
  *) echo "REFUSE: unknown deploy_type '$deploy_type'. Failing closed."; exit 1 ;;
esac
```

The shape that matters, in any language: **every unhandled branch ends in REFUSE + exit 1.** The `*)` case is not optional. An unknown state must never fall through to a deploy.

## Self-check (hermetic, via the seam)

```bash
# a no-remote repo must be refused
tmp=$(mktemp -d); git -C "$tmp" init -q; : > "$tmp/f"; git -C "$tmp" add f
git -C "$tmp" -c user.email=t@t -c user.name=t commit -qm x
printf '{"services":{"x":{"dir":"%s","deploy_type":"docker","deploy_ref":"git-tag"}}}' "$tmp" > /tmp/_reg.json
HARNESS_REG=/tmp/_reg.json ./deploy-gate.sh x   # expect REFUSE (not reachable from origin)

# unknown deploy_type must be refused
printf '{"services":{"x":{"dir":"%s","deploy_type":"wat"}}}' "$tmp" > /tmp/_bad.json
HARNESS_REG=/tmp/_bad.json ./deploy-gate.sh x --confirm   # expect REFUSE
```

Confirm both exit non-zero. Then confirm a clean service with `--confirm` omitted prints DRY-RUN and exits 0.

## Self-check (the irony check)

Run the gate on the harness's own repo. If the harness itself is not a git repo with an origin, the gate you just built cannot protect it, and a deploy-discipline tool that lives in an untracked folder is its own counterexample. `git init` the harness first.

## Next

`selftest-the-harness` folds these checks into the one-command self-test. Wire the gate as the only sanctioned deploy path (alias `deploy` to it) so the unsafe path requires going around the tool.

## Reference

- `gitleaks` — https://github.com/gitleaks/gitleaks
- git `merge-base --is-ancestor` — ancestry check that survives fast-forwards.
- See `free-case-studies/connectivitycx-otlp-404.md` for why post-deploy assertions matter even after a clean deploy.
