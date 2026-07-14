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
name: ДиаграммаКлассов1
description: Основная диаграмма классов
diagramType: CAD
primitives:
  - type: CADClass
    caseName: Класс1
    x: 100
    y: 200
    width: 150
    height: 80
  - type: Association
    startPrimitive: Класс1
    endPrimitive: Класс2
    points:
      - x: 250
        y: 240
      - x: 300
        y: 240
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| name | string | `""` | Diagram name |
| description | string | `""` | Description |
| caseObjectsString | string | `""` | CASE objects string (legacy) |
| primitives | List\<PrimitiveYamlModel\>? | null | Diagram primitives |
| diagramType | string | `""` | Diagram type short name |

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

Maps to `PrimitiveYamlModel` — a **universal** model for all primitive types.

```yaml
# Rect primitive (e.g., CADClass)
type: CADClass
caseName: Класс1
x: 100
y: 200
width: 150
height: 80
fillColor: 255,240,240,240
properties:
  someCustomProp: value
```

```yaml
# Connector primitive (e.g., Association)
type: Association
caseName: Класс1_Класс2
startPrimitive: Класс1
endPrimitive: Класс2
points:
  - x: 250
    y: 240
  - x: 400
    y: 240
```

### PrimitiveYamlModel — All Properties

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | type | string | `""` | Short type name (see PRIMITIVES.md) |
| 2 | caseName | string | `""` | Repository object reference name |
| 10 | x | int | `0` | X position (Rect primitives) |
| 11 | y | int | `0` | Y position (Rect primitives) |
| 12 | width | int | `0` | Width (Rect primitives) |
| 13 | height | int | `0` | Height (Rect primitives) |
| 20 | startPrimitive | string | `""` | Start primitive CaseName (Connectors) |
| 21 | endPrimitive | string | `""` | End primitive CaseName (Connectors) |
| 22 | points | List\<PointYamlModel\>? | null | Waypoints (Connectors) |
| 30 | font | string | `""` | Font override ("Name Sizept bold italic") |
| 31 | textColor | string | `""` | Text color ARGB |
| 32 | fillColor | string | `""` | Fill color ARGB |
| 33 | penColor | string | `""` | Pen color ARGB |
| 40 | folded | bool | `false` | Folded state. Foldable primitives only: CADClass, ObjectInState, EBSD ScriptParameters. Omitted when `false` (omit-defaults) — key appears in YAML only for folded primitives. |
| 50 | properties | Dictionary? | null | Extra type-specific properties |

## caseName Mechanism

The `caseName` field links diagram primitives to repository objects (classes, associations):

1. **Rect primitives** (CADClass, etc.): `caseName` = the class name they represent
2. **Connector primitives** (Association, etc.): `caseName` = identifier for the link
3. **Cross-references:** `startPrimitive` and `endPrimitive` reference other primitives by their `caseName`

### Resolution Algorithm (Deserialization)

```
1. Create all primitives (first pass, skip connectors)
2. Build primitivesByCaseName dictionary
3. For each connector:
   connector.StartPrimitive = primitivesByCaseName[startPrimitiveName]
   connector.EndPrimitive = primitivesByCaseName[endPrimitiveName]
```

### Validation Rules for Diagrams

- Each primitive `caseName` that represents a class must resolve to an existing class name
- `startPrimitive` and `endPrimitive` must resolve to primitives within the same diagram
- `type` must be a known primitive type name

## Primitive Categories

| Category | Has Position (Rect) | Has Connectors |
|----------|-------------------|----------------|
| Rect | x, y, width, height | — |
| Connector | — | startPrimitive, endPrimitive, points |
| Information | — | — |

See `references/PRIMITIVES.md` for the complete list of all 70+ primitive types.
