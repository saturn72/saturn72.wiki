
##What are microservices?
Microservices are small independent web services with simple and well defined functinoality. 

##Why microservices?
By striping your web service offer you simplify the development process, reduce the dev time and maintainance time, gain better control on code flow and in general acheive more with less resources as your development efforts are more focused on specific goal and not supporting generic functionality.

##How Saturn72 supports microservices?
Saturn72 code base supports modules which are the extension point for the framework. Creating `Saturn72AppBase` derivative and launching it (using the `Saturn72AppBase` base type `Start` method), loads all modules and starts them.
The `Saturn72AppBase` direative you create is your microservices container.

To create your own functionality you need to create a module performing the required buisiness logic.
See the examples of this repository to get more details on how to create and consume microservice developed using Saturn72.
