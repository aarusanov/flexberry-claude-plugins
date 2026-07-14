---
name: validate-stage
description: >
  Use when validating or fixing Flexberry Stage YAML metadata (a directory of
  .yml files). Drives a compile-like fix→validate loop by running the built
  `flexberry` application with a `.fdg` config (`GenerationItems.Validate=true`
  + `YamlMetadataPath`) until no Errors remain. Applies after AI-generated or
  hand-edited YAML, before generation. Not for authoring new metadata from
  scratch — use the flexberry-stage-yaml skill for that.
---

# validate-stage

Drive a Flexberry Stage YAML directory to an **error-free** state through a compile-like loop: run the **built** `flexberry` application with a validate-only `.fdg` → parse the report → group problems → load schema → fix → repeat.

The `flexberry` application is already built and installed in the environment — there is **no build step** and no access to source code. You only run the application.

## When to use

- A directory of Stage `.yml` files must be checked and corrected.
- After AI-generated or hand-edited YAML, before handing off to code generation.
- The user asks to "validate", "check", or "fix errors in" Flexberry YAML metadata.

Do **not** use this skill to author metadata from scratch — that is the `flexberry-stage-yaml` skill. This skill corrects existing files against the validator's rules.

## Errors vs. Warnings (critical)

The loop targets **zero Errors** (severity `ERROR`). Many rules emit **Warnings** (`WARNING`):

> `ViewPropertyUnresolved`, `FormViewUnresolved`, `RequiredViewName`, `RequiredStageName` / `RequiredSystemName` / `RequiredDiagramName`, `CycleInheritance`, `AssocSameClass`, `DupAssociation`, `ClassNameMalformed`, `AttributeNameMalformed`, `AttributeDefaultTypeMismatch`, `OrphanNotOnDiagram`.

A `Результат: VALID` line may still list warnings. The loop is **done when there are no Errors**, regardless of remaining warnings. Warnings are advisory — fix them per-judgement, or leave them.

## Running validation

Validation is launched through the **built** `flexberry` application driven by a `.fdg` configuration. There is no separate `--validate` command — validation is a step of the generation flow, gated by two fields:

- `YamlMetadataPath` → the Stage YAML directory to validate;
- `GenerationItems.Validate = true`.

When both are set, the validator runs **before** generation, prints its report to the console, and then generation continues. For a fast validate-only run, disable every other `GenerationItems.*` (generation becomes a no-op).

The report is one line per problem (`{file}: {property}: SEVERITY: message`), then a summary (`Ошибок: N, предупреждений: M` / `Результат: VALID`|`INVALID`). Both Error and Warning lines appear. The process exits `0` when there are no Errors (Warnings do not fail) and `1` otherwise — a quick signal alongside the `Результат:` summary line.

The full rule set the validator applies is summarized in `references/fix-playbook.md` (message cue → meaning → fix).

## The loop

1. **Prepare a validate-only `.fdg`.** If you do not have a `GenConfig.fdg`, generate a sample with the built application — no source needed:

   ```bash
   flexberry --sample-gen-config
   ```

   This writes `SampleGenConfig.fdg`. Edit it so that:

   - `YamlMetadataPath` → the Stage YAML directory to validate;
   - `GenerationItems.Validate = true`;
   - every other `GenerationItems.*` = `false` (so generation is a no-op — a fast validate-only run).

   Work directly in the `YamlMetadataPath` directory: validate and edit the `.yml` files in place.

2. **Run the built application** with that config:

   ```bash
   flexberry GenConfig.fdg
   ```

   (Adjust the invocation to how `flexberry` is installed in the environment — e.g. `dotnet flexberry.dll GenConfig.fdg`, or a direct path to the binary. It is the same application that performs code generation.)

3. **Parse the report.** Each problem line has the format

   ```
   {file}: {property}: {SEVERITY}: {message}
   ```

   where `{property}` is `-` when empty, and the message may itself contain colons. Parse with this regex (file and property contain no `:`):

   ```
   ^(.+?): ([^:]*): (ERROR|WARNING): (.*)$
   ```

   The two trailing summary lines (`Ошибок: N, предупреждений: M` and `Результат: VALID`/`INVALID`) are not problem lines — skip them. If no report/summary is present but an exception traceback is, **STOP** and report to the user (internal error).

4. **Decide.** `Результат: VALID` (or only Warnings remain) → loop **DONE**. Otherwise continue.

5. **Group** the parsed Errors by `file` + problem type (cluster by the `{property}` and the leading cue of `{message}` — see `references/fix-playbook.md`). Fixing one cluster usually resolves several lines at once.

6. **Load the relevant schema before editing.** From `.claude/skills/flexberry-stage-yaml/references/`:

   | Editing… | Load |
   |----------|------|
   | `class.yml`, attributes, methods, form-views, views, property-lookup, containers | `CLASS_SCHEMA.md` |
   | associations, aggregations, inheritances, realizations | `RELATIONS.md` |
   | systems, diagrams, primitives (caseName/startPrimitive/endPrimitive) | `DIAGRAMS.md` |
   | `stage.yml`, type-maps, additional-settings | `SCHEMA.md` |

   Always read the matching reference before touching a `.yml` file.

7. **Apply fixes** per `references/fix-playbook.md`. Edit YAML in place (preserve UTF-8 no-BOM, LF line endings, camelCase keys, omit-defaults — see `flexberry-stage-yaml` skill).

8. **Re-run** the application (step 2). Repeat until `Результат: VALID`.

## Guardrails

- **Max 10 iterations.** If the loop has not converged, stop and report the unresolved Errors with reasoning.
- **Stall detection.** If the Error count does not strictly decrease for **2 consecutive iterations**, you are stuck (a fix is reintroducing or not addressing the problem). Stop, report the remaining Errors, and surface the iteration history.
- **Do not auto-rename/delete to silence Errors you don't understand.** If a message cue is ambiguous, re-read the schema reference before editing. If still unclear, leave the Error and report it.
- **One logical change per file per iteration where possible** — easier to attribute regressions.

## Output to the user

When done (or when stopping per guardrails), report:

1. The validator's final summary line (`Ошибок: N, предупреждений: M` / `Результат: VALID`|`INVALID`).
2. The list of files you edited (one line each, with the problem type fixed).
3. Any **unresolved** Errors (with the exact `file: property: ERROR: message` and a one-line reason you could not fix it).
4. Any **warnings you deliberately left in place** with a one-line rationale each (e.g. `OrphanNotOnDiagram` on a class that is intentionally abstract).

If the loop stopped due to a stall or the iteration cap, say so explicitly and surface the Error-count history (`iter 1: 9 → iter 2: 6 → iter 3: 6 → stopped`).
