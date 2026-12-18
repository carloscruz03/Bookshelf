#Data_Structure

 Arrays are a structure representing a fixed length ordered collection of values or objects with the same type who make it easier to organize and operate on large amounts of data. For example, rather than creating 100 integer variables, we would just create one array that stores 100 integer variables. In simple words, a collection of values that ==🟢share the same data type== in a sequence of memory locations.
 
 An array of type `string` could hold a list of someone’s favorite songs, or an array of type `int` could store a collection of user IDs. Similar to defining a variable for one piece of data, when we define a variable to hold an array, we also have to specify the type:

```c#
// These arrays store ints, strings, and doubles, respectively
int[] x; 
string[] s; 
double[] d;
```

To declare a variable that holds an array, we first write the type of data that will be stored in an array, then add the square brackets (`[]`) to signify that it is holding an array (rather than a single value), followed by the name of the array. Like a variable, we can define and initialize an array at the same time, by specifying the values we want to store in it:

```C#
int[] plantHeights = { 3, 4, 6 };
```

To declare and initialize an array at the same time, we begin with the variable declaration syntax followed by an equal sign and the values of the array, separated by commas `,` and enclosed in curly braces (`{}`). You may also see arrays defined and initialized using the `new` keyword:

```c#
int[] plantHeights = new int[] { 3, 4, 6 };
```

The `new` keyword signifies that we are instantiating a new array from the array class. We’ll cover [classes](https://www.codecademy.com/resources/docs/c-sharp/classes) and instantiation in another lesson (here [[Classes (T)]]), but for now, we can just think of it as another way to create an array. But in fact, if we decide to declare an array and then initialize it later, rather than in one line like above, the `new` keyword _must_ be used:

```c#
// Initial declaration
int[3] plantHeights;

// This will cause an error
// plantHeights = { 3, 4, 6 }; 

// This will work
plantHeights = new int[] { 3, 4, 6 };   
```
#### Allocating spaces in Arrays

You may have seen some array examples where there is a number inside the brackets and others where this doesn't happen. What does it mean? Well, by definition, arrays are fixed-size structures that once created their lengths cannot be changed. But we can modify the number of elements they can acquire. This creates a data structure that can hold a limited quantity of numbers based on the number in the brackets, for example:

We create an empty array that we intend to use later. What we do is when creating an array add the quantity of numbers we want to store inside the structure, this will fix the size of the array and will not allow to hold more values:

```c#
// Allocates 5 sequential "spaces" to save data
int[] numbers = new int[5]; 

// Allocates 3 spaces initialized
string[] names = new string[3]; 
```

By doing this we can now store only three values and not more than that:

```c#
numbers[0] = 1;
numbers[1] = 4;
numbers[2] = 25;

string[0] = "Carlos";
string[1] = "Miguel";
string[2] = "Queso";

//This will cause an error
/*string[3] = "Idk";*/
```

In this example, I'm creating an 8 spaces fixed size array to fill it by asking the user to enter numbers:

```c#
int[] dataCollection = new int[8];
int numbers;
        
for(int i = 0; i<dataCollection.Length; i++){
    Console.Write("Enter a numbers: ");
    numbers = Convert.ToInt32(Console.ReadLine());

    dataCollection[i] = numbers;
}

for(int i = 0; i<dataCollection.Length;i++){
	Console.Write(dataCollection[i]);
}
```

>When you define spaces ahead of time without providing explicit data, C# automatically fills those slots with **default values** (e.g., `0` for integers, `false` for booleans, or `null` for objects/strings).
#### Usage of var with Arrays

When the element types are complex or when the array contains mixed types that share a common base the `var` keyword allows for implicitly typed array initialization. The compiler determines the array type based on the elements provided in the initializer. This approach creates cleaner, more readable code while maintaining C#’s type safety:

```c#
var numName = new[] { 1, 2, 3, 4 };  // Inferred as int[]
```

As shown above, when using implicitly typed arrays you don’t include square brackets on the left side of the initialization statement `var (<= here) numName;` instead, use the `new[]` syntax followed by the array initializer. The compiler will intelligently infer the data type based on the elements that exist in the array. 

For instance, when mixing numeric types like integers and floating-point numbers, the compiler will select the most appropriate type that can represent all values (typically `double`). This types can be mixed because they are numeric types, but a text (`string`) or `Object` value can't be mixed with a numeric:

```c#
// Will compile - common type
var numbers = new[] { 1, 10, 100, 1000 };  // Inferred as int[]

// Mixed numeric types
var mixedNumbers = new[] { 1, 2.5, 3.7f };  // Inferred as double[]

//String array with null elements
var names = new[] { "hello", null, "world" };  // Inferred as string[]

// Won't compile - no common type
var invalid = new[] { "text", 123, true };
```

As with other uses of `var`, implicitly typed arrays require initialization with values at declaration you cannot create an empty implicitly typed array and the inferred type is fixed at compile time and cannot be changed:

```c#
// Won't compile - cannot create empty implicitly typed array
var empty = new[] { };
```

#### Array size (Length)

If the array gets larger and we want to know how many items an array contains. We can its size by using the `.Length` property. If the array is empty it will return 0.

```c#
int[] plantHeights = { 3, 4, 6 }; //This array has 3 items which will return 3 as the length 

int arrayLength = plantHeights.Length;

Console.WriteLine(arrayLength); //Prints 3
```

#### Accessing specific items in the Array

Sometimes we may want to access an specific item in the array, for example we could want to replace it. Each value has a position in the array, which is known as its **index**, something we can think of as an address to locate an item in an array. 

In programming, we start indexing from 0 rather than 1. Computers count from 0 instead of 1. This doesn't change the length of a data structure, a list of 5 elements still has a length of 5, they just **index from zero**. The first item is referred to as being at **index 0**, the second at **index 1**, and so on. A way to understand this is that, index is equal to: n-1.

Under the hood, a data structure like an array occupies a contiguous block of memory. The "index" is actually an **offset**. An **offset** is a measure of how far away an element is from the very beginning of that block. Because the first element resides exactly at the starting memory address, its offset distance is exactly `0`. If indexing started at 1, the computer would have to waste processing cycles executing `(Index - 1)` for every single lookup just to calculate the correct memory location.
#### Representation
![[Pasted image 20261017174118.png | 500]]

To access a value from a list, we write the name of the array, followed by brackets `[]`. Within the brackets, we specify the index number of the value we want:

```c#
int[] plantHeights = {3, 4, 6}; //3 (0), 4 (1), 6 (2)

// The result will be 4 because 4 is the number in the index 1
int plantTwoHeight = plantHeights[1];
```

We can now access that value and utilize it later in our program. No know that the value returned won't be the index, but the value in the index:

```c#
string[] summerStrut;

summerStrut = new string[] { "Juice", "Missing U", "Raspberry Beret", "New York Groove", "Make Me Feel", "Rebel Rebel", "Despacito", "Los Angeles" };

int[] ratings = { 5, 4, 4, 3, 3, 5, 5, 4 };

//"Missing U"
string songPosition = summerStrut[1];
//"4"
int ratingPosition = ratings[1];

Console.WriteLine($"I rate the song {songPosition} a {ratingPosition}");

//Result: I rate the song 'Missing U' a '4'
```

The value result is the song and the rating in the index 1.
#### Editing Arrays

Once we create an array, the size of that array is fixed. Fixed means that once created it can't be modified. However, it’s possible to change the values it contains. We can initialize an array that has a length of 3 values and then later go and edit the array to include a new value:

```c#
// plantHeights will be equal to [0, 0, 0]
int[] plantHeights = new int[3]; 

// plantHeights will now be [0, 0, 8]
plantHeights[2] = 8; 
```

When we create an array with a known length but no known values, it uses the **default type value** (0 for int, null for string). We then edit the array and swap out one of the default values with a new, specific value. In this case, we’re saying that at index 2 we want to swap the default value `0` for `8` .

In simpler words, we can edit the values of pre-existing arrays. What we can’t add to the length of an existing array (for that we use a `List<T>`), but we can swap out values:

```c#
int[] plantHeights = { 3, 4, 6 };
plantHeights[1] = 5;

// plantHeights will be now [3, 5, 6]
```

In this case, we already have an array with a defined set of values, `{ 3, 4, 6 }`. But what if a plant grows? We’ll need to go back in and change its value. So if it’s the second plant, we access its value using bracket notation, then change its value to `5`.
#### Built-In Methods

Arrays have several built-in methods we can use to manipulate a collection of data. 

>More information can be found here: [Array class methods](https://docs.microsoft.com/en-us/dotnet/api/system.array).
##### Sort

The built-in method `Array.Sort()`, as its name suggests provides a quick way to organize an array data into a logical sequence. What `Sort()` does is take an array as a parameter and edits the array so its values are sorted. If it is an array of integer values, it will sort them into ascending values (lowest to highest):

```c#
int[] plantHeights = { 3, 6, 4, 1 };

// plantHeights will be { 1, 3, 4, 6 }
Array.Sort(plantHeights);
```

>If it’s an array of string values, they would be sorted alphabetically
##### IndexOf

The `Array.IndexOf()` method takes a value and returns its index within the array. `IndexOf()` works best when you have a specific value and need to know where it’s located in the array. The method `IndexOf()` takes 2 parameters: the first is the array and the second is the value whose index we’re looking for. `IndexOf()` also has several overloads that allow you to search for a specific range of the array.

```c#
int[] plantHeights = { 3, 6, 4, 1, 6, 8 }; // Returns 1

int indexedValue = Array.IndexOf(plantHeights, 6);

//Returns '1'. '1' is the index of 6
Console.WriteLine(indexedValue);
```

If the value appears more than once in an array, it returns only the index of the first occurrence within the specified range. If it does not find the value at all, it returns `-1`.
##### Reverse

The `Array.Reverse()` method returns the array with the original elements in reverse order. `Reverse()` takes just one parameter, the given array to be reversed:

```c#
int[] plantHeights = { 3, 6, 4, 1, 6, 8 };

// plantHeights will be { 8, 6, 1, 4, 6, 3 }
Array.Reverse(plantHeights);
```

