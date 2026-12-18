#Conditionals

If & else belongs to the group of conditional structures that allow a program to execute different actions depending on certain conditions.
### if

`if` is a control structure that allow to decide between two options: a true option and a false option. `if` defines that if the stablished condition is true, a portion of the code inside the `if` will be executed. if not it will not be executed. If the condition is true it goes a path, if not another.

Syntax:

```c#
int edad = 18;

// >= (Greater than or equal to)
if (edad >= 18) 
{
    Console.WriteLine("Your an adult congratulations");
}

Console.WriteLine("Condition evaluated");
```

The code doesn't stop inside the `if`. If there's any other code outside the if, it will execute after the evaluation of the condition.
### else

else is an extension of the if sentence. It means if not or in the contrary. If the condition is false in the if block, the code continues to the else block.

```C#
int edad = 15;

// >= (Greater than or equal to)
if (edad >= 18) 
{
    Console.WriteLine("Your an adult congratulations");
} 
else 
{
    Console.WriteLine("Your a kid :(");
}

Console.WriteLine("Condition evaluated");
```

The else statement doesn't take any condition, because this is the plan B of the code. If the else executes it's because the if didn't execute or was false. If the if executes the else doesn't executes.
### Multiple Conditionals

Multiple conditionals refers to nesting if conditionals if the first if isn't correct instead of going directly to the else. Consists in evaluating the first condition, if the condition is not met, at the else side it's stablished a new condition and so the quantity of times it's necessary. Multiple Conditionals is also known as else if or nested if. This structure takes a condition as the normal if does.

Note: In C#, the boolean data type is declared using the keyword `bool` instead of `boolean`._

```C#
int edad = 15;
bool employee = true;
bool ID = true;

// >= (Greater than or equal to)
if (edad >= 18) 
{
    Console.WriteLine("Your an adult congratulations");
    
    if (ID) 
    {
        Console.WriteLine("ID checked");
    }
} 
else 
{
    if (employee) 
    {
        Console.WriteLine("Your an employee");
    } 
    else 
    {
        Console.WriteLine("I'm sorry, you cannot enter the building. You need to be older age and an employee");
    }
}

Console.WriteLine("Condition evaluated");
```

There is a way to simplify this nested conditions:

```C#
int edad = 15;
bool employee = true;
bool ID = true;

// >= (Greater than or equal to) the && adds a new condition that needs to be accomplished.
if (edad >= 18 && ID) 
{
    Console.WriteLine("Your an adult congratulations, you even have your ID");
} 
else if (employee) 
{
    Console.WriteLine("Your can enter the building!");
} 
else 
{
    Console.WriteLine("I'm sorry, you cannot enter the building. You need to be older age and an employee");
}

Console.WriteLine("Condition evaluated");
```
