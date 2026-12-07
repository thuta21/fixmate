---
name: code-simplification
description: Simplifies code for clarity. Use when refactoring code for clarity without changing behavior. Use when code works but is harder to read, maintain, or extend than it should be. Use when reviewing code that has accumulated unnecessary complexity.
---

# Code Simplification

Adapted from Addy Osmani's agent skills (MIT, see `LICENSE`).

Reduce complexity while preserving exact behavior. The goal is faster
comprehension, not fewer lines.

**Don't use when:** the code is already clear, you don't yet understand it,
the simpler version would be measurably slower on a hot path, or the module is
about to be rewritten.

## Principles

1. **Preserve behavior exactly** — same outputs, errors, side effects, and
   ordering. Existing tests pass unmodified. Unsure? Don't change it.
2. **Follow project conventions** — match neighboring code's naming, imports,
   error handling, and style. Imposed preferences are churn.
3. **Clarity over cleverness** — replace nested ternaries and dense reduces
   with plain control flow or named steps.
4. **Don't over-simplify** — keep helpers that name a concept; don't merge
   unrelated logic; don't optimize for line count.
5. **Scope to what changed** — no drive-by refactors unless asked.

## Process

### 1. Understand first (Chesterton's Fence)

Know the code's responsibility, callers, edge cases, tests, and history
(`git blame`) before removing or restructuring it.

### 2. Look for concrete signals

| Signal | Simplification |
| --- | --- |
| Nesting 3+ levels | Guard clauses / early returns |
| Long function with several jobs | Split into named functions |
| Nested ternaries | if/else, switch, or lookup map |
| Boolean flag params `f(true, false)` | Options object or separate functions |
| Same condition repeated | Named predicate |
| Vague or abbreviated names | Descriptive domain names |
| Comments restating the code | Delete (keep "why" comments) |
| Duplicated logic | Extract a shared function |
| Dead code, unused vars, commented-out blocks | Remove after confirming |
| Wrapper or pattern adding no value | Inline / use the direct approach |

### 3. Apply incrementally

One simplification at a time; run tests after each. Revert if tests fail.
Keep refactors separate from feature or bug-fix changes. For very large
mechanical edits, use a scripted transform rather than hand edits.

### 4. Compare before and after

Is it genuinely easier to understand, consistent with the codebase, and a
clean reviewable diff? If not, revert.

## Red Flags

- Tests had to change to pass (behavior changed)
- "Simplified" code that is harder to follow
- Removing error handling to look cleaner
- Simplifying code you don't understand
- Refactoring outside the task's scope

## Done When

- [ ] Existing tests pass unmodified; build and lint clean
- [ ] Each change is small and reviewable; no unrelated edits
- [ ] Project conventions followed; no error handling weakened
- [ ] No leftover dead code or unused imports
