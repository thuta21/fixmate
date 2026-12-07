# ClickUp Ticket Template

Use Markdown in the description. Omit a section that has nothing real to say;
never fill one with filler.

## Title

Short, specific, starts with an action or the symptom:

- Good: `Fix duplicate rows in invoice export when filtering by month`
- Bad: `Export bug`, `Fix issue`, `Improvements`

## Description

```markdown
## Context
Why this matters and where it came from (user report, error log, related
task). One or two sentences.

## Problem
What happens today. Quote decisive values, IDs, and error messages exactly.

## Expected outcome
What should happen instead, from the user's point of view.

## Acceptance criteria
- [ ] Specific, checkable condition
- [ ] Specific, checkable condition
- [ ] Tests cover the change

## Technical notes
- Likely area: `path/to/file.ts:42`, `ServiceName.method`
- Related: <task links, PRs, commits>
- Confirmed: <facts verified in code or data>
- Inferred: <hypotheses not yet verified>

## Open questions
- Question that needs a decision, and who should answer it
```

## Bugs: add these after Problem

```markdown
## Steps to reproduce
1. …
2. …

## Actual vs expected
- **Actual:** …
- **Expected:** …

## Environment
Branch / version, browser or runtime, data conditions.
```

## Rules

- 3–5 acceptance criteria. More means the task should be split.
- For investigation tasks, the criterion can be "root cause identified and
  recorded on the task".
- If a value or business rule is unconfirmed, make confirming it the first
  acceptance criterion instead of stating it as fact.
- Don't paste whole logs or emails. Quote the decisive lines; attach the
  rest when it helps.
- Don't repeat the same point across sections.
