# Contributing to flexberry-claude-plugins

This repository is a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). It contains **one plugin**, `flexberry-devkit`, which packages three skills.

## Layout

```
.claude-plugin/marketplace.json                 # marketplace manifest (lists plugins)
plugins/flexberry-devkit/
  .claude-plugin/plugin.json                    # plugin manifest
  skills/<skill>/SKILL.md                       # a skill = a directory with SKILL.md
  skills/<skill>/{references,assets}/           # optional bundled material
  CLAUDE.md                                      # plugin memory (loads when plugin enabled)
  README.md
README.md  CLAUDE.md  AGENTS.md  LICENSE  .gitignore   # repo-level
```

## Skills

A skill is a directory containing a `SKILL.md` with YAML frontmatter:

```yaml
---
name: stage-yaml          # MUST equal the directory name
description: >
  Use when ...             # drives auto-invocation; be specific
---
# Title
...
```

Optional subdirectories, all **inside the skill directory** (Claude Code convention — see `anthropics/claude-plugins-official`):
- `references/` — reference docs the skill loads on demand
- `assets/` — supporting files (examples, templates)
- `scripts/` — executable helpers

## Conventions

- **Language:** all documentation and skill prose in English.
- **Skill names:** kebab-case; the `name:` field MUST equal the directory name.
- **Cross-skill references:** use sibling-relative paths (`../<sibling-skill>/references/file.md`), never hardcoded `.claude/skills/...` paths — those assume a project-level install that does not hold for plugins.
- **YAML examples:** UTF-8 **without BOM**, **LF** line endings, **camelCase** keys (matches the `.fdy` determinism rules in `stage-yaml`).

## Adding / editing a skill

1. Create `plugins/flexberry-devkit/skills/<new-skill>/SKILL.md` (directory name = `name:`).
2. Add `references/` / `assets/` **inside** the skill if needed.
3. If the skill references a sibling, use `../<sibling>/...`.
4. Update `plugins/flexberry-devkit/README.md` if the workflow changes.

## Validation before commit

1. Both manifests parse as JSON: `python -m json.tool .claude-plugin/marketplace.json` and `... plugin.json`.
2. No stale names inside the shipped plugin — this returns nothing:
   `grep -rn "flexberry-stage-yaml\|flexberry-validate-stage\|flexberry-appscaffolding\|\.claude/skills/flexberry-" plugins/`
3. Each skill directory name equals its `name:` frontmatter value.
4. `claude plugin validate .` (if the Claude Code CLI is available) passes on `marketplace.json`.

## Manifests

`marketplace.json` lists plugins; local plugins use a **string** `source` (e.g. `"source": "./plugins/flexberry-devkit"`). The object form is only for remote git/url sources. `plugin.json` carries the fields Claude Code shows in the marketplace listing (name, description, version, author, license, keywords).
