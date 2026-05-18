---
name: git-workflows
description: Full git workflow for luckymoneyDEV/proops2026-eshop — branch naming, commit-msg hook (accept/reject examples), full PR lifecycle commands (push, gh pr create, squash merge, cleanup), branch protection verification, stale branch rebase, scope vocabulary.
metadata:
  type: project
---

## 1. Our Group + Project

- **Group:** luckymoneyDEV
- **Partners:** KienMono2023 (luckyboyuit06@gmail.com) · tuan_nd
- **Practice repo:** https://github.com/luckymoneyDEV/day22-git-practice (branch protection verified here)
- **Group repo:** https://github.com/luckymoneyDEV/proops2026-eshop (private — branch protection pending Team plan)
- **Decision date:** 2026-05-18

## 2. The 3 Decisions

- **Branch model:** GitHub Flow — `main` + `feature/*` via PR
  - Reason: 2-person team, 1 environment, deploy on-demand — no develop branch, no release branches needed
- **Code review gate:** 1 required approval · dismiss stale on new push · no self-merge · bypass list empty
  - Reason: 2 people = 1 approval sufficient; 0 = no gate; bypass empty = owner cannot skip
- **Merge strategy:** Squash only — 1 commit per PR, linear history on main
  - Reason: training PRs have wip commits; squash keeps `git log main` readable
  - Configured: GitHub Ruleset allows ONLY squash (merge + rebase disabled)

## 3. Branch Naming Convention

- `feature/[author]/short-description` — new feature or docs
- `fix/[author]/short-description` — bug fix
- `ci/[author]/short-description` — CI/CD changes
- `[author]` = KienMono2023 or tuan_nd — makes ownership obvious in `git branch -a`

Real examples from Day 22:
- `feature/KienMono2023/initial-file-structure`
- `feature/KienMono2023/git-workflows-doc`

## 4. Conventional Commits — Scope Vocabulary

Format: `type(scope): subject` — https://www.conventionalcommits.org/en/v1.0.0/

Types: `feat` `fix` `chore` `docs` `refactor` `test` `ci` `perf` `build` `style`

Scopes for this project:
- `api-gateway` — Ocelot gateway, routing, rate limiting
- `identity-service` — IdentityServer4, JWT, auth endpoints
- `product-service` — product/category/SKU CRUD
- `inventory-service` — stock, reservation, warehouse
- `order-service` — order creation, SNS publish
- `infra` — Terraform, Helm, Docker Compose, K8s manifests
- `docs` — README, architecture docs, IRD/DOP files
- `ci` — GitHub Actions, Jenkins pipeline files

Downstream tools that read type prefix:
- **semantic-release**: `feat` → minor bump, `fix` → patch, `BREAKING CHANGE` → major
- **Changelog generator** (git-cliff): `feat`/`fix` → changelog sections, `ci`/`chore` → excluded
- **CI routing**: `ci:` commits skip deploy job (`if: "!startsWith(github.event.head_commit.message, 'ci:')"`)

## 4b. Local Enforcement — commit-msg Hook

Hook installed at `proops2026-eshop/.git/hooks/commit-msg` (active, no npm/husky needed):

```bash
# Test hook rejects bad format:
echo "test" >> README.md && git add README.md
git commit -m "update some stuff"
# Expected: ❌ COMMIT REJECTED — invalid commit message format

# Test hook accepts valid format:
git commit -m "fix(inventory-service): prevent stock overflow"
# Expected: ✅ COMMIT ACCEPTED — hook passes, commit object created

# Bypass hook (not recommended — server-side still enforces PR gate):
git commit --no-verify -m "update some stuff"
# Expected: commit succeeds — hook skipped entirely

# Verify commit format after merge:
git log --oneline -5 | grep -E "^[a-f0-9]+ (feat|fix|chore|docs|refactor|test|ci|perf)\("
# Expected: all recent commits match — any non-matching line = violation
```

**Hook only covers `proops2026-eshop`** — must manually copy to other repos:
```bash
cp proops2026-eshop/.git/hooks/commit-msg <other-repo>/.git/hooks/commit-msg
chmod +x <other-repo>/.git/hooks/commit-msg
```

Note: `--no-verify` bypasses local hook but NOT GitHub branch protection. Two-layer defense: hook catches it early, PR gate catches it at merge.

## 4c. Full PR Workflow — End-to-End Commands

### Start work — always from current main
```bash
git checkout main
git pull origin main
git checkout -b fix/KienMono2023/inventory-stock-overflow
```

### Commit (hook enforced)
```bash
git add src/main/kotlin/com/eshop/inventory/...
git commit -m "fix(inventory-service): prevent stock overflow on concurrent reservations"
# ✅ COMMIT ACCEPTED → hook passes, commit proceeds
# ❌ COMMIT REJECTED → rewrite message: type(scope): subject
# Valid types: feat fix chore docs refactor test ci perf build style
# Valid scopes: inventory-service order-service product-service identity-service api-gateway infra docs ci
```

### Push + Open PR
```bash
git push -u origin fix/KienMono2023/inventory-stock-overflow
# Expected: "Branch 'fix/KienMono2023/...' set up to track remote branch"

gh pr create \
  --title "fix(inventory-service): prevent stock overflow on concurrent reservations" \
  --base main \
  --head fix/KienMono2023/inventory-stock-overflow
# Expected: PR URL printed → paste to tuan_nd for review
# Body: editor opens — fill in What / Why / How to test / Risk from template
```

### After approval — Merge + Cleanup
```bash
# GitHub UI: click "Squash and merge" (Merge + Rebase buttons are disabled by ruleset)
# OR via gh CLI:
gh pr merge <PR-number> --squash --delete-branch
# Expected: "✓ Pull request #N successfully merged" — remote branch deleted automatically

# Clean up locally + verify squash on main
git checkout main
git pull origin main
git branch -d fix/KienMono2023/inventory-stock-overflow
git log --oneline -3
# Expected: ONE commit like "fix(inventory-service): prevent stock overflow... (#N)"
# If you see multiple wip/temp commits → squash was bypassed, check ruleset enforcement
```

### Branch gets stale (tuan_nd pushed to main while you worked)
```bash
git fetch origin
git rebase origin/main
# Resolve conflicts, then:
git push --force-with-lease origin fix/KienMono2023/inventory-stock-overflow
# --force-with-lease: safe (rejects if remote moved under you); never use --force
```

## 5. Branch Protection Rules — Exact Settings

Enforced via GitHub Ruleset (Active) on day22-git-practice:

- Bypass list: **empty** — no one bypasses, including owner
- Target: `main`
- Require PR before merging: **yes**
- Required approvals: **1**
- Dismiss stale approvals on new push: **yes**
- Require conversation resolution: **yes**
- Block force pushes: **yes**
- Allowed merge methods: **Squash only**
- Status checks: toggle ON, check name **empty** until Day 23 adds Jenkins

**Verify protection is still active:**
```bash
# Test push rejection (always clean up after):
echo "x" >> README.md && git add README.md
git commit -m "test: verify protection"
git push origin main
# Expected: remote: GH013 — push declined
git reset --soft HEAD~1 && git checkout -- README.md

# Check ruleset status via gh CLI:
gh api repos/luckymoneyDEV/day22-git-practice/rulesets \
  --jq '.[].enforcement'
# Expected: "active"
```

Evidence — direct push rejected:
```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
! [remote rejected] main -> main (push declined due to repository rule violations)
```

## 6. PR Template

File: `.github/pull_request_template.md`

```
## What
[1-2 sentences describing what changed]

## Why
[1-2 sentences — the reason/motivation]

## How to test
[Exact command(s) to verify the change works]

## Risk
- [ ] Low — docs/config only, no runtime behavior change
- [ ] Medium — logic change, tested locally
- [ ] High — breaking change, needs extra review
```

## 7. Anti-Patterns We Agreed to Avoid

- Force-push to `main` — corrupts shared history
- Self-approving own PRs — defeats review gate
- PRs touching >500 lines — split into smaller PRs
- Direct push to `main` — mechanically blocked by ruleset
- "wip" as PR title — use `type(scope): subject` format
- Merging with unresolved review comments — use Resolve button first

## 8. When to Revisit This File

- **Day 23**: add Jenkins status check name to ruleset section 5
- Team grows past 4 → consider 2 required approvals
- Staging environment added → consider separate branch protection on `staging`
- Deploy frequency moves to 5+/day → consider trunk-based development
