ASP.NET is a framework. A tool kit that holds many technologies each focused in a different purpose, from building web applications to mobile native-applications.

To understand these technologies much better is good to know that these features are built on top of the ASP.NET Core. Built-in features such as dependency injection for managing the application components, middleware pipeline to handle request, and robust configuration system, etc. are built on top of ASP.NET, so you learn them once, and apply them anywhere whether you're building web applications, API's or mobile applications. 

The configuration system, dependency injection patterns and other concepts behaves identically in all the different technologies from Razor to Blazor and the others too.

![[Pasted image 20260928165023.png]]

#### Technology options

As explained before, there are six core ASP.NET technologies, each one serving for a different need:

**Razor Pages**: Traditional web pages, simple and fast to build. Think about company websites, blogs or straight forward driven applications.

**MVC (Model-View-Controller)**: This is a choice for enterprise applications that need a structured architecture. MVC provides clear separation of concerns and it's ideal for complex enterprise applications.

**Blazor**: Interactive web apps using C# everywhere. Even on the client side, not JavaScript required.

**Web API**:  Backend services for mobile or SPA (Single-Page-Applications). This is what powers mobile apps, single-page applications, or any other system which needs to provide data to another applications.

**Minimal APIs**: Lightweight option, perfect for microservices or simple backend services where we want to get up and run quickly with minimal code.

**MAUI**: Cross-platform mobile and desktop applications using ASP.NET skills.

##### Which technology should I use?

If you're **building a company application** or a straight-forward **web application**, use **Razor Pages**. It's simple and allows to develop quickly.

If you're **developing a complex web application** with complex business logic, **use MVC**. MVC it's the best choice due to it's structure based on separation of concerns, which leads to a clean structure for project scalability when the application starts growing.

When you need an interactive dashboard, or a rich user interface that feels like a desktop application use Blazor. 

If you are building a mobile app or a SPA you will need Web API to construct the backend that provides the data.

To create cross-platform applications such as desktop applications and mobile apps you use MAUI to extend the ASP.NET knowledge and apply it into the native app development.

>Apply this concept always: Start simple, and grow complex.

