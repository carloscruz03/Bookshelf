Que hay que hacer:

Elaborar un reporte de ordenes de compra con totales, conectado a la BD Sample de Derby

Que se pide:

1) Un sistemas de reportes de ordenes de compra

2) Una base de datos. Puede ser mysql, o una llamada **`sample`** en Apache Derby (la que se pide). Apache Derby es una base de datos que se puede integrar con netbeans. Asi que por lo que veo, tendre que descargar algun motor liviano de base de datos llamado apache derby, integrarlo con mi proyecto, y ahi hacer las tablas y usuarios. Luego, agarrar y crear el procedimiento de crear el objeto compra, donde se guardan todos los elementos que el usuario elige, se restan de la bd, y se imprimen en jasper. O directamente se realiza todo ese proceso haciendo que el usuario escoga elementos de la bd. 

3) Una aplicacion Java, que haga crud de elementos de compra, y guarde usuarios.

4) Cada usuario entra a la aplicacion, elije productos, y se guarda lo que el usuario compro en un objeto carrito. Luego, las propiedades del objeto carrito se agregan y se printeean en el jasperreporter.

Como hay que hacerlo? 

El proyecto tiene 3 partes fundamentales:

1 - La BD
2- JasperReports
3 - El sistema Java que opera toda la logica

Lo primero sera crear un proyecto de java, correspondientemente al tipo de bd que es Apache Derby. Lo siguiente seria realizar las conexiones para poder tener todo el "puente" listo. Por ultimo seria instalar jasper y hacer que la base se conecten a ellos.

Avance (dos horas despues)

La base de datos ya fue creada e integrada dentro del proyecto.
Faltan crear las tablas, cruds, y login

Luego de tener todo eso, agregare jasper.