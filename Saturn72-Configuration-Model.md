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

### Meet `Saturn72Config`
`Saturn72Config` is framework's configuration element and is placed in the `App.Config` file. The node looks like this:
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

Most of the dat in this file is related to the extensibility model, but note the `<configMaps/>` node. The `Path` attribute of this element refers to a list of all configuration maps of our application. 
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

several system properties, there is single element that 
Settings vs configuration

* crate small configuration sections
* configuration vs. settings ==> configuration is fixed from app start till dispose
* Loaded at app startup
* config sections and config Map