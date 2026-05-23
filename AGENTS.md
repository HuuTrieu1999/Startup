# AGENTS.md

## Product Context
This repository is an AI-native solo developer workspace. The repo is the single source of truth for portfolio thinking, product planning, implementation, testing, and release across multiple products, services, and applications.

## Current Goal
Initialize a multi-product repository structure so the developer and AI agents can move from idea to production in a controlled workflow without mixing product-specific context.

## Development Workflow
Initial Idea -> Problem Framing -> Research -> PRD -> Solution Design -> Task Breakdown -> Implementation -> Review -> Test -> Release -> Feedback.

## Important Paths
- Portfolio-level raw ideas and notes: `docs/00-inbox/`
- Portfolio-level research: `docs/01-research/`
- Portfolio and platform planning: `docs/04-planning/`
- Shared engineering standards: `docs/05-engineering/`
- Portfolio-level archived docs: `docs/99-archive/`
- Product workspaces: `products/<product-id>/`
- Product docs and PRDs: `products/<product-id>/docs/02-product/`
- Product technical design and ADRs: `products/<product-id>/docs/03-design/`
- Product planning and milestones: `products/<product-id>/docs/04-planning/`
- Product QA and test planning: `products/<product-id>/docs/06-qa/`
- Product releases: `products/<product-id>/docs/07-release/`
- Product execution tasks: `products/<product-id>/tasks/`
- Product applications: `products/<product-id>/apps/`
- Product services: `products/<product-id>/services/`
- Product packages: `products/<product-id>/packages/`
- Product tests: `products/<product-id>/tests/`
- Shared platform code and services: `platform/`
- Cross-product/system tests: `tests/`
- AI instructions, skills, workflows, prompts, evals, and memory: `.ai/`
- Portfolio/platform execution tasks: `tasks/`

## AI Working Rules
- Always read `AGENTS.md` before making changes.
- Identify the target product before changing product-specific files.
- Read related PRD, design, and task files inside the target product workspace before coding.
- Stop and ask the human before implementation when the target product is unclear.
- Stop and ask the human before implementation when a required PRD, design, or readiness gate is not approved.
- Do not treat `docs/00-inbox/` as confirmed requirements.
- Do not treat `products/<product-id>/docs/00-inbox/` as confirmed requirements.
- PRDs are the source of truth for product behavior.
- Design docs are the source of truth for implementation direction.
- Task files are the source of truth for current execution.
- `.ai/memory/` is supporting context, not a source of confirmed requirements.
- When documents conflict, use this precedence: active task file -> approved design doc -> approved PRD -> product charter -> product docs -> root docs -> `.ai/memory/` -> inbox notes.
- Do not change unrelated modules.
- Prefer small, reviewable changes.
- Add or update tests for behavior changes.
- Update docs when implementation changes behavior.
- Create an ADR for major technical decisions.
- Move outdated documents to `docs/99-archive/` instead of silently deleting context.
- Move outdated product-specific documents to `products/<product-id>/docs/99-archive/` instead of silently deleting context.
- Before marking a task complete, verify acceptance criteria and tests.

## Human + AI Collaboration Model
The human developer manages product judgment, priorities, review, and final approval. The AI agent helps research, draft docs, break down tasks, implement code, write tests, and summarize trade-offs.

## Definition of Done
A task is done only when:
- The requested behavior is implemented.
- Acceptance criteria are satisfied.
- Tests are added or updated when appropriate.
- Relevant docs are updated.
- Risks or limitations are documented.
- The final summary lists changed files and verification steps.
