# Class Schema Reference: class.yml, views, attributes, methods, form-views

## classes/{ClassName}/class.yml

The class definition file. Maps to `ClassYamlModel`.

```yaml
name: Класс1
nameStr: Класс1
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

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Class name (business key) |
| 2 | nameStr | string | `""` | String representation of name |
| 3 | stereotype | string | `""` | Class stereotype (e.g., "implementation") |
| 4 | description | string | `""` | Description |
| 5 | stored | bool | `true` | Persist in database |
| 6 | caption | string | `""` | Display caption |
| 7 | storage | string | `""` | Database table/storage name |
| 8 | publishName | string | `""` | OData publish name |
| 9 | primaryKeyStorage | string | `""` | Primary key storage name |
| 10 | loadingOrder | string | `""` | Loading order expression |
| 11 | storeInstancesInType | string | `""` | Store instances in type |
| 12 | packet | string | `""` | Package name |
| 13 | namespacePostfix | string | `""` | Namespace postfix |
| 14 | trim | bool | `true` | Trim string values |
| 15 | onlyShowSelectedValue | bool | `false` | Show only selected value |
| 16 | autoAltered | bool | `true` | Auto-altered class |
| 17 | pbCustomAttributes | bool | `true` | Generate custom attributes |
| 18 | pbMembers | bool | `true` | Generate members |
| 19 | pbGetViewsForForm | bool | `true` | Get views for form |
| 20 | generateDependedForm | bool | `false` | Generate dependent form |
| 21 | fixDependedForm | bool | `false` | Fix dependent form |
| 22 | standartDesktop | bool | `true` | Standard desktop |
| 23 | hierarchicalMaster | string | `""` | Hierarchical master property |
| 24 | businessServerClass | string | `""` | Business server class name |
| 25 | businessServerEvents | string | `"OnAllEvents"` | Business server events |
| 26 | scriptName | string | `""` | Script name |
| 29 | listFormOperationsStr | string | `""` | List form operations |
| 30 | editFormOperationsStr | string | `""` | Edit form operations |
| 31 | expandOperations | string | `"False"` | Expand operations |
| 32 | accessType | string | `"none"` | Access type: none, this, thisAndDetails, all |
| 33 | disableAllRightChecks | bool | `false` | Disable all right checks |
| 34 | auditEnabled | bool | `false` | Enable audit for class |
| 35 | addAuditFields | bool | `false` | Add audit fields |
| 36 | useDefaultView | bool | `false` | Use default view |
| 37 | insertAudit | bool | `false` | Audit inserts |
| 38 | insertAuditViewName | string | `"AuditView"` | Insert audit view name |
| 39 | deleteAudit | bool | `false` | Audit deletes |
| 40 | deleteAuditViewName | string | `"AuditView"` | Delete audit view name |
| 41 | updateAudit | bool | `false` | Audit updates |
| 42 | updateAuditViewName | string | `"AuditView"` | Update audit view name |
| 43 | selectAudit | bool | `false` | Audit selects |
| 44 | selectAuditViewName | string | `"AuditView"` | Select audit view name |
| 45 | formUrl | string | `""` | Form URL |
| 46 | writeMode | string | `"Synchronous"` | Write mode |
| 47 | auditConnectionStringName | string | `""` | Audit connection string name |
| 48 | auditWinServiceUrl | string | `""` | Audit Windows service URL |
| 49 | writeSessions | bool | `false` | Write sessions |
| 50 | attributes | List\<AttributeYamlModel\> | `[]` | Class attributes |
| 51 | methods | List\<MethodYamlModel\> | `[]` | Class methods |
| 52 | formViews | List\<FormViewYamlModel\> | `[]` | Form-view mappings |
| 53 | classStorageTypes | List\<ClassStorageTypeYamlModel\> | `[]` | Storage type definitions |

## AttributeYamlModel

Defines a property/field of a class.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Attribute name |
| 2 | type | string | `""` | .NET type name |
| 3 | modifier | string | `"Public"` | Access modifier |
| 4 | description | string | `""` | Description |
| 5 | notStored | bool | `false` | Not stored in DB |
| 6 | pbCustomAttributes | bool | `true` | Custom attributes |
| 7 | stored | bool | `true` | Is stored |
| 8 | defaultValue | string | `""` | Default value expression |
| 9 | dataObjectType | string | `""` | Data object type |
| 10 | typeName | string | `""` | Type name |
| 11 | typeInfo | string | `""` | Type info |
| 12 | order | int | `0` | Display order (порядковый номер, `Attribute.OrderNum`) |
| 13 | isOrder | bool | `false` | Флаг сортировки: по этому атрибуту объекты класса упорядочиваются в DetailArray (`Attribute.Order`). Имя `isOrder`, т.к. `order` занят порядковым номером |
| 14 | isNullable | bool | `false` | Nullable |
| 14 | isPrimaryKey | bool | `false` | Primary key |
| 15 | hint | string | `""` | Hint text |
| 16 | storage | string | `""` | Storage name |
| 17 | publishName | string | `""` | OData publish name |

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
| 3 | editFormOperationsStr | string | `""` | Edit form operations |
| 4 | hierarchicalMaster | string | `""` | Hierarchical master |
| 5 | propertyLookupStr | string | `""` | Property lookup string |
| 6 | listFormOperationsStr | string | `""` | List form operations |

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
| 6 | lookupType | string | `"standard"` | Lookup type: "standard", "default", or other |
| 7 | masterPropertyName | string | `""` | Master property name |
| 8 | masterCustomizationString | string | `""` | Master customization |

**LookupType values:** `"standard"` (default, omitted if matching), `"default"` (commonly seen in real archives), and potentially other custom values. Both `"standard"` and `"default"` are valid.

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
