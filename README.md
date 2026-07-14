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

## Repository layout

This is a Claude Code plugin marketplace. The marketplace itself is defined by `.claude-plugin/marketplace.json`; each plugin lives in its own directory under `plugins/`.

```
flexberry-claude-plugins/
├── .claude-plugin/
│   └── marketplace.json            marketplace manifest — name, owner, and the plugins[] list
├── plugins/
│   └── flexberry-devkit/           one directory per plugin
│       ├── .claude-plugin/
│       │   └── plugin.json         plugin manifest — name, version, description, author, license
│       └── skills/
└── README.md                       this file — marketplace overview
```

To add a new plugin: create `plugins/<name>/` with a `.claude-plugin/plugin.json` and a `skills/` directory, then register it in `marketplace.json` via its `source` path (e.g. `"./plugins/<name>"`).

## License

MIT — see [LICENSE](./LICENSE).
