# Calcular mora

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Calcular mora|
|Descripción|Si el pago de una cuota se pasa de la fecha de pago acordada, se calculara un valor extra de mora, que se calcula añadiendo al valor de la cuota actual mas el 2% de la siguiente cuota, si es la ultima cuota , el valor de mora calculado es sobre la misma cuota|
|Datos entrada|valor cuota, monto total, numero de cuotas |
|Datos salida|valor mora|
|Actor|cliente|
|Requerimiento base|RQ09|
|Precondiciones|Que la fecha de la cuota a pagar ya haya pasado|
|Postcondiciones|Se añadira el valor de mora a la cuota que se esta pagando|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente hace el proceso de pago, mas adelante de la fecha de pago acordada (CU06)|  |
|| 2. El sistema toma el valor de la cuota actual y la resta del monto total, si es la ultima cuota , se salta el paso 3 y se calcula el valor con la misma cuota actual|
|| 3. Se divide el monto en las cuotas restantes menos una, con tal de calcular el valor de la cuota siguiente|
|| 4. se calcula el 2% de el valor de esta cuota|
||5. El sistema envia el valor de la mora para que se continue el proceso de pago con el valor añadido (CU07)|

# Excepciones

|Paso| Solucion |
|--|--|
| Error al recibir los valores requeridos | Generar un mensaje en un popup |