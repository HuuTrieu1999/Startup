# Product Tasks

This folder replaces Jira or Linear for one product workspace.

## Lifecycle

1. `backlog/` - possible work, not ready yet.
2. `ready/` - well-defined tasks ready for AI implementation.
3. `in-progress/` - currently being implemented.
4. `review/` - implementation complete, waiting for human review.
5. `done/` - verified and completed.

## Rule

A task should not enter `ready/` unless it has clear objective, scope, non-goals, acceptance criteria, related docs, and verification steps.
Product tasks also need an approved related PRD and an approved related design, unless the task links to a documented exception approved by the human developer.

Use product-local paths in task files. For example, `docs/02-product/prd/` refers to the current product workspace, not the repository root.
