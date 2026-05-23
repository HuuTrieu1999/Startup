# Product Template

Copy this folder to `products/<product-id>/` when starting a new product.

## Directory Roles
- `docs/` - product knowledge base from idea through release.
- `tasks/` - product execution queue.
- `apps/` - deployable applications owned by this product.
- `services/` - deployable backend or worker services owned by this product.
- `packages/` - product-owned libraries and domain modules.
- `tests/` - product-specific unit, integration, e2e, and fixture assets.
- `infra/` - product-specific infrastructure configuration.

## Workflow
Initial Idea -> Problem Framing -> Research -> PRD -> Solution Design -> Task Breakdown -> Implementation -> Review -> Test -> Release -> Feedback.

## Product Charter
Before product-specific implementation starts, fill in `docs/02-product/product-charter.md`.
The charter captures the product's target user, core value, non-goals, success metric, and current phase.
