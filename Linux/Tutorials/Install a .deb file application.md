Go to the location where the .deb file is installed:

**For example:**
![[Screenshot_20261111_123922.png]]

After that use the package management tool `dpkg`. When you use higher-level tools like `apt` or `apt-get` to download software from online repositories, those tools call `dpkg` in the background to perform the actual installation:

> **Unlike `apt`, `dpkg` does not automatically download or resolve missing dependencies. If a `.deb` file requires another library that is not installed, `dpkg` will halt the installation and report an error.**

```
sudo dpkg <downloadedfile.deb>
```

>You need to use `sudo` to use `dpkg`. 