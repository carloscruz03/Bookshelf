#Basic
# Output

To print data in the terminal in C#, you use the `Console` class:

```c#
Console.WriteLine("Hello World");
```

The `Console` class is a static class found in the `System` namespace. It provides access to standard input, standard output, and standard error streams for console applications. 

Calling `Console.WriteLine()` sends text to the standard output stream (the terminal or console window) and automatically appends a newline character at the end. To print text without moving to a new line, use `Console.Write()`.

# Input

In C#, user input is handled directly through the `Console` class using `Console.ReadLine()`. It reads a full line of characters from the standard input stream (keyboard or terminal). 

`Console.ReadLine()` always returns a `string?` (nullable string). To store input as a different data type, you must convert the string using parsing methods like `int.Parse()` or `Convert.ToInt32()`.

```c#
string name;

Console.WriteLine("Enter your name");
name = (Console.ReadLine() ?? "");

Console.WriteLine($"Your name is {name}"); //to concatenate need to add the $ operator before the string and the {} with the variable inside
```

>If you write `Console.Read()` instead of `Console.ReadLine()` because you think it will read the input in the same line, then you're wrong because this makes the method to expect an `int` type input by default.
### C# Input methods

You can not only use `Console` to read data inputs. You can also use various methods to read different types of data types instead of string only (just like `Scanner` object with Java):

| **Java Scanner Method** | **C# Equivalent**                           | **Description**                       |
| ----------------------- | ------------------------------------------- | ------------------------------------- |
| `.nextLine()`           | `Console.ReadLine()`                        | Reads a complete line of text.        |
| `.next()`               | `Console.ReadLine()?.Split()[0]`            | Reads a single word up to whitespace. |
| `.nextInt()`            | `int.Parse(Console.ReadLine() ?? "0")`      | Converts input to an `int`.           |
| `.nextDouble()`         | `double.Parse(Console.ReadLine() ?? "0")`   | Converts input to a `double`.         |
| `.nextLong()`           | `long.Parse(Console.ReadLine() ?? "0")`     | Converts input to a `long`.           |
| `.nextFloat()`          | `float.Parse(Console.ReadLine() ?? "0")`    | Converts input to a `float`.          |
| `.nextShort()`          | `short.Parse(Console.ReadLine() ?? "0")`    | Converts input to a `short`.          |
| `.nextByte()`           | `byte.Parse(Console.ReadLine() ?? "0")`     | Converts input to a `byte`.           |
| `.nextBoolean()`        | `bool.Parse(Console.ReadLine() ?? "false")` | Converts input to a `bool`.           |

>**Modern C# Safe Parsing:** 
>
>To avoid runtime exceptions when users enter invalid data (like typing letters into a number prompt), modern C# uses `TryParse`:

```c#
if (int.TryParse(Console.ReadLine(), out int age)) {
	Console.WriteLine($"Your age is {age}");
}
```
# Color output

C# offers two ways to change terminal colors: built-in `Console` properties (traditional) and ANSI escape sequences (modern).

#### 1. Traditional C# Console Properties

C# provides built-in color methods inside the Console class. This can be declared by: `Console.ForegroundColor` (Gets or sets the text color for output operations.) and has methods like `Console.BackgroundColor` (Gets or sets the background color behind the printed text characters.), and `Console.ResetColor()` (Restores both `ForegroundColor` and `BackgroundColor` back to the terminal's default color settings).

The color properties can be accessed using the `ConsoleColor` enum which holds all of the colors:

- `ConsoleColor.Black`
    
- `ConsoleColor.DarkBlue`
    
- `ConsoleColor.DarkGreen`
    
- `ConsoleColor.DarkCyan`
    
- `ConsoleColor.DarkRed`
    
- `ConsoleColor.DarkMagenta`
    
- `ConsoleColor.DarkYellow`
    
- `ConsoleColor.Gray`
    
- `ConsoleColor.DarkGray`
    
- `ConsoleColor.Blue`
    
- `ConsoleColor.Green`
    
- `ConsoleColor.Cyan`
    
- `ConsoleColor.Red`
    
- `ConsoleColor.Magenta`
    
- `ConsoleColor.Yellow`
    
- `ConsoleColor.White`

Examples: 
#### 1. Basic Text and Background Styling

```c#
// Change text color to Red
Console.ForegroundColor = ConsoleColor.Red;
Console.WriteLine("This is red text.");

// Change background to Yellow and text to Black
Console.BackgroundColor = ConsoleColor.Yellow;
Console.ForegroundColor = ConsoleColor.Black;
Console.WriteLine("This text has a yellow background.");

// Always reset colors back to default when finished
Console.ResetColor();
Console.WriteLine("Back to default terminal colors.");
```

#### 2. Changing the Entire Console Background Color

Setting `Console.BackgroundColor` only applies to characters printed _after_ the property is set. To color the entire terminal window background, set `BackgroundColor` and then call `Console.Clear()`:

```c#
// Set whole console screen background to Blue
Console.BackgroundColor = ConsoleColor.Blue;
Console.ForegroundColor = ConsoleColor.White;

Console.Clear(); // Flushes and repaints the entire screen buffer with the new background color

Console.WriteLine("The entire terminal background is now blue!");

Console.ResetColor();
```
### 2. Modern ANSI Escape Sequences

Modern Windows Terminal and cross-platform consoles support ANSI escape codes in C# just as in Java:

```c#
string RESET = "\u001B[0m";  
string YELLOW = "\u001B[33m";
string BLUE = "\u001B[34m";

Console.WriteLine($"{BLUE}Enter your name{RESET}");
Console.WriteLine($"{YELLOW}Your name is {RESET}");
```

### Colors available

| **Color Name** | **ConsoleColor Enum**      | **ANSI Code** | **Background Code** |
| -------------- | -------------------------- | ------------- | ------------------- |
| BLACK          | `ConsoleColor.Black`       | `\u001B[30m`  | `\u001B[40m`        |
| RED            | `ConsoleColor.Red`         | `\u001B[31m`  | `\u001B[41m`        |
| GREEN          | `ConsoleColor.Green`       | `\u001B[32m`  | `\u001B[42m`        |
| YELLOW         | `ConsoleColor.Yellow`      | `\u001B[33m`  | `\u001B[43m`        |
| BLUE           | `ConsoleColor.Blue`        | `\u001B[34m`  | `\u001B[44m`        |
| PURPLE         | `ConsoleColor.DarkMagenta` | `\u001B[35m`  | `\u001B[45m`        |
| CYAN           | `ConsoleColor.Cyan`        | `\u001B[36m`  | `\u001B[46m`        |
| WHITE          | `ConsoleColor.White`       | `\u001B[37m`  | `\u001B[47m`        |

# Notes (Updates)

- **String Comparison (`==` vs `.Equals()`):** Unlike Java, the `==` operator in C# is overloaded for strings to compare **character content/values**, not memory references. You can safely compare strings using `==`:

```c#
string input = Console.ReadLine() ?? "";

if (input == "admin") { // Valid in C#
    Console.WriteLine("Access granted");
}
```
    
- **Buffer Management:** C# does not require buffer flushing between different data type inputs. `Console.ReadLine()` always reads the full line, avoiding the issue where numbers leave trailing newline characters in memory.
    
- **Stream Closing:** The `Console` input stream is managed globally by the .NET runtime. You do not need to call `.Close()` or dispose of any scanner objects