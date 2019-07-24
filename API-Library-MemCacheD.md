[Home](Home) / [API Library](API-Library) / [MemCacheD](API-Library-MemCacheD)

API Library MemCacheD

### API Library MemCacheD handling Memory Cache based on the Enyim client. The  API Library MemCacheD Methods list with Parameters, Return examples.

* MemCacheD following specifications at [MemCacheD Specification](https://memcached.org/).
* [GitHub Enyim Memcached](https://github.com/enyim/EnyimMemcached)
* [GitHub Enyim Memcached Wiki](https://github.com/enyim/EnyimMemcached/wiki)

#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of MemCacheD variables at `App.config`.

```java script
<configuration>
	<AppSettings>
		<!-- MemCacheD - Switch on [TRUE] or off [FALSE] the MemCacheD -->
		<add key="API_MEMCACHED_ENABLED" value="FALSE" />
		<!-- MemCacheD - Maximum validity in number of seconds that MemCacheD can handle (30 days = 2592000) -->
		<add key="API_MEMCACHED_MAX_VALIDITY" value="2592000" />
		<!-- MemCacheD - Salsa code to isolate the cache records form other applications or environments -->
		<add key="API_MEMCACHED_SALSA" value="subdomain.domain.extension" />		
	</AppSettings>
	<enyim.com>
		<memcached protocol="Binary">
			<servers>
				<!-- N.B. Make sure you use the same ordering of nodes in every configuration you have -->
				<add address="" port="11211" />
			</servers>
			<socketPool minPoolSize="10" maxPoolSize="20" connectionTimeout="00:00:10" deadTimeout="00:00:10" />
		</memcached>
	</enyim.com>
</configuration>
```

</details>


<hr>

## Store_ADO
<details>
<summary>
Store_ADO- Details  
</summary>  

`Store_ADO` is an in-memory key-value store for small chunks of arbitrary data (strings, objects) from results of database calls (ADO). Returns `Bool`.

**Method:** `API.MemCacheD.Store_ADO`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`nameSpace`  | String  | |Name Space  |
|`procedureName`  | String  | |Procedure Name|
|`inputParams`  | Array [`ADO_inputParams`]| |Input Params Object|
|`data`  | dynamic | |data|
|`expiresAt`  | DateTime | new DateTime(0) |Expires At Date Time |
|`validFor`  | TimeSpan| new TimeSpan(0) | Valid For Time Period |
|`repository`  | String  | null| Repository|

`ADO_inputParams` - Parameter

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`name`  | `string` |  | name|
|`value`  | `dynamic` |  | value|
|`typeName`  | `string` |  | typeName|

**Return:** `Bool`

</details>