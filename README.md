# Flexberry Claude Code Plugins

A [Claude Code](https://code.claude.com/docs/en/plugins) plugin marketplace from the Flexberry platform — a growing collection of plugins for working with Flexberry Stage YAML metadata and the `flexberry` CLI, from authoring metadata to generating running applications.

## Plugins

| Plugin | Description |
|---|---|
| [`flexberry-devkit`](./plugins/flexberry-devkit/README.md) | Author, validate, and scaffold Flexberry applications from Stage YAML metadata. Skills: `stage-yaml`, `validate-stage`, `scaffold-app`. |

Additional plugins may be added over time; each lives under `plugins/<name>/` with its own README and is listed in `.claude-plugin/marketplace.json`.

## Install

Add the marketplace, then install a plugin:

```
/plugin marketplace add Flexberry/flexberry-claude-plugins
/plugin install flexberry-devkit@flexberry-claude-plugins
```

## Prerequisites

- The **`flexberry` CLI** on `PATH` (`flexberry --version`) for skills that drive validation or code generation. See each plugin's README for its specific requirements.

## Repository layout

```
.claude-plugin/marketplace.json     marketplace manifest (lists all plugins)
plugins/<plugin>/                   one directory per plugin (skills, docs, manifest)
```

## License

MIT — see [LICENSE](./LICENSE).
