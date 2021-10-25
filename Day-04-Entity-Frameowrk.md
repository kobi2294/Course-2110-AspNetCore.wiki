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
    
