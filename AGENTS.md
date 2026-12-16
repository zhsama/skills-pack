# Restore this pack

This repository is an installation guide. Install the skills from their original sources; there are no bundled skill copies or custom installer. Follow the user's requested skills, scope, and target agents.

## Sources

| Source | Selection |
| --- | --- |
| [zhsama/skills](https://github.com/zhsama/skills) (`skills/shared/`) | All shared cross-agent skills, or the subset requested by the user. |
| [zhsama/skills](https://github.com/zhsama/skills) (`plugins/codex-tools/`) | Codex-only plugin `codex-tools@zhsama-skills` (`agent-conversation-coordination` and `codex-downgrade`), for Codex only. |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ponytail` only. |

Resolve skill names from the sources at installation time. Install only the skills and Codex plugin listed above; do not automatically add unlisted skills, plugins, hooks, or integrations shipped by an upstream repository. The pack follows upstream updates rather than preserving historical versions.

## Install

Use the [skills CLI](https://github.com/vercel-labs/skills) (requires Node.js 22.20 or later, and Git for repository sources) for cross-agent skills, and Codex's native `codex plugin` CLI for Codex-only workflows. Read the personal repository's [agent guide](https://github.com/zhsama/skills/blob/main/AGENTS.md) for capability requirements, existing local changes, and detailed migration notes.

For a full global Codex installation:

```sh
npx skills add zhsama/skills -g -a codex --skill '*' -y
npx skills add DietrichGebert/ponytail -g -a codex --skill ponytail -y
codex plugin marketplace add zhsama/skills
codex plugin add codex-tools@zhsama-skills
```

- `npx skills add zhsama/skills` discovers only the shared cross-agent skills under `skills/shared/` and skips `plugins/`.
- `agent-conversation-coordination` and `codex-downgrade` are packaged as the Codex-only plugin `codex-tools@zhsama-skills` so they stay isolated under `${CODEX_HOME:-$HOME/.codex}/plugins/` instead of `~/.agents/skills/`. Do not install them via `npx skills`, and skip the `codex plugin` commands when targeting non-Codex agents or installing an unrelated skill subset.
- Codex invokes plugin skills with the plugin namespace: `$codex-tools:agent-conversation-coordination` and `$codex-tools:codex-downgrade`.

For the cross-agent subset shown in README:

```sh
npx skills add zhsama/skills -g -a codex --skill git-workflow simplified -y
npx skills add DietrichGebert/ponytail -g -a codex --skill ponytail -y
```

For another subset, group the requested names by source and install only those names (use the `codex plugin` commands above if `agent-conversation-coordination` or `codex-downgrade` is requested for Codex). Use `npx skills add <source> --list` when a shared skill name is uncertain. Report missing names or failed sources; do not silently substitute a different skill or claim a partial restore is complete.

Replace `-a codex` with the requested agent names, for example `-a codex cursor`. Omit `-g` and run from the target project for a project installation. Do not use `--all`, which also selects every agent. `npx skills` installs Codex into the canonical `~/.agents/skills` directory, even with `--copy`; other agents can share its contents through their own discovery or links. Check actual destinations against the requested isolation requirements.

Check existing installations before replacing them and preserve local customizations. Keep temporary checkouts, logs, and backups in an ignored project-scoped `.local/` directory. The `-y` examples assume the user has already authorized the requested installation.

## Global instructions

When requested, restore [zhsama/skills/rules/AGENTS.md](https://github.com/zhsama/skills/blob/main/rules/AGENTS.md) from the same source revision used for the personal skills. Follow the [global-instruction procedure](https://github.com/zhsama/skills/blob/main/AGENTS.md#global-instructions) there, including handling existing changes and Codex's `AGENTS.override.md` precedence.

For Codex, the destination is `AGENTS.md` inside `CODEX_HOME`, or `~/.codex/AGENTS.md` by default. Never install this pack's guide or the personal repository's root guide as the global preferences. A selected-skills request does not change global instructions unless the user also asks for them.

## Updates and verification

Rerun the applicable scoped `npx skills add` commands to refresh shared skills, or update only the requested installed names with `npx skills update -g <names...>`. Do not update unrelated global skills. Refresh global instructions separately; skill updates do not restore them.

To update the Codex-only plugin from its Git marketplace:

```sh
codex plugin marketplace upgrade zhsama-skills
```

If `agent-conversation-coordination` or `codex-downgrade` was previously installed into `~/.agents/skills/` via `npx skills`, remove the legacy shared copies after installing `codex-tools@zhsama-skills`:

```sh
npx skills remove -g agent-conversation-coordination codex-downgrade -y
```

Verify the global Codex installation:

```sh
npx skills list -g -a codex
codex plugin list --marketplace zhsama-skills
```

Adjust scope and agent filters for project or non-Codex installs. Verify installed files, referenced resources, source records, and the final global-rule content. For Codex, confirm `codex-tools@zhsama-skills` is installed and enabled and that no stale copies of `agent-conversation-coordination` or `codex-downgrade` remain under `~/.agents/skills/`. Check that selected-skills installs did not add other upstream skills. Report failures and any remaining tool or account setup.

## Maintaining this repository

Keep only the source selection and installation guidance here. Maintain personal skills and global rules in `zhsama/skills`, and get Ponytail directly from its upstream. Keep README short. Do not add copied skills, global-rule snapshots, an npm package, or an installer script.
