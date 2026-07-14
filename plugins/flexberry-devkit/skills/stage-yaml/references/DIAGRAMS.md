# Diagrams Reference: systems, diagrams, primitives, caseName mechanism

## System Model

Systems group diagrams, file links, and diagram links. Each system has its own directory.

### systems/{SystemName}/system.yml

Maps to `SystemYamlModel`.

```yaml
name: Система1
description: Описание системы
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| name | string | `""` | System name (business key) |
| description | string | `""` | Description |

### System Contents

```
systems/{SystemName}/
├── system.yml              # System properties
├── diagrams/
│   └── {DiagramName}.yml   # Diagram definitions
├── filelinks/
│   └── {Name}.yml          # File links
└── diagramlinks/
    └── {Name}.yml          # Diagram links
```

### FileLinkYamlModel

```yaml
name: Документ1
description: Описание файла
filePath: /path/to/file
```

| Property | Type | Default |
|----------|------|---------|
| name | string | `""` |
| description | string | `""` |
| filePath | string | `""` |

### DiagramLinkYamlModel

```yaml
name: СсылкаНаДиаграмму
description: Описание ссылки
diagramName: Диаграмма1
```

| Property | Type | Default |
|----------|------|---------|
| name | string | `""` |
| description | string | `""` |
| diagramName | string | `""` |

## Diagram Model

### systems/{Sys}/diagrams/{DiagramName}.yml

Maps to `DiagramYamlModel`.

```yaml
diagramType: CAD
name: ДиаграммаКлассов1
description: Основная диаграмма классов
primitives:
  - type: CADClass
    caseName: Класс1
    position: 100, 200
    size: 150, 80
  - type: CADClass
    caseName: Класс2
    position: 400, 200
    size: 150, 80
  - type: Association
    caseName: Класс1-Класс2-Класс2-Класс1   # endcoded by ConnectorKeyHelper (see below)
    points:
      - 250, 240
      - 400, 240
```

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | diagramType | string | `""` | Assembly-qualified diagram type name (serialized form may be a short name resolved by `TypeNameHelper`); selects the concrete `UMLCAD`/`UMLAD`/... subclass |
| 2 | name | string | `""` | Diagram name |
| 3 | description | string | `""` | Description |
| 4 | primitives | List\<PrimitiveYamlModel\>? | null | Diagram primitives |

### Diagram Types

| Short Name | Full Class | Description |
|------------|-----------|-------------|
| CAD | `UMLCAD` | Class Diagram |
| AD | `UMLAD` | Activity Diagram |
| SD | `UMLSD` | Sequence Diagram |
| COD | `UMLCOD` | Collaboration Diagram |
| DPD | `UMLDPD` | Deployment Diagram |
| UCD | `UMLUCD` | Use Case Diagram |
| STD | `UMLSTD` | State Diagram |

## Primitive Model

Maps to `PrimitiveYamlModel` — a **universal** model for all primitive types. **There are no `x`/`y`/`width`/`height`, `startPrimitive`/`endPrimitive`, or `properties` fields.** Geometry uses scalar `position`/`size`, waypoints use a list of scalars, and connector endpoints are encoded inside `caseName` (see *caseName Mechanism* below).

```yaml
# Rect primitive (e.g., CADClass) — position/size are scalar "X, Y" / "W, H"
- type: CADClass
  caseName: Класс1
  position: 100, 200
  size: 150, 80
  fillColor: #FFF0F0F0      # emitted only when non-default
```

```yaml
# Connector primitive (e.g., Association) — points are scalar "X, Y"; ends are in caseName
- type: Association
  caseName: Класс1-Класс2-Класс2-Класс1   # start-end-startRole-endRole (ConnectorKeyHelper)
  points:
    - 250, 240
    - 400, 240
```

### How PointYamlModel is serialized

`PointYamlModel` is a `struct { X, Y }`, but a custom `PointYamlTypeConverter` (`YamlSerializerFactory.cs`) emits/reads it as a **single scalar** `"X, Y"`. So:

- `position` / `size` → scalar `"<X>, <Y>"` (Rect primitives)
- each entry of `points` → scalar `"<X>, <Y>"` (Connectors)

Never write them as nested `x:`/`y:` maps or as flat top-level `x`/`y`/`width`/`height` keys — those do not exist in the model and will be silently ignored on read.

### PrimitiveYamlModel — All Properties

`#` equals the real `[YamlMember(Order = N)]` value.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | type | string | `""` | Short type name (see PRIMITIVES.md) |
| 2 | caseName | string | `""` | Repository object reference name; for connectors also encodes endpoints (see below) |
| 3 | position | PointYamlModel | null | Top-left X,Y as scalar `"X, Y"` (Rect/Information primitives with geometry) |
| 4 | size | PointYamlModel | null | Width,Height as scalar `"W, H"` (Rect primitives) |
| 5 | points | List\<PointYamlModel\>? | null | Waypoints as list of scalars `"X, Y"` (Connectors) |
| 6 | font | string | `""` | Font override `"Name Sizept [bold] [italic]"` (emitted only when non-default) |
| 7 | textColor | string | `"#FF000000"` | Text color, `#AARRGGBB` (emitted only when non-default) |
| 8 | fillColor | string | `"#FFFFFFFF"` | Fill color, `#AARRGGBB` (emitted only when non-default) |
| 9 | penColor | string | `""` | Pen color, `#AARRGGBB` (emitted only when non-default) |
| 14 | folded | bool | `false` | Folded state. Foldable primitives only: CADClass, ObjectInState, EBSD ScriptParameters. Omitted when `false` (omit-defaults) — key appears in YAML only for folded primitives. |

> **Colors are always `#AARRGGBB`** (e.g. `#FFF0F0F0`), produced by `PrimitiveMapper.ColorToArgb`. The comma-separated `A,R,G,B` form is **not** used. DrawStyle fields (`font`, `textColor`, `fillColor`, `penColor`) are only emitted when they differ from the system defaults.

## caseName Mechanism

The `caseName` field is the **single carrier** of both the repository link and the connector endpoints. There are no separate `startPrimitive`/`endPrimitive` fields.

1. **Rect primitives** (CADClass, etc.): `caseName` = the class name they represent (resolved via `stage.GetClassByName` / `GetClassByNameStr`).
2. **Connector primitives** (Association, Aggregation, Composition, Inheritance, Realization, Dependency, ...): `caseName` is built by `ConnectorKeyHelper` and encodes **which two primitives it connects** (and the roles for typed links):
   - 2-part form (Inheritance / Realization / Dependency): `<startPrimRef>-<endPrimRef>`
   - 4-part form (Association / Aggregation / Composition): `<startPrimRef>-<endPrimRef>-<startRole>-<endRole>` (empty roles are written as the literal `0`).
3. **NoteConnector**: its `caseName` points at a Note by a coordinate key like `Note@x,y` plus the target primitive ref.

Here `<primRef>` is a primitive identifier; during serialization the references are rewritten to stable indices (`CaseName@@<index>`, see `CaseNameEncoding`) so they survive round-trips regardless of display names.

### Resolution Algorithm (Deserialization)

```
1. Create all non-connector primitives (first pass).
2. Build an index → primitive map.
3. For each connector: parse caseName via ConnectorKeyHelper.Parse
   → resolve start/end references to the actual primitives.
```

### Validation Rules for Diagrams

- Each primitive `caseName` that represents a class must resolve to an existing class name
- For connectors, the endpoints encoded inside `caseName` must resolve to primitives within the same diagram
- `type` must be a known primitive type name

## Primitive Categories

There are **three** structural categories (determined by the C# base class of the primitive, not by its diagram type):

| Category | Geometry fields | Endpoints |
|----------|----------------|-----------|
| Rect | `position`, `size` | — |
| Connector | — | endpoints encoded in `caseName`; waypoints in `points` |
| Information | — | — |

`Information` primitives (e.g. `VerticalSpace`, `ConnectorPoint`) carry only `type`, `caseName`, and (when non-default) DrawStyle fields — no `position`, `size`, or `points`.

See `references/PRIMITIVES.md` for the complete list of all 72 primitive types.
