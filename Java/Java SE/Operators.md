Operators are special symbols that indicate to the compiler what can we, and what we can't do with the variables. These operations can be:

**Arithmetic** => when we want to do mathematical operations
**Relational** => when we want to compare or relate two or more values, for example when we want to know if something is equal or different (`!=`).
**Conditional** => when we want to define conditions, specially used in `if-else` and `while`.
## Arithmetic

Arithmetic operators allows us to make basic mathematic operations such as addition, subtraction, multiplication, division, etc.

| Operator | Name           | Description                            | Example | Extra                                                                                                  |
| -------- | -------------- | -------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------ |
| +        | Addition       | Adds together two values               | x + y   |                                                                                                        |
| -        | Subtraction    | Subtracts one value from another       | x - y   |                                                                                                        |
| *        | Multiplication | Multiplies two values                  | x * y   |                                                                                                        |
| /        | Division       | Divides one value by another           | x / y   | Division is the first operation that the compiler handles.                                             |
| %        | Modulus        | Returns the division remainder         | x % y   | Used to determine if a valor is even or not, because if the remainder is different than 0 is not even. |
| ++       | Increment      | Increases the value of a variable by 1 | ++x     |                                                                                                        |
| --       | Decrement      | Decreases the value of a variable by 1 | --x     |                                                                                                        |
For example:

```java
int x = 10;
int y = 3;

System.out.println(x + y); // 13
System.out.println(x - y); // 7
System.out.println(x * y); // 30
System.out.println(x / y); // 3
System.out.println(x % y); // 1

int z = 5;
++z;
System.out.println(z); // 6

--z;
System.out.println(z); // 5
```

### Assignment

| Operator | Example | Same As    | Description                                             |
| -------- | ------- | ---------- | ------------------------------------------------------- |
| =        | x = 5   | x = 5      | When we want to store a value inside the variable.      |
| +=       | x += 3  | x = x + 3  | When we want to add a value with the original variable. |
| -=       | x -= 3  | x = x - 3  |                                                         |
| *=       | x *= 3  | x = x * 3  |                                                         |
| /=       | x /= 3  | x = x / 3  |                                                         |
| %=       | x %= 3  | x = x % 3  |                                                         |
| &=       | x &= 3  | x = x & 3  |                                                         |
| \|=      | x \|= 3 | x = x \| 3 |                                                         |
| ^=       | x ^= 3  | x = x ^ 3  |                                                         |
| >>=      | x >>= 3 | x = x >> 3 |                                                         |
| <<=      | x <<= 3 | x = x << 3 |                                                         |
For example:

```java
int savings = 100; 
savings += 50; // equal to: savings = savings + 50;. This adds 50 to savings
System.out.println("Total savings: " + savings); // Total savings 150
```

### Comparison

| Operator | Name                     | Example | Description |
| -------- | ------------------------ | ------- | ----------- |
| ==       | Equal to                 | x == y  |             |
| !=       | Not equal                | x != y  |             |
| >        | Greater than             | x > y   |             |
| <        | Less than                | x < y   |             |
| >=       | Greater than or equal to | x >= y  |             |
| <=       | Less than or equal to    | x <= y  |             |
For example:

```java
int age = 18;

System.out.println(age >= 18); // true, old enough to vote
System.out.println(age < 18);  // false
```

### Logical

"OR" doesn't mean that the operator belongs to an specific class, either "and". It just represents the kind of operator.

| Operator | Name        | Description                                                                                                  | Example            | Description |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------ | ------------------ | ----------- |
| &&       | Logical and | Returns true if both statements are true                                                                     | x < 5 &&  x < 10   |             |
| \|\|     | Logical or  | It evaluates the first value, if it's true it immediately stops and **does not evaluate the right operand**. | x < 5 \|\| x < 4   |             |
| \|       | Logical or  | It **always evaluates both operands**, even if the first operand is `true`.                                  | x < 5 \| x < 4     |             |
| !        | Logical not | Reverse the result, returns false if the result is true                                                      | !(x < 5 && x < 10) |             |
For example:

```java
boolean isLoggedIn = true;
boolean isAdmin = false;

System.out.println("Regular user: " + (isLoggedIn && !isAdmin)); 
//Is regular user: true  
System.out.println("Has access: " + (isLoggedIn || isAdmin));
//Has access: true  
System.out.println("Not logged in: " + (!isLoggedIn));
//Not logged in: false
```

## Order of Operations

When a calculation contains more than one operator, Java follows **order of operations** rules to decide which part to calculate first. 

- `()` - Parentheses
- `*`, `/`, `%` - Multiplication, Division, Modulus
- `+`, `-` - Addition, Subtraction
- `>`, `<`, `>=`, `<=` - Comparison
- `==`, `!=` - Equality
- `&&` - Logical AND
- `||` - Logical OR
- `=` - Assignment

**Tip: Always use parentheses `( )` if you want to make sure the calculation is done in the order you expect. It also makes your code easier to read.**

