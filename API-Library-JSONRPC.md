[Home](Home) / [API Library](API-Library) / [JSONRPC](API-Library-JSONRPC)

API Library JSONRPC

### The JSONRPC API library. JSON-RPC is a stateless, light-weight remote procedure call (RPC) protocol. 
* JSON RPC API following specifications at [JSON RPC Specification](http://www.jsonrpc.org/specification). 
* [Client Making an API Request](https://github.com/CSOIreland/PxStat/wiki/Client-Making-an-API-Request)

The  API Library JSONRPC Methods list with Parameters, Return examples.


#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of JSONRPC variables at `App.config`.

```java script
<configuration>
	<AppSettings>
		<!-- JSONRPC - Success response (case sensitive) -->
		<add key="API_JSONRPC_SUCCESS" value="success" />
		<!-- JSONRPC - Windows Authentication [ANONYMOUS, WINDOWS, ANY] -->
		<add key="API_JSONRPC_AUTHENTICATION_TYPE" value="WINDOWS" />
	</AppSettings>
</configuration>
```

</details>


<hr>

## ProcessRequest
<details>
<summary>
ProcessRequest- Details  
</summary>  

The JSONRPC API library. JSON-RPC is a stateless, light-weight remote procedure call (RPC) protocol.
JSON RPC API following specifications at http://www.jsonrpc.org/specification

**Method:** `API.JSONRPC.ProcessRequest`

**Parameters:** `template`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`context`  | HttpContext object|  | HttpContext object|

**Return:** `void`

</details>