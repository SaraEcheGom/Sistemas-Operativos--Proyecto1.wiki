# Diagrama de MÓDULOS
---
<img width="741" height="467" alt="modulos_so drawio" src="https://github.com/user-attachments/assets/798ce4a5-66fd-42f3-ab76-08cfed2c684f" />

---

Nuestro diagrama muestra la estructura modular del simulador, diseñado bajo un enfoque de componentes independientes que se comunican entre sí mediante una interfaz central de comandos.Cada módulo representa una funcionalidad específica del sistema, similar a la arquitectura de un sistema operativo real, pero implementada de forma simplificada para cumplir los propósitos planteados en la entrega.

En la parte superior se encuentra el CLI / main.cpp, que actúa como el núcleo de interacción del usuario y a su vez como el nucleo principal de nuestro sistema. Este módulo recibe las instrucciones ingresadas por consola y las dirige al subsistema correspondiente segun la instruccion obtenida, es decir, que no realiza operaciones directamente, sino que coordina y comunica los diferentes módulos del simulador. Asi, como tenemos un modulo principal que centraliza nuestro proceso tambien tenemos los cinco módulos funcionales principales. 

# Modulos

## 1) Modulo de ProcessManager
Este modulo esta encargado de la gestión de proceso; Permitiendo crear, listar, suspender, reanudar y terminar los procesos. Cada proceso mantiene la información como su PID, estado, prioridad y ráfaga de CPU. Este módulo se comunica con los planificadores de CPU, ya que los procesos creados aquí serán posteriormente gestionados por los algoritmos de planificación para lograr integrar nuestro sistema operativo.

## 2) Modulo de CPU Schedulers
Este modulo incluye la implementación de los algoritmos de planificación de CPU, tales como Round Robin (RR) y Shortest Job First (SJF); que fueron anteriormente explicados en clase.Su función es determinar el orden de ejecución de los procesos según su ráfaga o prioridad, simulando el comportamiento de un planificador real, este módulo interactúa tanto con el gestor de procesos como con el sistema de memoria.

## 3) Modulo de Memoria
Este es el que representa los algoritmos de administración y reemplazo de páginas.El modulo contiene las simulaciones de FIFO, LRU y PFF (Page Fault Frequency), así como un visualizador gráfico de memoria. Los planificadores de CPU acceden a este módulo para cargar, reemplazar y administrar páginas de los procesos en ejecución.

## 4) Modulo de Sincronización / IO
Este módulo agrupa las funcionalidades de sincronización de hilos y gestión de recursos compartidos, a su vez implementa el clásico problema Productor–Consumidor mediante SharedBuffer y el uso de semáforos y de mutex. Este representa la interacción del sistema operativo con la entrada/salida y los mecanismos de exclusión mutua.

## 5) Modulo de Disco

Este esta encargado de simular la planificación del acceso al disco mediante algoritmos como FCFS, SSTF y SCAN; Este módulo muestra cómo el sistema administra las solicitudes de lectura/escritura, optimizando el movimiento del cabezal para reducir la latencia.

---
# Explicación de interacciones 

Las flechas principales con un color azul representan las llamadas directas que el CLI realiza a cada módulo según el comando del usuario, un claro ejemplo de esto es que al ejecutar new o ps, el CLI interactúa con ProcessManager; al usar memdemo o pffdemo, se comunica con el módulo de Memoria. Estas conexiones nos muestran el flujo de control principal de nuestro sistema.

Por otra parte, las flechas internas de color negro representan las relaciones conceptuales entre módulos:
* Los procesos creados por ProcessManager son planificados por los algoritmos de CPU.
* Los procesos en ejecución acceden a páginas de memoria. 
* Los módulos de Sincronización y Disco sirven como apoyo para operaciones de entrada/salida y concurrencia.
---

