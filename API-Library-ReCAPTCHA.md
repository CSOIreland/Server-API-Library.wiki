[Home](Home) / [API Library](API-Library) / [ReCAPTCHA](API-Library-ReCAPTCHA)

API Library ReCAPTCHA

### API Library ReCAPTCHA handle the Google ReCaptcha to validate human inputs in forms. The  API Library ReCAPTCHA Methods list with Parameters, Return examples.

#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of ReCAPTCHA variables at `App.config`.

```java script
<configuration>
	<AppSettings>
		<!-- ReCAPTCHA - Switch on [TRUE] or off [FALSE] the ReCaptcha -->
		<add key="API_RECAPTCHA_ENABLED" value="FALSE" />
		<!-- ReCAPTCHA - URL -->
		<add key="API_RECAPTCHA_URL" value="https://www.google.com/recaptcha/api/siteverify?secret={0}&amp;response={1}" />
		<!-- ReCAPTCHA - Private Key -->
		<add key="API_RECAPTCHA_PRIVATE_KEY" value="" />
	</AppSettings>
</configuration>
```

</details>

<hr>

## Validate
<details>
<summary>
Validate - Details  
</summary>  

Validate the encoded response against the Google server. Returns `Bool`


**Method:** `API.ReCAPTCHA.Validate `

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`encodedResponse`  | String  | Properties.Resources.ReCAPTCHA |default template  |

**Return:** `Bool`

</details>