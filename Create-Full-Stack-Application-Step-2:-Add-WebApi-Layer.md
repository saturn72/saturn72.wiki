GOAL: At the end of this tutorial we will have WebApi that can be consumed via RESTful client

Conventions:
* This is the second part of [[creating fullstack calculator application| Create Full Stack Calculator]]. and the previous part is the starting point for this one. 
* The root folder for all code added is `<solution_root>\Apps\Calculator\Server`
* All test projects for the server sould placed in `<solution_root>\Apps\Calculator\Server\Tests` directory.

###Create the web-api project and web-api test project
This project contains the web-api controllers that response to income requests.
The test project contains the unit-tests for this project

* Create new class libraries named `Calculator.WebApi' and test project (under `Tests` directory) named `Calculator.WebApi.Tests`

####Prepare web-api project
Open `Calculator.WebApi' and do the follows:
- Add reference to `Saturn72.Common.WebApi` 
- Add reference to `System.Web.Http` (on the same version `Saturn72.Common.WebApi` uses)
- Add refrence to `System.Net.Http`
- Create `Controllers` directory and new public class named `CalculatorController` paste the next code into it
 ```csharp
    #region

    using System.Net.Http;
    using System.Web.Http;
    using Saturn72.Common.WebApi;

    #endregion

    namespace Calculator.WebApi.Controllers
    {
        [RoutePrefix("api/calc")]
        public class CalculatorController : Saturn72ApiControllerBase
        {
            [Route("add/{x}/{y}")]
            public IHttpActionResult Add(HttpRequestMessage request, int x, int y)
            {
                return Ok(x + y);
            }
        }
    }
 ```

####Prepare web-api test project

Open `Calculator.WebApi.Tests` and do the follows:
- Add reference to `Saturn72.Common.WebApi` 
- Add reference to `System.Web.Http` (on the same version `Saturn72.Common.WebApi` uses)
- Add refrence to `System.Net.Http`
- Install the latest [`Saturn72.UnitTesting.Framework`](https://www.nuget.org/packages/Saturn72.UnitTesting.Framework/) nuget package
- Create `Controllers` directory and new public class named `CalculatorControllerTests` and paste the following code
```csharp
    using System.Web.Http.Results;
    using NUnit.Framework;
    using  Calculator.WebApi.Controllers;
    using Saturn72.UnitTesting.Framework;

    namespace Calculator.WebApi.Tests.Controllers
    {
        public class CalculatorControllerTests
        {
            [Test]
            public void CalculatorController_AddsTwoNumbers()
            {
                var ctrl = new CalculatorController();
                //2 positives
                (ctrl.Add(null, 2, 3) as OkNegotiatedContentResult<int>).Content.ShouldEqual(5);

                //positive + negative
                (ctrl.Add(null, -1, 2) as OkNegotiatedContentResult<int>).Content.ShouldEqual(1);

                //2 negatives
                (ctrl.Add(null, -2, -3) as OkNegotiatedContentResult<int>).Content.ShouldEqual(-5);
            }
        }
    }
```
####Link the WebApi to the server
In current project configuration the `Calculator.WebApi` project does not referenced by `Calculator.Server.App` which is the host of our server. 
To resolve this you can reference `Calculator.WebApi` from `Calculator.Server.App` and use the dynamic assembly loading capabilities of the framework to pass the lazy loading character of the .Net framework by adding the next text into your `ConfigRoot.xml` in the `<assemblies>` element:
```xml
    <assembly Path="Calculator.WebApi.dll"/>
```
see [[Saturn72 Configuration | Saturn72 Configuration ]] to learn how to load assemblies dynamically into `AppDomain`

After referencing you WebApi project, launch your application host and browse to [http://localhost:3131/api/calc/add/2/3](http://localhost:3131/api/calc/add/2/3) to get response from the web api. 