# Restore this pack

This repository is an installation guide. Install the skills from their original sources; there are no bundled skill copies or custom installer. Follow the user's requested skills, scope, and target agents.

## Sources

| Source | Selected skills |
| --- | --- |
| [zhsama/skills](https://github.com/zhsama/skills) | All skills under `skills/`, or the subset requested by the user. |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ponytail` only. |

Resolve skill names from the sources at installation time. Do not automatically add other skills, plugins, hooks, or integrations shipped by an upstream repository. The pack follows upstream updates rather than preserving historical versions.

## Install

Use the [skills CLI](https://github.com/vercel-labs/skills), verified here with version 1.7.6 and Node.js 22.20 or later. Git is needed for repository sources. Read the personal repository's [agent guide](https://github.com/zhsama/skills/blob/main/AGENTS.md) for capability requirements, existing local changes, and installation details.

For a full global Codex installation:

```sh
npx skills add zhsama/skills -g -a codex --skill '*' -y
npx skills add DietrichGebert/ponytail -g -a codex --skill ponytail -y
```

For the subset shown in README:

```sh
npx skills add zhsama/skills -g -a codex --skill git-workflow simplified -y
npx skills add DietrichGebert/ponytail -g -a codex --skill ponytail -y
```

For another subset, group the requested names by source and install only those names. Use `npx skills add <source> --list` when a name is uncertain. Report missing names or failed sources; do not silently substitute a different skill or claim a partial restore is complete.

Replace `-a codex` with the requested agent names, for example `-a codex cursor`. Omit `-g` and run from the target project for a project installation. Do not use `--all`, which also selects every agent. CLI 1.7.6 installs both Codex and Cursor into the shared `~/.agents/skills` directory; `--copy` does not isolate these targets. It provides independent copies for agents with dedicated directories, such as Claude Code. Check actual destinations against the requested isolation requirements.

Check existing installations before replacing them and preserve local customizations. Keep temporary checkouts, logs, and backups in an ignored project-scoped `.local/` directory. The `-y` examples assume the user has already authorized the requested installation.

## Global instructions

When requested, restore [zhsama/skills/rules/AGENTS.md](https://github.com/zhsama/skills/blob/main/rules/AGENTS.md) from the same source revision used for the personal skills. Follow the [global-instruction procedure](https://github.com/zhsama/skills/blob/main/AGENTS.md#global-instructions) there, including handling existing changes and Codex's `AGENTS.override.md` precedence.

For Codex, the destination is `AGENTS.md` inside `CODEX_HOME`, or `~/.codex/AGENTS.md` by default. Never install this pack's guide or the personal repository's root guide as the global preferences. A selected-skills request does not change global instructions unless the user also asks for them.

## Updates and verification

Rerun the applicable scoped installation commands to refresh this pack, or update only the requested installed names with `npx skills update -g <names...>`. Do not update unrelated global skills. Refresh global instructions separately; skill updates do not restore them.

Use `npx skills list -g -a codex` for the global Codex example, adjusting scope and agent filters as needed. Verify installed files, referenced resources, source records, and the final global-rule content. Check that selected-skills installs did not add other upstream skills. Report failures and any remaining tool or account setup.

## Maintaining this repository

Keep only the source selection and installation guidance here. Maintain personal skills and global rules in `zhsama/skills`, and get Ponytail directly from its upstream. Keep README short. Do not add copied skills, global-rule snapshots, an npm package, or an installer script.
