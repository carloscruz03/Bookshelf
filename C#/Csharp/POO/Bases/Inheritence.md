#OOP 

![[inheritance_analogy.webp]]

### Foundational Inheritance concept 

The general concept of inheritance refers to the real life concept of inheritance that focuses in for example kids inheriting some characteristics of their parents as for example the hair color or skin color. A common example would be a grandfather, who has a son which is a father, who has kids. The grandfather will pass his belongings to his son, and his son will pass his belongings to his kids. Each kid will have his own belongings, but will also have the belongings **inherited** from his father. Inheritance focuses in taking these concepts into the digital world, with the objective of **reuse** code so it's not necessary to code it again thanks to the inheritance usage.

The element at the top will be inheriting to it's children, and it's children to it's children (the grandchildren). In programming the procedure is to have a grandfather class, a parent class and children classes 1, 2 and 3. The parent class will inherit from the grandfather class, and the children classes will inherit from the parent class. This is called **inheritance hierarchy**.

Inheritance is a confusing concept, because most of the time we don't know what class should be on top. Which will inherit from who. There is a principle of inheritance of "is-a" who helps to know the relationship between the classes. ==The principle "is-a", consist in self asking if a class corresponds to a certain classification==. 

For example we have to build a program for an enterprise where we need to work with an employee, boss and director classes. Now, what class should be at the top? How should be the design for this inheritance?.

The correct approach is to ask for example: Is a boss an employee? If the answer is yes, then the boss class should inherit from employee. Another question is to ask if the Director is an employee, if the answer is yes then it should also inherit from Employee. Also: Can an Employee be a Boss, or can a Director be an Employee? Well it depends, an Employee can be many charges, not necessary a Boss or Director. But, in reverse, is a Boss is an Employee? Well of course. By this now we now that Boss needs to inherit from the Employee class (not Employee from Boss). This happens as well with Director.
##### Visual representation
![[Pasted image 20260828175554.png | 500]]

For example:
![[Pasted image 20260902113313.png | 500]]

The model is to inherit from the class that define the basis. Something that can also happen is a class that inherits from another that has inherited already from a top class. For example in the diagram the Professor class inherits from Employee that also inherits from Person. This allows the Professor class to acquire characteristic from both the Employee class and the Person class.

Classes inherit characteristics (attributes) and behaviors (methods). If the characteristics and behaviors are common between the classes then they should be programmed at the top class so the classes can inherit the **base** then they can have their own characteristics. A good way to explain this is if there are three classes: Horse, Human, Gorilla. Each of these are animals. And they have common characteristics, so, we create a top class named "Mammals" where the common characteristics are inherited to each class.

>Is not always necessary to inherit. Big projects classes need to inherit from each other. In a simple 4 classes project, is not necessary: **Keep It Simple**.

### Inheritance in Code 

To implement inheritance in programming, most specifically in C#, the first step is to first have a class where the child classes are going to inherit from. When a child class inherits from a parent class, the child constructor must satisfy the parent's constructor requirements before it can run its own setup code.

First, you need to create the class:

```c#
namespace Agent.Logic; //It defines where the file is located. It lives inside the Logic package (folder) inside the root directory

public class Assistant
{
	string name {get; set;}
	string model {get; set;}
	int capacity {get; set;}
	
	public void ReceiveInformation(string information)
	{
		Console.Read($"Information received: {information}");
	}
	
	public int Calculate(int val1, int val2, int val3)
	{
		int num1 = val1;
		int num2 = val2;
		int num3 = val3;
		
		result = num1 + num2 / num3;
		
		return result;
	}
	
	public double Serialize(double value)
	{
		cleanValue = int.parsetoInt(value);
		Console.Read(cleanValue);
	}
}
```

Now that we have a class `Assistant`, we can create many robots based on this class. So now I create a new `Robot` class:

```c#
namespace Agent;

public class Robot
{
	
}
```

To now inherit from `Assistant`, we now need to **USE** the namespace of the top class, to access it (feature of C#):

```c#
using namespace Agent.Logic;
namespace Agent;

public class Robot
{
	
}
```

>Now the general syntax of inheritance. First add the `:` operator to the right of the name of the class. Right after that, add the name of the top class:

```c#
using namespace Agent.Logic;
namespace Agent;

public class Robot : Assistant
{
	
}
```

Now, the class `Robot` has the methods and attributes of the `Assistant` class. So,I can create new methods and attributes that will be specifically characteristic of `Robot`:

```c#
using namespace Agent.Logic;
namespace Agent;

public class Robot : Assistant
{
	int IdNumber;
	int operationNumberCode;
	string hardwareModel;
	
	public void GenerateRandomNumber()
	{
		Console.Read($"Information received: {information}");
	}
	
	public void ModifyFiles()
	{
		Console.Read("File Modified");
	}
	
	public void EncryptFiles()
	{
		Console.Read("File encrypted");
	}
}
```

Now, `Robot` has the methods and attributes of `Assistant` and it's own methods and properties. To access the child class, and access all the methods created, you need to create an instance of the `Robot` class:

```c#
namespace Agent;

public static void Main(string[] args)
{
	Robot r1 = new Robot();
	
	//Inherited methods of Assistant
	r1.ReceiveInformation("My name is Carlos");
	r1.Calcualte(2, 3, 14);
	r1.Serialize(341.31);
	
	//Propietary methods of Robot
	r1.GenerateRandomNumber();
	r1.ModifyFiles();
	r1.EncryptFiles();
}
```

Now, the robot class inherits from `Assistant`, and can be instantiated to access all the methods created. 

> But what happens, the Robot hasn't any of it's attributes filled. So now, we need to know about **Constructor inheritance**.
### Constructor inheritance

When a father class has a constructor to avoid using the *default constructor* built in the compiler, or to create an object that has defined properties, we inherit that constructor to the children using a similar syntax likely to the one used in the inheritance general syntax explanation. 

First we add a constructor to the father class:

```c#
namespace Agent.Logic; //It defines where the file is located. It lives inside the Logic package (folder) inside the root directory

public class Assistant
{
	string name {get; set;}
	string model {get; set;}
	int capacity {get; set;}
	
	public void ReceiveInformation(string information)
	{
		Console.Read($"Information received: {information}");
	}
	
	public int Calculate(int val1, int val2, int val3)
	{
		int num1 = val1;
		int num2 = val2;
		int num3 = val3;
		
		result = num1 + num2 / num3;
		
		return result;
	}
	
	public double Serialize(double value)
	{
		cleanValue = int.parsetoInt(value);
		Console.Read(cleanValue);
	}
	
	public Assistant(string name, string model. int capacity)
	{
		this.name = name,
		this.model = model,
		this.capacity = capacity
	}
}
```

Now, to access that **base** constructor we need to create a constructor in the child class and then, by using the `:` operator, and the `base` keyword along with `()` parenthesis. In this parenthesis the original parameters are going to be added so the final constructor can receive them.

```c#
using namespace Agent.Logic;
namespace Agent;

public class Robot : Assistant
{
	int idNumber;
	int operationNumberCode;
	string hardwareModel;
	
	public void GenerateRandomNumber()
	{
		Console.Read($"Information received: {information}");
	}
	
	public void ModifyFiles()
	{
		Console.Read("File Modified");
	}
	
	public void EncryptFiles()
	{
		Console.Read("File encrypted");
	}
	
	public Robot(int idNumber, int operationNumberCode, string hardwareModel, string name, string model, int capacity) : base(name, model, capacity)
	{
		this.idNumber = idNumber,
		this.operationNumberCode = operationNumberCode,
		this.hardwareModel = hardwareModel
	}
}
```

What we do first is to create the constructor of the child class, then add the parameters and link them to the fields. 

Now to implement constructor inheritance, we need to first add the `:` operator. After that add the `base` keyword and a parenthesis. Inside the parenthesis we will add the attributes of the top class. The attributes declared there need to be added in the child constructor the same way the local fields are added. But, with the difference that these doesn't need to link up to any field because those parameters are passed directly **to the base class constructor**, which handles their assignment to the inherited fields.

>The direction of the data is not the expected, the top class doesn't pass the parameters to the child class but the parameters are passed **to** the base class constructor **from** the child class constructor. When we create a new object of the child class, the child constructor is the one receiving all the data from the outside world first. It then takes a portion of that data and forwards it up **to** the parent (base) constructor. The child constructor receives it's parameters, then they're passed using the `: base()` syntax to the father constructor. Then, the father constructor assigns those parameters to the base constructor.

The Flow of Data

1. **The External Call:** You create a new instance: `new Car("Ford", 4);`
2. **Child Receives It:** The `Car` constructor catches both `"Ford"` and `4`.
3. **Child Passes it Up:** The child uses `: base("Ford")` to push `"Ford"` **to** the `Vehicle` constructor.
4. **Base Constructor Executes:** The `Vehicle` constructor runs and assigns `"Ford"` to the property.

>The arguments you put inside `base()` must match the data types and order of the constructor defined in the parent class.

Now the final step is to repeat the same procedure of creating a `Robot` object to access the methods. So now that we have added the constructor inheritance, we need to create a `Robot` object but with the difference that we now need to define it's attributes:

```c#
namespace Agent;

public static void Main(string[] args)
{
	Robot r1 = new Robot(4926, 231510, "oceanriver", "Clanker", "wednesday", 2.5);
	
	//Inherited methods of Assistant
	r1.ReceiveInformation("My name is Carlos");
	r1.Calcualte(2, 3, 14);
	r1.Serialize(341.31);
	
	//Propietary methods of Robot
	r1.GenerateRandomNumber();
	r1.ModifyFiles();
	r1.EncryptFiles();
}
```

### Types of Inheritance

Inheritance is not only receiving methods and properties from a model class. There are many ways to apply this method between classes. And [[Interfaces (T)]]. Inheritance is capable of applying using Interfaces too, this is the most preferred method when implementing inheritance.
#### Single


#### Multiple


#### Hierarchical


#### Multilevel


#### Hybrid


