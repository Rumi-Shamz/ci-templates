---
type: runbook
title: Adopt a starter (draft)
updated: 2026-12-09
---

# Adopt a starter (draft)

Use when a repo has no `.github/workflows/` yet, or moves to these templates.

1. Pick the branch model ([README, "Branch model"](../../README.md#branch-model)): deployed → `staging` + `main` and
   `starters/deployed/ci.yml`; library, tool or config → `main` only.
2. Pick the starter by project type ([README table](../../README.md#project-type--starter--what-it-checks)).
3. Copy it to `.github/workflows/ci.yml`. For several types, put each starter's job under one `jobs:` block.
4. Set `push.branches` to the repo's default branch (the deployed starter already lists `staging` and `main`).
   Keep the pinned `uses:` SHA and its `# v1` comment.
5. Every repo: also copy `starters/docs/docs.yml` to `.github/workflows/docs.yml`.
6. Run the same checks locally (lint, test, build, `python3 -I scripts/docs-check.py <repo>`).
7. Open a PR (into `staging` if the repo has it). Deploy secrets and environments are set by a person.

**Check:** the PR shows the starter's jobs green.
**Rollback:** delete the added workflow file in a follow-up PR.
