### Step zero: Setup

First need to have clear which database provider you are going to use. Depending on the provider will be the version of the installer. This happens because EF Core is modular: the base package (`Microsoft.EntityFrameworkCore`) manages the general ORM logic. But it doesn't knows how to manage the all the database engines. The selected provider will define the kind of installation. There are two ways of installing it, through .NET CLI and through Visual Studio NuGet Package Manager Console. I'll use the .NET CLI:

EF Core SQL Server provider

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 9.*
```

EF Core PostgreSQL provider

```
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL --version 9.*
```

EF Core SQLite provider

```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 9.*
```

>Along with the correct provider, need to add this package:

```
dotnet add package Microsoft.EntityFrameworkCore.Design --version 9.*
```

This package **downloads a middleware between the CLI (the terminal) and the project**. More accurately, what this package does is that when the programmer enters a commands to turn his C# instructions into SQL code (process made by EF Core), what the Design package does is install a middleware, that receives the command and then generates a couple of codes (normally in a Migrations file) that will be read by EF Core, and then it will translate the instructions in C# like the models, in tables for examples.  

>This allows also to make migrations trough the terminal (CLI). **In Entity Framework, a Migration means Database Version Control (like Git, but for your database structure).**

>Additionally, there's one more package that needs to be installed: 

```
dotnet tool install --global dotnet-ef
```

What this additional package does is install the a tool called **`dotnet ef`**. This tool is the terminal tool that allows to enter EF Core commands which will be received by the middleware, **`.Design`** who will then generate the codes whose destiny is be read by EF Core and turned into SQL instructions for the database provider so it can make the migrations.

Once you have added the packages, you need to configure the `DbContext`, the main class in Entity Framework Core that manages interactions with the database. The `DbContext` is responsible for mapping the C# models into SQL tables, and it provides a set of methods for querying and modifying data.

First need to understand the next things:

Entity Framework Core is a framework/ORM that allows to map the classes into tables, and perform connections with databases. To create a project using EF Core, need first to create the Models (Classes) to then using the `DbContext` map them and finally using the main class integrate the class that inherits from the `DbContext` class that now contains the classes mapped. We register the class who inherits from the `DbContext` needs to be registered so it can integrate with the `connectionString` and configurate it properly with the C# universal connection statements.

The standard and safer method to add the connection string into a project is to create a `appsettings.json` file and inside it add the string. Create it inside the layer that will contain the connection to the database, this needs to be the Console Application layer (The App one):

```json
{
	"Logging": {
		"LogLevel": {
			"Default": "Information",
			"Microsoft.EntityFrameworkCore.Database.Command": "Warning"
		}
	},
	"ConnectionStrings": {
		"SupabaseConnectionString": "Host=aws-0-ca-central-1.pooler.supabase.com;Port=6543;Database=postgres;Username=postgres.exyhnevebfnfudrlxkcx;Password=cloud_brain223;SSL Mode=Require;"
	}
}
```
### Step 1: Create the Models

I'm creating my project in a N-Layer model. By doing this, I create a `Persistence` layer (a library class) which will have a package named `Models` which as it name implies, it will hold the models. 

`Models`
|
|
|──```Credentials.cs```
|
```c#
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Persistence.Models
{
    [Table("credentials")] //Mapps this class into a table with the name provided.
    public class Credentials
    {
        //By not adding any ? after the name of the properties, each column becomes NOT NULLABLE.

        [Key] //Defines this propertie as the primary key
        [Column("id")]
        public int Id { get; set; }

        [Column("application")] //Each property becomes a column. This annotation defines the name of the column with the provided.
        [MaxLength(20)] //Defines the maximum length (equivalent to VARCHAR(50))
        public string Application { get; set; }

        [Column("username")]
        [MaxLength(50)]
        public string Username { get; set; }

        [Column("password")]
        [MaxLength(50)]
        public string Password { get; set; }

        [Column("email")]
        [MaxLength(50)]
        public string Email { get; set; }

        [Column("extra")]
        [MaxLength(50)]
        public string Extra { get; set; }

        // Foreign Key (Columna en la BD)
        [Column("user_id")]
        public int UserId { get; set; }

        // Navigation property.
        // This property maps the UserId property created in this class to the UserId in Users to create the FK
        // The property User is the property that acts as the middleman for the connection
        [ForeignKey(nameof(UserId))] 
        public Users User { get; set; }
    }
}
```
|
|
|──```Users.cs```
|
```c#
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Persistence.Models
{
    [Table("users")] //Name of the table
    public class Users
    {
        //By not adding any ? after the name of the properties, each column becomes NOT NULLABLE.

        [Key] //Primary key
        [Column("user_id")]
        public int UserId {get; set;}

        [Column("user_name")]
        [MaxLength(20)] // (VARCHAR(20))
        public string User_Name {get; set;}

        [Column("password")]
        [MaxLength(20)]
        public string Password {get; set;}

        [Column("email")]
        [MaxLength(20)]
        public string Email {get; set;}

        [Column("extra")]
        [MaxLength(20)]
        public string Extra { get; set;}
    }
}
```

This classes will become the tables in the ```postgres``` database. To map them now I need to create a class that inherits from ```DbContext```. A `DbContext` is a smart bridge between your application code and your database. The `DbContext` translates your code actions into database instructions, tracks any modifications you make, and handles saving everything safely. So, the `DbContext` becomes the middleware that reads all the actions made in code and passes them into `SQL`.

### Step 2: Create the DbContext

In the `Persistence` layer there is a "main" file which is named `AppDbContext`. The first step is to check if the necessary packages are installed in order to use the proper dependencies:

![[Pasted image 20260808194042.png]]

The dependency doesn't need to be the appropriate EF Core Database Server provider right now, it can be the generic `Microsoft.EntityFrameworkCore` package. By installing the specific provider or the generic, it automatically downloads the generic EF Core package inside it so now the `Microsoft.EntityFrameworkCore;` package can be used to call the `DbContext` class. 

For this layer only need to install the generic `Microsoft.EntityFrameworkCore` package. This layer should only know about `DbContext` and `DbSet`. It should not care if the database is PostgreSQL, MySQL, or SQL Server so it applies the shared responsibility model and each layer is only connected to the appropriate and not all layers know about all of the layers.

Now, to begin, need to make the class inherit from the `DbContext` class

```c#
using Microsoft.EntityFrameworkCore;
using Persistence.Models; // Importing the namespace of the Models folder to access all of its Classes

namespace Persistence
{
    public class AppDbContext : DbContext
    {
    
    }
}
```

Now I need to create a constructor which will inject a `DbContextOptions` object having it's class as it's type. `DbContextOptions` is the class which leads to the configuration object that holds all the connection settings for the database, such as the connection string and the database provider (like PostgreSQL). It's type is the class because in this way it recognizes so in the moment of handling the connections it adds it as the `DbContext`. 

The `base(options)` is the C# syntax for constructor inheritance. The `AppDbContext` inherits from the parent class `DbContext`. By calling `base(options)`, you are passing the injected configuration up to the parent `DbContext` class so the Entity Framework Core engine can initialize the actual database connection.

```c#
using Microsoft.EntityFrameworkCore;
using Persistence.Models; // Importing the namespace of the Models folder to access all of its Classes

namespace Persistence
{
    public class AppDbContext : DbContext
    {
	    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
		{
		    //Constructor that injects Options class from DbContext so the class
		    //is be able to turn the classes into tables
		}
    }
}
```

>`options` is an instance of `DbContextOptions`. This class is inherited from `DbContext`. To understand more about inheritence, check: [[Inheritence]].

Finally, need to create to `DbSet` object which will receive the models as it's type, so it recognizes them as the classes to be mapped into Tables:

```c#
using Microsoft.EntityFrameworkCore;
using Persistence.Models; // Importing the namespace of the Models folder to access all of its Classes

namespace Persistence
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
        {
            //Constructor that injects Options class from DbContext so the class
            //is be able to turn the classes into tables
        }

        //Create DbSet object with the previous models classes as their type.
        //This make the AppDbContext recognize them

        public DbSet<Users> Users { get; set; }
        public DbSet<Credentials> Credentials { get; set; }
    }
}
```

### Step 3: Create the DB connection

### Step 3.1: Create a reference

Now that I have the classes, and the `DbContext`, now I need to create a connection to the database using the `connectionString`.

Before beginning in the N-layer model, only the allowed layers need to be connected to be appropriate layer to work with. A `Persistence` layer doesn't need to connect to an `Application` layer. An `Application` layer needs to connect to an `Infrastructure` layer and the `Persistence` layer should connect to the `Infrastructure` or `App` layer. They work together, but not all are connected.

So, the `Persistence` layer now needs to connect with the `App` layer so it can access the `DbContext` and make the connection. In order to do this I need to add a "reference" in the `App` layer to the `Persistence` layer as it looks below:

![[Pasted image 20260809090251.png]]

And now need to select the appropriate layer:

![[Pasted image 20260809090333.png]]

So now, as the result it recognizes `Persistence` layer:

![[Pasted image 20260808220427.png]]

### Step 3.2: Start the configuration

Now, need to create a basic main class.

```c#
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Persistence;
using Persistence.Models;
using System;

namespace App
{
    public class Program
    {
        static void Main(string[] args)
        {
	        
        }
    }
}
```

>This is a universal step for any database service provider using Entity Framework Core. This setup is a group of statements that configurate the connection with the database using the `connectionString` in the `appsettings.json` and the `DbContext`.

First need to create a `builder` variable. A builder is a variable that setup the configuration to make the connection:

```c#
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting; //This allows to call the Host class
using Persistence;
using Persistence.Models;
using System;

namespace App
{
    public class Program
    {
        static void Main(string[] args)
        {
	        var builder = Host.CreateApplicationBuilder(args);
        }
    }
}
```

The `Host` is an object that encapsulates an app's resources and lifetime functionality, such as dependency injection, logging, and configuration. The `CreateApplicationBuilder` method creates and configures a builder object using a linear, property-based configuration style. It sets the content root, loads host and app configurations from environment variables and `appsettings.json`, and adds logging providers like Console and Debug.

> To use the Host, need to install: `dotnet add package Microsoft.Extensions.Hosting`. This only applies if the project doesn't comes with the project by default. Also need to import `using Microsoft.Extensions.Hosting;`.

Now need to create a variable that points to the `connectionString` in the `appsettings.json`using the configuration variable `builder`:

```c#
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Persistence;
using Persistence.Models;
using System;

namespace App
{
    public class Program
    {
        static void Main(string[] args)
        {
	        var builder = Host.CreateApplicationBuilder(args);
	        
	        //Points to the connection string in the appsettings.json
			var connectionString =                                                              builder.Configuration.GetConnectionString("SupabaseConnectionString");
        }
    }
}
```

Now need to register the `DbContext` creating a Dependency Injection of the `DbContext` in the Main class to create the connection point with the database. EF Core relies on a `DbContext` to configure database access and act as a unit of work. EF Core provides the `AddDbContext` extension to register the custom `DbContext` type into the dependency injection container as a scoped service. 

```c#
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Persistence;
using Persistence.Models;
using System;

namespace App
{
    public class Program
    {
        static void Main(string[] args)
        {
	        var builder = Host.CreateApplicationBuilder(args);
	        
	        //Points to the connection string in the appsettings.json
			var connectionString =                                                             builder
			.Configuration
			.GetConnectionString("SupabaseConnectionString");
			
			//Register DbContext to start mapping the class and making the queries
            builder.Services.AddDbContext<AppDbContext>(options => 
            options
            .UseNpgsql(connectionString, npgsql => npgsql.CommandTimeout(300)));
        }
    }
}
```

After registration, the `builder` variable inherits the constructor parameters. The builder variable calls the `AddDbContext` extension method using the `Service` class to link the `DbContext` to the database provider and fetch your connection string from the configuration manager. 

The `options` object created in the `AppDbContext` class using the `DbContextOptions` class points to the same object calling the `Npgsql` method which uses the `connectionString` in the `appsettings.json` to make the connection. 

This method may change depending on the service provider, if it were SQLserver it would've been ```UseSqlServer```. 

Now need to create a host container that will build up the connection:

```c#
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Persistence;
using Persistence.Models;
using System;

namespace App
{
    public class Program
    {
        static void Main(string[] args)
        {
	        var builder = Host.CreateApplicationBuilder(args);
	        
	        //Points to the connection string in the appsettings.json
			var connectionString =                                                             builder
			.Configuration
			.GetConnectionString("SupabaseConnectionString");
			
			//Register DbContext to start mapping the class and making the queries
            builder.Services.AddDbContext<AppDbContext>(options => 
            options
            .UseNpgsql(connectionString, npgsql => npgsql.CommandTimeout(300)));
            
            //host container
            using var host = builder.Build();
        }
    }
}
```

You call `Build()` because it runs the actions to initialize the host and can only be called once. It finalizes the configuration phase and creates the initialized `IHost` instance.

The `IHost` instance is created to manage the running application. It holds the fully configured service container and provides methods to start, run, and gracefully stop all the configured background services (`IHostedService`) in your program.

Services like `IHostApplicationLifetime` are registered so you can inject them into any class to handle post-startup and graceful shutdown tasks. It provides cancellation tokens to trigger events when the app starts or stops, and includes a `StopApplication()` method to let your code request a graceful shutdown.


```c#
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Persistence;
using Persistence.Models;
using System;

namespace App
{
    public class Program
    {
        static void Main(string[] args)
        {
	        var builder = Host.CreateApplicationBuilder(args);
	        
	        //Points to the connection string in the appsettings.json
			var connectionString =                                                             builder
			.Configuration
			.GetConnectionString("SupabaseConnectionString");
			
			//Register DbContext to start mapping the class and making the queries
            builder.Services.AddDbContext<AppDbContext>(options => 
            options
            .UseNpgsql(connectionString, npgsql => npgsql.CommandTimeout(300)));
            
            //host container
            using var host = builder.Build();
            
            //Retrieve DbContext instance to execute queries
			using var scope = host.Services.CreateScope();
			var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        }
    }
}
```
### Step 4: Queries


### Commands

dotnet ef migrations add InitialCreate --project Persistence --startup-project App
dotnet ef database update --project Persistence --startup-project App