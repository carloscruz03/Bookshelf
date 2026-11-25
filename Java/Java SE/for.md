#Loops 

The ```for``` loop in Java is an structure used to execute a block of code repeatedly based on a condition. ==It is especially useful when the number of iterations is known in advance==, such as iterating over a range of values, arrays, or collections, when you know exactly how many times you want to loop through a block of code. 

A Java `for` looping is defined on three parameters:

1) An initialization statement (`int variable=0;`) that declares the index value
2) A Condition (`variable<10;`) that determines how many times the loop will repeat
3) And an update statement (`variable++;`) which defines how the loop will behave. If it will iterate in an order of two by two (2, 4, 6, 8...) or if it will decrease instead of increment (9, 8, 7, 6...).
Syntax:

```java
for(int variable=0;variable<10;variable++){
	System.out.println(variable);
}

RESULT: 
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

Just like a `while`, a `for` will never run if the condition is `false`. The code block inside will be skipped entirely and jump scape the structure. For example:

```java
for (int i = 10; i < 5; i++) {
  System.out.println("This will never be printed");
}
```

Why this is false? Because the loop starts with `i = 10`. The condition declares if `i < 5` (while i is less than five) it will iterate, which is already false, because ten so the loop body is skipped, and nothing is printed
### Usages

A `for` statement automates repetitive tasks by automatically stepping through a sequence of items or running a block of code a set number of times. ==It prevents code duplication, making the programs cleaner, easier to read, and less prone to manual typing error==. This statement is useful when: 

1) **Code Maintenance**: If you need to update an operation, you only change the code in one place rather than editing dozens of duplicate lines.
2) **Iterating Collections:** It lets you effortlessly apply an operation to every item in a dataset, such as a list of users or a string of text.
3) **Definite Repetition:** When you know exactly how many times you need to repeat a task, a `for` loop sets the start and stop points to control the execution automatically.
### Example of usage:

1. Modifying Array Elements In-Place

You must use a traditional loop when you need to change the data inside an array, as the enhanced loop does not allow modification of the original array references.

```java
// Example: Normalizing a raw data buffer by doubling each value
double[] dataBuffer = {1.2, 3.4, 5.6, 7.8};

for (int i = 0; i < dataBuffer.length; i++) {
    dataBuffer[i] = dataBuffer[i] * 2.0; 
}
```

2. Working with Multiple Arrays Simultaneously (Parallel Arrays)

When data is split across multiple lists or arrays at matching indexes, the index counter links them together. 

```java
// Example: Mapping user IDs to their respective socket connections
String[] userIds = {"usr_99", "usr_102", "usr_305"};
Socket[] connections = {socketA, socketB, socketC};

for (int i = 0; i < userIds.length; i++) {
    mapConnection(userIds[i], connections[i]);
}
```

### Nested for

**Nested for loops** places one for loop inside another for loop. The inner loop is repeated for each iteration of the outer loop.

When you nest loops, the **inner loop runs to completion for every single iteration of the outer loop**. Think of it like a clock: the outer loop is the hour hand, and the inner loop is the minute hand. The minute hand must complete a full circle (60 minutes) before the hour hand moves forward by one tick.

For example:

```java
public class NestedLoopDemo { 
	public static void main(String[] args) { // Outer loop runs 3 times 
		for (int i = 1; i <= 3; i++) { 
			System.out.println("Outer loop iteration: i = " + i); // Inner loop runs 2 times for EACH outer loop tick 
			for (int j = 1; j <= 2; j++) { 
				System.out.println(" Inner loop: j = " + j); 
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

```java
// A 2D grid containing 3 rows and 3 columns 
int[][] matrix = { {1, 2, 3}, {4, 5, 6}, {7, 8, 9} }; // matrix.length gives the number of rows (3)
 
for (int row = 0; row < matrix.length; row++) { // matrix[row].length gives the number of columns in that row (3) 
	for (int col = 0; col < matrix[row].length; col++) { 
		System.out.print(matrix[row][col] + "\t"); 
	} 
}

System.out.println(); // Break line after finishing a row }
```

Result:

```java
[1] [2] [3] [4] [5] [6] [7] [8] [9]
```

**CAUTION**: 

Nested loops can dramatically slow down programs if data scales up. A nested loop running over a collection of size N evaluates to an O(N²) time complexity, which can often be optimized using alternatives like a `Map` structure.

Try to limit nesting to two levels. Nesting loops three levels or deeper makes code difficult to read, maintain, and debug.

==The essential point is, that for every iteration the outer loop does, the inner loop will perform one.==

