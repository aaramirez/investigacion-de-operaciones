---
titulo: "Heurísticas y metaheurísticas"
curso: "Investigación de operaciones"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Heurísticas y metaheurísticas

*Con 20 tiendas hay más de un trillón de formas de ordenar el reparto, y revisarlas una por una tomaría décadas. Pero una regla de sentido común (ir siempre a la tienda más cercana) arma en un instante una ruta de 44,34 km, y mejorarla cruce por cruce la deja en 40,71 km, que resulta ser el óptimo. Este capítulo enseña a construir una buena ruta rápido y a mejorarla: heurísticas constructivas, búsqueda local con 2-opt, recocido simulado, búsqueda tabú y algoritmos genéticos, y cuándo conviene conformarse con una muy buena solución en vez de esperar la perfecta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html.

El material de Computación está en proceso de curado: puede tener errores.

## El agente viajero y el ruteo de vehículos (VRP): por qué no se resuelven por fuerza bruta

> **Imagínalo así.** Un repartidor sale del almacén con 20 paquetes y quiere el recorrido más corto. Puede mirar el mapa y decidir «voy a la más cercana, luego a la más cercana de esa, y así». No garantiza lo mejor, pero a las diez de la mañana ya salió. Una **heurística** (*heuristic*) es esa regla práctica: da una buena respuesta rápido, sin prometer que sea la mejor.

La distribuidora reparte a **20 tiendas** repartidas por los ocho barrios de Ciudad Ejemplo, siempre desde el Almacén Puerto. Cada tienda tiene sus coordenadas en kilómetros (están en la figura), y la distancia entre dos puntos es la línea recta. La pregunta de cada mañana: ¿en qué orden se visitan las tiendas para recorrer lo menos posible? Es el **agente viajero** (*traveling salesman problem*, TSP) del [capítulo 14 de Algoritmos](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html), que allí se resolvió en los ocho barrios con fuerza bruta, ramificación y poda y vecino más cercano. Aquí el problema crece a 20 paradas y esos métodos dejan de servir.

*Diagrama: **Las 20 tiendas y el almacén.** El mapa de Ciudad Ejemplo en kilómetros con las avenidas principales en gris, el Almacén Puerto en $(1{,}8;\ 1{,}4)$ y las tiendas agrupadas por barrio: Centro tiene 4, Mirador 3, El Prado 3 y los demás barrios 2. Abajo, el tamaño del problema: $20!/2$ recorridos distintos, es decir, $1.216.451.004.088.320.000$.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-1))

Con $n$ tiendas hay $n!$ órdenes de visita. Como el recorrido es un ciclo, y recorrerlo al revés da lo mismo, los recorridos distintos son $n!/2$. Para $n = 20$:

$$
\frac{20!}{2} = 1.216.451.004.088.320.000 \approx 1{,}2 \times 10^{18}.
$$

Un computador que revise mil millones de recorridos por segundo tardaría unos **38 años**. Con 21 tiendas serían 21 veces más. Ese crecimiento factorial no se arregla con un computador mejor; se arregla con otra idea. En el [capítulo 6, «Ramificación y acotamiento y planos de corte»](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html) vimos cómo podar el árbol: sí funciona, pero con 20 puntos todavía es trabajo de solucionador (en el capítulo 14 se ve cuánto tarda). Y el problema real es más grande que el agente viajero.

El **ruteo de vehículos** (*vehicle routing problem*, VRP) agrega lo que tiene de verdad el reparto: varios camiones, cada uno con capacidad limitada, que salen del almacén y vuelven a él, y entre todos deben atender a cada tienda exactamente una vez. El agente viajero es el caso de un solo camión con capacidad infinita. Al agregar la capacidad, el problema es **NP-difícil** (*NP-hard*), igual que el agente viajero: no se conoce un algoritmo que lo resuelva siempre en tiempo polinomial, tema que se trata en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html), con la clase P y NP en el [capítulo 11](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html). Las empresas de reparto resuelven ese problema todos los días con cientos de paradas, y no esperan décadas ni la solución óptima: usan heurísticas.

Hay dos familias. Las **constructivas** (*construction heuristics*) arman una solución desde cero con una regla. Las de **mejora** (*improvement heuristics*) toman una solución y la modifican mientras así se vuelva mejor. Una **metaheurística** (*metaheuristic*) es un esquema general, no atado a un problema, que dirige a una heurística de mejora para que no se quede atascada. Este capítulo recorre las tres, en ese orden.

## Heurísticas constructivas: vecino más cercano, inserción y ahorros de Clarke y Wright

El **vecino más cercano** (*nearest neighbor*) sale del almacén y, desde donde está, va siempre a la tienda sin visitar que quede más cerca. Es la regla del repartidor de la analogía. En las 20 tiendas arma una ruta de **44,34 km**: empieza bien (Puerto, Mirador, San Rafael, Bellavista, Los Cedros, La Vega, Centro) y termina mal, porque la última tienda que queda es El Prado y el regreso al almacén es un tramo largo de 6,48 km.

La **inserción más barata** (*cheapest insertion*) arma el ciclo de otra manera: parte de un ciclo corto y, a cada paso, toma la tienda que menos alarga el ciclo y la mete entre las dos paradas donde cabe mejor. Da **42,32 km** en las mismas 20 tiendas: dos kilómetros mejor que el vecino más cercano, a cambio de revisar más posiciones.

*Diagrama: **La misma flota, dos rutas.** A la izquierda, la ruta del vecino más cercano: 44,34 km, con un regreso largo desde El Prado y varios cruces. A la derecha, esa misma ruta después de cinco inversiones de tramo (2-opt): 40,71 km, sin cruces. Los tramos nuevos van en verde. Una ruta óptima de puntos en el plano nunca se cruza a sí misma.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-2))

Ninguna de las dos reglas conoce el problema completo, y por eso se equivocan. Para el VRP, con camiones de capacidad limitada, la constructiva clásica es la de **ahorros de Clarke y Wright** (*Clarke-Wright savings*, 1964). Se parte del peor plan posible: un camión por tienda, de ida y vuelta al almacén. Después se pregunta qué pasa si dos tiendas $i$ y $j$ comparten camión, en vez de ir cada una por separado. Se ahorra un viaje de ida y uno de vuelta, y se agrega el tramo entre ambas:

$$
s_{ij} = d(0, i) + d(0, j) - d(i, j),
$$

con $0$ el almacén. Se ordenan todos los ahorros de mayor a menor y, en ese orden, se unen las rutas siempre que el camión resultante no pase de su capacidad.

*Diagrama: **Ahorros de Clarke y Wright.** A la izquierda, dos tiendas de Bellavista, B1 y B2, atendidas con dos viajes de ida y vuelta (dos veces 9,91 y dos veces 11,00 km) o con un viaje que pasa por las dos: el ahorro es $19{,}81$ km. A la derecha, los seis mayores ahorros de las 20 tiendas, que son los primeros pares que el método intenta unir.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-7))

Los mayores ahorros son de tiendas que están **lejos del almacén pero cerca entre sí**: B1 con B2 (19,81 km), E1 con E2 (19,04), R2 con B2 (15,62). Eso es lo que pide el sentido común: lo que se agrupa primero es lo que está en el mismo barrio lejano. Supongamos que cada tienda hace un pedido urgente de 2 palés (un supuesto de este capítulo, para tener una demanda concreta). Con camiones de **8 palés**, o sea 4 tiendas por ruta, el método arma el reparto en 5 rutas y 79,70 km. El óptimo exacto, calculado con un solucionador, es 79,56 km: el método de ahorros queda a **0,2 %** del óptimo. Con camiones de 5 palés (2 tiendas por ruta) da 131,23 km frente a 129,11 óptimos: 1,6 % de más.

*Diagrama: **Los ahorros de Clarke y Wright, paso a paso.** A la izquierda, el ciclo: partir de un camión por tienda, calcular y ordenar los ahorros, y para cada par comprobar si sus dos tiendas son extremos de rutas distintas y si la carga cabe en el camión; si es así se unen las rutas, y si no se salta el par. A la derecha, los siete primeros pares con camiones de 8 palés: cuatro uniones, tres saltos, y una ruta de cuatro tiendas que queda llena.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-9))

> **En la práctica.** **Dónde vive la idea.** Los solucionadores de ruteo de las empresas de reparto no esperan la solución óptima: parten de una solución constructiva y la mejoran con búsqueda local. El módulo de ruteo de OR-Tools (*Operations Research Tools*) de Google ofrece, entre otras estrategias de primera solución, la de ahorros (`SAVINGS`), y después aplica metaheurísticas como la búsqueda local guiada (*guided local search*, `GUIDED_LOCAL_SEARCH`), que castiga los tramos que aparecen en muchas soluciones para forzar rutas distintas. Se verá corriendo en la práctica que sigue.

### Práctica (en la terminal): Prepara el entorno y corre un reparto con camiones de capacidad limitada con OR-Tools

Vas a probar el módulo de ruteo de OR-Tools: arma una primera solución con los ahorros de Clarke y Wright y después la mejora con la búsqueda local guiada (*guided local search*), una metaheurística que se verá más abajo en el capítulo. Usa la carpeta `operaciones` del capítulo 5; si no la tienes, los comandos la crean. El programa solo calcula e imprime en pantalla.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install pulp highspy ortools

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install pulp highspy ortools
```

Guarda el programa como `vrp_ortools.py`. Las tiendas llevan el nombre de su barrio y un número (C por Centro, P por Puerto, M por Mirador, V por La Vega, D por El Prado, R por San Rafael, E por Los Cedros y B por Bellavista). Cada tienda recibe un pedido de 2 palés y los camiones tienen la capacidad que le pases.

```
"""Reparto con camiones de capacidad limitada (VRP) con el módulo de ruteo de OR-Tools.

Uso: python vrp_ortools.py [CAPACIDAD] [SEGUNDOS]     (por omisión, 8 palés y 5 segundos)
Cada tienda recibe un pedido urgente de 2 palés; los camiones salen y vuelven al Almacén Puerto.
"""
import math
import sys

from ortools.constraint_solver import pywrapcp, routing_enums_pb2

PUNTOS = [("Almacén", 1.8, 1.4),
          ("C1", 2.1, 4.2), ("C2", 3.2, 4.3), ("C3", 2.3, 5.2), ("C4", 3.1, 5.1), ("P1", 1.3, 1.0), ("P2", 2.4, 1.1),
          ("M1", 5.3, 2.2), ("M2", 6.4, 2.3), ("M3", 5.5, 3.2), ("V1", 5.3, 5.4), ("V2", 6.4, 5.5), ("D1", 2.9, 7.4),
          ("D2", 4.0, 7.5), ("D3", 3.1, 8.4), ("R1", 8.9, 3.8), ("R2", 10.0, 3.9), ("E1", 9.3, 7.4), ("E2", 10.4, 7.5),
          ("B1", 11.7, 1.0), ("B2", 12.8, 1.1)]
capacidad = int(sys.argv[1]) if len(sys.argv) > 1 else 8
segundos = int(sys.argv[2]) if len(sys.argv) > 2 else 5
PEDIDO = 2
camiones = len(PUNTOS) - 1                                   # de sobra: el modelo usa los que hagan falta
metros = [[round(1000 * math.dist(a[1:], b[1:])) for b in PUNTOS] for a in PUNTOS]   # enteros: milésimas de km

gestor = pywrapcp.RoutingIndexManager(len(PUNTOS), camiones, 0)
ruteo = pywrapcp.RoutingModel(gestor)
distancia = ruteo.RegisterTransitCallback(lambda i, j: metros[gestor.IndexToNode(i)][gestor.IndexToNode(j)])
ruteo.SetArcCostEvaluatorOfAllVehicles(distancia)
carga = ruteo.RegisterUnaryTransitCallback(lambda i: 0 if gestor.IndexToNode(i) == 0 else PEDIDO)
ruteo.AddDimensionWithVehicleCapacity(carga, 0, [capacidad] * camiones, True, "Carga")

parametros = pywrapcp.DefaultRoutingSearchParameters()
parametros.first_solution_strategy = routing_enums_pb2.FirstSolutionStrategy.SAVINGS          # ahorros de Clarke y Wright
inicial = ruteo.SolveWithParameters(parametros)
print(f"Ahorros (Clarke y Wright): {inicial.ObjectiveValue() / 1000:.2f} km")

parametros.local_search_metaheuristic = routing_enums_pb2.LocalSearchMetaheuristic.GUIDED_LOCAL_SEARCH
parametros.time_limit.seconds = segundos
solucion = ruteo.SolveWithParameters(parametros)
print(f"Con búsqueda local guiada, {segundos} s: {solucion.ObjectiveValue() / 1000:.2f} km")
for v in range(camiones):
    i = ruteo.Start(v)
    if ruteo.IsEnd(solucion.Value(ruteo.NextVar(i))):
        continue
    ruta = []
    while not ruteo.IsEnd(i):
        ruta.append(PUNTOS[gestor.IndexToNode(i)][0])
        i = solucion.Value(ruteo.NextVar(i))
    print(f"  Camión {v + 1}: " + " → ".join(ruta) + " → Almacén")
```

```
# Windows (PowerShell)
python vrp_ortools.py
python vrp_ortools.py 5 3
python vrp_ortools.py 10 3
python vrp_ortools.py 40 3

# macOS y Linux
python3 vrp_ortools.py
python3 vrp_ortools.py 5 3
python3 vrp_ortools.py 10 3
python3 vrp_ortools.py 40 3
```

1. Corre `vrp_ortools.py` con capacidades de 8, 5, 10 y 40 palés y anota cuántos camiones salen y cuánto cambian los kilómetros.
2. Cambia `SAVINGS` por `PATH_CHEAPEST_ARC` (cada camión va siempre al arco más barato, como el vecino más cercano) y compara el costo de la primera solución.

**Qué observar:** con 8 palés los ahorros de Clarke y Wright de OR-Tools dan 82,11 km (usa una variante, y no los 79,70 km del texto) y la búsqueda local guiada, 79,56 km con 5 camiones, el óptimo exacto; con 5 palés quedan 129,59 y con 40 palés, 40,72 km, la ruta del agente viajero (con milésimas de kilómetro redondeadas a enteros por dentro, por eso 0,01 km de diferencia). Con `PATH_CHEAPEST_ARC` la primera solución sale en 80,38 km, mejor que la de ahorros en este reparto: una constructiva clásica no siempre gana. Los números cambian apenas entre versiones de OR-Tools.

## Búsqueda local: vecindarios, 2-opt y óptimos locales

Una ruta construida se puede mejorar con pequeños cambios. La **búsqueda local** (*local search*) hace lo siguiente: dada una solución, mira sus **vecinos** (*neighbors*), las soluciones que se obtienen con un cambio chico y bien definido, y se mueve a uno que sea mejor; repite hasta que ningún vecino mejora. El conjunto de los vecinos es el **vecindario** (*neighborhood*).

El vecindario más usado para rutas es el **2-opt** (también llamado *2-exchange*, «intercambio de dos aristas»). Un movimiento 2-opt quita dos aristas de la ruta y reconecta los dos pedazos de la única otra forma posible, lo que equivale a **invertir** el tramo que quedó en medio. Si la ruta pasa por $a \to b$ y por $c \to d$, el cambio de largo es

$$
\Delta = d(a, c) + d(b, d) - d(a, b) - d(c, d),
$$

y el movimiento mejora la ruta si $\Delta < 0$.

*Diagrama: **El primer movimiento 2-opt de la ruta del vecino más cercano.** Antes: la ruta llega a V1, entra a C4, recorre C4, C2, C1, C3, D1, D3 y D2 y vuelve al almacén. Se quitan las dos aristas V1–C4 (2,22 km) y D2–almacén (6,48 km), se da vuelta al tramo del medio y se ponen V1–D2 (2,47 km) y C4–almacén (3,92 km). El cambio es $2{,}47 + 3{,}92 - 2{,}22 - 6{,}48 = -2{,}313$ km.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-3))

Aplicado a la ruta de 44,34 km, el 2-opt hace 5 mejoras seguidas que ahorran 2,313; 0,061; 0,613; 0,151 y 0,495 km, y se detiene en **40,71 km**, sin ningún cruce. Aquí coincide con el **óptimo**, confirmado con un solucionador, pero no es una garantía: más abajo se ve que desde otras rutas de partida el 2-opt se detiene antes. Que la ruta final no tenga cruces sí tiene explicación: un recorrido de puntos en el plano que se cruza a sí mismo siempre se puede acortar con un 2-opt, así que cualquier ruta óptima es una ruta sin cruces. Pero la lógica no se invierte: no cruzarse es necesario para ser óptima, no suficiente.

> **Laboratorio interactivo: Rutas de reparto en un mapa: construye una ruta y mejórala con 2-opt, cruce por cruce**
>
> Elige cómo se construye la ruta de partida (vecino más cercano, inserción más barata, el orden de la lista o una ruta al azar) y pulsa «Una mejora de 2-opt» para que quite un cruce a la vez, o «Hasta el óptimo local» para correr todas. Compara cuántas mejoras necesita cada partida y a cuántos kilómetros llega. Parte del vecino más cercano: ¿llega a los 40,71 km? Parte de la inserción más barata: ¿se queda corto?
>
> 2-opt quita dos tramos de la ruta y los reemplaza invirtiendo el pedazo de en medio (como en la figura del capítulo). Solo acepta el cambio si la ruta queda más corta. Cuando ya ningún par de tramos mejora, la ruta es un **óptimo local**: no hay un movimiento 2-opt que la acorte, aunque quizá exista otra ruta mejor. Las distancias son en línea recta entre las coordenadas del mapa de la ciudad.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-lab-1

No hay garantía de que la búsqueda local llegue al óptimo. Se detiene en un **óptimo local** (*local optimum*): una solución sin vecinos mejores, pero que puede estar lejos del mejor global. La imagen es la de un excursionista que sube siempre por la pendiente más empinada y se detiene en la primera cima, sin saber que hay un pico más alto en otro valle. En las 20 tiendas, la ruta de inserción más barata (42,32 km) mejora a 40,95 km con 2 movimientos y se queda ahí: es un óptimo local, 0,24 km por encima del óptimo. Y desde 10 rutas al azar (con el simulador de los laboratorios, semillas 1 a 10), el 2-opt puro termina en promedio en 42,00 km, y solo 2 de las 10 llegan a 40,71.

Dos reglas para elegir el movimiento son la de **primera mejora** (*first improvement*), que toma el primer vecino que mejora, y la de **mejor mejora** (*best improvement*), que revisa todo el vecindario y toma el mejor. La primera es más rápida por paso; la segunda, más cuidadosa. Con $n$ tiendas el vecindario 2-opt tiene del orden de $n^2/2$ vecinos: 190 con $n = 20$, unas 5.000 con $n = 100$.

## Recocido simulado: aceptar empeorar a veces

Para salir de una cima local hay que aceptar, a veces, bajar. El **recocido simulado** (*simulated annealing*), propuesto por Scott Kirkpatrick y colaboradores en 1983, copia el enfriamiento lento de un metal: caliente, los átomos se mueven mucho y se acomodan; frío, se quedan quietos en una estructura estable. En el algoritmo, la «temperatura» $T$ controla cuánto se acepta empeorar.

En cada paso se elige un vecino al azar (con 2-opt, dos posiciones al azar y se invierte el tramo) y se calcula el cambio de costo $\Delta$. Si el vecino mejora ($\Delta \le 0$), se acepta. Si empeora, se acepta de todos modos **con probabilidad**

$$
P = e^{-\Delta / T}.
$$

Con $T$ grande casi todo se acepta y la búsqueda explora; con $T$ pequeña solo se acepta lo que mejora y la búsqueda se comporta como la local. Cada cierto número de pasos la temperatura se multiplica por un factor de enfriamiento $\alpha < 1$ y el proceso termina cuando $T$ baja de un mínimo.

*Diagrama: **El recocido simulado.** A la izquierda, el ciclo: partir de una ruta y una temperatura $T_0$, elegir un vecino al azar, calcular $\Delta$, aceptar si $\Delta \le 0$ o con probabilidad $e^{-\Delta/T}$ si no, enfriar ($T \leftarrow \alpha T$) tras varios pasos y terminar cuando $T$ baja del mínimo. A la derecha, la probabilidad de aceptar un empeoramiento de 1 km: 13,5 % con $T = 0{,}5$, 60,7 % con $T = 2$ y 95,1 % con $T = 20$.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-4))

Dos números mandan: la temperatura inicial $T_0$ y el factor $\alpha$. En las 20 tiendas, con 100 pasos por temperatura y partiendo de la misma ruta al azar de 118,9 km (la **semilla** (*seed*) 1: el número que fija la secuencia de azar, para poder repetir la corrida), tres ajustes dan tres historias distintas. La búsqueda local pura, desde esa misma ruta, se detiene en 43,34 km:

*Diagrama: **Tres corridas del recocido, misma ruta de partida.** Con $T_0 = 0{,}05$ y $\alpha = 0{,}8$ se enfría casi de inmediato: acepta solo 2 empeoramientos y se queda en 41,36 km, un óptimo local (con $\alpha = 0{,}9$ esa misma semilla tuvo suerte y llegó a 40,71, por eso conviene mirar varias semillas). Con $T_0 = 2$ y $\alpha = 0{,}95$ acepta 218 empeoramientos, baja despacio y llega a 40,71 km, el óptimo, en 9.901 pasos. Con $T_0 = 20$ y $\alpha = 0{,}8$ se mueve mucho al principio, enfría rápido y termina en 41,01 km en 3.322 pasos.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-5))

Y no es un golpe de suerte de una semilla. En 10 corridas con semillas distintas (el programa de la práctica), el ajuste del medio ($T_0 = 2$, $\alpha = 0{,}95$) da en promedio 40,74 km y nunca pasa de 40,95; el que enfría de inmediato promedia 41,93 y llega a 44,14; el que se mueve mucho y enfría rápido promedia 41,34. Eso muestra la regla práctica: la temperatura inicial debe permitir aceptar empeoramientos del tamaño de los saltos típicos de la ruta (aquí, del orden de 1 a 5 km), y el enfriamiento debe ser lo bastante lento para que la búsqueda se asiente.

> **Laboratorio interactivo: Recocido simulado: mueve la temperatura inicial y el enfriamiento y mira cómo escapa o se atasca**
>
> Parte del ajuste del medio con la semilla 1: la curva del costo baja desde 118,9 km, sube y baja y se asienta en 40,71 km, mientras la búsqueda local pura desde la misma ruta se queda en 43,34. Baja $T_0$ a 0,05 y $\alpha$ a 0,8 y mira cómo se queda en 41,36 km; con $\alpha = 0{,}95$ esa semilla igual llega al óptimo, así que cambia la semilla para ver que el resultado depende del azar. Sube $\alpha$ a 0,995 y mira cuántos pasos más hace.
>
> En cada paso se elige al azar un tramo de la ruta y se invierte (un movimiento 2-opt aleatorio). Si acorta la ruta, se acepta. Si la alarga Δ km, se acepta con probabilidad e^−Δ/T. Después de 100 pasos con la misma temperatura, T se multiplica por α, hasta llegar a 0,01 km. Con la misma semilla el resultado es siempre el mismo; cámbiala para ver otra corrida. «Búsqueda local» es 2-opt puro desde la misma ruta: solo baja, nunca sube.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-lab-2

El recocido no garantiza el óptimo, pero tiene un resultado teórico bonito: si el enfriamiento es lo bastante lento (logarítmico), converge al óptimo global con probabilidad 1. En la práctica nadie enfría tan despacio; se prueba con unos pocos valores y se toma el que funciona.

### Práctica (en la terminal): Corre el vecino más cercano, el 2-opt y el recocido simulado en las 20 tiendas

Vas a escribir el programa que construye la ruta del vecino más cercano, la mejora con 2-opt y la compara con el recocido simulado en 10 corridas. Usa la carpeta `operaciones` y el entorno virtual de la práctica de ruteo de arriba (la opción `--exacto` usa PuLP y HiGHS, que ya se instalaron allí). El programa solo calcula e imprime en pantalla.

Guarda el programa como `rutas.py`. Las tiendas llevan el nombre de su barrio y un número, como en la práctica anterior.

```
"""Rutas de reparto de la distribuidora: vecino más cercano, 2-opt y recocido simulado sobre las 20 tiendas.

Uso: python rutas.py             las tres heurísticas
     python rutas.py --exacto    además, el óptimo con HiGHS (tarda unos 30 segundos)
"""
import math
import random
import statistics
import sys
import time

# Almacén Puerto y las 20 tiendas, en km sobre el mapa de Ciudad Ejemplo
PUNTOS = [("Almacén", 1.8, 1.4),
          ("C1", 2.1, 4.2), ("C2", 3.2, 4.3), ("C3", 2.3, 5.2), ("C4", 3.1, 5.1), ("P1", 1.3, 1.0), ("P2", 2.4, 1.1),
          ("M1", 5.3, 2.2), ("M2", 6.4, 2.3), ("M3", 5.5, 3.2), ("V1", 5.3, 5.4), ("V2", 6.4, 5.5), ("D1", 2.9, 7.4),
          ("D2", 4.0, 7.5), ("D3", 3.1, 8.4), ("R1", 8.9, 3.8), ("R2", 10.0, 3.9), ("E1", 9.3, 7.4), ("E2", 10.4, 7.5),
          ("B1", 11.7, 1.0), ("B2", 12.8, 1.1)]
N = len(PUNTOS)
D = [[math.dist(a[1:], b[1:]) for b in PUNTOS] for a in PUNTOS]

def largo(ruta):
    return sum(D[ruta[i]][ruta[(i + 1) % N]] for i in range(N))

def vecino_mas_cercano():
    ruta, resto = [0], set(range(1, N))
    while resto:
        j = min(resto, key=lambda j: D[ruta[-1]][j])
        ruta.append(j)
        resto.remove(j)
    return ruta

def cambio_2opt(ruta, i, k):
    """Cuánto cambia el largo si se invierte el tramo ruta[i..k] (negativo = mejora)."""
    a, b, c, d = ruta[i - 1], ruta[i], ruta[k], ruta[(k + 1) % N]
    return D[a][c] + D[b][d] - D[a][b] - D[c][d]

def dos_opt(ruta):
    ruta, mejoras, hay = ruta[:], 0, True
    while hay:
        hay = False
        for i in range(1, N - 1):
            for k in range(i + 1, N):
                if cambio_2opt(ruta, i, k) < -1e-9:
                    ruta[i:k + 1] = reversed(ruta[i:k + 1])
                    mejoras += 1
                    hay = True
    return ruta, mejoras

def recocido(inicial, t0, alfa, semilla, pasos_por_t=100, t_min=0.01):
    azar = random.Random(semilla)
    ruta, costo = inicial[:], largo(inicial)
    mejor, costo_mejor, t = ruta[:], costo, t0
    while t > t_min:
        for _ in range(pasos_por_t):
            i, k = sorted(azar.sample(range(1, N), 2))
            d = cambio_2opt(ruta, i, k)
            if d <= 0 or azar.random() < math.exp(-d / t):
                ruta[i:k + 1] = reversed(ruta[i:k + 1])
                costo += d
                if costo < costo_mejor - 1e-12:
                    mejor, costo_mejor = ruta[:], costo
        t *= alfa
    return mejor, costo_mejor

def nombres(ruta):
    return " → ".join(PUNTOS[i][0] for i in ruta) + " → Almacén"

vecino = vecino_mas_cercano()
print(f"Vecino más cercano: {largo(vecino):.2f} km")
mejorada, mejoras = dos_opt(vecino)
print(f"Después de 2-opt:   {largo(mejorada):.2f} km con {mejoras} mejoras")
print(nombres(mejorada))

print("\nRecocido simulado desde 10 rutas al azar (semillas 1 a 10):")
for t0, alfa in ((0.05, 0.9), (2, 0.95), (20, 0.8)):
    finales = []
    t_ini = time.time()
    for semilla in range(1, 11):
        inicial = list(range(1, N))
        random.Random(100 + semilla).shuffle(inicial)
        finales.append(recocido([0] + inicial, t0, alfa, semilla)[1])
    print(f"  T0 = {t0:<4} alfa = {alfa:<4} media {statistics.mean(finales):.2f} km, "
          f"mínimo {min(finales):.2f}, máximo {max(finales):.2f}  ({time.time() - t_ini:.1f} s)")

if "--exacto" in sys.argv:
    import pulp  # PuLP 4: pip install pulp highspy
    p = pulp.LpProblem("ruta", pulp.LpMinimize)
    x = {(i, j): p.add_variable(f"e_{i}_{j}", cat="Binary") for i in range(N) for j in range(N) if i != j}
    u = {i: p.add_variable(f"u_{i}", 1, N - 1) for i in range(1, N)}
    p += pulp.lpSum(D[i][j] * x[i, j] for i, j in x)
    for i in range(N):
        p += pulp.lpSum(x[i, j] for j in range(N) if j != i) == 1       # sale una vez de cada punto
        p += pulp.lpSum(x[j, i] for j in range(N) if j != i) == 1       # llega una vez a cada punto
    for i in range(1, N):
        for j in range(1, N):
            if i != j:
                p += u[i] - u[j] + (N - 1) * x[i, j] <= N - 2           # Miller, Tucker y Zemlin: sin subciclos
    inicio = time.time()
    p.solve(pulp.HiGHS(msg=False, timeLimit=300))
    print(f"\nÓptimo con HiGHS: {pulp.value(p.objective):.2f} km en {time.time() - inicio:.0f} s")
```

```
# Windows (PowerShell)
python rutas.py
python rutas.py --exacto

# macOS y Linux
python3 rutas.py
python3 rutas.py --exacto
```

1. Corre `rutas.py` y compara el vecino más cercano con la ruta después de 2-opt.
2. Mira la tabla del recocido: media, mínimo y máximo de 10 corridas por cada ajuste. Cambia en el código el `0.05` por `5` y vuelve a correr.
3. Corre `rutas.py --exacto` (tarda de medio minuto a un par de minutos, según el computador) y compara con el óptimo de HiGHS.

**Qué observar:** Python escribe el punto decimal donde el texto lleva coma. El vecino más cercano da 44,34 km y el 2-opt lo deja en 40,71 km con 5 mejoras. En el recocido, el ajuste del medio ($T_0 = 2$, $\alpha = 0{,}95$) da media 40,74 y máximo 40,95; el que enfría de inmediato ($T_0 = 0{,}05$, $\alpha = 0{,}9$) llega a 44,14 en el peor caso. Con `--exacto`, HiGHS termina en 40,71 km: las heurísticas encontraron el óptimo sin saber que lo era.

## Búsqueda tabú y búsqueda en vecindarios variables

El recocido sale de las cimas con el azar. La **búsqueda tabú** (*tabu search*), de Fred Glover (1986), lo hace con memoria. En cada paso toma el mejor vecino, **aunque empeore la solución**, y recuerda lo que acaba de hacer para no deshacerlo: guarda en una **lista tabú** (*tabu list*) las últimas $k$ aristas que quitó y no permite volver a ponerlas durante esos $k$ pasos. Sin esa lista, el algoritmo bajaría un escalón y volvería a subirlo en el siguiente paso, y se quedaría dando vueltas; con ella, está obligado a explorar otro lado. A $k$ se le llama la **memoria** (*tabu tenure*). Una regla de **aspiración** (*aspiration criterion*) permite romper el tabú si el movimiento llevaría a una solución mejor que cualquiera vista.

En las 20 tiendas, partiendo de 10 rutas al azar y con 60 iteraciones (con el simulador de los laboratorios, semillas 1 a 10), la búsqueda tabú con memoria 10 llega al óptimo de 40,71 km en **9 de las 10** partidas; con memoria 5, en 8; con memoria 0 (sin lista tabú), en 3. Recordar lo que se acaba de hacer pesa más que cualquier otra cosa. Pero la memoria demasiado larga también es mala: bloquea tantos movimientos que la búsqueda se asfixia.

*Diagrama: **La búsqueda tabú, paso a paso.** A la izquierda, el ciclo: mirar los 190 vecinos 2-opt, descartar los que ponen una arista de la lista tabú (salvo que superen a la mejor ruta vista), elegir el mejor de los permitidos aunque empeore, aplicarlo y anotar en la lista las aristas que quitó durante $k$ pasos. A la derecha, de 10 rutas al azar, cuántas llegan al óptimo según la memoria $k$: 9 con 10, 8 con 5 y 3 sin lista.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-8))

La **búsqueda en vecindarios variables** (*variable neighborhood search*, VNS) usa otra idea: no hay un único vecindario, hay varios, y un óptimo local de uno puede no serlo del otro. Se hace búsqueda local con el 2-opt; cuando se atasca, se **sacude** la solución con un cambio más grande (por ejemplo, mover varias tiendas de lugar a la vez) y se vuelve a mejorar con 2-opt. Si la solución nueva es mejor, se queda con ella; si no, se prueba una sacudida de otro tamaño. Es la idea del excursionista que, tras llegar a una cima, baja unos cientos de metros por otro camino antes de volver a subir.

## Algoritmos genéticos y colonias de hormigas

Un **algoritmo genético** (*genetic algorithm*, GA), de John Holland (años 70), copia la evolución. En vez de una sola solución, mantiene una **población** (*population*) de soluciones y en cada **generación** (*generation*) hace cuatro cosas:

1. **Evalúa** cada individuo: su costo es su **aptitud** (*fitness*).
2. **Selecciona** padres, favoreciendo a los mejores (por ejemplo, con un **torneo**, *tournament*: se eligen dos al azar y gana el mejor).
3. **Cruza** (*crossover*) a los padres para formar hijos que combinan lo bueno de cada uno.
4. **Muta** (*mutation*) a algunos hijos con un cambio pequeño al azar, para que entre variedad nueva. El mejor de la generación pasa intacto a la siguiente (**elitismo**, *elitism*).

Para el VRP hay un truco elegante, de Christian Prins (2004): el individuo no es el conjunto de rutas, sino un solo orden de visita de todas las tiendas, como si hubiera un camión gigante. Para evaluarlo, un pequeño programa dinámico lo **parte** en el mejor número de rutas respetando la capacidad (en cada punto decide si el camión actual sigue o vuelve al almacén). Así el cruce solo tiene que combinar órdenes, y la capacidad la cuida la partición. El cruce más usado para órdenes es el **cruce de orden** (*order crossover*, OX): se copia un bloque del padre A y el resto de las tiendas se completan en el orden en que aparecen en el padre B.

*Diagrama: **El algoritmo genético para las rutas.** Arriba, el ciclo: evaluar cada ruta con la partición óptima en camiones, elegir padres por torneo, cruzarlos con OX, mutar invirtiendo un tramo y formar la generación siguiente conservando al mejor. Abajo, un cruce OX con 8 tiendas: el padre A aporta el bloque 3 4 5 y el padre B completa el resto en su orden (8, 2, 7, 1, 6); el hijo es 1 6 3 4 5 8 2 7.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-6))

Con camiones de 8 palés (el supuesto de pedidos de 2 palés por tienda), población de 60, 200 generaciones y 20 % de mutación, el algoritmo genético (con el simulador de los laboratorios, semilla 1) encuentra el reparto de **79,56 km**, el óptimo exacto, y lo hace con una generación 0 que midió 109,23 km. En 10 corridas, con las semillas 1 a 10, promedia 79,81 km. Con una población diminuta (20 individuos y 30 generaciones) promedia 91,62: **el tamaño de la población y el número de generaciones son el presupuesto de cómputo**, y sin él el método no llega.

> **Laboratorio interactivo: Un algoritmo genético para el VRP: la mejor ruta de cada generación y la curva de costo**
>
> Elige la capacidad de los camiones (5, 8, 10 o 40 palés; con 40 es el agente viajero). Desliza la generación para ver cómo la mejor ruta de cada generación se acorta y cómo la curva de costo baja rápido al principio y luego se aplana. Baja la población a 10 y mira cuánto se queda lejos del óptimo; sube la mutación y mira si ayuda o estorba.
>
> Cada pedido urgente es de 2 palés por tienda (40 palés en total; dato del laboratorio, no de la distribuidora). Un individuo es un orden de visita de las 20 tiendas; para saber cuántos camiones salen se corta ese orden en tramos que respeten la capacidad con programación dinámica y se suma el recorrido de cada tramo desde el almacén y de vuelta. Los óptimos exactos salen de un modelo de partición de conjuntos resuelto con HiGHS: 129,11 km (5 palés), 79,56 (8), 71,74 (10) y 40,71 (40). El algoritmo genético corre completo al cambiar cualquier control; el control «generación» solo mueve lo que se muestra.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-lab-3

Las **colonias de hormigas** (*ant colony optimization*, ACO), de Marco Dorigo (1992), copian a las hormigas que encuentran el camino más corto a la comida. Cada hormiga arma una ruta por probabilidad, y cada tramo tiene una cantidad de **feromona** (*pheromone*): las hormigas eligen con más probabilidad los tramos con más feromona y más cortos. Después de cada ronda, la feromona se evapora un poco y se refuerza en los tramos de las mejores rutas. Con el tiempo, los tramos que forman buenas rutas se llenan de feromona y los demás se olvidan. Funciona bien en rutas, pero igual que el recocido, el tabú y el genético, es solo un esquema: el modelo calcula el costo de las soluciones, y el esquema decide cómo buscar. Lo que orienta la búsqueda cambia de uno a otro: en las hormigas es la feromona (la memoria colectiva de los tramos que formaron buenas rutas), en el recocido la regla de aceptación, en el tabú la lista tabú y en el genético la selección y el cruce.

Todas estas metaheurísticas comparten una receta: una forma de **explorar** (amplia, sin miedo a empeorar) y una de **explotar** (afinar lo bueno que se encontró). El recocido regula eso con la temperatura, el tabú con la memoria, el genético con la población y la mutación.

## Las garantías de aproximación están en Algoritmos avanzados

Las heurísticas de este capítulo no prometen nada: el recocido, el tabú y el genético pueden dar 40,71 km un día y 44 el siguiente. Existe otra familia de métodos que **sí** garantiza qué tan lejos del óptimo puede quedar la respuesta, los **algoritmos de aproximación** (*approximation algorithms*). Para el agente viajero con distancias que cumplen la **desigualdad triangular** (*triangle inequality*: ir directo de A a C nunca es más largo que pasar por B), el algoritmo de Christofides (1976) siempre da una ruta de a lo sumo 1,5 veces el óptimo. Esas garantías se demuestran en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html), y aquí no se repiten.

Entonces, ¿por qué se usan heurísticas sin garantía? Porque la garantía del peor caso suele ser mucho más pesimista que lo que pasa en la práctica: Christofides promete 50 % de más y el 2-opt, en las 20 tiendas, encontró el óptimo. Cuando hace falta una cota, la da el solucionador: el [capítulo 14, «Solucionadores en la práctica y el plan completo de la distribuidora»](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) resuelve las mismas 20 tiendas con HiGHS, mide cuánto tarda en **demostrar** el óptimo que el 2-opt halló en milisegundos, y muestra cuándo la mejor opción es combinar ambos.

> **Un caso real.** **Rutas de reparto para cientos de paradas.** Un operador de reparto de una región parte cada mañana de un depósito con cientos de pedidos y una flota de camiones. Esperar la ruta óptima no es opción: los pedidos entran hasta la hora de salida. Su sistema arma una solución con una heurística constructiva y, durante los minutos que quedan, la mejora con búsqueda local y un recocido o un tabú, y sale con lo mejor que haya hasta entonces. Un buen plan a las siete de la mañana vale más que el óptimo a las diez.

## La idea clave

El agente viajero con 20 tiendas tiene $20!/2 \approx 1{,}2 \times 10^{18}$ recorridos y el ruteo con camiones de capacidad limitada es igual de difícil, así que se usan **heurísticas**: una constructiva arma una ruta (vecino más cercano 44,34 km; inserción 42,32 km; ahorros de Clarke y Wright para varios camiones), la **búsqueda local** la mejora con el 2-opt hasta un óptimo local (40,71 km, que aquí es el óptimo), y las **metaheurísticas** escapan de los óptimos locales: el recocido aceptando empeorar con probabilidad $e^{-\Delta/T}$, el tabú con memoria de lo que acaba de hacer y el genético con una población que se cruza y muta. Ninguna garantiza el óptimo, y los parámetros (temperatura, memoria, población) son un presupuesto de cómputo. Una buena solución a tiempo vale más que la óptima demasiado tarde.

## Pruébate

### Pruébate

- **¿Por qué 20 tiendas ya son demasiadas para revisar todos los recorridos?**
  Respuesta: Hay $20!/2 \approx 1{,}2 \times 10^{18}$ recorridos; a mil millones por segundo se tardarían unos 38 años.
- **La ruta del vecino más cercano mide 44,34 km y la del 2-opt, 40,71. ¿Cuánto mejoró en porcentaje y por qué sigue siendo una heurística?**
  Respuesta: Mejoró $(44{,}34 - 40{,}71)/44{,}34 \approx 8{,}2\ \%$. Sigue siendo una heurística porque no garantiza el óptimo: aquí lo alcanzó, pero desde la inserción más barata se queda en 40,95 km.
- **Una ruta pasa por $a \to b$ y por $c \to d$, con $d(a, b) = 2$, $d(c, d) = 6$, $d(a, c) = 2{,}5$ y $d(b, d) = 4$. ¿Conviene el movimiento 2-opt?**
  Respuesta: $\Delta = 2{,}5 + 4 - 2 - 6 = -1{,}5 < 0$: sí, ahorra 1,5 km.
- **Si dos tiendas están a 10 km del almacén y a 1 km entre sí, ¿cuánto ahorra Clarke y Wright por compartir camión?**
  Respuesta: $s = 10 + 10 - 1 = 19$ km.
- **En el recocido, ¿qué probabilidad hay de aceptar un empeoramiento de 2 km con $T = 2$, y por qué importa?**
  Respuesta: $e^{-2/2} = e^{-1} \approx 36{,}8\ \%$. Con $T$ pequeña esa probabilidad se acerca a cero y el recocido se vuelve una búsqueda local que se atasca en el primer óptimo local.
- **¿Qué problema resuelve la lista tabú y qué pasa si es demasiado larga?**
  Respuesta: Evita deshacer el último movimiento y dar vueltas en el mismo valle. Si es demasiado larga bloquea tantos movimientos que la búsqueda no encuentra ninguno permitido y se asfixia.
- **En un algoritmo genético para el VRP, ¿qué hace la partición dinámica?**
  Respuesta: Convierte un solo orden de visita en las rutas de camiones de mínimo costo que respetan la capacidad, así el cruce no tiene que cuidar la capacidad.
- **Una heurística da 41 km y el solucionador, tras 5 minutos, informa una cota inferior de 40 km. ¿Qué se sabe del óptimo?**
  Respuesta: Está entre 40 y 41 km: la heurística está a lo sumo a 2,5 % del óptimo ($1/40$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el 3-opt y la heurística de Lin y Kernighan, y por qué los solucionadores de ruteo de verdad usan movimientos más grandes que el 2-opt?
   Pista: busca «Lin–Kernighan heuristic TSP».
2. ¿Qué enfriamientos usan los recocidos de la práctica (geométrico, logarítmico, adaptativo) y en qué se diferencian?
   Pista: busca «simulated annealing cooling schedule».
3. ¿Qué es la búsqueda local guiada que usa OR-Tools y en qué se diferencia del tabú?
   Pista: busca «guided local search penalizes features».
4. ¿Qué problemas de ruteo agregan ventanas de tiempo (*time windows*) y por qué son más difíciles que el VRP con capacidades?
   Pista: busca «vehicle routing time windows heuristics».
5. ¿Qué dice el teorema «no free lunch» sobre comparar metaheurísticas entre sí?
   Pista: busca «no free lunch theorem optimization Wolpert Macready».

## Para saber más

### Para saber más

- [Wikipedia, «Travelling salesman problem»](https://en.wikipedia.org/wiki/Travelling_salesman_problem) · historia, heurísticas y cotas del agente viajero, en inglés
- [Wikipedia, «Vehicle routing problem»](https://en.wikipedia.org/wiki/Vehicle_routing_problem) · variantes del ruteo de vehículos, en inglés
- [Wikipedia, «Simulated annealing»](https://en.wikipedia.org/wiki/Simulated_annealing) · el algoritmo y su analogía física, en inglés
- [Wikipedia, «Tabu search»](https://en.wikipedia.org/wiki/Tabu_search) · la búsqueda con memoria, en inglés
- [Wikipedia, «2-opt»](https://en.wikipedia.org/wiki/2-opt) · el movimiento de las rutas sin cruces, en inglés
- [Guía de ruteo de OR-Tools](https://developers.google.com/optimization/routing) · el módulo de ruteo de vehículos de la práctica, en inglés
