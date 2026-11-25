#ConcurrentProgramming 

When an application runs in a computer, the operating system automatically creates a single thread called the **Main Thread**, (or primary thread) to execute the `Main` method line-by-line. 

Threads represents a single, independent execution path through the whole program code that executes only one process or *task* at the time. When the execution of the task is done, the thread receives another task and so on till the program finishes or close. 

A **Thread** is the smallest unit of execution within a process that an operating system allocates processor time to. 

>In programming, the group of methods and statements that perform actions are called **Tasks**. *Tasks* can be executed in two ways: A sequential order also called **Synchronous** programming or a parallel order also called **Asynchronous** programming.

Threads in the real life are a nothing more than string of wool, but the concept is attached to the idea of a sequence of events connected one to another like a chain. The logic idea of the thread of history where all the events consist of a common path or **thread**. Or in social media referring to the sequence of messages sent by a person, the **thread** of the conversation or the set of connected topics people have been talking about.

In programming, threads share a similar meaning: A thread in programming is a **single** sequence stream (**Stream significa corriente por lo que se refiere al proceso de inicio a fin que realiza una tarea o también conocido como el flujo de la misma como un río**) that performs **only one process** at the time. 

Applications, by default, run using only one thread. Which means that the CPU's performance relies on a sequential process where each task needs to finish before another one begins inside the same thread. 

Using only one thread creates CPU's performance issues. Also with large applications it doesn't help either because the interface could freeze waiting to complete heavy backend tasks. And finally it wastes processing power by waiting on a thread to finish the tasks. 
#### Diagram of single thread compared to multi-threading execution

![[0_sreXOlRKqkFPHXSB.webp | 500]]

So in order to avoid these problems, we implement a new concept called: **Multi-Threading**.

**Multi-Threading** is a concept that refers to the implementation of various threads in an application in order to increase the CPU's performance when the application is running. Instead of having only one stream that executes the whole application functions and methods and read it's statements, it uses many stream so the work is distributed between the streams.

This helps with the fluency of the application making it able to not freeze while it waits for other tasks to finish. In this case all the task run in parallel, so each task begin and finish in it's own thread having many tasks being executed at the same time. For example this can help the UI to remain responsive while background tasks run and it handles multiple operations at once, increasing efficiency by using multiple CPU cores efficiently.

>Note: Threads doesn't rely on the amount of CPU cores. A CPU may have 2 cores and still implement multi-threads. Threads are digital, not physical. Cores are physical.
#### Diagram of single thread execution vs multi-threading execution

![[Pasted image 20260910100155.png | 500]]

In this diagram there is a visual representation of how threading works. Using a single thread to execute the application means that there will be only one stream executing all of the code. Instead, by applying many threads the performance be fluent and the code will execute more distributed.

### Threads in code

To apply threads, is good to understand the concept of monotask, and multitask applications. **Monotask** applications are the type of applications that use only one thread. This applications do a only one task and focuses the CPU and resources into that task. Meanwhile a **Multitask** application makes many tasks and uses more than one thread. These applications distribute the CPU and resources between the different threads to execute the various tasks it handles. A good example of multitask application, is the Windows OS.

If I create a class where in it's main method it prints some messages:

```c#
namespace Mimic
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello");
            Console.WriteLine("From");
            Console.WriteLine("Mimic");
        }
    }
}
```

All of these messages are being executed by the **main thread**:

![[Pasted image 20260910102510.png]]

This thread exists by default and can be manipulated, for example you can make the execution of each message slower by a second using the `Thread.Sleep()` method. 

Now if we add more tasks to the class:

```c#
namespace Mimic
{
    public class Program
    {
        static void TellHour()
        {
            string hour = DateTime.Now.ToString("hh tt");
            Console.WriteLine($"The current time is: {hour}");
        }

        static void TellDate()
        {
            string day = DateTime.Now.Day.ToString();
            Console.WriteLine($"The current date is: {day}");
        }

        static void Main(string[] args)
        {
            Console.WriteLine("Hello");
            Console.WriteLine("From");
            Console.WriteLine("Mimic");

            TellHour();
            TellDate();
        }
    }
}
```

It's normal to think that we may have now more threads executing each task, one for telling the hour, another for the date and one for the messages. But no, we are still using one thread. This only thread executes all the tasks.

As explained before, the thread follows a sequential order where the messages are first executed, then the `TellHour()` method is executed and finally the `TellDate()` method. As it seems in the result:

![[Pasted image 20260910104845.png]]

Everything was executed from the first to the last.


Explain the Thread pool.