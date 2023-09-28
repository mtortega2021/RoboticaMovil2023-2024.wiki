# Basic Vacuum Cleaner
## Introducción
![Screenshot from 2023-09-28 22-47-43](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/0e941bc3-9ec5-41f8-878e-c8cf50b8ea32)

El objetivo de esta practica es hacer que una aspiradora tenga un comportamiento autónomo.Para ello no haremos uso de ningun mecanismo de localizacion, unicamente tendremos acceso a la informacion de los sensores. Ademas aplicaremos un algortimo diseñado para cubrir la mayor parte de la superficie en un tiempo razonable.
 
## Hardware
Como sensores contamos con un laser LIDAR 180º para saber la distancia con los obstaculos que la aspiradora se va a ir encontrando por el camino; y por otro lado los bumper que funcionaran como botenes, que al ser presionados nos indicaran que el robot a entrado en colision.

Como actuadores tendremos la ruedas del robot las cuales tienen un movimiento lineal y angular para avanzar y girar.
![Screenshot from 2023-09-28 22-50-01](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/e831430b-a7df-4518-a068-34346a012df3)

## Algoritmo

Haremos uso de las maquinas de estados, que en funcion de la informacion que recibamos de los sensores el robot actuara de una manera o de otra 

El funcionamiento principal es avanzar hasta detectar un obstaculo y esquivarlo antes de chocar, ademas implementaremos un movimeinto en espiral para avarcar mas superficie. 
La aspiradora comenzara intentando hacer una espiral ,cuando detecte un obstaculo, lo esquivara y empezará el llamado avanza choca, pasado un tiempo volvera a intentar hacer espiral y asi sucesivamente. El uso de estos dos sistemas de barrido nos ayuda a cubrir mas zonas del mapa de manera mas sencilla.

## Software
### Solucion con Bumper
- Esta solución tiene una implementación muy sencilla, se trata de un girachoca con un giro aleatorio. El funcionamiento de este, sería avanzar hasta detectar con el bumper que el robot a colisionado, retroceder y hacer un giro aleatorio y asi sucesivamente.
- Las ventajas de esta solución es que es bastante optima para limpiar, ademas es muy barata, dado que solo necesitaremos el sensor del bumper, nos ahorrariamos la compra del laser.
-Los inconvenientes es que el robot esta continuamente chocandose por lo tanto la vida util del este va a ser muy corta.

### Solución con Movimiento Aleatorio
- Se base en sacar números aleatorios contantemente y que el robot realice un choca gira pero con giros aleatrorios. 
- En este sistema tendriamos 2 estados: Avanzar y Girar. 
- Tenemos un comportamiento muy diferente cada vez que ejecutemos el programa por ello no es del todo muy fiable.

### Solución con Espirales
- En este caso el robot realizará constantemente una espiral creciente, si el robot mientras esta realizando la espiral detecta un obstáculo, lo esquivara y empezara a hacer un espiral desde cero.
- Las ventajas de este sistema es que barrer la zona usando espirales es una manera de barrir mucha superfice en un periodo de tiempo más corto. 
- El incomveniente de este es que cuando está en una zona estrecha hace mini espirales y el robot se queda en dicha zona durante mucho tiempo.

### Solución Final
- Después de estudiar y probar las distintas opciones, creo que la solución más optima es la mezcla del barrido en gira choca y espiral. El robot comienza con una espiral, al detectar un objeto lo esquiva con un giro controlado y calculado, y comenzará el gira choca y cada cierto tiempo intentará realizar una espiral. 
- En este sistema barremos mucha superficie gracias a la fusión entre los sistemas de barrido. 
- Además la vida util del robot es mucho mayor dado que el robot nunca llega a colisionar con ningún objeto.

## Implementacion Final
A continuación muestro un video del funcionamiento del algoritmo y del comportamiento del robot durante 3 minutos. La media es que en 3 min el robot consiga entre 20-30 puntos en 3 min. 
https://youtu.be/bQ36Y21JlPY