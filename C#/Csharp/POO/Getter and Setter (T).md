#OOP 


Fix explanation, deep on it to understand it better. As how they are methods and not keywords with special properties.

Getters and Setters are nothing more than just methods that, as their name refers, get and set the values of an attribute of the class. The `get` method returns the value of the variable and the `set` method assigns a `value` to the variable.

There are three ways of implementing Getters and Setters:
#### First way (old standard)

```C#
public class Car { 
	private string brand; 
	private string model; 
	private string name; 
	private string color; 
	private int quantity; 
	private string size; 
	private string material; 
	private string engine; 
	private int doorQuantity; 
	private double horsepower; 
	private bool usesGasoline; 
	private bool isElectric; 
	private bool isMechanic; 
	
	// Empty constructor method 
	
	public Car()
	{ 
		 
	} 
	
	// Constructor method 
	public Car(string brand, string model, string name, string color, int quantity, string size, string material, string engine, int doorQuantity, double horsepower, bool usesGasoline, bool isElectric, bool isMechanic) { 
	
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
	
	// Getters and Setters 
	public string getBrand() { 
		return brand; 
	} 
	
	public void setBrand(string brand) { 
		this.brand = brand; 
	} 
	
	public string getModel() { 
		return model; 
	} 
	
	public void setModel(string model) { 
		this.model = model; 
	} 
	
	public string getName() {
		return name; 
	} 
	
	public void setName(string name) { 
		this.name = name; 
	} 
	
	public string getColor() { 
		return color; 
	} 
	
	public void setColor(string color) { 
		this.color = color; 
	} 
	
	public int getQuantity() { 
		return quantity; 
	} 
	
	public void setQuantity(int quantity) { 
		this.quantity = quantity; 
	} 
	
	public string getSize() { 
		return size; 
	} 
	
	public void setSize(string size) { 
		this.size = size; 
	} 
	
	public string getMaterial() { 
		return material; 
	} 
	
	public void setMaterial(string material) { 
		this.material = material; 
	} 
	
	public string getEngine() { 
		return engine; 
	} 
	
	public void setEngine(string engine) { 
		this.engine = engine; 
	} 
	
	public int getDoorQuantity() {
		return doorQuantity; 
	} 
	
	public void setDoorQuantity(int doorQuantity) { 
		this.doorQuantity = doorQuantity; 
	} 
	
	public double getHorsepower() { 
		return horsepower;
	} 
	
	public void setHorsepower(double horsepower) { 
		this.horsepower = horsepower; 
	} 
	
	public bool getUsesGasoline() { 
		return usesGasoline; 
	} 
	
	public void setUsesGasoline(bool usesGasoline) { 
		this.usesGasoline = usesGasoline; 
	} 
	
	public bool getIsElectric() { 
		return isElectric;
	} 
	
	public void setIsElectric(bool isElectric) { 
		this.isElectric = isElectric; 
	} 
	
	public bool getIsMechanic() { 
		return isMechanic; 
	} 
	public void setIsMechanic(bool isMechanic) { 
		this.isMechanic = isMechanic; 
	} 
}
```

>The properties became `private`, because it's the standard. Properties shouldn't be `public` in order to maintain the integrity of each attribute. Also, so the `Getter` and `Setter` methods can have sense.

### Intermidiate

```csharp
public class Car 
{ 
    // Fields
    private string brand; 
    private string model; 
    private string name; 
    private string color; 
    private int quantity; 
    private string size; 
    private string material; 
    private string engine; 
    private int doorQuantity; 
    private double horsepower; 
    private bool usesGasoline; 
    private bool isElectric; 
    private bool isMechanic; 

    // Constructors
    public Car()
    { 
    } 

    public Car(string brand, string model, string name, string color, int quantity, string size, string material, string engine, int doorQuantity, double horsepower, bool usesGasoline, bool isElectric, bool isMechanic) 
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

    // Properties
    public string Brand 
    { 
        get { return brand; } 
        set { brand = value; } 
    } 

    public string Model 
    { 
        get { return model; } 
        set { model = value; } 
    } 

    public string Name 
    { 
        get { return name; } 
        set { name = value; } 
    } 

    public string Color 
    { 
        get { return color; } 
        set { color = value; } 
    } 

    public int Quantity 
    { 
        get { return quantity; } 
        set { quantity = value; } 
    } 

    public string Size 
    { 
        get { return size; } 
        set { size = value; } 
    } 

    public string Material 
    { 
        get { return material; } 
        set { material = value; } 
    } 

    public string Engine 
    { 
        get { return engine; } 
        set { engine = value; } 
    } 

    public int DoorQuantity 
    { 
        get { return doorQuantity; } 
        set { doorQuantity = value; } 
    } 

    public double Horsepower 
    { 
        get { return horsepower; } 
        set { horsepower = value; } 
    } 

    public bool UsesGasoline 
    { 
        get { return usesGasoline; } 
        set { usesGasoline = value; } 
    } 

    public bool IsElectric 
    { 
        get { return isElectric; } 
        set { isElectric = value; } 
    } 

    public bool IsMechanic 
    { 
        get { return isMechanic; } 
        set { isMechanic = value; } 
    } 
}
```

> The `value` keyword represents the value we assign to the property.
### Modern way

In the other hand, there is a new modern way to add these methods:

```csharp
public class Car 
{
  public string brand { get; set; } 
  public string model { get; set; } 
  public string name { get; set; }
  public string color { get; set; } 
  public int quantity { get; set; } 
  public string size { get; set; } 
  public string material { get; set; } 
  public string engine { get; set; } 
  public int doorQuantity { get; set; } 
  public double horsepower { get; set; } 
  public bool usesGasoline { get; set; } 
  public bool isElectric { get; set; } 
  public bool isMechanic { get; set; }
  
  //Empty constructor method
  public Car(){
  
  }
  
  //Constructor method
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

Now, there is no need to add these `Getters` and `Setters` in such a large way. Now it's enough to just write inside curly braces `get;` and then `set;`. The runtime will recognize those keywords and under the hood generate the methods just like if it were manually. 

The attributes need to be `public` now because the methods share the access modifiers. But, there are new ways to change the access modifiers of the methods. If you want the property to be readable by anyone but changeable only within the class:

```c#
public string Name { get; private set; }
```

If you don't want it to be readable neither changeable:

```c#
public string Brand { private get; private set; }
```

### Good practice

> It's a convention to add the Getters and Setters before the class methods and after the constructor methods.