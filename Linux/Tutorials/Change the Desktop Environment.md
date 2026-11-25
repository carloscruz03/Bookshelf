First update the environment:

```
sudo apt update
```

Then upgrade the environment. There will be some moments where the installation will ask the user if he wants to proceed or no (Y/N). To avoid entering there we can add a `-y` at the end of the command so it automatically answers "yes" to any confirmation prompts:

```
sudo apt upgrade -y
```

Now that the system is clean, we proceed to install the DE (Desktop Environment):

```
sudo apt install -y task-kde-desktop
```

It will show a window explaining the user what he's installing is a DE. You hit enter to proceed with the **OK** and then select `sddm` to activate `kde plasma` as the main DE for the machine:

>**`gdm3` and `sddm` are representations of each DE for you to choose**

![](file:///C:/Users/cjjos/AppData/Local/Microsoft/Windows/Clipboard/HistoryData/%7B2E5D81BD-96B8-4465-B5F5-6BAA37650759%7D/%7B6E4F8F05-4907-42EE-9E3C-DD29A4F782D2%7D/ResourceMap/%7B769FBC19-0B5A-4BB1-B4B0-F91BD43B5CE1%7D)

After selecting `sddm` the installation will continue and when it finishes, you just need to reboot the system:

```
sudo systemctl reboot
```

When the system reboots it will upload the new DE:

![[Pasted image 20261111100951.png]]