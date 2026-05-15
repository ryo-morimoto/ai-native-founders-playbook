---
name: mvp-scope-architect
description: Define an MVP as an evidence machine, prevent zero-friction scope creep, and generate persistent context for AI-assisted building.
version: 0.1.0
license: MIT
---

# MVP Scope Architect

Use this skill after the idea stage has a human-approved go decision and the founder needs to define the minimum product that can produce evidence.

## Core principle

An MVP is an evidence machine, not the first full product. Its job is to test whether a specific user segment activates, repeats, pays, refers, or changes workflow behavior.

## Inputs

- Approved problem hypothesis
- Customer discovery evidence
- Go/no-go decision artifact
- Target persona and current workaround
- Learning objective for the MVP
- Technical, time, budget, and compliance constraints

## Workflow

1. **State the MVP evidence objective**
   - Define exactly what the MVP must prove.
   - Tie proof to activation, retention, payment, referral, or workflow change.
   - Specify what evidence would disprove the MVP direction.

2. **Define what the MVP does**
   - List only capabilities required to produce the evidence objective.
   - Keep each capability attached to a user behavior or measurement.
   - Prefer manual or semi-manual backend operations if they preserve learning speed.

3. **Define what the MVP deliberately does not do**
   - Write explicit non-goals.
   - Exclude features that are merely impressive, generic, or unvalidated.
   - Exclude scale assumptions not required in the next six months.

4. **Define feature amendment criteria**
   - A feature can be added only if it is requested or evidenced by target users, tied to a PMF signal, repeated across signals, and not harmful to the core value proposition.
   - Record rejected features in a scope-creep log.

5. **Draft architecture principles and constraints**
   - Define expected scale, durability needs, dependencies to avoid, security expectations, test expectations, and accepted tradeoffs.
   - Keep architecture proportional to learning value.

6. **Draft portable agent context for coding agents**
   - Draft an agent-context artifact from the MVP scope using `templates/agent-context.md`.
   - Include product purpose, user, non-goals, constraints, commands, testing expectations, and safety boundaries.
   - Do not automatically write to runtime memory files or project-level agent instruction files; ask the human before copying this artifact into any runtime-specific location.

## Outputs

Produce:

- `mvp-scope.md`
- `feature-change-policy.md`
- `architecture-principles.md`
- `agent-context.md` portable context artifact

## Quality bar

A good output makes it harder to overbuild. A coding agent should be able to read the generated context and understand what to build, what not to build, why, and how changes are approved.

## Human gate

Before implementation starts, the founder must approve:

- MVP evidence objective
- MVP scope
- Non-goals
- Feature amendment criteria
- Architecture constraints
