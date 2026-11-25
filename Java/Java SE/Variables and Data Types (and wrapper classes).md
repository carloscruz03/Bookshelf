Variables and Constants are containers for storing data values.

==Variables== are the name associated to a portion of the computer in which a determined valor is stored. A clear example of the usage of variables is in math, where an "x" value can have an infinite quantity of assigned values. For example: x = 5. ==Constants== are values that stay always the same way and do not depend of an assignation to obtain a value. For example, the IVA value is always 21%.

For each variable there is a certain type assigned. A data type defines what can be stored inside the variable and the limits of what is stored. For example, a variable that can only store integer number values.

A data type is **an attribute associated with a piece of data that tells a computer system how to interpret its value**. The data type we set a variable to, affects what we can do with the variable.

For example, if we have two variables of a int data type, with values `3` and `4`, we can use the `+` operator to add them together, and we get `7`. But, if we store the two values as text string data types instead, as `"3"` and `"4"`, we get `"34"` as the result when we use the `+` operator. Data types are divided into two groups:
### Primitive Data Types

A primitive data type is a data type defined in the construction of language. These types specifies the type of a variable and the kind of values it can hold. When you declare a primitive, the computer stores the **actual value** directly in a fast, basic memory slot (the Stack). There are eight primitive data types in Java:

| Data Type | Description                                                                       |
| --------- | --------------------------------------------------------------------------------- |
| `byte`    | Stores whole numbers from -128 to 127                                             |
| `short`   | Stores whole numbers from -32,768 to 32,767                                       |
| `int`     | Stores whole numbers from -2,147,483,648 to 2,147,483,647                         |
| `long`    | Stores whole numbers from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| `float`   | Stores fractional numbers. Sufficient for storing 6 to 7 decimal digits           |
| `double`  | Stores fractional numbers. Sufficient for storing 15 to 16 decimal digits         |
| `boolean` | Stores true or false values                                                       |
| `char`    | Stores a single character/letter or ASCII values                                  |
### Non-primitive data types

Non-primitive data types are non-primitive because they aren't predefined by the language. Non-primitive data types are also known as **reference types**. They do not store the data itself; they store a **memory address (pointer)** that tells the computer where the actual, complex data is located in a larger memory pool (the Heap):

| Data Type | Description                                                   |     |
| --------- | ------------------------------------------------------------- | --- |
| `String`  | When we want to store a chain of characters. This is a class. |     |
| `Arrays`  | When we want to store many values of a same type.             |     |
| `Classes` | When we want to create an object.                             |     |

Java needs their variable to have the type assigned so the JVM can manage the memory and selects the space in memory needed according to the type. In this way resources aren't lost.
### Wrapper Classes

If a data type begins with a capital letter, this is a `Wrapper Class`. A Wrapper Class is a representation of a basic data type boxed into an object. Wrapper classes provide a way to use primitive data types (`int`, `boolean`, etc..) as objects. 

**Wrapper Class Comparison Table**

| Primitive Data Type | Wrapper Class |
| ------------------- | ------------- |
| byte                | Byte          |
| short               | Short         |
| int                 | Integer       |
| long                | Long          |
| float               | Float         |
| double              | Double        |
| boolean             | Boolean       |
| char                | Character     |

Wrapper classes turn raw primitive values into objects so they can fit into collections like `ArrayList`. If a variable it's declared as a wrapper class type, it becomes an object and then Java automatically converts raw `int` values to `Integer` objects and back behind the scenes. 

To explain it better think of a **primitive type** (like `int`) as raw data stored directly in memory. A **wrapper class** (like `Integer`) is a container (or box for example) that wraps around that raw data to turn it into an official Java object. 

==Primitive values are packed inside wrapper class objects so data structures can store their memory references==. Data structures like `ArrayList` or `HashMap` are built to hold object references, not raw data. You cannot type `ArrayList<int>`, you **must** use `ArrayList<Integer>`. 

Wrapper objects are **immutable** (their inner value cannot change once created). This means that an `Integer` object's internal value is fixed; performing math operations creates a brand-new object instead of changing the old one.

Wrapper Classes live on the heap memory, have a memory address (reference), can be `null`, and possess built-in actions (methods). For example, Integer has the `parseInt` method. This method allows to convert a string to an int value. This is useful when a int value is stored in a string variable. 

If there's a numeric value that will not be used for operations in the future, these can be stored in a string. An example of this is a DNI. These usually contain characters that aren't int values and for that reason won't be able to be stored as an int value. But if that data is going to be used in operations, it's converted into an int value. For example:

```java
String decimalStr = "456"; 
int decimalValue = Integer.parseInt(decimalStr); 

System.out.println(decimalValue); // Outputs: 456
```

When working with Collections such as `ArrayList`, where primitive types cannot be used because ArrayList can only store objects, you use Wrapper Classes:

```java
ArrayList<int> myNumbers = new ArrayList<int>(); // Invalid

ArrayList<Integer> myNumbers = new ArrayList<Integer>(); // Valid
```
### How to declare a variable

To declare a variable in Java we first type the data type, and then the name of the variable:

To assign a value to the variable, we first type the data type, then we name the variable and finally using the equal operator we add after the value we choose. For example:

```java
int numero = 5;
float tip = 2.9f; //To use float data type the values need to have an 'f' at the end.
String nombre = "Ibra";
char letra = '1'; (se puede utilizar tanto "" como '' es lo mismo)
double temperatura = 35.5;
boolean siOno = false; (puede ser true si se desea)
long largo = 123456789;
Integer score = null;
```

### How to declare a constant

To declare a constant the procedure is exactly the same one, with the difference that before the data type, is entered the keyword ```final```. By doing this the variable will stay constant. A good practice is to name the constant variables in capital letter. For example:

```java
final int NUMERO = 5;
final float TIP = 2.9f;
final String NOMBRE = "Ibra";
final char LETRA = '1'; (se puede utilizar tanto "" como '' es lo mismo)
final double TEMPERATURA = 35.5;
final boolean SIONO = false; (puede ser true si se desea)
final long LARGO = 123456789;
```

**Note: Variables can be reassigned to other variables, for example:**

```java
int numero = 5;
numero = int valor;
```

**Now valor is equal `5` because `valor` is equal to `numero`. Constant can't be reassigned.**
### Rules

1- The name of a variable cannot begin with a number.
2 - In Java variables can't use special characters to be named, with the exception of `_`  and ``.
3 - Variables can't have spaces between.
4 - Variables need to be Case sensitive. If a variable was named `Password`, it needs to stay the same always.
5 - Variables need to have representative names. This is a good practice mostly.
### Good practices

If there's a numeric value that will not be used for operations in the future, these can be stored in a string. An example of this is a DNI. These usually contain characters that aren't int values and for that reason won't be able to be stored as an int value.

Primitives always have a default value (like `0` for `int`). If you are pulling data from a database where a score or age might be completely missing, an `int` cannot represent "missing". An `Integer` object can be set to `null` to show the data doesn't exist.