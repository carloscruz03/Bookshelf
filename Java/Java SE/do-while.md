#Loops 

The `do while` is a loop structure that will execute the code block inside the `do` block **once** ALWAYS, and then will check if the condition stablished is **true**.

Because the `do while` executes the code block before checking the condition, it creates a big difference from the `while` loop, who will always check the condition before executing the code.

Syntax:

```java
int number = 0;

do {
  System.out.println(i);
  number += 1; // number = number + 1 => 0 + 1 = 1, 1 + 1 = 2...
}
while (i < 5); 
```

In this example first it's declared a variable which is equal to 0. The code inside the `do` structure will be executed, which will print `0`, and if the condition is true, then it will begin iterating printing `1, 2, 3, 4`. If the condition instead of `<` has `<=` it will end at `5`.

This behavior makes `do/while` useful when you want something to happen at least once, such as showing a message or asking the user for input.

```
Note

In statically typed languages like Java and C#, defining the variables before using them is required by the compiler because while attempting to read them before they have a value assigned, it results in a compile-time error because there is nothing defined yet, it'll be like reading something that doesn't exist. 

This rule applies specifically to local variables, the variables declared inside methods. This will of course impact inside the main method, because, is a method in the end...
```
### Examples of usage:

1) User Input Validation

```java
import java.util.Scanner;
	
	public class InputValidation {
	    public static void main(String[] args) {
	        Scanner scanner = new Scanner(System.in);
	        int age;
	        
	        do {
	            System.out.print("Please enter a valid age (1-120): ");
	            age = scanner.nextInt();
	        } while (age < 1 || age > 120); 
	
	        System.out.println("Age registered successfully: " + age);
	        scanner.close();
	    }
	}
```

In this example the console asks the user to enter his age. The block will execute once. The condition is that, **if the age is less than one OR more than one hundred and twenty**, the block will repeat. What does this mean?.

This means that the user can't be younger than 1, and older than 120. So, therefore the console will keep asking until the user enters a valid age being > 1 OR < 120.

In programming, validation loops have the trick to always trap the user while he's committing mistakes. ==We want the code block to repeat ==

The objective of the condition is to make the validation repeat until the user enter his valid age.

2) Interactive Console Menus

```java
Scanner scanner = new Scanner(System.in);
int choice;
String goback = "";

	do {
		System.out.println("\n--- MAIN MENU ---");
		
		System.out.println("1. View Profile");
		System.out.println("2. Change Settings");
		System.out.println("3. Open BIOS");
		
		System.out.print("Choose an option: ");

		choice = scanner.nextInt();
		
		switch (choice) {
		
			case 1 -> {
				System.out.println("Displaying profile data...");
				System.out.println("Name: Carlos");
				
			}
			
			case 2 -> {
				System.out.println("Opening configuration wizard...");
				System.out.print("Installing software...");
			}
			case 3 -> {
				System.out.println("Opening BIOS");
				System.out.println("OS: Windows");
			}
			default -> System.out.println("Invalid selection. Try again.");
		}
			
			//cleaning buffer. With this, the object gets cleaned, so the past entry stored in memory dissapears
			
			scanner.nextLine();
			
			System.out.print("\nDo you want to go back to the menu?: ");
			goback = scanner.nextLine();
		}
		
		while (goback.equals("yes")); // Keeps running until choice 3 breaks the rule
		scanner.close();
    }
```

In this code there is a menu for the user, when the user chooses an option he enters a case, when the case ends it goes outside and ends in the question, "Do you want to go back to the menu?". If the user says "yes" it will return him to the beginning. If not, the program will close.
