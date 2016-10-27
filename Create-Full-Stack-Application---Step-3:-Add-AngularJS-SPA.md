GOAL: By the end of this section we will create simple AngularJS SPA to the solution

**Requirements for this tutorial**
* Install node.js
* Install `http-server` After node.js is installed, run `npm install http-server -g` from command line

In previous tutorials we created server host and small WebApi controller which calculates basic math expressions.
Now we are heading to create simple AngularJS application

###Create Angular Client App
Under `<solution_root>\Apps\Calculator` create new folder named `Client`. This directory is the root directory for this tutorial.
* Within the client directory create `index.html` file and paste the content:
```html
    <!DOCTYPE html>
    <html>

    <head>
    </head>

    <body ng-app="calculatorApp">
        <!-- Vendor: Javascripts -->
        <script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>
        <!-- Vendor: Angular, followed by our custom Javascripts -->
        <script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.18/angular.min.js"></script>

        <!-- Our Website Javascripts -->
        <script src="js/app.js"></script>
        <div id="add" ng-controller="CalculatorController">
            X Value <br>
            <input type="number" name="x" ng-value="{{x}}" ng-model="x">
            <br> Y Value <br>
            <input type="number" name="y"  ng-value="{{y}}" ng-model="y">
            <br><br>

            <button ng-click="add()">ADD</button>
            <h3>The result is: {{result}} </h3>
            <br>
    </body>

    </html>
```
* Then create `js` directory and `app.js` file in it. 
Paste this code to the file:
```javascript
    "use strict";

    angular.module("calculatorApp", [])
        .controller("CalculatorController", ["$scope", "$http", function ($scope, $http) {
            $scope.x = 123;
            $scope.y = 12;
         
            var baseUrl = "http://localhost:3000/api/calc/";

            $scope.add = function () {
                var uri = baseUrl + "add/" + $scope.x + "/" + $scope.y;
                $http.get(uri)
                    .then(function (result) {
                        $scope.result = result.data;
                    });
            }
        }]);
```
###Enable CORS
To gain the ability for the AngularJS app to interact with our WebApi server we need to enable `CORS` (Cros Origin Resource Sharing. see [Cors on wiki](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)).

Go to your `Calculator.Server.App` project and modify `OwinConfigMap.xml` to support `CORS` by setting the value to `true` as shown below:
```xml
  <configMap>
    <serverUri>http://localhost:3000</serverUri>
    <useExternalCookies>true</useExternalCookies>
    <useOAuth>false</useOAuth>
    <useCors>true</useCors>
    <enableVersioning>true</enableVersioning>
    <oAuthProviders>
      <provider name="google" appId ="googleAppId" appSecret="googleAppSecret"/>
      <provider name="facebook" appId ="facebookAppId" appSecret="facebookAppSecret"/>
    </oAuthProviders>
  </configMap>
```

###Running AngularJS app
- Start `Calculator.Server.App` from visual studio. This will fire up the server host with access to the calculator api over CORS
- Open command line and `cd` to the client root app
- Run `http-server` command. This will fireup the `http-server` to host the AngularJS app
- Browse to `http://localhost:8080` this will open the index.html page we created earlier.
- Fill the values in the `X` and `Y` text boxes and click `ADD` button. the result should appear on the screen as responded from the webapi layer


