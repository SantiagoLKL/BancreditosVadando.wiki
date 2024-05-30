# Registrar documento

|Campo|Información|
|--|--|
|Autor|@Wilson Peñaranda 18/03/2024|
|Nombre|Registrar Documento del Crédito Aprobado|
|Descripción|Cuando un crédito es aprobado, el sistema registra los datos de la solicitud, y también los datos del funcionario que lo aprobó, después el sistema envía un correo al cliente con los datos del crédito.|
|Datos Entrada|Documentos relacionados con el crédito aprobado, los datos vienen de la solicitud de crédito y con los datos del funcionario que lo aprobó.|
|Datos salida|Datos del crédito.|
|Actor|Funcionario del banco.|
|Requerimiento base|RQ04|
|Precondiciones|El crédito ha sido aprobado y se dispone de la documentación correspondiente.|
|Postcondiciones|Los documentos asociados al crédito quedan registrados en el sistema|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1.El funcionario del banco verifica que se aprueba el crédito.|  |
||2. El sistema genera el documento y se lo envía al cliente vía correo electrónico. |


# Excepciones

|Paso| Solucion |
|--|--|
|  | |