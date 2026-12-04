# ADR 0079 — Git workflow: GitHub carries only `develop` and `main`

- **Status**: accepted
- **Date**: 2026-12-02
- **Replaces**: the "branches and one Pull Request for each work item" part of ADR 0020. The
  Conventional Commits of 0020 stay in force. Complements 0073 (local validation before a PR).

## Context

The original workflow pushed one `feature/*` branch for each work item, opened a PR to `develop`,
merged it, then opened a second `develop` → `main` PR. On a free GitHub account, each branch push, each
PR, and each merge into `develop` starts the CI again. A simple work item cost two PRs and three to
four CI runs, on three repositories (`claude-config` and its two mirrors). The minute quota ran out
(incident of 2026-11-26).

## Decision

1. **GitHub carries only `develop` and `main`.** Work branches (`feature/*`, `bugfix/*`, `hotfix/*`)
   stay local and optional.
2. **Work is integrated locally into `develop`.** Push `develop` afterwards, from `develop`, after a
   green `pr-gate.sh` on the current commit.
3. **One PR for each batch: `develop` → `main`.** Open it only if the checks are green locally on
   `develop`. Merge it when the CI is green. `main` never receives a direct push.
4. **The `pre-tool-use.sh` hook enforces this.** It refuses the push of any branch other than
   `develop`, the push of `develop` from another branch, the opening of a PR from a branch other than
   `develop`, and the push of `main`. No environment variable opens these gates, except `GIT_ALLOW_PROTECTED_PUSH=1` (history maintenance), which lifts only the refusal to push `main` and the refusal of force-push. The `pr-gate` stamp has no exemption.
5. After the merge, `develop` catches up with `main` with a local fast-forward
   (`git merge --ff-only origin/main`).
6. Outside contributors keep the fork → PR to `develop` workflow. They have no write access to the
   repository.

## Consequences

- One CI run for each batch instead of three to four for each work item. The check of the `develop`
  push covers the PR to `main` (same head SHA).
- `develop` is no longer protected by a PR. The guarantee comes from `pr-gate.sh` (green local checks
  on the pushed commit) and from the CI of the push. A regression pushed to `develop` is fixed with a
  new commit, before the PR to `main`.
- Parallel work by several agents uses local worktrees. Integration into `develop` is sequential.
- A work branch left on GitHub is deleted with `git push origin --delete` (exempt from the gate).
