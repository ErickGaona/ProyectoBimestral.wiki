
![-----BLOG-COMMUNITY-LATAM---Programacio-n-concurrente-usando-mu-ltiples-threads-en-Python](https://github.com/ErickGaona/ProyectoBimestral/assets/68031169/9266b4e0-9ebd-410e-9a20-cb5b2845cd76)

## Para empezar, ¿qué es concurrencia?


La programación concurrente consiste en usar múltiples threads (unidades de procesamiento mínimas que ejecutará un procesador) para ejecutar diferentes tareas de un programa al mismo tiempo, pero aún dentro del mismo proceso.

![1-1](https://github.com/ErickGaona/ProyectoBimestral/assets/68031169/b77b44e5-2230-4ee2-9a11-38cbc01d19c5)

## ¿Qué es paralelismo?


En el paralelismo se utilizan múltiples procesos para ejecutar programas en paralelo, es decir, pudiendo realizar simultáneamente distintas tareas del programa.

La diferencia entre ambos es, básicamente, que mientras en concurrencia las tareas tienen un tiempo determinado para ejecutarse y son alternadas por el llamado scheduler del sistema operativo, en paralelismo las dos tareas se ejecutarán exactamente al mismo tiempo.


![pvsc](https://github.com/ErickGaona/ProyectoBimestral/assets/68031169/ef49cfcf-71a7-401a-bc25-a90534dd9d9a)

### Python y la programación concurrente:
Python tiene un modelo de concurrencia basado en el Global Interpreter Lock (GIL), lo que significa que solo un hilo puede ejecutar código Python a la vez. Sin embargo, Python proporciona varios módulos y bibliotecas para lograr la concurrencia, como:


threading: Este módulo permite crear y administrar hilos de ejecución.

multiprocessing: Permite el paralelismo real al aprovechar múltiples núcleos de CPU.

asyncio: Una biblioteca para programación asíncrona con un enfoque de ciclo de eventos.

### Comparación con Java Threads:

Modelo de concurrencia: Java utiliza un modelo de concurrencia de hilos verdaderos, mientras que Python tiene el GIL que limita la ejecución paralela.
Creación de hilos: En Java, se crean hilos extendiendo la clase Thread o implementando la interfaz Runnable. En Python, se crean hilos utilizando el módulo threading.
Comunicación entre hilos: Tanto Java como Python utilizan estructuras de datos compartidas y mecanismos de sincronización como bloqueos, semáforos y colas para la comunicación entre hilos.

Manejo de problemas concurrentes en Python:

Data race condition: Python utiliza el GIL para evitar condiciones de carrera en la ejecución de código Python. Sin embargo, aún pueden ocurrir en bibliotecas externas escritas en C/C++.

#### **Deadlock:** Se puede evitar mediante un uso adecuado de bloqueos y semáforos, y evitando adquirir múltiples bloqueos en un orden inconsistente.

#### **Livelock:** Se puede evitar mediante un diseño cuidadoso de los algoritmos y la sincronización adecuada.

#### **Resource starvation:** Python permite establecer límites de tiempo en los bloqueos y semáforos para evitar el agotamiento de recursos.

#### **Priority inversion:** Python no proporciona un control directo sobre las prioridades de los hilos, pero se puede mitigar mediante el uso adecuado de 
bloqueos y semáforos.
