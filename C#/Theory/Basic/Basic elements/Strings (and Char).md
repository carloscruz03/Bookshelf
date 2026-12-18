#Basic 

You might wonder: "Why does a data type needs so much explanation that it needs a separate file?". And that's a good question, because strings do need a clever explanation because these elements can be manipulated in many ways and include various concepts good to understand to have the ultimate way to create a good system that handles and appropriate input configuration.

Working with text is a fundamental part of writing programs. Whether it’s to provide instructions to a user, gather data like a name or address, or write a new form of poetry, text enables us to bring human language into computational form. To handle text we use two [data types](https://www.codecademy.com/resources/docs/c-sharp/data-types) which are: `char` and `string`. Learning them helps to manipulate textual data and write programs that take in user inputs and output customizable messages using [variables](https://www.codecademy.com/resources/docs/c-sharp/variables), [operators](https://www.codecademy.com/resources/docs/c-sharp/operators), [methods](https://www.codecademy.com/resources/docs/c-sharp/methods).

`char` and  `string` are text data types, not numerical like `int`, `bool`, `decimal`, `long`, etc. When the language was built these where created to process text. 

The `string` data type consists on a group of `char` characters grouped and surrounded by quotation marks (`" "`) like `"https://youtube.com"`, `"To be or not to be."`, `"Hello"`, `"Good morning"`. Meanwhile, a `char` data type consist on storing a single UTF-16 code unit (a single unit of language). It is commonly used to represent individual characters such as letters, digits, or symbols like `'a'`. `'@'`, `'$'`, `'B'`. 

To define a variable as a string or a char, you write the data type and then the variable name. Then, set it equal to the value, which is inside of quotation marks:

```c#
string variableName = "Mario";
string characterName = "M";
```

The variables have their name, one it’s of type `string` and its value is `"Mario"` and the other is `char` and it's value is `"M"`.

When creating long text strings, you will need to include double quotes in-line. The problem is that **the program may read them accidentally as another string sequence and break the sentence**. So what do we do? What happens when you need to include quotes in a string? Y**ou can use an escape sequence**. 

An **escape sequence** is a combination of characters in a string or text that starts with a special escape character (usually a backslash, `\`) and represents a formatting instruction, a non-printing character, or a symbol that would otherwise break the code. An escape sequence places a backslash (`\`) before the inner quotation marks so the program doesn’t read them accidentally as the end of the sequence. For example:

```c#
string withoutSlash = "Ifemelu said, "Hello!""; //This will result in a compile time error
  
string withSlash = "Ifemelu said, \"Hello!\""; //This will not result in an error
```

Another way to include quotes in-line the sentence is to use simple quotes instead of double quotes:

```c#
string withSlash = 'Ifemelu said, "Hello!"'; //This simplifies the sentence building
```

**There is no difference between single quote (`' '`) (or apostrophe) and double quote (`" "`) (or quotation marks)**. They do the same task: create a text. 

The standard is to use double quote when we work with strings to represent the complexity of the text and simple quotes to represent the simplicity of the text. When we also want to create a text that requires double quotes because the meaning of the sentence requires it, for example: `She says that she "always listens to me". Which is not`. To use it as a string we need to change the double for simple quotes: `"She says that she 'always listens to me'. Which is not."`. We need to do this because strings can't repeat into a same line. It applies the same for char characters. 
#### Escape sequences table

| **Escape Sequence** | **name**              | **Description**                                                                                                                                                   | **Example**                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `\a`                | Bell (alert)          | This sequence plays a sudden system beep sound or triggers a visual alert depending on your operating system environment.                                         | `Console.WriteLine("Danger!\a");`                                                                                                                                                                                                                                                                                                                                             |
| `\b`                | Backspace             | This sequence moves the console cursor back by one character position, allowing the subsequent text to overwrite what came before it.                             | `Console.WriteLine("Redd\b blue");`                 Result: `Red blue` (overwrites the final 'd' of 'Redd').                                                                                                                                                                                                                                                                  |
| `\f`                | Form feed             | This sequence historically instructed a printer to eject a page; in modern console windows, it typically displays a special female placeholder symbol (♀).        | `Console.WriteLine("Page1\fPage2");`                Result: `Page1♀Page2`.                                                                                                                                                                                                                                                                                                    |
| `\n`                | New line              | This sequence breaks the line and moves the insertion cursor down to the beginning of the very next line.                                                         | `Console.WriteLine("Line 1\nLine 2");`             Result:                                                              `Line 1`                                                                `Line 2`                                                                                                                                                                      |
| `\r`                | Carriage return       | This sequence moves the insertion cursor back to the absolute beginning of the current active line, causing subsequent text to overwrite any existing characters. | `Console.WriteLine("Loading...\rDone!");`        Result: `Done! Loading`                                                                                                                                                                                                                                                                                                      |
| `\t`                | Horizontal tab        | This sequence moves the text position forward to the next predefined horizontal tab stop to create aligned columns.                                               | `Console.WriteLine("ID\tName");`             Result: `ID Name`.                                                                                                                                                                                                                                                                                                               |
| `\v`                | Vertical tab          | This sequence jumps down to the next vertical tab stop, though in standard console windows it usually prints a male placeholder symbol (♂).                       | `Console.WriteLine("Top\vBottom");`             Result: `Top♂Bottom`.                                                                                                                                                                                                                                                                                                         |
| `\'`                | Single quotation mark | This sequence allows you to safe-escape a literal single quote inside character assignments without ending the assignment syntax early.                           | `char quote = '\'';`                                     Result: `'`.                                                                                                                                                                                                                                                                                                         |
| `\"`                | Double quotation mark | This sequence allows you to safe-escape literal double quotes inside a string assignment so they are printed rather than terminating the string.                  | `Console.WriteLine("He said \"No\".");`          Result: `He said "No"`.                                                                                                                                                                                                                                                                                                      |
| `\\`                | Backslash             | This sequence escapes a backslash character itself, telling the compiler to treat it as part of the text rather than the start of an escape instruction.          | `Console.WriteLine("C:\\Folder\\File.txt");`  Result: `"C:\Folder\File.txt"`.                                                                                                                      One recommendation is that having to use `\\` can be avoided if added the character `@` at the beginning: `@"C:\Projects\Examples"` instead of `"C:\\Projects\\Examples"`. |
| `\?`                | Literal question mark | This sequence explicitly renders a question mark symbol and is supported primarily for legacy cross-compatibility with C and C++ source code.                     | `Console.WriteLine("Really\?");`                   Result: `Really?`.                                                                                                                                                                                                                                                                                                         |
|                     |                       |                                                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                               |
#### String Concatenation

Often, we want to combine [strings](https://www.codecademy.com/resources/docs/c-sharp/strings) together or combine strings with a value that we’ve saved to a variable. A common way to do this is by using string concatenation.

String **concatenation** is when we combine many strings using the addition symbol (`+`), literally adding one string to another. For example:

```c#
string yourFaveMusician = "David Bowie";
string myFaveMusician = "Solange";

Console.WriteLine("Your favorite musician is " + yourFaveMusician + " and mine is " + myFaveMusician + ".");
```

We write the first part of our string, end it with a double quote (`"`), include an addition symbol, and then put our variable. 

However, it's good to make sure you include spaces and proper punctuation so that when it prints out, your variable strings are not squished between the rest of the statement. Notice how we must create a one-character string at the end to include a period. And also that if we want to concatenate a string with something that is another data type, C# will implicitly convert that value to a string. It doesn't changes the type of the variable, it just reads it as a string to process an unique long sentence. For example:

```c#
int age = 25; // 'age' is an int, and always stays an int

string message = "I am " + age + " years old.";

// 1. 'age' is still exactly 25 (an integer).
// 2. A brand-new string "I am 25 years old." is created and saved to 'message'.
```

#### String Interpolation

While string concatenation is easy to read, it can quickly become tedious to write if you have more than a few [variables](https://www.codecademy.com/resources/docs/c-sharp/variables). Another option is **string interpolation**, which enables us to insert our variable values and expressions in the middle of a string, without needing to consider spaces and punctuation separately.

```c#
string yourFaveMusician = "David Bowie";
string myFaveMusician = "Solange";

Console.WriteLine($"Your favorite musician is {yourFaveMusician} and mine is {myFaveMusician}.");
```

To apply interpolation we add a dollar sign symbol `$` before the quotes (ensure there is no space between the `$` and the starting quotation mark `"`) and then we insert a variable surrounding it with braces `{}`.

Now, adding spaces is much more easer:

```c#
string beginning = "Once upon a time,";
string middle = "The kid climbed a tree";
string end = "Everyone lived happily ever after";

//Concatenation
Console.WriteLine(beginning+". "+middle+". "+end+".");
//Result Once upon a time. The kid climbed a tree. Everyone lived happily ever after.

// Interpolate the string and the variables
Console.WriteLine($"{beginning}. {middle}. {end}.");
//Result Once upon a time. The kid climbed a tree. Everyone lived happily ever after.
```
#### Additional information

In addition to containing the value of a piece of text, strings also include information about themselves. It can be helpful to know these properties when working with strings. There are several built-in .NET [methods](https://www.codecademy.com/resources/docs/c-sharp/methods) that we can use to get more information about strings:
##### Length

Since strings are composed of a set of characters (`char` units), we can find out the total number of `char` characters exist in a string with the [.Length](https://www.codecademy.com/resources/docs/c-sharp/arrays/length) method. A common example is if we’re building a form and must ensure a user submission does not exceed a certain character length.

```c#
string userTweet = Console.ReadLine();
userTweet.Length; // Returns the length of the user tweet
```
##### IndexOf

We can also find the position of a specific `char` character or substring (it's just **any unbroken sequence of characters** chopped out of a larger string, for example: `"Database"` => `"a"` `"base"` `"tab"` `"atab"`) using [.IndexOf()](https://www.codecademy.com/resources/docs/c-sharp/strings/indexof). This method is useful for checking if something exists in a string.

If it does exist within a string, the method will return the _position_ of the search term in the larger string. Each character in a string has a unique position, like an address. Positions start at 0 and increment by 1.

```c#
string word = "radio";
word.IndexOf("a"); // Returns 1
```

Computers start counting by 0, not by one like humans who start by 1. This means that if we position at `0` we get `r`, if we position at `1` we get `a` and so on. We can see this is true because the method will return a `1` instead of 0, because `a` is in the position number `1`. If it does not exist in the string, the method will return a `-1`. If we pass it an empty string, it will return `0`. If it occurs more than once, it will return the first instance.

Example of usage of both previous concepts combined to check a password:

```c#
// Create password
string password = "a92301j2add";

// Get password length
int passwordLength = password.Length;

// Check if password uses symbol
int passwordCheck = password.IndexOf("!");

// Print results
Console.WriteLine($"The user password is {password}. Its length is {passwordLength} and it receives a {passwordCheck} check.");

//Result

/*The user password is a92301j2add. Its length is 11 and it receives a -1 check*/
      
```
#### Substring

A substring is a contiguous sequence of characters within a larger string. In computer science and text processing, it represents a smaller, unbroken part of text extracted from an original piece of text. It doesn't mean that they're just a piece of an original string with meaning like a syllable. computers do not understand natural language, definitions, or context. A substring it's just **any unbroken sequence of characters** chopped out of a larger string: 

`"Database"` => `"a"` `"base"` `"tab"` `"atab"`
`"playground"` => `"ground"`, `"play"`, `"ay"`, `"gro"`, `"und"`, `"layg"`
`"button"` => `"but"` `"ton"`
`"Cats love fish.`" => `"Cats"`

The point is for every piece to be continuous, not jump characters out of nothing like `"playground"` => `"plgr"`.

We can also use built-in .NET [methods](https://www.codecademy.com/resources/docs/c-sharp/methods) to grab parts of strings or specific characters in a string. 

For example, by using the method [`.Substring()`](https://www.codecademy.com/resources/docs/c-sharp/strings/substring) we can grab parts of a string using the specified character position till the end of the string, and then it will returns a new string. Meanwhile the method [`.IndexOf()`](https://www.codecademy.com/resources/docs/c-sharp/strings/indexof) is usually used first to get the specific character position.

```c#
string plantName = "Cactaceae, Cactus"; 

int charPosition = plantName.IndexOf("Cactus"); // Returns 11
string commonName = plantName.Substring(charPosition); // Returns Cactus
```

`.Substring()` is useful if we only want to use part of a string but keep the original data intact. So in this instance, we want to keep the string `plantName`, but just grab the `"Cactus"` portion of the string. We use `.IndexOf()` to find where `"Cactus"` starts, then use `.Substring()` with the position information to save `"Cactus"` to the new variable `commonName`.

We can also pass `.Substring()` a second argument, which will determine the number of characters in the resulting substring initiating from the starting point, which will be declared by the first argument. For example, the following code shows how we can use `.Substring()` with two arguments to specify the length of our substring:

```c#
string name = "Codecademy"; 

int start = 2; //Starts at 'd' (remember computers count starting by 0 not 1)
int length = 6; //The length of the substring will be of 6 char characters. It will end at the last 'e' because: C(0), o(1), d(2), e(3),c(4), a(5), d(6), e(7), m(8), y(9)

string substringName = name.Substring(start, length); // Returns 'decade'
```

##### Bracket Notation

Bracket notation is a style of syntax that uses brackets `[]` and an integer value to identify a particular value in a collection. In this case, we can use it to find a specific character in a string. In a nutshell, what this does is the opposite of what `.IndexOf()` does. `.IndexOf()` gets the position of the character using the character. But the brackets `[]` along with the string get the character using the character position:

```c#
string plantName = "Cactaceae, Cactus";
int charPosition = plantName.IndexOf("u"); // Returns 15

char u = plantName[charPosition]; // Returns u 

//Could've also been: char u = plantName[15];
```

Similar to the example above, we first use `.IndexOf()` to grab the character position, which in this case is 15. We then take the string value and append it with a set of brackets `[]` and place the `charPosition` value inside the brackets.

>**Important Note**: It's good to respect the capital letters and lowercase letters. If there is a string that uses a capital letter, and that particular character is what we need, we need to add the exact capital letter to get it's position. For example:

```c#
// dna strand
string startStrand = "ATGCGATGAGCTTAC";

// find location of "tga"
int tga = startStrand.IndexOf("TGA");

// start point and stop point variables
int startPoint = 0;
int length = tga + 3; //6 + 3 = 9

// define final strand
string dna = startStrand.Substring(startPoint, length);

//DNA mutation search
char mutation = dna[3];
Console.WriteLine(mutation);

//DNA strand
Console.WriteLine(dna);
```

In this example we have a large group of capital characters. To get the position of the `"TGA"` part we need to add it the exact same way it is originally, in capital. Instead of write `tga`. This would only result in a compile time error.
#### Manipulate Strings

There are also built-in .NET [methods](https://www.codecademy.com/resources/docs/c-sharp/methods) that we can use to manipulate text data. Using these methods on a string doesn’t change the string itself but creates an entirely new one. We can quickly change the case of our strings using the methods [`.ToUpper()`](https://www.codecademy.com/resources/docs/c-sharp/strings/toupper) and [`.ToLower()`](https://www.codecademy.com/resources/docs/c-sharp/strings/tolower).

The method `.ToUpper()` allows to capitalize the whole string.

```c#
string shouting = "I'm not shouting, you're shouting".ToUpper();

Console.WriteLine(shouting);// Prints I'M NOT SHOUTING, YOU'RE SHOUTING.
```

The method `.ToLower()` allows to lowercase the whole string.

```c#
string whispering = "I'm not shouting, you're shouting".ToLower();

Console.WriteLine(whispering);// Prints: i'm not shouting, you're shouting.
```

These methods are useful if we want to make our text to be all capitalized or all lowercase, respectively. Also if we create an input where we need the user to enter a certain sentence, maybe a Y/N or a speech to text application that receives the input of a user from voice, we need a exact input to allow the execution of the methods and process the input. To simplify the understanding process instead of making a case for each capital letter they write, we just simplify the process by making all text lowercase. So, there will not be any issue if the user always writes or talks and it reads Y, or YES, or CONTINUE or Continue. 

