# Workflow: Task to Implementation

1. Identify the target product workspace under `products/<product-id>/`, or use root `tasks/` only for portfolio/platform work.
2. Select one task from the target `tasks/ready/`.
3. Move it to the target `tasks/in-progress/`.
4. Read `AGENTS.md`, related docs, and the existing code.
5. Confirm scope, non-goals, acceptance criteria, verification steps, and readiness gates.
6. Stop and ask the human if the related PRD or design is not approved and no documented exception exists.
7. Implement the smallest complete change.
8. Add or update tests when behavior changes.
9. Run relevant checks.
10. Update docs if behavior changed.
11. Move the task to the target `tasks/review/` with notes about changes, verification, and risks.
12. After human approval, move it to the target `tasks/done/`.
