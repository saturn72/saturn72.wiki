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
###Create implementation of `ICalculationService`
We defined the interface now it is time to implement it.
to do so we will work simultaneously on both `Calculator.Server` project (which contains the `ICalculationService` implementation) and the `Calculator.Server.Tests` project (which contains the `ICalculationService` implementation unit tests)
Let's go!
- Create deriative for `ICalculationService` named `CalculationService` and implement all methods by throwing `NotImplementedException`
 ```csharp
     using System.Collections.Generic;
    using System.Threading.Tasks;

    namespace Calculator.Server.Services.Calculation
    {
        public class CalculationService : ICalculationService
        {
            public Task<IEnumerable<string>> GetExpressionsAsync()
            {
                throw new System.NotImplementedException();
            }

            public Task<int> AddAsync(int x, int y)
            {
                throw new System.NotImplementedException();
            }

            public Task<int> SubtractAsync(int x, int y)
            {
                throw new System.NotImplementedException();
            }

            public Task<int> MultipleAsync(int x, int y)
            {
                throw new System.NotImplementedException();
            }

            public Task<long> DivideAsync(long x, long y)
            {
                throw new System.NotImplementedException();
            }
        }
    } 
 ```
- Create test project named `Calculator.Server.Tests` under the `Tests` solution directory 
- Add the followign references to `Calculator.Server.Tests`
 - `Calculator.server` project
 - install `Saturn72.UnitTesting.Framework` `nuget` package to tests project
- In the test project create new folder named `Services` and inside this folder create another named `Calculation`
- Create class named `CalculationServiceTests` within the `Calculation` directory and paste this code
 ```csharp
    

    #region

    using System;
    using System.Linq;
    using Calculator.Server.Services.Calculation;
    using NUnit.Framework;
    using Saturn72.UnitTesting.Framework;

    #endregion

    namespace Calculator.Server.Tests.Services.Calculation
    {
        public class CalculationServiceTests
        {

            [Test]
            public void CalculatorController_GetAllMessages()
            {
                //less than 10 messages
                var srv = new CalculationService();

                for (var i = 0; i < 3; i++)
                {
                    srv.AddAsync(i, i + 1).Wait();
                }
                var exps = srv.GetExpressionsAsync().Result;
                for (var i = 0; i < 10; i++)
                {
                    var expectedMessage = i < 3
                        ? string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", i, i + 1)
                        : null;
                    exps.ElementAt(i).ShouldEqual(expectedMessage);
                }

                //exactly 10 messages 
                srv = new CalculationService();
                for (var i = 0; i < 10; i++)
                {
                    srv.AddAsync(i, i + 1).Wait();
                }
                exps = srv.GetExpressionsAsync().Result;
                for (var i = 0; i < 10; i++)
                {
                    var expectedMessage = string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", i, i + 1);
                    exps.ElementAt(i).ShouldEqual(expectedMessage);
                }

                //more than 10 messages 
                srv = new CalculationService(); for (var i = 0; i < 12; i++)
                {
                    srv.AddAsync(i, i + 1).Wait();
                }
                exps = srv.GetExpressionsAsync().Result;
                for (var i = 0; i < 10; i++)
                {
                    var expectedMessage = i < 2
                        ? string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", 10 + i, 11 + i)
                        : string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", i, i + 1);

                    exps.ElementAt(i).ShouldEqual(expectedMessage);
                }
            }


            [Test]
            public void CalculatorController_AddsTwoNumbers()
            {
                var srv = new CalculationService();
                //2 positives
                srv.AddAsync(2, 3).Result.ShouldEqual(5);

                //positive + negative
                srv.AddAsync(-1, 2).Result.ShouldEqual(1);

                //2 negatives
                srv.AddAsync(-2, -3).Result.ShouldEqual(-5);
            }

            [Test]
            public void CalculatorController_SubtractTwoNumbers()
            {
                var srv = new CalculationService();
                //2 positives
                srv.SubtractAsync(2, 3).Result.ShouldEqual(-1);
                srv.SubtractAsync(3, 2).Result.ShouldEqual(1);

                //positive + negative
                srv.SubtractAsync(-1, 2).Result.ShouldEqual(-3);

                //2 negatives
                srv.SubtractAsync(-2, -3).Result.ShouldEqual(1);
            }

            [Test]
            public void CalculatorController_MultileAsyncTwoNumbers()
            {
                var srv = new CalculationService();
                srv.MultipleAsync(0, 3).Result.ShouldEqual(0);
                //2 positives
                srv.MultipleAsync(2, 3).Result.ShouldEqual(6);

                //positive + negative
                srv.MultipleAsync(-1, 2).Result.ShouldEqual(-2);

                //2 negatives
                srv.MultipleAsync(-2, -3).Result.ShouldEqual(6);
            }

            [Test]
            public void CalculatorController_DivideTwoNumbers()
            {
                var srv = new CalculationService();
                srv.DivideAsync(0, 3).Result.ShouldEqual(0);
                srv.DivideAsync(6, 2).Result.ShouldEqual(3);
                srv.DivideAsync(2, 3).Result.ShouldEqual(2/3);


                srv.DivideAsync(-1, 2).Result.ShouldEqual(-1/2);
                srv.DivideAsync(-10, 2).Result.ShouldEqual(-5);


                srv.DivideAsync(-2, -3).Result.ShouldEqual(2/3);
            }

            [Test]
            public void Divide_Throws_OnZeroAsY()
            {
                typeof(ArgumentException).ShouldBeThrownBy(
                    () => new CalculationService().DivideAsync(-10, 0));
            }
        }
    }
 ```
- Using Visual Studio Test Explorer run the unit tests and see they all fail as all `CalculationService` methods throw `NotImplementedException`
- Go to `CalculationService` and implement the methods or paste this code:
 ```csharp
       #region

    using System;
    using System.Collections.Generic;
    using System.Threading.Tasks;

    #endregion

    namespace Calculator.Server.Services.Calculation
    {
        public class CalculationService : ICalculationService
        {
            const int MaxSize = 10;

            private readonly string[] _allExpressions = new string[MaxSize];
            private int _insertionIndex = 0;
            private const string InsertionMessageFormat = "Perform {0} Expression with X: {1} and Y: {2}";
            public Task<IEnumerable<string>> GetExpressionsAsync()
            {
                return Task.FromResult(_allExpressions as IEnumerable<string>);
            }

            public Task<int> AddAsync(int x, int y)
            {
                var message = string.Format(InsertionMessageFormat, "Add", x, y);
                return AddExpressionAndCalculate(message, () => x + y);
            
            }

            public Task<int> SubtractAsync(int x, int y)
            {
                var message = string.Format(InsertionMessageFormat, "ASubtractdd", x, y);
                return AddExpressionAndCalculate(message, () => x - y);
            }

            public Task<int> MultipleAsync(int x, int y)
            {
                var message = string.Format(InsertionMessageFormat, "Multiple", x, y);
                return AddExpressionAndCalculate(message, () => x * y);
            }

            public Task<long> DivideAsync(long x, long y)
            {
                if(y==0)
                    throw new ArgumentException("y");

                var message = string.Format(InsertionMessageFormat, "Divide", x, y);
                return AddExpressionAndCalculate(message, () => x / y);
            }

            #region Utilities

            private Task<T> AddExpressionAndCalculate<T>(string message, Func<T> exp)
            {
                return Task.Run(() =>
                {
                    _allExpressions[_insertionIndex] = message;
                    _insertionIndex = ++_insertionIndex % 10;
                    return exp();
                });
            }


            #endregion
        }
    }
 ```
- Trigger the unit test using Visual Studio Test explorer and validate everything is "Green". if not - fix the broken logic

###Hook `ICalculationService`and `CalculationService` To WebApi layer
We now need to hook up the WebApi Controller to the new service we created. 
This is not done by direct instantiation of `CalcultionService` but using `AppEngine` which responsible on managing internal dependencies and dependencies lifetime. 
Fortunately the `AppEngine` has ability to inject the dependency into web api controller.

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
####Update CalculatorController unit tests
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
###Updating `AppEngine` to use `CalculationService` whenever `ICalculationService` is requested
Using IoC pattern we are able to resolve types according to interface.
In the next step we notify `AppEngine` to return instance of `CalculationService` whenever `ICalculationService` is required by applicaiton components.
This is done by updating `DependencyRegistrar.cs` in `Calculator.Framework` project.
- Add the followign references in `Calculator.Framework` project
 - Reference to `Calculator.Server` project
 - Reference to 'Saturn72.Common.WebApi` project
- Open `DependencyRegistrar.cs` located in `Infrastructure` directory of the `Calculator.Framework` project `Infrastructure` folder and pate this code:
```csharp
      #region

    using System;
    using System.Linq;
    using System.Web.Http.Tracing;
    using Calculator.Server.Services.Calculation;
    using Saturn72.Common.WebApi;
    using Saturn72.Core.Configuration;
    using Saturn72.Core.Infrastructure.AppDomainManagement;
    using Saturn72.Core.Infrastructure.DependencyManagement;

    #endregion

    namespace Calculator.Framework.Infrastructure
    {
        public class DependencyRegistrar : IDependencyRegistrar
        {
            public int RegistrationOrder => 100;

            public Action<IIocRegistrator> RegistrationLogic(ITypeFinder typeFinder, Saturn72Config config)
            {
                return reg =>
                {
                    reg.RegisterType<SystemDiagnosticsTraceWriter, ITraceWriter>(LifeCycle.SingleInstance);
                    reg.RegisterType<CalculationService, ICalculationService>(LifeCycle.PerRequest);

                    RegisterApiControllers(reg, typeFinder);
                };
            }

            private void RegisterApiControllers(IIocRegistrator registrator, ITypeFinder typeFinder)
            {
                var allApiControllers = typeFinder.FindClassesOfType<Saturn72ApiControllerBase>();
                registrator.RegisterTypes(LifeCycle.PerRequest, allApiControllers.ToArray());
            }
        }
    }
```

###Update AngularJS Client Appaliction
- Open `index.html` located in `<solution_root>\Apps\Calculator\Client` and paste the snipet below the add div 
```html

    <div id="expressions">
        <h3>All your expressions</h3>
        {{expressions}}
    </div>
```
- Open `js\app.js` and replace the add function with this one:
```javascript
$scope.add = function () {
        var uri = baseUrl + "add/" + $scope.x + "/" + $scope.y;
        $http.get(uri)
            .then(function (result) {
                $scope.result = result.data;
            });
        
        $http.get(baseUrl)
            .then(function (result) {
                $scope.expressions = result.data;
            });                
    }
```