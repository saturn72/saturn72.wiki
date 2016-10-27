GOAL: By the end of this section we will create simple AngularJS SPA to the solution

In previous tutorials we created server host and small WebApi controller which calculates basic math expressions.
Now we are heading to create simple AngularJS application

###Create Angular Client App
Under `<solution_root>\Apps\Calculator` create new folder named `Client`. This directory is the root directory for this tutorial.
* Within the client directory create `index.html` file and paste the content:
```html
<!DOCTYPE html>
    <html >
    <head>
    </head>
    <body ng-app="calculatorApp">
    <!-- Vendor: Javascripts -->
    <script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>
    <!-- Vendor: Angular, followed by our custom Javascripts -->
    <script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.18/angular.min.js"></script>
    <script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.18/angular-route.min.js"></script>

    <!-- Our Website Javascripts -->
    <script src="js/app.js"></script>

    </body>
    </html>
```
* Then create `js` directory and `app.js` file. Paste this code to the file:
```javascript
```
