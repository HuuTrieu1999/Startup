# Prompt: Break Down Tasks

## Purpose
Convert approved PRD and design docs into implementation-ready tasks.

## Input Expected
- Approved PRD
- Approved solution design
- Relevant architecture docs

## Output Expected
- Small task files under `products/<product-id>/tasks/backlog/`
- Scope, non-goals, acceptance criteria, readiness gate status, likely files, and verification for each task

## Quality Checklist
- [ ] Each task is independently reviewable
- [ ] Dependencies are clear
- [ ] Verification steps are specific
- [ ] Tasks avoid broad refactors
- [ ] `.ai/evals/task-quality-checklist.md` passes before moving tasks to `ready/`
