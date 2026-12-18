#OOP 

Now that the class is complete in the term of it's characteristics. It now needs to has actions in order to be a complete representation of an entity of the real world. Living entities have characteristics (attributes) and can perform actions (methods). For example a car has **attributes**, such as weight and color, and **methods**, such as drive and brake.

So what it needs it's just simple methods inside the class:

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
  
  //Methods
  public void StartEngine() { 
	  if (usesGasoline) { 
		  Console.WriteLine("The engine roars to life!"); 
	  } else if (isElectric) { 
		  Console.WriteLine("The car silently turns on."); 
	  } 
  }
  
  public void Drive() { 
	  Console.WriteLine($"Driving the {brand} {model}!"); 
  } 
  public void Brake() { 
	  Console.WriteLine("The car is slowing down."); 
  }
}
```

This methods can be accessed from the instance, **if they're public of course**. Now that the class is complete, the final step is to create an object based on the class. But what is a object?
