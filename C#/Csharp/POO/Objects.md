#OOP 

An object is an instance of a class. An object is the representation of a class. When you create a class you create the blueprint for creating an object. An easy example is when somebody wants to create a robot. The first step is to create the schematics, then follow them to create the machine. The schematics will eb the class and the machine will be the object. Or a blueprint for creating a rocket that you use to create the rocket.

Objects allows to a access the class fields and methods of the original class. 

Another easy example, when kids use clay and a mold. The mold is the class, and the figure is the object. An object is the result of the class. 

The syntax for creating an object is the next one:

1) First add the data type (classes are reference types so, a data type too) which is the class `Car`.
2) Then add the name of the object.
3) Add a single equal operator ```=```.
4) Add the keyword ```new``` which's purpose is to create a **new** object instance using the default built in constructor method. Because I made my own, it will use mine. 
5) Then add the name of the data type again and finally a parenthesis were the properties are going to be defined (if there is a full constructor method) and a semicolon at the end `;`.

For example:

Creating an object using the empty constructor:

```c#
using System;

public class Program {
    public static void Main(string[] args) {
    
        // Instance created using the empty constructor
        Car emptyCar = new Car();
        
    }
}
```

Creating an object using the full constructor:

```c#
using System;

public class Program {
    public static void Main(string[] args) {
    
		// Instance created with all properties defined in the constructor
        Car fullCar = new Car("Ferrari", "Model-3324", "Plaid", "Black", 1, "Mid-size", "Aluminum", "Electric", 4, 1020.0, false, true,false );
    }
    
}
```

If yoy prefer to create an empty constructor object, to assign the properties you can instead define the properties directly:

```c#
using System;

public class Program {

    public static void Main(string[] args) {

        // Instance created using the empty constructor
        Car emptyCar = new Car();
		
		// Assigning values via properties for the empty instance
        emptyCar.brand = "Toyota";
        emptyCar.model = "Corolla";
        emptyCar.name = "GR Sport";
        emptyCar.color = "Red";
        emptyCar.quantity = 1;
        emptyCar.size = "Compact"
        emptyCar.material = "Steel/Aluminum";
        emptyCar.engine = "1.6L Turbo 3-Cylinder";
        emptyCar.doorQuantity = 4;
        emptyCar.horsepower = 300.0;
        emptyCar.usesGasoline = true;
        emptyCar.isElectric = false;
        emptyCar.isMechanic = true;
    }
}
```

The second method is better, if applies, but both are the same.
### Object behavior (usage of class methods)

In order to use the methods of the objects, you now need to add the name of the object and then the name of the method followed by the parenthesis and the semicolon. 

> **You need to use a `.` to access all the methods available. This is a general convention.**

```c#
using System;

public class Program {
    public static void Main(string[] args) {
        // Instance created using the empty constructor
        Car emptyCar = new Car();
		// Instance created with all properties defined in the constructor
        Car fullCar = new Car("Ferrari", "Model-3324", "Plaid", "Black", 1, "Mid-size", "Aluminum", "Electric", 4, 1020.0, false, true,false );
        
        //Calling the drive method
        empty.Drive();
        //Calling the brake method
        fullCar.Brake();
    }
}
```
### Access the fields (usage of getters and setters)

To access the properties, you need to use the getters and setters. First write the name of the object followed by a `.` and the name of the property, because the getters and setters are integrated with the fields you don't need to write anything else:

```c#
using System;

public class Program {

    public static void Main(string[] args) {

        // Instance created using the empty constructor
        Car emptyCar = new Car();
		// Instance created with all properties defined in the constructor

        Car fullCar = new Car("Ferrari", "Model-3324", "Plaid", "Black", 1, "Mid-size", "Aluminum", "Electric", 4, 1020.0, false, true,false );

        // Accessing/Calling property values (getters)
        emptyCar.brand;
        emptyCar.model;
        emptyCar.horsepower;
        
        fullCar.brand;
        fullCar.model;
        fullCar.horsepower;

    }
}
```

Note that we use the dot syntax (`.`) to access variables/fields inside a class (`e.g emptyCar.model => Model-3324`). 