#Known types
##Explicitly declare and consume instance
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
##Use `IIocResolver` (via `AppEngine`)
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

// Event publishing
// Type finder

