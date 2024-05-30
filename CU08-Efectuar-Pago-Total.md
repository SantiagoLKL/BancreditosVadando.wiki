# Efectuar el pago total

|Campo|Información|
|--|--|
|Autor|@Wilson Peñaranda 18/03/2024|
|Nombre|Efectuar el pago Total del Crédito|
|Descripción| El cliente procede a realizar el pago total del crédito, el sistema valida y confirma y genera un paz y salvo. |
|Datos Entrada|No.Crédito|
|Datos salida|Confirmación pago total y generación de paz y salvo|
|Actor|Cliente|
|Requerimiento base|RQ08|
|Precondiciones|El cliente aprobó para el crédito, realizó el pago de la cuota, y procede a pagar la totalidad del crédito. |
|Postcondiciones| Se registra el pago total del crédito en el sistema, se calculan los intereses hasta la fecha del pago y se genera un documento paz y salvo.|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente solicita realizar el pago total del crédito|  |
||2. El sistema recibe la solicitud del cliente para pagar la totalidad del crédito.|
||3. El sistema verifica el saldo pendiente del crédito para calcular los intereses hasta la fecha del pago.
|4. El cliente divisa el valor total pendiente del crédito, incluyendo los intereses acumulados hasta la fecha de pago.||
||5. El sistema procesa el pago total del crédito, incluyendo los intereses acumulados hasta la fecha de pago.|
||6. El sistema aprueba y genera un documento de paz y salvo para el cliente confirmando que el crédito ha sido pagado en su totalidad.|

|Paso| Solucion |
|--|--|
|  | |