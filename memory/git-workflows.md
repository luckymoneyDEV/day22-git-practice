---
# memory/git-workflows.md
# Decision date: 2026-05-18 | Last updated: 2026-05-18
---

## 1. Our Group + Project

- **Group:** luckymoneyDEV
- **Partners:** KienMono2023 (luckyboyuit06@gmail.com) + tuan_nd
- **Practice repo:** https://github.com/luckymoneyDEV/day22-git-practice
- **Group repo:** https://github.com/luckymoneyDEV/proops2026-eshop
- **Decision date:** 2026-05-18

## 2. The 3 Decisions

- **Branch model:** GitHub Flow (main + feature/* via PR)
  - Reason: 2-person team, 1 environment, deploy on-demand
- **Code review gate:** 1 required approval, dismiss stale, no bypass
  - Reason: 2 people = 1 approval sufficient; bypass list empty
- **Merge strategy:** Squash merge — 1 commit per PR, linear history
  - Reason: training PRs have wip commits; squash keeps main readable

## 3. Branch Naming Convention

- feature/[author-name]/short-description
- fix/[author-name]/short-description
- docs/[author-name]/short-description
- ci/[author-name]/short-description

## 4. Conventional Commits — Scope Vocabulary

Types: feat fix chore docs refactor test ci perf build style

Scopes:
- api-gateway — API gateway service
- identity-service — Auth/JWT service
- product-service — Product catalog service
- inventory-service — Stock/reservation service
- order-service — Order management service
- infra — Terraform/Docker/K8s changes
- docs — Documentation, README
- ci — CI/CD pipeline files

## 5. Branch Protection Rules (main)

Configured via GitHub Ruleset (Active):

- Bypass list: empty (no one can bypass, including owner)
- Target branch: main
- Require a pull request before merging
  - Required approvals: 1
  - Dismiss stale approvals when new commits are pushed
  - Require conversation resolution before merging
- Block force pushes
- Allowed merge methods: Squash only

Evidence — direct push rejected:
  remote: error: GH013: Repository rule violations found for refs/heads/main.
  remote: - Changes must be made through a pull request.
  ! [remote rejected] main -> main (push declined due to repository rule violations)

## 6. PR Template

Located at .github/pull_request_template.md — What / Why / How to test / Risk

## 7. Anti-Patterns We Agreed to Avoid

- Force-push to main
- Self-approving own PRs
- PRs over 500 lines — split into smaller PRs
- Direct push to main — blocked by ruleset
- wip as PR title — use Conventional Commit format

## 8. When to Revisit

- Day 23: add Jenkins status check name to ruleset
- Team grows past 4 → consider 2 required approvals
- Staging env added → consider release branch protection
