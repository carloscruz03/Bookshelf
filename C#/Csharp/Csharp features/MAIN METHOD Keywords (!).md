
| Keyword        | Purpose                                         | Location            | Has Method Body? |
| -------------- | ----------------------------------------------- | ------------------- | ---------------- |
| **`virtual`**  | Declares that a method _can_ be overridden.     | Base Class          | Yes              |
| **`abstract`** | Declares that a method _must_ be overridden.    | Abstract Base Class | No               |
| **`override`** | Provides the new specific logic for the method. | Derived Class       | Yes              |
Step-by-Step Implementation

1. Overriding a `virtual` Method

Use `virtual` when the base class method has a default implementation, but you want to allow child classes to change it. [[1](https://www.geeksforgeeks.org/c-sharp/method-overriding-in-c-sharp/)]

csharp

```
using System;

// Base Class
public class Animal
{
    // 1. Mark the base method as 'virtual'
    public virtual void MakeSound()
    {
        Console.WriteLine("The animal makes a generic sound.");
    }
}

// Derived Class
public class Dog : Animal
{
    // 2. Use the 'override' keyword to change the behavior
    public override void MakeSound()
    {
        Console.WriteLine("The dog barks: Woof!");
    }
}
```

Usa el código con precaución.

2. Overriding an `abstract` Method

Use `abstract` when the base class does not provide any implementation details, forcing the child class to define the behavior. [[1](https://stackoverflow.com/questions/57162043/overriding-methods-in-c-sharp), [2](https://www.youtube.com/watch?v=ToKbMa3xvMs)]

csharp

```
// Abstract Base Class
public abstract class Shape
{
    // Abstract methods have no body and require an override
    public abstract void Draw();
}

public class Circle : Shape
{
    // Must override the abstract method
    public override void Draw()
    {
        Console.WriteLine("Drawing a circle.");
    }
}
```

Usa el código con precaución.

3. Calling the Base Method

If you want to keep the original base class logic and simply add more functionality on top of it, use the `base` keyword inside your override. [[1](https://www.geeksforgeeks.org/c-sharp/method-overriding-in-c-sharp/)]

csharp

```
public class GuardDog : Animal
{
    public override void MakeSound()
    {
        base.MakeSound(); // Calls "The animal makes a generic sound."
        Console.WriteLine("The guard dog growls."); // Adds custom behavior
    }
}
```

Usa el código con precaución.