[Home](Home) / [API Library](API-Library) / [ADO](API-Library-ADO)

### API Library ADO handle SQL Server. The  API Library ADO Methods list with Parameters, Return examples.

#### Configuration
<details>
<summary>
Configuration - Details  
</summary>  

Configuration of ADO variables at `App.config`.

More details about **The Server API Library** Configuration at [Configuration](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Configuration)

</details>


<hr>

## ADO

API Library ADO handle SQL Server
Open Connection to Data Base (`defaultConnection`).


**Method:** `API.ADO.ADO`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`connectionName`  | String  | `API_ADO_DEFAULT_CONNECTION` | default Connection  |

**Return:** `Void`.

<hr>

## Open Connection

Open Connection to Data Base.


**Method:** `API.ADO.OpenConnection`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`connectionName`  | String  | `API_ADO_DEFAULT_CONNECTION` | default Connection  |

**Return:** `void`.

<hr>

## Close Connection

Close Connection to Data Base.

**Method:** `API.ADO.CloseConnection`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`onDispose`  | Bool | `false` | default Connection  |

**Return:** `void`.

<hr>

## Start Transaction

Start Transaction on active Data Base Connection.

**Method:** `API.ADO.StartTransaction`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`transactionIsolation`  | IsolationLevel| `IsolationLevel.Snapshot` | Isolation Level  |

More detail Snapshot Isolation Level SQL Server at [Snapshot Isolation Level SQL Server](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/sql/snapshot-isolation-in-sql-server)

**Return:** `void`.

</details>

<hr>

## Reset Transaction

Reset Transaction on active Data Base Connection.

**Method:** `API.ADO.ResetTransaction`

**Parameters:** `N/A`

**Return:** `void`.

<hr>

## Commit Transaction

Commit Transaction on active Data Base Connection.

**Method:** `API.ADO.CommitTransaction`

**Parameters:** `N/A`

**Return:** `void`.

<hr>

## Rollback Transaction

Rollback Transaction on active Data Base Connection.

**Method:** `API.ADO.RollbackTransaction`

**Parameters:** `N/A`

**Return:** `void`.

<hr>

## ExecuteNonQueryProcedure

Execute Non Query Procedure on active Data Base Connection.

**Method:** `API.ADO.ExecuteNonQueryProcedure`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`procedureName`  | String  |  | Procedure Name|
|`inputParams`  | Array[`ADO_inputParams`]| `inputParams` | Input Params|
|`returnParam`  | `object` |  | Return Param |
|`outputParam`  | `object` | `ADO_outputParam` | Output Param|

`ADO_inputParams`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`name`  | `string` |  | name|
|`value`  | `dynamic` |  | value|
|`typeName`  | `string` |  | typeName|

`returnParam`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`name`  | `string` |  | name|
|`value`  | `string` |  | value|

`outputParam`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`name`  | `string` |  | name|
|`value`  | `string` |  | value|

**Return:** `void`.

<hr>

## ExecuteBulkCopy

Execute Bulk Copy on active Data Base Connection.

**Method:** `API.ADO.ExecuteBulkCopy`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`destinationTableName`  | String  |  | Destination Table Name |
|`mappings`  | Array[`SqlBulkCopyColumnMapping`]|  | Mappings |
|`dt`  | `object` |  | `DataTable ` object|
|`useCurrentTransaction`  | `Bool` | `false` | Use Current Transaction |
|`copyOptions`  | `enum` | `SqlBulkCopyOptions.Default` | Copy Options|

`SqlBulkCopyColumnMapping` Parameter

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DestinationColumn`  | `string` |  | Destination Column|
|`DestinationOrdinal`  | `int` |  | Destination Ordinal|
|`SourceColumn`  | `int` |  | Source Column|
|`SourceOrdinal`  | `string` |  | Source Ordinal|

<details>
<summary>
`SqlBulkCopyOptions` enum Parameter - Details  
</summary>  

More details about the SqlBulkCopyOptions Enum at [SqlBulkCopyOptions Enum](https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlbulkcopyoptions?view=netframework-4.8&viewFallbackFrom=netframework-4.72)

</details>

**Return:** `void`.

</details>

<hr>

## Execute Reader Procedure
<details>
<summary>
Execute Reader Procedure - Details  
</summary>  

Execute Reader Procedure on active Data Base Connection.

**Method:** `API.ADO.ExecuteReaderProcedure`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`destinationTableName`  | String  |  | Destination Table Name |
|`procedureName`  | `String` |  | Procedure Name|
|`inputParams`  | Array[`ADO_inputParams`]|  | Input Params|

`ADO_inputParams` Parameter

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`name`  | `string` |  | name|
|`value`  | `dynamic` |  | value|
|`typeName`  | `string` |  | typeName|

**Return:** `ADO_readerOutput` object.

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`hasData`  | bool|  | hasData |
|`sizeInByte`  | `int` |  | sizeInByte|
|`timeInSec`  | `float` |  | timeInSec|
|`meta`  | Array[`dynamic`]|  | meta object|
|`data`  | Array[`dynamic`]|  | data object|

</details>

<hr>

## Dispose
<details>
<summary>
Dispose - Details  
</summary>  

Dispose all resources and close Data Base Connection.

**Method:** `API.ADO.Dispose`

**Parameters:** `N/A`

**Return:** `void`.

</details>