# Efectuar Pago de la Cuota

|Campo|Información|
|--|--|
|Autor|@Wilson Peñaranda 18/03/2024|
|Nombre| Efectuar pago de la cuota|
|Descripción| El cliente realiza el pago de la cuota correspondiente al crédito que escogió verificando fecha y valor total de la cuota, el sistema se encarga de verificar si el aporte que realiza el cliente es correcto.|
|Datos Entrada|No.Crédito, fecha de pago, monto a pagar.|
|Datos salida|Confirmación del pago.|
|Actor|Cliente|
|Requerimiento base|RQ06|
|Precondiciones|El cliente aprobó correctamente para el crédito solicitado, e inicio sesión en el sistema de pago, también dispone del monto a pagar.|
|Postcondiciones| Se registra el pago de la cuota en el sistema y se actualiza el saldo del crédito.|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente solicita realizar el pago de la cuota.|  |
||2. El sistema recibe la solicitud del cliente para realizar el pago de la cuota. |
||3. El sistema verifica que la identificación del crédito sea válida y que el monto a pagar sea correcto.|
|4. El cliente selecciona un método de pago y realiza el pago de la cuota.||
||5. El sistema procesa el pago utilizando el método de pago seleccionado por el cliente y actualiza el estado del crédito, registrando el pago realizado por el cliente.|
|||

# Excepciones

|Paso| Solucion |
|--|--|
|  | |