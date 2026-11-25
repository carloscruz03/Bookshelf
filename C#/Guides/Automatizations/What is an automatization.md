An automatization is the process of handling multiple tasks in an automatic way without, or in it's majority, human interaction. This area started in the mechanic area in the manufacturing of industrial parts. But it has advanced a lot in the technology area referring to it as: "**Tech Automatization**".

Tech automatization includes the automation of IT processes like software testing, system monitoring, and cloud management using advanced tools and technologies such as AI, machine learning, and robotic process automation (RPA) ("bots" which do repetitive, rule-based digital tasks like data entry, copying and pasting, and filling out forms ).

Not all automatization can become RPAs. If the automatization does basic task like data retrieving, automating forms or clicking simple buttons or get to an specific page, even to do tasks that sound "robotically" such as automating the qualification of my teachers in mid term. 

An RPA is a program which executes multiple automated tasks which perform interconnected to handle a single process based on multiple tasks. Meanwhile a normal automatization is the process of making a simple task work automatically without human intervention. An example of an RPA is a bot which perform multiple tasks such as reading an incoming order email, then logging into an inventory system to check stock, entering the order into a billing system and finally sending a confirmation receipt to the client. Multiple task, which end in a single whole process.

A normal automatization, could be for example: 

- Setting a daily email reminder to send at 9:00 AM.
- Backing up a single file to a cloud folder every Friday.
### Summary of Differences

|Feature|Web Automation (C# Script)|Enterprise RPA Bot|
|---|---|---|
|**Primary Tooling**|Selenium, Playwright, Puppeteer|C# custom code or UiPath / Blue Prism C# extensions|
|**Scope**|Single web app or browser session|End-to-end business workflow across multiple applications|
|**Trigger**|Manual launch or basic cron job|Event-driven, queues, or orchestrated schedules|
|**Security**|Hardcoded configs or environment files|Centralized credential vaults and encrypted assets|
|**Audit Trails**|Basic text file or console logging|Structured compliance logs and transaction history|
### Types of automatization

![[Types-of-automation.webp || 500]]

### 1. Fixed Automation

Often used in manufacturing, this involves using machinery to perform repetitive tasks. It is widely used in high-volume production environments where the processes are predictable and do not change frequently. However, the major drawback is its inflexibility, as making changes to the process or product requires significant retooling.

****Example:**** Examples include automotive assembly lines, where each machine is dedicated to a particular task, such as welding or painting, leading to high efficiency and low per-unit costs.

### 2. Programmable Automation

Programmable automation is employed when production needs vary, requiring machinery to be reprogrammed or adjusted for different tasks. This type is ideal for batch production processes where the volume of each product is moderate and customization is needed.

****Example:**** Examples include CNC (Computer Numerical Control) machines, which can be programmed to cut, shape, or engrave different materials based on the specific instructions given.

### 3. Flexible Automation

Flexible automation allows equipment to switch between different tasks with minimal reprogramming or setup changes, making it suitable for environments where product variability is high. This type of automation enhances productivity by reducing downtime and enabling quick adaptation to new product designs or changes in production requirements.

****Example:**** It's commonly used in industries like automotive manufacturing, where robotic arms can be programmed to perform multiple tasks such as assembling, welding, and painting.

### 4. Software Automation

Software automation involves using software applications to automate tasks that would otherwise be performed manually on a computer. Tools like macros, scripts, and specialized software such as Zapier or Microsoft Power Automate can significantly reduce human errors, save time, and improve efficiency in business processes.

****Example:**** This can include automating workflows, data entry, document generation, or managing emails.

### 5. Robotic Process Automation (RPA)

Uses software robots to mimic human actions on computers, useful in back-office tasks such as logging into applications, entering data, processing transactions, or generating reports.

****Example:**** Beneficial for repetitive, rule-based tasks that do not require human judgment, such as invoice processing, payroll management, or customer service interactions.

### 6. Artificial Intelligence (AI) Automation

Uses AI technologies like machine learning and natural language processing to perform complex tasks that typically require human intelligence. This type of automation can handle complex decision-making, analyze large datasets or interact with customers through AI-powered chatbots.

****Example:**** Include predictive maintenance in manufacturing, where AI predicts equipment failures before they occur, and personalized recommendations in e-commerce.

### Web automatizations in general can be done using four major frameworks:

- **Selenium**: Industry standard supporting multiple languages (Java, Python, C#, JavaScript) and running across almost all major browsers via WebDriver. 

- **Playwright**: A modern Microsoft-developed framework supporting Chromium, Firefox, and WebKit with fast, reliable execution and built-in auto-waiting for network events. 

- **Cypress**: A fast, developer-friendly JavaScript and TypeScript framework built specifically for real-time browser automation and end-to-end testing. 

- **Puppeteer**: A Node.js library maintained by Google mainly used for Chromium-based browser automation, server-side rendering, and web scraping. 

- **Robot Framework**: A generic, keyword-driven automation framework using Python or Java, ideal for readable and low-code test design. 

C# works better with Selenium and Playwright. Cypress runs directly inside the browser alongside your application code and is strictly limited to JavaScript/TypeScript. You cannot use it with C# at all. For Puppeteer, the .NET community created **Puppeteer Sharp**. This is a native C# port (not a web API wrapper) that allows you to control Chromium directly from C#. and Robot Framework is keyword-driven and runs on Python. To use C# with it write custom keyword libraries in C# using tools like Remote Libraries. 
### Test runner and a Framework for automatization

In order to do automatizations with C#, or in general, there exist two concepts who depend from each other to make the task done. Test runner and automatization framework.

A **test runner** is the engine that powers an automated testing. Automatization are often called tests, because these are used to **test** the units of a program. Test runners allow to identifies test files, executes them, and reports results ensuring code works as expected across environments.

Whether testing web apps with Selenium, mobile apps with Appium, or APIs with SoapUI, a reliable test runner helps teams scale automation, reduce feedback cycles, and deliver high-quality software faster.

An automatization framework is the tool that provides the elements needed to code the script that will handle the automatization. For example, the essential classes that create an object interacts with the browser, or a method which will receive the inputs needed to be inserted in a form, or even the dependencies needed to call the classes that contain these elements. 

==**Automation frameworks rely on a test runner to execute their scripts.**== 

The test runner acts as the engine that discovers, triggers, and manages the execution of the automatizations (cases), while the automation framework provides the structure, rules, library bindings (like browser drivers), and test design patterns, it cannot start or orchestrate itself without a runner. 

And finally the programming language which acts as the glue, using the framework's libraries to write test logic and invoking the test runner to execute it.

### Visual Explanation

![[Test runner_Automatization Framework.drawio.png | 400]]

The language powers and builds the framework (e.g., Python powering Playwright or Selenium). The two-way interaction reflects how the runner triggers the framework's scripts, and the framework sends execution results back to the runner for reporting.

