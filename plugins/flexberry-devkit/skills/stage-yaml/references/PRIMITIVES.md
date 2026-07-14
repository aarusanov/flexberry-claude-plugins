# Primitives Reference: All Diagram Primitive Types

## Overview

Diagram primitives are visual elements placed on UML diagrams. Each primitive has a short `type` name used in YAML. The category is determined by the C# base class of the primitive. There are **three** structural categories:

- **Rect** — positioned with scalar `position: "X, Y"` and `size: "W, H"`. Standalone visual elements (boxes).
- **Connector** — positioned with a list of scalar waypoints `points: ["X, Y", ...]`. Endpoints are encoded inside `caseName` (no `startPrimitive`/`endPrimitive` fields). Represent lines/links.
- **Information** — no geometry: only `type`, `caseName`, and (when non-default) DrawStyle fields. Spacing/marker elements.

All primitives use `caseName` for identification. There is **no `properties` dictionary** — the model carries only `type`, `caseName`, `position`, `size`, `points`, `font`, `textColor`, `fillColor`, `penColor`, `folded` (see DIAGRAMS.md).

## Class Diagram (CAD) — 19 Types

| Type Name | Category | caseName Links To | Notes |
|-----------|----------|-------------------|-------|
| `CADClass` | Rect | Repository Class | Main class shape. May have custom properties for class-specific display. |
| `Association` | Connector | Association name | Line between two classes. |
| `Aggregation` | Connector | Aggregation name | Diamond arrow, shared ownership. |
| `Composition` | Connector | Composition name | Filled diamond, exclusive ownership. |
| `Inheritance` | Connector | Inheritance name | Hollow triangle arrow. |
| `Realization` | Connector | Realization name | Dashed line with hollow triangle. |
| `Dependency` | Connector | — | Dashed arrow. |
| `NestedClassAssoc` | Connector | — | Nested class association link. |
| `QualifiedLink` | Connector | — | Qualified association link. |
| `QualifiedAggregationLink` | Connector | — | Qualified aggregation link. |
| `QualifiedCompositionLink` | Connector | — | Qualified composition link. |
| `MoreClasses` | Rect | — | Additional classes placeholder. |
| `Package` | Rect | — | UML package/grouping. |
| `Instance` | Rect | — | Object instance. |
| `MultiObject` | Rect | — | Multi-object instance. |
| `ActiveObject` | Rect | — | Active object (thick border). |
| `PropertyObject` | Rect | — | Property/attribute object. |
| `TemplateClass` | Rect | — | Parameterized/template class. |
| `ObjectAssociation` | Connector | — | Object-level association. |

## Activity Diagram (AD) — 13 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `StartState` | Rect | Initial state (filled circle). |
| `FinalState` | Rect | Final state (bullseye). |
| `Decision` | Rect | Decision/branch point (diamond). |
| `ComplexTransitionH` | Rect | Horizontal complex transition (bar). |
| `ComplexTransitionV` | Rect | Vertical complex transition (bar). |
| `Transition` | Connector | Arrow between activity states. |
| `ObjectFlow` | Connector | Object flow arrow (dashed). |
| `ObjectInState` | Rect | Object in a particular state. |
| `Partition` | Rect | Swimlane/partition. |
| `SignalReceiptLeft` | Rect | Signal receipt (left-facing). |
| `SignalReceiptRight` | Rect | Signal receipt (right-facing). |
| `ConcurrentStateV` | Rect | Vertical concurrent state region. |
| `ConcurrentStateH` | Rect | Horizontal concurrent state region. |

## Sequence Diagram (SD) — 6 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `Terminator` | Rect | Actor/object lifeline header. |
| `InScope` | Rect | Scope/activation box. |
| `ProcedureCall` | Connector | Synchronous message (solid arrow). |
| `FlatMessage` | Connector | Flat message arrow. |
| `AsyncMessage` | Connector | Asynchronous message (open arrow). |
| `ReturnMessage` | Connector | Return message (dashed arrow). |

## Collaboration Diagram (COD) — 14 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `CODLink` | Connector | Basic collaboration link. |
| `CODQualifiedLink` | Connector | Qualified collaboration link. |
| `AggregationLink` | Connector | Aggregation in collaboration. |
| `CODQualifiedAggregationLink` | Connector | Qualified aggregation link. |
| `CompositionLink` | Connector | Composition in collaboration. |
| `CODQualifiedCompositionLink` | Connector | Qualified composition link. |
| `DesignPatternConnector` | Connector | Design pattern connector. |
| `CODInheritance` | Connector | Inheritance in collaboration. |
| `BackwardNestedMessage` | Rect | Backward nested message. |
| `ForwardNestedMessage` | Rect | Forward nested message. |
| `BackwardFlatMessage` | Rect | Backward flat message. |
| `ForwardFlatMessage` | Rect | Forward flat message. |
| `BackwardAsyncMessage` | Rect | Backward async message. |
| `ForwardAsyncMessage` | Rect | Forward async message. |

## Deployment Diagram (DPD) — 2 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `Dependency` | Connector | Dependency between nodes. |
| `Connection` | Connector | Communication connection. |

## Use Case Diagram (UCD) — 5 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `UseCase` | Rect | Use case ellipse. |
| `Boundary` | Rect | System boundary rectangle. |
| `UndirectedAssoc` | Connector | Undirected association line. |
| `DirectedAssoc` | Connector | Directed association arrow. |
| `Generalization` | Connector | Generalization arrow. |

## State Diagram (STD) — 9 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `ConcurrentState` | Rect | Concurrent state region. |
| `STDStartState` | Rect | Initial pseudo-state. |
| `STDFinalState` | Rect | Final pseudo-state. |
| `STDComplexTransitionH` | Rect | Horizontal complex transition. |
| `STDComplexTransitionV` | Rect | Vertical complex transition. |
| `STDTransition` | Connector | State transition arrow. |
| `EventMessage` | Connector | Event message arrow. |
| `History` | Rect | Shallow history pseudo-state. |
| `DeepHistory` | Rect | Deep history pseudo-state. |

## Common Primitives — 4 Types

| Type Name | Category | Notes |
|-----------|----------|-------|
| `Note` | Rect | Comment/note box. |
| `NoteConnector` | Connector | Line connecting note to element. |
| `VerticalSpace` | Information | Vertical spacing element (no geometry). |
| `ConnectorPoint` | Information | Intermediate connector point (no geometry). |

## Type Resolution

Type names are resolved bidirectionally by `TypeNameHelper`:

- **Serialization:** Full assembly-qualified name → short name via `FullToShort` dictionary
- **Deserialization:** Short name → candidate full names via `ShortToFullCandidates` dictionary
- **Fallback:** If no mapping found, uses the class name portion before the first comma

Some type names are ambiguous across diagram types (e.g., "Dependency" exists in both CAD and DPD). Resolution depends on which assemblies are loaded at runtime.

## Extra Properties (Properties Dictionary)

Each primitive may carry type-specific extra properties in the `properties` dictionary. These are captured via reflection on the concrete primitive type (declared properties only, not inherited from base classes).

Common extra properties include text labels, custom fields, and diagram-type-specific display settings. The exact set of extra properties depends on the primitive type and is not fixed in the schema.
