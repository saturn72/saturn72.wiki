GOAL: Adding services layer which responsible to our business logic.

The service layer is the layer that implements our business logic and functional flow. See this link for more details [[Saturn72 Architecture|Saturn72 Architecture]].

Requirements:
- On every call for the API we need to use calculation service
- The service will perform the calculation and return the result
- It will persist the last 10 expressions
- The calculation service will have 2 methods:
 - `Add` which sums 2 integers
 - `GetExpressions` which returns the last 10 expressions saved during runtime.

###Define the calculation service interface
- Open your solution in visual studio and browse to `<solution_root>\Apps\Calculator\Server`
- Create new class library project named `Calculator.Server`
 - Create `Services` directory under this project and in this directory create another one named `Calculation`
 - in the calculation directory create new Interface named `ICalculationService` and paste the code below
 ```csharp
    #region

    using System.Collections.Generic;
    using System.Threading.Tasks;

    #endregion

    namespace Calculator.Server.Services.Calculation
    {
        public interface ICalculationService
        {
            Task<IEnumerable<string>> GetExpressionsAsync();

            Task<int> AddAsync(int x, int y);
            Task<int> SubtractAsync(int x, int y);
            Task<int> MultipleAsync(int x, int y);
            Task<long> DivideAsync(long x, long y);
        }
    }
 ```

###Update CalculatorController to consume `ICalculationService`
- In `Controller.WebApi` project add reference to `Controller.Server` project
- Open `CalculatorController` located in `Calculator.WebApi` project under `Controllers` directory.
The changes to the controller are:
 - Make it async
 - consume the `ICAlculationService` interface which will be injected using constructor
```csharp
    #region

    using System.Net.Http;
    using System.Threading.Tasks;
    using System.Web.Http;
    using Calculator.Server.Services.Calculation;
    using Saturn72.Common.WebApi;

    #endregion

    namespace Calculator.WebApi.Controllers
    {
        [RoutePrefix("api/calc")]
        public class CalculatorController : Saturn72ApiControllerBase
        {
            private readonly ICalculationService _calculationService;

            public CalculatorController(ICalculationService calculationService)
            {
                _calculationService = calculationService;
            }

            [Route("add/{x}/{y}")]
            [HttpGet]
            public async Task<IHttpActionResult> Add(HttpRequestMessage request, int x, int y)
            {
                var result = await _calculationService.AddAsync(x, y);
                return Ok(result);
            }

            [Route("sub/{x}/{y}")]
            [HttpGet]
            public async Task<IHttpActionResult> Subtract(HttpRequestMessage request, int x, int y)
            {
                var result = await _calculationService.SubtractAsync(x, y);
                return Ok(result);
            }

            [Route("mul/{x}/{y}")]
            [HttpGet]
            public async Task<IHttpActionResult> Multiple(HttpRequestMessage request, int x, int y)
            {
                var result = await _calculationService.MultipleAsync(x, y);
                return Ok(result);
            }

            [Route("div/{x}/{y}")]
            [HttpGet]
            public async Task<IHttpActionResult> Divide(HttpRequestMessage request, long x, long y)
            {
                if (y == 0)
                    return BadRequest();

                var result = await _calculationService.DivideAsync(x, y);
                return Ok(result);
            }
        }
    }
```
###Update CalculatorController unit tests
Now the `Calculator.WebApi.Tests` project will not compile as we replaced the default constructor.
Replace the exist code of `CacultorControllerTests.cs` with the one below
To fix this - do the followings:
1. Add reference to `Calculator.Server` project in `Caculator.WebApi.Tests`
2. install `moq` nuget package to `Caculator.WebApi.Tests` this step adds the ability to use mocks in the unit tests
3. To enable async testing while using `ICalculationService` mock, replace the exist code of the `CalculatorControllerTests` with this one:
```csharp
    using System;
    using System.Threading.Tasks;
    using System.Web.Http;
    using System.Web.Http.Results;
    using Calculator.Server.Services.Calculation;
    using NUnit.Framework;
    using  Calculator.WebApi.Controllers;
    using Moq;
    using Saturn72.UnitTesting.Framework;

    namespace Calculator.WebApi.Tests.Controllers
    {
        public class CalculatorControllerTests
        {
            private readonly ICalculationService _calcSrv = CreateCAlculationServiceMock();

            private static ICalculationService CreateCAlculationServiceMock()
            {
                var res = new Mock<ICalculationService>();
                res.Setup(s=>s.AddAsync(It.IsAny<int>(), It.IsAny<int>()))
                .Returns<int, int>((x,y)=> Task.FromResult(x+y));

                res.Setup(s => s.SubtractAsync(It.IsAny<int>(), It.IsAny<int>()))
                .Returns<int, int>((x, y) => Task.FromResult(x-+ y));

                res.Setup(s => s.MultipleAsync(It.IsAny<int>(), It.IsAny<int>()))
                .Returns<int, int>((x, y) => Task.FromResult(x * y));

                res.Setup(s => s.DivideAsync(It.IsAny<long>(), It.IsAny<long>()))
                .Returns<long, long>((x, y) => Task.Run(()=>
                {
                    if (y == 0)
                        throw new ArgumentException();
                    return x/y;
                }));

                return res.Object;
            }

        
            [Test]
            public void CalculatorController_AddsTwoNumbers()
            {
                var ctrl = new CalculatorController(_calcSrv);
                //2 positives
                (ctrl.Add(null, 2, 3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(5);

                //positive + negative
                (ctrl.Add(null, -1, 2).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(1);

                //2 negatives
                (ctrl.Add(null, -2, -3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(-5);
            }

            [Test]
            public void CalculatorController_SubtractTwoNumbers()
            {
                var ctrl = new CalculatorController(_calcSrv);
                //2 positives
                (ctrl.Subtract(null, 2, 3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(-1);
                (ctrl.Subtract(null, 3, 2).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(1);

                //positive + negative
                (ctrl.Subtract(null, -1, 2).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(-3);

                //2 negatives
                (ctrl.Subtract(null, -2, -3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(1);
            }

            [Test]
            public void CalculatorController_MultipleTwoNumbers()
            {
                var ctrl = new CalculatorController(_calcSrv);
                (ctrl.Multiple(null, 0, 3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(0);
                //2 positives
                (ctrl.Multiple(null, 2, 3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(6);

                //positive + negative
                (ctrl.Multiple(null, -1, 2).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(-2);

                //2 negatives
                (ctrl.Multiple(null, -2, -3).Result as OkNegotiatedContentResult<int>).Content.ShouldEqual(6);
            }

            [Test]
            public void CalculatorController_DivideTwoNumbers()
            {
                var ctrl = new CalculatorController(_calcSrv);
                (ctrl.Divide(null, 0, 3).Result as OkNegotiatedContentResult<long>).Content.ShouldEqual(0);
                (ctrl.Divide(null, 6, 2).Result as OkNegotiatedContentResult<long>).Content.ShouldEqual(3);
                (ctrl.Divide(null, 2, 3).Result as OkNegotiatedContentResult<long>).Content.ShouldEqual(2/3);

            
                (ctrl.Divide(null, -1, 2).Result as OkNegotiatedContentResult<long>).Content.ShouldEqual(-1/2);
                (ctrl.Divide(null, -10, 2).Result as OkNegotiatedContentResult<long>).Content.ShouldEqual(-5);

            
                (ctrl.Divide(null, -2, -3).Result as OkNegotiatedContentResult<long>).Content.ShouldEqual(2/3);

                (ctrl.Divide(null, -10, 0).Result as BadRequestResult).ShouldNotBeNull();

            }
        }
    }
```
- Create corresponding test project named `Calculator.Server.Tests` under the `Tests` solution directory.
