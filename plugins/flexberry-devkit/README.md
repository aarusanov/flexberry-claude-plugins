# flexberry-devkit

A [Claude Code](https://code.claude.com/docs/en/plugins) plugin that takes Flexberry Stage YAML metadata all the way to a running application. Three skills form one pipeline.

## Skills

### stage-yaml
Canonical reference for the Stage YAML / `.fdy` archive format. Use it whenever you read, edit, validate the format of, or generate Flexberry metadata — classes, associations, inheritances, realizations, diagrams, type-maps, and the omit-defaults / determinism rules.

### validate-stage
A compile-like fix→validate loop. Point it at a directory of Stage YAML; it drives the built `flexberry` application in validate-only mode, parses the report, loads the relevant schema from `stage-yaml`, applies fixes, and repeats until there are no Errors.

### scaffold-app
Generates a NextJS frontend + .NET backend application from scriban templates via the `flexberry` CLI's AppScaffolding pipeline. Orchestrates template download/extraction and scriban generation.

## Pipeline

```
stage-yaml       author / edit .fdy metadata
     ↓
validate-stage   fix→validate until 0 Errors
     ↓
scaffold-app     generate NextJS + .NET app
```

## Prerequisites

- The **`flexberry` CLI** installed and on `PATH` (`flexberry --version`). Required by `validate-stage` and `scaffold-app`.
- A configured stage source (`CrpLocalPath` / `YamlMetadataPath` / `ProjectId` + `OnlineCrpUrl`) for generation. `stage-yaml` needs none of this — only the files you are editing.

## License

MIT — see [LICENSE](./LICENSE).
