# flexberry-devkit

You have three Flexberry skills. Use them in pipeline order.

- **stage-yaml** — the canonical Stage YAML / `.fdy` format reference. Invoke whenever reading, editing, or generating Flexberry metadata. Load its `references/` before writing or changing any `.yml` inside a `.fdy` archive.
- **validate-stage** — run after editing Stage YAML, before generation. It drives a fix→validate loop to zero Errors and loads schema from `stage-yaml`.
- **scaffold-app** — run to generate the application (NextJS frontend + .NET backend) from a configured stage via the `flexberry` CLI.

Typical flow: edit metadata with **stage-yaml** → validate with **validate-stage** → generate the app with **scaffold-app**.

Common prerequisite: the **`flexberry` CLI** on `PATH` (check with `flexberry --version`). `stage-yaml` alone needs no CLI.
