#OOP 

Methods are a group of statements that create a block of code which are given an identify name, which perform one task at the time. This task will happen in a determined moment. What this means is that a method won't happen until it's called.

The syntax of a method most generally needs to first define the data type the method it's going to return. Then the name of the method. Next is the parenthesis. This parenthesis is referred to be the "parameter zone" where the parameters are going to be declared (more information here: [[Parameters]]. 

And finally add a pair of curly braces (`{}`). Inside these braces all the statements that create the method will be written. All the statements inside the curly braces will be called as the "method body".

Methods are used to perform certain actions, and they are also known as **functions**.

For example: 

```csharp
class Program
{
  int addNumbers() 
  {
    int num1 = 2;
    int num2 = 5;
    int result = num1 + num2;
    
    return result;
  }
}
```

This method performs a mathematical operation of adding two numbers. To execute this method first need to call it. To call a method you need to write its name along with a parenthesis and finally a semicolon (`;`).

For example:

```csharp
class Program {

static int addNumbers() {
    int num1 = 2;
    int num2 = 5;
    int result = num1 + num2;
    
    return result;
  }
  //main method. This method starts the application and it's the entrypoint for the entire program.
  public static void Main(string[] args){
	  addNumbers();  
  }
}
```

Because the method doesn't has any parameters, when calling it it's not necessary to add any. If it had parameters, then in the parenthesis when calling it it would be mandatory to add them. 

For example:

```csharp
class Program {

static int addNumbers(int num1, int num2) {
    int result = num1 + num2;
    
    return result;
  }
  //main method. This method starts the application and it's the entrypoint for the entire program.
  public static void Main(string[] args){
	  addNumbers(2, 5);  
  }
}
```

 As mentioned before, a method needs to have declared first the data type that it's going to return. As wee see in the example, there is a keyword named `return` that as it's name implies, "returns" the result of the task. The type of value that returns gives back it's the same that was defined at the beginning. 

It may look complex, but the process is simple:

A method groups statements and creates a block of code, the result of the task it's given back using the `return` keyword. 

When the method is called, and it has a `return`, the method calling statement takes the result as it's value and that statement that looks like a calling a method, now holds the result of the operation. 

It's like a vending machine, a vending machine **returns** something back, which is what happens with `return`, it gives back the result.

Why does a method needs to "return" anything? This happens because the method performs an task, if a `return` isn't added then the result of the task won't be accessible and it will stay inside the scope of the method and it will throw an error:

![[Pasted image 20260827104952.png]]

A method doesn't need to return something always, if a method doesn't require parameters, then you need to write `void` as the type of the method. `void` is a type that means "nothing". It means that the method doesn't needs to returns anything.

For example:

```csharp
class Program {

static void addNumbers() {
    int num1 = 2;
    int num2 = 5;
    int result = num1 + num2;
    
    //NOT NECESSARY ANYMORE!
    //return result; 
  }
  //main method. This method starts the application and it's the entrypoint for the entire program.
  public static void Main(string[] args){
	  addNumbers();  
  }
}
```

Now it doesn't returns anything:

![[Pasted image 20260827105343.png]]

If you wish to see the result in console, then need to add a `Console.Write();` to get to the result:

```csharp
class Program {

static void addNumbers() {
    int num1 = 2;
    int num2 = 5;
    int result = num1 + num2;
    Console.Write(result);
    
    //NOT NECESSARY ANYMORE!
    //return result; 
  }
  //main method. This method starts the application and it's the entrypoint for the entire program.
  public static void Main(string[] args){
	  addNumbers();  
  }
}
```

Now it shows in console the result, but it doesn't returns it. So the method doesn't holds the result value:

![[Pasted image 20260827105616.png]]



### Arrow methods (lambda)









### Method overloading + Optional parameters






### Good practices

>It's a good practice to always add the [[Access modifiers (!)]] at the beginning of the method. This will define if the method can be accessed when instancing the class, or not. Or when inheriting the class, or not.

> In C# there is no distinction between a method and a function. Each do the same work. Meanwhile in languages like C, C++ or Visual Basic a method doesn't return anything while a function does return a value.

>Methods need to be called inside a main method, they can't be called inside a normal class. A class is only a blueprint, not a execution point. 

> The main method is the entry point for an application, where all the code inside it will be executed. And shown in console. It's structure consists to first add the keyword `static`, followed by the type it will return `void`. It's type will be `void` because it won't return anything, it will execute the program. And finally the name `Main` (C# won't recognize it if it's not named in Upper Case) and finally the parameters `string[] args` followed by the curly braces.

>All methods must be written inside a class. (In languages like C, C++ or Visual Basic you can write methods out of a class. In C# this is not possible.)