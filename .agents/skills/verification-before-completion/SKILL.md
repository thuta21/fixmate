---
name: verification-before-completion
description: Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always
---

# Verification Before Completion

**Evidence before claims, always.** If you haven't run the verification
command in this message, you can't claim it passes.

## The Gate

Before any status claim or expression of satisfaction:

1. **Identify** the command that proves the claim.
2. **Run** it fully and fresh.
3. **Read** the full output, exit code, and failure count.
4. **Verify** the output confirms the claim. If not, state the actual status
   with evidence.
5. Only then make the claim, with the evidence.

## What Counts as Proof

| Claim | Requires | Not enough |
| --- | --- | --- |
| Tests pass | Test output: 0 failures | Earlier run, "should pass" |
| Lint clean | Linter output: 0 errors | Partial check |
| Build succeeds | Build exit 0 | Lint passing |
| Bug fixed | Original symptom now passes | Code changed |
| Regression test works | Red-green verified: revert fix → fails, restore → passes | Passes once |
| Agent finished | Diff shows the changes | Agent said "success" |
| Requirements met | Line-by-line checklist against the request | Tests passing |

## Red Flags — Stop

- "Should", "probably", "seems to"
- "Done!", "Perfect!" before verifying
- Committing, pushing, or opening a PR without verification
- Trusting a subagent's success report
- Partial verification, or "just this once"

## When It Applies

Before any completion claim, commit, PR, moving to the next task, or reporting
delegated work — including paraphrases and implied success.
