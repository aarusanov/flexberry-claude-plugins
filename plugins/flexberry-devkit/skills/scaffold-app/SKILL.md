---
name: scaffold-app
description: >
  Use when generating a Flexberry application from scriban templates via the
  AppScaffolding pipeline (NextJS frontend + .NET backend). Drives the
  installed `flexberry` CLI: ensures the two default template NuGets
  (NewPlatform.Flexberry.AppScaffolding.Templates.NextJS / .DotNet) are
  downloaded and extracted into the `tmp` folder, enables the AppScaffolding
  section in GenConfig.fdg, and runs generation. Assumes the stage source
  (CrpLocalPath / YamlMetadataPath / ProjectId+OnlineCrpUrl) is already
  configured — this skill does not set up the stage.
---

# scaffold-app

Generate a Flexberry application from scriban templates through the **AppScaffolding** pipeline: a NextJS frontend and a .NET backend, produced from two template NuGet packages.

The `flexberry` CLI does all the heavy lifting (downloading packages, extracting templates, running scriban generation). This skill orchestrates it: it does **not** download or generate anything itself.

## When to use

- The user wants to generate / scaffold / bootstrap a Flexberry application from templates.
- The user asks to "run AppScaffolding", "generate frontend and backend from templates", "download the Flexberry templates", or "init from template".
- A stage is configured and you need to turn it into a running application skeleton.

Do **not** use this skill to author or validate Stage YAML metadata — that is `flexberry-stage-yaml` / `flexberry-validate-stage`.

## Prerequisites

1. **`flexberry` CLI installed** and on PATH. Verify with `flexberry --version`. If missing, stop and tell the user to install it — do not build from source.
2. **Stage source configured** in a `GenConfig.fdg` (see Step 1b). This skill does not set up the stage.

## The procedure

Run all steps from the directory that contains `GenConfig.fdg`, so relative paths (`tmp`, `src`) resolve there.

### Step 0 — Verify the `flexberry` CLI

```bash
flexberry --version
```

If the command is not found, stop and instruct the user to install the `flexberry` CLI. Do not mention building or source paths.

### Step 1 — Locate or create `GenConfig.fdg`

- If a `GenConfig.fdg` (or any `*.fdg`) exists in the current directory, use it.
- Otherwise generate a sample:

```bash
flexberry --sample-gen-config
```

This writes `SampleGenConfig.fdg`. Work with it (rename to `GenConfig.fdg` if you like).

### Step 1b — Verify the stage source

Read the `GenConfig.fdg`. Exactly one of these must hold:

- `CrpLocalPath` is non-null **and** the file exists, **or**
- `YamlMetadataPath` is non-null **and** the directory exists, **or**
- `ProjectId` is not all-zeros **and** `OnlineCrpUrl` is non-empty **and** `CrpLocalPath` is null.

If none holds, **stop** and tell the user to configure a stage source. Do not configure it yourself. If more than one holds, warn about ambiguity but continue.

### Step 2 — Enable the AppScaffolding section

In `GenConfig.fdg`, set the `GenerationItems.AppScaffolding` block to:

```json
"AppScaffolding": {
  "InitFromTemplate": true,
  "TemplateDirectoryPath": ".\\tmp",
  "ScribanLoopLimit": 0
}
```

If the section is missing, add it. If present, update the three fields.

### Step 3 — Prepare the `tmp` folder

**Create `./tmp` if it does not exist — this is mandatory.** `flexberry` only runs AppScaffolding when the `TemplateDirectoryPath` directory exists; if it is missing, AppScaffolding is **silently skipped** (generation still exits `0` and produces backend/SQL/metadata, but no `frontend`/`backend`, logging `Неверный путь ... до папки шаблонами`). **Do not clear `./tmp` by default** — `flexberry` reuses already-downloaded templates (idempotent re-runs). Clear `./tmp` only when the user explicitly asks to re-download.

### Step 4 — Run generation

```bash
flexberry GenConfig.fdg
```

(Use the filename identified in Step 1 — `GenConfig.fdg` or `SampleGenConfig.fdg`.)

With `InitFromTemplate=true` and an empty `tmp`, `flexberry` downloads the two default packages (baked into its config as `DefaultTemplates`) from nuget.org, extracts their `content/` into `tmp`, then runs scriban generation.

### Step 5 — Parse output and report

Read the exit code (`0` = success) and the tail of the log. Look for these markers:

- `Package {name} not found in source` / `Failed to download package` — download failure (network or registry; packages are on nuget.org).
- `no template files found` — the package has no `content/`.
- `ERROR` lines / exception traces — generation errors (template or stage problems; this skill does not fix them).

On success, the generated app is at:

- `./src/frontend` — NextJS application.
- `./src/backend` — .NET solution with a WebApi project.
- `./src/SQL` — `PostgreSql.create.sql` and migrations.

Report these paths and the next steps for the user: create a PostgreSQL DB from `./src/SQL/PostgreSql.create.sql`, set the connection string in the backend's `appsettings.json`, and run frontend/backend locally.

## Edge cases

| Situation | Handling |
|---|---|
| `flexberry` CLI not installed | Stop, tell user to install it. No build, no source paths. |
| `tmp` non-empty on re-run | Expected — `flexberry` reuses templates. Clear only on explicit request. |
| `tmp` folder missing | AppScaffolding is silently skipped — generation exits `0` but no `frontend`/`backend` are produced (log: `Неверный путь ... до папки шаблонами`). Always run Step 3 to create it. |
| Template did not update after a version bump | Cache in `tmp`. Fix: clear `tmp`, or `flexberry GenConfig.fdg --update-app-scaffolding-template <name>` (clears and re-extracts). |
| Download failure | Surface the `Package ... not found` / `Failed to download` lines. In closed environments the Flexberry registry may be required — that is the tool's `NugetURL` setting, not this skill. |
| Generation errors | Report exit code and key error lines. Do not auto-fix (template/stage issues, out of scope). |
| `AppScaffolding` section absent | Add it; if present, update fields. |
| Other `GenerationItems` enabled | `flexberry` runs all enabled items; this skill only ensures AppScaffolding is among them. |

## Optional: pin a version or use a custom package

- Add a specific package/version: `flexberry GenConfig.fdg --init-app-scaffolding-template <name[@version]>`.
- Replace (clear + re-extract): `flexberry GenConfig.fdg --update-app-scaffolding-template <name[@version]>`.

> These flags require the `AppScaffolding` section to be enabled first (Step 2) and only fetch templates — they do **not** run generation. A cold run without Step 2 exits `0` and prints `Command canceled, invalid data in FDG`, which looks like success but did nothing.

See `references/cli-and-config.md` for the full field and flag reference.

## Out of scope

- Building `flexberry` (assumed installed as a CLI).
- Configuring the stage source.
- Fixing generation errors (template/stage defects).
- Running the generated application (DB creation, `appsettings.json`, launching frontend/backend) — only pointed at, not performed.