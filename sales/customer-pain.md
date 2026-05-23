# Customer Pain

## The Shift
Before AI, the main bottleneck was often implementation speed.
Now, many solo devs can generate code quickly, but the new bottleneck is deciding, organizing, reviewing, and shipping the right work.

## Core Pain Statement
AI can produce code faster than most solo devs can manage product context.

## Symptoms
- Important product decisions are buried in chat history.
- AI treats rough notes as confirmed requirements.
- Requirements, tasks, tests, and release notes are disconnected.
- Multiple products start sharing context accidentally.
- Shared code gets abstracted too early.
- A prototype grows into a codebase with no clear source of truth.
- The developer spends more time re-explaining context than making decisions.
- After a few days away, it is unclear what is approved, what is speculative, and what is next.

## Why Existing Tools Do Not Fully Solve It
### Notion
Good for documents, weak as an implementation source of truth for agents.

### Jira or Linear
Good for tickets, too heavy for many solo devs, and disconnected from code context.

### Boilerplate starters
Good for stack setup, but usually ignore product judgment, approval gates, and AI delegation.

### Prompt packs
Useful for isolated tasks, but they do not create durable repo memory or delivery discipline.

## What This Workspace Changes
- Raw ideas stay separate from approved requirements.
- Each product owns its own docs, tasks, code, tests, and releases.
- AI is instructed to read PRD, design, and task files before implementation.
- Approval gates prevent jumping from idea to code too early.
- Source-of-truth precedence makes conflicts easier to resolve.
- The repo becomes a repeatable operating model instead of a loose collection of files.

## Before
The builder asks AI to implement features from a conversation. The codebase grows quickly, but decisions, scope, tests, and release readiness become unclear.

## After
The builder captures the idea, frames the problem, approves the PRD and solution design, breaks work into implementation-ready tasks, delegates focused changes to AI, verifies tests, and ships with traceable context.

## Buyer Realization
The product is not selling more folders. It sells confidence that speed from AI will not turn into product and engineering chaos.
