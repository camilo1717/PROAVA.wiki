## Explicación general de los Virtual Threads

Los Virtual Threads son una propuesta revolucionaria en Java para mejorar la eficiencia y escalabilidad del manejo de concurrencia. Introducidos en el Proyecto Loom, los Virtual Threads permiten la creación de miles o incluso millones de hilos de ejecución sin el costo asociado a los Carrier Threads o hilos tradicionales del sistema operativo.

## Conceptos Fundamentales

**Carrier Threads vs Virtual Threads**

- Los Carrier Threads son los hilos del sistema operativo que ejecutan los Virtual Threads. Un mismo Carrier Thread puede ejecutar múltiples Virtual Threads, evitando el costo de creación y gestión de hilos pesados.

- Los Virtual Threads son livianos y no están atados a un hilo de sistema fijo, permitiendo una ejecución eficiente sin bloquear recursos innecesarios.

**Bloqueo y Escalabilidad**
- Con los hilos tradicionales, las operaciones de I/O bloquean el hilo de sistema operativo, afectando la concurrencia.

- Los Virtual Threads eliminan este problema al permitir la suspensión sin bloquear el sistema operativo, lo que mejora la escalabilidad.

**Creación y gestión de Virtual Threads**

- Java introduce nuevas API (Thread.ofVirtual()) para crear Virtual Threads de manera sencilla.

- La JVM maneja la ejecución y mapeo entre Virtual Threads y Carrier Threads de forma automática.

**Structured Concurrency**

Structured concurrency es una propuesta de manejo de concurrencia más organizada, donde los Virtual Threads se gestionan como unidades cohesivas, evitando problemas de fragmentación en la ejecución de tareas concurrentes.

