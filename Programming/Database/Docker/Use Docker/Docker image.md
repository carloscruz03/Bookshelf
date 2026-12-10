- **Images, not containers:** Registries store Docker **images** (the blueprints). **Containers** are the actual running instances of those images on a server.

- **Layered tarballs:** An image is split into multiple layers. Each layer is saved as a compressed file archive (tarball).

- **JSON Manifests:** A text file describes how these layers fit together and what settings to use.

⚙️ What happens during execution?

- **Download:** When you run a container, your host downloads these file layers to its local hard drive.

- **Memory usage:** The image only touches your computer's RAM (memory) when you launch it as an active container process.
### Architecture

![[Pasted image 20260825095533.png | 500]]