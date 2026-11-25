#Conditionals 

If & else belongs to the group of conditional structures that allow a program to execute different actions depending on certain conditions. 
### if

`if` is a control structure that allow to decide between two options: a true option and a false option. `if` defines that `if` the stablished condition is true, a portion of the code inside the `if` will be executed . `if` not it will not be executed. If is exclusive, if the condition is true it goes a path, if not another.

Syntax:

```java
int edad = 18;

// >= (Greater than or equal to)
if (edad >= 18){
	System.out.println("Your an adult congratulations");
}

System.out.println("Condition evaluated");
```

The code doesn't inside the `if`. If there's any other code outside the `if`, it will execute after the evaluation of the condition.
### else

`else` is an extension of the `if` sentence. It means `if not` or `in the contrary`. If the condition is false in the `if` block, the code continues to the `else` block.

```java
int edad = 15;

// >= (Greater than or equal to)
if (edad >= 18){
	System.out.println("Your an adult congratulations");
} else{
	System.out.println("Your a kid :(");
}
System.out.println("Condition evaluated");
```

The `else` statement doesn't take any condition, because this is the plan B of the code. If the `else` executes it's because the `if` didn't execute or was false. If the `if` executes the `else` doesn't executes.
### Multiple Conditionals

Multiple conditionals refers to nesting `if` conditionals if the first `if` isn't correct instead of goind directly to the `else`. Consists in evaluating the first condition, if the condition is not met, at the `else` side it's stablished a new condition and so the quantity of times it's necessary. Multiple Conditionals is also known as `else if` or `nested if`. This structure takes a condition as the normal `if` does.

```java
int edad = 15;
boolean employee = true;
boolean ID = true;

// >= (Greater than or equal to)
if (edad >= 18){
	System.out.println("Your an adult congratulations");
	
	if (ID){
		System.out.println("ID checked");
	}
} 

else {
	
	if (employee) {
		System.out.println("Your an employee");
	} 
	
	else {
		System.out.println("I'm sorry, you cannot enter the building. You need to be older age and an employee");
	}
}

System.out.println("Condition evaluated");
```

There is a way to simplify this nested conditions:

```java
int edad = 15;
boolean employee = true;
boolean ID = true;

// >= (Greater than or equal to) the && adds a new condition that needs to be accomplished.
if (edad >= 18 && ID){
	System.out.println("Your an adult congratulations, you even have your ID");
} else if (employee) {
	System.out.println("Your can enter the building!");
} else{
	System.out.println("I'm sorry, you cannot enter the building. You need to be older age and an employee");
}

System.out.println("Condition evaluated");
```
