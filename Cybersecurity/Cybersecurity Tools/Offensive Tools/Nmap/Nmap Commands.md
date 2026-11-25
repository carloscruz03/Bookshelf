#Tools

>The order of parameters in an Nmap command generally does not affect how they activate. Nmap parses all arguments before initiating the execution phase, meaning a command like `nmap -sV -Pn 192.168.1.1` will behave exactly the same way as `nmap -Pn -sV 192.168.1.1`.

### Identification
#### Identify the Operative System 

```nmap
nmap -O IP_Direction
```

### Ports

#### Scan the 100 most common ports in the device

```
nmap -F IP_Direction
```
#### Scan a specific port 

```
nmap -p <port-number> IP_Direction
```

### Firewall

