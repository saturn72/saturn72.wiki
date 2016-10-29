
##Prepare your env.
Saturn72 requires the following components and tools to be ready on your machine:
* Visual Studio 2015 (Community version or above)
* Fork Saturn72 repository (current repository) or add it to your solution as git sub-module

##Building your first Hello world application
After forking the Saturn72 repository create new console application project named `HelloWorld.csproj` under `Apps\HelloWorld` folder in your solution and add reference to `Saturn72.Core.csproj` (or pre-build dll) to the `HelloWorld` project.

###Setup configuration
For more details about configuration see: [[Saturn72 Configuration|Saturn72 Configuration]]
The next step is to setup configuration. 
_Note: Saturn72 is designed and built to support medium to large applications. These application are rely on configuration therefore your application will through exception on startup if configuration files are missing_
1. In order to able to configure the load behavior of you application you need to add `Saturn72Config` to the `app.config` of your application.
Pasting the following code to your `app.config` will add the ability to consume the configurations related to Saturn72:
__important: .Net framework require that the `<configSections>` will be the first element in the `app.config`.__

```xml
   <configSections>
       <section name="saturn72Config" type="Saturn72.Core.Configuration.Saturn72Config, Saturn72.Core" requirePermission="false" />
   </configSections>
```

2. Now lets add the config section it self and add config entries.
Paste the following code:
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

This configuration tells saturn72 startup engine to look for all configurations in `Config\ConfigRoot.xml` file (path is relative to execution directory).

3. The next step is to add the configuration files
- Add `Config` folder to your console application
- In the `Config` folder add new __xml__ file named `ConfigRoot.xml`. Set the file's property `Copy to Output Directory` to  `Copy Always` and paste this text:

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
  </modules>

  <!--this element contains the configuration mapping file relative path-->
  <configMaps Path="Config\ConfigMaps.xml"/>
</config>
```
###Add IoC Module
By default Saturn72 uses Ioc Container module.
The default container is `Autofac` (see: [[Autofac|Autofac]]). 
This module is loaded dynamically at runtime (see: [[Dynamic Loading|Dynamic Loading]]) so there is no code related to it.
To load the dll dynamically you need to add it to the `<modules>` section of the `ConfigRoot.xml` you created previously.
Paste the following text in the `<modules>` section of the `ConfigRoot.xml`
```xml
<module Type="Saturn72.Module.Ioc.Autofac.AutofacModule, Saturn72.Module.Ioc.Autofac" Active="true" StartupOrder="10" StopOrder="100"/>
```
We must create class to hold injection logic. Create new class named `DependencyRegistrar` and paste the next code:
```csharp
    #region

    using System;
    using System.Linq;
    using System.Web.Http.Tracing;
    using Saturn72.Common.WebApi;
    using Saturn72.Core.Configuration;
    using Saturn72.Core.Infrastructure.AppDomainManagement;
    using Saturn72.Core.Infrastructure.DependencyManagement;

    #endregion

    namespace HelloWorld
    {
        public class DependencyRegistrar : IDependencyRegistrar
        {
            public int RegistrationOrder => 100;

            public Action<IIocRegistrator> RegistrationLogic(ITypeFinder typeFinder, Saturn72Config config)
            {
                return reg =>
                {
                    reg.RegisterType<SystemDiagnosticsTraceWriter, ITraceWriter>(LifeCycle.SingleInstance);
                }
            }
        }
    }
```
Next we will need to place the dll in the `Modules` folder of our project.
1. Under the project create new folder named `Modules`
2. Build `Saturn72.Module.Ioc.Autofac.csproj` and put the dlls from the build in the `Modules` folder.  Set the file's property `Copy to Output Directory` to `Copy Always`.
See also: [[Working with Modules|Working with Modules]]

###Create your application
3. The next step is to create `Saturn72AppBase` derivative that will contain all your business logic modules.
In the new created project create new C# object named `HelloWorldApp.cs`.
This object is the main container of your application and will  and paste the following code:
```csharp
    using System.Collections.Generic;
    using Saturn72.Common.App;
    using Saturn72.Core.Configuration;

    namespace HelloWorld
    {
        public class HelloWorldApp : Saturn72AppBase
        {
            private readonly IAppVersion _version = new AppVersion();
            public HelloWorldApp(string appId) : base(appId)
            {
            }

            public HelloWorldApp(string appId, string configRootPath) : base(appId, configRootPath)
            {
            }

            public HelloWorldApp(string appId, IConfigManager configManager) : base(appId, configManager)
            {
            }

            public override void Start()
            {
                Console.WriteLine("Hello from " + AppId + "application");
                Console.WriteLine("Nice to meet you");
                base.Start();
            }

            public override string Name => "HelloWorldApp";
            public override IEnumerable<IAppVersion> Versions => new [] {_version};
            public override IAppVersion LatestVersion => _version;
        }

        public class AppVersion:IAppVersion
        {
            public string Key => "version_key";
            public int Index => 0;
            public bool IsLatest => true;
            public bool Publish => true;
            public AppVersionStatus Status=> AppVersionStatus.Alpha;
        }
    }
```

4. no start your application from the main function. Paste the next code to your `Program.Main()` method:
```csharp
    namespace HelloWorld
    {
        internal class Program
        {
            public static void Main(string[] args)
            {
                var app = new HelloWorldApp("hello_world");
                app.Start();
            }
        }
    }
```