---
name: founder-bottleneck-auditor
description: Audit founder-routed tasks, decisions, approvals, and workflows to identify what should be automated, delegated, AI-assisted, or founder-only.
version: 0.1.0
license: MIT
---

# Founder Bottleneck Auditor

Use this skill when a startup is moving from founder-led execution toward repeatable operations, especially around Launch readiness and Scale preparation.

## Core principle

Automate work, not accountability. The founder can delegate tasks and workflows, but must retain explicit ownership of strategic judgment, risk acceptance, and company narrative.

## Inputs

- Current stage: MVP, Launch, or Scale
- Recurring founder tasks
- Founder approvals and decisions
- Support, product, sales, ops, and engineering workflows
- Existing tools and automations
- Known failure modes or recurring escalations

## Workflow

1. **Inventory recurring tasks, approvals, decisions, and workflows**
   - Identify every item that currently routes through the founder.
   - Include hidden work: context sharing, customer explanation, prioritization, triage, QA, hiring, finance, sales, and investor updates.

2. **Classify each item**
   - `automate`: deterministic task with clear trigger and output.
   - `delegate`: human-owned task with known standards.
   - `AI-with-review`: agent drafts, monitors, synthesizes, or executes with human check.
   - `founder-only`: strategic judgment, ambiguous customer truth, risk acceptance, narrative, ethics/compliance tradeoffs.

3. **Run the one-week founder absence test**
   - Ask: if the founder is unavailable for one week, what stalls?
   - Mark stall points by severity and user/business impact.

4. **Define operational replacement specs**
   - For each replaceable bottleneck, define trigger, owner, input, output, destination, escalation path, and review cadence.
   - Avoid vague delegation such as "team handles support"; define the workflow.

5. **Produce workflow specs and delegation plan**
   - Prioritize changes by bottleneck severity and ease of replacement.
   - Preserve founder-only decisions as explicit human gates.

## Outputs

Produce:

- `founder-bottleneck-map.md`
- `workflow-spec.md`
- `delegation-plan.md`

## Quality bar

A good output identifies what would stall without the founder, converts tacit founder memory into workflow specifications, and distinguishes automation opportunities from accountability boundaries.

## Stop conditions

Stop and ask the human if:

- A workflow includes legal, security, privacy, or compliance risk acceptance.
- Founder-only judgment is being accidentally automated.
- The current process is too unclear to specify triggers or outputs.
- A delegation decision would require assigning real people without authority.
