## Caracteristicas generales TCP

Al contrario de UDP, TCP es:
- Orientado a conexión: se establece la conexión previo al envío de datos.
- Fiable: se reciben todos los datos y se pueden ordenar.
- Stream: el tamaño de los segmentos de TCP NO es igual al que la unidad emisora quiere transmitir (lo elige TCP). El receptor también elige de que tamaño recibe el segmento.
- Full duplex: tanto emisor como receptor PUEDEN enviar datos simultáneamente (cada paquete puede enviar y asentir datos).

(Si en una máquina hay distintas conexiones TCP, se usan distintos puertos para cada una de ellas.)

## Numero de asentimiento y ACK

- Se enumeran bytes.
- Nº ACK -> indica el primer byte que no se tiene (o el siguiente que se espera recibir).
- RTT -> tiempo desde que se envía un segmento hasta recibe su asentimiento.
- Plazo de retransmisión: cada paquete lleva un temporizador asociado para que le llegue el ACK, en caso contrario, se retransmite el paquete.
     * 2*RTT (media de todos los paquetes) = Plazo de retransmisión (conservador)
- Exponential backoff: en cada retransmisión se dobla el plazo de retransmisión. 

## Ventana anunciada





