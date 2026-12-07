# Conversation Cards

Shared by `requirements-alignment`, `interview-intent`, and `grill-decisions`.
Keep wording plain and easy to scan. Omit any bullet that isn't material.

## Question Card

Ask one question at a time unless the user asks for a batch.

**Question 3 — Retry behavior**

When the payment API times out, should the job retry automatically?

- **Example:** A timeout at checkout currently fails the order.
- **My read:** You want fewer failed orders without double charges.
- **Recommendation:** Retry twice with an idempotency key.
- **Why:** Recovers transient failures without duplicate payments.

Factual questions skip Recommendation and Why. Keep the decision open until
the user answers definitively; resolve follow-ups and come back to it before
moving on.

## Scope Card

Only `requirements-alignment` asks for final approval.

**Scope check — <topic>**

**What I'll build:** <one sentence>

- **Material decisions:**
- **Defaults:** (label each as a default)
- **Evidence and conflicts:**
- **Guardrails:**
- **Done when:**
- **Not included:**

Please confirm this scope, or tell me what to change.

"Sounds good", silence, or a topic change is not confirmation.

## Handoff Card

`interview-intent` and `grill-decisions` return this to
`requirements-alignment`. It is not an approval request.

**Handoff — <topic>**

- **Outcome:**
- **Confirmed decisions:**
- **Defaulted:** `<decision> — <recommendation>`
- **Evidence and conflicts:**
- **Guardrails:**
- **Not included:**
