# Ver credito

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Ver credito|
|Descripción| El sistema muestra la informacion completa de un credito en especifico, mostrando el credito , el cliente tiene la opcion de continuar para realizar el pago, y el funcionario puede hacer cambios de la informacion del mismo|
|Datos entrada|Numero de credito|
|Datos salida|Numero credito, Informacion del cliente (todo lo que diligencio en el formulario de solicitud CU01), monto total , monto restantes , numero de cuotas total , numero de cuotas restantes, valor siguiente cuota, interes  |
|Actor|Funcionario, Cliente|
|Requerimiento base|RQ06, RQ07|
|Precondiciones|Que ya hayan creditos en el sistema , que el usuario haya seleccionado uno en especifico |
|Postcondiciones|El cliente puede entrar al flujo de pago de cuota desde la visualizacion de credito|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El usuario (cliente o el funcionario) Solicita ve un crédito especificado , despues de haber visto la lista de créditos (CU05)|  |
|| 2. El sistema obtiene la informacion del credito|
|| 3. El sistema muestra la informacion del credito, mas opciones adicionales dependiendo del tipo de usuario|

# Excepciones

|Paso| Solucion |
|--|--|
|Error en la persistencia de datos | Generar un mensaje en un popup |