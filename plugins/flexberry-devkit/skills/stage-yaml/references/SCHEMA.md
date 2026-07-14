# Schema Reference: manifest.yml, stage.yml, type-maps, additional-settings

## manifest.yml

The archive manifest. **Always present** in a valid .fdy archive.

```yaml
formatVersion: '1.0'        # Always "1.0"
format: fdy                  # Always "fdy"
tool: Flexberry Designer Enterprise
stageName: MyStage           # Stage.Name
createdAt: 2025-01-15T10:30:00Z  # ISO 8601 UTC
```

| Field | Type | Default | Required |
|-------|------|---------|----------|
| formatVersion | string | `"1.0"` | yes |
| format | string | `"fdy"` | yes |
| tool | string | `"Flexberry Designer Enterprise"` | yes |
| stageName | string | `""` | yes |
| createdAt | DateTime? | null | yes |

## stage.yml

Root Stage properties. Maps to `StageYamlModel`.

```yaml
name: MyStage
company: MyCompany
product: MyProduct
dataObjectNameSpace: MyCompany.MyProduct
sourceCodeCSPath: ./src
defaultBaseClass: DataObject
auditEnabled: true
```

### All Properties

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Stage name |
| 2 | description | string | `""` | Stage description |
| 3 | company | string | `""` | Company name |
| 4 | product | string | `""` | Product name |
| 5 | copyright | string | `""` | Copyright info |
| 6 | version | string | `""` | Version string |
| 7 | dataObjectNameSpace | string | `""` | Data object namespace |
| 8 | sourceCodeCSPath | string | `""` | C# source code path |
| 9 | sqlPath | string | `""` | SQL scripts path |
| 10 | defaultBaseClass | string | `""` | Default base class name |
| 11 | defaultDetailArrayClass | string | `""` | Default detail array class |
| 12 | connectionString | string | `""` | MS SQL connection string |
| 13 | oracleConnectionString | string | `""` | Oracle connection string |
| 14 | postgreConnectionString | string | `""` | PostgreSQL connection string |
| 15 | auditEnabled | bool | `false` | Enable audit |
| 16 | isAuditDatabaseLocal | bool | `true` | Audit DB is local |
| 17 | isReportDatabaseLocal | bool | `false` | Report DB is local |
| 18 | doNotDeleteExtraTables | bool | `false` | Don't delete extra tables |
| 19 | defaultWriteMode | string | `"Synchronous"` | Default write mode |

**Omit defaults:** Only properties with non-default values appear in the YAML.

## type-maps/{technology}.yml

Type maps define how .NET types map to database-specific types. Four technologies: `cs`, `sql`, `oracle`, `postgre`.

Maps to `TypeMapYamlModel` with `Entries` dictionary.

### Current Format (dictionary)

The current code serializes `TypeMapYamlModel.Entries` as a nested dictionary:

```yaml
# type-maps/cs.yml (current code output)
entries:
  bool:
    typeName: System.Boolean
  int:
    typeName: System.Int32
  NullableDateTime:
    typeName: ICSSoft.STORMNET.UserDataTypes.NullableDateTime
    assemblyDllName: ICSSoft.STORMNET.UserDataTypes.dll
```

### Legacy Flat Format (for reading older archives)

Older archives may use a **flat dictionary** without the `entries:` wrapper:

```yaml
# type-maps/cs.yml (legacy flat format — real archives)
bool:
  typeName: System.Boolean
int:
  typeName: System.Int32
string:
  typeName: System.String
NullableDateTime:
  typeName: ICSSoft.STORMNET.UserDataTypes.NullableDateTime
  assemblyDllName: ICSSoft.STORMNET.UserDataTypes.dll
WebFile:
  typeName: ICSSoft.STORMNET.UserDataTypes.WebFile
  assemblyDllName: ICSSoft.STORMNET.UserDataTypes.dll
```

**Both formats must be supported when reading.** When writing, use the current `entries:` format.

### TypeMapValueYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | typeName | string | `""` | Full .NET type name |
| 2 | assemblyDllName | string | `""` | Assembly DLL name (optional, for non-standard types) |

**Legacy format** (still supported for reading): `types` list with `key`, `typeName`, `assemblyDllName`.

## additional-settings.yml

Plugin settings as key-value pairs. Maps to `AdditionalSettingsYamlModel`.

```yaml
settings:
  - key: SomeSetting
    value: SomeValue
  - key: AnotherSetting
    value: AnotherValue
```

### AdditionalSettingEntryYamlModel

| Property | Type | Default |
|----------|------|---------|
| key | string | `""` |
| value | string | `""` |

## modulesettings/{ModuleSettingTypeName}.yml

Module settings store plugin configuration as XML. Maps to `ModuleSettingYamlModel`.

```yaml
# modulesettings/AdditionalScripts.yml
moduleSettingTypeName: AdditionalScripts
valueXML: <AdditionalScripts><PreScript></PreScript><PostScript></PostScript><IsRightsDatabaseLocal>true</IsRightsDatabaseLocal></AdditionalScripts>
```

### ModuleSettingYamlModel

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | moduleSettingTypeName | string | `""` | Setting type identifier |
| 2 | valueXML | string | `""` | Configuration as XML string |

**Note:** The `valueXML` field contains raw XML content. Common settings include `AdditionalScripts`, `DRV`, etc.
