# Flexberry Claude Code Plugins

A [Claude Code](https://code.claude.com/docs/en/plugins) plugin marketplace from the Flexberry platform. It ships **`flexberry-devkit`** — a toolkit that takes Flexberry Stage YAML metadata all the way to a running application.

## Plugin: `flexberry-devkit`

Three skills that form the Flexberry development pipeline:

| Skill | What it does |
|---|---|
| `stage-yaml` | Canonical reference for the Stage YAML / `.fdy` format. Read, edit, validate the format of, and generate Flexberry metadata. |
| `validate-stage` | Compile-like fix→validate loop that drives a directory of Stage YAML to zero errors. |
| `scaffold-app` | Generate a NextJS frontend + .NET backend application from a configured stage via the `flexberry` CLI. |

Pipeline: **stage-yaml → validate-stage → scaffold-app**.

## Prerequisites

- The **`flexberry` CLI** installed and on `PATH` (`flexberry --version`). Required by `validate-stage` and `scaffold-app`.
- `stage-yaml` needs only the files you are editing — no CLI.

## Install

```
/plugin marketplace add Flexberry/flexberry-claude-plugins
/plugin install flexberry-devkit@flexberry-claude-plugins
```

See the plugin's own [README](./plugins/flexberry-devkit/README.md) for skill-by-skill detail.

## Repository layout

```
.claude-plugin/marketplace.json     marketplace manifest
plugins/flexberry-devkit/           the plugin (skills + docs + manifest)
```

Contributing guidance for this repo lives in [`CLAUDE.md`](./CLAUDE.md).

## License

MIT — see [LICENSE](./LICENSE).
