JavaScript is a programming language that developers use to make interactive web pages. To develop a webpage, [**HTML**](https://www.w3schools.com/html/default.asp) to define the content of web pages, [**CSS**](https://www.w3schools.com/css/default.asp) defines the style or layout of web pages and [**JavaScript**](https://www.w3schools.com/js/default.asp) defines the behavior of web page. 

From updating social media feeds to displaying animations and interactive maps, JavaScript features can improve a website's user experience. As a server-side (via Node.js) scripting language, it is one of the main technologies of the World Wide Web. For example, when you browse the web, anytime you see a carousel of images, a click-to-show drop-down menu, or dynamically change color elements on a web page, you'll be seeing the effects of JavaScript.

## What Does JavaScript Do?

In simplest terms, what JavaScript does is add automation, animations, and interactivity to web applications and pages. That last bit is important: JavaScript is a client-side programming language, which means that a web browser (or client) reads, interprets, and executes JavaScript scripts. This differs from a server-side programming language, which has to run on a remote computer, like a server.
#### Automate simple tasks

JavaScript can be used to optimize web pages, develop greetings, customize page footers, and more.
#### Make changes instantly

Unlike some other programming languages, Javascript is “event-driven” allowing it to respond to events like a keyboard input or web page input. It also has access to the Document Object Model (DOM), giving it access to change fonts, images, text, form fields, and other web page elements. These two features let Developers perform a number of tasks, including implementing interactive features, such as image sliders and games.
#### Communicate with a server

Using Ajax, Javascript can access computing power and resources that would be impossible through a purely client-side application. This greatly increases its flexibility for web development and mobile applications, giving Developers the tools to create powerful web applications.

When working with JavaScript, particularly for client-side web applications, you will likely use an application programming interface (API), which is a type of software interface that connects computers and computer programs. Application programming interfaces are built on top of core JavaScript, giving your code extra flexibility and power.

Typically, there are two types of APIs:

- **Browser APIs**

Browser APIs are built into web browsers and can do complex things (like audio processing and effects) with the data from the browser and surrounding computer environment.

- **Third-party APIs**

Third-party APIs are, by contrast, not built into a browser and you have to get their information from a third-party online. Most social media platforms, for example, will have their own API, allowing you to display things like posts and tweets on web pages.
### What is JavaScript used for?

#### 1) Making web pages interactive

JavaScript code is a crucial part of front-end web development, giving Web Developers the power to add any number of interactive elements that can add rich graphics, visual flair, and helpful usability features to what would otherwise be lifeless web content. JavaScript uses for web development:

- Creating buttons that will respond to a hovering mouse cursor. This can include changing color or showing or hiding additional information
- Embedding Google search boxes, YouTube videos, or scrolling multimedia playlists
- Allowing users to zoom in or zoom out on images or other content on the page
- Loading documents for a user without having to reload the entire web page
- Creating a variety of interactive menus, including drop-downs, hamburger menus, and more
- Displaying animations on the web page like moving elements, growing or minimizing, etc.
- Validating data entered into websites for sign-up forms
#### 2) Creating web and mobile applications

#### 3) Building web servers

Developers can also use JavaScript to build web servers, using Node.js to develop back-end infrastructure. The front-end in development involves the presentation of content (including stylistic elements like colors and navigation), with the back-end charged with handling how data and information are processed and stored.
#### 4) Creating games

JavaScript can also be used to create browser games and has been the basis for many basic online games over the years. The programming language is, in fact, a good way to get started with web game development, as knowledge of JavaScript allows you to choose a framework that can really speed up the process.
### How does JavaScript work?

All programming languages work by translating English-like syntax into machine code (byte code, the 1s and 0s rows), which is then executed by the operating system. 

Modern web browsers do not rely on a simple JavaScript interpreter; instead, they embed sophisticated software suites known as **JavaScript engines** such as Google Chrome's V8, Mozilla Firefox's SpiderMonkey, and Apple Safari's JavaScriptCore which utilize a hybrid execution strategy called **Just-In-Time (JIT) compilation**. 

When a browser loads a script, the engine's parser reads the source code and transforms it into a hierarchical data structure called an **Abstract Syntax Tree (AST)**. This tree is immediately passed to an **internal interpreter** (such as V8's _Ignition_), which quickly converts the AST into an intermediate form known as **bytecode** and begins executing it line-by-line without delay. This initial interpreter stage guarantees a fast startup time for web pages, allowing scripts to begin running before any heavy machine compilation takes place.

To maximize performance over long browsing sessions, the engine simultaneously runs a background **profiler** that monitors the executing bytecode to discover "hot code" frequently run segments like loops or repeated functions. Once detected, these hot code paths are routed to an **optimizing JIT compiler** (such as V8's _TurboFan_ or SpiderMonkey's _WarpMonkey_), which compiles the bytecode directly into highly efficient **native machine code** tailored to the computer's CPU architecture. 

This machine code executes at near-native speeds, bypassing the interpreter entirely for those segments. If the program's structure dynamically changes and invalidates earlier compilation assumptions a process handled via speculative optimization the engine performs a "deoptimization" step, safely dropping the execution back down to the baseline interpreter. 
### Client-side JavaScript

Client JavaScript refers to the way JavaScript works in the browser. In this case, the JavaScript engine is inside the browser code. All major web browsers include their own built-in JavaScript engines.

Web application developers write JavaScript code with different functions associated with various events, such as clicking the mouse or hovering the mouse over an element. These functions make changes to HTML and CSS.

Here's an overview of how JavaScript works on the client side:

1. The browser loads a web page when it receives a visit.

2. During load, the browser converts the page and all of its elements, such as buttons, labels, and drop-down boxes, into a data structure called the document object model (DOM).

3. The browser's JavaScript engine converts JavaScript code into intermediate code. This is an intermediary code between JavaScript syntax and the machine.

4. Different events, such as clicking a mouse on a button, trigger the execution of the associated JavaScript code block. The engine then interprets the intermediate code and makes changes to the DOM.

5. The browser displays the new DOM.

### Server-side JavaScript

Server-side JavaScript refers to the use of the coding language in backend server logic. In this case, the JavaScript engine is located directly on the server. A server-side JavaScript function can access the database, perform different logical operations, and respond to various events triggered by the server's operating system. The main advantage of server-side scripting is that it supports a high level of customization of the website's response based on your requirements, your access rights, and the requests for information coming from the website.