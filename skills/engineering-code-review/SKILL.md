---
name: engineering-code-review
description: Require independent subagent review using ce-code-review after any implementation that changes code, including small changes. Evaluate findings and repeat review after fixes until no substantiated serious issues remain.
---

# Independent code review

Apply after any implementation that changes code, including small changes. Use the installed `ce-code-review` skill and read its `SKILL.md` in full. Assign the review to a subagent separate from the main agent that made the changes.

## Give the reviewer evidence

Give the reviewer the user's original request. Quote it directly or link to a readable source containing it. Include subsequent agreed clarifications, applicable approved requirements, and the decisions the user delegated. Supply the implementation plan or summary separately, along with acceptance scenarios, the exact files or diff, applicable project rules, and verification results, including failures and unrun checks. Require the reviewer to inspect the actual changes and support findings with file references and concrete consequences.

Check that the diff delivers the agreed behavior. For each additional change in what users or callers can do or observe, ask “Which agreed user requirement or governing project rule would go unmet without this behavior?” Account for choices the user delegated and technical work needed to deliver and verify the request. Report any unsupported addition with its location, its observable effect, and the source that establishes the agreed scope.

Stay within the authorized review scope. Committing, pushing, publishing, or changing unrelated files requires separate authorization. If the skill or a separate reviewer is unavailable, report the blocker and remaining review requirement; do not declare the affected implementation complete.

## Resolve and re-review

The main agent evaluates each finding against requirements and evidence. In autonomous mode, it decides which findings to accept or reject within the authorized scope. Apply accepted fixes and rerun relevant checks. Record the rationale for disputed decisions and reopen rejected findings only when new evidence warrants it. If a fix requires changing a user-approved requirement or design decision, return that decision to the user.

A confirmed expansion of product scope blocks completion even when `ce-code-review` labels it advisory (P3). Remove the addition introduced by this task and continue the agreed work. Keeping it requires separate, explicit user approval. Give the independent reviewer the corrected diff or the new approval and its scope for verification.

Before declaring the code change complete, run the project's full test suite on the final changed state, including review fixes. A component's full suite is sufficient only when the project has an established verification boundary for that independent component and the change stays within it. Reuse a completed full run only if it covers that final state. If the required run cannot be completed, report the reason, checks actually run and their results, and the remaining verification gap. Passing selected tests does not establish that the full suite passed; do not declare verification complete while required checks remain unrun or failing.

After addressing findings, submit the updated changes to a separate subagent using `ce-code-review` again. A reviewer may be reused, but it must remain separate from the implementing main agent and inspect the current changes. Repeat corrections, relevant verification, and independent review until no substantiated serious findings remain, including behavioral bugs, regressions, requirements violations, and security issues. Minor recommendations do not block completion.

If repeated reviews make no meaningful progress, or resolving a serious issue requires additional authorization or a user decision, report the blocker and unresolved serious findings. Do not repeat unchanged review cycles or declare the task complete.

## Report the outcome

State the review scope, checks actually performed and their results, resolved serious findings, any remaining minor recommendations, and material limitations. Finish only when the required checks are complete and no substantiated serious findings remain.
