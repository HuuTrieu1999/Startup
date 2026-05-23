# Root Tasks

This folder is for portfolio or platform execution work.

Product-specific work belongs in `products/<product-id>/tasks/`.

## Lifecycle

1. `backlog/` - possible work, not ready yet.
2. `ready/` - well-defined tasks ready for AI implementation.
3. `in-progress/` - currently being implemented.
4. `review/` - implementation complete, waiting for human review.
5. `done/` - verified and completed.

## Rule

A task should not enter `ready/` unless it has clear objective, scope, non-goals, acceptance criteria, related docs, and verification steps.
Root tasks also need approved related planning or design docs, unless the task links to a documented exception approved by the human developer.
