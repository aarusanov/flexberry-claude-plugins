---
name: stage-yaml
description: >
  Use when reading, editing, validating, or generating Flexberry Stage YAML
  metadata (.fdy archives). Applies when working with stage.yml, class.yml,
  associations, inheritances, realizations, diagrams, primitives, POCO
  serialization models, type-maps, or any files inside .fdy ZIP archives.
  Also use when the user asks about Flexberry metadata format, business keys,
  omit defaults policy, deterministic serialization, or diagram primitive types.
---

# Flexberry Stage YAML (.fdy) Skill

> **Canonical reference.** This skill is the source of truth for the Stage YAML / `.fdy` format. The `validate-stage` skill loads schema files from this skill's `references/` directory during its fix→validate loop.

## Overview

The `.fdy` (Flexberry Designer YAML) format is a **ZIP archive** containing YAML files that represent the complete metadata of a Flexberry Designer Stage. Each entity is stored in its own file to minimize git merge conflicts. Entities reference each other by **business keys** (string names), never by GUIDs.

The C# implementation lives in `STORM.NET Case Tool plugin/Repository/YamlSerialization/`.

## .fdy Archive Layout

```
manifest.yml                                # Archive metadata
stage.yml                                   # Stage root properties
type-maps/cs.yml                            # C# type map
type-maps/sql.yml                           # SQL Server type map
type-maps/oracle.yml                        # Oracle type map
type-maps/postgre.yml                       # PostgreSQL type map
additional-settings.yml                     # Plugin settings (optional)
classes/{ClassName}/class.yml               # Class definition
classes/{ClassName}/views/{ViewName}.yml    # Individual view
classes/{ClassName}/data-object-types.yml   # Data object types (optional)
classes/{ClassName}/property-lookup.yml     # Property lookups (optional)
classes/{ClassName}/containers.yml          # Container entries (optional)
associations/{StartClass}-{EndClass}-{StartRole}-{EndRole}.yml
inheritances/{ParentClass}-{ChildClass}.yml
realizations/{ParentClass}-{ChildClass}.yml
systems/{SystemName}/system.yml
systems/{SystemName}/diagrams/{DiagramName}.yml
systems/{SystemName}/filelinks/{Name}.yml
systems/{SystemName}/diagramlinks/{Name}.yml
typedefs/{Name}.yml
controltypes/{Name}.yml
modulesettings/{ModuleSettingTypeName}.yml
users/{userId}.yml
```

## Business Keys Table

| Entity | File Path Pattern | Business Key |
|--------|-------------------|--------------|
| Stage | `stage.yml` | `Name` |
| Class | `classes/{Name}/class.yml` | `Name` or `NameStr` |
| View | `classes/{Name}/views/{ViewName}.yml` | `Name` (within class) |
| Association | `associations/{Start}-{End}-{SRole}-{ERole}.yml` | StartClassName + EndClassName + StartRole + EndRole |
| Aggregation | Same as Association (Type field = "Aggregation") | Same as Association |
| Inheritance | `inheritances/{Parent}-{Child}.yml` | ParentClassName + ChildClassName |
| Realization | `realizations/{Parent}-{Child}.yml` | ParentClassName + ChildClassName |
| System | `systems/{Name}/system.yml` | `Name` |
| Diagram | `systems/{Sys}/diagrams/{Name}.yml` | `Name` (within system) |
| TypeMap | `type-maps/{technology}.yml` | Technology: cs, sql, oracle, postgre |
| TypeDefinition | `typedefs/{Name}.yml` | `Name` |
| ControlType | `controltypes/{Name}.yml` | `Name` |
| ModuleSetting | `modulesettings/{TypeName}.yml` | `ModuleSettingTypeName` |
| FileLink | `systems/{Sys}/filelinks/{Name}.yml` | `Name` (within system) |
| DiagramLink | `systems/{Sys}/diagramlinks/{Name}.yml` | `Name` (within system) |

**Name sanitization:** Invalid filesystem characters are replaced with `_`. Duplicate names get `-1`, `-2` suffixes.

## Cross-Entity References

All references between entities use **string names**, never GUIDs:

- Association: `StartClassName`, `EndClassName` → resolved via `stage.GetClassByName()` / `stage.GetClassByNameStr()`
- Inheritance/Realization: `ParentClassName`, `ChildClassName` → same resolution
- Class.BusinessServerClass: stored as name string
- FormView.ViewName: resolved by iterating `cls.Views`
- Diagram primitives: `StartPrimitive`, `EndPrimitive` → resolved via CaseName dictionary

**Deserialization order** (critical for reference resolution): TypeMaps → AdditionalSettings → TypeDefinitions → ControlTypes → **Classes (all first)** → Associations → Inheritances → Realizations → Systems → ModuleSettings → Users.

## Omit Defaults Policy

**Every property has a `[DefaultValue(...)]` attribute.** Properties equal to their default are omitted from YAML output via `DefaultValuesHandling.OmitDefaults`.

**Rule: Never emit a property whose value matches its default.**

**Exception: Empty collections (`[]`) ARE serialized.** Properties like `formViews`, `methods`, `classStorageTypes` are `List<T>` initialized to `new List<T>()` (not `null`). Since an empty list differs from `null`, it is serialized as `formViews: []`. Only truly `null` collections are omitted.

Common defaults from C# models:

| Property | Default |
|----------|---------|
| All string properties | `""` |
| `Stored` (class) | `true` |
| `Stored` (attribute) | `true` |
| `Trim` | `true` |
| `AutoAltered` | `true` |
| `PBCustomAttributes` | `true` |
| `PBMembers` | `true` |
| `PBGetViewsForForm` | `true` |
| `StandartDesktop` | `true` |
| `WriteMode` | `"Synchronous"` |
| `AccessType` | `"none"` |
| `BusinessServerEvents` | `"OnAllEvents"` |
| `Modifier` (attribute) | `"Public"` |
| `StartRoleStored`, `EndRoleStored` | `true` |
| `StartRoleAccessModifier`, `EndRoleAccessModifier` | `"Public"` |
| `Visible` (view property, detail) | `true` |
| `IsMaster` | `false` |
| `LookupType` | `"standard"` |
| `AuditEnabled` | `false` |
| `IsAuditDatabaseLocal` | `true` |

**Note on Association type field:** When an association is plain (not aggregation), the `type: Association` field matches the default `"Association"` and is **omitted**. Only aggregations emit `type: Aggregation`.

**Example — class with only non-default values:**

```yaml
# classes/Класс1/class.yml
name: Класс1
nameStr: Класс1
stereotype: implementation
stored: false        # Non-default (default is true)
attributes:
  - name: ИмяАтр
    type: string
formViews: []        # Empty collection IS serialized (not null)
methods: []
classStorageTypes: []
# Stored=true, Trim=true, AutoAltered=true, PBCustomAttributes=true, etc. are OMITTED
```

## Flexberry Class Stereotypes

Classes in Flexberry have special stereotypes that define their role:

| Stereotype | Purpose | Has attributes? | Has views? |
|-----------|---------|----------------|------------|
| (empty/`implementation`) | Data class / business object | Yes | Yes |
| `«editform»` | Edit form class | Usually empty | Has formView pointing to edit view |
| `«listform»` | List form class | Usually empty | Has formView pointing to list view |
| `«printform»` | Print form class | Varies | Varies |

**Important:** Form stereotypes use guillemet quotes `«»` (not regular quotes). A form class like `ОборудованиеE` with stereotype `«editform»` typically has:
```yaml
name: ОборудованиеE
nameStr: ОборудованиеE
stereotype: «editform»
formViews:
  - name: editview
    viewName: ОборудованиеE
```

## View Property Names — Master Chains

View property names can use **dot-separated paths** to navigate through master associations:

```yaml
properties:
  - name: Тип                          # Direct attribute or master reference
    caption: Тип
    isMaster: true
    masterPropertyName: Наименование   # Which property of master to display
  - name: Тип.Наименование             # Master's property via dot notation
    caption: Наименование
    visible: false
    lookupType: default
  - name: Модель.Производитель.Наименование  # Two-level master chain
    caption: Производитель модели
    lookupType: default
```

**Pattern:** `MasterProperty.MasterAttributeName` for one level, `Master1.Master2.Attribute` for deeper chains. These chained properties have `isMaster: false` (they are scalar lookups, not object references).

## Antipatterns (Banned Fields)

**NEVER include these deprecated properties in YAML output:**

- `sourceCodeVBPath` — VB.NET is no longer supported
- `generateComPlusServer` — COM+ support removed
- `scriptPacket` — legacy script mechanism
- `objectLockingMode` — not serialized
- `cacheSchema` — not serialized
- Any property not defined in the POCO models in `YamlSerialization/Models/`

**Rule: Only properties that exist in the C# `[YamlMember]`-decorated POCO models are valid.**

## Determinism Rules

To ensure deterministic output (identical Stage → identical .fdy):

1. **Property order:** Controlled by `[YamlMember(Order = N)]` — always follow the Order values
2. **Collection sorting:** Classes, Associations, Inheritances, Realizations, Systems are sorted alphabetically by name/business key before serialization
3. **Encoding:** UTF-8 **without** BOM
4. **Line endings:** LF (`\n`), never CRLF
5. **Naming convention:** camelCase for YAML keys (via `CamelCaseNamingConvention`)
6. **No unnecessary quotes:** Strings that don't need quoting should not be quoted
7. **Indented sequences:** YamlDotNet `IndentedSequences` enabled
8. **Dates:** ISO 8601 UTC format (e.g., `2025-01-15T10:30:00Z`)

## Enum Values

These enums are serialized as **lowercase camelCase strings** (via naming convention):

| Enum | Values |
|------|--------|
| WriteMode | `synchronous`, `asynchronous` |
| AccessType | `this`, `thisAndDetails`, `all` |
| AccessModifier | `public`, `protected`, `private`, `internal` |

**Note:** In YAML models, these are stored as string properties with string defaults (e.g., `"Synchronous"`, `"Public"`). The actual serialized form uses camelCase via the naming convention.

## Diagram Types

| Short Name | Diagram Type | Repository Class |
|------------|-------------|-----------------|
| CAD | Class Diagram | `UMLCAD` |
| AD | Activity Diagram | `UMLAD` |
| SD | Sequence Diagram | `UMLSD` |
| COD | Collaboration Diagram | `UMLCOD` |
| DPD | Deployment Diagram | `UMLDPD` |
| UCD | Use Case Diagram | `UMLUCD` |
| STD | State Diagram | `UMLSTD` |

## Reference Routing

**Load these files when you need detailed schema information:**

| When working on... | Read this file |
|--------------------|---------------|
| manifest.yml, stage.yml, type-maps, additional-settings | `references/SCHEMA.md` |
| class.yml, views, attributes, methods, form-views, data-object-types, property-lookup, containers | `references/CLASS_SCHEMA.md` |
| associations, aggregations, inheritances, realizations | `references/RELATIONS.md` |
| systems, diagrams, caseName mechanism, primitive resolution | `references/DIAGRAMS.md` |
| specific primitive types (CADClass, StartState, etc.) | `references/PRIMITIVES.md` |

**Always load the relevant reference before generating or modifying YAML files.**

## Validation Quick Reference

When validating a .fdy archive, check:

- [ ] `manifest.yml` exists with `format: fdy`, `formatVersion: "1.0"`, `createdAt` is set
- [ ] `stage.yml` exists and has `name` field
- [ ] All `class.yml` files have `name` field, no duplicate class names
- [ ] Association `startClassName`/`endClassName` resolve to existing classes
- [ ] Inheritance/realization `parentClassName`/`childClassName` resolve
- [ ] No inheritance cycles
- [ ] Enum values are valid (writeMode, accessType, accessModifier)
- [ ] Diagram primitive `caseName` references resolve to existing classes
- [ ] Diagram connector `startPrimitive`/`endPrimitive` resolve within the diagram

## Common Operations

### Read a .fdy Archive

1. Open ZIP archive with `System.IO.Compression.ZipArchive`
2. Read `manifest.yml` first to validate format
3. Read `stage.yml` for root properties
4. Read entity YAML files as needed, following deserialization order

### Generate a .fdy Archive

1. Create `manifest.yml` with `formatVersion: "1.0"`, `format: "fdy"`, current UTC time
2. Create `stage.yml` with Stage properties (omit defaults)
3. For each class: create `classes/{Name}/class.yml` + view files
4. For each association: create file with sanitized composite key name
5. Sort all collections by business key before writing
6. Use UTF-8 no-BOM, LF, camelCase keys

### Add a Class

1. Create directory `classes/{ClassName}/`
2. Create `class.yml` with `name`, `nameStr`, and non-default properties only
3. If views needed: create `classes/{ClassName}/views/{ViewName}.yml`
4. Ensure `stored` defaults to `true` — only include if `false`

### Add an Association

1. Determine file name: `{StartClassName}-{EndClassName}-{StartRole}-{EndRole}.yml`
2. Sanitize name (replace invalid chars with `_`)
3. For plain associations: **omit `type` field** (defaults to "Association", only emitted for Aggregation)
4. Set `startClassName`, `endClassName`, roles, multiplicities
5. Only include non-default properties (e.g., skip `startRoleStored: true`)
