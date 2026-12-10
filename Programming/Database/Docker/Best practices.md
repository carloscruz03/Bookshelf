### 1) Docker files aren't Virtual Machines

Virtual Machines are environment designed to be a fully editable environment a full operating system with multiple background services like systemd, cron, sshd, and the capacity to install applications and create and edit files. Virtual Machines are stateful (they keep a record of all of the activity of the user) and long-running.

It is considered an anti-pattern to treat a Dockerfile like a Virtual Machine (VM). Like installing applications, web servers or files inside it. Even developing a project inside it. Anybody can, but it isn't a good practice.

The industry standard and best practice is to **copy the project structure inside it** or **build it within the container** (not install the dependencies inside the computer, but inside the isolated environment of the Docker container) and follow the "one process per container" philosophy. Which means that a Docker container stores only one application.

Docker Containers are designed to isolate and run a **single process**, like a web server, a database, or a script. They are meant to be ephemeral (disposable) and lightweight.

### 2) 