#Basic 

Computer programs are translated and turned into **binary**, the language that computers understand. Binary is based on: `true` and `false`, yes and no, ones and zeroes, on and off. Is this program running or not? Is this number equal to that number?.

**Boolean logic** is based on evaluating `true` or `false` values. Computers use binary logic by turning on and off electric circuits, where “on” equals `true` and “off” equals `false`. The relationship between electricity and logic is the basis for how we store information with circuits.

In C#, we can represent **Boolean values** using the `bool` data type. Unlike numbers or strings,  Booleans can only have one of two values: `true` and `false`. 

To define a variable as a Boolean, we define the data type as `bool`. Then we write the variable name and set it equal to the value, either `true` or `false`:

```c#
bool variableName = true;
```

The variable is named `variableName`, it’s of type `bool`, and its value is `true`. While we use the words `true` and `false` to represent Boolean values, it’s important to remember that they are different from the strings `"true"` and `"false"`. Those are just string words named `true` and `false`. But without the quotes `" "` those become real `bool` values.

#### Equality Operators

In programming, we often need to **check whether two values are equal to each other**. Have we reached the correct temperature? Is the distance to the target 0? To write statements that check these conditions, we use **equality operators**. Equality operators allow us to create **Boolean expressions** that evaluate whether 2 values are equal or not equal to each other. **Boolean expressions evaluate to a Boolean value**. The equality operators include: **Equality operator** (`==`) which evaluates to `true` if the value before `==` is equal to the value after the operator. And **Inequality operator** (`!=`), which evaluates to `true` if the 2 values are not equal.

In addition to numbers, the `==` and `!=` operators can be used on variables, strings, and boolean values:

```c#
bool answer = (true == false);

Console.WriteLine(answer); // prints False
```

The equality operators will be found in almost any real application.

#### Comparison Operators

When writing a program, we often need to compare two values relative to each other. Like equality operators, **comparison operators** allow us to create Boolean expressions, but instead of looking for equality between the values, we compare the 2 values and return the state relationship between them. Comparison operators include:

- **Less than** `<`: evaluates to `true` if the first value is less than the second value
- **Greater than** `>`: evaluates to `true` if the first value is greater than the value to the right
- **Less than or equal to** `<=`: evaluates to `true` if the first value is less than or equal to the second value
- **Greater than or equal to** `>=`: evaluates to `true` if the first value is greater than or equal to the second value

Here’s an example of using comparison operators:

```c#
bool isLess = 3 < 75; 

Console.WriteLine(isLess); // prints True

int value = 10;
bool isGreater = value > 20;

Console.WriteLine(isGreater); // prints False
```

We will often use comparison operators when we use `if` or looping statements, both of which are covered later in the course.

#### Logical Operators

We can also use operators that take 1 or 2 Boolean values as inputs and output a single Boolean value. Logical operators, also known as Boolean operators, can be used to create Boolean expressions. Logical operators include:

- **AND** `&&`: The expression will evaluate to `true` _only_ if both expressions evaluate to `true`. Otherwise, it will evaluate to `false`
- **OR** `||`: The expression will evaluate to `true` if _at least one_ of the expressions evaluates to `true`. Otherwise, it will evaluate to `false`
- **NOT** `!`: Evaluates to the opposite of the expression it is applied to. A `true` expression will evaluate to `false`, and a `false` expression will evaluate to `true`

Let’s look at some examples:

```c#
// (true AND true) evaluates to true
bool andExample = ((4 > 1) && (2 < 7));// (true OR false) evaluates to true 
bool orExample = ((8 > 6) || (3 > 6)); // NOT (true) evaluates to false
bool notExample = !(1 < 3);
```

We can also evaluate many expressions by connecting them with logical operators:

```c#
bool answer = (9 < 3) || (100 < 45); // evaluates to false
bool another = ((3439 > 40) && (1 < 3)) || answer; // evaluates to true
```

Keep in mind that long chains of operations can be hard to read, parts of the evaluation can be stored as variables instead.

#### Truth Table
![[Pasted image 20261013085410.png]]

Review this truth table to see how each operator evaluates different values or combinations of values. Let’s start with:

```c#
bool answer = true && false; // evaluates to False
```

In this case, we’re saying that `answer` is equal to the evaluation of `true` AND `false`. According to the truth table, `answer` will return False.

But more often, Boolean expressions are extremely complex. Rather than determining if one relationship is true or false, we can evaluate several expressions by connecting them with logical operators and then determining the validity of the overall expression.

```c#
bool answer = (9 < 3) || (100 < 45); // evaluates to False
bool another = ((3439 > 40) && (1 < 3)) || answer; // evaluates to True
```

We can use logical values to start chaining logical statements. Let’s start by finding the value of `answer`. First, the computer will evaluate each comparison statement:

- `bool answer = (9 < 3) || (100 < 45)`

Both of these statements evaluate to false:

- `bool answer = false || false`

Since both statements evaluate to false and we’re using an OR operator, the overall expression will return false:

- `bool answer = false`

Now we can start evaluating the value of `another`. Again, we’ll start by evaluating the comparison statements:

- `bool another = ((3439 > 40) && (1 < 3)) || answer`

Both statements evaluate to true:

- `bool another = (true && true) || answer`

Since both statements evaluate to true and we’re using an AND operator, the overall expression returns true:

- `bool another = true || answer`

Since we already know that `answer` is false and we’re evaluating it with a true value using an OR operator `another`, it will return true:

- `bool another = true`.

#### In summary

Use the **equality operators** `==` and `!=` to check whether values are the same or not. Use the **comparison operators** `<`, `<=`, `>`, `>=` to compare values relative to each other. Use **logical operators** `||`, `&&`, and `!`, to combine or change Boolean values and expressions