## Day 01 - Intro to the web, GIT and Async development
### Projects:
|     |     |
| --- | --- |
| [Hello net Core](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2001/HelloNetCore) | Introduction to .net core and GIT | 
| [Fun with TPL](https://github.com/kobi2294/Course-2110-AspNetCore/tree/main/Day%2001/FunWithTpl) | Introduction to TPL using WPF app |

### Intro to WEB
* We talked about how the web evolved froma huge repository of pages, to repository of web sites to repository of single page apps
* We discussed how the http protocol works and about it being "connection"-less and "session"-less

### Intro to GIT
* We talked about source control evolution and focused on GIT
* We saw what is the meaning of local repository and that you can work with a local repository on its own
* We understood the meaning of `CheckOut` that sets the content of the folder to a snapshot of a specific version stored in the repository
* We saw how to `stage` and `commit` versions
* We saw how to `Push`, `Pull` and `Fetch` versions from the remote repository
* We understood the conditions that are required in order to be able to `Push` to remote

### Introduction to Asyncronous development
* We defined the concept of Thread as a means to run code in the CPU
* We defined the concept of Process 
* We understood that processes and threads are Operating system resources
* Processes can not touch each others memory, if they need to share data, they send the data through communication socket.
* Threads belong to processes, and are responsible to run code
* Each thread has its own stack, and other parts of memory, which makes it an expensive resource (in time) for the operatin system to allocate
* More so, the existance of many threads makes the CPU "time sharing" less effective. 
* We understood that classic concurrent programming used to synchronizing threads by blocking certain threads until other threads finished their job. This increased the number of live threads at any point in time
* TPL is a new async development paradigm, which aims to reduce the number of active threads by releasing threads temporarily instead of blocking them.
* We talked about the `Thread Pool` and how .net manages the threads that are aimed at background calculations

### Task Parallel Library
* We saw that a `Task` is just box that contains a value of type T and a property that tells us if the value is ready or is it still in progress
* We emphasized that the `Task` itself does not **"do"** anything. The **Thread** is what runs the code. The `Task` is the box where we store the result.
* We saw how to send code to the `Thread Pool` using `Task.Factory.StartNew` and understood that it returns a task as a way to follow the completion of the code that runs in the threadpool
* We saw how to ask the Task to schedule execution of a delegate after it completes, using the `ContinueWith` method
* We saw how to specify **In which thread** we want the continuation to run, to make sure we do not modify visual items in the thread pool
* We saw that `async await` are keywords that replace using `ContinueWith`. In fact, the compiler compiles each `await` into a `ContinueWith`
* We understood that the `await` keyword causes the compiler to split the method into parts, where the first part **actually ends** in the line where the `await` is. The first part runs synchronously and the second part becomes the continuation of the task.

### Async Await
* We have explored how async await works
* We noticed that in the **TPL Paradigm**, each method is considered **0 time** method.
* When we declare a method as `async`, we define a **0 time** method that has a second part that runs **"Later"**
* We saw that `ContinueWith` actually returns a Task which represents the chaining of the original task and the continuation delegate
* We saw that `async` methods also return such a `Task`

### Task creators
We saw that we many ways to create a task
|   |        |       |
| - | ------ | ----- |
| 1 | `Task.FromResult<T>` | Creates a completed `Task<T>` with the provided result |
| 2 | `Task.FromException<T>` | Creates a faulted `Task<T>` with the provided exception |
| 3 | `Task.Delay` | Creates a `Task` in progress, that will automatically complete after the provided time has passed |
| 4 | `Task.Factory.StartNew<T>` | sends code to run in the thread pull and returns a task to monitor the status of execution and result |
| 5 | `task.ContinueWith<T>` | Chains a delegate to the source task and returns a new Task representing the combined result |
| 6 | `Task.WhenAll` | Takes a colleciton of tasks and returns a single tasks the completes when **all** tasks are completed and has the results of all of them as an array of results |
| 7 | `Task.WhenAny` | Takes a colleciton of tasks and returns a single tasks the completes when **any** tasks are completed and has the first task that completed as result |
