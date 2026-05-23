# Demo Script

## Demo Goal
Show that the workspace helps a solo dev keep product judgment in human hands while delegating execution to AI.

## Opening
"Most AI coding demos show how fast code can be generated. This demo shows how to stop that speed from becoming chaos."

## Step 1: Show The Problem
Describe a common situation:
- A founder has three product ideas.
- Notes are scattered across chat and docs.
- AI can implement quickly, but it does not know which idea is approved.
- There is no clear difference between rough thinking, PRD, design, current task, and release readiness.

Key line:
"The problem is no longer whether AI can write code. The problem is whether the product process can control what AI writes."

## Step 2: Show The Workspace Boundary
Open the root structure:
- `docs/` for portfolio and shared engineering context.
- `products/<product-id>/` for product-specific context.
- `platform/` for shared capabilities only after they are actually shared.
- `.ai/` for instructions, prompts, workflows, evals, and memory.

Key line:
"Every product gets its own context boundary. AI should not have to guess which context applies."

## Step 3: Show The Product Lifecycle
Walk through:
1. Initial Idea
2. Problem Framing
3. Research
4. PRD
5. Solution Design
6. Task Breakdown
7. Implementation
8. Review
9. Test
10. Release
11. Feedback

Key line:
"This is the minimum product operating system a solo dev needs when AI makes execution cheap."

## Step 4: Show Approval Gates
Open the PRD, solution design, and task templates.

Point out:
- Status fields.
- Human approval fields.
- Blocking open questions.
- Readiness gates.
- Quality checklist references.

Key line:
"AI can draft and implement, but the human keeps product judgment and approval."

## Step 5: Show Task Delegation
Open a task template and explain:
- Related docs tell AI what to read.
- Scope and non-goals prevent broad changes.
- Acceptance criteria define what done means.
- Verification steps prevent untested completion claims.

Key line:
"A task is ready for AI only when it is small, bounded, reviewable, and verifiable."

## Step 6: Show Feedback Loop
Show release and feedback docs.

Key line:
"Shipping is not the end. Feedback returns to the product workspace, not to a forgotten chat thread."

## Close
"This workspace helps solo devs build like a disciplined product team while staying small. You keep the judgment. AI handles the heavy lifting."

## Call To Action
"Use it when you are ready to stop treating AI as a code generator and start treating it as a teammate that needs clear context, boundaries, and review gates."
