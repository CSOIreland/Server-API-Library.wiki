[Home](Home) / [API Library](API-Library) / [ADO](API-Library-ADO)

API Library ADO

### API Library ADO handle SQL Server. The  API Library ADO Methods list with Parameters, Return examples.

#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of ADO variables at `App.config`.

```java script
<configuration>
	<AppSettings>
		<!-- ADO - Default Connection Name -->
		<add key="API_ADO_DEFAULT_CONNECTION" value="defaultConnection" />
		<!-- ADO - Execution timeout in seconds -->
		<add key="API_ADO_EXECUTION_TIMEOUT" value="600" />
		<!-- ADO - Bulk Copy timeout in seconds -->
		<add key="API_ADO_BULKCOPY_TIMEOUT" value="600" />
		<!-- ADO - Bulk Copy BatchSize in rows (below 5000 to avoid Table locking) -->
		<add key="API_ADO_BULKCOPY_BATCHSIZE" value="4999" />		
	</AppSettings>
	<connectionStrings>
		<add name="defaultConnection" connectionString="Server=;Initial Catalog=;User ID=;Password=;Persist Security Info=False;Column Encryption Setting=enabled;" />
	</connectionStrings>
</configuration>
```

</details>


<hr>

## ADO
<details>
<summary>
ADO - Details  
</summary>  

API Library ADO handle SQL Server
Open Connection to Data Base.


**Method:** `API.ADO.ADO`

**Parameters:** `connectionName`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`connectionName`  | String  | `API_ADO_DEFAULT_CONNECTION` | default Connection  |

**Return:** Access to SQL Server.

</details>

<hr>

## Open Connection
<details>
<summary>
Open Connection- Details  
</summary>  

Open Connection to Data Base.


**Method:** `API.ADO.OpenConnection`

**Parameters:** `connectionName`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`connectionName`  | String  | `API_ADO_DEFAULT_CONNECTION` | default Connection  |

**Return:** `void`.

</details>