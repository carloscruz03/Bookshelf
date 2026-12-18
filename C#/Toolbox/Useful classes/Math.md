<h3>Math</h3>
**Math class** is a built-in static class that comes under the System namespace. It is used to provide static methods and constants for logarithmic, trigonometric, and other useful mathematical functions. It is a static class and inherits the object class. 

So how do we perform more advanced mathematical operations? We use the Math class. How do we take the square root of a number if the program doesn’t recognize a square root symbol? We use the Math class.

There are several built-in methods that we can use to manipulate numerical data and perform more complex mathematical calculations.

<hr>
<h4>Methods cheatsheet</h4>
- `Math.Abs()` Finds the absolute value of a number. Example: `Math.Abs(-5)` returns `5`.
- `Math.Sqrt()` Finds the square root of a given `double`. Example: `Math.Sqrt(16)` returns `4`.
- `Math.Floor()` Rounds the given `double` or `decimal` down to the nearest whole number. Example: `Math.Floor(8.65)` returns `8`.
- `Math.Ceiling()` The counterpart of `Math.Floor()`, rounds a given `double` or `decimal` _up_ to the nearest whole number. Example: `Math.Ceiling(8.65)` returns `9`.
- `Math.Min()` Returns the smaller of two numbers _of the same type_. Example: `Math.Min(39, 12)` returns `12`.
- `Math.Max()` The counterpart of `Math.Min()`, returns the larger of two numbers _of the same type_. Example: `Math.Max(39, 12)` returns `39`.

<hr>

General:

- `Math.Abs()` Finds the absolute value of a number. Example: `Math.Abs(-5)` returns `5`.
- `Math.Acos()` Returns the angle whose cosine is the specified number. Example: `Math.Acos(1)` returns `0`.

- `Math.Acosh()` Returns the inverse hyperbolic cosine of the specified number. Example: `Math.Acosh(1)` returns `0`.

- `Math.Asin()` Returns the angle whose sine is the specified number. Example: `Math.Asin(0)` returns `0`.

- `Math.Asinh()` Returns the inverse hyperbolic sine of the specified number. Example: `Math.Asinh(0)` returns `0`.

- `Math.Atan()` Returns the angle whose tangent is the specified number. Example: `Math.Atan(0)` returns `0`.

- `Math.Atan2()` Returns the angle whose tangent is the quotient of two specified numbers. Example: `Math.Atan2(0, 1)` returns `0`.

- `Math.Atanh()` Returns the inverse hyperbolic tangent of the specified number. Example: `Math.Atanh(0)` returns `0`.

- `Math.BigMul()` Produces the full product of two 32-bit numbers. Example: `Math.BigMul(100000, 100000)` returns `10000000000`.

- `Math.Cbrt()` Returns the cube root of a specified value. Example: `Math.Cbrt(27)` returns `3`.

- `Math.Ceiling()` The counterpart of `Math.Floor()`, rounds a given `double` or `decimal` _up_ to the nearest whole number. Example: `Math.Ceiling(8.65)` returns `9`.

- `Math.Clamp()` Restricts a value to a given minimum and maximum range. Example: `Math.Clamp(12, 1, 10)` returns `10`.

- `Math.Cos()` Returns the cosine of the specified angle. Example: `Math.Cos(0)` returns `1`.

- `Math.Cosh()` Returns the hyperbolic cosine of the specified angle. Example: `Math.Cosh(0)` returns `1`.

- `Math.DivRem()` Calculates the quotient of two numbers and also returns the remainder in an output parameter. Example: `Math.DivRem(10, 3, out int rem)` returns `3` (with `rem` being `1`).

- `Math.Exp()` Returns e raised to the specified power. Example: `Math.Exp(0)` returns `1`.

- `Math.Floor()` Rounds the given `double` or `decimal` down to the nearest whole number. Example: `Math.Floor(8.65)` returns `8`.

- `Math.IEEERemainder()` Returns the remainder resulting from the division of a specified number by another specified number. Example: `Math.IEEERemainder(3, 2)` returns `-1`.

- `Math.Log()` Returns the natural logarithm of a specified number. Example: `Math.Log(Math.E)` returns `1`.

- `Math.Log10()` Returns the base 10 logarithm of a specified number. Example: `Math.Log10(100)` returns `2`.

- `Math.Max()` The counterpart of `Math.Min()`, returns the larger of two numbers _of the same type_. Example: `Math.Max(39, 12)` returns `39`.

- `Math.Min()` Returns the smaller of two numbers _of the same type_. Example: `Math.Min(39, 12)` returns `12`.

- `Math.Pow()` Returns a specified number raised to the specified power. Example: `Math.Pow(2, 3)` returns `8`. Works the same as `Math.Sqr()` with the difference that now you can choose the value you raise that number.

- `Math.Round()` Rounds a value to the nearest integer or to the specified number of fractional digits. Example: `Math.Round(3.45, 1)` returns `3.5`.

- `Math.Sign()` Returns an integer that indicates the sign of a number (-1, 0, or 1). Example: `Math.Sign(-10)` returns `-1`.

- `Math.Sin()` Returns the sine of the specified angle. Example: `Math.Sin(0)` returns `0`.

- `Math.Sinh()` Returns the hyperbolic sine of the specified angle. Example: `Math.Sinh(0)` returns `0`.

- `Math.Sqrt()` Finds the square root of a given `double`. Example: `Math.Sqrt(16)` returns `4`.

- `Math.Tan()` Returns the tangent of the specified angle. Example: `Math.Tan(0)` returns `0`.

- `Math.Tanh()` Returns the hyperbolic tangent of the specified angle. Example: `Math.Tanh(0)` returns `0`.

- `Math.Truncate()` Calculates the integral part of a number, discarding fractional digits. Example: `Math.Truncate(7.8)` returns `7`.

<hr>

>Note that all of these methods will output a value that is the same type as the input(s). Even though `Math.Floor()` and `Math.Ceiling()` produce whole numbers, the type of the output will either be `double` or `decimal`, depending on the value passed to it. `Math.Sqrt()` can only take and produce a `double`, so when we passed an integer to it previously, that value was implicitly cast as a `double`. For example: 

```c#
int number1 = 2;

Console.Write(Math.Sqrt(number1)); //Result: 4
//number1 has been converted to double: double x = number1;
```

We can combine multiple arithmetic methods by nesting them within one another:

```c#
// absolute value of -10 is 10
// absolute value of 8 is 8
Math.Min(Math.Abs(-10), Math.Abs(8)); // 8
```

>Remember that with the order of operations, code within parentheses will be evaluated before the code outside parethenses? The same is true here! Before `Math.Min()` can calculate, each of the `Math.Abs()` must be evaluated. Then, `Math.Min()` will find the lower of those two numbers.

#### Notes

The built-in method `Math.Sqrt()` can only process a positive number as a value. Otherwise, it will yield `NaN (“Not a Number")` The value of `numberTwo` is negative, but we can still make our program work by finding its absolute value first, then square-rooting the result.

```c#
// Starting variables
int numberOne = 12932;
int numberTwo = -2828472;

// Use built-in methods and save to variable
double numberOneSqrt = Math.Floor(Math.Sqrt(numberOne));

// Use built-in methods and save to variable
double numberTwoSqrt = Math.Floor(Math.Sqrt(numberTwo));

// Print the lowest number
Console.WriteLine(Math.Min(numberOneSqrt, Math.Abs(numberTwoSqrt)));
```

The previous example will result in a error, so, for making it work I need to, inside the `Math.Sqrt()` method, add the `Math.Abs()` method so it takes the variable `numberTwo` as a positive value instead of a negative one:

```c#
// Starting variables

int numberOne = 12932;
int numberTwo = -2828472; 

// Use built-in methods and save to variable
double numberOneSqrt = Math.Floor(Math.Sqrt(numberOne));

// Use built-in methods and save to variable
double numberTwoSqrt = Math.Floor(Math.Sqrt(Math.Abs(numberTwo))); 
//The change was made here from Math.Sqrt(numberTwo) to Math.Sqrt(Math.Abs(numberTwo)).

// Print the lowest number
Console.WriteLine(Math.Min(numberOneSqrt, Math.Abs(numberTwoSqrt)));
```

