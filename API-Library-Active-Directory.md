[Home](Home) / [API Library](API-Library) / [Active Directory](API-Library-Active-Directory)

API Library Active Directory

### API Library Active Directory to search User in the configured Domain. The  API Library Active Directory Methods list with Parameters, Return examples.

#### Configuration
<details>
<summary>
Configuration- Details  
</summary>  

Configuration of Active Directory variables at `App.config`.

```java script
<configuration>
	<AppSettings>
		<!-- Active Directory - Domain -->
		<add key="API_AD_DOMAIN" value="" />
		<!-- Active Directory - Path -->
		<add key="API_AD_PATH" value="" />
		<!-- Active Directory - Username -->
		<add key="API_AD_USERNAME" value="" />
		<!-- Active Directory - Username -->
		<add key="API_AD_PASSWORD" value="" />
		<!-- Active Directory - Attribute for Username -->
		<add key="API_AD_ATTRIBUTE_USERNAME" value="cn" />
		<!-- Active Directory - Attribute for Email -->
		<add key="API_AD_ATTRIBUTE_EMAIL" value="mail" />
		<!-- Active Directory - Attribute for First Name -->
		<add key="API_AD_ATTRIBUTE_FIRSTNAME" value="givenName" />
		<!-- Active Directory - Attribute for Last Name -->
		<add key="API_AD_ATTRIBUTE_LASTNAME" value="sn" />
	</AppSettings>
</configuration>
```

</details>


<hr>

## Search
<details>
<summary>
Search- Details  
</summary>  
Search for User at Active Directory in the configured Domain. Returns the Active Directory User.

**Method:** `API.ActiveDirectory.Search`

**Parameters:** `template`

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- | 
|`username`  | String  |  |username |

**Return:** `The Active Directory User` or `null`

</details>

<hr>

## IsAuthenticated
<details>
<summary>
IsAuthenticated- Details  
</summary>  
Checks if the user is authenticated against Active Directory. Returns the Active Directory User.

**Method:** `API.ActiveDirectory.IsAuthenticated`

**Parameters:** `template`

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- | 
|`userPrincipal`  | String  |  |userPrincipal |

**Return:** `true` or `false`

</details>