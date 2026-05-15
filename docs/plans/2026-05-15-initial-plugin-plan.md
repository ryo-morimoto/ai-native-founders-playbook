# AI-Native Founder Playbook Plugin Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task after the plan is reviewed.

**Goal:** Build an initial public agent-plugin / skill-pack design that operationalizes Anthropic’s *The Founder’s Playbook: Building an AI-Native Startup*.

**Architecture:** Start with source references and an explicit model, then implement a minimal skill pack around the three highest-leverage workflows: Idea validation, MVP scope/context, and founder bottleneck auditing. Each skill should produce persistent artifacts and enforce human gates instead of replacing founder judgment.

**Tech Stack:** Markdown, Hermes/Claude-style `SKILL.md` files, reusable templates, optional deterministic helper scripts later.

---

## Principles

- DRY: shared doctrine goes in `docs/references/`, not duplicated across skills.
- YAGNI: first version is a document/skill pack, not an app or full automation platform.
- Human gates: agents recommend, founders decide.
- Evidence before execution: especially before coding or feature expansion.
- Persistent context first: artifacts should survive across agent sessions.

---

## Task 1: Confirm repository skeleton

**Objective:** Ensure the repository has the minimum directories for plans, references, skills, and templates.

**Files:**

- Verify: `README.md`
- Verify: `docs/plans/`
- Verify: `docs/references/`
- Verify: `skills/`
- Verify: `templates/`
- Verify: `.gitignore`

**Step 1: List files**

Run:

```bash
find . -maxdepth 3 -type f | sort
```

Expected: `README.md`, `.gitignore`, this plan, and reference docs are present.

**Step 2: Verify README describes scope**

Run:

```bash
sed -n '1,200p' README.md
```

Expected: README states the project is an agent-plugin / skill-pack design derived from the Anthropic playbook and lists the first three workflows.

**Step 3: Commit**

```bash
git add README.md .gitignore docs/
git commit -m "docs: add initial playbook implementation plan"
```

---

## Task 2: Create source doctrine reference

**Objective:** Capture the stable source interpretation once so skills can reference it.

**Files:**

- Create/modify: `docs/references/source-notes.md`

**Step 1: Ensure the reference includes core thesis**

The document must include:

```text
execution bottleneck → judgment bottleneck
```

**Step 2: Ensure lifecycle is explicit**

The document must include:

```text
Idea → MVP → Launch → Scale
```

**Step 3: Verify**

Run:

```bash
grep -n "execution bottleneck\|Idea → MVP\|Do not build" docs/references/source-notes.md
```

Expected: all three concepts are found.

**Step 4: Commit**

```bash
git add docs/references/source-notes.md
git commit -m "docs: add source doctrine notes"
```

---

## Task 3: Create pattern language reference

**Objective:** Define the reusable pattern language that drives skill behavior.

**Files:**

- Create/modify: `docs/references/pattern-language.md`

**Step 1: Add pattern template**

Include fields:

```text
Problem, Context, Forces, Solution, Agent implementation, Artifacts, Human gate, Related patterns
```

**Step 2: Add initial core patterns**

Include at minimum:

```text
Founder as Orchestrator
Don’t Build Before Evidence
Structured Devil’s Advocate
MVP as Evidence Machine
Persistent Context First
Founder Bottleneck Audit
Institutional Context Capture
Data Flywheel and Workflow Lock-in
```

**Step 3: Verify**

Run:

```bash
grep -n "Founder as Orchestrator\|Don’t Build Before Evidence\|MVP as Evidence Machine\|Founder Bottleneck Audit" docs/references/pattern-language.md
```

Expected: each pattern appears.

**Step 4: Commit**

```bash
git add docs/references/pattern-language.md
git commit -m "docs: add initial pattern language"
```

---

## Task 4: Create AI-native founder model reference

**Objective:** Define the conceptual model and lifecycle state machine.

**Files:**

- Create/modify: `docs/references/ai-native-founder-model.md`

**Step 1: Add model formula**

Include:

```text
Judgment × Evidence × Agentic Execution × Persistent Context × Measured Learning × Operational Delegation × Compounding Moat
```

**Step 2: Add entities**

Include:

```text
Founder, Agent, Hypothesis, Evidence, Artifact, Gate, Workflow, Context, Moat
```

**Step 3: Add lifecycle state machine**

Include stage transitions for:

```text
Idea, MVP, Launch, Scale
```

**Step 4: Verify**

Run:

```bash
grep -n "AI-Native Founder Model\|Founder\|state machine\|Human / AI boundary" docs/references/ai-native-founder-model.md
```

Expected: model, entities, state machine, and boundary are present.

**Step 5: Commit**

```bash
git add docs/references/ai-native-founder-model.md
git commit -m "docs: add ai-native founder model"
```

---

## Task 5: Implement `idea-stage-validator` skill

**Objective:** Create the first executable skill: a workflow that prevents premature building before evidence.

**Files:**

- Create: `skills/idea-stage-validator/SKILL.md`
- Create: `templates/problem-hypothesis.md`
- Create: `templates/customer-discovery-plan.md`
- Create: `templates/go-no-go-decision.md`

**Step 1: Create skill frontmatter**

```yaml
---
name: idea-stage-validator
description: Validate an AI-native startup idea before building by sharpening hypotheses, collecting evidence, mapping competitors, and producing a go/no-go decision.
---
```

**Step 2: Define workflow**

The skill must instruct the agent to:

1. Convert vague idea into testable hypothesis.
2. Identify target persona and current workaround.
3. Search for disconfirming evidence.
4. Map direct/indirect/adjacent competitors.
5. Draft past-behavior interview questions.
6. Produce go/no-go decision with human approval.

**Step 3: Verify**

Run:

```bash
grep -n "go/no-go\|disconfirming\|past-behavior\|competitors" skills/idea-stage-validator/SKILL.md
```

Expected: all workflow concepts are present.

**Step 4: Commit**

```bash
git add skills/idea-stage-validator templates/problem-hypothesis.md templates/customer-discovery-plan.md templates/go-no-go-decision.md
git commit -m "feat: add idea stage validator skill"
```

---

## Task 6: Implement `mvp-scope-architect` skill

**Objective:** Create the skill that turns validated problem evidence into scoped MVP artifacts and persistent coding-agent context.

**Files:**

- Create: `skills/mvp-scope-architect/SKILL.md`
- Create: `templates/mvp-scope.md`
- Create: `templates/feature-change-policy.md`
- Create: `templates/architecture-principles.md`
- Create: `templates/agent-context.md`

**Step 1: Create skill frontmatter**

```yaml
---
name: mvp-scope-architect
description: Define an MVP as an evidence machine, prevent zero-friction scope creep, and generate persistent context for AI-assisted building.
---
```

**Step 2: Define workflow**

The skill must instruct the agent to:

1. State MVP evidence objective.
2. Define what the MVP does.
3. Define what it deliberately does not do.
4. Define feature amendment criteria.
5. Draft architecture principles and constraints.
6. Produce `CLAUDE.md` / `AGENTS.md` style project context.

**Step 3: Verify**

Run:

```bash
grep -n "evidence machine\|does not do\|feature amendment\|persistent context" skills/mvp-scope-architect/SKILL.md
```

Expected: all concepts are present.

**Step 4: Commit**

```bash
git add skills/mvp-scope-architect templates/mvp-scope.md templates/feature-change-policy.md templates/architecture-principles.md templates/agent-context.md
git commit -m "feat: add mvp scope architect skill"
```

---

## Task 7: Implement `founder-bottleneck-auditor` skill

**Objective:** Create the skill that turns founder-held operations into workflows, delegation, and automation candidates.

**Files:**

- Create: `skills/founder-bottleneck-auditor/SKILL.md`
- Create: `templates/founder-bottleneck-map.md`
- Create: `templates/workflow-spec.md`
- Create: `templates/delegation-plan.md`

**Step 1: Create skill frontmatter**

```yaml
---
name: founder-bottleneck-auditor
description: Audit founder-routed tasks, decisions, approvals, and workflows to identify what should be automated, delegated, AI-assisted, or founder-only.
---
```

**Step 2: Define workflow**

The skill must instruct the agent to:

1. Inventory recurring tasks, approvals, decisions, and workflows.
2. Classify each item as automate, delegate, AI-with-review, or founder-only.
3. Run the one-week founder absence test.
4. Define triggers, owners, escalation paths, output destinations, and review cadence.
5. Produce workflow specs.

**Step 3: Verify**

Run:

```bash
grep -n "one-week\|automate\|delegate\|escalation\|founder-only" skills/founder-bottleneck-auditor/SKILL.md
```

Expected: all bottleneck audit concepts are present.

**Step 4: Commit**

```bash
git add skills/founder-bottleneck-auditor templates/founder-bottleneck-map.md templates/workflow-spec.md templates/delegation-plan.md
git commit -m "feat: add founder bottleneck auditor skill"
```

---

## Task 8: Add end-to-end example run

**Objective:** Demonstrate how the first three skills work together.

**Files:**

- Create: `docs/references/example-run.md`

**Step 1: Draft example flow**

Include:

```text
User has startup idea
→ idea-stage-validator produces hypothesis and go/no-go
→ mvp-scope-architect produces MVP scope and context
→ founder-bottleneck-auditor is used at Launch readiness
```

**Step 2: Verify**

Run:

```bash
grep -n "idea-stage-validator\|mvp-scope-architect\|founder-bottleneck-auditor" docs/references/example-run.md
```

Expected: all three skills are connected.

**Step 3: Commit**

```bash
git add docs/references/example-run.md
git commit -m "docs: add example workflow run"
```

---

## Task 9: Add packaging notes

**Objective:** Define how this repository becomes a distributable skill pack.

**Files:**

- Create: `docs/references/packaging.md`

**Step 1: Define package structure**

Include:

```text
skills/
templates/
docs/references/
```

**Step 2: Define installation assumptions**

Document that consumers can copy individual skill directories or install/publish through their agent framework once packaging is finalized.

**Step 3: Verify**

Run:

```bash
grep -n "skills/\|templates/\|install\|publish" docs/references/packaging.md
```

Expected: package structure and installation assumptions are present.

**Step 4: Commit**

```bash
git add docs/references/packaging.md
git commit -m "docs: add packaging notes"
```

---

## Review checklist

Before executing implementation tasks beyond this initial plan:

- [ ] The project does not claim affiliation with Anthropic.
- [ ] The source PDF is not redistributed.
- [ ] The first three skills are enough to demonstrate the operating model.
- [ ] Every skill produces persistent artifacts.
- [ ] Every stage transition has a human gate.
- [ ] The plan avoids premature app/platform implementation.
- [ ] README clearly explains scope and status.

---

## Execution handoff

Plan complete and saved. Next implementation should proceed task-by-task, committing after each task. The first public push should include this plan plus the initial references so the repository has a coherent starting point before executable skills are added.
