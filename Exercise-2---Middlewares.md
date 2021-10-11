# Exercise 2 Middlewares
## Overview 
In this exercise we will practice the `Asp.Net core` Middleware infrastructure

### Step 1 - Creating the application
* Create a new Asp.net application, use `Asp.net core empty` template as base
* Configure the application to run without a browser, remove the `IIS Express` profile, and set Visual Studio to run on the other profile

### Step 2 - `Use`, `Map` and `Run`
* Create a middleware that adds a response header with the current day and time. Use the `Use` Command to create it.
* Branch the pipeline using the `Map` command so that the url `/health` goes to a new pipeline
    - Use the `Run` command to end this branch with a `H2` tag that says "All is well with the server"

### Step 3 - Middleware class
* The middleware should only catch the url `/multable`
* The middleware should find the "size" parameter and convert it to int
* The middleware should print a multiplication table using the html tags `table`, `thead`, `tr`, `th`, and `td`.
* Add an extension method that enters the middleware to the pipeline\

