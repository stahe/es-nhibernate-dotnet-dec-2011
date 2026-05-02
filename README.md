# Introducción al marco NHibernate para la plataforma .NET

[Introducción al marco NHibernate para la plataforma .NET (2011)](https://stahe.github.io/es-nhibernate-dotnet-dec-2011/)

Este repositorio acompaña a un curso introductorio sobre **NHibernate**, presentado como el equivalente en .NET del marco **Hibernate** de Java. El documento ofrece una visión general concisa del uso de un **ORM** (*Object Relational Mapper*) en el ecosistema .NET.

## Descripción general

Un ORM es un conjunto de bibliotecas que permite a una aplicación basada en bases de datos manipular la base de datos **sin escribir explícitamente consultas SQL** y **sin depender de las características específicas del SGBD utilizado**.

Este material sirve como una **breve introducción** a NHibernate. Para un estudio más en profundidad, el documento recomienda el siguiente libro:

- **NHibernate in Action**
- **Autor**: Pierre-Henri Kuaté
- **Editorial**: Manning
- **ISBN-13**: 978-1932394924

## Nivel y requisitos previos

En una escala de **principiante / intermedio / avanzado**, este documento se sitúa en el nivel **intermedio**.

Para comprenderlo se requieren varios requisitos previos, entre los que se incluyen:

1. **C# 2008**  
   *Aprender el lenguaje C# 3.0 con el .NET Framework 3.5*

2. **Spring IoC para .NET**  
   Introducción a los conceptos básicos de la **inversión de control (IoC)** y la **inyección de dependencias** con **Spring.NET**

El documento también incluye, al principio de algunos párrafos, referencias de lectura recomendada a estos recursos previos.

## Herramientas utilizadas

El caso práctico se basa en herramientas disponibles gratuitamente en la web, en las versiones indicadas a fecha de **diciembre de 2011**:

- **NHibernate 3.2**  
- **Spring.NET 1.3.2**  
  Utilizado aquí para bibliotecas que facilitan el uso de NHibernate  
- **log4net 1.2.10**  
  Marco de registro utilizado por NHibernate  
- **NUnit 2.5**  
  Marco de pruebas unitarias, el equivalente en .NET de JUnit
- **Controlador ADO.NET 6.4.4 para MySQL 5**

## Objetivo del curso

Este curso tiene como objetivo presentar los fundamentos de **NHibernate** en un contexto .NET, mostrando cómo simplificar el acceso a los datos mediante un enfoque orientado a objetos, al tiempo que se aprovechan herramientas complementarias de configuración, registro y pruebas.

Serge Tahé, diciembre de 2011