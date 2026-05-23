# 01. Orientation

## What You Bought
You bought a product development operating system for building software with AI.

It is not mainly a folder template. The folders exist to support a workflow:

Initial Idea -> Problem Framing -> Research -> PRD -> Solution Design -> Task Breakdown -> Implementation -> Review -> Test -> Release -> Feedback.

## The Core Mental Model
AI can help with execution, but the human must own judgment.

Human owns:
- Product direction.
- Target user.
- Scope and non-goals.
- Trade-offs.
- Approval.
- Release decisions.

AI helps with:
- Research.
- Drafting.
- Task breakdown.
- Implementation.
- Test writing.
- Review support.
- Release notes and summaries.

## Folder Roles
### `docs/`
Portfolio, platform, and shared engineering context.

Use this for decisions that apply across multiple products.

### `products/<product-id>/`
One product workspace.

Each product owns its own docs, tasks, apps, services, packages, tests, infra, QA, release notes, and feedback.

### `platform/`
Shared capabilities used by more than one product.

Do not put product-specific behavior here just because it feels reusable.

### `.ai/`
Instructions, workflows, prompts, evals, and memory for AI agents.

Memory is supporting context. It does not override approved PRDs, designs, or active tasks.

### `tasks/`
Portfolio or platform-level tasks.

Product-specific tasks belong inside the product workspace.

## Source Of Truth
When documents conflict, follow this order:

1. Active task file.
2. Approved design doc.
3. Approved PRD.
4. Product charter.
5. Product docs.
6. Root docs.
7. `.ai/memory/`.
8. Inbox notes.

## The Most Important Rule
Do not let AI implement from raw notes.

Raw notes are inputs. They are not requirements.
