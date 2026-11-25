To use Docker, need to meet some steps in order to use it in an appropriate way with an application.
### First step: Docker file

First need to create the Docker file, choose a clean, proper path (folder) to create the file. To create a Docker file first need to create a file with no extension named: ```Dockerfile```:

In Powershell (not in the normal CMD), need to enter:

```
New-Item Dockerfile
```

>`New-Item` is the native Windows command to create elements of any kind. There is a way to use this command without writing `New-Item`, just need to write `ni`.

This will create a `Dockerfile` file in the chosen path:

![[{85827AC2-781E-4ACB-80E5-D53BA5F6DE0A}.png]]
### Second step: Build the file

Now that the base has been built. It's optimal to write the instruction that will create the [[Docker image]]. The instructions for building a Docker file can be found here: [[Docker File Instructions]].
##### Demonstration example

```dockerfile
#foundational image with the correct runtime
FROM python:3.13 
#path where the application will exist
WORKDIR /usr/local/app

# Install the application dependencies
#the file is taking a .txt file from the project, and copying it into the root folder (that's why the "./", it means root folder).
COPY requirements.txt ./
#this comand tells docker to install the dependencies inside requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copies all the code inside the src folder into the src folder of the image which is ./src

#Clarification: Write "./src" instead of "src" purely as a **readability convention** to explicitly signal that the target location is relative to the current working directory ("./")
COPY src ./src
#the port where the docker container will listen so the application can be accessed. This is not the port of the python api, but the port of the host to access the python api.
EXPOSE 8080

# Creates a new user named: "app" so the container doesn't run as the root user
# By default, Docker runs containers as `root`. If an attacker compromises an application running as `root`, they gain administrative control inside the container, making it far easier to access sensitive files or potentially escape to the host machine. Switching to a limited user enforces the principle of least privilege, restricting what an attacker can do if your application is exploited.
RUN useradd app
USER app

#This is a command sent to the internal terminal so it can activate the python api. This is necessary to wake up the uvicorn web server.
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

>The `app` user does not exist only at runtime—`RUN useradd app` bakes the user account permanently into the image's filesystem (inside `/etc/passwd`).
>
>An attacker who hacks the container **cannot** simply switch to `root`. On Linux, switching accounts using commands like `su` or `sudo` requires either knowing the `root` password or having explicit permissions configured in the system. 
>
>The `app` user is created without a password and has no administrative rights.
### Third step: Create the image

Now that the file has been created, now need to build it to create the image. To build the project go to the source directory and execute:

```c
docker build --tag "image_name"
```

>The `--tag "image_name"` allows to name the just born image.

