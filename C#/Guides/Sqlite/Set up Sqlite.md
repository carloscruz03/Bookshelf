The first step is to go to the [SQLITE WEBSITE](https://www.sqlite.org/download.html) and install the option that corresponds to the current OS:

![[Pasted image 20261023213746.png]]

Then extract the `.zip` at the root directory of the project, normally the source folder or inside a `Data` folder to apply N-layer patter design:

![[Pasted image 20261023213946.png]]

Now, using the terminal we go to the directory where we extracted the file and write **`.\sqlite3`**:\

>Al obligarte a escribir `.\nombre_del_archivo`, le confirmas a PowerShell de forma explícita que confías en ese programa y que intencionalmente quieres correr el archivo que está ahí. [[1](https://superuser.com/questions/1373012/avoid-dot-backslash-windows-10-powershell)]- **El punto (`.`)**: Representa la **carpeta actual** en la que te encuentras ubicado.

- **La barra (`\`)**: Es el separador de directorios en Windows.

- **Juntos (`.\`)**: Le indican a PowerShell: _"Busca y ejecuta este archivo específicamente dentro de este directorio en el que estoy parado ahora"_. [[1](https://learn.microsoft.com/en-us/powershell/scripting/samples/managing-current-location?view=powershell-7.6), [2](https://www.certlibrary.com/blog/getting-started-with-windows-powershell-paths/), [3](https://www.reddit.com/r/PowerShell/comments/z2fqgg/why_powershell_uses_the_back_slash_for_file_paths/)]

¿Por qué PowerShell lo exige?

A diferencia de CMD o de sistemas operativos antiguos, **PowerShell no ejecuta programas desde el directorio actual por defecto**.

![[Pasted image 20261023214603.png]]

After doing all of that we are using the current sqlite3 database. To not use the default database and configurations and use ours we create a new database. To create our own database we write the name of the database with the `.db` extension along with the `.\sqlite` command `.exe` activation command:

![[Pasted image 20261023215246.png]]

And now we are using our own database.