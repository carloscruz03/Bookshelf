#Loops

The traditional `for` loop requires you to manually define an index (usually named `i`), where the iteration starts, and where it ends. In simpler words, you use the `for` structure is when you want to have control of the iteration whether you want it to step 2 by 2 (2, 4, 6, 8), skip an element, stop at a specific point, or iterate backwards. We could think the foreach is the same as a while. But it is not. The while is focused on repeating an action till a condition is met. The foreach is used to print sequentially every item in a collection.

The `foreach` loop in C# (equivalent to Java's `for-each`) is designed specifically for traversing every item in a list or array without managing the iteration process manually. We define a sequence of values and tell the computer to repeat the instructions for each item in the sequence.

Instead of tracking index counters (sentinels like `i < 5`), you declare a variable that temporarily holds the value being iterated at the time. A `foreach` loop does not expose the current index of each value, which means you cannot easily modify the iteration sequence, access adjacent indices, or alter the collection while iterating. It simply moves forward through every single element in the structure from start to finish.

```c#
foreach (type element in sequence)
{  
	statement;
}
```

The `foreach` loop is used to iterate over collections, such as an array.

If we were creating a program that simulates the ocarina of time and we want to play a melody we could simulate that iterating through a list of individual notes, playing one after the other. Here’s an example array of notes:

```c#
string[] song_of_Time = {"▶", "A", "▼", "▶", "A", "▼"};
```

and the loop would look like:

```c#
foreach (string note in song_of_Time)
{  
	//It prints in a sequential way all the notes: 1.▶ 2.A 3.▼ 4.▶ 5.A 6.▼
	Console.WriteLine(note);
}
```

Now we are writing the notes to the console representing they're being played.

Another example could be you want to check how many cars does the dealer you work in has available to sell:

```c#
string[] cars = { "Volvo", "BMW", "Ford", "Mazda" };

foreach (string car in cars) 
{
	//It prints in a sequential way all the elements in cars array
    Console.WriteLine(car);
}
```

Now it will print all of the cars available in console.

>A for-each does not create an object to store all elements at once; instead, it declares a single iterator variable that acts as a temporary placeholder for one element at a time. **During each iteration of the loop, the system automatically assign the current value to the placeholder** (the variable) **and then overwrites that same variable with the next item in the sequence** and so on.

The previous examples used arrays, but we can use other similar data structures. These are grouped by the name: “collection”.

>So we can also call `foreach` collection loops.

This is the default approach for scanning standard C# collections like `List<T>`, `HashSet<T>`, or `Queue<T>`:

```c#
// Here what is happening is that we are calling the method FindPending() through the object orderRepository and storing the return value (which is a List<Order> type, that's why we're assigning it to the current list. If it would be a List<Salary> it would not work) to the current list we are creating.
List<Order> activeOrders = orderRepository.FindPending();
double totalRevenue = 0.0;

foreach (Order order in activeOrders) 
{
    totalRevenue += order.Amount; // C# uses properties (Amount) instead of getters (getAmount())
}
```

Or if we would want to create a To-do list with a check box:

```c#
string[] todo = {"respond to email", "make wireframe", "program feature", "fix bugs"};

foreach(string task in todo)
{
	Console.WriteLine($"[] {task}");
}
```

> **Summary:** Use a `foreach` loop when your primary goal is clean, readable code that touches every single element of a collection. Use a `for` loop when you need strict control over the iteration sequence, such as accessing the index directly, skipping elements, or performing multi-index mathematical operations.