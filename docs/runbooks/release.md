---
type: runbook
title: Release and bump pins (draft)
updated: 2026-12-09
---

# Release and bump pins (draft)

## Versions
- `v1.x.y` tags are immutable releases cut from `main`.
- `v1` moves forward with compatible changes; a breaking change gets `v2`.
- Starters reference a full SHA with a `# v1` comment, never the tag itself.

## Release (maintainer)
1. Merge the change into `main` through a PR, with `lint-workflows.yml` green.
2. Tag the merge commit with the next `v1.x.y`. Moving `v1` is a maintainer step; agents don't move tags.
3. If a starter should pin the new release, update its `uses:` SHAs in a PR.

## Move a caller repo to newer templates
```bash
gh api repos/<owner>/ci-templates/commits/v1 --jq .sha   # SHA the v1 tag points at
```
Replace the SHA in the caller's workflow (keep the `# v1` comment) in a PR. Dependabot's `github-actions`
ecosystem can also bump these pins.

**Check:** the caller's CI runs green on the PR.
**Rollback:** revert the SHA bump.
