---
name: git-workflow
description: Use when doing any Git work. REQUIRED for all Git work, including inspecting or changing state, creating branches or worktrees, committing, resolving conflicts, reviewing history, and preparing changes for integration.
---

# Git Workflow

Git is the record of intent; commits are reviewable save points. Repository
conventions win over the defaults below.

## Before Git Work

1. Read the repository's nearest instructions (`CLAUDE.md`, `AGENTS.md`,
   CONTRIBUTING).
2. Inspect worktree status, current branch, upstream, and relevant refs.
   Fetch only when remote state matters.
3. Preserve unrelated changes. Never switch branches in a dirty active
   worktree.
4. Get explicit authorization before committing, pushing, merging, rebasing,
   tagging, deleting branches, or changing remote state.

Never discard, reset, force-push, or rewrite history without explicit
authorization. When the safe next step is unclear, stop and report the state.

## Atomic Commits

One commit = one complete logical change (may span several files). Stage only
intended files and hunks; never sweep in unrelated changes. Keep behavior
changes, refactors, formatting, and dependency updates in separate commits.

```
Good:  refactor(auth): centralize refresh-token parsing
       fix(auth): reject expired refresh tokens
Bad:   fix: reject expired tokens, reformat auth files, and update dependencies
```

## Commit Messages

Follow the repository's convention. Otherwise:

```
<type>(<optional-scope>): <short imperative summary>

<optional body: why, impact, migration>
```

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. Subject says what
changed; body says why, only when it isn't obvious from the diff.

## Branches

Use the repository's naming convention, else `feature/…`, `fix/…`, `chore/…`,
`refactor/…`. One branch per coherent change.

## Worktrees

Use a separate worktree for parallel work or when switching branches would
disturb an active or dirty checkout. Prefer a runtime-managed worktree; else
use the repository's declared location or `.worktrees/<branch>`, after
confirming it is ignored:

```bash
git check-ignore -q .worktrees || echo "add .worktrees/ to .gitignore first"
git worktree add .worktrees/<branch> -b <branch> <base-ref>
```

Before removing a worktree or branch, confirm no uncommitted work and that
deletion is authorized.

## Pre-Commit Checks

Run the repository's required checks, then:

```bash
git status --short
git diff --cached --check
git diff --cached
```

Review the staged diff for secrets, `.env` files, keys, and accidental
generated output.

## Conflicts

Don't turn divergence into a merge, rebase, or rewrite without authorization.
When resolving an authorized conflict, preserve both sides deliberately, run
checks, and inspect the final diff. If the intended resolution is ambiguous,
ask.

## History

Check history before speculating about a regression:

```bash
git log --oneline -20
git log --grep=<term> --oneline
git diff <old>..<new> -- <path>
git blame <path>
```

Use `git bisect` only with a reliable good/bad revision and a repeatable test,
in a clean isolated worktree.

## Done When

- Git state and repository rules were inspected.
- The staged diff holds only the intended change.
- Required checks ran and results were reported.
- No destructive or remote action happened without authorization.
