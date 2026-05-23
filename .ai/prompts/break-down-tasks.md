# Prompt: Break Down Tasks

## Purpose
Convert approved PRD and design docs into implementation-ready tasks.

## Input Expected
- PRD
- Solution design
- Relevant architecture docs

## Output Expected
- Small task files under `products/<product-id>/tasks/backlog/`
- Scope, non-goals, acceptance criteria, likely files, and verification for each task

## Quality Checklist
- [ ] Each task is independently reviewable
- [ ] Dependencies are clear
- [ ] Verification steps are specific
- [ ] Tasks avoid broad refactors
