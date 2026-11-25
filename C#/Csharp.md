#C

![[Pasted image 20261027160631.png]]

C# es un lenguaje de programación creado por Microsoft en el año 2000 como parte de su plataforma .NET un Framework diseñado para desarrollar sistemas para el ecosistema de Microsoft. Se creó originalmente para competir con Java y se llamaba J++. Este lenguaje es de la familia C y es orientado a objetos.

**C# está diseñado para la plataforma .NET de Microsoft** pero puede permitir escribir programas para otras plataformas como **Unix, Android, iOS, Windows Phone, Mac OS y GNU/Linux**.

C# se utiliza para distintas aplicaciones, ya sea la creación de API, páginas web, hacer  aplicaciones de escritorio, en consola o con interfaz gráfica usando [WinForms](https://en.wikipedia.org/wiki/Windows_Forms), [WPF](https://en.wikipedia.org/wiki/Windows_Presentation_Foundation), [UWP](https://en.wikipedia.org/wiki/Universal_Windows_Platform), videojuegos con unity, sistemas embebidos, etc. 
### ¿Cuáles son las ventajas de usar C#?

Con C# y .NET se crean aplicaciones y soluciones de software sólidas de forma fácil. De esta manera, ya que C# está diseñado para usarse sobre el Framework .NET, este se basa en el mismo paradigma y lo hace posible gracias a las siguientes características y ventajas que C# tiene sobre sus predecesores y competidores:

==Sencillez==: C# busca una sintaxis sencilla e intuitiva, eliminando además elementos algo controvertidos que C++ ofrece, como la herencia múltiple o las macros.

Modernidad: Incorpora de forma fácil elementos de diferentes lenguajes que han sido muy útiles a lo largo de los años para el desarrollo de aplicaciones software.

Seguridad: C# cuenta con seguridad de tipos, es decir, incorpora un mecanismo para asegurar que los accesos a tipos de datos se lleven a cabo de forma correcta. Además, los tipos aceptan valores NULL ofreciendo protección ante variables que no hacen referencia a objetos asignados.
Sistemas de tipos unificados: C# es un lenguaje fuertemente “tipado” dado que todas las variables y constantes tienen un tipo. Y todos los datos que obtenemos al programar se guardan para su posterior uso.

Versionado: El framework dispone de actualizaciones y mejora continua, permitiendo crear versiones evitando que se produzcan errores complicados de detectar.

Compatibilidad: C# trata de mantener una sintaxis muy parecida a la de C, C++, Java y otros lenguajes. Ello facilita la migración y el trabajo de los desarrolladores que están familiarizados con otros lenguajes.

using System;

  

namespace ConsoleCreatures

{

  class Program

  {

    public static void Main()

    {

      //In this program I will create a console creature for course purpose.

      Console.WriteLine(" .-. ");

      Console.WriteLine("(o o)");

      Console.WriteLine("| O |");

      Console.WriteLine("|   |");

      Console.WriteLine("'~~~'");

  

      Console.WriteLine("Alberto");

     }

  }

}