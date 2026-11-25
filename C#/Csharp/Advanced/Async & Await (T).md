#OOP
### Synchronous

**Synchronous** model means that *Tasks* **run one after another in a strict, predictable sequence** in a single thread, normally the **main thread**. This means that each line of code waits for the previous one to finish. Operations freeze until all the *Tasks* are executed one by one. 

An example of this can be preparing breakfast. People start with the coffee maker, then stand there and wait for it to finish, then put bread in the toaster, and stand there waiting again. The bread goes out and its ready to put the butter on it and finally the "programming" is done, because all the *Tasks* are done. Each process is a *Task*.

![[synchronous.webp | 500]]

What actually happens is that (**as explained here: [[Threads & Tasks (T)]]**) tasks run and each one is passed into the **the main thread**. Inside this thread all the tasks run one by one, executing then letting other tasks run. So, in order to execute them all, it follows a sequential order where one task is executed after the other going through the thread.

>This method ensures predictability and simplicity in code execution but may lead to inefficiencies when dealing with time-consuming operations.
#### Implement synchronous model

The implementation of this model is the **default execution model** in almost every programming language. So, in order to apply it, we don't need to add any keywords or operators. Any programming, is a synchronous task as long as they rely on one task to finish to begin another:

```c#
using System;
using System.IO;

string filePath = "data.txt";

// Execution halts right here until the OS finishes reading the entire file from the disk
string content = File.ReadAllText(filePath); 

//After reading the file it prints its content
Console.WriteLine(content);
```
### Asynchronous

There is another model to solve this problem which is called **Asynchronous**. Asynchronous programming is a model where the program doesn't stops waiting for all the tasks to be executed. In this model all the tasks run at the same time in a single thread. The equivalent of the previous breakfast example would be starting the coffee maker and **immediately** put bread in the toaster while the coffee is brewing. You are waiting for both to finish while keeping yourself free to do other things. **All the task run at the same time** and the program doesn't wait to finish all the tasks.

Asynchronous programming allows tasks to execute independently of one another in a single thread, enabling concurrent execution and improved performance. Unlike synchronous programming, where each task waits for the previous one to complete, asynchronous tasks can run concurrently, utilizing resources more efficiently and enhancing responsiveness in applications.

![[asynchronous1.webp | 500]]
#### Implement Asynchronous model

To implement this model is necessary to use the `async` keyword along with `await`. It also uses the `Task` keyword to define a task that uses uses both keywords `async` and `await` to determine flow.

The first step is to implement to asynchronous model is to understand that as synchronous is the by default concept, the normal way computers execute instructions. Asynchronous is a different and non default model, so it requires a special way to apply it.

Asynchronous begins by adding the keyword `async`. This keyword defines an statement or method as `async`. Then it follows the  `Task` keyword to define the 

```

```

> **Warning**: In general, it is not a good practice to mix concepts like Multithreading and Asynchronous programming. Asynchronous programming solves a problem that a thread also solves. So, if both are combined this will be redundant and generate a waste of system resources. **If you create a single independent thread for executing an asynchronous method that waits for an answer/input, you'll have a system thread blocked. This will consume memory and resources without doing anything more than wait**. 

Asynchronous programming is designed for I/O (Input/Output) tasks. Like a HTTP request, or a database query, or reading a file. In these tasks the main thread frees up to do other tasks meanwhile it waits for the hardware to respond. These tasks doesn't consume additional tasks while it waits.

Multithreading is designed for heavy compute tasks like image processing, data mining or performing complex mathematical operations. Here, there are a lot of tasks that need many threads in order to work fluently.

> In conclusion, asynchronous tasks are excellent for Input/Output tasks like networking, AP's or working with databases. Becoming useful for being memory efficient and not consuming many resources freeing up the thread while it waits for the tasks to finish. Meanwhile Threads operate better for CPU heavy tasks like calculus or heavy processing allowing to execute multiple tasks in parallel using the CPU.

### Best Practices

> **Use a Thread Pool:** If you truly need to execute code on a background thread (because it is a CPU-heavy task), do not create a thread from scratch (`new Thread()`). Use your language's abstractions (such as `Task.Run` in C# or `ThreadPoolExecutor` in Java/Python) that manage threads efficiently.

>**Keep Async Pure:** If your method is asynchronous (`async`), trust the framework. Let the operating system and runtime environment handle the waiting without forcing manual threads.

 >**The Only Valid Scenario:** They are only combined when you have a very heavy CPU-bound task and want to avoid freezing the user interface. In that case, you start a background thread and asynchronously `await` for that thread to finish its computation.
 
Need to explain how do this works along with theads. Like everything is running at the same time, and how it relies with threads and if each task runs in a thread.