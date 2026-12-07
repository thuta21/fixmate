---
name: grill-decisions
description: Use when the user explicitly asks to grill, interrogate, pressure-test, or stress-test a material idea, decision, or plan—including a rough idea—before its scope is confirmed.
---

# Grill Decisions

Pressure-test the decisions behind an idea or plan before they become costly
work. Use only on an explicit request to grill or stress-test; a rough idea is
enough. `requirements-alignment` still owns final approval. Needs a live
user; in non-interactive runs, report the open decision instead.

Not for source conflicts (blockers) or unclear goals (`interview-intent`).

## Process

1. **Set expectations:** "I'll pressure-test one decision at a time. Say 'use
   your recommendations for the rest' to speed up."
2. **Check factual premises** in code, Git, docs, or the web before
   questioning them. Conflicts go back to `requirements-alignment`.
3. **Map a private decision tree** of branches that could change the
   outcome: users, behavior and failure cases, data and permissions,
   dependencies, compatibility, delivery risk, success criteria, exclusions.
   Don't show it as a questionnaire.
4. **Ask the next decision** whose prerequisites are settled, using the
   Question Card in
   [conversation-cards.md](../requirements-alignment/conversation-cards.md),
   with a recommendation on every non-factual question.
5. **Settle it before advancing.** Resolve follow-ups and corrections, then
   return to the same decision.
6. **Defaults:** if asked, record `Defaulted: <decision> — <recommendation>`.
   Never default a conflict, an irreversible choice, or an outcome change.
7. **Stop** when the next three answers are predictable, and return the
   Handoff Card to `requirements-alignment`. Don't ask for approval here.

## Red Flags

- Treating "ship today" as permission to resolve a conflict
- Dumping the decision tree as a long questionnaire
- Starting a plan, code, or external change before final approval
