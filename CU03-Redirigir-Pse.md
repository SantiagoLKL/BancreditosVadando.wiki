# Redirigir Pse

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Redirigir Pse|
|Descripción|Cuando el cliente va a continuar con el pago, ya sea pago de cuota , cuota con mora , o el pago total del crédito, el sistema redirige el pago a la plataforma , luego generando un recibo con un identificador único|
|Datos entrada|Valor,nombre cliente, numero de identificacion ,correo|
|Datos salida|Numero de pago, nombre cliente, numero de identificacion ,correo, valor pagado, descripción de pago , fecha de pago|
|Actor|Cliente|
|Requerimiento base|RQ08|
|Precondiciones|que haya un credito a pagar, que el cliente acceda a la plataforma de pago |
|Postcondiciones|Se mostrara un recibo con los datos del pago y un identificador unico|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente continua a el pago en pse del valor de la cuota , ya sea con mora o no , o siendo el pago total|  |
|| 2. El sistema recibe los datos de el valor de pago , mas los datos de el usuario y redirige a la pagina de pagos de pse|
|| 3. cuando finalize el proceso de pse , ya sea un pago aprobado o rechazado, el sistema genera un documento de pago con los datos del mismo|


# Excepciones

|Paso| Solucion |
|--|--|
| Error en la persistencia de datos | Generar un mensaje en un popup |