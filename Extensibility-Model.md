Saturn 72 supports extensibility in two main manners:
* Modules
* Plugins

##Modules
Modules are design-time-known-types implementation performimg specific and limited function on behalf of the framework.
As we understand that certain functions requires more than simple implementation, modules are separated `dll`'s that manages their own eco-system though can consume `Saturn72` services (configuration management, Ioc management, database connectivity, logging, event publishing etc.)
see `IModule` interface and implementations located in `Modules` solution directory.

Since `saturn72` module interface is defined in the Core and common levels, it supplies two-way communication channel which make it possible to command and query it.
**Examples**
* `Autofac` module that implements `IIocManager` interface
* `HangfireTaskManager` modules implements `ITaskManager` interface.

##Plugins
Plugins are runtime components that are designed to consume application events and behave accordingly.
On application startup, all plugins are loaded and from that moment, whenever proper event is raised, the registered plugin is notified and starts its implementation.
By nature plugins are listeners and designed to **consume** events and not to be queried. Therefore use plugins to publish data to external resource where the response should not return the runtime triggered the event (sending e-mail, publish facebook post, start background process etc.)
Like modules, 
see `IModule` interface and implementations located in `Modules` solution directory.

**Examples**
* `Autofac` module that implements `IIocManager` interface
* `HangfireTaskManager` modules implements `ITaskManager` interface.

