# Introduccion
La práctica tiene como objetivo implementar la lógica del algoritmo de planificación de trayectorias conocido como Gradient Path Planning (GPP). Este algoritmo se utiliza en el campo de la robótica y sistemas autónomos para encontrar rutas eficientes desde un punto de inicio hasta un destino, tomando en cuenta las variaciones de pendiente en el espacio de configuración. En otras palabras, se aprovecha la información sobre la inclinación del terreno (gradiente) para guiar la generación de la trayectoria.
# Gradient Path Planning
El Gradient Path Planning (GPP) es un algoritmo de planificación de trayectorias que se utiliza en robótica y sistemas autónomos para encontrar una ruta eficiente desde un punto de inicio hasta un destino, considerando gradientes en el espacio de configuración. Este enfoque utiliza información sobre la pendiente del terreno (gradiente) para guiar la planificación de la trayectoria.

![image](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/d9db6c49-f431-4cf1-a99f-e7569c73e235)

# Software
## Creación de mapa de costes/gradiente
### Mapa de Entrada:
Se parte de un mapa blanco y negro donde los obstáculos tienen un valor de 0 y los espacios libres un valor de 255.

### Algoritmo de Creación del Mapa de Gradiente:
-Se inserta el nodo objetivo en una cola de prioridad.
-Se extrae un nodo de la cola de prioridad.
-Si el nodo es el nodo de inicio, se termina.
-Si el nodo es un obstáculo, se guarda en otra lista y se vuelve al paso 2.
-Se asigna un peso a los vecinos del nodo si no se les había asignado previamente.
-Se insertan los vecinos del nodo en la cola de prioridad.
-Se vuelve al paso 2.

### Resultados del Mapa:
El mapa generado inicia en el destino y se extiende más allá de la posición del vehículo.
## Navegacion siguiendo la trayectoria del gradiente.
### Búsqueda del Punto con Menor Costo:
Se realiza una búsqueda del punto con menor costo en una ventana de 5 x 5 en el mapa de gradiente.

### Movimiento a lo Largo de la Trayectoria:
Se mueve el vehículo siguiendo la dirección de la trayectoria encontrada hasta alcanzar el objetivo.

## Implementacion 
### Mapa de gradiente
![Screenshot from 2023-12-05 22-40-01](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/c762f8e8-fab1-4cee-8759-eaefc1bd32ec)
### Trayectoria 
A la hora de sequir la trayectoria , no he conseguido que funcione, pero hya distintas maneras de implemntar la busqueda del punto con menor coste.
#### Recorriendo todos los puntos y mirando su coste 
#### Con una cola de prioridad.
A la hora de implemntarlo me veo con problemas y no se si es del calculo del punto con coste minimo o a la hora de pasarlo a velocidades del coche. 
## Resultado final 
[Screencast from 12-05-2023 10:44:56 PM.webm](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/7fa6a140-f1c1-4a60-a536-e228247f7ea6)

