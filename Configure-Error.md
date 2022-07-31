# Configure Error 

If you got any kind of error that related to Configuration or Error Code `405` then you have to understand that the error is related to `Configure` Error. 

* Update your `web.config` file with this code 

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
	
	<modules>
	<remove name="WebDAVModule"/>
	</modules>
      <handlers>
	  <remove name="WebDAV"/>
        <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet" arguments=".\IPD.Api.dll" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout" hostingModel="inprocess" />
    </system.webServer>
  </location>
</configuration>
```
* Restart your Application then your problem will be solved