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
- Open `CalculatorController` located in `Calculator.WebApi` project under `Controllers` directory
- 
###Update CalculatorController unit tests
- Create corresponding test project named `Calculator.Server.Tests` under the `Tests` solution directory.
