# Codex Fallback Install

Use this fallback if the current Codex CLI has no native plugin or extension package format.

## Copy generic skills

Run from the repository root of the target project:

```bash
mkdir -p codex-skills
cp /path/to/ai-native-founders-playbook/skills/idea-stage-validator/SKILL.md \
  codex-skills/idea-stage-validator.md
cp /path/to/ai-native-founders-playbook/skills/mvp-scope-architect/SKILL.md \
  codex-skills/mvp-scope-architect.md
cp /path/to/ai-native-founders-playbook/skills/founder-bottleneck-auditor/SKILL.md \
  codex-skills/founder-bottleneck-auditor.md
```

## Add AGENTS.md pointers

```md
# AI-Native Founder Playbook Workflows

Use the files under `codex-skills/` when the user asks for AI-native founder playbook workflows.

- Idea validation: `codex-skills/idea-stage-validator.md`
- MVP scoping: `codex-skills/mvp-scope-architect.md`
- Founder bottleneck audit: `codex-skills/founder-bottleneck-auditor.md`

Human approval is required before moving between stage gates.
```

## Smoke test prompt

```text
Read codex-skills/idea-stage-validator.md and summarize the required outputs for a new startup idea.
```
