#Uniquefeature 

In C# there are logic structures named Namespaces which are used to organize classes, group related classes, interfaces, structures, and other data types. Namespaces are just as they're name imply, a space with name in the scope of a code file where a class can be found related or not to the Namespace. If there are two classes with the same name that would cause an error unless they have different Namespaces, because Namespaces are just, as their name imply, just **an space with a name that groups related classes, interfaces, structures, and other data types** and different namespaces will be different groups.

They are useful to avoid name collisions; for example, if you have two classes called `Timer`, one in the Namespace `System.Threading` and another in `System.Timers`, the namespace is the unique path that allows the compiler to know exactly which one you are referring to without confusing them. Aunque en muchos lenguajes (como PHP con el estándar PSR-4 o Java con sus paquetes) se acostumbra que el namespace coincida con la estructura de carpetas para facilitar la carga automática de archivos, esto es una convención, no una regla física del lenguaje. Puedes tener un archivo en una carpeta llamada Modelos y que su namespace sea Sistema\Core. 

`But how does all of this happen? Are they a space in memory where the classes are located?`

No, it's just a **logical abstraction** (a logical configuration, abstraction because it's a simplified process) defined by the language and managed by the compiler; they have no physical existence in the computer's memory (RAM not SSD/HDD) or in the project structure, in a folder for example. This "space" is not a location where data is stored, but rather a **scope with a name** (un ámbito para el archivo o para determinar una ubicación de una serie de clases o structs) that exists only while writing code and while the compiler is reading it. 

The Namespaces entire job happens during compilation: the compiler uses the namespace as a mechanism to determine exactly which class are referring to, effectively acting as a Minecraft target to resolve identity. 

 It works like a mailing system. It's like having two friends named **John**, but one lives in **New York** and one lives in **London**.. When somebody is writing code (the letter), they just say " for John." The compiler’s job is to look at the "Namespace" (the city) to figure out which John people mean.

The "namespace" does not occupy memory, it does not exist as a physical folder, and it has no impact on runtime performance. It is strictly a language element used to provide a unique identity to your types before the program ever starts running. Namespaces are not memory spaces. They do not occupy RAM, do not affect performance, and do not exist during program execution. They are strictly a compiler tool.

Elements are not linked if they are in different namespaces. To interact with them, the following must be done:

- **To consume a namespace:** At the top of a code file, the `using` directive is written (for example, `using System.Collections.Generic;`). This instructs the compiler that when it finds a class name like `List`, it should look for its definition within that specific namespace.

- **To declare a namespace:** Your own code is grouped by declaring the container. Traditionally, a block was used (e.g., `namespace MyApp { class MyClass {} }`).

- **File-Scoped Namespace method:** In modern versions of C# (C# 10+), file-scoped declarations are used (`namespace MyApp;` at the beginning of the document) to avoid additional indentation; this applies the namespace to the entire file in a flat manner.

**Key Data**

In modern versions of .NET (.NET 6 and onwards), there is a feature called **Implicit Usings**. The compiler automatically injects the most common namespaces (such as `System`, `System.Linq`, `System.Collections.Generic`) globally and hidden at the time of compilation, so it is no longer necessary to write them manually at the top of every `.cs` file.

Aunque el lenguaje te permita ponerlo donde quieras, la mayoría de los programadores lo alinean con las carpetas por orden mental. Si tu namespace es App\Models, lo lógico es que el archivo esté en una carpeta llamada Models, pero es por convención, no por obligación técnico.

### Example


Here there are two classes, two code files that involve their own logic. To use them is needed to call the namespace they both have to access the classes.

![[Pasted image 20260407223835.png]]

![[Pasted image 20260407223904.png]]
In order to use Mapper and GeoPoint in the Main class I need to import the namespaces that they are using. It will give a conection in the group both classes exist:

![[Pasted image 20260407223758.png]]

Result:

![[Pasted image 20260407223731.png]]