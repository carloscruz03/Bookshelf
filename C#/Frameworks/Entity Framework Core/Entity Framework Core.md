>Entity Framework is a **framework** and **modern object-relation mapper (ORM)** that acts as a translator between the object-oriented C# code across a variety of databases, including SQL Database (on-premises and Azure), SQLite, MySQL, PostgreSQL, and Azure Cosmos DB. 
>
>It supports [[LINQ]] queries, change tracking, updates, and schema migrations.

An "[[ORM]]" is a tool that **maps classes (objects) to database tables (relations).** This also allows to connect systems with DB's avoiding using SQL query language integrated with the source code. 

>==EF Core is basically an ORM. An ORM allows to write clean source code that will translate into SQL queries, instead of writing SQL queries along the source code.== EF Core is a **translator** between the application and the database.

Entity Framework Core (EF Core) does both: Connects the application to databases and helps to write cleaner, more maintainable code.
### What's the purpose of EF Core?

The purpose of an ORM is to avoid writing SQL and instead write C# Code that translates into SQL statements behind the scenes. If you wanted to get data from a database, you write SQL queries like:

```SQL
SELECT * FROM Customers WHERE City = 'Mumbai';
```

But using an ORM makes you able to write C# code that will have the same meaning instead and will be more practical and easy:

```c#
using(var context = AppDbContext())
{
	List<Customers> customersList = context.Customers
	.Where(c => c.City == "Mumbai")
	.ToList();
}
```

Entity Framework translates this C# code into the exact SQL query `SELECT * FROM Customers WHERE City = 'Mumbai'` and executes it. It may seem unnecessary because: "Why don't just write the SQL Query already?". 

>An ORM helps to create queries where if the database changes from MySQL to PostgreSQL (The SQL syntax changes) then the queries syntax will not change. One more thing that it does is to help simplify SQL long complex syntax into simple code statements. For example, to define a foreign key in SQL you need to write this:

```SQL
CREATE TABLE users(
	userId INT PRIMARY KEY,
	userName VARCHAR(50), 
	password VARCHAR(50),
	userEmail VARCHAR(50)
);

CREATE TABLE accounts(
	accountID INT PRIMARY KEY,
	accountNumber INT,
	accountPassKey NVARCHAR(50),
	userId INT,
	FOREIGN KEY (userId) REFERENCES users(userId)
);
```

Using LINQ instead:

```c#
[Table("users")]
public class Users
{
	[Key] //This is the equivalent to SQL "PRIMARY KEY"
	[Column("userId")]
	public int UserId {get; set;}	
	
	[Column("userName")]
	[MaxLength(50)]
	public string UserName {get; set;}
	
	[Column("password")]
	[MaxLength(50)]
	public string Password {get; set;}
	
	[Column("userEmail")]
	[MaxLength(50)]
	public string UserEmail {get; set;}
}

[Table("accounts")]
public class Accounts
{
	[Key] //This is the equivalent to SQL "PRIMARY KEY"
	[Column("accountId")]
	public int AccountId {get; set;}	
	
	[Column("accountNumber")]
	public int AccountNumber {get; set;}
	
	[Column("accountPasskey")]
	[MaxLength(50)]
	public string AccountPasskey {get; set;}
	
	[Column("userId")]
	public int UserId {get; set;}
	
	[ForeignKey("UserId")]
	public Users user {get; set;}
}
```

Here we translate classes into tables. And the foreign key procedure is not that complex now.
### How does it works?

Entity Framework Core is a framework, to use it we need to implement LINQ. LINQ will habilite to use C# (or any .NET language) to write strongly typed queries with the domain objects (C# Class), to manipulate data from the DB. 

EF will send the LINQ query, translate it into SQL, and then send it to the DB provider being Mysql, SQLServer, PostgreSQL, etc.
#### Step-by-Step Data Flow

- **Write C#**: You write a strongly-typed LINQ query using your domain objects (entities).

- **Expression Trees**: LINQ converts your C# code into an "Expression Tree" (a data structure representing your code).

- **EF Core Translation**: EF Core reads this Expression Tree and translates it into a standard SQL string.

- **Provider Execution**: EF Core passes this SQL string to your specific DB provider (SQL Server, PostgreSQL, MySQL).

- **Database Response**: The database executes the SQL and returns raw rows and columns.

- **Materialization**: EF Core converts those raw database rows back into C# strongly-typed objects.

#### Example:

Real-world example showing the C# domain model, the LINQ query, and the SQL that EF Core automatically generates behind the scenes. 
#### 1. The Domain Object (C# Class) or Entity

```c#
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public bool IsActive { get; set; }
}
```

#### 2. The Strongly Typed LINQ Query (C#)

Instead of writing a raw SQL string, you write type-safe C# code using your `Product` domain object:

```c#
// This is the direct equivalent of "SELECT * FROM Products" 
using (var context = new AppDbContext()) { 
	List<Product> allProducts = context.Products
	.ToList(); 
}

using (var context = new AppDbContext())
{
    // A strongly-typed LINQ query
    List<Product> expensiveProducts = context.Products
        .Where(p => p.Price > 100 && p.IsActive)
        .OrderBy(p => p.Name)
        .ToList();
}
```

3. What EF Core Sends to the Database (Generated SQL)

If you are using the **SQL Server** provider, EF Core automatically translates the C# LINQ query above into this SQL query and executes it: 

```sql
SELECT [p].[Id], [p].[IsActive], [p].[Name], [p].[Price] FROM [Products] AS [p];

SELECT [p].[Id], [p].[IsActive], [p].[Name], [p].[Price]
FROM [Products] AS [p]
WHERE ([p].[Price] > 100.0) AND ([p].[IsActive] = CAST(1 AS bit))
ORDER BY [p].[Name];
```
### How do I use it?

EF Core uses various components in order to work. One of these components is the `DbContext`. 

A `DbContext` is a smart bridge between your application code and your database. Instead of writing raw SQL commands, you work directly with programming objects and lists. The `DbContext` translates your code actions into database instructions, tracks any modifications you make, and handles saving everything safely. In simpler words, the `DbContext` is the piece of the ORM that translates the LINQ query into SQL which will be read by the DB.

How? Well, when the developer writes a LINQ query, it is stored as an **Expression Tree**. This is a data structure that breaks your code down into a tree of logical parts (e.g., "Select", "Where", "User.Age > 18"). The `DbContext` reads this tree instead of running the actual code then the EF engine compiles the tree into a plain text **SQL string**.

Finally, the `DbContext` opens the connection, sends the SQL string to the database, and waits for the raw tabular results. Once the database replies, the `DbContext` reads the rows and automatically **materializes** (converts) them back into clean, strongly-typed C# object.

It also uses the `EF Model`. An **EF Model** (Entity Framework Model) is the blueprint or map that tells the `DbContext` exactly how your C# classes relate to your database tables. It maps the C# classes (Entities) directly to database tables, and the class properties to table columns. 

In simpler words, it is the conceptual map that DbContext uses to understand the rules, shapes, and relationships of your data.

How does it work? When the application starts for the very first time, the `DbContext` builds this model through a process called **Model Creation**.

1. **The Discovery Stage:** The `DbContext` scans the code for `DbSet<T>` (a collection of all entities of a given type `T` (general) in a database. You can think of it as a bridge or a direct map to a single database table, where `T` is your C# class and each item in the set is a table row) properties and looks at your C# classes to automatically guess the database structure (e.g., a property named `Id` is automatically guessed to be the Primary Key). 

2. **The Custom Configuration:** If you need specific rules, use **Data Annotations** (like `[Required]`) or the **Fluent API** (inside `OnModelCreating`) to explicitly define rules, such as setting a column max length or configuring a one-to-many relationship. 

3. **The Metadata Compilation:** All of these rules are compiled into a single, immutable memory structure called the **Metadata Model**.

Finally, whenever the `DbContext` needs to translate a LINQ query into SQL or save changes, it consults this compiled **EF Model** map to find the correct table names, column types, and relationship constraint.

### Workflows

There are two ways of using EF Core Model:
#### Code first

With code first, the entities and relations are generated by writing code.
#### EF Designer

With EF designer, the entities and relations are generated by a diagram.


