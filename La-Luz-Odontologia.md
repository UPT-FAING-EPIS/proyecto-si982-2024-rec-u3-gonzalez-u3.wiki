# Introducción

## 1.1. Propósito

Este documento define la visión del sistema web para la gestión de atenciones en el área de odontología de una clínica. El propósito es mejorar la administración de los datos de los pacientes, optimizar la programación de citas y garantizar un registro digital seguro y accesible de las historias clínicas.

## 1.2. Alcance

El sistema permitirá a los odontólogos y personal administrativo registrar y gestionar la información de los pacientes, programar atenciones, consultar antecedentes médicos y generar reportes mensuales de consultas. Se implementará con tecnología ASP.NET bajo el patrón MVC y utilizará SQL Server como base de datos. Estará disponible para su uso en estaciones de trabajo dentro de la clínica con acceso seguro.

## 1.3. Definiciones, Siglas y Abreviaturas

- **C#**: Es un lenguaje de programación multiparadigma desarrollado y estandarizado por la empresa Microsoft como parte de su plataforma .NET, que después fue aprobado como un estándar por la ECMA e ISO. C# es uno de los lenguajes de programación diseñados para la infraestructura de lenguaje común.
- **SQL**: Por sus siglas en inglés significa Lenguaje de Consulta Estructurada (Structured Query Language), es un lenguaje de programación diseñado para actualizar, obtener, y calcular información en bases de datos relacionales.
- **UML**: Unified Modeling Language, por sus siglas en inglés, la cual traduce Lenguaje Unificado de Modelado.
- **HTML**: HyperText Markup Language, por sus siglas en inglés, es un lenguaje basado en etiquetas usado en el desarrollo web el cual brinda un estándar para la definición de la estructura y para la definición de contenido de la página web como: texto, imágenes y videos.

## 1.4. Referencias

- Glosario
- RUP (Rational Unified Process)
- Diagrama de casos de uso

## 1.5. Visión General

Este documento consta de 9 secciones. La sección 1 muestra la introducción donde se proporciona una visión general acerca del propósito y alcance. En la sección 2 se brinda el posicionamiento, donde se menciona la oportunidad de negocio, el problema que este proyecto soluciona. En la sección 3 se puede encontrar descripciones de la parte interesada y del usuario. En la sección 4 tenemos la visión general del producto donde se ofrece una vista de alto nivel de las capacidades del producto. En la sección 5 se brindan las características del producto. En la sección 6 las restricciones como de diseño, externas, requisitos operativos, etc. En la sección 7 están los rangos de calidad relativos al rendimiento, solidez, tolerancia a fallos, la usabilidad, entre otros. En la sección 8 se encuentra precedencia y prioridad de las diferentes características del sistema. Por último, en la sección 9 se tienen otros requisitos del producto, como son los requisitos de hardware o plataforma.

# Posicionamiento

## 2.1. Oportunidad de negocio

Actualmente, muchas clínicas odontológicas carecen de un sistema digital eficiente para la gestión de pacientes y consultas, lo que genera retrasos y errores en la atención. Este sistema cubrirá esta necesidad mediante una solución moderna y accesible.

## 2.2. Definición del problema

El problema de:
El proceso de gestión en muchas clínicas odontológicas sigue siendo manual o poco eficiente, lo que dificulta la administración de información, genera errores en el agendamiento de citas y limita el acceso a los historiales clínicos.

Que afecta a:
Los odontólogos, el personal administrativo y los pacientes, quienes experimentan dificultades en la gestión de sus datos, retrasos en la atención y riesgo de pérdida de información médica.

El impacto de ello es:
- Falta de un registro centralizado de historias clínicas.
- Dificultades en la programación de citas y gestión de tiempos.
- Riesgo de pérdida de información médica en formatos físicos.
- Falta de acceso inmediato a reportes e información clave.

Una solución exitosa sería:
Un sistema web que permita digitalizar la gestión de pacientes, agilizar la programación de citas y proporcionar un acceso seguro y rápido a la información médica, mejorando la eficiencia operativa y la calidad del servicio odontológico.

# Descripción de los interesados y usuarios

## 3.1. Resumen de los interesados

- **Administradores de la clínica**: Gestionan el funcionamiento del sistema.
- **Odontólogos**: Usan el sistema para registrar y consultar información médica.
- **Pacientes**: Interactúan con el sistema para agendar citas y consultar su historial clínico.

## 3.2. Resumen de los usuarios

- **Personal administrativo**: Encargado de la gestión de datos y reportes.
- **Odontólogos**: Principales usuarios del sistema para el seguimiento de tratamientos.
- **Pacientes**: Usuarios con acceso limitado para consultas de citas y datos personales.

## 3.3. Entorno de usuario

El sistema será accesible mediante navegadores web compatibles y dispositivos conectados a la red de la clínica. Contará con una interfaz intuitiva para facilitar su uso.
