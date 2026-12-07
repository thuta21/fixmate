---
name: requirements-alignment
description: Use when a material interactive request could lead to the wrong outcome because intent, scope, evidence, or source conflicts are unresolved. Apply before planning, implementation, file changes, or an external mutation when those gaps could change the result.
---

# Requirements Alignment

The front door for material work: check the evidence, surface assumptions,
and get explicit agreement only when a real decision is still open.

**Material** means it could affect users, data or permissions, money, an
external system, compatibility, effort, or the intended outcome.

## Fast Path (skip this skill)

- The request is clear and self-contained.
- It's a question, investigation, or review.
- It's a mechanical edit (rename, format, move).
- The request plus the sources already settle outcome, scope, and
  constraints.

"Do it fast" doesn't settle a source conflict. Raise it as a blocker.

Needs a live user. In CI, scheduled, or autonomous runs, report the gap as a
blocker instead of asking or guessing.

## Process

1. **Check evidence first.** Look at the narrowest relevant code, Git
   history, docs, or web source that could settle the open point. Don't ask
   the user for facts you can look up.
2. **Pick exactly one outcome and state it:**
   - **Fast path** — request and sources agree. Proceed.
   - **Open intent** — facts are clear but the user's goal or constraint
     isn't. Load `interview-intent` before asking anything.
   - **Blocker** — sources conflict, or one source forces a material
     assumption. Show it and ask the user to decide, defer, or stop.
3. **Route.** An explicit request to grill or pressure-test → `grill-decisions`.
   Unclear intent → `interview-intent`. Conflicts stay here as blockers.
4. **Close the decision** with the Scope Card (see
   [conversation-cards.md](conversation-cards.md)). Get explicit
   confirmation before delivery.
5. **Deliver** — plan or implement the approved scope.

## Red Flags

- "The newest doc must be right." Recency doesn't resolve a conflict.
- "Probably fine." One source isn't enough for a material assumption.
- "I'll start planning while we decide." No plan, code, external change, or
  artifact before approval when a material decision is open.
- Asking questions the code or docs already answer.

## Done When

- Sources were checked before asking for facts.
- Conflicts and assumptions are visible; open conflicts block delivery.
- One routing outcome was stated before any question or delivery.
- If a decision was open, the user explicitly confirmed the Scope Card.
