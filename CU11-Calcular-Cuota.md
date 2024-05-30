# Calcular Cuota

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Calcular cuota|
|Descripción| Cuando se va a hacer un pago , o procesar una solicitud de credito, el sistema calcula el valor de la siguiente cuota, para que el cliente pueda hacer el pago , o el funcionario pueda comparar el valor con el ingreso para aprobar la solicitud de crédito, este calculo tambien incluye el interes por el tipo de credito|
|Datos entrada|Numero credito, monto total , numero cuotas, tipo de credito|
|Datos salida|valor cuota|
|Actor|Funcionario, Cliente|
|Requerimiento base|RQ04|
|Precondiciones|Que haya un credito , o una solicitud , a la que se quisiera saber el valor de la siguiente cuota|
|Postcondiciones|Se mostrara el valor de la cuota al usuario para el proceso requerido|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente ingresa por primera vez a la plataforma de pago, o el funcionario quiere saber el valor de la cuota para compararlo con el ingreso|  |
|| 2. el sistema obtiene el valor del monto total y lo divide por el numero de cuotas actuales|
|| 3. luego de obtener el valor de la cuota actual se añade el interes como un porcentaje de la cuota dependiendo del tipo de credito|
||4. el sistema le devuelve este valor al usuario|
|5. el cliente continua con el flujo de pago, o el funcionario continua con el flujo de aprobacion de credito||

# Excepciones

|Paso| Solucion |
|--|--|
| Error en la persistencia de datos | Generar un mensaje en un popup |