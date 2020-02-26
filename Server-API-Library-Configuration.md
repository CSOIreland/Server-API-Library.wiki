[Home](Home) / [Configuration](Server-API-Library-Configuration) 

### Configure the homonym-um Entity (Class) of the Library
Each homonym-um Entity (Class) in the Library can be configured by amending the **Web.config** under the `<configuration><AppSettings>` section. 

#### API - JSONRPC
* `API_JSONRPC_SUCCESS` 
Set the standard value when returning a successful JSON-RPC operation 
* `API_JSONRPC_AUTHENTICATION_TYPE` 
Choose the type of Authentication between `ANONYMOUS`, `WINDOWS`, `ANY`. The `ANY` will attempt to automatically detect the available authentication type between `ANONYMOUS` and `WINDOWS`.
* `API_JSONRPC_STATELESS`
Set to `TRUE` to enable a fully stateless implementation. `FALSE` will otherwise raise an implicit session in order to serialize/control the flow of requests.
* `API_JSONRPC_MASK_PARAMETERS`
List the name of the input parameters (coma separated and case insensitive) to be masked in the logs for confidentiality reasons (i.e. passwords, confidential information)

```xml
<!-- JSONRPC - Success response (case sensitive) -->
<add key="API_JSONRPC_SUCCESS" value="success" />
<!-- JSONRPC - Windows Authentication [ANONYMOUS, WINDOWS, ANY] -->
<add key="API_JSONRPC_AUTHENTICATION_TYPE" value="ANY" />
<!-- JSONRPC - Stateless [TRUE, FALSE] -->
<add key="API_JSONRPC_STATELESS" value="FALSE" />
<!-- JSONRPC - Mask parameters (coma separated, case insensitive) -->
<add key="API_JSONRPC_MASK_PARAMETERS" value="" />
```

More details about API Library Active Directory at [API Library Active Directory](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-Active-Directory)

```xml
<configuration>
   ...
   <appSettings>
     <!-- Active Directory - Domain -->
    <add key="API_AD_DOMAIN" value="" />
    <!-- Active Directory - Path -->
    <add key="API_AD_PATH" value="" />
    <!-- Active Directory - Username -->
    <add key="API_AD_USERNAME" value="" />
    <!-- Active Directory - Password -->
    <add key="API_AD_PASSWORD" value="" />
   </appSettings>
  ...
</configuration>
```

  * #### <a id="API-ReCAPTCHA">API - ReCAPTCHA</a>

More details about API Library ReCAPTCHA at [API Library ReCAPTCHA](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-ReCAPTCHA)

```xml
<configuration>
   ...
   <appSettings>
    <!-- ReCAPTCHA - Switch on [TRUE] or off [FALSE] the ReCaptcha -->
    <add key="API_RECAPTCHA_ENABLED" value="FALSE" />
    <!-- ReCAPTCHA - URL -->
    <add key="API_RECAPTCHA_URL" value="https://www.google.com/recaptcha/api/siteverify?secret={0}&amp;response={1}" />
    <!-- ReCAPTCHA - Private Key -->
    <add key="API_RECAPTCHA_PRIVATE_KEY" value="" />

   </appSettings>
  ...
</configuration>
```

  * #### <a id="API-eMail">API - eMail</a>

More details about API Library eMail at [API Library eMail](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-eMail)

```xml
<configuration>
   ...
   <appSettings>
     <!-- EMAIL - MAIL - Sender (it covers From and ReplyTo as well) -->
     <add key="API_EMAIL_MAIL_SENDER" value="" />
     <!-- EMAIL - SMTP - Server IP address -->
     <add key="API_EMAIL_SMTP_SERVER" value="" />
     <!-- EMAIL - SMTP - Port number -->
     <add key="API_EMAIL_SMTP_PORT" value="" />
     <!-- EMAIL - SMTP - Switch on [TRUE] or off [FALSE] the authentication -->
     <add key="API_EMAIL_SMTP_AUTHENTICATION" value="FALSE" />
     <!-- EMAIL - SMTP - Set the Username if authentication is required -->
     <add key="API_EMAIL_SMTP_USERNAME" value="" />
     <!-- EMAIL - SMTP - Set the Password if authentication is required -->
     <add key="API_EMAIL_SMTP_PASSWORD" value="" />
     <!-- EMAIL - SMTP - Switch on [TRUE] or off [FALSE] the SSL -->
     <add key="API_EMAIL_SMTP_SSL" value="FALSE" />

    <!-- EMAIL - TEMPLATE - Datetime Mask  -->
    <add key="API_EMAIL_DATETIME_MASK" value="dd/MM/yyyy - HH:mm:ss" />

   </appSettings>
  ...
</configuration>
```

  * #### <a id="API-ADO">API - ADO</a>

More details about API Library ADO at [API Library ADO](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-ADO)

```xml
<configuration>
   ...
   <appSettings>
    <!-- ADO - Default Connection Name -->
    <add key="API_ADO_DEFAULT_CONNECTION" value="defaultConnection" />
    <!-- ADO - Execution timeout in seconds -->
    <add key="API_ADO_EXECUTION_TIMEOUT" value="600" />
    <!-- ADO - Bulk Copy timeout in seconds -->
    <add key="API_ADO_BULKCOPY_TIMEOUT" value="600" />
    <!-- ADO - Bulk Copy BatchSize in number of rows (below 5000) -->
    <add key="API_ADO_BULKCOPY_BATCHSIZE" value="4999" />

   </appSettings>
  ...
</configuration>
```

  * #### <a id="API-MemCacheD">API - MemCacheD</a>

More details about API Library MemCacheD at [API Library MemCacheD](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-MemCacheD)

```xml
<configuration>
   ...
   <appSettings>
        <!-- MemCacheD - Switch on [TRUE] or off [FALSE] the MemCacheD -->
	<add key="API_MEMCACHED_ENABLED" value="FALSE" />
	<!-- MemCacheD - Maximum validity in number of seconds that MemCacheD can handle (30 days = 2592000) -->
	<add key="API_MEMCACHED_MAX_VALIDITY" value="2592000" />
	<!-- MemCacheD - Salsa code to isolate the cache records form other applications or environments -->
	<add key="API_MEMCACHED_SALSA" value="domain.extension" />

   </appSettings>
  ...
</configuration>
```

  * #### <a id="API-DB-Connection-Strings">API - DB - Connection Strings</a>

```xml
<configuration>
   ...
   <connectionStrings>
    <add name="defaultConnection" connectionString="Server=X.X.X.XX;Initial Catalog=pxstat.XX;User ID=XXX;Password=XXX;Persist Security Info=False;Column Encryption Setting=enabled;" />
    <add name="msdbConnection" connectionString="Server=X.X.X.XX;Initial Catalog=msdb;User ID=XXX;Password=XXX;Persist Security Info=False;Column Encryption Setting=enabled;" />
  </connectionStrings>

  ...
</configuration>
```

  * #### <a id="API-CACHE-MemCacheD-enyim">API - CACHE - MemCacheD - `enyim`</a>

More details about API Library MemCacheD at [API Library MemCacheD](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-MemCacheD)

```xml
<configuration>
   ...  
    <enyim.com>
    <memcached protocol="Binary">
      <servers>
        <!-- N.B. Make sure you use the same ordering of nodes in every configuration you have -->
        <add address="X.X.X.XX" port="XXXXX" />
      </servers>
      <socketPool minPoolSize="10" maxPoolSize="20" connectionTimeout="00:00:10" deadTimeout="00:00:10" />
    </memcached>
  </enyim.com>
   
  ...
</configuration>
```

  * #### <a id="API-LOGGING-Log4Net">API - LOGGING - Log4Net</a>

More details about API Library MemCacheD at [API Library Logging](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library-Log)

```xml
<configuration>
   ...  
   <log4net>
    <root>
      <!-- Set the level to ERROR for Live/UAT and ALL for TD-->
      <level value="ALL"/>

      <appender-ref ref="FileAppender"/>
      <appender-ref ref="SmtpAppender"/>
      <appender-ref ref="AdoNetAppender"/>
    </root>

    <appender name="FileAppender" type="log4net.Appender.FileAppender">
      <!-- Set threshold to ERROR for Live/UAT and ALL for TD-->
      <threshold value="ALL"/>
      <file type="log4net.Util.PatternString" value="Logs\Log4Net.[%processid].log"/>
      <appendToFile value="true"/>
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%date [%thread] %level %class.%method:%line - %message%newline"/>
      </layout>
      <lockingModel type="log4net.Appender.FileAppender+InterProcessLock" />
    </appender>

    <appender name="SmtpAppender" type="log4net.Appender.SmtpAppender">
      <!-- Set threshold to ERROR for Live/UAT and OFF for TD-->
      <threshold value="OFF" />
      <!-- List of coma separated emails for the recipients -->
      <to value="" />
      <!-- Email of the sender -->
      <from value="" />
      <!-- Email's subject -->
      <subject type="log4net.Util.PatternString" value="Domain [Environment] - Error log" />
      <!-- SMTP IP address -->
      <smtpHost value="" />
      <!-- SMTP IP port -->
      <port value="25" />
      <authentication value="Basic" />
      <bufferSize value="1" />
      <lossy value="true" />
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%date [%thread] %level %class.%method:%line - %message%newline"/>
      </layout>
    </appender>

    <appender name="AdoNetAppender" type="log4net.Appender.AdoNetAppender">
      <!-- Set threshold to ERROR for Live/UAT and ALL for TD-->
      <threshold value="ALL" />
      <bufferSize value="1" />
      <connectionType value="System.Data.SqlClient.SqlConnection, System.Data, Version=1.0.3300.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" />
      <connectionString value="Server=X.X.X.XX;Initial Catalog=XXX.XXX;User ID=XXX;Password=XXX;Persist Security Info=False;Column Encryption Setting=enabled;" />
      <commandText value="INSERT INTO TD_LOGGING ([LGG_DATETIME],[LGG_THREAD],[LGG_LEVEL],[LGG_CLASS],[LGG_METHOD],[LGG_LINE],[LGG_MESSAGE],[LGG_EXCEPTION]) VALUES (@Datetime,@Thread,@Level,@Class,@Method,@Line,@Message,@Exception)" />
      <parameter>
        <parameterName value="@Datetime" />
        <dbType value="DateTime" />
        <layout type="log4net.Layout.RawTimeStampLayout" />
      </parameter>
      <parameter>
        <parameterName value="@Thread" />
        <dbType value="String" />
        <size value="8" />
        <layout type="log4net.Layout.PatternLayout">
          <conversionPattern value="%thread" />
        </layout>
      </parameter>
      <parameter>
        <parameterName value="@Level" />
        <dbType value="String" />
        <size value="8" />
        <layout type="log4net.Layout.PatternLayout">
          <conversionPattern value="%level" />
        </layout>
      </parameter>
      <parameter>
        <parameterName value="@Class" />
        <dbType value="String" />
        <size value="256" />
        <layout type="log4net.Layout.PatternLayout">
          <conversionPattern value="%class" />
        </layout>
      </parameter>
      <parameter>
        <parameterName value="@Method" />
        <dbType value="String" />
        <size value="256" />
        <layout type="log4net.Layout.PatternLayout">
          <conversionPattern value="%method" />
        </layout>
      </parameter>
      <parameter>
        <parameterName value="@Line" />
        <dbType value="String" />
        <size value="8" />
        <layout type="log4net.Layout.PatternLayout">
          <conversionPattern value="%line" />
        </layout>
      </parameter>
      <parameter>
        <parameterName value="@Message" />
        <dbType value="String" />
        <size value="-1" />
        <layout type="log4net.Layout.PatternLayout">
          <conversionPattern value="%message" />
        </layout>
      </parameter>
      <parameter>
        <parameterName value="@Exception" />
        <dbType value="String" />
        <size value="-1" />
        <layout type="log4net.Layout.ExceptionLayout" />
      </parameter>
    </appender>
  </log4net>
   
  ...
</configuration>
```

***

More details about the **Server API Library** at [Server API Library](https://github.com/CSOIreland/Server-API-Library/wiki).