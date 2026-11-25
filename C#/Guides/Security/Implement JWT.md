Technology: Keycloak framework

# Steps

### Download the keycloak docker image

The first thing I did was go to the official site of Keycloak and in the root directory install the docker image:

```c#
docker run -p 127.0.0.1:8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.7.1 start-dev
```

Then it ran the container itself. I entered:

```c#
docker ps
```

To see if the container was up, which it was:

```
PS C:\Users\cjjos> docker ps
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS      

*THIS ONE*
35386b11aab1   quay.io/keycloak/keycloak:26.7.1      "/opt/keycloak/bin/k…"   8 minutes ago   Up 8 minutes   127.0.0.1:8080->8080/tcp                                                                                                                                                                 jolly_rhodes
edcde4818f2e   securemedicationgateway:dev           "dotnet --roll-forwa…"   4 hours ago     Up 4 hours     0.0.0.0:5050->8080/tcp, 0.0.0.0:57245->8080/tcp, [::]:5050->8080/tcp, [::]:57245->8080/tcp, 0.0.0.0:57246->8081/tcp, [::]:57246->8081/tcp, 0.0.0.0:5021->8082/tcp, [::]:5021->8082/tcp   dockercompose7818300560157842878-securemedication.gateway-1
8378067f60b1   securemedicationshoppingcartapi:dev   "dotnet --roll-forwa…"   4 hours ago     Up 4 hours     0.0.0.0:5023->8080/tcp, 0.0.0.0:57249->8080/tcp, [::]:5023->8080/tcp, [::]:57249->8080/tcp, 0.0.0.0:57250->8081/tcp, [::]:57250->8081/tcp, 0.0.0.0:5014->8082/tcp, [::]:5014->8082/tcp   dockercompose7818300560157842878-securemedication.shoppingcart.api-1
acc22437cb4b   securemedicationusersapi:dev          "dotnet --roll-forwa…"   4 hours ago     Up 4 hours     0.0.0.0:57252->8080/tcp, [::]:57252->8080/tcp, 0.0.0.0:57253->8081/tcp, [::]:57253->8081/tcp, 0.0.0.0:5200->8082/tcp, [::]:5200->8082/tcp, 0.0.0.0:5100->8084/tcp, [::]:5100->8084/tcp   dockercompose7818300560157842878-securemedication.users.api-1
0a8eb7c15c78   securemedicationmedicinesapi:dev      "dotnet --roll-forwa…"   4 hours ago     Up 4 hours     0.0.0.0:5090->8080/tcp, 0.0.0.0:57248->8080/tcp, [::]:5090->8080/tcp, [::]:57248->8080/tcp, 0.0.0.0:57247->8081/tcp, [::]:57247->8081/tcp, 0.0.0.0:5061->8082/tcp, [::]:5061->8082/tcp   dockercompose7818300560157842878-securemedication.medicines.api-1
```

So, as I see that the container is up and running in the 127.0.0.1:8080. So I went to the browser and entered the path:

```
http://127.0.0.1:8080
```

Which lead me to:

```
http://127.0.0.1:8080/admin/master/console/
```

![[Pasted image 20260814130834.png]]

After it I went to change the credentials
### Add the image to the render.yaml
### Setup the imagen and configurate it to avoid these warnings:
#### Warnings

When shifting the containerized Keycloak image toward production, you need to alter how you run the image:

- **Use a Persistent Database:** By default, development mode uses an embedded H2 database that loses all data when the container stops. You should connect Keycloak to an external database like PostgreSQL.
- **Build an Optimized Image:** Keycloak encourages a two-stage approach. You run a `build` step to lock in your database vendor, features, and providers, and then a `start` step to run it quickly.
- **Enable HTTPS:** Production mode will fail to start unless you provide valid SSL/TLS certificates. 
- Switch to a production ready database such as PostgreSQL.
- Configure SSL with your own certificates.
- Switch the admin password to a more secure password.
### Configurate the Program.cs and appsettings.json

