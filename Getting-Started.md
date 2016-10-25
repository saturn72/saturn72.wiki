#Create Your First Saturn72 Applications

##Prepare your env.
Saturn72 requires the following components and tools to be ready on your machine:
* Visual Studio 2015 (Community version or above)
* Fork Saturn72 repository (current repository) or add it to your solution as git sub-module

##Hello world application
* After forking the Saturn72 repository follow the next steps:

1. Create new console application project named `HelloWorld.csproj` under `Apps\HelloWorld` folder in your solution
2. Add reference to `Saturn72.Core.csproj` (or pre-build dll) to the `HelloWorld` project.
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