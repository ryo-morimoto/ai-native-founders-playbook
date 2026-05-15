# AI-Native Founder Playbook Plugin Implementation Plan

> **For agentic workers:** Use `executing-plans` to implement this plan task-by-task after review. If subagents are available, prefer subagent-driven-development for higher-quality parallel execution, but keep this plan as the source of truth.

**Goal:** Build an installable public agent package / skill pack that operationalizes Anthropic’s *The Founder’s Playbook: Building an AI-Native Startup*.

**Architecture:** Distribution comes first. Start with package-manager installability and a generic skill-pack layout. Then implement the three core workflows. Only after the generic package works should the project add native Claude Code plugin packaging and Codex plugin packaging.

**Tech Stack:** Markdown, Hermes/agent-package-manager compatible `SKILL.md` files, reusable templates, package metadata, later platform adapters for Claude Code and Codex.

---

## Distribution-first decision

The first supported path is:

```text
agent package manager install → generic runnable skill pack → Claude Code native plugin → Codex native plugin
```

This changes the plan from "write skills first, package later" to "make the repo installable first, then make the skills useful, then add native adapters."

## Principles

- Distribution first: every early file should support package-manager installation and discovery.
- DRY: shared doctrine goes in `docs/references/`, not duplicated across skills.
- YAGNI: first version is a document/skill pack, not an app or full automation platform.
- Human gates: agents recommend, founders decide.
- Evidence before execution: especially before coding or feature expansion.
- Persistent context first: artifacts should survive across agent sessions.
- Native adapters are second-order: do not optimize for Claude Code or Codex until the generic package works.

---

## Target package layers

```text
Layer 1: Generic package metadata
  - package name
  - description
  - version
  - skills included
  - templates included
  - supported agent runtimes
  - install instructions

Layer 2: Generic skill pack
  - skills/*/SKILL.md
  - templates/*.md
  - docs/references/*.md

Layer 3: Agent package manager support
  - direct GitHub install path
  - registry/hub publishing metadata when available
  - package validation checklist

Layer 4: Native Claude Code adapter
  - Claude Code plugin layout
  - .claude/skills or plugin manifest as required by current Claude Code spec
  - CLAUDE.md/rules integration notes

Layer 5: Native Codex adapter
  - Codex plugin layout once the native extension/package format is confirmed
  - fallback instructions for using the generic skill pack in Codex projects
```

---

## Task 1: Confirm repository skeleton

**Objective:** Ensure the repository has the minimum directories for plans, references, skills, templates, package metadata, and future native adapters.

**Files:**

- Verify: `README.md`
- Verify: `docs/plans/`
- Verify: `docs/references/`
- Verify: `skills/`
- Verify: `templates/`
- Create: `adapters/claude-code/README.md`
- Create: `adapters/codex/README.md`
- Verify: `.gitignore`

**Step 1: Create adapter placeholders**

```bash
mkdir -p adapters/claude-code adapters/codex
cat > adapters/claude-code/README.md <<'EOF'
# Claude Code adapter

Native Claude Code plugin packaging goes here after the generic agent package manager install path works.
EOF
cat > adapters/codex/README.md <<'EOF'
# Codex adapter

Native Codex plugin packaging goes here after the generic agent package manager install path works.
EOF
```

**Step 2: List files**

Run:

```bash
find . -maxdepth 3 -type f | sort
```

Expected: README, `.gitignore`, this plan, reference docs, and adapter README files are present.

**Step 3: Verify README describes distribution priority**

Run:

```bash
grep -n "Distribution priority\|agent package manager\|Claude Code\|Codex" README.md
```

Expected: README states package-manager installability is first and native Claude Code/Codex support comes later.

**Step 4: Commit**

```bash
git add README.md .gitignore docs/ adapters/
git commit -m "docs: clarify distribution-first implementation plan"
```

---

## Task 2: Create package metadata draft

**Objective:** Add package-manager-facing metadata before implementing platform-specific adapters.

**Files:**

- Create: `agent-package.json`
- Create: `docs/references/distribution-strategy.md`

**Step 1: Create `agent-package.json` draft**

Create a conservative metadata file that can be adapted to the final package-manager schema:

```json
{
  "name": "ai-native-founders-playbook",
  "version": "0.1.0",
  "description": "AI-native founder operating system based on Anthropic's Founder’s Playbook: pattern language, stage gates, and agent skills.",
  "license": "MIT",
  "type": "skill-pack",
  "skills": [
    "skills/idea-stage-validator",
    "skills/mvp-scope-architect",
    "skills/founder-bottleneck-auditor"
  ],
  "templates": "templates",
  "references": "docs/references",
  "adapters": {
    "claude-code": "adapters/claude-code",
    "codex": "adapters/codex"
  }
}
```

**Step 2: Create distribution strategy**

`docs/references/distribution-strategy.md` must state:

```text
1. First support: agent package manager install.
2. Generic skill pack must work before native adapters.
3. Claude Code native plugin comes after generic package validation.
4. Codex native plugin comes after generic package validation.
5. Native adapter specs must be checked against current upstream CLI/plugin behavior before implementation.
```

**Step 3: Verify**

Run:

```bash
grep -n "agent package manager\|Claude Code\|Codex\|generic skill pack" docs/references/distribution-strategy.md
python -m json.tool agent-package.json >/dev/null
```

Expected: distribution strategy contains the priority order and JSON parses.

**Step 4: Commit**

```bash
git add agent-package.json docs/references/distribution-strategy.md
git commit -m "docs: add package metadata draft"
```

---

## Task 3: Create source doctrine reference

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

## Task 4: Create pattern language reference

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

## Task 5: Create AI-native founder model reference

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

## Task 6: Implement `idea-stage-validator` as package-manager compatible skill

**Objective:** Create the first executable skill in a layout that can be installed by an agent package manager.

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
version: 0.1.0
license: MIT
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
git commit -m "feat: add package-compatible idea stage validator skill"
```

---

## Task 7: Implement `mvp-scope-architect` as package-manager compatible skill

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
version: 0.1.0
license: MIT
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
git commit -m "feat: add package-compatible mvp scope architect skill"
```

---

## Task 8: Implement `founder-bottleneck-auditor` as package-manager compatible skill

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
version: 0.1.0
license: MIT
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
git commit -m "feat: add package-compatible founder bottleneck auditor skill"
```

---

## Task 9: Validate package-manager installation path

**Objective:** Prove the repository can be installed or consumed through the first supported path before building native adapters.

**Files:**

- Create/modify: `docs/references/install.md`
- Modify if needed: `agent-package.json`
- Modify if needed: `README.md`

**Step 1: Document direct install path**

For Hermes, document the direct GitHub install command once the package entrypoint is finalized. Candidate commands to verify:

```bash
hermes skills install https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/idea-stage-validator/SKILL.md
hermes skills install https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/mvp-scope-architect/SKILL.md
hermes skills install https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/founder-bottleneck-auditor/SKILL.md
```

If the package manager supports multi-skill packages, replace individual installs with the package-level command.

**Step 2: Validate in a clean profile or temp Hermes home**

Run the install against a disposable profile/home, not the developer’s main skill directory.

Expected: all skills are discoverable after install.

**Step 3: Add install docs**

`docs/references/install.md` must include:

```text
- package-manager install path
- direct raw SKILL.md fallback
- verification command
- uninstall/update notes
```

**Step 4: Commit**

```bash
git add README.md agent-package.json docs/references/install.md
git commit -m "docs: add package-manager install path"
```

---

## Task 10: Add end-to-end example run

**Objective:** Demonstrate how the first three package-installed skills work together.

**Files:**

- Create: `docs/references/example-run.md`

**Step 1: Draft example flow**

Include:

```text
Install package
→ idea-stage-validator produces hypothesis and go/no-go
→ mvp-scope-architect produces MVP scope and context
→ founder-bottleneck-auditor is used at Launch readiness
```

**Step 2: Verify**

Run:

```bash
grep -n "Install package\|idea-stage-validator\|mvp-scope-architect\|founder-bottleneck-auditor" docs/references/example-run.md
```

Expected: installation and all three skills are connected.

**Step 3: Commit**

```bash
git add docs/references/example-run.md
git commit -m "docs: add package-installed example workflow run"
```

---

## Task 11: Research and implement Claude Code native adapter

**Objective:** After the generic package-manager install path works, add native Claude Code packaging.

**Files:**

- Modify: `adapters/claude-code/README.md`
- Create/modify depending on current Claude Code spec: `adapters/claude-code/*`
- Possibly create: `.claude/skills/*` mapping examples
- Possibly create: `.claude/commands/*` examples

**Step 1: Confirm current Claude Code plugin spec**

Run current CLI/docs inspection before writing the adapter:

```bash
claude --version
claude plugin --help || claude plugins --help
```

Expected: current native plugin commands and expected layout are known.

**Step 2: Map generic package to Claude Code**

Map:

```text
skills/*/SKILL.md → Claude Code native skill/plugin location
CLAUDE.md / rules integration → persistent project context
commands → optional workflow shortcuts
```

**Step 3: Add adapter docs and files**

The adapter must explain:

```text
- how to install into Claude Code
- how to invoke each workflow
- how generated artifacts map to CLAUDE.md / project files
- what remains generic vs Claude-specific
```

**Step 4: Verify**

Run the Claude Code plugin/skill discovery command specified by the current CLI.

**Step 5: Commit**

```bash
git add adapters/claude-code
git commit -m "feat: add Claude Code native adapter"
```

---

## Task 12: Research and implement Codex native adapter

**Objective:** After generic package-manager install works, add native Codex packaging or the closest supported native integration.

**Files:**

- Modify: `adapters/codex/README.md`
- Create/modify depending on current Codex spec: `adapters/codex/*`

**Step 1: Confirm current Codex plugin/extension spec**

Run current CLI/docs inspection before writing the adapter:

```bash
codex --version
codex --help
```

If Codex has no native plugin package format, document the supported fallback instead of pretending one exists.

**Step 2: Map generic package to Codex**

Map:

```text
skills/*/SKILL.md → Codex-readable instruction files or project docs
AGENTS.md → persistent project context
templates → generated artifacts
```

**Step 3: Add adapter docs and files**

The adapter must explain:

```text
- native install path if available
- fallback install path if no plugin format exists
- how to invoke workflows in Codex
- what remains generic vs Codex-specific
```

**Step 4: Verify**

Run the Codex discovery/help command or a documented smoke test.

**Step 5: Commit**

```bash
git add adapters/codex
git commit -m "feat: add Codex native adapter"
```

---

## Review checklist

Before executing implementation tasks beyond this initial plan:

- [ ] Package-manager installability is the first supported path.
- [ ] Native Claude Code/Codex support is not started until the generic package works.
- [ ] The project does not claim affiliation with Anthropic.
- [ ] The source PDF is not redistributed.
- [ ] The first three skills are enough to demonstrate the operating model.
- [ ] Every skill produces persistent artifacts.
- [ ] Every stage transition has a human gate.
- [ ] README clearly explains distribution priority, scope, and status.
- [ ] Native adapter specs are checked against current upstream CLI behavior before implementation.

---

## Execution handoff

Plan revised. Next implementation should start with package-manager installability: adapter placeholders, package metadata, distribution strategy, then the three generic skills. Claude Code and Codex native packaging are later milestones after the generic package can be installed and smoke-tested.
