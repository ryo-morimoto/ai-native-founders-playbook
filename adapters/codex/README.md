# Codex adapter

This adapter documents how to use the generic AI-Native Founder’s Playbook skill pack from Codex after the agent package manager path works.

## Status

The generic package is the source of truth. Codex native packaging is a secondary adapter.

Current environment check:

```text
codex --version
# command not found

codex --help
# command not found
```

Because Codex is not installed in the execution environment used to build this adapter, this directory provides a conservative mapping and fallback install guide rather than claiming a verified native plugin package.

## Native plugin support

If Codex exposes a native plugin or extension package format in the target environment, map the generic package into that format only after confirming the current CLI behavior with:

```bash
codex --version
codex --help
```

If no native plugin format exists, use the fallback below.

## Fallback mapping

```text
skills/*/SKILL.md
  → Codex-readable project instruction files or referenced prompt files

AGENTS.md
  → project-level persistent context and workflow invocation notes

templates/*.md
  → generated artifact templates

docs/references/*.md
  → supporting source doctrine, model, install, and example-run docs
```

## Manual install fallback

Copy the generic skills into a `codex-skills/` directory or another project docs location that Codex can read:

```bash
mkdir -p codex-skills
cp skills/idea-stage-validator/SKILL.md codex-skills/idea-stage-validator.md
cp skills/mvp-scope-architect/SKILL.md codex-skills/mvp-scope-architect.md
cp skills/founder-bottleneck-auditor/SKILL.md codex-skills/founder-bottleneck-auditor.md
```

Add an `AGENTS.md` section in the target project that points Codex to these files:

```md
# AI-Native Founder Playbook Workflows

Use these workflow files when requested:

- `codex-skills/idea-stage-validator.md`
- `codex-skills/mvp-scope-architect.md`
- `codex-skills/founder-bottleneck-auditor.md`

Do not add features before the relevant human gate is approved.
```

## Invocation examples

```text
Use codex-skills/idea-stage-validator.md to evaluate this startup idea before building: ...
Use codex-skills/mvp-scope-architect.md to define the MVP evidence machine.
Use codex-skills/founder-bottleneck-auditor.md to audit founder-routed launch operations.
```

## Human gate

Generated artifacts are drafts. Do not automatically write to `AGENTS.md` or other persistent runtime context files unless the human approves the specific content.

## Future native adapter work

When Codex is available, update this adapter with:

- native install path if one exists,
- fallback install path if no plugin format exists,
- how to invoke workflows in Codex,
- what remains generic vs. Codex-specific,
- a documented smoke test.

## Verification

In an environment with Codex installed, run the Codex discovery/help command or a smoke test that confirms Codex can read and apply the three workflow files.
