# Multi-Product AI-Native Workspace

## Overview
This repository is a workspace for building multiple products, services, and applications with AI-assisted planning, implementation, testing, and release workflows.

## Repository Philosophy
The repo is the single source of truth for the development lifecycle. Root-level files describe portfolio, platform, and shared engineering concerns. Product-specific decisions live inside `products/<product-id>/`.

## Workflow
Idea -> Research -> PRD -> Design -> Tasks -> Code -> Test -> Release -> Learn.

## Key Directories
- `.ai/` - AI instructions, skills, workflows, prompts, evaluations, and project memory.
- `docs/` - portfolio, platform, and shared engineering knowledge.
- `products/` - product workspaces. Each product owns its docs, tasks, apps, services, packages, tests, and release notes.
- `platform/` - shared packages, services, infrastructure modules, and reusable capabilities used by multiple products.
- `tasks/` - portfolio or platform execution tasks. Product tasks belong under `products/<product-id>/tasks/`.
- `tests/` - cross-product or system-level verification. Product-specific tests belong under `products/<product-id>/tests/`.
- `scripts/` - repository-wide development and operational scripts.
- `infra/` - repository/environment-level deployment and infrastructure configuration.

## Product Workspace Shape
Use `products/_template/` when creating a new product workspace:

```text
products/<product-id>/
├── docs/
├── tasks/
├── apps/
├── services/
├── packages/
├── tests/
└── infra/
```

Within a product workspace, follow the same lifecycle:

Idea -> Research -> PRD -> Design -> Tasks -> Code -> Test -> Release -> Learn.

## Getting Started
1. Copy `products/_template/` to `products/<product-id>/`.
2. Fill in `products/<product-id>/README.md`.
3. Capture raw ideas in the product inbox.
4. Create PRD, design, task, test, and release documents inside that product workspace.
5. Use root-level `docs/05-engineering/` for shared standards.

## Development Commands
Add commands for install, dev, test, lint, build, and deploy.

## Current Status
Repository initialized as a multi-product workspace. Product-specific implementation is pending.
