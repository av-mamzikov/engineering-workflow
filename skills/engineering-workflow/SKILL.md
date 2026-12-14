---
name: engineering-workflow
description: Run an engineering task end to end in interactive or autonomous mode, with local commits for verified plan tasks. For OpenSpec, coordinate the planning commit, implementation, verification, sync, archive, and final commit.
---

# Engineering workflow

Apply the user's engineering conventions while using existing specialist skills. Read each applicable installed skill's `SKILL.md` in full before applying it. Discover dependencies by skill name in the current environment; do not rely on machine-specific paths or modify installed third-party skills.

## Check project dependencies when needed

Use `engineering-setup` before the first OpenSpec or Graphify operation in the target project, and recheck if the project or dependency state changes. Check only what the operation needs. Reuse the result for the rest of the task while it remains valid.

The set installer checks the Compound Engineering plugin, including user-level availability. If it later becomes unavailable, route the dependency problem through `engineering-setup`. Do not initialize OpenSpec merely because the skill set is installed or invoked.

## Select the necessary work

Use only relevant stages and reuse agreed plans:

| Task | Installed skill |
| --- | --- |
| Create initial requirements or change existing requirements | `engineering-requirements`, with `ce-brainstorm` for exploration |
| Design an OpenSpec change through a reviewed implementation plan | `engineering-change-planning` |
| Plan work in other projects | Use `ce-plan`. Before selecting an approach, trace the closest existing behavior through its implementation, callers, and relevant tests. In the plan, cite what can be reused or extended. If proposing a new mechanism, explain the concrete gap or where you searched if no candidate surfaced. Follow existing patterns and plan the simplest change that delivers and verifies the required behavior within project constraints. |
| Review a proposal, specifications, design, or implementation plan | `engineering-spec-review`, using `ce-doc-review` |
| Implement agreed work | `ce-work` |
| Investigate a bug | `ce-debug` |
| Review any implementation that changes code | `engineering-code-review`, using `ce-code-review` |
| Relevant browser checks | `ce-test-browser` |

For “проработай требования”, use `engineering-requirements` and stop with reviewed requirements and their approval status. For “спроектируй изменение”, use `engineering-change-planning` and stop with its reviewed plan. For an end-to-end OpenSpec task, follow the full cycle below. In projects without OpenSpec, use the project's existing requirements and plan, implementation, and review procedures. OpenSpec adoption requires an explicit request.

The companion skills are part of this set and must also be installed. If a required dependency is missing, identify it and report which work is affected. Continue independent authorized work, but do not silently substitute a self-review for required independent review or declare affected work complete.

Use the same review process for proposals, requirements, designs, plans, and code. An independent reviewer reports findings with evidence. The main agent evaluates them, applies substantiated fixes, and submits the revised work for independent re-review. In autonomous mode, the main agent accepts or rejects findings within the approved scope and records the reason for disputed decisions. Follow `engineering-spec-review` for documents and `engineering-code-review` for every code change, including small fixes.

## Choose the operating mode

Use interactive mode unless the user requests autonomous work. Carry the requested endpoint, decision owner, explicit constraints, and permissions into specialist handoffs.

- **Interactive.** Ask the user about material alternatives during planning. Present the reviewed requirements and design for their approval at their respective stages. Reuse explicit decisions that already cover the current version. If the user reserved the closure decision, present verification results and wait for their decision before sync and archive.
- **Autonomous.** A request such as “реализуй задачу автономно” delegates in-scope requirements and design decisions to the coordinator for the full cycle. Make those decisions from the brief, project rules, and independent reviews, and record the decision and its rationale under the coordinator's name. Refer changes to explicit user conditions, choices outside the delegated scope, and approvals reserved for a human back to the user. Continue independent work while a required decision is pending.

A request to implement a plan in either mode includes local commits for verified tasks. A full OpenSpec cycle also includes the planning commit, sync, archive, and final commit. Honor any narrower endpoint or Git restriction. If the user rules out commits, skip the corresponding commit and SHA reporting steps and use the pre-implementation state as the baseline for code review. Requirements-only and planning-only requests end at their handoff unless the user also asks to commit. Pushes, PRs, and publication require their own authorization.

## Keep implementation within the agreed scope

Before exploring or building additional product behavior, ask yourself “Which agreed user requirement or governing project rule would go unmet without this behavior?” Use the user's original request, agreed clarifications, and the decisions they delegated. If the agreed task can be completed without the addition and the user has not authorized it, leave it out and continue the task. Choose the technical steps needed to deliver and verify the agreed outcome autonomously within the project's rules and the user's permissions.

Pass the original request or a readable link, agreed clarifications, delegated decisions, and this scope check to anyone implementing the work, including a worker invoked through `ce-work`.

After completing each plan task, run its relevant checks. Once they pass, mark the task complete in the plan and make a local commit with its changes, tests, and completion mark. Closely related items that deliver one verifiable result may share a commit, such as a behavior change and its tests. In that case, verify the whole group before marking its items complete and committing them together.

## Full OpenSpec cycle

1. **Design the change.** Hand the scope and mode to `engineering-change-planning`. Use its reviewed, validated change as the input to implementation. Reuse current review and approval evidence for an existing change.
2. **Commit the reviewed change.** Before implementation, make a local commit containing the active change's planning artifacts and associated review evidence. Inspect the commit and retain its SHA. If the exact reviewed change is already committed on the current branch, reuse that commit. When this commit is part of the requested cycle, its failure blocks implementation.
3. **Implement the plan.** Follow the project's OpenSpec apply skill (typically `openspec-apply-change`) in the selected checkout. Use the reviewed tasks and planning commit as inputs. Apply `ce-work`'s implementation and local verification procedures, using each task or closely related group as the unit of work. Include the corresponding `tasks.md` updates in each task commit. The coordinator owns verification, commits, and closure.
4. **Verify and correct.** Check acceptance scenarios, run the verification below, and obtain independent code review of the cumulative implementation diff against the planning commit.

   Before sync and archive, the coordinator rereads the original request alongside the approved requirements, clarifications, and authorized decisions. Check whether the final result solves the agreed problem as a whole. For each original outcome and constraint, identify the evidence that the final behavior meets it as agreed or the decision that explicitly excluded it. An omission from an approved spec alone cannot justify an exclusion. Reuse current verification results and check any gaps. Include the conclusion and any discrepancies in the existing verification report.

   Keep closure pending while any requirement is unmet, unverified, or in dispute. Return implementation defects to step 3, commit verified corrections, and obtain independent re-review. If the requirements or design need revision, return to the affected planning stage and revalidate dependent tasks before continuing. Preserve the original planning commit and include the reviewed revisions in the final archived change. Advance only after required checks pass on the final implementation and no substantiated serious findings remain.
5. **Sync and archive.** Confirm that required artifacts and tasks are complete and the project permits closure. Show the delta summary. Use the project's sync and archive procedure for the exact change, verifying applicable deltas in the main specs and the change in its archive. For `openspec-archive-change`, a full-cycle request supplies **Sync now** when deltas need merging or **Archive now** when already synced, subject to any closure decision the user reserved. With no deltas, proceed directly to archive. A failed sync or archive blocks the final commit.
6. **Commit closure.** After verifying the archive, commit the synced specs, the move from the active change directory to the archive, and any final verification records. Check that the commits account for all task-owned changes. Report the planning and final commit SHAs, archived change path, and verification results.

For every commit, inspect the index and working tree. Include only changes belonging to that commit, including additions and removals, and preserve unrelated staged and unstaged work. On resumption, compare Git history with the task list, working tree, and active or archived change. Continue from the first unfinished step with evidence that still matches the current state. If the final commit failed after a successful archive, verify the archive and retry that commit directly.

## Verify changes before completion

During implementation and after fixes, run tests for the affected behavior and check the applicable acceptance scenarios. Before declaring a code change complete, the main agent must run both automated and manual checks on the final changed state. This applies in every execution mode, including when a specialist skill returns the work.

Run the project's full automated test suite. Use the full automated suite of an independent component only when the project has an established verification boundary for that component and the change stays within it.

1. **Identify related features.** Trace the change through its callers, shared components or data, and the workflows that depend on them. List each feature whose behavior could change and the expected outcome to check for regressions.
2. **Run the full manual acceptance suite.** Execute every case in the project's manual test suite and the agreed acceptance checklist through the running system's normal entry points. Add cases for changed behavior and the related features identified above wherever the checklist has gaps. If the project has no manual suite, derive the cases from the acceptance scenarios and the affected workflows. Verify the observable result of each case.
3. **Include covered workflows in the manual run.** For every changed or related workflow covered by automated tests, perform at least a live smoke check of its main action and observable outcome. A case from the full manual run can satisfy this check. For behavior missing automated coverage, exercise the applicable acceptance scenarios, including relevant boundary and failure cases. When using `ce-test-browser`, include these interactions even when its default coverage rules would skip them.

Report the automated suite result, the related features checked, and the observed result of each manual case, including smoke checks. Keep acceptance open while any required check fails or remains unrun. Identify each failure or blocker and the verification still outstanding.

For documentation-only changes, run the applicable documentation checks. Report actual results and material limitations.

## OpenSpec projects

Also use available OpenSpec skills. After the project readiness check through `engineering-setup`, first read `openspec/README.md`, relevant specifications, and current change documents when present. Follow the project's documented change workflow, approved requirements, and acceptance scenarios. Distinguish proposals from agreed decisions.

Use OpenSpec for the project's specification and change structure, and Compound Engineering for the relevant work procedures. Pass the governing requirements, current change documents, and agreed plans into each selected CE stage. CE brainstorming and planning must respect the project's approval state; they do not turn a proposal into an approved requirement.

When working within an existing OpenSpec change, keep plans and verification evidence in that change structure. Avoid duplicate specifications and plans. Missing project guidance or unresolved approval status must be reported when it prevents correct work; do not invent approvals or exceptions.

If a CE skill's default artifact location would create a parallel plan or specification, use the project's existing change structure for the authorized work. If the project workflow and a required skill cannot be reconciled within that scope, report the conflict instead of silently bypassing either requirement. Do not initialize OpenSpec merely to run this set; in projects without OpenSpec, use the existing project requirements and plans with the same verification and review rules.

## Delegate with clear boundaries

Delegate other tasks according to complexity only when the work can be clearly separated and its result independently verified. Useful scopes include requirements and plan review, code relationships and existing components with file references, acceptance scenarios and edge cases, distinct debugging hypotheses, and independent implementation with no concurrent edits to the same files.

Give each subagent a specific scope, relevant context, constraints, and expected deliverables. The main agent evaluates results, integrates changes, and verifies the final outcome. Required code reviews and document re-reviews must use a separate subagent as their companion skills specify.

Continue autonomously within authorized scope. These workflows do not expand authorization for commits, pushes, publishing, or other external actions. If a dependency skill includes a shipping stage, perform it only when already authorized by the user.
