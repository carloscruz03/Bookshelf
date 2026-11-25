Docker as mentioned before, allows to deploy, run applications and shared them without having issues with the dependencies. Applications often rely on their dependencies to work, so, when they're shared people often need to install them with a `build` command. In order to avoid these problems developers use Docker so nobody have to install any dependency or SDK.

Not only that but if a project has been made in a selected version, and the other person has another version of the SDK, in order to run the shared application the developer only needs to share the `Dockerfile`. 

To setup Docker properly, there are three main elements:

- The `Dockerfile` is a blueprint, the base file containing a list of instructions which define how to build the image, when ran it will create a `DockerImage`. 

- The `DockerImage` is a read-only file that contains the operating system, libraries, and application code. Inside a `DockerImage` need to declared the proper image depending on the type of technologies an application was developed so it can use the runtime inside the image. For example, if I'm building a JavaScript application, I first need to declare a node.js image to access the runtime (the compiler) of JavaScript. 

>Remember: `DockerImage` is a blueprint, so by adding a `node.js` image, I'm not adding an image on a image, but declaring that I will work in a `node.js` image, that contains a runtime for JavaScript. Literally a virtual machine with directories, just in a lighter way.

>An image is an environment with a file structure like a normal machine or virtual machine. So, whenever going to build a file, need to define the path where everything will be installed, the dependencies, and the where the project is going to be copied.

- The `DockerContainer` will be the instance of that `DockerImage` running. The `DockerContainer` becomes the active environment of the image. In a better way to explain this, virtual machines rely on a base file that, when ran by the Virtual Machine service, it will create a running instance of that base file. This process is the same for Docker. When the docker image is ran, it will create a running instance where the project can be accessed.
