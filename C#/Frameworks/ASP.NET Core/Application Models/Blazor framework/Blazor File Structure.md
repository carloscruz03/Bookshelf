A successful file structure organizes your data and code with the goal of repeatability, making it easier for you and your collaborators to revisit, revise and develop your project. File structures are not fixed entities, but rather build a framework that communicates the function and purpose of elements within a project by separating concerns into a hierarchy of folders and using consistent, chronological, and descriptive names.
##### Why a file structure matters?

Consistency matters. Like navigating around the house, it’s nice to know where everything is and that items are placed in a logical order (hopefully your kitchenware isn’t found in your bathroom). The same holds true for coding. Knowing where files are, when to use certain code for certain operations, and how to find associated results, data, and figures can not only streamline productivity, but also allow for consistency (even across multiple projects) and shareability.

Where you place your files and how you organize your file structure can be seen as an overall map to your coding projects. As with a map legend, you should establish a set of expectations about where to find parts of the project, and in which order these parts fit (i.e., run) together.

#### Blazor project structure

When you create a new blazor project, the project creates a general file structure classified by responsabilities. It's good to understand this because understanding the file structure allows to know what to do when creating a web application:

#### Point zero: Basic visualization and .sln folders

![[Pasted image 20261027162725.png]]

This is the most basic project structure (according to ```.NET 9``` in 2026). 

It's good to understand that Visual Studio generates some folders that do not actually exist in the real projection location. Visual Studio generates through the solution (`.sln` or `.slnx`) an organization only visible when using Visual Studio. This happens because only Visual Studio renders the `sln`. 

The folders that we do not need to worry about are **Connected Services** and **Dependencies**:

| Folder             | Description                                                                                                                                                 |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connected Services | Useful to make network, API and services connections. These by standard are done using `the appsettings.json`, so we do not need to worry about             |
| Dependencies   As its name implies, shows the dependencies downloaded in the project. These can be seen in the `Portfolio.Webpage.csproj` file so don't worry about it.  t.  t.  |

>You'll only see the `Portfolio.Webpage.csproj` file if you're not using Visual Studio.

#### Point one: ASP.NET Core elements

![[Pasted image 20261027164320.png]]

.NET projects tend to share some elements in their file structure projects, but there are some elements that do not share because they are property of the current type of project. For Blazor the proprietary elements are:

| Folder     | Description                                                                                                                                                                                                                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| wwwroot    | The `wwwroot` folder of the server project is the [Web Root](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/?view=aspnetcore-10.0#web-root) folder for the server project that holds the app's public static assets.                                                                           |
| Components | Components is a folder where we create all the webpage pages and elements. In this folder we will create all the webpage **components** like **pages**, **Index**, **routing files**, etc. We create our pages inside the **Pages** folder. We create the Index and style it inside the **Layout** folder. |
The files **__Imports** **App** and **Routes** are configuration files:

**__Imports**

 Inside the **__Imports** file we add all the imports we need. Instead of adding them corresponding to the file that uses them, we add them all in one general place to avoid confusing the html tags and razor syntax c# code:
 
```
@using System.Net.Http
@using System.Net.Http.Json
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using static Microsoft.AspNetCore.Components.Web.RenderMode
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.JSInterop
@using Portfolio.Webpage
@using Portfolio.Webpage.Components
```

**App**

Inside `App` file we add all the styles.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <base href="/" />
    
    <link rel="stylesheet" href="@Assets["lib/bootstrap/dist/css/bootstrap.min.css"]" />
    
    <link rel="stylesheet" href="@Assets["app.css"]" />
    
    <link rel="stylesheet" href="@Assets["Portfolio.Webpage.styles.css"]" />
    
    <ImportMap />
    
    <link rel="icon" type="image/png" href="favicon.png" />

    <HeadOutlet />
</head>
<body>
    <Routes />
    <script src="_framework/blazor.web.js"></script>
</body>
</html>
```

**Routes**

Inside the `Routes` file we create a configuration so the application runs at Index (`MainLayout`).

```c#
<Router AppAssembly="typeof(Program).Assembly">
    <Found Context="routeData">
      <RouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)" />
      <FocusOnNavigate RouteData="routeData" Selector="h1" />
    </Found>
</Router>
```
#### Point two: Pages and Layouts

![[Pasted image 20261027162023.png]]

