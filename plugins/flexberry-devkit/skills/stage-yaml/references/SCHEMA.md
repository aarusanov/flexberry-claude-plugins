# Schema Reference: manifest.yml, stage.yml, type-maps, users, externals, typedefs, controltypes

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
defaultBaseClass: DataObject
mssqlConnectionString: Server=.;Database=MyStage;Trusted_Connection=True;
auditEnabled: true
```

### All Properties

`#` equals the real `[YamlMember(Order = N)]` value. Only the properties filled by `StageMapper` are listed (these are the ones that can appear in `stage.yml`).

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 3 | name | string | `""` | Stage name |
| 4 | description | string | `""` | Stage description |
| 5 | company | string | `""` | Company name |
| 6 | product | string | `""` | Product name |
| 7 | copyright | string | `""` | Copyright info |
| 8 | version | string | `""` | Version string |
| 9 | dataObjectNameSpace | string | `""` | Data object namespace |
| 11 | sqlPath | string | `""` | SQL scripts path |
| 12 | defaultBaseClass | string | `""` | Default base class name |
| 13 | defaultDetailArrayClass | string | `""` | Default detail array class |
| 14 | mssqlConnectionString | string | `""` | MS SQL connection string (mapped from `Stage.ConnectionString`) |
| 15 | oracleConnectionString | string | `""` | Oracle connection string |
| 16 | postgreConnectionString | string | `""` | PostgreSQL connection string |
| 17 | auditEnabled | bool | `false` | Enable audit |
| 18 | isAuditDatabaseLocal | bool | `true` | Audit DB is local |
| 19 | isReportDatabaseLocal | bool | `false` | Report DB is local |
| 20 | doNotDeleteExtraTables | bool | `false` | Don't delete extra tables |
| 21 | defaultWriteMode | string | `"Synchronous"` | Default write mode |

> **Not emitted in `stage.yml`:** the model also declares `formatVersion`(1), `format`(2) and `sourceCodeCSPath`(10), but `StageMapper` never fills them, so they stay at default and are omitted. `formatVersion`/`format`/`stageName`/`createdAt`/`tool` belong to `manifest.yml` instead.

**Omit defaults:** Only properties with non-default values appear in the YAML.

## type-maps/{technology}.yml

Type maps define how .NET types map to database-specific types. Four technologies, each in its own file: `type-maps/cs.yml`, `type-maps/mssql.yml`, `type-maps/oracle.yml`, `type-maps/postgre.yml`.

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

## users/{userId}.yml

Per-user role assignment, serialized directly as a `Dictionary<string, string>` (there is no dedicated POCO model — `UserInStageYamlModel` exists in code but is unused/orphaned).

```yaml
applicationUserName: someuser
access: Write                     # default "Read" when omitted
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| applicationUserName | string | `""` | User/login name |
| access | string | `"Read"` | Access level (string form of the `Access` enum value) |

## externals/&lt;folder&gt;/ — external stages

When a Stage references external (linked) stages, each external stage's records are written under a nested prefix `externals/<folder>/` (a full Stage subtree: `stage.yml`, `classes/`, `associations/`, etc.). On read, subfolders of `externals/` are discovered and deserialized as additional stages and feed the `ExternalClassCache`. This is advanced/optional metadata — most archives have no `externals/` folder.

## typedefs/{Name}.yml

Custom type definition. Maps to `TypeDefinitionYamlModel`.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Type definition name (business key) |
| 2 | description | string | `""` | Description |
| 3 | type | string | `""` | Underlying type |
| 4 | assemblyName | string | `""` | Assembly name |

## controltypes/{Name}.yml

Control type registration. Maps to `ControlTypeYamlModel`.

| # | Property | Type | Default | Description |
|---|----------|------|---------|-------------|
| 1 | name | string | `""` | Control type name (business key) |
| 2 | description | string | `""` | Description |
| 3 | typeName | string | `""` | .NET type name of the control |
| 4 | assemblyName | string | `""` | Assembly name |
