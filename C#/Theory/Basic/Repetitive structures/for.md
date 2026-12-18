#Loops

The `for` loop in C# is an structure used to execute a block of code repeatedly based on a condition. ==It is especially useful when the number of iterations is known== such as iterating over a range of values, arrays, or collections, when you know exactly how many times you want to loop through a block of code.

A C# `for` loop is defined on three parameters:

1. An initialization statement (`int variable=0;`) that declares the index value. It defines where the loop begins.
    
2. A Condition (`variable<10;`) that determines how many times the loop will repeat. The loop will run until this condition evaluates to `false`.
    
3. And an update statement (`variable++;`) which defines how many times the loop will iterate and how it'll behave. If it will iterate in an order of two by two (2, 4, 6, 8...) or if it will decrease instead of increment (9, 8, 7, 6...)

Representation:
```c#
for (initializer; conditional expression; iteration expression)  
{  
  statement;  
}
```

Example:
```c#
for(int variable=0;variable<10;variable++){
	Console.WriteLine(variable);
}
```

```
Result:
1
2
3
4
5
6
7
8
9
```

If we want our code to execute a specific number of times we use a `for` loop to do that. This is the basic example for a `for` loop in C#. Just like a `while`, a `for` will never run if the condition is `false`. The code block inside will be skipped entirely and it will jump out to scape the `for` scope.

For example:

```c#
for (int i = 10; i < 5; i++) {
  Console.WriteLine("This will never be printed");
}
```

This example is wrong, the condition is false. Why this is false? Because the loop starts with `i = 10` and the condition declares that if `i < 5` it will iterate, which is already false, because ten so the loop body is skipped, and nothing is printed.

In a for structure, before the loop begins the initializer executes, it creates the iterator variable `i` and sets it to `10`. Then, the computer begins executing the loop, processing statements and expressions in the following order:

1. the conditional expression, `i < 5`
2. the body of the loop, `Console.WriteLine("This will never be printed");` 
3. the iteration expression (`i++`)

The loop will continue to execute as long as the conditional expression evaluates to `true` (`i<5`).

A `for` statement automates repetitive tasks by automatically stepping through a sequence of items or running a block of code a set number of times. ==It prevents code duplication, making the programs cleaner, easier to read, and less prone to manual typing error==. This statement is useful when:

1. **Code Maintenance**: If you need to update an operation, you only change the code in one place rather than editing dozens of duplicate lines.
2. **Iterating Collections:** It lets you effortlessly apply an operation to every item in a dataset, such as a list of users or a string of text.
3. **Definite Repetition:** When you know exactly how many times you need to repeat a task, a `for` loop sets the start and stop points to control the execution automatically.

You could use a for for modifying an array elements in-place

You must use a traditional loop when you need to change the data inside an array, as the enhanced loop does not allow modification of the original array references.

```c#
// Example: Normalizing a raw data buffer by doubling each value
double[] dataBuffer = {1.2, 3.4, 5.6, 7.8};

for (int i = 0; i < dataBuffer.Length; i++) {
    dataBuffer[i] = dataBuffer[i] * 2.0; //doubling each value
}
```

Or when working with multiple arrays, like when data is split across multiple lists or arrays at matching indexes, the index counter links them together:

```c#
// Example: Mapping user IDs to their respective socket connections
string[] userIds = {"usr_99", "usr_102", "usr_305"};
Socket[] connections = {socketA, socketB, socketC};

for (int i = 0; i < userIds.Length; i++) {
    MapConnection(userIds[i], connections[i]);
}
```

#### Nested for

**Nested for loops** places one for loop inside another for loop. The inner loop is repeated for each iteration of the outer loop.

When you nest loops, the **inner loop runs to completion for every single iteration of the outer loop**. Think of it like a clock: the outer loop is the hour hand, and the inner loop is the minute hand. The minute hand must complete a full circle (60 minutes) before the hour hand moves forward by one tick.

For example:

```c#
public class NestedLoopDemo { 
	public static void Main(string[] args) { 
	
	   // Outer loop runs 3 times 
		for (int i = 1; i <= 3; i++) { 
			Console.WriteLine("Outer loop iteration: i = " + i); 
			// Inner loop runs 2 times for EACH outer loop tick 
			for (int j = 1; j <= 2; j++) { 
				Console.WriteLine(" Inner loop: j = " + j); 
			} 
		} 
		
	} 
}
```

Result:

```
Outer loop iteration: i = 1 
Inner loop: j = 1 
Inner loop: j = 2 

Outer loop iteration: i = 2 
Inner loop: j = 1 
Inner loop: j = 2 

Outer loop iteration: i = 3 
Inner loop: j = 1 
Inner loop: j = 2
```

What happened here: The first `for` stablishes a iteration to the variable `i` from 1 to 3. The second `for` stablishes a iteration for the variable `j` from 1 to 2. What happens is that from each iteration, the second iteration will iterate one time.

Nested `for` can be used for reading or writing data in rows and columns like a spreadsheet, Checking every item in one list against every item in a second list to find matches or pairs, printing text patterns like squares, rectangles, or triangles using symbols like stars (`*`).

For example, reading a 3x3 matrix:

```c#
// A 2D grid containing 3 rows and 3 columns (using C# jagged arrays)
int[][] matrix = { new[] {1, 2, 3}, new[] {4, 5, 6}, new[] {7, 8, 9} }; 

// matrix.Length gives the number of rows (3)
for (int row = 0; row < matrix.Length; row++) { 
	// matrix[row].Length gives the number of columns in that row (3) 
	for (int col = 0; col < matrix[row].Length; col++) { 
		Console.Write(matrix[row][col] + "\t"); 
	} 
	Console.WriteLine(); // Break line after finishing a row 
}
```

Result:

```
[1] [2] [3] 
[4] [5] [6] 
[7] [8] [9]
```

>Nested loops can dramatically slow down programs if data scales up. A nested loop running over a collection of size N evaluates to an O(N²) time complexity, which can often be optimized using alternatives like a `Dictionary` structure.
>
>Try to limit nesting to two levels. Nesting loops three levels or deeper makes code difficult to read, maintain, and debug.

The essential point is, that for every iteration the outer loop does, the inner loop will perform one.

>**Summary**: `for` loops are best if you want something to run a specific number of times, rather than given a certain condition.