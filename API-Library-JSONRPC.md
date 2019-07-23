[Home](Home) / [API Library](API-Library) / [JSONRPC](API-Library-JSONRPC)

API Library JSONRPC

### API Library JSONRPC are used Send an JSONRPC. The  API Library JSONRPC Methods list with Parameters, Return examples.

#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of JSONRPC variables at `App.config`.

```java script
<configuration>
	<AppSettings>
		<!-- JSONRPC - MAIL - Sender (it covers From and ReplyTo as well) -->
		<add key="API_JSONRPC_MAIL_SENDER" value="" />
		<!-- JSONRPC - SMTP - Server IP address -->
		<add key="API_JSONRPC_SMTP_SERVER" value="" />
		<!-- JSONRPC - SMTP - Port number -->
		<add key="API_JSONRPC_SMTP_PORT" value="" />
		<!-- JSONRPC - SMTP - Switch on [TRUE] or off [FALSE] the authentication -->
		<add key="API_JSONRPC_SMTP_AUTHENTICATION" value="FALSE" />
		<!-- JSONRPC - SMTP - Set the Username if authentication is required -->
		<add key="API_JSONRPC_SMTP_USERNAME" value="" />
		<!-- JSONRPC - SMTP - Set the Password if authentication is required -->
		<add key="API_JSONRPC_SMTP_PASSWORD" value="" />
		<!-- JSONRPC - SMTP - Switch on [TRUE] or off [FALSE] the SSL -->
		<add key="API_JSONRPC_SMTP_SSL" value="FALSE" />

		<!-- JSONRPC - TEMPLATE - Title -->
		<add key="API_JSONRPC_TEMPLATE_TITLE" value="" />
		<!-- JSONRPC - TEMPLATE - Sub Title -->
		<add key="API_JSONRPC_TEMPLATE_SUBTITLE" value="" />
		<!-- JSONRPC - TEMPLATE - Website Name -->
		<add key="API_JSONRPC_TEMPLATE_WEBSITE_NAME" value="" />
		<!-- JSONRPC - TEMPLATE - Website URL -->
		<add key="API_JSONRPC_TEMPLATE_WEBSITE_URL" value="" />
	</AppSettings>
</configuration>
```

</details>


<hr>

## Send
<details>
<summary>
Send - Details  
</summary>  

Send an JSONRPC by using the default template. Returns `void`


**Method:** `API.JSONRPC.Send`

**Parameters:** `template`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`template`  | String  | Properties.Resources.JSONRPC |default template  |

**Return:** `void`

</details>