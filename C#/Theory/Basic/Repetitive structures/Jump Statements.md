<h3>Jump Statements</h3>
There are a few keywords we can use to add further control flow to our loops. These keywords are often used to limit loops and prevent them from creating infinite loops or define a point where the loop stops if a condition is fullfield.

<hr>
<h3>Keywords</h3>
<h4>break</h4>
It ignores the statements until the condition occurs and then <strong>it jumps out of the loop</strong> to execute the rest of the instructions.

Example 1:

```c#
int counter = 0;

while (counter < 10){  
	if (counter == 5){
		break;   
	}   
	counter++;
	Console.WriteLine(counter);
	Console.WriteLine("Inside the loop");
}

Console.WriLine("Out of the loop");
```

```
RESULT

1
Inside the loop
2
Inside the loop
3
Inside the loop
4
Inside the loop
5
Inside the loop
Out of the loop
```

In this example it printed `Out of the loop` because it jumped out of the while so the instructions in the code are executed now.
<h4>continue</h4>
It ignores the statements until the condition occurs and then <strong> it continues with the next iteration in the loop</strong>. When the keyword is present, it will go back to the iteration expression (counter < 10).

Example 1:

```c#
int counter = 0;

while (counter < 10){  
	if (counter == 5){
		continue;   
	}   
	counter++;
	Console.WriteLine(counter);
	Console.WriteLine("Inside the loop");
}

Console.WriLine("Out of the loop");
```

```
RESULT 

1
Inside the loop
2
Inside the loop
3
Inside the loop
4
Inside the loop
5
Inside the loop
```

In this case it didn't print `Out of the loop` because it didn't jumped out of the loop.

Example 2:

```c#
for (int i = 0; i <= 10; i++){  
	if (i < 9)  {      
		continue;
	}
	Console.WriteLine(i);
}
```

The program starts at 0, and goes into the `if`, here it contains the `continue`, so when the i is equal to 9 it will execute the statements in the `while`. When the `for` increments `i` to `9` the `if` condition will be fullfield, leaving it to not enter the `if` again, return to the initial condition, and the execute everything inside the `for`:

```
RESULT 

9
10
```
