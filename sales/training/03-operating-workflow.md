# 03. Operating Workflow

## Purpose
This workflow keeps AI execution aligned with human product judgment.

## 1. Initial Idea
Human input:
- Raw idea.
- Target user guess.
- Pain point guess.
- Constraints.

AI delegation:
- Clarify the idea.
- Extract assumptions.
- Identify missing decisions.
- Organize notes into the inbox.

Output:
- `docs/00-inbox/` or `products/<product-id>/docs/00-inbox/`.

## 2. Problem Framing
Human input:
- Which problem is real.
- Who has the problem.
- Why it matters.
- What is out of scope.

AI delegation:
- Draft problem statement.
- Identify current workaround.
- Propose success metric.
- List open questions.

Output:
- `products/<product-id>/docs/02-product/problem-framing.md`.

## 3. Research
Human input:
- Research questions.
- Required confidence level.
- Source quality expectations.

AI delegation:
- Collect sources.
- Summarize findings.
- Compare alternatives.
- Extract risks and unknowns.

Output:
- `products/<product-id>/docs/01-research/`.

## 4. PRD
Human input:
- Final behavior decisions.
- Target user.
- Scope and non-goals.
- Success metric.

AI delegation:
- Draft PRD.
- Write user stories.
- Define acceptance criteria.
- Separate blocking and non-blocking open questions.

Output:
- Approved PRD under `products/<product-id>/docs/02-product/prd/`.

Gate:
- Do not start solution design until the PRD is approved or an exception is documented.

## 5. Solution Design
Human input:
- Architecture trade-off decisions.
- Risk tolerance.
- Technical constraints.

AI delegation:
- Draft architecture.
- Define data flow.
- Propose API or module boundaries.
- List alternatives and risks.

Output:
- Approved design under `products/<product-id>/docs/03-design/`.

Gate:
- Do not create implementation-ready tasks until the design is approved or an exception is documented.

## 6. Task Breakdown
Human input:
- Priority.
- Release slice.
- Scope boundaries.

AI delegation:
- Split work into vertical slices.
- Write task files.
- Add acceptance criteria.
- Add verification steps.

Output:
- Tasks under `products/<product-id>/tasks/backlog/`.
- Ready tasks under `products/<product-id>/tasks/ready/`.

Gate:
- Only move a task to `ready/` when readiness gates pass.

## 7. Implementation
Human input:
- Clarification when behavior is ambiguous.
- Approval for scope changes.

AI delegation:
- Read task, PRD, design, and existing code.
- Implement the smallest complete change.
- Add or update tests.
- Update docs when behavior changes.

Output:
- Code changes.
- Test updates.
- Docs updates when needed.

## 8. Review
Human input:
- Accept or request changes.
- Decide whether to cut scope.

AI delegation:
- Review diff against task, PRD, and design.
- Identify missing tests.
- Surface risks.

Output:
- Task moved to `review/` or back to `in-progress/`.

## 9. Test
Human input:
- Critical flows.
- Quality bar.
- Manual checks that matter.

AI delegation:
- Run checks.
- Inspect failures.
- Write missing tests.
- Summarize verification.

Output:
- Test evidence and known risks.

## 10. Release
Human input:
- Release timing.
- Rollback threshold.
- Final approval.

AI delegation:
- Prepare release notes.
- Complete deployment checklist.
- Document rollback plan.
- Verify post-release checks.

Output:
- `products/<product-id>/docs/07-release/`.

## 11. Feedback
Human input:
- Real user feedback.
- Priority judgment.
- Continue, change, pause, or discard.

AI delegation:
- Cluster feedback.
- Update backlog.
- Summarize lessons.
- Update memory when useful.

Output:
- New inbox notes, backlog items, and lessons learned.
