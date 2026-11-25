#ASPNETCore

A server is a dedicated computer that provide services on behalf of clients such as ordinary desktop computers or workstation. A centralized machine where multiple clients connect to either over the internet or a local area network for a specific service such as retrieving a website, access data or an email, etc. 

A server could be dedicated to handle one of these services only. There can be a server dedicated to a website, one server for data storage and one server for email. This is a large organization model. Or a server can be configurated to handle each service in the same machine, which is what happens in smaller organizations. The configuration of the server rely on the needs of the user.

![[Working-of-Server-768.webp | 400]]

The general concept of a server is a centralized machine where many clients connect to in order to retrieve data through a service over the network. But its not entirely true. A **server** is not just a **physical computer**, a server is a **role** that a computer takes because any computer can be set up to become a server. 

These servers host web apps (computer programs that run inside a web browser) allowing users in the network to run and use them preventing the installation of a copy on their own computers. 

A server stores, sends, and receives data. In essence, it "serves" something else and exists to provide services. A computer, software program, or even a storage device may act as a server, and it may provide one service or several. Now, as previously said, servers aren't always just a physical element. Servers can be classified in many types, but for this file I'm going to short it into:
#### Physical server

A **physical server** is a computer reserved for the client to request and retrieve data. The tasks it performs are hosting data, processing complex computations, running applications that will be accesible for network users like virtual machines, database servers and serving as local file storage or physical domain controllers inside an office building. Physical servers use an Operating System (such as Windows Server, Red Hat Enterprise Linux, or Ubuntu Server) installed directly onto its hard drives. 

![[Physical-server-architecture.webp | 400]]

#### Virtual server

A **virtual server** is a software program which operates the same way like a physical server but virtualized and it feels exactly like real dedicated hardware.

These softwares rely on a special software layer called a **hypervisor** (such as VMware ESXi, Microsoft Hyper-V, or KVM). The hypervisor acts as a traffic cop. It sits on top of the physical hardware, aggregates all the virtual CPU cores and RAM gigabytes, and carves them up into distinct pools. It then hands these pools to individual "guest" virtual machines.

![[Virtual-server-architecture.webp | 400]]

Web servers are the programs that run inside those virtual servers to provide users the resources they need. 

A web server is a computer system or software that hosts websites and delivers web pages to users when requested. When you type a web address into your browser, the web server is working behind the scenes to find the right data and send it back to you. The primary role of a web server is to store, process, and deliver requested information or webpages to end users.

The role of web browsers, such as Firefox, Chrome, Edge and Brave is to find the web server on which your website data is located. Once the browser finds your server, it reads the request and processes the information.

Web servers in simple words are programs that host web application who lives inside a virtual or local hardware. Web servers can be stored inside a physical hardware. This process is called **hosting**. 

There are many types of hosting for a web server that based on your budget and needs can be applied:

**Shared hosting** 

This is the cheapest and easiest option, where your website **shares space, CPU, and RAM with hundreds of other sites** on the same physical computer. It is great for beginners and small blogs, but it can become slow if other websites on the same machine get too much traffic.

**Virtual Private Server (VPS)** 

This is a middle-ground option where a physical computer is split into several **VMs** to host web applications each. You get your own guaranteed amount of CPU and RAM that no one else can touch, giving you better speed and control, but it requires some technical skills to manage.

**Cloud hosting**

Instead of relying on just one computer, your website runs on a **giant network of multiple connected servers**. If one server crashes or gets too much traffic, another one instantly takes over, making it highly reliable and easy to scale. You also usually only pay for the exact resources you use.

**Dedicated hosting**

This is the most powerful and expensive option because **you rent an entire physical computer** all to yourself. No virtualization, no sharing, and no neighbors. Your application gets 100% of the machine's power, making it perfect for massive websites and large enterprises.

A web server can live inside **either a physical server or a virtual machine (VM)**, depending on how the infrastructure is built, though running it inside a VM (or cloud instance) is the **modern industry standard**. 


- Learn about Kestrel (the default, cross-platform web server for [ASP.NET](https://asp.net/) Core) and how it interacts with reverse proxies like IIS, Nginx, or Apache.In-process HTTP web server implementations (such as Kestrel) and reverse proxy integrations (IIS, NGINX, Apache).