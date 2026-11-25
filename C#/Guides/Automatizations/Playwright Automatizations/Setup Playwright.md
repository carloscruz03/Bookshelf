Automatization frameworks rely on a test runner in order to work. Test runner are the engine where the automatization runs.  In order to create a complete automatization project, or a powerful automatization that takes advantage of useful attributes or advance on demand execution, creating a **Test Project** is the best option.

A **Test Project** is a project that integrates a Test runner with it and it's structure is focused on the creation of tests (automatizations) instead of a normal Console App. This is the standard setup for end-to-end (E2E) UI and web automation, not just unit tests. 

Test runners like MSTest or NUnit are designed to manage any type of automated test, whether it tests a single function or automates a complex, multi-step browser workflow.

If a Console App is created rather than a Test Project, you would have an entry point (`Main` method) that runs Playwright purely as a script. You would lose test runner features like test discovery, assertion reporting, parallel execution, and test fixtures (`[TestMethod]`).

# Setup Playwright project

### Step 1: Create the Test Project

First, as if it were creating a normal project, need to create first the structure. First to create the folder that will contain the project, enter this command:

```
mkdir MyTestProject
```

### Step 2: Create the structure

Then, create the project inside the folder. This will install a Test Project that will contain the test runner (the engine that will run the project):

```
MSTest project

dotnet new mstest -n PlaywrightTests  
```

```
NUnit project

dotnet new nunit -n PlaywrightTests
```

### Step 3: Install the project with the Test Runner integrated

After having the empty Test Project, need to install the proper dependency to use Playwright.

```
MS Test

dotnet add package Microsoft.Playwright.MSTest
```

```
NUnit

dotnet add package Microsoft.Playwright.NUnit
```

Finally, to setup the dependencies, enter: ```dotnet build ```. 
### Step Extra (if apply)

If for example I want to create an automatization using a browser that I don't have installed, I enter ``` pwsh bin/Debug/net8.0/playwright.ps1 install ``` so I can create my automatizations in the browser that I don't have installed. This command install binaries of chromium based browser that allow to use web browsers from playwright's framework.

Running `pwsh bin/Debug/net8.0/playwright.ps1 install` automatically downloads and sets up Playwright's own dedicated builds of **Chromium**, **Firefox**, and **WebKit** (Safari's engine)—even if you don't have Chrome, Firefox, or Safari installed on your computer.