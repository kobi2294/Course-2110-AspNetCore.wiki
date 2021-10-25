## Day 04 - Entities Framework
### Projects:
|     |     |
| --- | --- |
| [Fun with Enumerables](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2004/FunWithEnumerables) | Introduction to Deferred anumerables and Expression Trees | 
| [Fin With Expressions](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2004/FunWithExpressions) | Introduction to Expression trees |
| [Fun with EF](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2004/FunWithEntityFramework) | Introduction to Entity Framework Core |
| [Movies App](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2004/MoviesApp) | Introduction to Entity Framework in Asp.Net Core |

### Deferred Enumerables
* We talked about the `IEnumeable` and `IEnumerator` interfaces
* We saw how to create a **Lazy Enumerable** using the keywords `yield return` and `yield break`
* We demonstrated the meaning of a deferred enumerable
* We have experimented with **LINQ** enumerators and saw how some of them are **Deferred**

### Expression Trees
* We saw the difference between Lambda expressions and expression trees
* We saw how to compile an expression tree and execute it
* We saw how to investigate its structure and print it to string
* We understood that expression trees can compile to various languages, including, for example, SQL

### Introduction to Entity Framework
* We saw how to create a `Model` using entities
* We saw how to define a data context
* We saw how to configure the connection string
* We saw how to ask `EF` to generate database in code using `EnsureCreatedAsync`
* We saw how to log the qureies EF generates to the console using the `LogTo` configuration method
* We saw how to query sets using `LINQ to EF` which is basically `LINQ` implemented over `IQueryable<T>`

### Entity Framework in Asp.net core
* We saw how to add the `DbContext` to the Dependency Injection container using `AddDbContext`
* We saw how to read the configuration file
    * How to define a section in the configuration file specific to the environment, in our case `appsettings.Development.json`
    * How to read the section into an entity using `GetSection` and `Bind` (see [here](https://github.com/kobi2294/Course-2110-AspNetCore/blob/f623be218899c16cc4dcbb8a89f4d69a68d0c842/Day%2004/MoviesApp/MoviesApp/Startup.cs#L36))
* We saw how to check which environment is running and respond to it in `Startup` and in other services by injecting the `IWebHostEnvironment`
* We saw how to specify the db provider in each environment using `UseSqlServer`, `UseSqlite` and others ([here](https://github.com/kobi2294/Course-2110-AspNetCore/blob/f623be218899c16cc4dcbb8a89f4d69a68d0c842/Day%2004/MoviesApp/MoviesApp/Startup.cs#L47))
* We saw how to consume the `DbContext` which is a scoped service, in a singleton, using late resolution with `IServiceProvider`
    * Since the `DbContext` can only be consumed in "Scope", we create a scope of our own using `IServiceProvider.CreateScope` [here](https://github.com/kobi2294/Course-2110-AspNetCore/blob/f623be218899c16cc4dcbb8a89f4d69a68d0c842/Day%2004/MoviesApp/MoviesApp/Services/InitService.cs#L29)
    * We then read the service we need using `GetRequiredService<T>`

### Entity Framework Model Builder and Migrations
* We understood the concept of migrations as a step in the evolution of the schema
* We understood that `Code First` means that the entire schema of the database should be represented in code, including indices, constraints, and other db objects
* We saw how to start working with migrations
    - Install the Entity framework tool by running `dotnet tool install --global dotnet-ef` in the command line
    - Add the package `Microsoft.EntityFrameworkCore.Design` to your project using **nuget package manager**
    - Open powershell on the project (right click on the project, and choose 'Open Terminal`)
    - Create the first migration by running `dotnet ef migrations add InitialCreation`
* We saw that when a migration is created, the tool also creates a snapshot so that it can compare the next model to what it was when the latest migration was created
* We saw that we can now change the model, and then create new migrations using the `dotnet ef migrations add [name]` command
* We saw that we can autmatically upgrade our database to the latest migration by running the command `dbContext.Database.MigrateAsync` [here](https://github.com/kobi2294/Course-2110-AspNetCore/blob/f623be218899c16cc4dcbb8a89f4d69a68d0c842/Day%2004/MoviesApp/MoviesApp/Services/InitService.cs#L32)

### Modifying model aspects using the model builder
* We saw that we can override the `OnModelCreating` method as in [here](https://github.com/kobi2294/Course-2110-AspNetCore/blob/f623be218899c16cc4dcbb8a89f4d69a68d0c842/Day%2004/MoviesApp/MoviesApp/Db/MoviesDbContext.cs#L23)
    * We can specify Keys
    * We can create a constraint that a column is unique
    * We can create indices
    * We can seed meta data

* Other model modifications we can do:
    * Define foreign keys and one-to-many or many-to-many relations
    * Use stored procedures and map to entities for reading or for updating [read more here](https://www.codemag.com/Article/2101031/Calling-Stored-Procedures-with-the-Entity-Framework-in-.NET-5)


    
