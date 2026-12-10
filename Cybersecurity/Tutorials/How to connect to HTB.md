To complete HTB labs you must connect to their private network to access their labs. To do that you must use a VPN due to the distance. HTB provides a file that stores all the configuration crucial for the VPN to access the network with the exact roles you need to complete the activities.

<blockquote>This happens because when you use network tools the actions are performed by the router.</blockquote>
<h4>Steps</h4>
First touch the <b>Connect</b> button above at right. After you touch it it will show a section with the servers available to connect to:

<img src="Pasted image 20261127105057.png">

<ul>
<li>Machines is for the Cybersecurity laboratories</li>
<li>Starting Point is the same but acts as a basic point to connect</li>
<li>Sherlocks is for defensive laboratories (Blue Team)</li>
</ul>
![[Pasted image 20261127105116.png]]

Choose <b>OpenVPN</b>. <b>Pwnbox</b> is a way of accessing the laboratories but on the web, it's good and better cause you don't need to access the lab locally, but, to access it you need the VIP+ plan. In short terms: You need to pay.

![[Pasted image 20261127105145.png]]

After that you will choose the <b>TCP 443</b> protocol because it's more stable and secure. You can choose <b>UDP 1337</b>, it will be faster but may not be as stable as with TCP.

After that click download and then with that file you will connect to the machine and use the laboratory. To use the file you must first install the VPN openvpn:

```
sudo apt install openvpn
```

After that you need to locate the HTB file given to you and use the tool openvpn with it:

```
openvpn file.ovpn
```

After that you will be connected to the HTB network and can work with the laboratories. You don't need to connect again for every laboratory, just connect once and then do as many laboratories as you want:

![[Pasted image 20261127110421.png]]

