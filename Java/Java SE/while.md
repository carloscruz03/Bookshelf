#Loops 

The `while` structure allows to execute a code block in a repetitive way mean**while** the stablished condition is true. The condition is evaluated **always** before beginning. When the condition has already been validated, it continues to the rest of the program escaping the `while` scope.

If the condition is **false** at the beginning, the code inside the loop will never run.

Syntax:

```java
int i = 0;

while (i < 5) {
  System.out.println(i);
  i++;
}
```

In this example a variable named `"i"` is initialized as 0 (to prevent predefined value errors). Then a `while` structure is created with the condition being: `i must be less than five`. 

**while** the variable is less than five the condition will repeat. 

In this case, the variable will increment. This will happen because the variable has added the `++` operator, which means the variable will increment by one. As the while repeats the condition, the variable will increment until it's less than five.
### Examples of usage

1) Reading Data From a File

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URL;

public class NetworkStream {
    public static void main(String[] args) throws Exception {
        URL url = new URL("https://example.com");
        BufferedReader in = new BufferedReader(new InputStreamReader(url.openStream()));
        
        String inputLine;
        
        // This idiom assigns the line and checks if it is null at the same time
        while ((inputLine = in.readLine()) != null) {
            System.out.println(inputLine);
        }
        
        in.close();
    }
}
```

When reading a file, you cannot predict how many lines it has. If the file is completely empty, the loop should never run. For example, if `data.txt` has 0 lines, `reader.hasNextLine()` returns `false` immediately, and the code safely skips the block. A `do-while` would force a reading attempt on an empty file, crashing your program.

2) Reading a Web Stream or Network Socket

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URL;

public class NetworkStream {
    public static void main(String[] args) throws Exception {
        URL url = new URL("https://example.com");
	    
	    BufferedReader in = new BufferedReader(new InputStreamReader(url.openStream()));
        
        String inputLine;
        
        // This idiom assigns the line and checks if it is null at the same time
        while ((inputLine = in.readLine()) != null) {
            System.out.println(inputLine);
        }
        
        in.close();
    }
}
```

When downloading data or listening to an active internet stream, data arrives in chunks. You must read data continuously until the stream signals that it has reached the end. Network streams can be instantly closed or disconnected. Checking if the line is `null` before processing ensures you do not trigger exceptions by parsing non-existent data.