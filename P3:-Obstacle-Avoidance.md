# Obstacle Avoidance
![Screenshot from 2023-10-16 00-09-03](https://github.com/mtortega2021/RoboticaMovil2023-2024/assets/92941225/e1b1f2a9-cd3b-4a41-96c3-9f9c265744ec)

## Introducción
El objetivo de esta práctica es realizar un control reactivo de deteccion y esquivar obstaculos mientras que el cohce realiza una vuelta a un circuito mediante subobjetivos marcados previamente
 
## Hardware
Como sensores contamos con una camara para poder detectar la linea y coger la imagen para luego filtrarla para poder seguir la linea.

Como actuadores tendremos el volante , las ruedas, acelerador y freno, a los cuales les mandaremos diferentes velocidades durante el circuito para alcanzar el objetivo.

## Detección De Obstaculos
En esta practica realizamos la deteccion de obstaculos con el uso del lidar, que nos devuelve la informacion de los obstaculos que tiene en lso 180º que tiene fusto delante de el. Como en la practica 1 usaremos la misma funcion parse_laser_vector que se nos proporciona que coge todas las medidas del laser y saca el ángulo y la distancia. En este caso hemos mejorado la función con una modificación en el for dado que siempre realizaba un for de 180 datos pero en algunas ocasiones el laser falla y devuelve menos valores por lo tanto realizamos un for por las medidad que haya tomado da igual que sena 180 o 30 solo va a iterar por las medidas que se hayan recogido.
 
## Pesos de las fuerzas
La fuerza resutante la realizamos sumando la fuerza atractiva de la repulsiva pero estas tienen que tener unos pesos para saber a cual le damos mas importancia en las distintas situaciones.
En un principio diseñe unos pesos iguales para las coordenadas x e y de cada fuerza, un peso para la repulsiva y otro para la atractiva; pero no llegaba a conseguir que fuera rapido en curvas y que reaccionara correctamente a los obstaculos.
Por lo tanto llegue a la conclusión de que era mas óptimo usar distintos pesos para cada componente de cada una de las fuerzas. Despues de varios dias ajustando dichos pesos, encontre unos que realizamos el trabajo mas o menos correctamente

- Pesos Fuerza Atractiva => x: 0.9 y: 0.3
- Pesos Feurza Repulsiva => x: 1.3 y: 2.6

## Software

### Funciones:
#### laser_vector
Laser_vector crea un vector con todas las medidas que recoge el laser del coche. Observamos que cuando calculamos la x y la y estas tiene dos cosas muy particulares; una de ellas es que ambas estan multiplicadas por -1, esto sirve para que la fuerza que nos devuleva sea de repulsión al obstaculo y no de atraccion hacía el. Por otro lado realizamos el vector inversamente proporcional a la distancia(d). 
Al principio implemente la fuerza como 1/distancia pero no era suficiente, por lo tanto lo cambie por 2/distancia, así el vector ademas de ser inversamente proporcional, es el doble de la distancia. Esto hace que cuando nos acerquemos a un obstaculo el vector crecerá a medida que nos acerquemos al obstaculo.Sin estas correcciones el vector actuaría al contrario, disminuiría. 
Proporciono a continuacion la implementacion de dicha función:
```python
def laser_vector(laser):
    laser_vectorized = []
    for d,a in laser:
        # (4.2.1) laser into GUI reference system
        x = (2/d) * math.cos(a) * -1
        y = (2/d) * math.sin(a) * -1
        v = (x,y)
        laser_vectorized += [v]

    laser_mean = np.mean(laser_vectorized, axis=0)
    return laser_mean
```
#### set_force
Set_force crea la fuerza resultante de la suma de la fuerza atractiva y repulsiva con sus pesos ajustados correspondientes a cada fuerza en sus componentes. 
Esta funcion recibe como argumentos la fuerza atractiva, la fuerza repulsiva ambos vectores , y dos tuplas con los pesos correspondientes a dichas fuerzas para cada componente x e y de cada fuerza.
Realizamos esta funcion para que a la hora de depurar en el ajuste de pesos, este sea mucho mas sencillo. 
Propociono a continiación la implementación de dicha función:
```python
def set_forces(force_1, force_2, values_1, values_2):
    force_total = ( values_1[0]*force_1[0] + values_2[0]*force_2[0], values_1[1]*force_1[1]+ values_2[1]*force_2[1])
    return force_total
```
#### scalar_force
La fuerza atracctiva es una fuerza muy grande dado que los subobjetivos estan a una distancia muy grande, por lo tanto la fuerza de atracción tiene un valor excesivo, por ello tenemos que escalarla a medidas asequibles para el coche.En este caso distancia máxima seran 5 metros, una distancia prudencial.
En está función realizamos esa escala, pasandole como argumento la fuerza como vector y el valor máximo que queremos.
Proporciono a continuación la implementación de dicha función.
```python
def scalar_force(force,  max_value):
    module=np.linalg.norm(force)
    if module > max_value:
        module = max_value
    force_result = (module*math.cos(atan2(force[1],force[0])), module*math.sin(atan2(force[1],force[0])))
    return force_result
```
### Mínimo Local, angulo mínimo y velocidades negativas.

#### Mínimo Local
Al implementar un fuerza resultante a traves de otras dos fuerzas, podemos encontrarnos con el problema del minimo local en el que ambas fuerzas se equibran y por lo tanto la fuerza resultante es 0. Para solucionarlo, si el coche se encunetra en dicha situacion le mandamos una velocidad linear y angular fija para que salga del minimo local.

#### Ángulo mínimo 
EL coche cuando esta en recta detecta las paredes como obstaculos, dicha fuerza resulsiva es muy pequeña pero afecta en la velocidad del coche por lo tanto para solucionar dicho problema, cuando el angulo es muy muy pequeño le mandamos al coche una velocidad angular de 0 para que el cohe no oscile y en rectas la velocidad sea mucho mayor. Con este ajuste consegimos una velocidad punta de 3.9. 

#### Velocidades negativas
Es lógico que no queremos que el coche vaya marcha atras, y no deberia hacerlo. POr lo tanto es verdad que en alguna ocasion la fuerza repulsiva actua significantemente en la velocidad linear y es posible que mande al coche ir para atras, por lo tanto, para solucionar esto si la fuerza resultante va a enviar una velocidad negativa a los motores nosotros lo ponemos a 0 para evitar que realice esa acción.

## Funcionamiento
https://youtu.be/gg_qPk180bw
https://youtu.be/TTK76-SJunc


