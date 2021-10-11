## Day 02 - Asp.net Middlewares and Dependency Injection
### Projects:
|     |     |
| --- | --- |
| [Fun With Asp.net core](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2002/FunWithAspNetCore) | Introduction to Asp.net core Pipeline and Middlewares | 


### Introduction to HTTP, Restful services and Single page apps
* We talked about the `HTTP` protocol that is based on single request and single response. 
* We saw the structure of a `HTTP Request` and `Http Response` and understood the parts:
    - Header: Contains a key-value colleciton of metadata
    - Body: Contains the main request\response data
    - Verb: (Request only), the action that the request asks. can be: 
        * GET: to query data (has no body)
        * POST: to create new data (data is provided in the body)
        * PUT: to replace an existing entity (data is provided in whole in the body)
        * DELETE: to delete an existing entity
        * PATCH: to modify specific properties of an entity (while `PUT` replaces the entire entity)
        * OPTIONS: to query the communication options, usually called automatically by the browser
    - URL: (Request only), the entity or entities that the request concerns, possibly with query parameters
    - Status Code: (Response only), a 3 digit number representing the response status. 
        * **1?? Category: Informational**
        * **2?? Category: Success**
        * 200: OK 
        * 201: Created (enhancement of 200, for POST operations that indicate that new data was created. Usually we send a location header with the url of the new entity)
        * **3?? Category: Redirect**
        * 301: Moved (the entity exists but it was moved to a new URL. The browsers will usually automatically resend a new request with the new location)
        * **4?? Category: User Error**
        * 400: Bad Request (The user request has an error)
        * 401: Unauthorized (Authentication of user failed, bad username or password)
        * 403: Forbidden (The user is not allowed to get the entity)
        * 404: Not found (the entity does not exist)
        * **5?? Category: Internal Error**

### Introduction to Asp.net
* We talked about ASP.net and saw that it is implemented using a **Pipeline**
* We said that the pipeline consists of `Middleware`s, each middleware is allowed to get the request and affect the response
* We saw that each middleware can choose the either pass control to the next middleware or shortcut the pipeline
* We learned the ASP.net comes with a collection of prebuilt middlewares

### Middlewares
* We learned how to use `app.Run` to define the last middleware in the pipeline
* We learned that we can use `App.Use` to define a middlware that can optionally call the next middleware
* We learned that we can use `App.Map` to branch to an alternative pipeline
* We learned that we can build more `Best Practice Compatible` middlware by implementing a class that:
    - Takes a `RequestDelegate` in the constructor
    - Implements an `Invoke` method returning a `Task`
    - The `Invoke` method should take an `HttpContext` parameter to access the request and affect the response

### Dependency Injection
* We have seen how to register types in the container using `AddSinglton`
* We saw how to define relations between an interface and the implementing class
* We saw how to consume dependencies in middleware constructor
* We saw how to consume dependencies in middleware `Invoke` methods as well 
    * We understood that the constructor is called only once in appliction startup while the invoke is called once per request
* We defined that `AddTransient` adds a dependency that is constructed once per resolution, so the instance is not shared
* We defined that `AddScoped` adds a dependenct that is constructed once per request, and is shared by all consumers of the same request
* We saw that we can not ask for scoped dependency in middleware constructor because it is not executed during the scope of a request
* We used dependency injection to share request specific data between various handlers of the same request

