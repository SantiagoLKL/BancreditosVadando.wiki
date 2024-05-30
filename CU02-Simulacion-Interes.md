# Simular valor de las cuotas

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Simular valor de las cuotas|
|Descripción|El sistema va a simular el valor de las cuotas con interés basado en el tipo de crédito solicitado, con los datos proporcionados por el cliente en el formulario de radicación de crédito, así calculando el valor de cada cuota mensual en el numero de cuotas solicitados|
|Datos entrada|Monto, tipo de credito, numero de cuotas|
|Datos salida|Valor cuota, tasa interes|
|Actor|Funcionario|
|Requerimiento base|RQ02|
|Precondiciones|Que el cliente haya diligenciado el formulario de solicitud de credito (CU01), especificamente el valor del credito a solicitar y el numero de cuotas|
|Postcondiciones|Se añade el valor de las cuotas a la radicación de crédito diligenciado por el usuario para continuar con el proceso|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente termina de radicar el formulario de crédito(CU01) |  |
|| 2. Se divide el monto en el numero de cuotas proporcionado|
|| 3. Se añade el interés a cada una de las cuotas dependiendo del tipo de crédito|
|| 4. se envía los valores de las cuotas a el cliente para que continúe el proceso de solicitud de credito(CU01)|

# Excepciones

|Paso| Solucion |
|--|--|
| Datos erroneos provenientes del formulario | Generar un mensaje en un popup |