# Welcome to the CSharp.DanielArana.Fanalca wiki!

Se crea un proyecto API en C# .net core 5 desde Visual Studio 2022 con una base de datos SQL Server 2019.

## **Base de datos**
Se crean las tablas para la creacion de de un Empleado estas con sus respectivas llaves y relaciones
Tablas:
* Area
* SubArea
* Employee
* DocumentType
* Users -> Esta tabla esta dedicada al usuario que va tener permisos para utilizar la API autenticacion con JWT

## **Proyecto C#**
* Se crea un proyecto API Core 5 con swagger 
* Se realizar los respetivos CRUD en cada una de las tablas 
* Se Utiliza EF en las tablas Area,SubArea y Employee
* Se Utiliza SP en la tabla DocumentType
* Se Utiliza SP en la autenticacion del usuario
* Se realiza el Proyecto con arquitectura en Capas e inyeccion de dependencias

## ** Carpeta DB**
Se adiciona al proyecto una carpeta con el Bak de la base de datos y los script de las tablas y sp

***

Se prueba los metods en Postman y en el mismo Swagger

Por falta de tiempo me falto la integracion con Angular 
 