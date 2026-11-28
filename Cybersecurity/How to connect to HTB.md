To complete HTB labs you must connect to their private network to access their labs. To do that you must use a VPN due to the distance. HTB provides a file that stores all the configuration crucial for the VPN to access the network with the exact roles you need to complete the activities.

<blockquote>This happens because when you use network tools the actions are performed by the router.</blockquote>
<h4>Steps</h4>

![[Pasted image 20261127105057.png]]

![[Pasted image 20261127105116.png]]

![[Pasted image 20261127105145.png]]

![[Pasted image 20261127110421.png]]

You must first install the VPN openvpn:

```
sudo apt install openvpn
```

After that you need to locate the HTB file given to you and use the tool openvpn with it:

```
openvpn file.ovpn
```

