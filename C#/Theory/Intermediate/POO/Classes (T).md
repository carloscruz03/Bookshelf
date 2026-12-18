#OOP 

C# is an object oriented programing language. Because of this, everything in C# is associated with **classes** and **objects**. 

A class is a blueprint, where objects and elements of the real world can be abstracted into software so they can exist in the digital world. The purpose of a class is to work as the blueprint for the creation of an "Object". A class needs to have attributes (properties) and methods to define the elements that will become the characteristics of the object. 

A class in simpler words is nothing more than a mold for creating an element (an object also called instance). 

The syntax of a class consist of adding first the [[Access modifiers (!)]], then the keyword `class` followed by a pair of curly braces `{}`. Everything inside the curly braces will become the class body.

For example:

```csharp
public class Car 
{
  
}
```

This class `Car` will become the blueprint for creating an object.

In order to define this class, now we need to add some attributes (also called properties) which will become the characteristics of the object the basic information of it. For example the name, color, quantity, size, material of something. If it were a person, it would be name, race, nationality, age, hair color, etc. Basically the elements that define an entity:

```csharp
public class Car 
{
  string brand;
  string model;
  string name;
  string color;
  int quantity;
  string size;
  string material;
  string engine;
  int doorQuantity;
  double horsepower;
  boolean usesGasoline;
  boolean isElectric;
  boolean isMechanic;
}
```

All of these properties define the characteristics of the object. 

>When a variable is declared directly in a class, it is often referred to as a **field** (or attribute). It is a good practice to also add it's access modifiers, if there is not any access modifiers, the C# runtime will take that valor as public by default.

So now, it needs to have a **constructor method** to be able to create the object when the instancing the class.
### Good practices

>Classes must ALWAYS begin with Upper Case. It is not required, but it is a good practice. 

>It is common that the name of the file and the class matches, as it makes our code organized. However it is not required (like in Java). But it's a good practice.

> Classes should be named in singular because they represent ONE ENTITY.

> You can't called methods in a class, only define them. So, in order to create an application is necessary to create an entry point or Main class to call methods.