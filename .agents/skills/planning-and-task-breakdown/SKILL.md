---
name: planning-and-task-breakdown
description: Use when you have a spec or clear requirements and need to break work into implementable tasks. Use when a task feels too large to start, when you need to estimate scope, or when parallel work is possible.
---

# Planning and Task Breakdown

Break work into small, verifiable tasks with explicit acceptance criteria.
Each task should be implementable, testable, and verifiable in one focused
session.

**Skip for:** single-file changes with obvious scope, or a spec that already
has well-defined tasks.

## Process

### 1. Plan read-only

Read the request and the relevant code. Note existing patterns, dependencies
between components, risks, and unknowns. Don't write code while planning.

### 2. Map dependencies

Build foundations first: schema → models/types → API → client → UI.

### 3. Slice vertically

Prefer one complete feature path per task over layer-by-layer work.

```
Bad:  1. All DB schema  2. All API endpoints  3. All UI
Good: 1. User can register (schema + API + UI)
      2. User can log in   (schema + API + UI)
```

### 4. Write each task

```markdown
## Task N: <short title>
**Goal:** one sentence.
**Acceptance criteria:**
- [ ] <specific, testable condition>
**Verification:** focused test command, build, manual check
**Depends on:** <task numbers or None>
**Files likely touched:** <paths>
**Size:** XS (1 file) | S (1-2) | M (3-5) | L (5+, split it)
```

### 5. Order and checkpoint

- Dependencies first; each task leaves the system working.
- Risky tasks early (fail fast).
- Add a checkpoint every 2-3 tasks: tests pass, build clean, core flow works,
  human review before continuing.

## When to Split a Task

- Size L or larger, or more than one focused session
- Needs more than 3 acceptance criteria
- Touches independent subsystems (e.g. auth and billing)
- The title contains "and"

## Plan Document

Save plans under `plans/` in FixMate (keep it out of Git unless asked):

```markdown
# Plan: <name>
## Overview
## Decisions (with rationale)
## Tasks (phased, with checkpoints)
## Risks and Mitigations
## Open Questions
```

## Parallel Work

- **Parallel:** independent slices, tests for finished features, docs.
- **Sequential:** migrations, shared state changes, dependency chains.
- **Coordinate:** slices sharing an API contract — define the contract first.

## Definition of Done

A task is ready when its outcome, acceptance criteria, dependencies, files,
and verification are explicit. It is done when the criteria and verification
pass, required review passed, and it leaves no open risk for a dependent
task.

## Red Flags

- Coding without a written task list
- "Implement the feature" with no acceptance criteria
- No verification steps or checkpoints
- Ignoring dependency order

## Before Implementing

- [ ] Every task has acceptance criteria and a verification step
- [ ] Dependencies are ordered
- [ ] No task touches more than ~5 files
- [ ] The user reviewed and approved the plan
