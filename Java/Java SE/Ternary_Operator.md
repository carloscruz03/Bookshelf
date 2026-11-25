#Conditionals

Ternary Operator is a short-hand if && else. It can be used to replace multiple lines of code with just a single line, and is most often used to replace simple if else statements. To create a Ternary Operator, we need to follow the next syntax:

```java
variable = (condition) ? expressionTrue :  expressionFalse;
```

First is declared a variable to store the result. Followed by a `=` operator and the condition. After it, is followed a `?` operator and then, the two results divided by a `:` operator. 

==The type of the variable needs to be the same of the expressions== because the result will be stored inside the variable. Therefore, there can't be any functions. It can only be simple data type values because we are storing them inside a variable.

For example:

```java
int age = 18;
String validation;

validation = (age==18) ? "You can enter" : "You cannot enter";
System.out.println(validation); //"You can enter"
```


The ternary operator can be used directly inside `System.out.println()` without a temporary variable:

```java
int time = 20;
System.out.println((time < 18) ? "Good day." : "Good evening.");
```

### Nested Ternary (Optional)

You can nest ternary operators to handle more than two possible outcomes:

```java
variable = (condition1) ? expressionTrue1 : (condition2) ? expressionTrue2 : expressionFalse;
```

For example:

```java
int time = 22;

String message = (time < 12) ? "Good morning."
               : (time < 18) ? "Good afternoon."
               : "Good evening.";
               
System.out.println(message);
```