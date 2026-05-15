# AI-Native Founder’s Playbook

An agent-plugin / skill-pack design project based on Anthropic’s *The Founder’s Playbook: Building an AI-Native Startup*.

This repository is an early public working area for turning the playbook into a reusable **AI-native founder operating system**: pattern language, lifecycle model, stage gates, and executable agent skills.

## Distribution priority

The first supported path is **agent package manager installability**.

That means the repository should become installable as a package/skill pack before it grows platform-specific integrations. Native support for Claude Code plugins and Codex plugins comes after the package-manager path works.

```text
Phase 1: agent package manager install
Phase 2: runnable generic skill pack
Phase 3: Claude Code native plugin packaging
Phase 4: Codex native plugin packaging
```

## Core thesis

AI-native startups shift the founder bottleneck from execution to judgment.

The plugin should therefore help founders decide:

- what not to build yet,
- what evidence is required before building,
- how to keep AI-assisted building scoped and legible,
- when traction is real vs. misleading,
- how to replace founder attention with documented workflows,
- how to compound domain knowledge, data, and workflow integration into a moat.

## Initial scope

The first implementation targets three high-leverage workflows:

1. `idea-stage-validator` — prevents premature building before evidence.
2. `mvp-scope-architect` — creates MVP scope, non-goals, feature gates, and persistent AI context.
3. `founder-bottleneck-auditor` — converts founder-held operations into automatable/delegatable workflows.

## Planned structure

```text
.
├── README.md
├── agent-package.json              # package-manager metadata, once finalized
├── docs/
│   ├── plans/
│   └── references/
├── skills/
│   ├── idea-stage-validator/
│   ├── mvp-scope-architect/
│   └── founder-bottleneck-auditor/
├── templates/
└── adapters/
    ├── claude-code/                # later native Claude Code plugin packaging
    └── codex/                      # later native Codex packaging
```

## Install

Initial package-manager support uses direct Hermes skill installation from raw `SKILL.md` URLs. See [`docs/references/install.md`](docs/references/install.md).

```bash
hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/idea-stage-validator/SKILL.md
```

Repeat for the three core skills until package-level multi-skill installation is available.

## Source

- Anthropic, *The Founder’s Playbook: Building an AI-Native Startup*.

This repository does not redistribute the source PDF; it contains an independently written operationalization plan and derived implementation artifacts.

## Status

Initial planning stage. Current plan: make the package installable through an agent package manager first, then add native Claude Code and Codex packaging once the generic skill pack works.
