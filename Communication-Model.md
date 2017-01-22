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
##Use `IIocResolver` (`AppEngine`)
Using `IIocResolver` is the recommended way to fetch type instance as it gives the flexibility to get the types whenever they have changed over application lifecycle without modifying the caller code (constructor signature for instance) 
This is the most simple way to fetch instance, once we know the type 

// Event publishing
// Iocresolution
// direct reference
// Type finder

