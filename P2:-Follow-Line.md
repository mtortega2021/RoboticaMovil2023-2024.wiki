# Follow Line
![Screenshot from 2023-10-16 00-09-03](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/e1b1f2a9-cd3b-4a41-96c3-9f9c265744ec)

## Introducción
El objetivo de esta practica es aprender a hacer y ajustar un PID para que un formula 1 siga una linea para realizar un recorrido por una pista de carreras. Además, este debe de realizarlo lo mas rapido posible.
 
## Hardware
Como sensores contamos con una camara para poder detectar la linea y coger la imagen para luego filtrarla para poder seguir la linea.

Como actuadores tendremos el volante , las ruedas, acelerador y freno, a los cuales les mandaremos diferentes velocidades durante le circuito para alcanzar el objetivo.

## PID

"PID" significa "Proportional Integral Derivative" en inglés, y se refiere a un tipo de controlador utilizado en sistemas de control automático. El controlador PID ajusta una variable de salida en un proceso o sistema con el objetivo de mantener una variable medida lo más cercana posible a un valor de referencia deseado.

    Proporcional (P): La acción proporcional responde proporcionalmente al error actual entre la variable medida y el valor de referencia. Cuanto mayor es el error, mayor es la corrección aplicada.

    Integral (I): La acción integral toma en cuenta la acumulación de errores a lo largo del tiempo y ajusta la salida en función de esta acumulación. Esto es útil para corregir errores persistentes.

    Derivativo (D): La acción derivativa considera la tasa de cambio del error y ajusta la salida en función de esta tasa de cambio. Esto ayuda a evitar oscilaciones y a mejorar la respuesta del sistema.

El controlador PID combina estas tres acciones para proporcionar un control preciso y estable en una amplia gama de sistemas y procesos. Es ampliamente utilizado en áreas como la automatización industrial, robótica, sistemas de calefacción, ventilación y aire acondicionado, entre otros.

## Software
### Solución con solo un PID angular 
Con esta solucion el formula una con un PD angular ajustado podia realizar la vuelta completa siguiendo la linea perfectamente.
-Ventajas: implementacion muy sencilla.
-Desventajas: Velocidad muy muy baja.
Cuando implemente esta solución, solo tube que ajustar el proporcional del angular y marcar una velocidad lineal de 4 y el coche realizaba la vuelta perfectamente, sin embargo su tiempo por vuelta era muy extenso, por lo tanto esta solución no era factible.

### Solución con un PID angular y linear 
Con esta solución corregiamos ese incomveniente de la anterior solución dado que controlábamos la velocidad dependiendo del error que tuvieramos en cada instante.
-La implentación de esta solución es un poco compleja dado que hay que encontrar un PID angular y linear que funcione tanto en recta como en curva. 
Al implementar esta solución consegui resultados mucho mejores con tiempos mucho mas bajos pero el formula 1 en algunas curvas no sigue la linea tan bien como en el caso anterior. 

### Solución con cuatro PIDs
Con esta solución conseguimos arreglar todas las desventajas de los anteriores casos. Tendriamos un PID angular y linear para rectas y otro pid angular y linear para curvas. 
_ La ventaja de esta solución, es que al controlar en todo momento y actuar de manera muy diferente en las distintas situaciones en las que te puedes encontrar en todo el recorrido, el coche realiza muchísimo mejor su trabajo y su tiempo por vuelta se reduce muchísimo.
- La complicacion de esta solución es la coordinación entre los distintos PIDs y la detección de las curvas y las rectas.


## Implementación Final
Me quedé sin tiempo para poder terminar la solución con cuatro PIDs, por lo tanto implementé la solución de dos PIDs.
Preferí entregar un práctica que haga su trabajo más o menos, a una práctica a medias y que no realice absolutamnete nada.
Finalmente apliqué un PD angular con los siguientes valores:
- Kp_angular = 0.002854852
- Kd_angular = 0.02653248
Y un P para la lineal para frenar en las curvas y acelerar en las rectas:
- Kp_lineal = 0.0134

https://youtu.be/bQ36Y21JlPY

## Dificultades
### Ajustar el PID 
### Detección de curvas mediante el error 
