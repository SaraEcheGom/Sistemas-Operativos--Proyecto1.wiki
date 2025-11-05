# Diagrama de Módulos
---
<img width="741" height="467" alt="modulos_so drawio" src="https://github.com/user-attachments/assets/798ce4a5-66fd-42f3-ab76-08cfed2c684f" />

---

Nuestro diagrama muestra la estructura modular del simulador, diseñado bajo un enfoque de componentes independientes que se comunican entre sí mediante una interfaz central de comandos.Cada módulo representa una funcionalidad específica del sistema, similar a la arquitectura de un sistema operativo real, pero implementada de forma simplificada para cumplir los propósitos planteados en la entrega.

En la parte superior se encuentra el CLI / main.cpp, que actúa como el núcleo de interacción del usuario y a su vez como el nucleo principal de nuestro sistema. Este módulo recibe las instrucciones ingresadas por consola y las dirige al subsistema correspondiente segun la instruccion obtenida, es decir, que no realiza operaciones directamente, sino que coordina y comunica los diferentes módulos del simulador. Asi, como tenemos un modulo principal que centraliza nuestro proceso tambien tenemos los cinco módulos funcionales principales. 


---

## Modulos

### 1) Modulo de ProcessManager
Este modulo esta encargado de la gestión de proceso; Permitiendo crear, listar, suspender, reanudar y terminar los procesos. Cada proceso mantiene la información como su PID, estado, prioridad y ráfaga de CPU. Este módulo se comunica con los planificadores de CPU, ya que los procesos creados aquí serán posteriormente gestionados por los algoritmos de planificación para lograr integrar nuestro sistema operativo.

### 2) Modulo de CPU Schedulers
Este modulo incluye la implementación de los algoritmos de planificación de CPU, tales como Round Robin (RR) y Shortest Job First (SJF); que fueron anteriormente explicados en clase.Su función es determinar el orden de ejecución de los procesos según su ráfaga o prioridad, simulando el comportamiento de un planificador real, este módulo interactúa tanto con el gestor de procesos como con el sistema de memoria.

### 3) Modulo de Memoria
Este es el que representa los algoritmos de administración y reemplazo de páginas.El modulo contiene las simulaciones de FIFO, LRU y PFF (Page Fault Frequency), así como un visualizador gráfico de memoria. Los planificadores de CPU acceden a este módulo para cargar, reemplazar y administrar páginas de los procesos en ejecución.

### 4) Modulo de Sincronización / IO
Este módulo agrupa las funcionalidades de sincronización de hilos y gestión de recursos compartidos, a su vez implementa el clásico problema Productor–Consumidor mediante SharedBuffer y el uso de semáforos y de mutex. Este representa la interacción del sistema operativo con la entrada/salida y los mecanismos de exclusión mutua.

### 5) Modulo de Disco

Este esta encargado de simular la planificación del acceso al disco mediante algoritmos como FCFS, SSTF y SCAN; Este módulo muestra cómo el sistema administra las solicitudes de lectura/escritura, optimizando el movimiento del cabezal para reducir la latencia.

---
## Explicación de interacciones 
---

Las flechas principales con un color azul representan las llamadas directas que el CLI realiza a cada módulo según el comando del usuario, un claro ejemplo de esto es que al ejecutar new o ps, el CLI interactúa con ProcessManager; al usar memdemo o pffdemo, se comunica con el módulo de Memoria. Estas conexiones nos muestran el flujo de control principal de nuestro sistema.

Por otra parte, las flechas internas de color negro representan las relaciones conceptuales entre módulos:
* Los procesos creados por ProcessManager son planificados por los algoritmos de CPU.
* Los procesos en ejecución acceden a páginas de memoria. 
* Los módulos de Sincronización y Disco sirven como apoyo para operaciones de entrada/salida y concurrencia.
---
# Diagrama de Flujos de Procesos
---
<img width="1511" height="1581" alt="Diagrama de flujo drawio" src="https://github.com/user-attachments/assets/470f3331-9942-46ca-9623-f3e2d7c7bdb0" />

---
Nuestro diagrama de flujo muestra de forma detallada el funcionamiento interno y el ciclo de vida de los procesos dentro del simulador del sistema operativo. Representa paso a paso las decisiones, estados y operaciones que realiza el sistema desde su inicio hasta el fin de la simulación, integrando la interacción del usuario con los distintos módulos del programa. En la parte superior, el flujo comienza con el inicio del simulador y la inicialización de los sistemas, tras lo cual se despliega el menú principal que ofrece las distintas opciones de gestión.
A partir de este punto, el usuario puede crear, listar, ejecutar, suspender, reanudar o terminar procesos, así como visualizar el estado de la memoria o limpiar recursos.

---
## Descripción del flujo general del simulador
---
Cada acción del menú principal desencadena un flujo interno que sigue una lógica condicional definida, abarcando todas las fases del ciclo de vida de un proceso dentro del sistema. A continuación, se describen las etapas principales que componen este flujo:

### 1) Creación y gestión de procesos

Cuando se crea un proceso, el sistema le asigna un PID y un espacio en memoria, agregándolo a la cola de listos (Ready) desde donde el planificador de CPU puede seleccionarlo para su ejecución. Si el usuario solicita listar procesos, el simulador muestra el estado actual, la prioridad y la información general de cada uno.

### 2) Planificación y ejecución

El simulador ejecuta diferentes planificadores (FCFS, SJF, RR o Priority) encargados de determinar el orden de ejecución de los procesos. Si existen procesos en la cola de listos, se realiza un dispatch que cambia su estado de Ready → Running, iniciando la simulación de la ráfaga de CPU. Cuando un proceso requiere una operación de entrada/salida (I/O), pasa al estado Waiting, se simula la operación y luego regresa a Ready, listo para continuar su ejecución.

### 3) Suspensión y reanudación de procesos

El usuario puede suspender manualmente un proceso activo.
Si el proceso existe y está en ejecución, se transfiere al estado Suspendido, donde permanece inactivo hasta ser reanudado mediante el comando **resume**, que lo devuelve al estado Ready. En caso de que el proceso no exista o no esté activo, el sistema genera un mensaje de error informando la condición.

### 4) Terminación y liberación de recursos

Cuando un proceso finaliza su ejecución o el usuario ejecuta el comando **kill**, este pasa al estado Terminated.
Durante esta etapa, el sistema libera la memoria y limpia los recursos asociados al proceso. Si el usuario elige la opción “Finalizar simulador”, se realiza una limpieza general de todos los recursos antes del cierre del programa, garantizando una finalización ordenada del sistema.

---
## Interpretación del flujo de ejecución
---
El flujo incluye múltiples decisiones condicionales que verifican la existencia, el estado y la validez de cada proceso antes de permitir una transición. También se contemplan los mecanismos de sincronización y los cambios de contexto entre procesos **(Running/Ready)**, reflejando cómo el simulador administra la ejecución concurrente de manera controlada. Finalmente, el diagrama concluye con el bloque de Fin del simulador, donde todos los recursos y estructuras internas son liberados correctamente. Este flujo resume el comportamiento global del sistema, mostrando las transiciones entre los estados New, Ready, Running, Waiting, Suspended y Terminated, así como la coordinación entre los distintos subsistemas que conforman el simulador.
