# 02. Quick Start

## Goal
Create your first product workspace and prepare it for AI-assisted product development.

## Step 1: Pick One Product
Choose one product idea only.

Good first product:
- Has one clear target user.
- Solves one painful problem.
- Can ship a thin first version.
- Does not require building a platform first.

Avoid starting with:
- Multiple products at once.
- A shared platform.
- A generic architecture cleanup.
- A vague "AI app" without a user and use case.

## Step 2: Create The Product Workspace
Copy `products/_template/` into a new product folder:

```text
products/<product-id>/
```

Use a stable lowercase hyphenated product id.

Examples:
- `products/invoice-copilot/`
- `products/dev-workflow-os/`
- `products/customer-research-agent/`

## Step 3: Fill The Product Charter
Open:

```text
products/<product-id>/docs/02-product/product-charter.md
```

Fill:
- Target user.
- Core problem.
- Core value.
- Primary use case.
- Non-goals.
- Success metric.
- Constraints.
- Kill criteria.

Do not skip this. It tells AI what the product is and what it is not.

## Step 4: Capture Raw Ideas
Put rough notes in:

```text
products/<product-id>/docs/00-inbox/ideas.md
```

Raw ideas can be messy. They are not approved requirements.

## Step 5: Frame The Problem
Open:

```text
products/<product-id>/docs/02-product/problem-framing.md
```

Answer:
- Who has the problem?
- What pain do they feel?
- What do they do today?
- Why does it matter?
- What outcome should improve?
- How will success be measured?

## Step 6: Ask AI To Draft The PRD
Use a prompt like:

```text
Read AGENTS.md.
Target product: products/<product-id>/.
Read the product charter, inbox ideas, and problem framing.
Draft a PRD using the product PRD template.
Do not invent answers for open questions.
Separate blocking open questions from non-blocking open questions.
```

## Step 7: Human Approval
Review the PRD.

Only approve it when:
- The target user is specific.
- The behavior is clear.
- Non-goals are explicit.
- Acceptance criteria are observable.
- Blocking open questions are resolved.

## Step 8: Continue To Design And Tasks
After PRD approval:
- Ask AI to draft solution design.
- Approve solution design.
- Ask AI to break work into tasks.
- Move only ready tasks into `tasks/ready/`.

## Quick Start Done
You are ready for AI-assisted implementation only after at least one task has:
- Approved PRD.
- Approved design.
- Clear scope.
- Non-goals.
- Acceptance criteria.
- Verification steps.
