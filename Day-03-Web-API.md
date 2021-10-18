## Day 03 - Web API
### Projects:
|     |     |
| --- | --- |
| [Fun With Asp.net core](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2002/FunWithAspNetCore) | Introduction to Asp.net core Pipeline and Middlewares | 

### Reflection
* We discussed the purpose of Reflection and how it enables the creation of external infrastructures that add special functionality to objects
* We talked about attributes that decorate classes, methods, properties and parameters

### Introduction to Web API
* We saw how to create a new Web API project and saw how to write a controller
* We created our own values controller and saw how to configure web methods
* We saw that a controller is not a singleton, and that it is in fact created once per request
* We saw the definition of the pipeline and how it is split into 2 parts
    - Use Routing - a middleware that extracts routing information from the request
    - Map endpoints - a middleware that maps controllers
* We saw how to create `Get` methods
* We saw how to add postfix to the method path
* We saw how to bind method arguments to path parameters
* We saw how to bind request body to a parameter with the `[FromBody]` attribute
* We have implemented all the CRUD Operations
    - GET
    - POST
    - PUT
    - DELETE
* We saw how to use `ActionResult<T>` and various result factory methods to return specific responses
    - OK
    - BadRequest
    - NotFound
    - CreatedAtRoute - while taking advantage of route naming

### Working with services
* We saw how to create a repository service
* We saw how to define it as singleton and inject it into the controller
* We saw how to extract an interface and register the concrete class as implementor of the service


* Async and Hosted Services
    - We saw how to define a service as `IHostedService` interface - implementing init and finit methods
    - Registering Hosted service so it is included in the initialization process
    - We saw how to convert all the methods to async methods that return a task
    - We saw how to lock a critical section of code using `SemaphoreSlim`

* Json Serialization
    - We saw how to read from JSON file into entities
    - We saw how to configure the json serializer to use CamelCase







