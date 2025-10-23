### Objetivo general 

  Desarrollar una simulación sencilla pero completa de un núcleo de sistema operativo, que permita entender cómo funcionan sus partes principales. El proyecto incluirá manejo de memoria, planificación de procesos, sincronización entre tareas, comunicación entre procesos (IPC) y operaciones básicas de entrada/salida. Además, contará con una interfaz por la línea de comandos (CLI) para ejecutar ejemplos, observar el estado del sistema y realizar pruebas automáticas.

### Alcance

•	Procesos (PCB): Creación de procesos, cambio entre estados (NEW, READY, RUNNING, BLOCKED, TERMINATED), manejo de colas y niveles de prioridad.
•	CPU: simulación el cambio de contexto y control de tiempo.
•	Planificador: Con el algoritmo Round Robin generar un manejo de prioridades y opciones de envejecimiento.
•	Memoria: Hacer la paginación bajo una demanda con número fijo de marcos, y con posibilidad de usar FIFO o LRU para reemplazo de páginas.
•	Sincronización: Hacer uso de semáforos (binarios y contadores) y monitores simples para coordinar las tareas.
•	Comunicación entre procesos (IPC): Implementar colas de mensajes con operaciones de envío y recepción, con o sin bloqueo.
•	Entrada/Salida (E/S): Simular dispositivos como consola y disco, para el manejo de colas de E/S e interrupciones generadas por eventos.
•	Persistencia:  Registrar eventos y trazas en archivos JSON o CSV para analizar y repetir ejecuciones.
•	Fuera de alcance: No se incluye protección de memoria real, controladores reales ni multiprocesamiento físico (solo se simula un CPU lógico por ticks).

### Supuestos
1.	El tiempo del sistema se maneja de forma discreta en ticks, donde cada tick equivale aproximadamente a un quantum de CPU.
2.	La simulación utiliza un solo procesador lógico, aunque el diseño se puede ampliar para soportar varios.
3.	La memoria principal tiene un tamaño fijo de M marcos, y todas las páginas tienen el mismo tamaño.
4.	Los fallos de página se registran y el intercambio (swap) o acceso al disco se simula con una latencia ajustable.
5.	Las llamadas al sistema se representan como eventos generales de alto nivel, tales como create, wait, signal, send, recv, read y write.

### Selección de stack
 
•	Lenguaje: C++20 → portable, rápido y nos da control “de bajo nivel”, además es el que usamos en clase.
•	Build: CMake (≥ 3.20) para configurar y compilar en cualquier SO.
•	Pruebas: Catch2 v3 para escribir tests sin montar un runner raro.
•	CLI: CLI11 (o una CLI casera sencilla) para parámetros como --policy o --quantum.
•	Estilo: clang-format y opcional clang-tidy para mantener el código ordenado y limpio.

### Componentes y algoritmos 

1.	Planificación de procesos
•	Colas por prioridad; dentro de cada cola se usa Round Robin.
•	Envejecimiento: si un proceso espera más de aging_ticks, sube de prioridad para evitar inanición.
•	Cambio de contexto: actualizamos el PCB (pc, “registros” simulados y estado) cuando el CPU pasa al siguiente proceso.
2.	Gestión de memoria
•	Paginación bajo demanda con tabla de páginas por proceso.
•	Políticas de reemplazo FIFO o LRU, seleccionables desde la CLI (--policy {fifo,lru}).
•	TLB opcional con una tasa de aciertos configurable para ver el impacto en rendimiento.
3.	Sincronización
•	Semáforos (P/V) y mutex para exclusión mutua.
•	Monitores con variables de condición (wait/signal) para coordinar hilos.
•	Al bloquear/desbloquear, el planificador actualiza las colas correspondientes.
4.	IPC
•	Colas de mensajes con send(pid, msg) y recv(pid|ANY, timeout).
•	Soporta modo copia y un “by-ref” simulado para comparar costos.
5.	E/S
•	Cola de E/S por dispositivo; la interrupción se modela como un evento que devuelve el proceso a READY.
•	Disco con latencias configurables y planificador FCFS (opcional SCAN) para experimentar con políticas.

### Diseño de la CLI propuesta

La interfaz de línea de comandos (CLI) permite interactuar con el simulador del núcleo de sistema operativo (KernelSim) de forma flexible, ejecutando simulaciones, consultando estados y exportando trazas de ejecución. Su diseño busca mantener una sintaxis simple y coherente con herramientas reales de administración de sistemas.

### Comandos principales

## 1. kernelsim run --ticks 1000 --quantum 3 --policy lru --scenario scenarios/w1.json
Ejecuta la simulación del núcleo bajo un conjunto de parámetros específicos.
•	--ticks: define la duración total de la simulación en unidades de tiempo (ticks).
•	--quantum: establece el tiempo de CPU asignado a cada proceso antes de la expulsión (time slice).
•	--policy: selecciona la política de reemplazo de páginas a utilizar (fifo o lru).
•	--scenario: permite cargar un archivo JSON con un escenario predefinido de procesos, memoria y dispositivos.

## 2. kernelsim status
Muestra en consola el estado actual del sistema en tiempo real.
•	Visualiza las colas READY, BLOCKED y el proceso RUNNING.
•	Incluye métricas generales como cantidad de page faults, uso de CPU y número de procesos activos.

## 3. kernelsim mem table --pid 4
Despliega la tabla de páginas del proceso con identificador pid = 4.
•	Indica qué páginas están cargadas en memoria, cuáles se encuentran en disco, y los bits de validez o referencia.
•	Permite analizar el funcionamiento de la gestión de memoria virtual.

## 4. kernelsim io trace --pid 4 --out trace.csv
Exporta en formato CSV el registro de operaciones de entrada/salida asociadas al proceso pid = 4.
•	Incluye eventos de lectura, escritura, interrupciones y tiempos de espera.
•	Facilita el análisis posterior o la visualización de gráficas de comportamiento de E/S.

### Plan de pruebas 
El plan de pruebas busca comprobar que cada módulo del sistema funcione correctamente de forma individual y en conjunto, garantizando resultados coherentes y medibles.

## 1. Pruebas unitarias por módulo
•	Planificador: se evaluarán los algoritmos Round Robin, manejo de prioridades, envejecimiento y cambio de proceso por preemption.
•	Memoria: se generarán trazas sintéticas para provocar fallos de página y comparar el rendimiento entre las políticas FIFO y LRU.
•	Sincronización: se probarán semáforos y monitores simulando condiciones de carrera para verificar que no ocurran bloqueos (deadlocks).
•	Comunicación (IPC): se validará el orden FIFO de entrega de mensajes y el funcionamiento correcto de los timeouts.
•	Entrada/Salida: se medirán los tiempos de respuesta del disco bajo las políticas FCFS y SCAN.

## 2. Pruebas de integración
Se combinarán procesos CPU-bound y IO-bound en una misma simulación, evaluando métricas como turnaround time y waiting time. También se harán pruebas de estrés con memoria limitada y múltiples ráfagas de E/S para analizar la estabilidad del sistema.

## 3. Reproducibilidad
Todas las ejecuciones serán deterministas al usar una semilla (--seed). Los resultados, trazas y estados finales se exportarán en JSON o CSV para su análisis o visualización en gráficos externos.

## 4. Métricas de aceptación
•	La desviación entre los valores esperados y los medidos no debe superar el 5 % en escenarios controlados.
•	Solo debe haber un proceso en estado RUNNING por tick de simulación.

## 5. Automatización
Opcionalmente, se configurará ctest o GitHub Actions para automatizar las pruebas con diferentes combinaciones de políticas y semillas, asegurando consistencia entre ejecuciones.
