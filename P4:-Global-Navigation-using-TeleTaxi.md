# Introduccion
El propósito de esta práctica es implementar la lógica del algoritmo de planificación de trayectorias conocido como Gradient Path Planning (GPP). Este algoritmo, utilizado en el ámbito de la robótica y sistemas autónomos, tiene como objetivo encontrar rutas eficientes desde un punto de inicio hasta un destino, teniendo en cuenta las variaciones de pendiente en el espacio de configuración. En otras palabras, aprovecha la información sobre la inclinación del terreno (gradiente) para guiar la generación de la trayectoria.

![image](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/d9db6c49-f431-4cf1-a99f-e7569c73e235)

# Software
## Creación de mapa de costes/gradiente
### Mapa de Entrada:
Partimos de un mapa blanco y negro donde los obstáculos tienen un valor de 0 y los espacios libres un valor de 255.

### Algoritmo de Creación del Mapa de Gradiente:
1) Se inserta el nodo objetivo en una cola de prioridad.
2) Se extrae un nodo de la cola de prioridad.
3) Si el nodo es el nodo de inicio, se concluye.
4) Si el nodo es un obstáculo, se guarda en otra lista y se regresa al paso 2.
5) Se asigna un peso a los vecinos del nodo si no se les había asignado previamente.
6) Se insertan los vecinos del nodo en la cola de prioridad.
7) Se regresa al paso 2.

## Implementacion 
### Mapa de gradiente
![Screenshot from 2023-12-05 22-40-01](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/c762f8e8-fab1-4cee-8759-eaefc1bd32ec)
En este mapa hemos agrandado los obstaculos para evitar que el coche vaya pegado a los obstaculos y por lo tanto tome una ruta peligrosa aunque mas eficiente, de esta manera el coche ira mas o menos por el medio de los pasillos o calles.

### Trayectoria 
Para implementar la navegación del vehículo mediante el mapa de gradiente, se siguen los siguientes pasos:

1) Se selecciona una ventana de 5 por 5 alrededor de la posición actual del vehículo.
2) Se introducen todos los vecinos en una Priority Queue con su costo y ubicación en el mapa.
3) Se extrae un nodo de la Priority Queue.
4) Se calcula el módulo y el ángulo y se asignan a la velocidad lineal y angular, respectivamente.

De esta manera, el vehículo debería navegar siguiendo el mapa del gradiente.
## Resultado final 
[Screencast from 12-05-2023 10:44:56 PM.webm](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/7fa6a140-f1c1-4a60-a536-e228247f7ea6)

