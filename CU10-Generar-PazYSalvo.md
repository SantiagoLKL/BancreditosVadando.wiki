# Generar paz y salvo

|Campo|Información|
|--|--|
|Autor|@Wilson Peñaranda 18/03/2024|
|Nombre| Generar Paz y Salvo|
|Descripción| Una vez cliente realice el pago total del crédito, el sistema genera un documento de paz y salvo para créditos pagados en su totalidad.|
|Datos Entrada|No.Crédito.|
|Datos Salida|Documento de paz y salvo generado.|
|Actor| Sistema|
|Requerimiento base| RQ08|
|Precondiciones|El cliente ha pagado la totalidad del crédito y no tiene deudas pendientes con el banco.|
|Postcondiciones|Se genera un documento de Paz y Salvo que confirma que el cliente ha saldado su deuda con el banco.|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
||1. El sistema verifica que el crédito esté pago en su totalidad y no tenga deudas pendientes. |
||2. El sistema genera un documento de Paz y Salvo para el cliente confirmando que no tiene deudas pendiente con el banco.|
||3. El sistema envía el documento de Paz y Salvo automáticamente al cliente por correo electrónico y lo muestra en su cuenta en línea.|
|| |

# Excepciones

|Paso| Solucion |
|--|--|
|  | |