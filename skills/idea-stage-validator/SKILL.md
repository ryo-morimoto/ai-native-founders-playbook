---
name: idea-stage-validator
description: Validate an AI-native startup idea before building by sharpening hypotheses, collecting evidence, mapping competitors, and producing a go/no-go decision.
version: 0.1.0
license: MIT
---

# Idea Stage Validator

Use this skill when a founder has an AI-native startup idea and wants to decide whether to build, revise, or stop before writing product code.

## Core principle

Do not build before evidence. The goal is not to make the idea sound better; the goal is to discover whether the problem, target user, and proposed solution deserve an MVP.

## Inputs

Ask for or infer:

- Startup idea or product concept
- Intended user/customer
- Problem statement
- Current evidence, if any
- Known alternatives or competitors
- Constraints: time, budget, market, regulatory, technical

If any input is missing, proceed with explicit assumptions and mark them as assumptions. Do not invent evidence.

## Workflow

1. **Convert vague idea into a testable hypothesis**
   - Use the problem hypothesis template.
   - Convert broad observations into this form:
     `[Persona] at [context] experiences [specific pain] when [trigger], causing [measurable cost], because [current workaround/tool limitation].`

2. **Identify target persona and current workaround**
   - Specify the narrowest reachable user segment.
   - Document how the user solves the problem today.
   - Capture cost, frequency, urgency, and stakeholder involvement.

3. **Search for disconfirming evidence**
   - Identify reasons the problem may not be real, urgent, reachable, or monetizable.
   - Separate evidence from founder opinion.
   - Call out vanity signals such as compliments, signups without activation, or investor enthusiasm.

4. **Map competitors and alternatives**
   - Direct competitors
   - Indirect competitors
   - Manual workarounds
   - Adjacent incumbents who could enter
   - "Do nothing" as a competitor

5. **Draft past-behavior interview questions**
   - Avoid leading questions and future-intent questions.
   - Prefer: "Tell me about the last time this happened."
   - Probe actual behavior, cost, workaround, failed attempts, stakeholders, and buying process.

6. **Produce a go/no-go decision for human approval**
   - Recommend: `go`, `revise`, `pause`, or `stop`.
   - Explain the strongest counterargument.
   - List missing evidence.
   - Require founder approval before MVP scoping.

## Outputs

Produce these artifacts using the templates when possible:

- `problem-hypothesis.md`
- `customer-discovery-plan.md`
- `go-no-go-decision.md`

## Quality bar

A good output is specific enough that another agent or founder can run discovery without reinterpreting the idea. It includes disconfirming evidence, competitors, past-behavior questions, and a clear go/no-go recommendation.

## Stop conditions

Stop and ask the human before recommending build if:

- The target persona is undefined.
- The problem cannot be stated as observable past behavior.
- There is no evidence beyond founder intuition.
- The biggest competitor or workaround is unknown.
- The recommendation would depend on sensitive legal, medical, financial, or compliance assumptions.
