[Home](Home) / [API Library](API-Library) / [ReCAPTCHA](API-Library-ReCAPTCHA)

### API Library ReCAPTCHA handle the Google ReCaptcha to validate human inputs in forms. The  API Library ReCAPTCHA Methods list with Parameters.

More details about ReCAPTCHA v2 at [ReCAPTCHA](https://developers.google.com/recaptcha/intro)

#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of ReCAPTCHA variables at `App.config`.

More details about **The Server API Library** Configuration at [Configuration](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Configuration)

</details>

<hr>

## Validate

Validate the encoded response against the Google server. Returns `Bool`


**Method:** `API.ReCAPTCHA.Validate `

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`encodedResponse`  | String  | Properties.Resources.ReCAPTCHA |default template  |

**Return:** `Boolean` (true or false)
