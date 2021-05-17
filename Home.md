# Thread Model vs Actor Model

## Thread Model: 
Un Thread es un proceso ligero o subproceso es una secuencia de tareas encadenadas muy pequeña que puede ser ejecutada por un sistema operativo, los hilos de ejecución que comparten los mismos recursos, sumados a estos recursos, son en conjunto conocidos como un proceso. El hecho de que los hilos de ejecución de un mismo proceso compartan los recursos hace que cualquiera de estos hilos pueda modificar estos recursos. Cuando un hilo modifica un dato en la memoria, los otros hilos acceden a ese dato modificado inmediatamente.

#### -Funcionalidades de los Thread:
Los hilos poseen un estado de ejecución y pueden sincronizarse entre ellos para evitar problemas de compartición de recursos. Generalmente, cada hilo tiene una tarea específica y determinada, como forma de aumentar la eficiencia del uso del procesado
#### -Cambio de estado de un Thread:
* ***Creación:*** Cuando se crea un proceso se crea un hilo para ese proceso. Luego, este hilo puede crear otros hilos dentro del mismo proceso, proporcionando un puntero de instrucción y los argumentos del nuevo hilo.

* ***Bloqueo:*** Cuando un hilo necesita esperar por un suceso, se bloquea. Ahora el procesador podrá pasar a ejecutar otro hilo que esté al principio de los Listos mientras el anterior permanece bloqueado.

* ***Desbloqueo:*** Cuando el suceso por el que el hilo se bloqueó se produce, el mismo pasa a la final de los Listos.

* ***Terminación:*** Cuando un hilo finaliza se liberan tanto su contexto como sus columnas.


## Actor Model:
El modelo de actor es un modelo conceptual para hacer frente a la computación concurrente. Define algunas reglas generales sobre cómo los componentes del sistema deben comportarse e interactuar entre sí. El idioma más famoso que utiliza este modelo es probablemente Erlang.

Un modelo de actor en actor es una unidad fundamental de cálculo, puede realizar las siguientes acciones.

* ***Crear otro actor***

* ***Enviar un mensaje***

* ***Designar cómo manejar el siguiente mensaje***

#### -Tolerancia a fallos:

Cada código se ejecuta dentro de un process (actores). Esto process está completamente aislado, lo que significa que su estado no influirá en ningún otro process. Tenemos un supervisor, que es básicamente otro process, Que será notificado cuando el supervisado se process caiga y luego podrá hacer algo al respecto. Esto hace posible crear sistemas que se "autocuran", lo que significa que si un actor llega a un estado excepcional y se bloquea, un supervisor puede hacer algo al respecto para tratar de volver a ponerlo en un estado consistente.

#### -Distribución:
Si un actor es solo esta unidad de código con un buzón de correo y un estado interno, y solo responde a los mensajes, ¿a quién le importa en qué máquina se está ejecutando realmente? Mientras podamos hacer llegar el mensaje, estaremos bien.
Esto nos permite crear sistemas que aprovechan múltiples computadoras y nos ayuda a recuperarnos si una de ellas falla.

## Diferencias entre Thread Model vs Actor Model:

**En primer lugar, ambos modelos se basan en la transmisión de mensajes: un remitente envía un mensaje y un receptor lo recibe. En ambos modelos, el receptor es síncrono: cuando está listo para escuchar mensajes, se bloquea hasta que recibe un mensaje**

* Un actor es una entidad encapsulada autónoma que se comunica con otras entidades encapsuladas autónomas simplemente mediante el envío de mensajes, en cambio los threads, no son más que un puntero de instrucción y una pila de llamadas

* Un hilo es una "secuencia de actividad", independiente de objetos específicos. Puede ejecutar código que pertenece a objetos arbitrarios.Mientras que un actor trata sobre un objeto específico que "posee" su propia "secuencia de actividad"

* Un actor es solo un cierre abstracto de computación y estado. Puede que se ejecute en un hilo diferente al de otro actor, pero no es necesario. Mientras que los subprocesos de Java están garantizados para ejecutarse en otro subproceso.

* Un actor es un contenedor para el estado , el comportamiento , un buzón , los actores infantiles y una estrategia del supervisor . Todo esto está encapsulado detrás de una referencia de actor 

* Los actores simplemente desacoplan los sistemas definiendo sus interacciones en los mensajes.

* El modelo de actor tampoco le impide tener disputa por recursos entre diferentes procesos, como colas de mensajes, por ejemplo. El modelo solo está "sin bloqueo" por encima de un cierto nivel. En un nivel inferior, para coordinar las colas de mensajes, aún se requiere el bloqueo.

* El modelo de actor opera con el paso de mensajes. Los actores pueden enviarse mensajes de forma asincrónica entre sí. Lo que lo distingue de lo que normalmente consideramos el modelo de enhebrado es que no existe un estado compartido.





## Bibliografía:  
* Concurrent Programming with Actors [Ambient-Oriented Programming]. (s. f.). Ambient-Oriented Programming. https://soft.vub.ac.be/amop/at/tutorial/actors

* Hilo (informática). (s. f.). Wikipedia, la enciclopedia libre. https://es.wikipedia.org/wiki/Hilo_(inform%C3%A1tica)

* The actor model in 10 minutes. (s. f.). B.Storti. https://www.brianstorti.com/the-actor-model/

* Thread Models in Operating System. (s. f.). GeeksforGeeks. https://www.geeksforgeeks.org/thread-models-in-operating-system/