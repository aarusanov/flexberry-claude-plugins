# Class Schema Reference: class.yml, views, attributes, methods, form-views

## classes/{ClassName}/class.yml

The class definition file. Maps to `ClassYamlModel`.

```yaml
name: Класс1
stereotype: implementation
description: Описание класса
storage: КЛАСС1
publishName: Класс1
packet: ИмяПакета
attributes:
  - name: ИмяАтр
    type: string
    description: Имя атрибута
  - name: Возраст
    type: int
    isNullable: true
methods:
  - name: CalculateTotal
    returnType: decimal
    paramsStr: string category
formViews:
  - name: Класс1E
    viewName: Класс1E
```

### ClassYamlModel — All Properties

`#` equals the real `[YamlMember(Order = N)]` value. Order 44–46 are unused in the current model.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Class name (business key) |
| 2 | stereotype | string | `""` | Class stereotype (e.g., "implementation") |
| 3 | description | string | `""` | Description |
| 4 | stored | bool | `true` | Persist in database |
| 5 | caption | string | `""` | Display caption |
| 6 | storage | string | `""` | Database table/storage name |
| 7 | publishName | string | `""` | OData publish name |
| 8 | primaryKeyStorage | string | `""` | Primary key storage name |
| 9 | loadingOrder | string | `""` | Loading order expression |
| 10 | storeInstancesInType | string | `""` | Store instances in type |
| 11 | packet | string | `""` | Package name |
| 12 | namespacePostfix | string | `""` | Namespace postfix |
| 13 | trim | bool | `true` | Trim string values |
| 14 | onlyShowSelectedValue | bool | `false` | Show only selected value |
| 15 | autoAltered | bool | `true` | Auto-altered class |
| 16 | pbCustomAttributes | bool | `true` | Generate custom attributes |
| 17 | pbMembers | bool | `true` | Generate members |
| 18 | pbGetViewsForForm | bool | `true` | Get views for form |
| 19 | generateDependedForm | bool | `false` | Generate dependent form |
| 20 | fixDependedForm | bool | `false` | Fix dependent form |
| 21 | standartDesktop | bool | `true` | Standard desktop |
| 22 | hierarchicalMaster | string | `""` | Hierarchical master property |
| 23 | businessServerClass | string | `""` | Business server class name |
| 24 | businessServerEvents | string | `"OnAllEvents"` | Business server events |
| 25 | scriptName | string | `""` | Script name |
| 26 | listFormOperationsStr | string | `""` | List form operations |
| 27 | editFormOperationsStr | string | `""` | Edit form operations |
| 28 | expandOperations | string | `"False"` | Expand operations |
| 29 | accessType | string | `"none"` | Access type: none, this, thisAndDetails, all |
| 30 | disableAllRightChecks | bool | `false` | Disable all right checks |
| 31 | auditEnabled | bool | `false` | Enable audit for class |
| 32 | addAuditFields | bool | `false` | Add audit fields |
| 33 | useDefaultView | bool | `false` | Use default view |
| 34 | insertAudit | bool | `false` | Audit inserts |
| 35 | insertAuditViewName | string | `"AuditView"` | Insert audit view name |
| 36 | deleteAudit | bool | `false` | Audit deletes |
| 37 | deleteAuditViewName | string | `"AuditView"` | Delete audit view name |
| 38 | updateAudit | bool | `false` | Audit updates |
| 39 | updateAuditViewName | string | `"AuditView"` | Update audit view name |
| 40 | selectAudit | bool | `false` | Audit selects |
| 41 | selectAuditViewName | string | `"AuditView"` | Select audit view name |
| 42 | formUrl | string | `""` | Form URL |
| 43 | writeMode | string | `"Synchronous"` | Write mode |
| 47 | auditWinServiceUrl | string | `""` | Audit Windows service URL |
| 48 | writeSessions | bool | `false` | Write sessions |
| 49 | attributes | List\<AttributeYamlModel\> | `[]` | Class attributes |
| 50 | methods | List\<MethodYamlModel\> | `[]` | Class methods |
| 51 | formViews | List\<FormViewYamlModel\> | `[]` | Form-view mappings |
| 52 | classStorageTypes | List\<ClassStorageTypeYamlModel\> | `[]` | Storage type definitions |

> **Note:** The class has **no `nameStr` field**. The business key is `name` only. (Compare with `inheritances/*.yml` and `realizations/*.yml`, where `nameStr` is legitimately present.)

## AttributeYamlModel

Defines a property/field of a class.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Attribute name |
| 2 | type | string | `""` | .NET type name |
| 3 | modifier | string | `"Public"` | Access modifier |
| 4 | description | string | `""` | Description |
| 5 | pbCustomAttributes | bool | `true` | Custom attributes |
| 6 | stored | bool | `true` | Is stored (set `false` for non-persisted attributes) |
| 7 | defaultValue | string | `""` | Default value expression |
| 8 | dataObjectType | string | `""` | Data object type |
| 9 | typeInfo | string | `""` | Type info |
| 10 | order | int | `0` | Display order (порядковый номер, `Attribute.OrderNum`) |
| 11 | isNullable | bool | `false` | Nullable |
| 12 | autoincrement | bool | `false` | Auto-increment flag |
| 13 | hint | string | `""` | Hint text |
| 14 | storage | string | `""` | Storage name (column) |
| 15 | publishName | string | `""` | OData publish name |
| 16 | caption | string | `""` | Display caption |
| 17 | dataServiceExpression | List\<DataServiceCustomizerYamlModel\> | `[]` | DataService expression entries |
| 18 | isOrder | bool | `false` | Флаг сортировки: по этому атрибуту объекты класса упорядочиваются в DetailArray (`Attribute.Order`). Имя `isOrder`, т.к. `order` занят порядковым номером |

> **Note:** There is **no `notStored`** field (use `stored: false`) and **no `isPrimaryKey`** field. A non-persisted attribute is expressed as `stored: false`.

### DataServiceCustomizerYamlModel

Nested entry of `Attribute.dataServiceExpression` (DataServiceExpression / `dataServiceExpression`).

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | dataServiceName | string | `""` | DataService name |
| 2 | data | string | `""` | Customization data |

## MethodYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Method name |
| 2 | returnType | string | `""` | Return type |
| 3 | modifier | string | `"Public"` | Access modifier |
| 4 | paramsStr | string | `""` | Parameters as string |
| 5 | description | string | `""` | Description |
| 6 | typeAccessModifier | string | `""` | Type-level access modifier |

## FormViewYamlModel

Maps a form to a view for CRUD operations.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Form name |
| 2 | viewName | string | `""` | Referenced view name |
| 3 | viewClassName | string | `""` | Name of the data class that owns the referenced View (a FormView points at the View of its data class, not its own form class; stored for precise View resolution on deserialization) |
| 4 | editFormOperationsStr | string | `""` | Edit form operations |
| 5 | hierarchicalMaster | string | `""` | Hierarchical master |
| 6 | propertyLookupStr | string | `""` | Property lookup string |
| 7 | listFormOperationsStr | string | `""` | List form operations |
| 8 | dataObjectTypes | List\<DataObjectTypeEntryYamlModel\>? | null | Data object type entries |

## ViewYamlModel — classes/{Name}/views/{ViewName}.yml

```yaml
name: Класс1L
description: List view
properties:
  - name: ИмяАтр
    caption: Имя атрибута
  - name: Возраст
    isMaster: false
details:
  - name: Details
    viewName: DetailL
    loadOnLoadAggregator: true
```

### ViewPropertyYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Property name (see master chains below) |
| 2 | caption | string | `""` | Display caption |
| 3 | path | string | `""` | Form layout path |
| 4 | visible | bool | `true` | Is visible |
| 5 | isMaster | bool | `false` | Is master reference |
| 6 | lookupType | string | `"default"` | Lookup type (commonly `"default"`; `"standard"` also appears in some archives) |
| 7 | masterPropertyName | string | `""` | Master property name |
| 8 | masterCustomizationString | string | `""` | Master customization |

**LookupType values:** the model default is `"default"` (omitted when matching). `"standard"` also appears in real archives; both are accepted on read.

**Master chain property names:** The `name` field supports dot-separated navigation paths:
- `Тип` — direct master reference (has `isMaster: true`)
- `Тип.Наименование` — master's attribute (usually `visible: false` or with `lookupType: default`)
- `Модель.Производитель.Наименование` — two-level deep navigation
- `Ответственный.Фамилия` — master attribute displayed alongside the master reference

### DetailInViewYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Detail name |
| 2 | viewName | string | `""` | Detail view name |
| 3 | loadOnLoadAggregator | bool | `true` | Load with aggregator |
| 4 | path | string | `""` | Layout path |
| 5 | caption | string | `""` | Display caption |
| 6 | visible | bool | `true` | Is visible |

## ClassStorageTypeYamlModel

Defines storage columns for a class.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| storage | string | `""` | Storage name |
| name | string | `""` | Column name |
| type | string | `""` | Column type |
| index | string | `""` | Index name |
| notNull | bool | `false` | NOT NULL constraint |
| length | int | `0` | Column length |
| precision | int | `0` | Column precision |

## data-object-types.yml

Maps to `DataObjectTypesYamlModel`. Links class names to container forms.

```yaml
types:
  - className: Класс1
    newContainerName: Класс1L
    editContainerName: Класс1E
```

## property-lookup.yml

Maps to `PropertyLookupYamlModel`. Defines lookup configurations for a form class.

```yaml
# Real example from ОборудованиеE/property-lookup.yml
lookups:
  - propertyName: Тип
    containerName: ТипОборудованияL
  - propertyName: Статус
    containerName: СтатусОборудованияL
  - propertyName: Ответственный
    containerName: СотрудникL
  - propertyName: Модель
    containerName: МодельОборудованияL
```

### PropertyLookupEntryYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | propertyName | string | `""` | Property that has a lookup |
| 2 | containerName | string | `""` | List form to open for lookup selection |

## containers.yml

Maps to `ContainersYamlModel`. Defines navigation menu entries (typically in the root stage class, e.g. `Maintenance/containers.yml`).

```yaml
# Real example from Maintenance/containers.yml
containers:
  - className: ОборудованиеL
    menuPath: Оборудование
    caption: Оборудование
  - className: ДоговорL
    menuPath: Оборудование
    caption: Договоры
  - className: СотрудникL
    menuPath: Справочники
    caption: Сотрудники
```

### ContainerEntryYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | className | string | `""` | List form class name |
| 2 | menuPath | string | `""` | Navigation menu group path |
| 3 | caption | string | `""` | Display caption |
| 4 | description | string | `""` | Description (optional) |
| 5 | url | string | `""` | URL path (optional) |
