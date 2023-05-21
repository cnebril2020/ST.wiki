## Caracteristicas generales TCP

Al contrario de UDP, TCP es:
- Orientado a conexión: se establece la conexión previo al envío de datos.
- Fiable: se reciben todos los datos y se pueden ordenar.
- Stream: el tamaño de los segmentos de TCP NO es igual al que la unidad emisora quiere transmitir (lo elige TCP). El receptor también elige de que tamaño recibe el segmento.
- Full duplex: tanto emisor como receptor PUEDEN enviar datos simultáneamente (cada paquete puede enviar y asentir datos).

(Si en una máquina hay distintas conexiones TCP, se usan distintos puertos para cada una de ellas.)

## Numero de asentimiento y ACK

- Se enumeran bytes.
- Nº ACK -> indica el primer byte que FALTA (o el siguiente que se espera recibir).
- RTT -> tiempo desde que se envía un segmento hasta recibe su asentimiento.
- Plazo de retransmisión: cada paquete lleva un temporizador asociado para que le llegue el ACK, en caso contrario, se retransmite el paquete.
     * 2*RTT (media de todos los paquetes) = Plazo de retransmisión (conservador)
- Exponential backoff: en cada retransmisión se dobla el plazo de retransmisión. 

## Ventana anunciada (o ventaja de flujo)

- El receptor le dice al emisor, hasta que byte le permite enviar.
- 101, Win=500 -> el primer byte que el receptor no deja transmitir es el 101+500=601.

## Envio de datos --> ver figura diapos (cada lado se cierra por separado).

- El lado que envía primero el FIN está destinado a entrar en el estado TIME_WAIT antes de hacer el CLOSE definitivo. Este tiempo esta estipulado que durará 2min aprox. Aunque vaya bien tiene que esperar, ya que nunca lo va a saber.

## Control de congestión

- Control de flujo: el receptor no es capaz de procesar todo el tráfico por parte del emisor. Esto se soluciona con la ventana de flujo.

- Control de congestión: router intermedio desbordado por el tráfico de emisor a receptor o viceversa. Dado que es difícil hacerlo de otra forma, serán los extremos quienes disminuyan la frecuencia de los segmentos enviados.
     * Se suponen 3 cosas:
       + Red **best effort**.
       + La elección del siguiente paquete es FIFO.
       + Si se llena el buffer, los siguientes se descartan.

- Ventana de flujo perfecta/objetivo: RTT*BW (si uso una ventana menos, voy por debajo de lo que me permite el canal)

## Ventana de control de congestión

- Para hacer la estimación de cuantos paquetes enviar sin perderlos, se usa *cwnd*, que NO se incluye en los paquetes.

- Nunca puedo excederme de la ventana de flujo, aunque no se pierda ningún paquete.

- *Máxima ventana* para usar es la mínima entre la ventana de flujo y la de congestión.

- *Ventana efectiva*: cantidad de bytes que me quedan por enviar, marcada por cualquier ventana.

- Se considera que hay congestión cuando hay perdidas de paquetes, se asume que el paquete se pierde porque el tiempo que se espera antes de retransmitirlo es conservador (doble del RTT -> exponential backoff) y que no se ha retrasado el ACK. Se supone también que cuando se pierde un paquete es por congestión de un router. Si esto no se cumple, el control de TCP no funcionará correctamente.

## Algoritmos de Control de Congestión 

### Slow Start

- Las conexiones empiezan con SS.

- Slow Start: se empieza con una ventana de congestión menor a la ventana de flujo. Mediremos la *cwnd* en segmentos (para pasar a bytes -> nº segmentos * MSS), y empezaremos con una *cwnd*={2, 3, 4}, dependiendo del MSS.

- A medida que lleguen los ACK's de los segmentos enviados, se aumentará en 1 por cada paquete asentido en la cantidad total de segmentos de la *cwnd*. Este proceso se para hasta que se pierda un paquete o hasta que alcance la ventana de flujo.

- Si al enviar un mensaje se pierde (timeout), es decir, no llega su ACK en el plazo previsto (2*RTT), se entra en el modo SS con *cwnd*=1 (da igual en que modo estuviésemos). Se calcula el *ssthresh* -> max(flightSize/2, 2*MSS), y se escala la ventana hasta llegar hasta el umbral donde entro en un nuevo modo CA.

- FlightSize: paquetes en vuelo, es decir, el numero de segmentos o bytes que quedan pendientes de asentimiento.

- Otra situación donde se entra en SS es tras inactividad de una conexión (Slow Start Restart).

### Congestion Avoidance

- Se empieza con ventana = ssthresh.

- Se entra en este modo cuando la ventana de congestión está por encima del ssthresh (momento que dejo el modo de SS). 

- Se aumenta en 1 la *cwnd* cuando se reciben TODOS los paquetes de una ronda.

- Solo se sale si hay una perdida.

### Fast Retransmit

- Se crea para evitar esperar 2*RTT cuando se produce un timeout. Se realiza una retransmisión rápida cuando se reciben 3 ACK's REPETIDOS (+ el primero -> 4 en total). Solo se retransmite el posible paquete perdido.

- La presencia de ACK's repetidos, no necesaria significa que se ha perdido el paquete, puede haberse retrasado.

- Se considera que la situación, cuando se pierde 1 paquete pero llegan 3 posteriores, no es muy grave por lo que decidimos retransmitir antes que bajar la cwnd a 1 con SS. A continuación se pasa a Fast Recovery.

### Fast Recovery

- Fijamos el umbral de la misma forma que en CA, ssthresh:= max(FlightSize/2, 2*MSS). El modo dura desde que retransmito el paquete perdido hasta que me llega su ACK.

- *cwnd* = ssthresh + 3*MSS + X*MSS (se le suman 3 segmentos porque los que realmente los he asentido)
(X = nº de ACK's repetidos)

- Es raro tener un ssthresh > 4. A continuación se pasa a CA.

(Si entre la retransmisión y el ACK correspondiente, hay presencia de paquetes enviados --> es seguro que ha habido un Fast Retransmit)

## Ejemplo de CA tras timeout o FR.

<a href='https://postimg.cc/xkx1rh5f' target='_blank'><img src='https://i.postimg.cc/j5KwfrJ7/image.png' border='0' alt='image'/></a>

En el primer gráfico se pierden al menos 14 paquetes (ya que si fueran 13 paquetes perdidos, habría 3 que han llegado, lo que resultaría en un FR) por eso se toman medidas tán drásticas, como lo es bajar el *cwnd* a 1.

## SACK's (parte opcional del protocolo)

- En el establecimiento de conexión, tanto emisor como receptor, se tienen que poner de acuerdo en usar los SACKS's.

- En campos opcionales de cabecera se añade que paquetes estoy asintiendo, aunque el nº de ACK no cambie.

- El rango indicado en el SACK -> already asentidos.