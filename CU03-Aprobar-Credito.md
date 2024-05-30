# Aprobar credito
|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Aprobar credito|
|Descripción|El Funcionario va a poder ver la lista de créditos pendientes a aprobar , en orden del mas antiguo al mas reciente. seleccionando una solicitud va a aparecer la información diligenciada por parte del cliente ,y si aprueba la información en la solicitud, la cuota (en caso de haber ya el cliente tener créditos, la suma de las cuotas para cada mes) no excede el valor del 70% de el ingreso del cliente, el funcionario puede aprobar el crédito solicitado |
|Datos entrada|No.Documento; nombre completo; apellido completo; dirección; número de celular; correo electrónico; salario mensual; tipo de crédito a solicitar; No.Cuotas. |
|Datos salida|Aprobacion, mensaje|
|Actor|Funcionario|
|Requerimiento base|RQ03|
|Precondiciones|que hayan solicitudes de credito , pendientes a aprobar (CU01)|
|Postcondiciones|El funcionario que la aprobo queda registrado en el credito aprobado|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El Funcionario pide lista de créditos pendientes de aprobación |  |
|| 2. El sistema le muestra una lista de las solicitudes pendientes a aprobación , en orden del mas antiguo al mas reciente|
|3. El Funcionario  selecciona una solicitud| |
|| 4. El sistema muestra la información de la solicitud diligenciada por el cliente|
|5. el funcionario valida la información del crédito y solicita el valor de la primera cuota||
||6. el sistema calcula el valor de una cuota (CU11)|
|7. el funcionario compara el valor de la cuota con los otros créditos del cliente(si los tiene) y con sus ingresos, si todo esta en orden aprueba el credito||
||8. el sistema recibe la aprobacion y manda a generar el documento (CU04)|

# Excepciones

|Paso| Solucion |
|--|--|
| El sistema no tiene solicitudes pendientes de aprobación| Generar un mensaje en un popup |
