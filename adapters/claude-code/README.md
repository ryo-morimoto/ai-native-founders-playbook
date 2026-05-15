# Claude Code adapter

This adapter documents how to use the generic AI-Native Founder’s Playbook skill pack from Claude Code after the agent package manager path works.

## Status

The generic package is the source of truth. Claude Code native packaging is a secondary adapter.

Current environment check:

```text
claude --version
# command not found

claude plugin --help
# command not found

claude plugins --help
# command not found
```

Because Claude Code is not installed in the execution environment used to build this adapter, this directory provides a conservative mapping and install guide rather than claiming a verified native plugin package.

## Intended native mapping

Claude Code can consume project-level skills/instructions through project files. The planned mapping is:

```text
skills/*/SKILL.md
  → .claude/skills/<skill-name>.md or current Claude Code plugin skill location

templates/*.md
  → project templates copied or referenced by the skills

docs/references/*.md
  → supporting reference docs for the plugin/skill package

agent-context.md artifacts
  → reviewed by a human before being copied into CLAUDE.md or .claude/rules/*.md
```

## Manual install fallback

Until the current `claude plugin` / `claude plugins` package format is verified, use this manual project-local install pattern:

```bash
mkdir -p .claude/skills
cp skills/idea-stage-validator/SKILL.md .claude/skills/idea-stage-validator.md
cp skills/mvp-scope-architect/SKILL.md .claude/skills/mvp-scope-architect.md
cp skills/founder-bottleneck-auditor/SKILL.md .claude/skills/founder-bottleneck-auditor.md
```

Then invoke in Claude Code with natural language:

```text
Use idea-stage-validator on this startup idea: ...
Use mvp-scope-architect on the approved go/no-go decision.
Use founder-bottleneck-auditor for launch readiness.
```

## Runtime context guidance

The generic skill pack may produce an `agent-context.md` artifact. Treat it as a reviewable draft, not an automatic memory write.

Only after human approval should relevant sections be copied into:

```text
CLAUDE.md
.claude/rules/*.md
```

## Future native plugin work

When Claude Code is available, re-run:

```bash
claude --version
claude plugin --help || claude plugins --help
```

Then update this adapter with the current package manifest, install command, and discovery/verification command.

## Verification

In an environment with Claude Code installed, verify that the native skill/plugin discovery command lists the three workflows:

```text
idea-stage-validator
mvp-scope-architect
founder-bottleneck-auditor
```

Do not mark the native Claude Code adapter as fully verified until that smoke test passes.
