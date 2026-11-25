React, also known as React.js or ReactJS, is a tool for building UI components.

**React** is a free, open-source front-end JavaScript library used specifically for **building user interfaces (UIs)** based on components. Developed by Meta (formerly Facebook) in 2013, it allows developers to build fast, scalable, and interactive web and mobile applications. React lets you build user interfaces out of individual pieces called components. React components are JavaScript functions but components can also be classes.

React simplifies web development through three fundamental pillars:

- **Component-Based Architecture**: Interfaces are split into independent, reusable pieces of code called components. A component can be as small as a single button or as large as an entire page. 
- **Virtual DOM**: Instead of manipulating the browser’s actual Document Object Model (DOM) directly—which is slow—React creates a lightweight copy in memory. It calculates the minimal changes needed and updates only those specific parts of the real screen, maximizing performance.
- **Declarative Code**: Developers describe _what_ the UI should look like based on the current data state (==the **data** that represents the current condition of the application==. When that data changes, React automatically updates the user interface to reflect). React handles the heavy lifting of updating the browser to match that description.

### How does it works?

React creates a VIRTUAL DOM in memory, instead of manipulating the browser's DOM directly, React creates a virtual DOM in memory, where it does all the necessary manipulating, before making the changes in the browser DOM. React only changes what needs to be changed!, in simpler words it finds out what changes have been made, and changes **only** what needs to be changed. 
### How to use React

**Note: To use React in production, you need npm which is included with [Node.js](https://nodejs.org/). Also, you need to set up a React Environment, and choose a build tool.**

First need to have Node.js installed. After having Node.js installed, then can start creating a React application by choosing a build tool. A build tool is a

We will use the [Vite](https://vite.dev/) build tool in this tutorial.

Run this command to install Vite:

npm install -g create-vite

If the installation was a success, you will get a result like this:

added 1 package in 649ms

---

## Create a React Application

Run this command to create a React application named `my-react-app`:

npm create vite@latest my-react-app -- --template react

If you get this message, just press `y` and press `Enter` to continue:

Need to install the following packages:  
create-vite@9.0.7  
Ok to proceed? (y)

Next, you might get this message, just press `Enter` to continue:

  
> npx  
> create-vite my-react-app --template react  
  
|  
*  Install with npm and start now?  
|  > Yes /   No  
-

If the creation was a success, you will get a result like this:

---

  
VITE v8.0.15 ready in 262 ms  
  
→ Local:    http://localhost:5173/  
→ Network: use --host to expose  
→ press h + enter to show help  
  

A new browser window will pop up with your newly created React App! If not, open your browser and type `localhost:5173` in the address bar.