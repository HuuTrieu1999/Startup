# 04. AI Delegation Guide

## Principle
Delegate execution to AI. Do not delegate product judgment.

## Good AI Tasks
AI is strong at:
- Turning notes into structured drafts.
- Comparing options.
- Breaking work into tasks.
- Writing implementation code from clear requirements.
- Writing tests from acceptance criteria.
- Reviewing diffs for risks.
- Summarizing changes and verification.

## Poor AI Tasks
Do not ask AI to decide alone:
- Which product should exist.
- Which user matters most.
- Which trade-off the business should accept.
- Whether a release is good enough.
- Whether feedback is strategic signal or noise.

## Prompt Pattern
Use this pattern for most requests:

```text
Read AGENTS.md.
Target product: products/<product-id>/.
Read these related docs:
- <doc path>
- <doc path>

Task:
<what you want>

Constraints:
- Do not modify unrelated products.
- Do not treat inbox notes as requirements.
- Stop if the PRD, design, or readiness gate is missing.

Output:
<expected output>
```

## PRD Draft Prompt
```text
Read AGENTS.md.
Target product: products/<product-id>/.
Read product-charter.md, problem-framing.md, and docs/00-inbox/ideas.md.
Draft a PRD using docs/02-product/prd/prd-template.md.
Do not invent unknowns.
Separate blocking open questions from non-blocking open questions.
Leave the PRD in Review status.
```

## Solution Design Prompt
```text
Read AGENTS.md.
Target product: products/<product-id>/.
Read the approved PRD and related research.
Draft a solution design using docs/03-design/solution-design/solution-design-template.md.
Include alternatives considered, risks, security, performance, and rollout plan.
Leave the design in Review status.
```

## Task Breakdown Prompt
```text
Read AGENTS.md.
Target product: products/<product-id>/.
Read the approved PRD and approved solution design.
Break the work into small vertical-slice tasks under tasks/backlog/.
Each task must include scope, non-goals, acceptance criteria, likely files, readiness gate, and verification.
Do not move tasks to ready unless the readiness gate passes.
```

## Implementation Prompt
```text
Read AGENTS.md.
Target product: products/<product-id>/.
Implement the task at tasks/ready/<task-file>.
Read all related docs first.
Stop if readiness gates are incomplete.
Make the smallest complete change.
Add or update tests when behavior changes.
Summarize changed files, verification, and risks.
```

## Review Prompt
```text
Review the current diff as a code reviewer.
Prioritize bugs, behavioral regressions, missing tests, and source-of-truth mismatches.
Reference file paths and lines where possible.
Do not summarize before listing findings.
```

## Anti-patterns
Avoid prompts like:
- "Build this app."
- "Make it production ready."
- "Use best practices."
- "Refactor everything."
- "Implement the next step."

These prompts are too vague. They invite AI to invent scope.

## Delegation Rule
If AI needs to guess product behavior, stop and update the PRD or task instead of letting the guess become code.
