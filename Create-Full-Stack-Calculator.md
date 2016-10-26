This tutorial will guide you through creating full stack application based on with WebApi hosted in Saturn72 context and AngulerJS SPA client.

__Note: We recommend you read the tutorial at [[Create Your First Saturn72 Applications|Create Your First Saturn72 Applications]] as starting point to this one.

##What we will create?
We will create full stacked application (server + client) WebApi, Owin based application that uses most of Saturn72 features.
We will go through the application dev process step by step and in each step we will add more functinality.

##Final System Requirements
- Simple calculator that adds/subtract/multiples/divides 2 numbers
- WebApi layers with json based request/response objects
- Support for Identity(Authorization and Authentication)
- Support for CORS
- AngularJS based UI

##Step 1: Create server host
###Create the hosting project
After forking or sub-module Saturn72, create new console application project named `Calculator.Server.App` under `Apps\Calculator\Server` in your solution. 
This project sole role is to trigger the application we will create. The reason we decided to go this way is so you will be easily move your application to another hosting container (like IIS) without any dependency or constraint to the system we develop in the next steps.

####Setup project Configuration files
* Add the next section to the `App.config`:
```xml
<configSections>
    <section name="saturn72Config" type="Saturn72.Core.Configuration.Saturn72Config, Saturn72.Core" requirePermission="false" />
  </configSections>
```
* Add the next section to the `App.config`:
```xml
  <saturn72Config>
    <setup>
      <!--<engineDriver type="" />-->
      <!--<containerManager type="" />-->
      <!--<configLoader type="" />-->
      <configLoaderData>
        <Data key="FilePath" value="Config\ConfigRoot.xml" />
      </configLoaderData>
    </setup>
  </saturn72Config>
```

* Create new directory in the `Calculator.Server.App` project and add the following files to it:
 * `ConfigRoot.xml` withthe text:
```xml 
<?xml version="1.0" encoding="utf-8" ?>
<config>
  <assemblies/>
  <env>
    <!--This section contains the environment data-->
    <modules Directory ="Modules" ShadowCopyDirectory="bin" DeleteShadowDirectoryOnStartup="True"/>
    <plugins Directory ="Plugins" ShadowCopyDirectory="bin" DeleteShadowDirectoryOnStartup="True"/>
  </env>

  <modules>
    <!--This section contains Modules to be loaded to the appdomain-->
    <module Type="Saturn72.Module.Ioc.Autofac.AutofacModule, Saturn72.Module.Ioc.Autofac" Active="true" StartupOrder="10" StopOrder="100"/>
    <module Type="Saturn72.Module.Owin.OwinModule, Saturn72.Module.Owin" Active="true" StartupOrder="20" StopOrder="20"/>
    <module Type="Saturn72.Module.Ioc.Autofac.Owin.AutofacOwinModule, Saturn72.Module.Ioc.Autofac.Owin" Active="true" StartupOrder="30" StopOrder="100"/>
  </modules>

  <!--this element contains the configuration mapping file relative path-->
  <configMaps Path="Config\ConfigMaps.xml"/>
</config>
```
 * `ConfigMaps.xml` with the next content:
```xml
  <?xml version="1.0" encoding="utf-8" ?>
  <configMaps>
    <configMap Name="OwinConfigMap" Path="\Config\ConfigMaps\OwinConfigMap.xml" ParserType="Saturn72.Module.Owin.OwinConfigMap, Saturn72.Module.Owin"/>
  </configMaps>
```

* Create the directory `Config\ConfigMaps` in your project and create the file `OwinConfigMap.xml` to the directory with this content:
```xml
  <configMap>
    <serverUri>http://localhost:3000</serverUri>
    <useExternalCookies>true</useExternalCookies>
    <useOAuth>true</useOAuth>
    <useCors>true</useCors>
    <enableVersioning>true</enableVersioning>
    <oAuthProviders>
      <provider name="google" appId ="googleAppId" appSecret="googleAppSecret"/>
      <provider name="facebook" appId ="facebookAppId" appSecret="facebookAppSecret"/>
    </oAuthProviders>
  </configMap>
```
This will tell Owin to : 
- start the hosted http-server on port 3000. Modify port number if required
- Use Cors (switch `<useCors>` to `false` to disable)
- Use OAuth (switch `<useOAuth>` to `false` to disable)

####Add static and dynamic references
__Static References__
Add references to the following dlls (you may use pre-build dlls or project reference):
* `Saturn72.Core`

__Modules__
For the modules projects you need to do the followings:
* Build the module project
* Copy build output to `<your_project_root>\Modules`
* Include all `Modules\*.dll` (and other runtime resources) in the project
* Set all `Modules\*.dll` (and other runtime resources) _Build Action_ to __Content__ and set _Copy to Output Directory_ to __Copy Always__
 and set all 

nuget packages
dynamic dll
autofac module
autofac.web module