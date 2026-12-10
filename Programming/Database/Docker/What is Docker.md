Docker is a platform which provides a way to develop, deploy and run applications without needing to install all the dependencies that a project would need, the SDK's (Software Development Kit), Frameworks, etc. When a project relies on Docker, the person who is going to use the application only needs the person that created the application inside a docker image, to pass it to him so then, with Docker installed of course, run the application without needing to install nothing.

Docker not only allows a clean way to run applications, but a clean way to deploy them to deploy web services. These services are servers (computers, literal computers running a Linux distro) that are shared to the people who want to deploy an application. 

>Deploy an application means to upload an application, depending if it's a backend project,(like an api), or a frontend project (like a website) making it accesible to people in the internet by pasting in the browser the domain path given by the service provider. If it's a backend project, it will allow a frontend to access the api. 

Sometimes, some services doesn't have a native compatibility with some languages. For example, services like `Render` natively supports `Node.js`, `Python`, `Ruby`, `Go`, `Rust`, and `Elixir`. It means that `Render` has integrated a runtime for each of those languages. If an application is developed in one of those technologies, Docker is unnecessary. 

Now, if the application for example an API is made in C#, then Docker is necessary. Because `Render` doesn't support .NET (C#) a bridge needs to exist so `Render` can understand the project. That bridge will be a `Dockerfile`, who will create a `DockerImage` and finally it will create, while the `DockerImage` is running, a `Docker Container`. 

The `Docker Container` will run the application inside the image, which means that the project will work as if it were locally.

With Docker, the container image can be sent to a test environment, run tests, and then deploy the same image to production. This streamlines the process and ensures consistency across environments.

Docker provides a way to develop applications and run them in a clean way. Then deploy them without depending on native compatibility. But it also allows a way to connect multiple applications inside a `DockerImage`. This can help to implement a microservices architecture.

In order to orchestrate many applications inside a `DockerImage`, is imprescindible to use `Docker Compose`. `Docker Compose` is a file that provides a way to connect multiple images in order to have a unique workflow **composed** on various `Docker Images`. 

>The extension of the `Docker Compose` file is `.yaml`. 

So, as I've seen, Docker provides a way to work more easily with applications, deploy them and orchestrate them.

### Docker's architecture (under the hood process)

Docker relies on an architecture of three components:

- #### 1) Client 
	**Docker works with the Client-Server architecture.** Which means that there will be a server, that using a Rest API will be waiting for the incoming commands from the **Client**. The **Client** is not an special tool, or component. The **Client** is any way where the users can interface with the applications server which the application relies on, in this case the user can interact using the Terminal.
- #### 2) Host
	Because Docker is built to work natively in Linux, a virtual machine is added when installed in Windows. For Windows, the `Docker Host`  is the virtual machine that runs the whole docker environment. The virtual machine is **Windows Subsystem for Linux (WSL 2)**. ==If Docker is installed on Linux, the Host becomes the machine running Linux.==
	- ##### 2.5) Dockerd
		Docker's runtime, `Dockerd`, is the docker's runtime (the responsible for executing the commands the come from the Client) that uses an integrated REST Api who receives the commands from the Client and executes them.
- #### 3) Registry
	`Docker Hub` is the default docker registry. A registry is the space where the `Docker Images` are stored. When the user enters "docker pull" or "docker run", the command goes though the REST Api, then to the `Docker runtime`, and then `Docker runtime` checks the registry to find the image specified. `Docker Hub` is not the only registry available. Some teams often use private registries like Amazon ECR or JFrog Artifactory, someone can even run his own private registry for example: Harbor, JFrog Artifactory, GitLab Container registry.
	
	>The `Registry` is not a place in memory, this is a space where the `DockerImages` are stored. The images aren't a file saved in memory, but many folder that represent one of the many layers that compose an image, stored, in the virtual machine (WSL 2).
#### Representation

![[docker-architecture.webp | 700]]
