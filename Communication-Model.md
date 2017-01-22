The communication model is divided to communicating with known types and communicate qith unknown types

##Communicating with Known Types
###Explicitly declare and consume instance
Once we know the type, we can explicitly consume it at our runtime. This method is not recomended though supported.
```csharp
//This is the service to be consumed
public class MyService
{
   public MyService(int value1, string value1)
   {
       ...
   }
}
public int DoSomething()
{
   var service = new Myservice(...); //all parameters are known
   return service.Do();
}
```
###Use `IIocResolver` (via `AppEngine`)
Using `IIocResolver` is the recommended way to fetch type instance as it gives the flexibility to get the types whenever they have changed over application lifecycle without modifying the caller code (constructor signature for instance) 
This is the most simple way to fetch instance, once we know the type 
There are 3 ways to fetch known types
```csharp
///Fetch registered concrete type
public int DoSomethingWithRegistered()
{
   var service = AppEngine.Current.Resolve<MyService>(); //all constructor are resolved by IocResolver 
   return service.Do();
}

///Fetch unregistered concrete type
public int DoSomethingWithUnregistered()
{
   var service = AppEngine.Current.ResolveUnregistered<MyService>(); //If possible,  all arguments are resolved automatically by IocResolver 
   return service.Do();
}

///Fetch using known interface
public interface IMyService
{
   int DoSomething2(...);
}

public interface MyService2 : IMyService
{
   public MyService2(...)
   {
      ...
   }

   public int DoSomething2(...)
   {
      ...
   }
}

public int DoSomethingWithRegisteredInterface()
{
   var service = AppEngine.Current.Resolve<IMyService2>(); //All arguments are resolved automatically by IocResolver 
   return service.Do();
}
```
##Communicating with Unknown Types
###`ITypeFinder` - Scan `AppDomain` for certain types
`ITypeFinder` methods give the ability to scan the current `AppDomain` and return collections of types matching specific type criteria (derive from, decorated with attribute of type etc.)
if you know the type, resolve `ITypeFinder` from `AppEngine` and use one of its method to query `AppDomain`'s types.
This capability adds flexibility to communicate in two-way manner with the fetched types.
**Note**: using this method does not give you the ability to communicate with specific instance of the types returned by `ITypeFinder`.
_Please refer to the source code for examples_

###`IEventPublisher` - Publish Event to be Consumed by Subscribers
The `IEventPublisher` role s to communicate with specific instances of event subscribers and notify them the event has triggered.
**Note**: This components was designed for fire-and-forget behavior and cannon only command the `IEventSubscribers` instances and not query them.
_Please refer to the source code for examples_
