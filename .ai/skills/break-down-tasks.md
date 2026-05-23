# Skill: Break Down Tasks

## Purpose
Convert approved product and design documents into small, reviewable implementation tasks.

## Steps
1. Identify the target product workspace under `products/<product-id>/`.
2. Read PRD and design docs inside the target product workspace.
3. Stop and ask the human if the related PRD or design is not approved.
4. Break work into small vertical slices.
5. Create task files under `products/<product-id>/tasks/backlog/`.
6. Each task must include objective, scope, non-goals, acceptance criteria, files likely involved, verification, and readiness gate status.
7. Run `.ai/evals/task-quality-checklist.md` before moving any task to `ready/`.

## Output
Create task files that are specific enough for AI implementation, but keep them out of `ready/` until readiness gates pass.
