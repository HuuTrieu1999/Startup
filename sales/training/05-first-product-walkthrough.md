# 05. First Product Walkthrough

This walkthrough shows how a customer should use the workspace for a first product.

## Example Product
Product id:

```text
invoice-copilot
```

Idea:

```text
Freelancers waste time turning messy client work notes into invoices. I want an AI-assisted tool that converts work logs into invoice drafts.
```

## Step 1: Create Workspace
Copy:

```text
products/_template/
```

To:

```text
products/invoice-copilot/
```

## Step 2: Fill Product Charter
Open:

```text
products/invoice-copilot/docs/02-product/product-charter.md
```

Example:

```text
Target User:
Solo freelancers who bill clients by project or hourly work.

Core Problem:
They lose time reconstructing invoices from scattered work notes.

Core Value:
Convert messy work logs into accurate invoice drafts faster.

Primary Use Case:
Paste work notes and receive a structured invoice draft.

Non-goals:
- Payment processing.
- Accounting system replacement.
- Multi-user agency workflows.

Success Metric:
A freelancer can create an invoice draft from raw notes in under 5 minutes.

Kill Criteria:
If users do not trust the generated draft enough to edit and send it, pause the product.
```

## Step 3: Capture Raw Idea
Open:

```text
products/invoice-copilot/docs/00-inbox/ideas.md
```

Add:

```text
Freelancers often have Slack notes, calendar events, Git commits, or plain text work logs.
The tool should turn these into invoice line items.
Need to understand how much accuracy matters versus speed.
```

## Step 4: Problem Framing
Open:

```text
products/invoice-copilot/docs/02-product/problem-framing.md
```

Fill:

```text
User:
Solo freelancers billing clients from work logs.

Pain Point:
They spend non-billable time reconstructing what work was done.

Current Workaround:
Manual copy/paste into spreadsheets or invoice tools.

Why the Problem Matters:
Invoice delay hurts cash flow and creates administrative drag.

Desired Outcome:
Turn messy notes into a reviewable invoice draft.

Success Metric:
Draft invoice created in under 5 minutes with line items the user can trust.
```

## Step 5: Ask AI For PRD
Prompt:

```text
Read AGENTS.md.
Target product: products/invoice-copilot/.
Read product-charter.md, problem-framing.md, and docs/00-inbox/ideas.md.
Draft a PRD using docs/02-product/prd/prd-template.md.
Do not invent unknowns.
Separate blocking open questions from non-blocking open questions.
Leave the PRD in Review status.
```

## Step 6: Human Review
Review the PRD and answer blocking questions.

Common blocking questions:
- What input formats are supported in v1?
- What fields must the invoice draft contain?
- Does the product store invoice data?
- What accuracy level is acceptable?
- What is explicitly out of scope?

Approve only when behavior is clear.

## Step 7: Ask AI For Solution Design
Prompt:

```text
Read AGENTS.md.
Target product: products/invoice-copilot/.
Read the approved PRD.
Draft a solution design.
Include data flow, module boundaries, risks, alternatives, tests, and rollout plan.
Leave the design in Review status.
```

## Step 8: Break Down Tasks
Prompt:

```text
Read AGENTS.md.
Target product: products/invoice-copilot/.
Read the approved PRD and approved solution design.
Break the first release into small vertical-slice tasks.
Create task files under tasks/backlog/.
Each task must include readiness gate, acceptance criteria, likely files, and verification steps.
```

## Step 9: Select First Ready Task
Good first task:

```text
Parse pasted work notes into normalized work log entries.
```

Bad first task:

```text
Build the full invoice copilot app.
```

## Step 10: Implement With AI
Move the selected task to:

```text
products/invoice-copilot/tasks/ready/
```

Then prompt:

```text
Read AGENTS.md.
Target product: products/invoice-copilot/.
Implement the task at tasks/ready/<task-file>.
Read all related docs first.
Stop if readiness gates are incomplete.
Make the smallest complete change.
Add or update tests.
Summarize changed files, verification, and risks.
```

## End State
At the end of this walkthrough, the customer should have:
- One product workspace.
- One product charter.
- One problem framing doc.
- One PRD in Review or Approved.
- One solution design in Review or Approved.
- One or more backlog tasks.
- At least one implementation-ready task.
