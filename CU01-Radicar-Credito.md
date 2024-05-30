# CU01 Radicar Crédito

|Campo|Información|
|--------|--------------------|
|Autor|@WilsonPeñaranda - 29/02/2024|
|Nombre|Radicar crédito|
|Descripción|El sistema va a registrar créditos de diferentes tipos para los clientes del banco, la solución proporcionará un formulario para ingresar la información del cliente , junto con el crédito que requiere.|
|Datos entrada|No.Documento; nombre completo; apellido completo; dirección; número de celular; correo electrónico; salario mensual; tipo de crédito a solicitar; No.Cuotas. |
|Datos salida|Mensaje (Aprobación o negación)|
|Actor|Cliente|
|Requerimiento base|RQ01|
|Precondiciones|El usuario solicita un crédito en el sistema|
|Postcondiciones|Antes de enviar solicitud completa, se simula el valor de las cuotas correspondientes al crédito para ser verificadas y enviadas a aprobación|
|Mockup|N/A|

# Flujo

|Actor|Sistema|
|----|----------------------------|
|1.El cliente solicita un crédito||
||2. El sistema proporciona un formulario para la solicitud|
|3. El cliente diligencia el formulario con los datos solicitados||
||4. Sistema aprueba formulario.|
||5. Sistema simula el valor de las cuotas (CU02)|
||6.El sistema muestra las cuotas simuladas al cliente|
|7. El cliente continua el proceso mandando la solicitud para su aprobación||



