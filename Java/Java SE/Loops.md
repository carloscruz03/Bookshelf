#Index 

Loops are repetitive structures that repeat a block of code or various statements various times depending on a condition. If the condition is true, the structure will repeat the statements, and if the condition is false, the structure will not repeat and the compiler will jump out the repetitive structure.

Loops have usages when a task needs to happen many times, or should happen depending on the response of the user ("yes or no"), or if there is an element that needs to be iterated in order to reed it's data. Elements like `arrays`, `arraylists`, `linkedlist` and basically all of the data structures. 

Even for databases it can be useful, for example in Java when using JDBC, in order to read the content of a database using a loop structure such as `while` allows us to iterate through the rows of the DB and see the data.
### Loop structures

1) **[[for]]**
2) **[[for each]]**
3) **[[while]]**
4) **[[do-while]]**
### Additional

The usage of `break` or continue is not unique for the `switch` statement. This keyword applies to the `for`, `for-each`, `while` and `do-while` structures by allowing an iteration to stop at some point chosen by the developer. For example:

```java
for (int i = 0; i < 10; i++) { 
	if (i == 5) { 
		break; // Here the iteration stops and kimps out of the iteration 
	} System.out.println(i); 
}

RESULT: 1, 2, 3, 4 ,5
```

Also the keyword `continue` can be used too for skipping elements. The keyword `continue` is useful to control the iteration flow, and make it skip a element, to then proceed to the iteration. For example:

```java
class Main {
    public static void main(String[] args) {
        int i = 0;
        
        while (i < 10) {
            i++;
        	if (i == 5) { 
        		continue; // Here the iteration stops and kimps out of the iteration 
        	} 
        	System.out.println(i);
        }
    }
}

RESULT: 1, 2, 3, 4, 6, 7, 8, 9
```

This two keywords not only apply to `for` structures, but to all of the looping structures.
### for-each

### while

### do while



