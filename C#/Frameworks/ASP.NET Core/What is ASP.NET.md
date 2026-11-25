 ASP.NET is a **.NET platform framework** designed to build **web applications,  web applications, web sites, web services, single page applications (spa) and APIs** using .NET platform languages, like F# or C#, but mainly C#. Instead of using many technologies like JavaScript, React, Vue, Python, etc. you use only C# taking advantage of your C# knowledge making it run on the web. 

ASP.NET is preferred over other frameworks due to it's fast and stable performance, cross platform ability being able to develop a webapp in any OS and deploy it into a Linux server, having already enterprise features, and finally it familiarizes with the C# syntax. Because you can use your C# syntax and features knowledges and implement them into the construction of a powerful web application.

Before ASP.NET we had Legacy technologies like Web Forms which had limitations for large applications, then moving to MVC which gave separation of concerns and good control over the HTML output making it good for enterprise applications. ASP.NET is the modern platform that unifies all the features of the previous frameworks, but now adding many more like cloud-native-applications. And of course, making it cross platform capabilities. The concept is simple: Only one platform, many solutions.

>As there has been many versions of ASP.NET along the development of the .NET platform, ASP.NET Core is the latest version of ASP.NET (according to 27/9/2026) and the one this notebooks refers to.

The .NET platform includes many frameworks and tools to develop applications using C#. .NET provides the foundational tools, programming languages (like C#), and core libraries used to build any type of application whether it is for desktop, mobile, cloud, or gaming meanwhile ASP.NET is built on top of .NET taking everything .NET offers and adds like its specialized tools, libraries, and web-specific capabilities (like handling HTTP requests, rendering HTML, and creating web APIs).

Think about **.NET** as the chassis and engine of a vehicle, and **ASP.NET** as the specific cabin setup that transforms that vehicle into a delivery truck optimized specifically for the web. In conclusion, **.NET is the base developer platform**, while **ASP.NET is an extension framework** built specifically on top of it to handle web development.

#### Why is called ASP.NET?

**ASP** stands for **Active Server Pages**. In 1996 Microsoft developed an original server-side scripting environment. ASP uses scripting on the server to generate content that is sent to the client's web browser via HTTP response. The ASP interpreter reads and executes all script code between <% and %> tags, the result of which is content generation.

>**Server-side scripting** is a web development technique where code is executed directly on a web server to generate dynamic, customized web pages before they are sent to the user's browser. In simpler words, the engine to process the code to generate the visual page. Like an html reader.

ASP was chosen because each word needed to represent how the web works:

- **Active:** The web pages are dynamic and interactive, rather than static, unchanging HTML files.
- **Server:** The code and logic are executed entirely on the web server before being sent to the user's browser.
- **Pages:** The end product delivered to the user is a standard web page (HTML). 

ASP (called Classic ASP) relied on lightweight scripting languages like VBScript. It was interpreted line-by-line at runtime, which made it slow and messy for large applications because developers mixed HTML, database queries, and business logic all in a single file.

In January 2002 it was superseded by [ASP.NET](https://en.wikipedia.org/wiki/ASP.NET), the very first version of ASP.NET. This was a complete rewrite, but Microsoft kept the familiar "ASP" name for marketing continuity of being a web working technology but added the **".NET"** to signal that it was now integrated with the powerful, compiled .NET platform. Instead of uncompiled VBScript scripts, developers could now write fast, compiled, structured code using enterprise-grade languages like C#. 

 In November 2015, Microsoft released the 5.0 version of ASP.NET which get separated later and known as ASP.NET Core. Also, it is considered as an important redesign of ASP.NET with the feature of open-source and cross-platform. Before this version, ASP.NET is only considered as Windows-only version. The latest version of ASP.NET **ASP.NET Core** is the one we'll be working with.
#### Why ASP.NET?

- **Extending .NET Framework:** ASP.NET is a subset of .NET Framework as it extends the .NET Framework with some libraries and tools to develop web apps. The thing that it adds to the .NET Framework is _Libraries for common web patterns like MVC_, _Editor Extensions_, _the base framework to process the web requests_, and _web-page templating syntax like Razor_, etc. 

- **Performance:** It is faster than the other web frameworks available in the market. **Backend Code:** With the help of ASP.NET you can write the backend code for data access and any logic in C#. 

- **Dynamic Pages:** In ASP.NET, Razor provides the syntax for developing the dynamic web pages with the help of C# and HTML. ASP.NET can be integrated with [JS(JavaScript)](https://www.geeksforgeeks.org/javascript/javascript-tutorial/) and it also includes the frameworks like React and Angular for the SPA(Single Page Application.) 

- **Supporting different OS:** You can develop and execute ASP.NET apps on Windows, Linux, Docker, and MacOS. The Visual Studio provides the tools to build .NET apps different OS.
