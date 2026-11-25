#Loops

The `Switch` is one of the many conditionals structure. This structure allows multiple paths based in the evaluation of a simple value, not a complex one. The result of this condition will be executed by a group of `case` sentences. In simpler words, depending on the condition, there will be `cases` variating on the condition. When the case is accomplished to get out from it the developer needs to add `break;`.

```c#
String dia = "";
int numDia = 0;

Console.WriteLine("Enter a number from 1 to 7");
numDia = int.Parse(Console.ReadLine() ?? "0"); //the ?? along with the 0, states that the input of the user cannot be 0.

//To have a valid condition, the variable needs to be declared, if not then the condition will be null.
switch(numDia){
	case 1: dia = "lunes";
		break; // Mandatory to avoid bugs. It stops the execution of the case 1.
	case 2: dia = "martes";
		break;
	case 3: dia = "miercoles";
		break;
	case 4: dia = "jueves";
		break;
	case 5: dia = "viernes";
		break
	case 6: dia = "sabado";
		break;
	case 7: dia ="domingo";
		break;
		
	// default activates when the input doesn't match any established cases.
	default: Console.WriteLine("Number out of record");
	break;
}

Console.WriteLine($"The day of the week is {dia}");
```

A `switch` statement begins with the `switch` keyword, then has a **switch expression** in parentheses. After that, **cases** are a defined relative to the `switch` expression.

The comparison after the `case` keyword is applied to the `switch` expression. When we say `switch (numDia)` followed by `case 1: dia = "lunes"`, the program checks whether `numDia` is value is equal to `"lunes"`. Cases will check for equality when no Boolean operator is provided, such as with all of the continuous cases.

The cases are evaluated in the order they are defined. When a `case` **matches** with the `switch` expression, the code block for that `case` is executed. When a `case` does not match the `switch` expression, the program moves on to the next `case`. The code inside the `default` case will only run if no other `case` is met. The `default` case is optional in a `switch` statement.

Each case must end by using a keyword that instructs the program where to go next. For each case in the preceding example, we used the `break` keyword, which causes the program to exit the `switch` statement and continue executing after its closing curly brace (`}`). There are a few other keywords that can be used to exit a switch, including `return` and `throw`, which we will cover in later lessons. For now, however, you should end each case with a `break` statement.

Another good example would be:

```c#
double ph = 14.0;

switch (ph)
{
	case <= 3:
	Console.WriteLine("Very Acidic");
	break;
	
	case < 7:
	Console.WriteLine("Acidic");
	break;
	
	case >= 11:
	Console.WriteLine("Very Basic");
	break;
	
	case > 7:
	Console.WriteLine("Basic");
	break;
	
	default: Console.WriteLine("Neutral");
	break;
}

/* IF ELSE COMPARISON
if (ph < 7)
{
	Console.WriteLine("Acidic");
}
else if (ph > 7)
{
	Console.WriteLine("Basic");
}
else
{
	Console.WriteLine("Neutral");
}
*/
```
### Modern switch()

In modern switch expressions:

- The `case` keyword is replaced by expression arms (`=>`).
- The `default` keyword is replaced by the discard pattern (`_`).
- The evaluation returns a result directly, removing the need for `break;`.

==Note: C# uses the fat arrow (`=>`), whereas Java uses `->`.==

Syntax comparison:

```c#
//Old
switch(choice){
	case 1: option = "Displaying profile data...";
		break; // Mandatory to avoid bugs. It stops the execution of the case 1.
	case 2: option = "Opening configuration wizard...";
		break;
	case 3: option = "Exiting application. Goodbye!";
		break;
		
	// default activates when the input doesn't match any established cases.
	default: Console.WriteLine("Invalid selection. Try again.");
}

//New
string message = choice switch { 
	1 => "Displaying profile data...", 
	2 => "Opening configuration wizard...", 
	3 => "Exiting application. Goodbye!", 
	_ => "Invalid selection. Try again." // '_' replaces 'default' 
};

 Console.WriteLine(message);
```

Example:

```c#
int choice = 0;

do 
{
    Console.WriteLine("\n==============MAIN MENU==============");
    
    Console.WriteLine("1. View Profile");
    Console.WriteLine("2. Change Settings");
    Console.WriteLine("3. Exit");
    
    Console.Write("Choose an option: ");
    choice = int.Parse(Console.ReadLine() ?? "0");

    string message = choice switch 
    {
        1 => "Displaying profile data...",
        2 => "Opening configuration wizard...",
        3 => "Exiting application. Goodbye!",
        
        _ => "Invalid selection. Try again."
    };

    Console.WriteLine(message);

} while (choice != 3);
```

Also this can be used to store the value of a variable and ```return```-it more directly:

```c#
public static string GetUserRole(int accessLevel) { // Assigns and returns directly using a switch expression 
	return accessLevel switch { 
		1 => "Admin", 
		2 => "Manager", 
		_ => "Guest" // Exhaustiveness is required 
	}; 
}
```

Modern C# (C# 7.0+) also upgraded traditional `switch` statements, allowing pattern matching alongside the `case` and `default` keywords. This means C# changed how `switch` works so the cases can be based on **type**, **conditions**, or **shapes**, rather than just matching exact numbers or string:

```C#
int score = 85;

switch (score)
{
    case >= 90:
        Console.WriteLine("Grade A");
        break;
    case >= 80:
        Console.WriteLine("Grade B");
        break;
    default:
        Console.WriteLine("Grade C or lower");
        break;
}
```

For example:

#### 1. Matching by Type (Type Pattern)

Check what kind of object something is and instantly assign it to a new variable.

```c#
switch (obj)
{
    case int i:
        Console.WriteLine($"It is an integer: {i}");
        break;
    case string s:
        Console.WriteLine($"It is a string of length: {s.Length}");
        break;
}
```
#### 2. Adding Conditions (The `when` Clause)

Filter the matches using the `when` keyword to add extra logic.

```c#
switch (obj)
{
    case int n when n > 100:
        Console.WriteLine($"It is a large number: {n}");
        break;
    case string s when s.StartsWith("A"):
        Console.WriteLine($"It is a string starting with A: {s}");
        break;
}
```

#### 3. Matching Object Properties (Property Pattern)

Look inside an object's properties directly.

```C#
switch (passenger)
{
    case BusinessClassPassenger b when b.IsFrequentFlyer:
        UpgradeSeat();
        break;
    case Passenger p when p.Age < 2:
        TicketPrice = 0;
        break;
}
```