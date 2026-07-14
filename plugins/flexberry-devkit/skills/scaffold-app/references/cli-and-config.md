# CLI and config reference — flexberry-appscaffolding

Reference for the `GenConfig.fdg` AppScaffolding section, `flexberry` CLI flags, and output layout. Used by the `flexberry-appscaffolding` skill.

## AppScaffolding section in GenConfig.fdg

Lives under `GenerationItems`:

```json
"GenerationItems": {
  "AppScaffolding": {
    "InitFromTemplate": false,
    "TemplateDirectoryPath": ".\\tmp",
    "ScribanLoopLimit": 0
  }
}
```

| Field | Type | Meaning |
|---|---|---|
| `InitFromTemplate` | bool | `true` enables template-based generation. When `true` and the directory at `TemplateDirectoryPath` is empty, `flexberry` downloads the default template packages before generating. |
| `TemplateDirectoryPath` | string | Directory holding the extracted scriban templates. Relative paths resolve against the working directory `flexberry` runs in. Default `".\\tmp"`. |
| `ScribanLoopLimit` | int | Max iterations for scriban loops. `0` = no limit. |

## Default template packages

Baked into the `flexberry` tool config as `DefaultTemplates`:

- `NewPlatform.Flexberry.AppScaffolding.Templates.NextJS` — frontend (NextJS) templates + `create-app.sh` / `create-app.ps1` init scripts.
- `NewPlatform.Flexberry.AppScaffolding.Templates.DotNet` — backend (.NET solution + WebApi) templates.

Downloaded from the tool's `NugetURL` (nuget.org). Their `content/` folder is extracted into `TemplateDirectoryPath`.

## CLI flags

| Flag | Effect |
|---|---|
| `flexberry --version` | Print version. Used to verify the CLI is installed. |
| `flexberry --sample-gen-config` | Write `SampleGenConfig.fdg` in the current directory. |
| `flexberry GenConfig.fdg` | Run generation per the config. |
| `flexberry GenConfig.fdg --init-app-scaffolding-template <name[@version]>` | Download and extract a specific template package into `TemplateDirectoryPath` (adds to existing contents; does not clear). |
| `flexberry GenConfig.fdg --update-app-scaffolding-template <name[@version]>` | Clear `TemplateDirectoryPath`, then download and extract the named package. |

`name[@version]` — omit the version to take the latest available.

## Output layout

After a successful run (relative to `GenPath`, default `".\\src"`):

```
./tmp/                       # extracted scriban templates (frontend + backend)
./src/frontend/              # generated NextJS application (package.json, ...)
./src/backend/               # generated .NET solution (.sln, WebApi .csproj)
./src/SQL/                   # PostgreSql.create.sql + migrations
```

Template file/folder names may contain `__placeholders__` (e.g. `__productName__`) that `flexberry` substitutes from the stage. Names encoding multiple values (e.g. `listForms`) produce one file per value.

## Idempotency

- `flexberry` downloads default templates **only when the directory at `TemplateDirectoryPath` is empty**. Re-runs reuse the cached templates.
- To force re-download: clear `TemplateDirectoryPath`, or use `--update-app-scaffolding-template`.

## Error markers

When parsing generation output, look for:

- `Package {name} not found in source {url}.` — package missing from the registry.
- `Failed to download package {name} {version} from {url}.` — network/registry error.
- `Error: no template files found in {name} package (no content/).` — package has no `content/`.
- Exception traces / `ERROR` lines — generation failures (template or stage defects).