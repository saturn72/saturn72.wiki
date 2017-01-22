Saturn 72 supports extensibility in two main manners:
* Modules
* Plugins

##Modules - `IModule` interface
Modules are design-time-known-types implementation performing specific function on behalf of the framework.
As we understand that certain functions requires more than simple implementation, modules are separated `dll`'s that manages their own eco-system though can consume `Saturn72` services (configuration management, Ioc management, database connectivity, logging, event publishing etc.)
see `IModule` interface and implementations located in `Modules` solution directory.

When module's interface is defined in the Core and common levels, it supplies two-way communication channel which make it possible to command and query it.

**Examples**
* `Autofac` module that implements `IIocManager` interface
* `HangfireTaskManager` modules implements `ITaskManager` interface.
* Database connectivity layer
 * `SQL` using `Entityframework`
 * `SQL` using pure `SQL` scripts
 * `SQLite` connector

Still modules are extremely flexible and powerful and can be assign to be application tanant and you can created sub-applications using modules extensibility features.

##Plugins - `IEventConsumer` interface
Plugins are runtime components designed to consume application events and behave accordingly.
On application startup, all plugins are loaded and from that moment, whenever proper event is raised, the registered plugins are notified and starts their dedicated functionality.
By nature plugins are "listeners" and designed to be commanded and not to be queried. Therefore we recommend using plugins to publish data to external components where the response should not return the runtime triggered the event (sending e-mail, publish facebook post, start background process, upload image to external storage etc.)

see `IEventConsumer` (formally `IConsumer`) interface and implementations located in `Modules` solution directory.

**Examples**
* `facebook` plugin to post on user's wall
* Take screen shot on un-handled exception
* Copy files to shared location