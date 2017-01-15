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
We implemented simple, yet strong and intuitive [Pub-Sub Pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern).
Short Pub-Sub Pattern description:
Terms:
* The component wishing to raise the event is called **publisher** or **producer**
* The component wishes to consume the event called **subscriber** or **consumer**

1. At certain point in application flow, the publisher wants to raise an event, Lets say when new entry was added to the database. 
2. After creating the event instance the publisher asks intermediate component to connect all event subscribers and notify them on the new event, passing the event instance. We call the intermediate component **subscription service**
3. The publisher continues with its flow while the subscription service connects all consumers and passing the event instance.
4. Then each consumer process the event data according to its logic

Saturn72 has event publishing mechanism that uses `IEventPublisher` interface. Examine this interface or check its main derivative `EventPublisher` by inspecting `EventPublisherTests` class in `Saturn72.Core.Services.Impl.Tests` project.