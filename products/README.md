# Products

Each product gets its own workspace under `products/<product-id>/`.

Use `products/_template/` as the starting point for a new product. Product workspaces should own their PRDs, designs, tasks, code, tests, QA plans, and release notes.

## Naming
- Use stable, lowercase, hyphenated product ids.
- Avoid temporary names like `new-product` once work becomes durable.
- Keep shared code out of product folders unless it is owned by that product.

## Boundaries
- Product-specific behavior belongs under the product workspace.
- Shared reusable capabilities belong under `platform/`.
- Portfolio-level decisions belong under root `docs/` and root `tasks/`.
