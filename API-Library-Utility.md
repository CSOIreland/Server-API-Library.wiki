[Home](Home) / [API Library](API-Library) / [Utility](API-Library-Utility)

### API Library Utility various Utilities. The  API Library Utility Methods list with Parameters, Return examples.

<hr>

## GetMD5
<details>
<summary>
GetMD5 - Details  
</summary>  

Generate the MD5 hash of the input parameter. Returns `String`

**Method:** `API.Utility.GetMD5`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`input`  | String  |  | Input String  |

**Return:** `String`

**Code usage C# example:** 

```C#
var signature = Utility.GetMD5(Utility.GetCustomConfig("APP_SALSA") + DTO.MtrInput);
```

</details>

<hr>

## GetSHA256
<details>
<summary>
GetSHA256 - Details  
</summary>  

Geberate the SHA256 hash of the input parameter. Returns `String`


**Method:** `API.Utility.GetSHA256`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`input`  | String  |  | Input String  |

**Return:** `String`

</details>

<hr>

## JsonSerialize_IgnoreLoopingReference
<details>
<summary>
JsonSerialize_IgnoreLoopingReference - Details  
</summary>  

Serialize to JSON ignoring looping references. Returns JSON `String`


**Method:** `API.Utility.JsonSerialize_IgnoreLoopingReference`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`input`  | dynamic|  | Input dynamic|

**Return:** JSON `String`

</details>

<hr>

## JsonDeserialize_IgnoreLoopingReference
<details>
<summary>
JsonDeserialize_IgnoreLoopingReference - Details  
</summary>  

Deserialize from JSON ignoring looping references. Returns `dynamic`


**Method:** `API.Utility.JsonDeserialize_IgnoreLoopingReference`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`input`  | String  |  | Input String  |

**Return:** `dynamic`

</details>

<hr>

## GetCustomConfig
<details>
<summary>
GetCustomConfig - Details  
</summary>  

Get the value from a custom config by `sectionName` and `key` (or `key`only). Returns `String`

**Method:** `API.Utility.GetCustomConfig`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`sectionName`  | String  |  | Configuration Section Name|
|`key`  | String  |  | Configuration key|

**Return:** `String`

**Code usage C# example:** 

```C#
this.MtrInput = Utility.DecodeBase64ToUTF8((string)parameters["MtrInput"]);
```

</details>

<hr>

## DecodeBase64ToUTF8
<details>
<summary>
DecodeBase64ToUTF8 - Details  
</summary>  

Decode a `base64` data into a C# UTF8 string, which covers for both UTF8 and UTF16. Returns `String`


**Method:** `API.Utility.DecodeBase64ToUTF8`

**Parameters:** 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`data`  | String  |  | Data String  |

**Return:** `String`

**Code usage C# example:** 

```C#
this.MtrInput = Utility.DecodeBase64ToUTF8((string)parameters["MtrInput"]);
```

</details>