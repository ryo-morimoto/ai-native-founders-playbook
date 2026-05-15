# Distribution Strategy

The first supported distribution path for this project is agent package manager installation.

## Priority order

```text
1. Agent package manager install
2. Generic runnable skill pack
3. Claude Code native plugin packaging
4. Codex native plugin packaging
```

## Rationale

The project should be usable as a generic agent skill pack before optimizing for any single runtime. This keeps the playbook model portable and prevents early adapter-specific decisions from distorting the core workflow design.

## First support: agent package manager

The first release should support installation through an agent package manager, with direct raw `SKILL.md` install as a fallback if package-level installation is not yet supported.

For Hermes, the known fallback shape is:

```bash
hermes skills install https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/idea-stage-validator/SKILL.md
```

Equivalent commands should exist for each skill until a package-level install path is finalized.

## Generic skill pack requirements

Before native adapters, the repository needs:

- package metadata,
- install docs,
- skill directories with valid `SKILL.md` frontmatter,
- reusable templates,
- reference docs,
- smoke-test instructions.

## Native adapters

Claude Code and Codex native integration should come after the generic package works.

Before implementing either adapter, check the current upstream CLI/plugin behavior rather than assuming a stale package format.

### Claude Code

Planned adapter location:

```text
adapters/claude-code/
```

The adapter should map generic skills into Claude Code’s current native plugin/skill layout and document how workflows interact with `CLAUDE.md`, project rules, slash commands, or plugin manifests if supported.

### Codex

Planned adapter location:

```text
adapters/codex/
```

If Codex does not expose a native plugin package format, the adapter should document the closest supported fallback using `AGENTS.md`, project instructions, and the generic skill pack instead of pretending native plugin support exists.
