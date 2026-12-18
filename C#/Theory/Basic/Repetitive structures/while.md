#Loops 

The `while` loop structure allows to execute a code block in a repetitive way if the stablished condition is true. 

The condition is evaluated always before beginning. When the condition has already been validated, it executes the code block repetitively and then escapes the while scope finishing executing the code inside the `while`.

If the condition is false at the beginning, the code inside the loop will never run.

Syntax:

```c#
int i = 0; //declaring the counter (just a normal variable which will help to create the condition)

while (i < 5) {
  Console.WriteLine(i);
  i++; //By adding the operator ++ to the i variable it means that it will increase by one till it reaches to 4. This cause it's what is stablished as the condition.
}
```

In this example a variable named "i" is initialized as 0 (to prevent predefined value errors), then the while structure is created with the condition being: i must be less than five. 

While the variable is less than five the code inside the while will repeat. In this case, the variable will increment. This will happen because the variable has added the ++ operator, which means the variable will increment by one. As the while repeats the condition, the variable will increment until it's less than five.

>`while` loops are useful when you know at what point a program should stop rather than the number of times it should repeat.

If for example we create a videogame, and in that game we want the player to rise up in the air as long as the user is pressing the spacebar we use a while to avoid writing repeating code:

```c#
while (spacebar == "down") 
{ 
	RiseUp();
}
```

While `spacebar` is equal to `down`, the character will keep rising on the screen. It will exit the `while` loop once the user releases the spacebar, and then the rest of the program will continue.

`while` loops can get dangerous because they depend on that condition to return false at some point to stop. What if we never take our finger off the spacebar? Sounds ridiculous, but theoretically, the program would run forever! This is known as an _infinite loop_. 

Imagine we want to build a tool that can help to check if there are any emails in the inbox. If there are  emails just decrease the amount of emails by one until there are no emails left:

```c#
int emails = 20;  

while (emails > 0)
{
	emails--;
	Console.WriteLine($"one email deleted, {emails} left");
}

Console.WriteLine("INBOX ZERO ACHIEVED!");
```

>**Summary**: `while` loops are good when you know your stopping condition, but not how many times the loop will need to run.