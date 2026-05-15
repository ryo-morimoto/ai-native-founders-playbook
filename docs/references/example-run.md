# Example Run

This example shows the intended end-to-end flow after installing the package through the agent package manager path.

## 0. Install package

Initial Hermes install path:

```bash
hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/idea-stage-validator/SKILL.md
hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/mvp-scope-architect/SKILL.md
hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/founder-bottleneck-auditor/SKILL.md
```

Verify:

```bash
hermes skills list
```

## 1. Idea validation

User prompt:

```text
Use idea-stage-validator on this AI-native startup idea: [idea].
```

Expected flow:

```text
Install package
→ idea-stage-validator produces hypothesis and go/no-go
```

Expected artifacts:

- `problem-hypothesis.md`
- `customer-discovery-plan.md`
- `go-no-go-decision.md`

Human gate:

- Founder chooses `go`, `revise`, `pause`, or `stop`.
- Do not run MVP scoping until the founder approves `go`.

## 2. MVP scoping

User prompt:

```text
Use mvp-scope-architect on the approved go/no-go decision and customer discovery evidence.
```

Expected flow:

```text
→ mvp-scope-architect produces MVP scope and context
```

Expected artifacts:

- `mvp-scope.md`
- `feature-change-policy.md`
- `architecture-principles.md`
- `agent-context.md`

Human gate:

- Founder approves evidence objective, scope, non-goals, feature amendment criteria, and architecture constraints.

## 3. Founder bottleneck audit

User prompt:

```text
Use founder-bottleneck-auditor to prepare launch-readiness operations for this product.
```

Expected flow:

```text
→ founder-bottleneck-auditor is used at Launch readiness
```

Expected artifacts:

- `founder-bottleneck-map.md`
- `workflow-spec.md`
- `delegation-plan.md`

Human gate:

- Founder confirms what can be automated, delegated, AI-with-review, or founder-only.

## Full flow

```text
Install package
→ idea-stage-validator produces hypothesis and go/no-go
→ human approves go
→ mvp-scope-architect produces MVP scope and context
→ human approves MVP scope
→ build/measure MVP
→ founder-bottleneck-auditor is used at Launch readiness
→ human approves operational delegation and automation boundaries
```

## Success criteria

- The package installs through the agent package manager path.
- The user can invoke each skill by name.
- Every skill produces persistent artifacts.
- Every stage transition has a human gate.
- The workflow preserves the distribution priority: generic package first, native Claude Code/Codex adapters later.
