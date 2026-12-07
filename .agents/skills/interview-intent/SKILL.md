---
name: interview-intent
description: Use when requirements alignment has checked relevant evidence but a material request is still unclear—for example its intended outcome, users, reason, success criteria, constraint, or exclusion—before planning, implementation, or final scope confirmation.
---

# Interview Intent

Clarify what the user means — not design the solution. Start only when
`requirements-alignment` routes open intent here; hand back to it for final
approval. Needs a live user; in non-interactive runs, report the blocker.

Not for self-contained requests, mechanical edits, or source conflicts.

## Process

1. **Set expectations:** "I'll clarify one question at a time. Say 'use your
   recommendations for the rest' to speed up."
2. **Check sources first.** Look up anything the code, Git, or docs can
   answer. A conflict goes back to `requirements-alignment` as a blocker.
3. **State your read** in one sentence, then the open gap:
   `My read: … / Still open: …` (no confidence percentages).
4. **Ask one material question** using the Question Card in
   [conversation-cards.md](../requirements-alignment/conversation-cards.md) —
   the one most likely to change outcome, users, behavior, constraints, or
   success criteria.
5. **Probe buzzwords.** If the answer is a familiar solution or "best
   practice", ask what it should achieve.
6. **Revisit** earlier answers that a later answer changes.
7. **Defaults:** if the user asks for recommendations, record
   `Defaulted: <decision> — <recommendation>`. Never default a conflict, an
   irreversible choice, or something that changes the outcome.
8. **Stop** when you can predict the answers to the next three material
   questions.
9. **Recap** in plain English, invite corrections, then return the Handoff
   Card to `requirements-alignment`.

## Red Flags

- Asking for facts you haven't checked
- Treating a fact conflict as an intent question
- Starting a plan or code before final approval
- Continuing after the answers are predictable
