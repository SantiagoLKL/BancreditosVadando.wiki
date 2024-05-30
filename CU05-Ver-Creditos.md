# Ver creditos

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Ver creditos|
|Descripción| El sistema muestra los créditos correspondientes si el que los solicita es un cliente o un funcionario. un cliente únicamente puede ver los creditos que tiene activos y puede buscar un crédito en especifico(que este activo) con el numero de radicado. mientras que el funcionario puede ver los creditos que tiene asignados sin importar el estado actual , y puede filtrarlos con varios criterios, ya sea solo los activos, terminados o cancelados, por identificacion del cliente o numero de radicado. |
|Datos entrada|Rol, Id cliente, Id funcionario, estado, numero radicado|
|Datos salida|Creditos(en lista)|
|Actor|Funcionario, Cliente|
|Requerimiento base|RQ06, RQ07|
|Precondiciones|Que ya hayan creditos en el sistema|
|Postcondiciones|se mostraran los créditos basados en los diferentes criterios, para su visualización individual|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El usuario (cliente o el funcionario) Solicita ver los creditos , con los criterios preferidos (dependiendo de si es cliente o funcionario)|  |
|| 2. El sistema busca los creditos basado en los criterios si hay|
|| 3. El sistema muestra una lista de los creditos que encontro, con una opcion de ver mas informacion de cada credito individual|
|4. El usuario decide ver mas informacion de un crédito especifico||
||5. el sistema muestra los datos de el credito (CU12)|

# Excepciones

|Paso| Solucion |
|--|--|
| Datos erroneos de los filtros | Generar un mensaje en un popup |