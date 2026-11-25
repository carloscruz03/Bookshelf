#Loops

The `do while` is a loop structure that will execute the code block inside the `do` block once ALWAYS, and then will check if the condition stablished is true.

Because the `do while` executes the code block before checking the condition, it creates a big difference from the `while` loop, who will always check the condition before the code block executes. The program in the block now runs once and _then_ checks the conditional statement. It will either stop or continue to execute until the condition is no longer true. 

Syntax:

```c#
int number = 0;

do {
  Console.WriteLine(number);
  number += 1; // number = number + 1 => 0 + 1 = 1, 1 + 1 = 2...
}
while (number < 5); 
```

_(Note: The variable `i` in your example was corrected to `number` so the code executes properly)._

In this example first it's declared a variable which is equal to 0. The code inside the `do` structure will be executed, which will print 0, and if the condition is true, then it will begin iterating printing 1, 2, 3, 4. If the condition instead of `<` has `<=` it will end at 5.

This behavior makes `do/while` useful when you want something to happen at least once, such as showing a message or asking the user for input.

>In statically typed languages like C# and Java, defining the variables before using them is required by the compiler because while attempting to read them before they have a value assigned, it results in a compile-time error because there is nothing defined yet, it'll be like reading something that doesn't exist.
>
>This rule applies specifically to local variables, the variables declared inside methods. This will of course impact inside the `Main` method, because, is a method in the end...

A new simpler example to understand better is for example if we're creating a videogame and we want to show the start screen for at least one frame to the player. If the user does not hit next, we want the start screen to continue to appear until they do so.

```c#
bool startGame = false;

do{  
	ShowStartScreen();
} 
while (!startGame);
```

 The program runs once, showing the start screen for one frame, then checks to see if the player has started the game. If the player has yet to start the game, it will call `ShowStartScreen()` again and will then continue to show the start screen until the player presses start.

We could use a `do...while` loop if we want something to run once, but then stop if a condition is met:

**User Input Validation**

```c#
using System;
	
public class InputValidation {
    public static void Main(string[] args) {
        int age;
        
        do {
            Console.Write("Please enter a valid age (1-120): ");
            age = int.Parse(Console.ReadLine());
        } while (age < 1 || age > 120); 

        Console.WriteLine("Age registered successfully: " + age);
    }
}
```

In this example the console asks the user to enter his age. The block will execute once. The condition is that, if the age is less than one OR more than one hundred and twenty, the block will repeat. What does this mean?.

This means that the user can't be younger than 1, and older than 120. So, therefore the console will keep asking until the user enters a valid age being > 1 OR < 120.

In programming, validation loops have the trick to always trap the user while he's committing mistakes. ==We want the code block to repeat ==. The objective of the condition is to make the validation repeat until the user enter his valid age.

**Interactive Console Menus**

```c#
using System;

public class ConsoleMenu {
    public static void Main() {
        int choice;
        string goback = "";

        do {
            Console.WriteLine("\n--- MAIN MENU ---");
            
            Console.WriteLine("1. View Profile");
            Console.WriteLine("2. Change Settings");
            Console.WriteLine("3. Open BIOS");
            
            Console.Write("Choose an option: ");
            choice = int.Parse(Console.ReadLine());
            
            switch (choice) {
                case 1:
                    Console.WriteLine("Displaying profile data...");
                    Console.WriteLine("Name: Carlos");
                    break;
                
                case 2:
                    Console.WriteLine("Opening configuration wizard...");
                    Console.Write("Installing software...");
                    break;
                
                case 3:
                    Console.WriteLine("Opening BIOS");
                    Console.WriteLine("OS: Windows");
                    break;
                
                default:
                    Console.WriteLine("Invalid selection. Try again.");
                    break;
            }
                
            // In C#, int.Parse(Console.ReadLine()) consumes the entire line including the newline.
            // There is no leftover object buffer to clean like there is with Java's Scanner.
            
            Console.Write("\nDo you want to go back to the menu?: ");
            goback = Console.ReadLine();
        }
        while (goback == "yes"); // Keeps running until choice breaks the rule
    }
}
```

In this code there is a menu for the user, when the user chooses an option he enters a case, when the case ends it goes outside and ends in the question, "Do you want to go back to the menu?". If the user says "yes" it will return him to the beginning. If not, the program will close.