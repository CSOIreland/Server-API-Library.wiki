[Home](Home) / [API Library](API-Library) / [Active Directory](API-Library-Active-Directory)

### API Library Active Directory to search User in the configured Domain. The  API Library Active Directory Methods list with Parameters, Return examples.

#### Configuration
<details>
<summary>
Configuration - Details  
</summary>  

Configuration of Active Directory variables at `App.config`.

More details about **The Server API Library** Configuration at [Configuration](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Configuration)

</details>

<hr>

## List

Search for User at Active Directory in the configured Domain. Returns the Active Directory User.

**Method:** `API.ActiveDirectory.List`

**Parameters:** 

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- | 
|`username`  | String  | null |username |

**Return:** `The Active Directory User` or `null`

<hr>

## Search

Search for User at Active Directory in the configured Domain. Returns the Active Directory User.

**Method:** `API.ActiveDirectory.Search`

**Parameters:** 

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- | 
|`username`  | String  |  |username |

**Return:** `The Active Directory User` or `null`

<hr>

## IsAuthenticated

Checks if the user is authenticated against Active Directory.

**Method:** `API.ActiveDirectory.IsAuthenticated`

**Parameters:** 

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- | 
|`userPrincipal`  | String  |  |userPrincipal |

**Return:** `Boolean`

