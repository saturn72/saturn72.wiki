GOAL: At the end of this tutorial we will have WebApi that can be consumed via RESTful client

Conventions:
* This is the second part of [[creating fullstack calculator application| Create Full Stack Calculator]]. and the previous part is the starting point for this one. 
* The root folder for all code added is `<solution_root>\Apps\Calculator\Server`
* All test projects for the server sould placed in `<solution_root>\Apps\Calculator\Server\Tests` directory.

###Create the web-api project and web-api test project
This project contains the web-api controllers that response to income requests.
The test project contains the unit-tests for this project

* Create new class libraries named `Calculator.WebApi' and test project (under `Tests` directory) named `Calculator.WebApi.Tests`

**Prepare web-api project**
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
            [Route("add")]
            public IHttpActionResult Add(HttpRequestMessage request, [FromUri] int x, [FromUri] int y)
            {
                return Ok(x + y);
            }
        }
    }
 ```

**Prepare web-api test project**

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

Now simply run your application and see the server start. 