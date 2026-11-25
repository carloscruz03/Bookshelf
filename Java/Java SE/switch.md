#Loops

The `Switch` is one of the many conditionals structure. This structure allows multiple paths based in the evaluation of a simple value, not a complex one. The result of this condition will be executed by a group of `case` sentences. In simpler words, depending on the condition, there will be `cases` variating on the condition. When the case is accomplished to get out from it the developer needs to add `break;`.

```java
Scanner sc = new Scanner(System.out);
String dia;
int numDia = 0;

System.out.println("Enter a number from 1 to 7");
numDia = sc.nextInt();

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
		
	//default activates when the user enters something out of the stablished.
	default: System.out.println("Number out of record");
}

System.out.println("The day of the week is "+dia);
```

How does it works? The user declares two variables, one of them is the one where the user will enter the number of the day. dia variable will have a different value depending on the number. When the case is over the variable takes the value of the case and goes outside of the switch. The sout takes the variable dia and as it's value has been defined it prints in screen the day depending on the case that happened.

### case ->

In the switch statement, by each case defined a ```:``` is added after the number of the case. But, after Java 14, there lambda operator now can be used in instead of the semicolon. It allows to make the same actions but, without needing to add the break; statement, making it optional.

With the traditional colon (`:`), if you forget to type `break;` at the end of a case, the program execution "falls through" into the next case block. The arrow (`->`) syntax automatically executes **only** the code on its right side and then exits the switch block completely. No `break` statement is required.

Syntax:

```java
switch (choice) { 

	case 1 -> System.out.println("Displaying profile data..."); 
	case 2 -> System.out.println("Opening configuration wizard..."); 

	default -> System.out.println("Access denied");
}
```

Example:

```java
Scanner scanner = new Scanner(System.in);  
int choice;

do { 
	System.out.println("\n================MAIN MENU================"); 
	
	System.out.println("1. View Profile"); 
	System.out.println("2. Change Settings"); 
	System.out.println("3. Exit"); 
	
	System.out.print("Choose an option: "); 
	
	choice = scanner.nextInt(); 
	
	switch (choice) { 
		case 1 -> System.out.println("Displaying profile data..."); 
		case 2 -> System.out.println("Opening configuration wizard..."); 
		case 3 -> System.out.println("Exiting application. Goodbye!"); 
		
		default -> System.out.println("Invalid selection. Try again."); 
	} 
} while (choice != 3); // Keeps running until choice 3 breaks the rule
```

Also this can be used to store the value of a variable and ```return```-it more directly:

```java
Scanner scanner = new Scanner(System.in);  

int accessLevel;
String admin, manager;

if (admin){
	accessLevel = 1;
} elif (manager){
	accessLevel = 2;
} 
else{
	System.out.println("User role undefined");
}

// Assigning a value directly using the switch expression 
String userRole = switch (accessLevel) { 
	case 1 -> "Admin"; 
	case 2 -> "Manager"; 
	
	default -> "Guest"; // Exhaustiveness is required here 
};

System.out.println("User role is "+userRole);
```

If a case requires more than one line of code, the code block can simply wrap the statements in curly braces `{}`:

```java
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
```