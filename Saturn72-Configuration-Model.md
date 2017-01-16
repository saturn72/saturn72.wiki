Configuration is at the heart of any application and is at the core of the mechanism of creating configurable code.
Most functional components requires some sort of configuration whether if it is `Entity framework` connection string data, `log4net` log levels and loggers, `Owin` settings we may find the requirement in configuration mechanism in every functional executor we embrace to our domain.

Relying on application's `App.config` file is possible (and supported by Saturn72 configuration mechanism), but overtime as application grows it is hard to manage all configuration nodes in the `App.config` as it seem "dangerous" to remove, edit the elements in this file.
Another aspect of reducing the usage of `app.config` is that relying on it as the only input for configuration might cause entire application to freeze when missing, mis-configure, or mis-handled (xml node that is not sealed, for instance).

To prevent the above, and many other pitfalls, we created configuration model that is the recommended way to use when writing code using Saturn72.

Using this mechanism will give you the following capabilities
* Creating configuration input in any format or structure fits you (json, xml, stream, database etc.)
* `ConfigManager` component that holds all application configuration. As cross cutting aspect, it is available across your entire domain.
* You can placed the config data objects (jsons, xmls, etc) on your favorite path without any constraint. 
* Easy, well defined practice to create, maintain and consume configurations in your app
* Create small and intuitive config elements that are easier to maintain over time

### Meet `ConfigManager` 
`ConfigManager` is framework's configuration and is the default implementation of `IConfigManager` interface.

It recieves its base data using `Saturn72Config` element placed in the `App.Config` file. The config node looks like this:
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
The `configLoaderData` contains the data required for the config loader. In this case it notifies the loader to user file path in order to load all configurations, and the file with all the data is located in the `Config/ConfigRoot.xml` file (relative path to working directory).

These is example of `ConfigRoot.xml` file:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<config>
  <assemblies>
    <!--This section contains assemblies that need to be loaded as prerequisite to the app domain-->
    <assembly Path="Modules\Saturn72.Module.Owin\System.Net.Http.Formatting.dll"/>
    <assembly Path="Modules\Saturn72.Module.Owin\Microsoft.Owin.Host.HttpListener.dll"/>
    <assembly Path="Modules\Saturn72.Module.Owin\System.Net.Http.Formatting.dll"/>
    <assembly Path="EntityFramework.SqlServer.dll"/>
    <assembly Path="Rhea.Server.dll"/>
    <!--<assembly Path="Modules\Saturn72.Module.Ioc.Autofac\Autofac.dll"/>-->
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
    <module Type="Saturn72.Module.Secutiry.FileValidation.FileValidationModule, Saturn72.Module.Secutiry.FileValidation" Active="true" StartupOrder="20" StopOrder="20"/>
    <module Type="Saturn72.Module.Ioc.Autofac.Owin.AutofacOwinModule, Saturn72.Module.Ioc.Autofac.Owin" Active="true" StartupOrder="30" StopOrder="100"/>
  </modules>

  <!--this element contains the configuration mapping file relative path-->
  <configMaps Path="Config\ConfigMaps.xml"/>
</config>
```

Most of the data in this file is related to the extensibility model, but note the `<configMaps/>` node. The `Path` attribute of this element refers to a list of all configuration maps of our application. 
Where `configMap` specifies the following:
* `Name` attribute: specifies `configMap`'s nam
* `Path` attribute: specifies datasource file required for loading the configuration. When relying on file to hold the configuration data this path point to the configuration file
* `ParserType` attribute: specifies which parser is used to create runtime object from the data pointed by `Path` attribute.

#### Example:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configMaps>
  <configMap Name="OwinConfigMap" Path="\Config\ConfigMaps\OwinConfigMap.xml" ParserType="Saturn72.Module.Owin.OwinConfigMap, Saturn72.Module.Owin"/>
</configMaps>
```

### Configuration flow
The `ConfigManager` is lazy loaded singleton cross cutting aspect. On first time requested (usually on `Saturn72AppBase` derivative'a `.Start()` is triggered), It loads all the `configMaps` specified `ConfigMaps.xml` (or any ither name you gave to this file.
The loading is performed by iterating the `configMaps` collection and converting the data to runtime object.
One exceptional is the `App.config` file that is automatically loaded by the `ConfigManager` (currently `appSettings` and `connectionStrings` sections only).

From this point you can access all the configuration data by refering to the `ConfigManager.Current.ConfigMaps` collection.

## Settings vs. Configuration
`Saturn72` treat settings and configuration differently:
While configuration considered to be non-flexible, loaded on startup and never changes, settings is dynamic data that represent component preferences on how to managed its flow. 
Another criteria is how deep is the involvement of other components in the configurable/settable component. The less other components or perspectives are using it the more likely it will use settings over configuration.
Third criteria is how functional is the component using the config or settings. The more functional the component is (logger, db manager, view engine, task manager etc.) the more likely it uses configuration.

####Examples:
- Logger is component with high system involvement there for it more likely to be use configuration and not settings
- HangFire task manager uses configuration to get connection string
- User preferences are held as settings in the database
