GOAL: At the end of this tutorial we will have WebApi that can be consumed via RESTful client

Conventions:
* This is the second part of [[creating fullstack calculator application| Create Full Stack Calculator]]. and the previous part is the starting point for this one. 
* The root folder for all code added is `<solution_root>\Apps\Calculator\Server`
* All test projects for the server sould placed in `<solution_root>\Apps\Calculator\Server\Tests` directory.

###Create the web-api project and web-api test project
This project contains the web-api controllers that response to income requests.
The test project contains the unit-tests for this project

* Create new class libraries named `Calculator.WebApi' and test project (under `Tests` directory) named `Calculator.WebApi.Tests`
**Prepare test project**
Open `Calculator.WebApi.Tests` and do the follows:
- Add reference to `Calculator.WebApi` 
- Install the latest [nunit](https://www.nuget.org/packages/NUnit/) nuget package
- Install the latest [`Saturn72.UnitTesting.Framework`](https://www.nuget.org/packages/Saturn72.UnitTesting.Framework/) nuget package
- Create `Controller` directory and new class named `CalculatorControllerTests`



This is the framework project which responsible to bundle all server snipets and define what-happends-when in framework level. Also it serves as entry-point to host when launching the server (by using `EntryPoint.StartApp()`).
This helps us reduce dependency to minimum and easily switch between hosts (when moving to IIS or MVC server as hosts, for instance).

1. Create class library project named `Calculator.Framework`.
2. Reference:
 * `Saturn72.Common` pre-built dll or project reference
 * install nuget package `Microsoft.AspNet.WebApi.Tracing`
 
3. Install `Saturn72.Extensions` nuget package
4. Create `CalculatorApp.cs` under `Apps` directory of `Calculator.Framework` project and paste the following code:
 ```csharp
     #region

     using System.Collections.Generic;
     using System.Linq;
     using Saturn72.Common.App;
     using Saturn72.Extensions;

     #endregion

     namespace Calculator.Framework.Apps
     {
         public class CalculatorApp : Saturn72AppBase
         {
             private const string AppName = "calculator_server";
             private readonly IEnumerable<IAppVersion> _versions;
 
             public CalculatorApp() : base(AppName)
             {
                 _versions = LoadVersions();
                 LatestVersion = _versions.First(v => v.IsLatest);
             }
 
             public override string Name
             {
                 get { return AppName; }
             }
 
             public override IEnumerable<IAppVersion> Versions
             {
                 get { return _versions; }
             }
 
             public override IAppVersion LatestVersion { get; }
 
             private IEnumerable<IAppVersion> LoadVersions()
             {
                 var versions = new IAppVersion[]
                 {
                     new MimasVersion1()
                 };
 
                 Guard.MustFollow(() => versions.Count(v => v.IsLatest) == 1,
                     "Multiple versions marked as latest, Or noversion is marked as latest");
 
                 return versions;
             }
         }
     }
 ``` 
5. Create `CalculatorVersion1.cs` under the same folder and paste the next code to it:
 ```csharp
     #region
 
     using Saturn72.Common.App;
 
     #endregion
 
     namespace Calculator.Framework.Apps
     {
         public class CalculatorVersion1 : IAppVersion
         {
             public string Key
             {
                 get { return "v1"; }
             }
 
             public int Index
             {
                 get { return 1; }
             }
 
             public bool IsLatest
             {
                 get { return true; }
             }
 
             public bool Publish
             {
                 get { return Status == AppVersionStatus.Stable || Status == AppVersionStatus.ReleaseCandidate; }
             }
 
             public AppVersionStatus Status
             {
                 get { return AppVersionStatus.Alpha; }
             }
         }
     }
 ```
6. Create `EntryPoint.cs` on the same folder and paste the next code:

```csharp
    namespace Calculator.Framework.Apps
    {
        public class EntryPoint
        {
            public static void StartApp()
            {
                var app = new CalculatorApp();
                app.Start();
            }
        }
    }
```
7. After creating EntryPoint Heirarchy, we need to create the basic injetion logic to address framework internal requirements. Create `Infrastructure` directory and add `DependencyRegisrar` class to it with the following code:
```csharp

```
###Create the hosting project
Create new console application project named `Calculator.Server.App` under `Apps\Calculator\Server` in your solution and mark it as startup project.
This project sole role is to host the service we create. 

####Updade `Program.Main()` Method
Add project reference to `Calculator.Framework` project created earlier and add the next line to the `Main()` method:
```csharp
   EntryPoint.StartApp();
```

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
  <assemblies>
    <assembly Path="Modules\Saturn72.Module.Owin\Saturn72.Module.Owin.dll"/>
    <assembly Path="Modules\Saturn72.Module.Owin\System.Net.Http.Formatting.dll"/>
    <assembly Path="Modules\Saturn72.Module.Owin\Microsoft.Owin.Host.HttpListener.dll"/>
    <assembly Path="Modules\Saturn72.Module.Owin\System.Net.Http.Formatting.dll"/>
  </assemblies>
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
* `Saturn72.Module.Owin` (Add this reference until [issue #1](/saturn72/saturn72/issues/1) is fixed)
* Install `Microsoft.Owin.Host.HttpListener` nuget package

__Modules__
For the modules projects you need to do the followings:
* Build the module project
* Copy build output to `<your_project_root>\Modules`
* Include all `Modules\*.dll` (and other runtime resources) in the project
* Set all `Modules\*.dll` (and other runtime resources) _Build Action_ to __Content__ and set _Copy to Output Directory_ to __Copy Always__
* Add the next elements to `app.config`'s `runtime/assemblyBinding` element in order to adjust dll versions:
```xml
      <dependentAssembly>
        <assemblyIdentity name="System.Web.Http.Owin" publicKeyToken="31bf3856ad364e35" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-5.2.0.0" newVersion="5.2.3.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.Http" publicKeyToken="31bf3856ad364e35" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-5.2.3.0" newVersion="5.2.3.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Autofac.Integration.WebApi" publicKeyToken="17863af14b0044da" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-4.0.0.0" newVersion="4.0.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Autofac" publicKeyToken="17863af14b0044da" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-4.1.1.0" newVersion="4.1.1.0" />
      </dependentAssembly>
```

Now simply run your application and see the server start. 