# Skill: Create PRD

## Purpose
Turn a raw idea into a product requirements document that can guide design and implementation.

## Steps
1. Identify the target product workspace under `products/<product-id>/`.
2. Read the raw idea from `products/<product-id>/docs/00-inbox/` or the task file.
3. Read `products/<product-id>/docs/02-product/product-charter.md` when it exists.
4. Identify the user, problem, goal, and constraints.
5. Separate goals from non-goals.
6. Write user stories tied to user value.
7. Define acceptance criteria that can be verified.
8. Define success metrics.
9. Separate blocking open questions from non-blocking open questions instead of inventing answers.
10. Run `.ai/evals/prd-quality-checklist.md` before requesting human approval.

## Output
Create or update a PRD under `products/<product-id>/docs/02-product/prd/` and leave it in `Draft` or `Review` until the human approves it.
