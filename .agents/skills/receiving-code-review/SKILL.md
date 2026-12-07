---
name: receiving-code-review
description: Use when a human, reviewer, agent, or GitHub comment proposes a code change and the agent must decide whether to implement it, seek clarification, or provide evidence-based pushback.
---

# Receiving Code Review

Treat feedback as a technical claim to evaluate, not an order to apply
blindly. Pick the right disposition for each item.

Keep the exact request and its scope. A direct user instruction is authority
for its stated scope; ask when the outcome or scope is materially unclear.
For GitHub threads, use `gh` to read thread state.

## Evaluate Each Item

Before changing code, check:

1. What problem does the feedback claim (behavior, invariant, maintenance)?
2. Do the current code, tests, history, and config support that claim — or
   explain the existing design?
3. Does the suggested fix preserve supported behavior and fit repository
   conventions?
4. Is any extra abstraction, option, or compatibility path actually needed by
   a current caller? Check real usage.

## Choose a Disposition

- **Implement** — the issue is real and the fix fits.
- **Clarify** — the request or expected behavior is unclear. Don't guess.
- **Push back** — evidence shows it would break behavior, duplicate a rule,
  add unneeded scope, or solve the wrong problem. Give the evidence and a
  narrower alternative.
- **Non-blocking** — maybe worthwhile, not required now. Note it; don't
  expand the change.

An unclear item doesn't block independent clear items, unless they share
behavior or a design decision.

## Implement and Respond

Keep each change traceable to its feedback item; no unrelated cleanup. Verify
before saying an item is addressed. Reply factually: what changed, or the
evidence for a different disposition, or the question.

Posting replies, resolving threads, or submitting reviews on GitHub needs the
user's explicit authorization.
