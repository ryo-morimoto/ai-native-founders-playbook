# Claude Code Manual Skill Install

Use this fallback only until the current Claude Code plugin package format is verified.

## Copy generic skills into Claude Code project skills

Run from the repository root of the target project:

```bash
mkdir -p .claude/skills
cp /path/to/ai-native-founders-playbook/skills/idea-stage-validator/SKILL.md \
  .claude/skills/idea-stage-validator.md
cp /path/to/ai-native-founders-playbook/skills/mvp-scope-architect/SKILL.md \
  .claude/skills/mvp-scope-architect.md
cp /path/to/ai-native-founders-playbook/skills/founder-bottleneck-auditor/SKILL.md \
  .claude/skills/founder-bottleneck-auditor.md
```

## Invocation examples

```text
Use idea-stage-validator to evaluate this startup idea before building: ...
Use mvp-scope-architect to turn this approved go/no-go decision into MVP scope.
Use founder-bottleneck-auditor to identify launch-readiness bottlenecks.
```

## Human gate

Do not automatically copy generated `agent-context.md` into `CLAUDE.md`. Review it first, then copy selected stable context only.
