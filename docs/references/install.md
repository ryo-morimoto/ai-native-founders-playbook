# Install

The first supported distribution path is agent package manager installation. For the initial implementation, Hermes direct `SKILL.md` URL installation is the verified package-manager path.

## Package-manager install path

Install each skill from GitHub raw URLs:

```bash
hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/idea-stage-validator/SKILL.md

hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/mvp-scope-architect/SKILL.md

hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/founder-bottleneck-auditor/SKILL.md
```

Until package-level multi-skill install is available, the direct raw `SKILL.md` fallback is the canonical install path.

## Verification command

```bash
hermes skills list
```

Expected: all three skills appear as enabled:

```text
idea-stage-validator
mvp-scope-architect
founder-bottleneck-auditor
```

Note: terminal tables may truncate long skill names visually; if needed, inspect the installed skill directory under the configured `HERMES_HOME`.

## Clean-profile smoke test

Use a disposable `HERMES_HOME` to avoid modifying the developer's main skill directory:

```bash
TMP_HERMES_HOME=$(mktemp -d)
HERMES_HOME="$TMP_HERMES_HOME" hermes skills install --yes --category ai-native-founders-playbook \
  https://raw.githubusercontent.com/ryo-morimoto/ai-native-founders-playbook/main/skills/idea-stage-validator/SKILL.md
HERMES_HOME="$TMP_HERMES_HOME" hermes skills list
rm -rf "$TMP_HERMES_HOME"
```

## Update notes

Re-run the same install commands with the current URLs after a release changes. If Hermes reports that the skill already exists, uninstall first or use the package-manager update command when available.

## Uninstall notes

```bash
hermes skills uninstall idea-stage-validator
hermes skills uninstall mvp-scope-architect
hermes skills uninstall founder-bottleneck-auditor
```

If installed under a custom category, inspect `hermes skills list` first and uninstall by the displayed skill name.

## Future package-level install

`agent-package.json` is included as conservative package metadata. When Hermes or another agent package manager supports package-level multi-skill installation from a repository manifest, this document should be updated to prefer the package-level command over individual raw `SKILL.md` installs.
