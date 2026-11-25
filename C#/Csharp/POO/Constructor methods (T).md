#OOP 

A constructor method is a special method built into the object-oriented class model in the foundation of the programming language runtime structure. This is not a regular method, it won't return anything. It will only build the object when instancing the class.

When you instantiate a class without defining a constructor, the language's compiler or runtime environment calls its own built-in default constructor. This allocates memory for the new object and sets its properties to language defaults (like `null`, `0`, or `false`). The moment you declare your own custom constructor to accept arguments and setup data, it completely replaces or overrides the built-in default constructor

As its name implies, a constructor method is just a method that **CONSTRUCTS** the object when instancing the class.

There are two kinds of constructor methods: 

- Empty constructors: Empty constructors are one kind of constructors that only focus in creating the object.
- Full constructors: Full constructors are the kind of constructors that focus in creating the object but with it's characteristics assigned. 

For example:

```csharp
public class Car 
{
  public string brand;
  public string model;
  public string name;
  public string color;
  public int quantity;
  public string size;
  public string material;
  public string engine;
  public int doorQuantity;
  public double horsepower;
  public boolean usesGasoline;
  public boolean isElectric;
  public boolean isMechanic;
  
  //Empty constructor method
  public Car(){
  
  }
  
  // Full Constructor method
  public Car(string brand, string model, string name, string color, int quantity, string size, string material, string engine, int doorQuantity, double horsepower, boolean usesGasoline, boolean isElectric, boolean isMechanic) 
  { 
  this.brand = brand; 
  this.model = model; 
  this.name = name; 
  this.color = color; 
  this.quantity = quantity; 
  this.size = size; 
  this.material = material; 
  this.engine = engine;
  this.doorQuantity = doorQuantity; 
  this.horsepower = horsepower; 
  this.usesGasoline = usesGasoline; 
  this.isElectric = isElectric; 
  this.isMechanic = isMechanic; 
  
  }
}
```

### this keyword

One more element to take in count is that the full constructor method uses a special keyword `this`. `this` keyword is used when adding the parameters to the constructor, they need a way to connect them with the original fields of the class. When adding the fields into the parameter zone, you are making the constructor **RECOGNIZE** those parameters as part of the characteristic of the object. You can decide whether or not to add one characteristic. Now that the constructor recognizes those fields as part of the identity of the object, it needs to have a link to the original fields (the class attributes) so when the user fills each parameter when creating the object the parameters can point to the original variables so the constructor builds the object assigning each parameter to the corresponding class attributes.

For example, I could do this:


```csharp
  // Full Constructor method
  public Car(string brand, string model, string name, string color, int quantity, string size, string material, string engine, int doorQuantity, double horsepower, boolean usesGasoline, boolean isElectric, boolean isMechanic) 
  { 
  this.brand = name; 
  this.model = color; 
  this.name = brand; 
  this.color = model;
  }
}
```

When I create the object, the constructor will ask me for the name but I will assign the brand, will ask for the color but it will be the model, will ask for the brand but it will be the name and finally will ask for the model but it will be the color. This is the wrong order, and that's what happens. You declare the parameters that the user is going to enter and to what class attribute is going to correspond.

In standard practice, parameter names should directly match the attribute names they represent (e.g., `this.brand = brand;`). Matching names makes the purpose of `this` clear: it resolves the variable shadowing between the parameter `brand` and the class attribute `this.brand`.

>The name of the variable after the `=` operator, doesn't need to be exactly the same as the original field. It can be different. The only one that needs to be exactly equal is the name along with the `this` keyword because this points to the original attribute.
### Conclusion

A class has both types of constructors. It's a good practice that a class has both, because it can create an object to access the methods inside a class, and another for using the characteristics and creating an entity based of the real world abstracted into the digital world. 

One method focuses on creating the instance, another in building an entity. But it can do the same in both cases. It's important to understand that when using a full constructor it will be MANDATORY to assign a value to each parameter in order to create the object with information of it.

Think of a class as a birth certificate for an object. Just as a certificate records a newborn's key details, a constructor method acts as the blueprint to populate those initial attributes when creating an instance. It establishes the object's identity from the start, requiring all core information to be filled out upon creation.

However, once an object is created, modifying its properties through the constructor isn't practical or good practice. In complex systems like a database application you won't have access to the original source code to re-run or edit the constructor just to change an existing value. Instead, you must use Setter methods to safely access and update those saved fields.

To read the data, you use the `Getter` method to "get" the data. And to modify it you use the `Setter` method to "set" the data.

### Extra

#### Private constructors
#### Static constructors