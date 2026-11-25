### Step zero

In order to create a dotnet project need to have .NET SDK (Software Development Kit). How to know? Enter the next command in the CLI:

```
dotnet --version
```

If the result provides the version of .NET, then it is installed. If not, then download the official installation script Invoke-WebRequest -Uri:

```
"https://dot.net" -OutFile "dotnet-install.ps1" 
```

 Then run the script to install the latest LTS SDK (e.g., .NET 8 or .NET 10 depending on support):

```
./dotnet-install.ps1 -Channel LTS 
```

And finally remove the installer script file when finished :```

```
Remove-Item "dotnet-install.ps1"
```

### Step 1: Create the Project Structure

First create the folder that will contain the project:

```
mkdir MyNewApp 
```

Then enter on it to create the files of the project:

```
cd MyNewApp
```

### Step 2: Create the project files

The command to create the application will vary based on the type of application:

- **Empty Solution**: `dotnet new sln -n MySolutionName` (if the project requires multiple layers)

- **Console App**: `dotnet new console`
- **Web API**: `dotnet new webapi`
- **MVC Web App**: `dotnet new mvc` (web application)
- **Class Library**: `dotnet new classlib`

By default, the CLI will name the project after your current directory. To specify a different name or output location, use the `-n` flag and then add the name of the project (e.g., `dotnet new console -n MyCustomName`).

- Use **`-n`** when you want to name the C# project/assembly specifically (e.g., `dotnet new console -n MyProject`).
- Use **`-o`** when you want to control exactly where the files are written on your hard drive (e.g., `dotnet new console -o ./src/MyProject`).

These commands will create everything, from the solution, to the main class.

Each project will take the version of the .NET SDK installed.