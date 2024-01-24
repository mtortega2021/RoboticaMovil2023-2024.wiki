# Introducción
En esta práctica implementaremos un sitema de autolocalizacion mediante el método de Monte Carlo, este es muy usado en el ámbito de la robótica. Tendremos un escenario en el que tendremos un robot parecido a un rumba equipado con un sensor laser y este se irá moviendo por las habitaciones hasta encontrar el punto en el que se encuentra del mapa.

# Monte Carlo Laser Localization
El método de Montecarlo (Monte Carlo) para la localización de robots es una técnica probabilística utilizada para estimar la posición y orientación de un robot móvil en un entorno desconocido. En el contexto de la autolocalización basada en láser, este método se conoce como "Monte Carlo Laser Localization" o MCL.

A continuación, se explica el método MCL de manera general:
### 1. Representación del Estado:
Partículas: La posición del robot se representa mediante un conjunto de partículas. Cada partícula es una hipótesis sobre la ubicación del robot en el entorno. Inicialmente, estas partículas se distribuyen aleatoriamente en el espacio.
### 2. Actualización de Partículas:
Predicción del Movimiento: Con cada movimiento del robot, se actualizan las partículas en función del modelo de movimiento del robot. Cada partícula se mueve de acuerdo con el movimiento previsto, pero se introduce ruido para reflejar la incertidumbre en el sistema.
Corrección mediante Observaciones del Láser: Después de que el robot realiza mediciones láser, se evalúa la probabilidad de que cada partícula coincida con las observaciones reales. Se utiliza la información del láser para ajustar las ponderaciones de las partículas. Las partículas que están más en línea con las observaciones tienen una mayor probabilidad.
### 3. Resampling (Re-muestreo):
Selección Ponderada: Se seleccionan nuevas partículas con una probabilidad proporcional a sus ponderaciones. Las partículas que tienen una mayor probabilidad de coincidir con las observaciones se seleccionan con mayor frecuencia, mientras que las partículas menos probables se descartan o se seleccionan con menor frecuencia.
Reemplazo: Se reemplazan las partículas antiguas con las nuevas seleccionadas, y se repite el proceso.

### 4. Iteración:
Repetición del Proceso: Los pasos de predicción, corrección y resampling se repiten con cada movimiento y observación subsiguientes del robot.
### 5. Convergencia:
Convergencia a la Posición Correcta: Con el tiempo, las partículas convergen hacia la verdadera posición del robot a medida que se refina la estimación basada en las observaciones y el movimiento del robot.

El MCL es un enfoque poderoso para la autolocalización, ya que permite manejar la incertidumbre en el movimiento y las mediciones. Al ajustar continuamente las partículas en función de las observaciones y el movimiento, el método MCL proporciona una estimación más precisa de la posición del robot en el entorno.

# Implementación 
## Inicialización de Partículas (initialize_particles):
Lanzamos un número determinado de partículas en el mapa con posiciones y orientaciones aleatorias. Es crucial asegurarse de que las partículas no se coloquen en posiciones ocupadas por objetos en el mapa, ya que estas no serían ubicaciones viables para el robot.
## Cálculo de Pesos (compute_weights):
Calculamos los pesos en función de la similitud entre las mediciones reales del láser del robot y las mediciones virtuales generadas desde cada una de las partículas. Establecemos un límite superior de 0.8 para el peso máximo de una partícula, proporcionando una medida más realista. Dado que calcular la similitud para todas las mediciones del láser puede ser computacionalmente costoso, optamos por comparar solo una selección de ellas.
## Movimiento del robot:
El robot se mueve con una velocidad lineal y angular fija en esta implementación. Idealmente, se podría mejorar esta parte implementando un sistema de barrido similar a la práctica 1 de la asignatura de Robótica Móvil. Esto permitiría detectar posibles colisiones y realizar movimientos más realistas y controlados.en la que detecta si se va a chocar y asi realizar un movimiento mucho mas real y mucho mas controlado.
# A futuro
Me gustaría mejorar la parte de autolocalización, ya que las partículas actuales no se acercan lo suficiente al robot o, si lo hacen, requieren un tiempo superior al esperado. Además, planeo implementar un control de movimiento más sofisticado que incluya una función para verificar la presencia de objetos a distancias peligrosas. Esto permitirá al robot ajustar su trayectoria de movimiento para evitar colisiones y mejorar la seguridad durante la navegación.
