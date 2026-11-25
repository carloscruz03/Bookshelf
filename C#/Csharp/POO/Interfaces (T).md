
The concept of interface means a point of interaction between two systems or components, allowing them to communicate and exchange information without having to communicate using the same language. In its most basic form, an interface is a point where two systems, subjects, organizations, or any combination of these, meet and interact. In technology, an interface often refers to the means by which interactions between computers and humans or between different systems occur. 

An easy way to understand this, is a graphic interface. When a person wants to use a computer, the Operative System is the interface, because it allows the user to communicate with the computer without needing to speak binary, you only need to use the operative system. Or what if you want to use a radio, you don't need to manipulate the electromagnetic waves, only move the radial to change the frequency. In that point, the interface is the radial.

An interface is a component of programming which's structure is identical to a class but behaves
in a different way of a class. An interface is a concept of programming that acts as a blueprint to create a class, providing methods, properties (interfaces can contain properties and methods, but not fields), events or indexers without implementation. All of these elements will be implemented by a class (or struct) who implements the interface. These classes (or structures) will provide the logic for each structure implicitly or explicitly.

An interface looks like a class but has no implementation. An interface and a class are very similar, they both act as a blueprint. Classes act as a blueprint for creating objects, meanwhile interfaces act as blueprint for creating classes. Interfaces share the concept of "contract". Calling an interface a contract means that the class has "agreed" to provide specific methods and behaviors defined in the interface by implementing it. This just confirms what I explained before, an interface is the blueprint for creating a class. 

An interface is important because a class cannot solve all issues. A class can be created to solve one problem, maybe many, but with time it will get short by time because of the complexity of the task. To avoid rewriting the class each time, we use instead an interface, who can provide newer methods focusing on a issue to resolve. As classes doesn't handle Multiple Inheritance (inheriting many classes at the same time), interfaces can solve this issue by allowing to inherit from all the interfaces that may seem useful.  Or even create your own interface and add it the methods that the class doesn't has and implement the interface into the class to use the method of the interface. When a class uses or implements the interface, it promises the program that it contains all those listed methods.

>It is considered good practice to start with the letter "I" at the beginning of an interface, as it makes it easier for yourself and others to remember that it is an interface and not a class. By default, members of an interface are `abstract` and `public`. Interfaces cannot contain fields because they define a contract for behavior and do not store state.

Because yes, there are many types of interfaces that we can inherit from that are built-in in the language such as: `IEnumerable<T>` / `IEnumerable`, `ICollection<T>`, `IList<T>`, `IReadOnlyList<T>`, `IComparable<T>`, `IDisposable`, `IAsyncEnumerable<T>`, `ICloneable`, etc. Each having it's core method (like `GetEnumerator()` for `IEnumerable<T>` and it's core use. For example, one may be useful for `foreach` loops, `LINQ`, `Array.Sort()`, `List.Sort()`, `using` blocks or `await foreach` loops.
#### Interfaces in code

As explained before, interfaces has the same structure of a class. The first step to create an interface is to create a class-like structure. It will first have declared it's access modifier (if there is not an access modifier, the interfaces is public by default), then the keyword `interface` and finally the name of the interface along with a pair of curly braces `{}`. Inside of the curly braces the properties and methods of the interfaces will be declared.

>It's a good practice to name the interfaces beginning with an `I`.

Example:

```c#
public interface IAnimal
{

}
```

Now we need to create the methods and properties that will be implemented by a class. Remember that any of these structures should include logic they are only to design the methods and properties that a class must implement. So, the process is easy, you just need to create simple methods and declare simple properties (interface can't have fields):

```c#
public interface IAnimal
{
	public string name; //A field would contain {get; set;}
	public string race;
	public string food;
	public string ecosystem;
	
	public void battleCry();
}
```




The core usage of an interface is when we want to implement a certain functionality to our software, so we create a "contract" and implement that functionality the way the interface was structured. ==An interface acts as a **strict blueprint or contract** that defines _what_ a class should do, without specifying _how_ it should do it==. By decoupling the definition of functionality from its actual implementation, it brings flexibility, maintainability, and scalability to your software. If a class implements `IOrderProcessor`, it _promises_ the rest of the application that it has a `ProcessOrder()` method.
#### To explain
Interfaz vs. Clase Abstracta
New interfaces can hold code
To implement an interface, use the `:` symbol (just like with inheritance). The body of the interface method is provided by the "implement" class.
