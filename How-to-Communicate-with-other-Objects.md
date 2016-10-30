In Saturn72 object communication with other objects works in one-direction and achieved by
* Resolving type
* Publishing events

###Resolving Type
We use IoC container to manage object dependencies and lifetime management. The default IoC is `Autofac` but feel free to implement your own IoC module.
After register your types, asking types from IoC container is made by constructor injection or by explicit ask for type.

While constructor injection is managed by the IoC container internals (configuration may applied) asking the Ioc explicitly for type passes through `AppEngine` instance.
To resolve specific type, grab the current instance of `AppEngine` and use the `Resolve` method.
Use `Resolve` overloads to grab your instance in different ways.

**Examples:**
```csharp
   //This will resolve the instance of ITypeFinder as registered in app startup
   var typeFinder = AppEngine.Current.Resolve<ITypeFinder>()

   //This will resolve the instance of ITaskManager as registered in app startup
   var taskManager = AppEngine.Current.Resolve<ITaskFinder>()
```

###Publishing events
More advanced way to communicate with other domain components is to publish dedicated event to be consumed by event consumers.
We implemented simple, yet strong and intuitive [Pub-Sub]( pattern 
