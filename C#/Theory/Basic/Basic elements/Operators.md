#Basic 
#Feature

Operators are special symbols that indicate to the compiler what can we, and what we can't do with the variables. These operations can be:

- **Arithmetic** => when we want to do mathematical operations.
- **Relational** => when we want to compare or relate two or more values, for example when we want to know if something is equal or different (`!=`).
- **Conditional** => when we want to define conditions, specially used in if-else and while.
### Arithmetic

Arithmetic operators allow us to make basic mathematic operations such as addition, subtraction, multiplication, division, etc.

|**Operator**|**Name**|**Description**|**Example**|**Extra**|
|---|---|---|---|---|
|`+`|Addition|Adds together two values|`x + y`||
|`-`|Subtraction|Subtracts one value from another|`x - y`||
|`*`|Multiplication|Multiplies two values|`x * y`||
|`/`|Division|Divides one value by another|`x / y`|Integer division truncates toward zero.|
|`%`|Modulus|Returns the division remainder|`x % y`|Used to determine if a value is even or not (if remainder != 0, it is not even).|
|`++`|Increment|Increases the value of a variable by 1|`++x`||
|`--`|Decrement|Decreases the value of a variable by 1|`--x`||
#### % (Modulus operator)

One arithmetic operator very important to cover is **modulo**. A modulo returns a _remainder_, the value left over when we divide a number by another number. 

To simplify the explanation, what we are doing is just divide one quantity with another. The result this division returns is a decimal number, so we take the first number of the decimal value and multiply it with the denominator so we can have the integer value that "fits". But what happens, the value we add so we can go back to the original value it's considered the _remainder_.

For example:

```c#
int valor1 = 7;
int valor2 = 3;
int result;
int remainder;
int fitValue;

result = (valor1/valor2); 
// The normal result is 2.333333333, as it is a integer variable the decimal value cuts in 2.

//We take the result and multiply it with the 3 so we get the value that 'fits'
fitValue = result * valor2; //Result 6

//Now to get the remainder we just add the exact amount of numbers to have the original valor1, which is one
remainder = fitValue + 1; //Result 7
```

Modulo is useful because it lets us know if a number “fits” into a larger number, or if there will be a remainder. For example, how many eggs will be left over if we try to fit 56 eggs into crates that hold 12 each?

```c#
int eggs = 56;
int crateCapacity = 12;
int eggsLeftOver = eggs % crateCapacity; //Result is 8

/*8 is the remainder, this is the number that do not fit (12 * 4 = 48). With 8 remaining we can confirm this is correct because 48 + 8 = 56*/
```

It can also be used to check if a number is odd or even. If a number is even, taking its modulo with 2 will return a 0, and if it is odd it will return a 1:
##### Example 1
```c#
int myNum = 85939824;
Console.Write(myNum % 2); // Prints 0, so number is even
```
##### Example 2
```c#
// Number of students
int students = 18;
// Number of students in a group
int groupSize = 3;

// Does groupSize go evenly into students? //Yes because 18/3 = 6
Console.WriteLine(students % groupSize);
```

We can use these symbols to perform operations on numbers and create new values. For example:

```C#
int x = 10;
int y = 3;

Console.WriteLine(x + y); // 13
Console.WriteLine(x - y); // 7
Console.WriteLine(x * y); // 30
Console.WriteLine(x / y); // 3
Console.WriteLine(x % y); // 1

int z = 5;
++z;
Console.WriteLine(z); // 6

--z;
Console.WriteLine(z); // 5
```

>When using operators, it’s important to pay attention to data types. If we use two integers, it will return an integer every time. However, when two different numerical types are used with an arithmetic operator, the result will always be of the type that is more precise. So, if we use an int with a double, the result will be a double. For example:

```c#
Console.WriteLine(5 / 3);  // Prints 1 
Console.WriteLine(5 / 3.0);  // Prints 1.6667
```

The first operation that we log uses two `int`s. While 3 doesn’t go into 5 evenly, we are still left with an `int` as the result. Note that with integer division, any decimal portion of the result is truncated, not rounded.

In the second operation, we use an `int` and a `double`, so the final result is a `double`, as a `double` is more precise than an `int`.

C# follows a specific [order of operations](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/#operator-precedence) to determine which operator(s) should be assessed first when multiple operators are used in a single expression. In terms of arithmetic operators, the order is:

1. **Parentheses**: `()` — Operators within parentheses will be assessed before those outside parentheses. If one set of parentheses is nested within another, the nested group will be assessed before the outer group.
2. **Multiplicative**: `*`, `/`, `%` — `%` is the modulo operator, which we will cover later in this lesson.
3. **Additive**: `+`, `-`
### Assignment

Used to assign values to variables, often combining an operation with the assignment.

| **Operator** | **Example** | **Same As**  | **Description**                                                                           |
| ------------ | ----------- | ------------ | ----------------------------------------------------------------------------------------- |
| `=`          | `x = 5`     | `x = 5`      | When we want to store a value inside the variable.                                        |
| `+=`         | `x += 3`    | `x = x + 3`  | When we want to add a value with the original variable.                                   |
| `-=`         | `x -= 3`    | `x = x - 3`  | Subtracts the right value from the left variable and assigns the result.                  |
| `*=`         | `x *= 3`    | `x = x * 3`  | Multiplies the left variable by the right value and assigns the result.                   |
| =            | `x /= 3`    | `x = x / 3`  | Divides the left variable by the right value and assigns the result.                      |
| `%=`         | `x %= 3`    | `x = x % 3`  | Calculates the modulus of the left variable by the right value and assigns the result.    |
| `&=`         | `x &= 3`    | `x = x & 3`  | Performs a bitwise/logical AND operation and assigns the result.                          |
| \|=          | `x \|= 3`   | x = x \| 3`  | Performs a bitwise/logical OR operation and assigns the result.                           |
| `^=`         | `x ^= 3`    | `x = x ^ 3`  | Performs a bitwise/logical XOR operation and assigns the result.                          |
| `>>=`        | `x >>= 3`   | `x = x >> 3` | Performs a bitwise right shift and assigns the result.                                    |
| `<<=`        | `x <<= 3`   | `x = x << 3` | Performs a bitwise left shift and assigns the result.                                     |
| `??=`        | `x ??= 3`   | `x = x ?? 3` | Assigns the right value to the left variable only if the left variable is currently null. |
Often, we need to update a variable in our program. We can do so by modifying that variable using an arithmetic expression, then re-saving it to the same variable name:

```c#
int apple = 0;apple = apple + 1;Console.Write(apple); // Prints 1Copy to Clipboard
```

C# has a shorthand syntax for adding `1` to an existing variable, `++`, called the **increment operator**. We can also do the same with the subtraction symbol `--`, called the **decrement operator**.

```c#
// A shorter way to do the same thing int apple = 0;apple++;Console.Write(apple); // Prints 1Copy to Clipboard
```

If we want to increment by a value besides 1, say 3, we can do the following:

```c#
int apple = 0;apple += 3; // The same as apple = apple + 3Console.Write(apple); // Prints 3Copy to Clipboard
```

If we wanted to decrement by 3, we would use `-= 3` instead. This syntax can also be used with the multiplication and division [operators](https://www.codecademy.com/resources/docs/c-sharp/operators). 

`*= 3` will multiply the variable’s value by 3 and reassign the result to the variable. `/= 3` will do the same with division. Collectively, `+=`, `-=`, `*=`, and `/=` are known as **compound assignment operators**.

For example:

```C#
int savings = 100; 
savings += 50; // equal to: savings = savings + 50;. This adds 50 to savings
Console.WriteLine("Total savings: " + savings); // Total savings 150
```

### Comparison

Used to compare two values, always returning a boolean (`true` or `false`).

|**Operator**|**Name**|**Example**|**Description**|
|---|---|---|---|
|`==`|Equal to|`x == y`|Returns true if the values on both sides are identical.|
|`!=`|Not equal|`x != y`|Returns true if the values on both sides are different.|
|`>`|Greater than|`x > y`|Returns true if the left operand is strictly larger than the right.|
|`<`|Less than|`x < y`|Returns true if the left operand is strictly smaller than the right.|
|`>=`|Greater than or equal to|`x >= y`|Returns true if the left operand is larger than or identical to the right.|
|`<=`|Less than or equal to|`x <= y`|Returns true if the left operand is smaller than or identical to the right.|

For example:

```C#
int age = 18;

Console.WriteLine(age >= 18); // true, old enough to vote
Console.WriteLine(age < 18);  // false
```

### Logical

Used to evaluate boolean expressions. "OR" doesn't mean that the operator belongs to an specific class, either "and". It just represents the kind of operator.

| **Operator** | **Name**        | **Description**                                                                                                  | **Example**          |
| ------------ | --------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------- |
| `&&`         | Conditional AND | Returns true if both operands are true. It short-circuits (stops evaluating if the first operand is false).      | `x < 5 && x < 10`    |
| \|           | Conditional OR  | Returns true if at least one operand is true. It short-circuits (stops evaluating if the first operand is true). | x < 5 \| x < 4       |
| `!`          | Logical NOT     | Reverses the boolean value of its operand. If true, it becomes false.                                            | `!(x < 5 && x < 10)` |
| `&`          | Logical AND     | Returns true if both operands are true. It always evaluates both operands, without short-circuiting.             | `x < 5 & x < 10`     |
| \|           | Logical OR      | Returns true if at least one operand is true. It always evaluates both operands, without short-circuiting.       | x < 5 \| x < 4       |
| `^`          | Logical XOR     | Returns true if exactly one operand is true, and the other is false.                                             | `x < 5 ^ x < 10`     |

For example:

```C#
bool isLoggedIn = true;
bool isAdmin = false;

Console.WriteLine("Regular user: " + (isLoggedIn && !isAdmin)); 
//Regular user: true  
Console.WriteLine("Has access: " + (isLoggedIn || isAdmin));
//Has access: true  
Console.WriteLine("Not logged in: " + (!isLoggedIn));
//Not logged in: false
```

### Null-Related

Specific to C# to safely handle null values.

|**Operator**|**Name**|**Description**|**Example**|
|---|---|---|---|
|`?.`|Null-conditional|Evaluates the member access only if the operand is not null; otherwise, returns null safely.|`user?.Name`|
|`?[]`|Null-conditional index|Accesses the array/collection index only if the operand is not null.|`array?[0]`|
|`??`|Null-coalescing|Returns the left-hand operand if it is not null; otherwise, evaluates and returns the right-hand operand.|`name ?? "Unknown"`|

For example:

```C#
string name = null;
Console.WriteLine(name ?? "Default Name"); // Default Name

string[] items = null;
Console.WriteLine(items?[0]); // Returns null instead of throwing an exception
```

### Type, Lambda, and Miscellaneous

|**Operator**|**Name**|**Description**|**Example**|
|---|---|---|---|
|`is`|Type testing|Checks if an object is compatible with a given type. Returns a boolean.|`obj is string`|
|`as`|Type casting|Attempts to cast an object to a specific type. Returns null if the cast fails.|`obj as string`|
|`typeof`|Type retrieval|Obtains the System.Type instance for a specified type at compile time.|`typeof(int)`|
|`?:`|Ternary conditional|Evaluates a condition. If true, returns the first expression; if false, returns the second.|`(x > y) ? x : y`|
|`=>`|Lambda declaration|Separates input parameters from the executable body in a lambda expression.|`x => x * x`|
|`..`|Range|Specifies a range of indices, defining a start and an end for slicing collections.|`array[1..3]`|
|`^`|Index from end|Indicates that the index value is measured from the end of a collection.|`array[^1]`|

For example:

```C#
int[] numbers = { 1, 2, 3, 4, 5 };
Console.WriteLine(numbers[^1]); // 5 (last element)

int time = 20;
string result = (time < 18) ? "Good day." : "Good evening.";
Console.WriteLine(result); // Good evening.
```

### Order of Operations

When a calculation contains more than one operator, C# follows order of operations rules to decide which part to calculate first.

- `()` - Parentheses
    
- `*`, `/`, `%` - Multiplication, Division, Modulus
    
- `+`, `-` - Addition, Subtraction
    
- `<`, `>`, `<=`, `>=` - Comparison
    
- `==`, `!=` - Equality
- `&&` - Logical AND
- `||` - Logical OR
- `=`, `+=`, `-=`, etc. - Assignment

Tip: Always use parentheses `( )` if you want to make sure the calculation is done in the order you expect. It also makes your code easier to read. When two operators of the same group are used together without parentheses, the operators are assessed from left to right.
