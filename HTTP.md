## Introducción

- URL -> Universal Resource Locator

- Para carga una página web se hace uso de varias peticiones HTTP a uno o varios servidores web (en caso de que la página se componga de varios recursos distintos)

- Protocolo a nivel de aplicación, por encima del nivel de transporte (normalmente sobre TCP).

- Tiempo total de una petición de un recurso: SYN + SYN+ACK + PETICIÓN + RECURSO ≈ 2*RTT + TTrmRec (Tiempo de Transmisión del Recurso)

- Los recursos pueden estar en servidores distintos, lo que obliga al cliente a iniciar una nueva conexión TCP por cada uno.

## Formato de textos

- Petición del cliente -> "GET /dir1/dir2/page.html HTTP/1.1": Método, Recurso y Versión de la conexión, respectivamente.
     * Obligatoria la cabecera "Host" (máquina a la que le hago la petición)
     * Recomendable la cabeceras "User-Agent" (especifica el tipo de navegador)

- Respuesta del servidor -> "HTTP/1.1": es la mayor version que SOPORTA el servidor, la versión de la conexión la define el cliente.

- Resultado de la respuesta: 
     * 1XX: Mensaje informativo.
     * 2XX: Resultado con éxito.
     * 3XX: Redirección del cliente.
     * 4XX: Error en el lado del cliente.
     * 5XX: Error en el lado del servidor.

- Content-Type: define el tipo de recurso servido, Content-Length: nº bytes del recurso(opciones obligatorias en presencia de BODY). 

## Petición GET y POST

- GET /form.php?nombre=Fulano+Mengano&edad=24 HTTP/1.0

- POST /form.php HTTP/1.0
  * cuerpo de la petición: "nombre=Perico+Palotes&edad=24" (Content-Type y Content-Length --> obligatorios)

## Cachés

- Objetivo: minimizar las interacciones HTTP de recursos no modificados.

### Caché local

- Asociada a cada navegador. El recurso se almacena localmente durante un tiempo.

### Caché global

- Asociada a un proxy. Recibe las peticiones de los clientes y cachea las respuestas de los servidores.

- Ante peticiones de mismos recursos y distintos navegadores, puede servirlos desde la caché. La petición del cliente tiene que enviarse por la red aunque por un camino mas corto (se supone), que es el del proxy-caché. Hay que configurar el proxy-caché de forma explícita.

- Una vez lo configuras, cada vez que pides un recurso (a cualquier servidor web), se le hace la petición al proxy. Las peticiones al proxy SIEMPRE llevan la url del recurso completa. 

- Las peticiones y respuestas por un proxy incluyen la cabecera: "Via: 1.0 myproxy.com"

## Funcionamiento general de las caches

- Los recursos pueden tener permisos/restricciones para las distintas cachés.

- Tiempo de vigencia: tiempo de un recurso durante el cuál, el recurso es servido directamente de la caché sin consultar al servidor que originalmente lo envió.

- Un recurso caducado provoca que quien lo tiene intente revalidarlo, es decir, comprobar si su contenido ha cambiado en el servidor original:
     * Si ha cambiado, se vuelve a pedir.
     * Si no ha cambiado, se sirve desde la caché.

- Bajo determinadas circunstancias (ej: desconexión de la red), se puede servir contenidos caducados desde una caché, es decir, sin revalidar.

## Cabecera ```Cache-Control```

EN LAS RESPUESTAS:

- ```public```: se puede almacenar en caches de cualquier tipo

- ```no-store```: no se puede almacenar.

- ```private```: se puede almacenar en caches privadas (si no viene nada solo en privadas).

- ```max-age=X```: número X de segundos que el recurso tiene de vigencia

- ```no-cache```: se tiene que servir revalidando el recurso previamente.

- ```must-revalidate```: si el recurso caduca, HAY que revalidarlo (no puede servirse caducado bajo ninguna circunstancia).

EN LAS PETICIONES:

- ```no-cache```: el recurso no puede provenir de una caché sin haber sido revalidado (Age=0)
- ```no-store```: quien reciba la petición no puede almacenar la respuesta
- ```max-age=X```: el cliente sólo quiere una respuesta cacheada si su Age es menor o igual que X segundos (Age ≤ X segundos).

(Tiene preferencia la cabecera mas restrictiva.)

## Cabecera ETag

- Identificador que válida la versión de un recurso. Se usa para saber si un recurso ha cambiado.

- Se añade una cabecera 'If-none-match' al recurso pedido por el proxy al servidor, y, si no coincide el proxy tendrá que pedir el recurso de nuevo. Se considera validación fuerte. 

## Cookies

- Reconocimiento del cliente, gestión mediante cookies.

- Una cookie se envía si:
     * Está en vigencia, mirar el campo ```expires```.
     * El servidor al que me gustaría enviarle la cookie coincide con el campo ```domain```.
     * ```path```: para que peticiones es válida esta cookie. De recursos que empiecen estrictamente por ese path.

(primero se envían las mas específicas)






















































