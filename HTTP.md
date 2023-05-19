## Introducción

- URL -> Universal Resource Locator

- Para carga una página web se hace uso de varias peticiones HTTP a uno o varios servidores web (en caso de que la página se componga de varios recursos distintos)

- Protocolo a nivel de aplicación, por encima del nivel de transporte (normalmente sobre TCP).

- Tiempo total de una petición de un recurso: SYN + SYN+ACK + PETICIÓN + RECURSO ≈ 2*RTT + TTrmRec (Tiempo de Transmisión del Recurso)

- Los recursos pueden estar en servidores distintos, lo que obliga al cliente a iniciar una nueva conexión TCP por cada uno.