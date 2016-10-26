GOAL: At the end of this tutorial we will have WebApi that can be consumed via RESTful client

Conventions:
* This is the second part of [[creating fullstack calculator application| Create Full Stack Calculator]]. and the previous part is the starting point for this one. 
* The root folder for all code added is `<solution_root>\Apps\Calculator\Server`
* All test projects for the server sould placed in `<solution_root>\Apps\Calculator\Server\Tests` directory.

###Create the web-api project and web-api test project
This project contains the web-api controllers that response to income requests.
The test project contains the unit-tests for this project

* Create new class libraries named `Calculator.WebApi' and test project (under `Tests` directory) named `Calculator.WebApi.Tests`

**Prepare test project**

Open `Calculator.WebApi.Tests` and do the follows:
- Add reference to `Calculator.WebApi` 
- Install the latest [`Saturn72.UnitTesting.Framework`](https://www.nuget.org/packages/Saturn72.UnitTesting.Framework/) nuget package
- Create `Controllers` directory and new public class named `CalculatorControllerTests`





Now simply run your application and see the server start. 