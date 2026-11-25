### Output

To print data in the terminal the user only needs to enter:

```java
System.out.println("Hello World");
```

The `System` class is a Java class found in the `java.lang` package. It provides access to system resources like standard input, standard output, and environment variables. It calls out, an static field inside the `System` class that represents the "standard output stream" (which defaults terminal or console). It is an instance of the `java.io.PrintStream` class. Finally it class **`println`**. This is a method of the `PrintStream` class. It stands for "print line." It prints the text inside the parentheses to the console and then automatically moves the cursor to a new line. 
### Input

Using the `Scanner` class lets the program to get user input, and it is found in the `java.util` package. It allows to store data in a variable using an instance of the Scanner class. 

**WARNING**: by default scanner class takes String data. To use any other data type value it's useful to convert the input using wrapper classes methods.

Example of usage of the `Scanner` class:

```java
Scanner sc = new Scanner(System.in); //System.in is an object that represents standard input. It is typically connected to the **keyboard** or **terminal window**, allowing a program to read the raw data typed by a user.

String name;

System.out.println("Enter your name");
name = sc.nextLine();

System.out.println("Your name is "+ name);
```

Depending on the type of data the user is entering, the ```.next``` method won't be the same:

- `.next()`: Reads a single word up until the first whitespace.
- `.nextLine()`: Reads a complete line of text, including spaces, until the user presses Enter.
- `.nextInt()`: Reads a whole number (Integer).
- `.nextDouble()`: Reads a decimal or floating-point number.
- `.nextLong()`: Reads a larger range of whole numbers.
- `.nextFloat()`: Reads a standard floating-point decimal.
- `.nextShort()`: Reads a small integer.
- `.nextByte()`: Reads a raw byte of data. 
- `.nextBoolean()`: Reads either `true` or `false`. 
### Color output

The background color and text color of the output screen is black or white by default. If we want to Highlight some text on the output screen then we can use the ANSI color codes and highlight the particular text.

Syntax:

```java
String RESET = "\u001B[0m";  
String YELLOW = "\u001B[33m";
String BLUE = "\u001B[34m";

System.out.println(BLUE+"Enter your name"+RESET);
System.out.println(YELLOW+"Your name is "+RESET);
```

#### How does it works?

ANSII color codes.

**Colors Table**

| ****Color Name**** | ****Color code**** | ****Background Color**** | ****Background Color code**** |
| ------------------ | ------------------ | ------------------------ | ----------------------------- |
| BLACK              | \u001B[30m         | BLACK_BACKGROUND         | \u001B[40m                    |
| RED                | \u001B[31m         | RED_BACKGROUND           | \u001B[41m                    |
| GREEN              | \u001B[32m         | GREEN_BACKGROUND         | \u001B[42m                    |
| YELLOW             | \u001B[33m         | YELLOW_BACKGROUND        | \u001B[43m                    |
| BLUE               | \u001B[34m         | BLUE_BACKGROUND          | \u001B[44m                    |
| PURPLE             | \u001B[35m         | PURPLE_BACKGROUND        | \u001B[45m                    |
| CYAN               | \u001B[36m         | CYAN_BACKGROUND          | \u001B[46m                    |
| WHITE              | \u001B[37m         | WHITE_BACKGROUND         | \u001B[47m                    |
### Notes (Updates):

In Java, using `==` compares object references (memory locations) rather than character content. Because `Scanner` creates a new `String` object in memory, comparing it with a string literal using `==` will always evaluate to `false`.
To compare string content, you must use the `equals()` or `equalsIgnoreCase()` method provided by the `String` class.

The Scanner class needs to be cleaned when using the same object to store different data type entries. The Scanner can be cleaned entering the line: scanner.nextLine();. This cleans the buffer (the memory that stores the entries of the user to the Scanner object) making the object reusable.

The Scanner objects need to be closed at the end of the code. By closing the object there aren't any buffer leaks.

