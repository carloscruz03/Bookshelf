<h3>Nmap commands</h3>
The order of parameters in an Nmap command generally does not affect how they activate. 

Nmap parses all arguments before initiating the execution phase, meaning a command like `nmap -sV -Pn 192.168.1.1` will behave exactly the same way as `nmap -Pn -sV 192.168.1.1`.

<hr>
<h3>Identify the Operative System </h3>
Scan the machine to identify the operative system.

```
nmap -O IP_Direction
```
<h3>Ports</h3>
Scan the 100 most common ports in the device

```
nmap -F IP_Direction
```
<h3>Scan a specific port</h3>
Gets to the machine and scan the device to find a port.

```
nmap -p <port-number> IP_Direction
```

<h3>Runs service detection</h3>
```
nmap -sV IP_Direction
```
<h3>Firewall</h3>

