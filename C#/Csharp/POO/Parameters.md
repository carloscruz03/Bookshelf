#### What is a parameter? And what is a parameter zone?

Parameters are nothing complex. They are just information that can be passed to methods as parameters. Parameters act as variables inside the method. These are the data passed to a method that a method is expecting to receive in order to perform a task.

For example, if **I create a method that needs to receive an string, an int value and finally an array of numbers**, I need to declare the "parameters" of the function in the parameter zone which is just an space to declare variables just like when you declare some variables in a class.

Parameters are declared in a space called "parameter zone". The parameter zone is the space to define the variables that a method SHOULD receive in order to do a task. This space is not a complex feature, it's literally just the parenthesis in the method:

```csharp
class Program
{
  public void calculateMoonDiameter(/*This is the parameter zone*/) 
  {
	  //Logic goes here
  }
}
```

If a method has stablished some parameters in the parameter zone and they're not added when calling it, the method will throw an error and the program will broke.

> When a **parameter** is passed to the method, it is called an **argument**.
 
For example:

```csharp
class Program
{
  public void registerUser(int age, string name, string[] parkSpaces) 
  {
    Console.Write($"Your age is:{age}");
    Console.Write($"Your name is:{name}");
    Console.Write($"Your parkSpaces are:{parkSpaces}");
    
    Console.Write("Is the data correct?: ");
    string correction = Console.Read();
    
    if(correction == "yes"){
		return "Data saved";
    }
  }
}
```

> The method requires those parameters in order to work, if the method doesn't receives them then it won't work.

>To name a method in C#, is a good practice to follow the casing styles for C#: **camelCase**. camelCase consists of words joined together with the first letter in lowercase and the subsequent words capitalized (e.g., `firstName`).
