An abstract class are a kind of class used when we want to define a common template for other classes to inherit. As explained in the inheritance file, inheritance involves a top class where the other classes are going to inherit. To define this top class can create a normal class (concrete) or an abstract class who works as the blueprint for the other class to define what they'll inherit. These classes are a **restricted class** and cannot be used to create objects. To access it, it must be inherited from another class. 

An abstract class can have declared abstract methods that must be implemented by all derived classes. Abstract classes can include both abstract and not abstract (concrete) methods. An abstract method is a method declared in an abstract class or an interface that doesn't provide any implementation in the class or interface where it's declared.
###### Syntax example
```C#
public abstract class Animal
{
	public abstract void Sound();

	//'virtual' keyword allows the derived classes to 'override' this method and         add new logic
	public virtual void Move()
	{
		Console.WriteLine("Moving...");
	}
}
```

To create an abstract class, we use the keyword `abstract` before the keyword class.

The keyword `abstract` modifies a class declaration to indicate that a class is intended only to be a base class of other classes, not instantiated on its own. Non-abstract classes that derive from the abstract class must implement members marked as `abstract`. This keyword when applied to a class prevents it from being instantiated directly (you cannot use `new` on it). 

When applied to a method it doesn't allow to write code inside it forcing derived subclasses to provide the actual code. If a parent class (or interface) has an abstract method, any concrete (non-abstract) child class **must** implement that method. If the child class doesn't write any code for the abstract method, the code will **not compile** or run. A derived class must use the `override` keyword to implement an abstract method and add code inside it. This happens because the compiler treats an abstract method as a strict contract.

We add the `virtual` keyword to methods in abstract classes to **provide a default implementation that child classes can optionally override**. The concept of "virtual" directly corresponds to abstraction.** In computer science and philosophy, both terms deal with separating the conceptual idea of something from its underlying physical reality.
###### Syntax Example
```C#
public class Dog : Animal
{
	//We add the logic of this class after declaring it in the template because          it's abstract
	public override void Sound()
	{
		Console.WriteLine("I make sound... yes I'm talking");
	}
	
	//This method can be modfied because the original had 'virtual' keyword
	public override void Move()
	{
		Console.WriteLine("I...Am...Moving");
	}
}
```
###### Implementation in Main method:

```C#
//Adding the namespace of the Dog class to access it
using Mascots.Packages

public static void Main(string[] args)
{
	Dog dog = new Dog();
	
	dog.Sound();
	dog.Move(); 
}
```

>Even though the `Sound()` method was born abstract, it needs the object `dog` to be activated, because the class `Dog` inherited from the `Animal` works as a middleware and `Dog` converts the class from abstract to a complete normal class. This happens to all keywords, from 'abstract' and 'virtual'.
