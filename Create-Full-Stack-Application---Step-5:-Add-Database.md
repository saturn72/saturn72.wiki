GOAL: Adding database to the server side application

##Requirements:
- Add stable persistence capabilities to the system
- Add expressions should save to the database and fetch from there upon request
- The business logic should not changed

##Steps we need to take
1. Create Domain model objects
2. Integrate Saturn72 DAL to the service layer
3. Create Sql Project to hold the database objects for easy management
4. Create class library to hold model of the database
5. Create `IRepository<ExpressionDomainModel, long>' derivative 
6. Register new objects to IoC Container

###Create Calculator Domain Models
We now create models that will represent entity of our domain.
In our case we would like to create `Expression` Entity that represents expression calculation performed by the domain.
1. Create new class library in the server folder named `Calculator.Common'. In this project create new directory named 'Domain' and inside it another one named 'Calculations'
2. Add references to `Saturn72.Core`
3. Create new class named `ExpressionDomainModel` and paste this code
 ```csharp
    using Saturn72.Core.Domain;

    namespace Calculator.Common.Domain.Calculations
    {
        public class ExpressionDomainModel:DomainModelBase<long>
        {
            public string Message { get; set; }
        }
    }
 ```

###Integrate with Saturn72 Data Access Layer
The interaction with the database is perform by the service layer.
On `Calculator.Server` project:
- Add references to:
 - `Saturn.Core` project or pre-built dll
 - `Calculator.Common` project
- Open `CalculationService` and update to the follow:
 ```csharp 
    #region

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Threading.Tasks;
    using Calculator.Common.Domain.Calculations;
    using Saturn72.Core.Data;

    #endregion

    namespace Calculator.Server.Services.Calculation
    {
        public class CalculationService : ICalculationService
        {
            private const int MaxRecords = 10;
            private const string InsertionMessageFormat = "Perform {0} Expression with X: {1} and Y: {2}";
            private readonly IRepository<ExpressionDomainModel, long> _expressionRepository;

            public CalculationService(IRepository<ExpressionDomainModel, long> expressionRepository)
            {
                _expressionRepository = expressionRepository;
            }

            public async Task<IEnumerable<string>> GetExpressionsAsync()
            {
                var query = await Task.FromResult(_expressionRepository.GetAll());
                return query.OrderBy(e => e.Id).Take(MaxRecords).Select(x => x.Message).ToArray();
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
                return AddExpressionAndCalculate(message, () => x*y);
            }

            public Task<long> DivideAsync(long x, long y)
            {
                if (y == 0)
                    throw new ArgumentException("y");

                var message = string.Format(InsertionMessageFormat, "Divide", x, y);
                return AddExpressionAndCalculate(message, () => x/y);
            }

            #region Utilities

            private Task<T> AddExpressionAndCalculate<T>(string message, Func<T> exp)
            {
                return Task.Run(() =>
                {
                    _expressionRepository.Create(new ExpressionDomainModel {Message = message});
                    return exp();
                });
            }

            #endregion
        }
    }
 ```
- Trying to run `CalculationServerTests` will cause compilation error. perform the followings:
 1. Add the following references to `Calculator.Server.Tests` project
  - `Calculator.Common` project
  - `Saturn72.Core` pre-built dll or project reference
  - Install `Moq` nuget package
 2. Replace the exist code of `CalculationServiceTests` with this code: 
  ```csharp
    #region

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using Calculator.Common.Domain.Calculations;
    using Calculator.Server.Services.Calculation;
    using Moq;
    using NUnit.Framework;
    using Saturn72.Core.Data;
    using Saturn72.UnitTesting.Framework;

    #endregion

    namespace Calculator.Server.Tests.Services.Calculation
    {
        public class CalculationServiceTests
        {
            private static readonly IList<ExpressionDomainModel> ExpressionList = new List<ExpressionDomainModel>();
            private readonly IRepository<ExpressionDomainModel, long> _expressionRepoMock = CreateNockRepository();

            private static IRepository<ExpressionDomainModel, long> CreateNockRepository()
            {
                var mockRepo = new Mock<IRepository<ExpressionDomainModel, long>>();
                mockRepo.Setup(r => r.GetAll())
                    .Returns(ExpressionList);
                mockRepo.Setup(r => r.Create(It.IsAny<ExpressionDomainModel>()))
                    .Callback<ExpressionDomainModel>(edm =>
                    {
                        edm.Id = ExpressionList.Count;
                        ExpressionList.Add(edm);
                    });

                return mockRepo.Object;
            }

            [Test]
            public void CalculatorController_GetAllMessages()
            {
                ExpressionList.Clear();
                //less than 10 messages
                var srv = new CalculationService(_expressionRepoMock);

                var maxIndex = 3;
                for (var i = 0; i < maxIndex; i++)
                {
                    srv.AddAsync(i, i + 1).Wait();
                }
                var exps = srv.GetExpressionsAsync().Result;
                exps.Count().ShouldEqual(maxIndex);
                for (var i = 0; i < maxIndex; i++)
                {
                    var expectedMessage =string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", i, i + 1);
                    exps.ElementAt(i).ShouldEqual(expectedMessage);
                }

                ExpressionList.Clear();

                maxIndex = 10;
                for (var i = 0; i < maxIndex; i++)
                {
                    srv.AddAsync(i, i + 1).Wait();
                }
                exps = srv.GetExpressionsAsync().Result;
                exps.Count().ShouldEqual(maxIndex);
                for (var i = 0; i < maxIndex; i++)
                {
                    var expectedMessage = string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", i, i + 1);
                    exps.ElementAt(i).ShouldEqual(expectedMessage);
                }


                //more than 10 messages 
                ExpressionList.Clear();

                var curIndex = 12;
                for (var i = 0; i < curIndex; i++)
                {
                    srv.AddAsync(i, i + 1).Wait();
                }
                exps = srv.GetExpressionsAsync().Result;
                exps.Count().ShouldEqual(maxIndex);
                for (var i = 0; i < maxIndex; i++)
                {
                    var expectedMessage = i < maxIndex - curIndex
                        ? string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", 10 + i, 11 + i)
                        : string.Format("Perform {0} Expression with X: {1} and Y: {2}", "Add", i, i + 1);

                    exps.ElementAt(i).ShouldEqual(expectedMessage);
                }
                ExpressionList.Clear();
            }


            [Test]
            public void CalculatorController_AddsTwoNumbers()
            {
                ExpressionList.Clear();
                var srv = new CalculationService(_expressionRepoMock);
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
                ExpressionList.Clear();
                var srv = new CalculationService(_expressionRepoMock);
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
                ExpressionList.Clear();
                var srv = new CalculationService(_expressionRepoMock);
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
                var srv = new CalculationService(_expressionRepoMock);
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
                    () => new CalculationService(_expressionRepoMock).DivideAsync(-10, 0));
            }
        }
    }
  ```
So now our DAL is well knows to the domain object and we need to implement the actual persistance logic

####Create the database
- Launch `Sql Server Management Studio` and create new Sql Server database named `Calculator.DB`
- Open the solution, and under the server folder create new `SQL Server Database project` named `Calculator.Db` and perform the followings:
 1. Create new directory with the name `Tables`. This directory will hold our tables sql scripts
 2. Right-click the `Table` directory and choose to create new table, named it `Expression` and paste the script below
 ```sql
    CREATE TABLE [dbo].[Expression]
    (
	[Id]		BIGINT			IDENTITY(1,1)	Primary Key	NOT NULL,
	[Message]	NVARCHAR(100)	NOT NULL
    )
 ```
This will hold the data for our expressions.
 3. Create new directory named `Comparisons`
 - Go to Visual studio menu and click `Tools-> SQL Server -> New Schema Comparison...`
 - On the Select source Select the `Calculator.DB` project
 - On the select Target Add new connection to the `Calculator.DB` database your created earlier
 - Save the comparison to the `Comparison` directory you created in the `Calculator.DB` project
 - Click `Compare` and after visual studio finishes the comparison, choose update to update your database
 - For more info on this topic see [[Working with SQL Database Project|Working with SQL Database Project]]

We just created our database

####Create the database model
The database model holds .Net object representation of the database tables. We achieve this by using ORM framework (we use Entity framework).
- Browse to `<solution_root>\Apps\Calculator\Server` and create new class library named `Calculator.DB.Model`
- Add new item of type `ADO.NET Entity Data Model` named `Calculator.DB`
- In the wizard 
 - Select "EF Designer from database" and click "Next"
 - After selecting your connection copy the connection string appears in the center text box for later usage
 - Enter "CalculatorDBEntities" in the connection string name at the bottom of the form and click "Next"
 - Choose The latest version of Entity framework on next window and click "Next"
 - Check the check box next to Tables and click "Finish"
We just finished to model our database to the solution
 - Build the solution

####Update the Server Host's 
**update `App.Config`**
- Copy all `<configSections>` from `Calculator.DB.Model`'s `App.Config` to `Calculator.server.App`'s `app.config` (both sections and sections data)
- Also copy the connection string from `Calculator.DB.Model`'s `App.config` and paste it in `Calculator.Server.App`'s app.config

**Update runtime assemblies loading**
The last thing is telling the host to load Entity Framework's sql server connctor. This is done by adding the next element to the `ConfigRoot.xml` file under the `<assemblies>` section
```xml
  <assembly Path="EntityFramework.SqlServer.dll"/>
```
This causes the framework to load the entityframework connectors in order to interact with SqlServer databases
###Create `IRepository<ExpressionDomainModel, long>' derivative
The next step is to create the actual object that will query and command the database
Open `Calculator.DB.Model` project and
1. Add references to
 - `Calculator.Common`
 - `Saturn72.Core`
 - `Saturn72.Common.Data`
 - `Calculator.DB.Model`
 - `Calculator.Common`

2. paste this code:
 ```csharp
    #region

    using Calculator.Common.Domain.Calculations;
    using Saturn72.Common.Data.Repositories;

    #endregion

    namespace Calculator.DB.Model.Repositories
    {
        public class ExpressionRepository : RepositoryBase<ExpressionDomainModel, long, Expression>
        {
            public ExpressionRepository(IUnitOfWork<long> unitOfWork) : base(unitOfWork)
            {
            }
        }
    }
 ```

###Register types to IoC Container
the last step is to tell the injection engine hoe to resolve request for `IRepository<ExpressionDomainModel, long>` using instance of `ExpressionRepository`
On `Calculator.Framework` perform the followings:
1. Add reference to 
 - `System.Configuration` assembly
 - `Saturn.Common.Data`
 - `Saturn72.Module.EntityFramework`
 - install `Entityframework` nuget package 

2.Paste this code at the botton of the `RegistrationLogic` method of the `DependencyRegistrar` in the `Calculator.Framework.Infrastructure` directory:
 ```csharp
    //first get connectionstring
    var c = ConfigManager.GetConfigMap<DefaultConfigMap>("Default");
    var connectionString = c.ConnectionStrings["CalculatorDbEntities"];
    if (connectionString == null)
    {
        throw new NullReferenceException("Missing connectionString");
    }
    reg.Register<IUnitOfWork<long>>(() => new EfUnitOfWork<long>(connectionString.Name),
        LifeCycle.PerDependency);

    reg.RegisterType<ExpressionRepository, IRepository<ExpressionDomainModel, long>>(LifeCycle.PerRequest);
 ```
Now the calculator application interacts with our database. launch the WebApi server and AngulartJS to experiment what we created.