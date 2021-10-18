# Exercise 3 Web API - jokes
## Overview 
In this exercise we will practice the `Asp.Net Web API` infrastructure by creating a repository of knock-knock jokes accessible through Web API.

### Step 1 - Creating the application
* Create a new Asp.net application, use `Asp.net core Web API` template as base
* Configure the application to run without a browser, remove the `IIS Express` profile, and set Visual Studio to run on the other profile
* Delete the "weather forecast" example files.

### Step 2 - Data Entities
* Create an entities library and in it define a "Joke" entity
* Each joke should have the following properties: 
    - id: int
    - type: string
    - setup: string
    - punchline: string

### Step 3 - Repository Service
    - Create a service that stores all jokes in memory
    - Define an interface for the service
    - Define the DI registration of the service
    - Implement the following methods:
         - Get All Jokes
         - Get jokes of type (type: string)
         - Get joke by id (id: integer)
         - Add Joke (joke). **Note** create your own id in the repository and make sure it is unique!
         - Remove joke (id: int)
         - Modify joke (joke) (modify by id)

### Step 4 - Controller
    - Implement the controller
    - Make sure you expose methods to:
         - Get all jokes (GET api/jokes)
         - Get joke by id (GET api/jokes/{id})
         - Get jokes by category (GET api/jokes/category/{category})
    - Add new joke
    - Modify existing joke
    - Delete joke

### Step 5 - Asynchronous
    - Convert the service into asynchronous service so that it returns Tasks
    - Make sure to lock the service when you perform operations that may cause race conditions

### Step 6 - File based repository
    - Add a json data file to the project with lots and lots of jokes.
    - You may use [this file](https://github.com/kobi2294/Course-2105-Public/blob/main/Resources/Ex9/jokes.json) as resource
    - Add another implementation of the repository interface, that reads and and writes the data to and from the file


