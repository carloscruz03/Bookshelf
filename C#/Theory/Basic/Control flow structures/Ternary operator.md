<h3>Ternary operator</h3>
Ternary Operator is a short-hand if && else. It can be used to replace multiple lines of code with just a single line, and is most often used to replace simple if else statements. To create a Ternary Operator, we need to follow the next syntax:

```c#
variable = (condition) ? expressionTrue : expressionFalse;
```

First is declared a variable to store the result. Followed by a `=` operator and the condition. After it, is followed a `?` operator and then, the two results divided by a `:` operator.

>The type of the variable needs to be the same of the expressions because the result will be stored inside the variable. Therefore, it is mostly used with simple data type values because we are storing them directly inside a variable.

For example:

```c#
int age = 18;
string validation;

validation = (age == 18) ? "You can enter" : "You cannot enter";
Console.WriteLine(validation); // "You can enter"
```

```c#
string color = "green";  
string movement = (color == "green") ? "go" : "stop";  
Console.WriteLine(movement);
```

The example above is equivalent to if else statement:

```c#
string color = "green";  
string movement;  
if (color == "green") {  
  movement = "go";  
} else {  
  movement = "stop";  
}
```

The ternary operator can be used directly inside `Console.WriteLine()` without a temporary variable:

```c#
int time = 20;
Console.WriteLine((time < 18) ? "Good day." : "Good evening.");
```

### Nested Ternary (Optional)

You can nest ternary operators to handle more than two possible outcomes:

```c#
variabletype variable = (condition1) ? expressionTrue1 : (condition2) ? expressionTrue2 : expressionFalse;
```

For example:

```c#
int time = 22;

string message = (time < 12) ? "Good morning."
               : (time < 18) ? "Good afternoon."
               : "Good evening.";
               
Console.WriteLine(message);
```

Ternary statements can be difficult to read, so they are best used with simple expressions and conditions.