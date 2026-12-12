---
titulo: "Ramificación y acotamiento y planos de corte"
curso: "Investigación de operaciones"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ramificación y acotamiento y planos de corte

*Para elegir 5 camiones grandes y ningún pequeño bastaron siete problemas lineales, no los 25 planes enteros que caben en el presupuesto. Ese es el truco de ramificar y acotar: partir el problema en dos con una variable fraccionaria, resolver cada mitad como un problema lineal, y descartar ramas enteras cuando su cota ya no puede mejorar el mejor plan conocido. Este capítulo dibuja el árbol nodo a nodo, compara las estrategias para recorrerlo, deduce un corte de Gomory que deja la región factible exactamente en los enteros, y muestra qué hace un solucionador moderno que mezcla las dos ideas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Ramificar: dividir el problema en dos con una variable fraccionaria

El capítulo anterior terminó con una pregunta pendiente: si un problema entero con $n$ decisiones de sí o no tiene $2^n$ combinaciones, ¿cómo lo resuelve un solucionador sin revisarlas todas? La respuesta tiene dos ideas que se usan juntas. La primera es **ramificar** (*branching*): dividir el problema en subproblemas más chicos. La segunda, acotar, viene en la sección siguiente.

> **Imagínalo así.** Un jefe de bodega busca en qué parte de un almacén de cuatro pisos está una caja. No abre todas las puertas en orden. Pregunta: «¿está en los pisos de arriba o en los de abajo?». Con la respuesta tacha la mitad del edificio y vuelve a preguntar dentro de lo que queda. Y si alguien le asegura que en los pisos de arriba no puede estar la caja (porque ahí solo hay mercadería de otra familia), no sube. Ramificar es hacer esa pregunta; acotar es el aviso que ahorra subir.

Se parte del problema de la compra de camiones del [capítulo 5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html): $\max\ 8G + 5P$ con $9G + 5P \le 45$, $G + P \le 6$, $G$ y $P$ enteros. Su **relajación lineal** (*linear relaxation*), el mismo problema sin la exigencia de enteros, tiene como óptimo $(G, P) = (3{,}75;\ 2{,}25)$ con 41,25. Es el **nodo raíz** (*root node*) de un árbol. Como $G = 3{,}75$ no es entero, se elige esa variable y se mira lo que dice un entero sobre ella: $G$ puede ser $3$ o menos, o $4$ o más, y no puede estar entre medio. Se crean dos subproblemas, cada uno con una restricción nueva:

- el **hijo izquierdo**, con $G \le 3$;
- el **hijo derecho**, con $G \ge 4$.

Cada hijo es de nuevo un problema entero con la misma forma que el original, y se resuelve igual: con su relajación lineal.

**Teorema 6.1** (ramificar no pierde ningún entero). Sea $v$ el valor no entero de una variable entera $x_j$ en la solución de la relajación de un problema. Los dos subproblemas, con $x_j \le \lfloor v \rfloor$ y con $x_j \ge \lceil v \rceil$, contienen juntos todas las soluciones enteras factibles del problema original, y ninguno contiene la solución fraccionaria actual.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#c6-ramificar).** Como $v$ no es entero, $\lceil v \rceil = \lfloor v \rfloor + 1$. Una solución entera factible tiene $x_j$ entero: o es a lo sumo $\lfloor v \rfloor$ o es al menos $\lfloor v \rfloor + 1 = \lceil v \rceil$, porque no hay enteros entre los dos. Está, entonces, en uno de los dos subproblemas. Y la solución fraccionaria actual tiene $x_j = v$, con $\lfloor v \rfloor < v < \lceil v \rceil$: no cumple ninguna de las dos desigualdades nuevas. $\blacksquare$

∎

La segunda mitad del teorema es la que hace avanzar el método: cada ramificación **elimina** el punto fraccionario que la causó, de modo que la relajación de los hijos da otro vértice. En el árbol de la compra de camiones, la región de los enteros se parte así: la rama $G \le 3$ queda con el vértice $(3, 3)$ y la rama $G \ge 4$, con $(4;\ 1{,}8)$. La franja $3 < G < 4$ desaparece, y con ella el punto $(3{,}75;\ 2{,}25)$; pero nadie perdió un solo punto entero, porque en esa franja no había ninguno.

*Diagrama: **Ramificar parte la región.** La región factible de la compra de camiones con las ramas dibujadas como rectas. La franja $3 < G < 4$ (en rosa) se descarta porque no contiene enteros; dentro de $G \ge 4$, la rama $P \le 1$ conserva el óptimo $(5, 0)$ y la rama $P \ge 2$ queda vacía por el presupuesto. A la derecha, qué hace cada ramificación.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-3))

¿Qué variable se elige cuando hay varias fraccionarias? Con una regla simple, la primera. Los solucionadores usan reglas más finas: la **más fraccionaria** (la más cercana a $0{,}5$), los **pseudocostos** (*pseudocosts*: cuánto empeoró la cota las veces que se ramificó esa variable) o la **ramificación fuerte** (*strong branching*: probar la ramificación en varias candidatas y quedarse con la que más baje la cota). Elegir bien la variable puede cambiar el tamaño del árbol por un factor de cien.

## Acotar con la relajación lineal y podar por cota, por infactibilidad y por integralidad

Resolver la relajación de cada nodo hace dos cosas. Da una **cota** (*bound*): en un problema de maximizar, ninguna solución entera del subárbol puede valer más que la relajación de su nodo. Y puede dar, con suerte, una solución entera, que es un plan de verdad. La mejor solución entera encontrada hasta el momento se llama **incumbente** (*incumbent*) y es una cota en sentido contrario: el óptimo vale al menos eso. Si la cota de un subárbol no supera a la incumbente, el subárbol entero se puede **podar** (*prune*) sin visitarlo.

Hay tres razones para podar un nodo:

1. **Por infactibilidad** (*by infeasibility*): la relajación no tiene solución. Si ni siquiera con enteros relajados hay un plan, con enteros tampoco.
2. **Por cota** (*by bound*): el valor de la relajación no supera a la incumbente. Ningún entero del subárbol puede ganarle.
3. **Por integralidad** (*by integrality*): la relajación ya es entera. Es la mejor solución de ese subárbol; si supera a la incumbente, pasa a serlo, y el nodo termina.

**Teorema 6.2** (podar por cota es seguro). Sea $\bar z$ el valor de la incumbente (un plan entero factible) y sea $z_N$ el valor óptimo de la relajación de un nodo $N$, de un problema de maximización. Si $z_N \le \bar z$, ningún plan entero del subárbol de $N$ vale más que $\bar z$, y se puede descartar sin perder el óptimo.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#c6-poda).** Todo plan entero del subárbol de $N$ es factible para la relajación de $N$ (sección 5 del capítulo 5), así que vale a lo sumo $z_N$. Como $z_N \le \bar z$, vale a lo sumo $\bar z$, que ya se tiene. Descartar el subárbol deja intacto el máximo entre los planes conocidos y los que quedan por explorar. $\blacksquare$

∎

Todo junto es el algoritmo, que se repite en cada nodo:

*Diagrama: **Ramificar y acotar.** Se resuelve la relajación de la raíz. Mientras haya nodos abiertos, se elige uno, se resuelve su relajación y se decide: infactible, se poda; si no supera a la incumbente, se poda por cota; si es entera, es la nueva incumbente; si no, se ramifica en una variable fraccionaria y los dos hijos se agregan a la lista. Cuando la lista queda vacía, la incumbente es el óptimo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-1))

Aplicado a la compra de camiones, con la regla de visitar primero la rama $\le$ y seguir en profundidad, el método recorre siete nodos:

| Nodo | Subproblema | Relajación | $z$ | Qué pasa |
|---|---|---|---|---|
| 1 | raíz | $(3{,}75;\ 2{,}25)$ | 41,25 | fraccionaria: ramifica en $G$ |
| 2 | $G \le 3$ | $(3, 3)$ | 39 | entera: **incumbente 39** |
| 3 | $G \ge 4$ | $(4;\ 1{,}8)$ | 41 | fraccionaria: ramifica en $P$ |
| 4 | $G \ge 4,\ P \le 1$ | $(4{,}44;\ 1)$ | 40,56 | fraccionaria: ramifica en $G$ |
| 5 | $\ldots,\ G \le 4$ | $(4, 1)$ | 37 | **poda por cota** (37 ≤ 39) |
| 6 | $\ldots,\ G \ge 5$ | $(5, 0)$ | 40 | entera: **incumbente 40** |
| 7 | $G \ge 4,\ P \ge 2$ | — | — | **poda por infactibilidad** (cuesta 46 mil) |

Al terminar la lista de nodos abiertos, la incumbente es el óptimo: 5 camiones grandes y ningún pequeño, con 40 palés por viaje. El método resolvió siete problemas lineales; la enumeración habría mirado los 25 planes enteros factibles. En un problema con 5 binarias el ahorro es poco; con 50, el árbol suele tener miles de nodos y no $2^{50}$.

*Diagrama: **El árbol de siete nodos.** Cada nodo muestra su orden de visita, la relajación y su valor $z$. En azul, los que se ramifican; en verde, los de solución entera; en blanco, el podado por cota; en rosa, el infactible. Los rótulos de las aristas son las restricciones nuevas. La incumbente pasa de 39 (nodo 2) a 40 (nodo 6), y el nodo 5 se poda porque 37 no supera a 39.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-2))

> **Laboratorio interactivo: El árbol de ramificación y acotamiento que crece nodo a nodo**
>
> Pulsa «Siguiente nodo» siete veces con los valores por omisión y mira cómo la cota superior baja de 41,25 a 40 y la mejor entera sube de 39 a 40 hasta que se encuentran. Luego cambia la estrategia y reinicia: con 26 mil y 6 plazas, «rama ≥ primero» visita 13 nodos y «mejor cota», 5.
>
> El problema es el de la compra de camiones: max 8 G + 5 P con 9 G + 5 P ≤ presupuesto y G + P ≤ plazas. Cada nodo resuelve la relajación lineal con las cotas de sus ramas; el número del nodo es su orden de visita. Con los valores por omisión, cualquier estrategia visita 7 nodos; prueba 26 mil y 6 plazas con «rama ≥ primero» y con «mejor cota»: 13 contra 5.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-lab-1

## Estrategias de búsqueda: primero en profundidad, mejor cota y la brecha de optimalidad

Una vez que hay una lista de nodos abiertos, ¿cuál se visita primero? Es la **estrategia de búsqueda** (*node selection*), y hay dos clásicas.

**Primero en profundidad** (*depth-first*): se sigue por uno de los hijos recién creados hasta llegar a una hoja y luego se vuelve hacia atrás. Es el orden de la tabla anterior. Gasta poca memoria (solo guarda el camino y los hermanos pendientes) y encuentra planes enteros pronto, porque baja hasta una hoja; pero puede perderse un buen rato en una rama mala. Y el orden de los hijos importa: con la rama $\ge$ primero, la compra de camiones llega a la incumbente 40 en el nodo 5 en vez del 6, pero el nodo $G \le 3$ queda para el final, y es el que se poda.

**Mejor cota primero** (*best-bound* o *best-first*): se toma el nodo abierto cuya cota es la mejor, el más prometedor. Tiene una virtud teórica: solo expande nodos cuya cota es mejor que el óptimo (y los empates), y ningún otro orden con las mismas reglas de ramificación y poda expande menos. Su costo es la memoria: guarda todos los nodos abiertos, y puede tardar en encontrar el primer plan entero porque trabaja en lo más alto del árbol.

*Diagrama: **Tres estrategias, el mismo problema.** El árbol de la compra de camiones con el orden de visita de cada nodo según la estrategia. Con los datos de siempre las tres visitan 7 nodos; con 26 mil USD de presupuesto y 6 plazas, «rama $\ge$ primero» visita 13 y las otras dos, 5. El óptimo, 25 palés por viaje, es el mismo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-4))

En el problema de 45 mil, las tres estrategias visitan siete nodos; el problema es demasiado pequeño para que la diferencia importe. Con 26 mil de presupuesto, el óptimo es 5 camiones pequeños (25 palés por viaje), y la profundidad con la rama $\le$ primero visita 5 nodos, la de rama $\ge$ primero 13 y la de mejor cota 5. En un modelo grande, las diferencias son de órdenes de magnitud. Los solucionadores combinan las dos: **se sumergen** (*dive*) en profundidad hasta una hoja para obtener pronto una incumbente, y vuelven al mejor nodo abierto para subir la cota.

**La brecha.** Con una incumbente $\bar z$ y la mejor cota que sigue abierta $\bar b$ (el mayor valor de relajación entre los nodos abiertos, que es una cota para el óptimo), la **brecha de optimalidad** (*optimality gap*) es

$$
\text{brecha} = \frac{\bar b - \bar z}{|\bar z|}.
$$

Dice cuán lejos puede estar la incumbente del óptimo: si la brecha es 2 %, el plan en mano no es más que 2 % peor que el mejor posible, aunque no se sepa cuál es. En la compra de camiones, con la profundidad primero, después del nodo 2 la incumbente es 39 y la cota, 41,25: brecha del 5,8 %. Tras el nodo 6 la incumbente es 40 y queda abierto el nodo $P \ge 2$ con cota 41: brecha de 2,5 %. Al visitar el nodo 7 no queda ningún nodo abierto, la cota baja a 40 y la brecha es cero. Con la mejor cota primero, la cota cae más rápido: después del paso 5 ya es 40,56 (brecha de 4,0 %) mientras la profundidad sigue en 41.

La brecha es lo que un solucionador muestra mientras trabaja, y permite **detenerlo** a tiempo. Un problema grande puede tardar horas en cerrar la última fracción, y a la gerencia le sirve un plan garantizado a menos del 1 % del óptimo en diez minutos. HiGHS se detiene por omisión cuando la brecha baja de 0,01 % (lo dice en su informe: `Gap 0% (tolerance: 0.01%)`), y se le puede pedir otro límite de brecha o de tiempo. Es la base del laboratorio del [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html).

### Práctica (en la terminal): Escribe el método a mano en Python y compáralo con HiGHS

Vas a guardar un programa corto que ejecuta ramificar y acotar sobre la compra de camiones, con las tres estrategias, y lo compara con la respuesta del solucionador. Necesita SciPy y NumPy en el entorno virtual de la carpeta `operaciones`. No toca archivos.

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
pip install scipy numpy

# macOS y Linux
cd operaciones
source .venv/bin/activate
pip install scipy numpy
```

Guarda el programa como `camiones.py`. Cada nodo resuelve su relajación con `linprog` y las cotas de sus ramas; `milp` es la versión entera de SciPy, que por dentro usa HiGHS.

```
"""Ramificación y acotamiento a mano para la compra de camiones, y la respuesta de HiGHS.

Uso: python camiones.py [profundidad|mayor|mejor] [PRESUPUESTO] [PLAZAS]
  profundidad  profundidad primero, rama "<=" primero (la del capítulo)
  mayor        profundidad primero, rama ">=" primero
  mejor        mejor cota primero
"""
import math
import sys

import numpy as np
from scipy.optimize import Bounds, LinearConstraint, linprog, milp

estrategia = sys.argv[1] if len(sys.argv) > 1 else "profundidad"
presupuesto = float(sys.argv[2]) if len(sys.argv) > 2 else 45
plazas = float(sys.argv[3]) if len(sys.argv) > 3 else 6

c = [-8, -5]                       # linprog minimiza: se cambia el signo de 8 G + 5 P
A = [[9, 5], [1, 1]]
b = [presupuesto, plazas]

incumbente, mejor = -math.inf, None
abiertos = [([(0, None), (0, None)], "raíz", math.inf)]   # (cotas de G y P, nombre, cota del padre)
visitados = 0
while abiertos:
    if estrategia == "mejor":
        abiertos.sort(key=lambda n: -n[2])               # el orden es estable: a igual cota, el más antiguo
        cotas, nombre, _ = abiertos.pop(0)
    else:
        cotas, nombre, _ = abiertos.pop()
    visitados += 1
    r = linprog(c, A_ub=A, b_ub=b, bounds=cotas, method="highs")
    if r.status != 0:
        print(f"nodo {visitados} ({nombre}): infactible -> podar")
        continue
    z, x = -r.fun, r.x
    if z <= incumbente + 1e-9:
        print(f"nodo {visitados} ({nombre}): z = {z:.2f} <= incumbente {incumbente:.0f} -> podar por cota")
        continue
    fraccionarias = [i for i in range(2) if abs(x[i] - round(x[i])) > 1e-6]
    if not fraccionarias:
        incumbente, mejor = z, np.round(x)
        print(f"nodo {visitados} ({nombre}): (G, P) = {tuple(int(v) for v in mejor)}, z = {z:.0f}, entera -> nueva incumbente")
        continue
    i = fraccionarias[0]
    v, var = x[i], "GP"[i]
    print(f"nodo {visitados} ({nombre}): (G, P) = ({x[0]:.2f}, {x[1]:.2f}), z = {z:.2f} -> ramificar en {var} = {v:.2f}")
    abajo, arriba = list(cotas), list(cotas)
    abajo[i] = (cotas[i][0], math.floor(v))
    arriba[i] = (math.ceil(v), cotas[i][1])
    hijos = [(abajo, f"{var} <= {math.floor(v)}", z), (arriba, f"{var} >= {math.ceil(v)}", z)]
    abiertos.extend(reversed(hijos) if estrategia == "profundidad" else hijos)

print(f"{visitados} nodos; óptimo z = {incumbente:.0f} con (G, P) = {tuple(int(v) for v in mejor)}")

# Lo mismo con el solucionador: programación lineal entera mixta de SciPy (HiGHS por dentro)
r = milp(c, constraints=LinearConstraint(A, ub=b), integrality=[1, 1], bounds=Bounds(0, np.inf))
print(f"milp: (G, P) = {tuple(int(round(v)) for v in r.x)}, z = {-r.fun:.0f}, nodos = {r.mip_node_count}, brecha = {r.mip_gap:.0%}")
```

```
# Windows (PowerShell)
python camiones.py
python camiones.py mayor
python camiones.py mejor
python camiones.py profundidad 26 6
python camiones.py mayor 26 6
python camiones.py mejor 26 6

# macOS y Linux
python3 camiones.py
python3 camiones.py mayor
python3 camiones.py mejor
python3 camiones.py profundidad 26 6
python3 camiones.py mayor 26 6
python3 camiones.py mejor 26 6
```

1. Corre sin argumentos y compara las siete líneas con la tabla de arriba.
2. Prueba `mayor` y `mejor` y mira el orden en que aparecen los nodos y cuándo se poda el de $G \le 3$.
3. Repite las tres estrategias con 26 mil de presupuesto y 6 plazas.

**Qué observar:** con los datos por omisión la salida tiene siete nodos, con la incumbente 39 en el nodo 2 y 40 en el nodo 6, la poda por cota del nodo 5 (37 ≤ 39) y la infactibilidad del nodo 7, y termina en «óptimo z = 40 con (G, P) = (5, 0)». `mayor` y `mejor` también visitan siete nodos, en otro orden. Con 26 mil y 6 plazas, `profundidad` y `mejor` visitan 5 nodos y `mayor`, 13, y las tres llegan a z = 25 con (G, P) = (0, 5). La última línea, la de `milp`, da el mismo óptimo con solo 1 nodo y brecha 0 %: el solucionador no hizo el árbol de la tabla porque encontró el 40 con una heurística (sección 6) y probó la cota con otras técnicas (sección 5).

## Planos de corte de Gomory: recortar el poliedro sin perder puntos enteros

Ramificar es una forma de acercarse a los enteros: parte la región. Otra es **cortar** (*cutting*): agregar una desigualdad que deje fuera el vértice fraccionario sin quitar ningún punto entero factible. Esa desigualdad se llama **plano de corte** (*cutting plane*) o simplemente **corte** (*cut*). Ralph Gomory lo propuso en 1958 y fue el primer método general con garantía de terminar en un número finito de pasos.

> **Imagínalo así.** Un carpintero tiene un tablero de forma irregular y sabe que solo le interesan las posiciones marcadas con clavos, que están todas dentro. Pule los bordes que sobran, siguiendo con una regla de punta a punta entre dos clavos vecinos, y el tablero queda más chico, pero sigue incluyendo todos los clavos. Si pule hasta que cada esquina del tablero es un clavo, trabajar sobre las esquinas es trabajar sobre los clavos. El corte es esa regla, y el pulido ideal deja la **envolvente convexa** de los puntos enteros.

**Cómo se deduce un corte.** Se parte de la tabla óptima de la relajación (capítulo 3). En la compra de camiones, con las holguras $s_1 = 45 - 9G - 5P$ y $s_2 = 6 - G - P$, la base óptima es $\{G, P\}$ y las dos filas de la tabla dicen

$$
G + \tfrac14 s_1 - \tfrac54 s_2 = \tfrac{15}{4}, \qquad P - \tfrac14 s_1 + \tfrac94 s_2 = \tfrac94.
$$

Las dos son fraccionarias. Se toma la de $G$. La idea es la **parte fraccionaria** (*fractional part*) $\{a\} = a - \lfloor a \rfloor$: la de $\tfrac14$ es $\tfrac14$; la de $-\tfrac54$ es $\tfrac34$ (porque $-\tfrac54 = -2 + \tfrac34$); y la de $\tfrac{15}{4}$ es $\tfrac34$. El **corte de Gomory** dice que la suma de las holguras ponderadas por las partes fraccionarias de sus coeficientes debe ser al menos la parte fraccionaria del lado derecho:

$$
\tfrac14 s_1 + \tfrac34 s_2 \ge \tfrac34 \quad\Longleftrightarrow\quad s_1 + 3s_2 \ge 3.
$$

Sustituyendo las holguras, $(45 - 9G - 5P) + 3(6 - G - P) \ge 3$, es decir $63 - 12G - 8P \ge 3$, y de ahí:

$$
3G + 2P \le 15.
$$

Este corte deja fuera el vértice $(3{,}75;\ 2{,}25)$, porque $3 \cdot 3{,}75 + 2 \cdot 2{,}25 = 15{,}75 > 15$. Y deja dentro todos los puntos enteros factibles: el $(5, 0)$ da 15, el $(3, 3)$ da 15, y el resto da menos. La región se recorta al cuadrilátero con vértices $(0, 0)$, $(5, 0)$, $(3, 3)$ y $(0, 6)$, que es exactamente la envolvente convexa de los 25 puntos enteros. Con el corte, el vértice óptimo es $(5, 0)$ con 40, y es entero: **un solo corte resolvió el problema**.

*Diagrama: **Un corte de Gomory.** La región factible de la compra de camiones recortada por $3G + 2P \le 15$. La recta pasa por los puntos enteros $(5, 0)$ y $(3, 3)$ y deja fuera el triángulo rosa con la solución fraccionaria $(3{,}75;\ 2{,}25)$. A la derecha, el cálculo del corte desde la fila de $G$ de la tabla óptima.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-5))

**Teorema 6.3** (el corte de Gomory es válido y corta). Sea una fila de la tabla óptima de un problema entero, $x_B + \sum_{j \in N} a_j x_j = b$, con todas las variables enteras no negativas (las holguras incluidas, lo que ocurre cuando los coeficientes y los lados derechos de las restricciones son enteros), $b$ fraccionario y $N$ las variables no básicas. Entonces $\sum_{j \in N} \{a_j\}\, x_j \ge \{b\}$ lo cumple todo punto entero factible, y no lo cumple la solución básica actual.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#c6-gomory).** Se separa cada coeficiente en parte entera y fraccionaria, $a_j = \lfloor a_j \rfloor + \{a_j\}$, y lo mismo con $b$. La fila queda $x_B + \sum_j \lfloor a_j \rfloor x_j - \lfloor b \rfloor = \{b\} - \sum_j \{a_j\}\, x_j$. Para un punto entero, el lado izquierdo es un entero, así que $\{b\} - \sum_j \{a_j\}\, x_j$ es entero. Además es menor o igual que $\{b\} < 1$, porque $\sum_j \{a_j\}\, x_j \ge 0$ (partes fraccionarias y variables no negativas); un entero menor que 1 es a lo sumo 0, y de ahí $\sum_j \{a_j\}\, x_j \ge \{b\}$. La solución básica actual tiene todas las no básicas en 0: la suma vale 0, que es menor que $\{b\} > 0$, y la incumple. $\blacksquare$

∎

Un corte no siempre resuelve el problema, y depende de la fila elegida. Con la fila de $P$ en vez de la de $G$ se obtiene $7G + 4P \le 35$, que también recorta el vértice pero deja un nuevo vértice fraccionario, $(11/3;\ 7/3)$ con 41; hacen falta tres cortes ($7G + 4P \le 35$, $5G + 3P \le 25$ y $3G + 2P \le 15$) para llegar al mismo $(5, 0)$. Con 35 mil de presupuesto bastan 1 corte desde la fila de $P$ y 2 desde la de $G$; con 26 mil, 2 y 3. Gomory demostró que, repitiendo la idea con reglas de elección cuidadosas, el método termina en un número finito de cortes para problemas enteros puros; en la práctica sufre de errores numéricos, porque los coeficientes se llenan de fracciones, y por sí solo es demasiado lento. Pero como **complemento** de ramificar es muy útil, y es lo que hacen los solucionadores.

> **Laboratorio interactivo: Agrega un corte de Gomory y mira cómo el polígono se recorta hasta que el vértice óptimo es entero**
>
> Pulsa «Agregar un corte de Gomory» con los datos por omisión: un solo corte lleva el vértice a $(5, 0)$ con 40. Reinicia, elige la fila de $P$ y compara: tres cortes. Cambia el presupuesto a 26 mil y mira cuántos hacen falta. Con 55 mil, el vértice de la relajación ya es entero.
>
> El corte sale de la fila de la tabla óptima del símplex cuyo valor es fraccionario: se toman las partes fraccionarias de los coeficientes (x − ⌊x⌋) y se exige que la suma ponderada de las holguras sea al menos la parte fraccionaria del lado derecho. Cada corte se escribe con coeficientes enteros, así que las holguras siguientes también son enteras y el método se puede repetir. Con 45 mil y 6 plazas basta un corte desde la fila de G y hacen falta tres desde la de P; con 35 mil son 2 y 1, con 26 mil, 3 y 2, y con 55 mil el vértice de la relajación ya es entero.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-lab-2

## Ramificación y corte: lo que hacen los solucionadores modernos

Ramificar y cortar se complementan. Cortar mejora la cota de cada nodo; ramificar divide. En 1987, Manfred Padberg y Giovanni Rinaldi resolvieron un agente viajero de 532 ciudades combinando las dos ideas, y la técnica se llamó **ramificación y corte** (*branch and cut*). Hoy es el núcleo de los solucionadores de enteros (HiGHS, SCIP, *Solving Constraint Integer Programs*, Gurobi y CPLEX, de IBM). Un solucionador de enteros moderno hace, en orden:

1. **Preprocesar** (*presolve*): quita variables y filas que sobran, aprieta las cotas y ajusta los valores de $M$ del capítulo 5 con lo que descubre. Un modelo bien preprocesado puede ser mucho más chico.
2. **Resolver la raíz con rondas de cortes**: resuelve la relajación, agrega cortes (de Gomory, de cobertura para mochilas, de redondeo MIR, *mixed-integer rounding*, y de flujos), vuelve a resolver, y repite mientras la cota mejore.
3. **Buscar soluciones con heurísticas primales** desde el principio (sección 6), para tener una incumbente cuanto antes.
4. **Ramificar y acotar** con la regla de ramificación y la estrategia de búsqueda de las secciones anteriores, con cortes en los nodos y heurísticas cada cierto número de nodos.

*Diagrama: **Cuatro etapas de un solucionador moderno.** Preprocesar, resolver la raíz con cortes, buscar con heurísticas y ramificar. Debajo, cuatro líneas del registro de HiGHS 1.16 con 35 almacenes candidatos (el modelo del capítulo 5): una heurística da la primera solución, la raíz da la cota 1.649,7 (brecha de 36,4 %), 237 cortes y una sub-búsqueda la suben a 2.030, y la brecha se cierra en el único nodo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-6))

Se ve en el registro de la práctica del capítulo 5. Estas son sus líneas con 35 candidatos (`python almacenes.py 30`):

```
 J       0       0         0   0.00%   -inf            2594               Large        0      0      0         0     0.0s
         0       0         0   0.00%   1649.714286     2594              36.40%        0      0      0        43     0.0s
 L       0       0         0   0.00%   2030            2030               0.00%      237     34      0        92     0.1s
         1       0         1 100.00%   2030            2030               0.00%      237     34      0       243     0.1s
```

La primera línea, marcada con `J` (*feasibility jump*, un salto de factibilidad), es una heurística que encuentra la incumbente 2.594 antes de resolver nada. La segunda es la relajación de la raíz: cota 1.649,7, brecha de 36,4 %. La tercera, marcada con `L` (una sub-búsqueda), llega después de que 237 cortes subieron la cota hasta 2.030, igual a la incumbente: brecha 0 %. Toda la optimalidad quedó demostrada en la raíz, con un nodo. Es una instancia fácil, pero ya muestra el reparto del trabajo: **la mayor parte de lo que se gana viene de la cota de la raíz**, y el árbol solo hace falta cuando la brecha sigue abierta. Con 65 candidatos el mismo solucionador visita unos 29 nodos y con 125, unos 51: la brecha de la raíz ya no se cierra sola.

Dos detalles que ahorran nodos. Si todos los coeficientes del objetivo son enteros y las variables enteras, el valor de cualquier plan entero es un entero, así que la cota de un nodo se puede **redondear hacia abajo**: 41,25 pasa a 41 y 40,56 pasa a 40. HiGHS lo anuncia en su registro (`Objective function is integral with scale 1`). Y los solucionadores guardan **conflictos** (*conflict analysis*): cuando un nodo es infactible, anotan qué combinación de decisiones lo causó, para no repetirla en otras ramas.

## Heurísticas primales y por qué un buen primer plan acelera todo

Una **heurística primal** (*primal heuristic*) es un procedimiento que busca soluciones factibles sin garantía de optimalidad. Sirven por una razón de cota: la poda por cota necesita una incumbente, y cuanto mejor es la incumbente, más ramas caen. En el árbol de siete nodos, la incumbente 39 llegó recién en el nodo 2 y la de 40 en el 6. Si de antemano se tuviera la de 40 y se redondeara la cota hacia abajo, el árbol se encoge: la raíz (41), la rama $G \le 3$ (39 ≤ 40: poda), la rama $G \ge 4$ (41), su hijo $P \le 1$ (40,56 redondeado a 40: poda) y $P \ge 2$ (infactible). Son 5 nodos en vez de 7, y el 40 lo ofrece sin ramificar casi cualquier heurística.

Las más usadas son:

- **Redondeo** (*rounding*): redondear la solución de la relajación con cuidado, de modo que siga siendo factible. En la compra de camiones, bajar $G$ a 3 y subir $P$ a 3 da el $(3, 3)$ del nodo 2.
- **Inmersión** (*diving*): fijar una variable casi entera, resolver de nuevo, y repetir hasta que todas sean enteras, sin volver atrás.
- **Bomba de factibilidad** (*feasibility pump*): alternar entre redondear y proyectar de nuevo al poliedro hasta que coincidan.
- **Búsqueda en vecindarios** con un submodelo (*sub-MIP*, un subproblema entero mixto, *mixed-integer program*, más pequeño; de la que *RINS*, *relaxation induced neighborhood search*, es un ejemplo): fijar las variables en que la incumbente y la relajación coinciden y resolver el resto con el mismo solucionador. En el registro de HiGHS, las letras de la columna `Src` marcan cuál heurística encontró cada solución.

Un buen primer plan puede venir también de fuera. Un jefe de reparto que tiene la solución de la semana pasada puede dársela al solucionador como **solución inicial** (*warm start*, *MIP start*), y las heurísticas del [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) (vecino más cercano, 2-opt, recocido) producen planes buenos sin un solucionador. Con una incumbente a 1 % del óptimo desde el segundo cero, el árbol solo tiene que probar que no hay nada mejor. Y para los problemas donde la mejor respuesta es imposible de calcular, esa solución inicial puede ser la respuesta.

Para seguir con la teoría detrás de estos árboles, por qué los enteros son difíciles está en [P y NP](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html), y la ramificación y poda aplicada al recorrido de la ciudad, en [Problemas difíciles](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html), en el curso de Algoritmos.

> **En la práctica.** **Dónde vive la idea.** Todo solucionador de enteros (HiGHS, SCIP, CBC, *COIN-OR Branch and Cut*, Gurobi, CPLEX) es un ramificar y cortar. Los modelos de PuLP, Pyomo, JuMP u OR-Tools se pasan al solucionador (a veces por un archivo de texto en formato LP, *linear programming*, o MPS, *Mathematical Programming System*) y este hace el resto: preprocesa, corta, busca con heurísticas y ramifica. Lo que el modelador controla es la **formulación** (capítulo 5), el **límite de tiempo** y la **brecha tolerada**, y a veces una solución inicial. El registro muestra los nodos explorados, la mejor cota, la incumbente y la brecha, tal como se vio en este capítulo; leerlo es el tema de la sección 3 del [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html). Casi todo plan de rutas, de turnos o de ubicación de almacenes que una empresa resuelve «de verdad» pasa por uno.

## La idea clave

Dividir, acotar y podar: explorar un espacio enorme sin visitarlo entero. **Ramificar** parte el problema en dos con una variable fraccionaria ($x \le \lfloor v \rfloor$ o $x \ge \lceil v \rceil$) sin perder ningún entero; **acotar** resuelve la relajación lineal de cada nodo, que da una cota; y se **poda** el nodo si es infactible, si su cota no supera a la **incumbente** o si ya es entero. La compra de camiones se resuelve con 7 nodos: la incumbente sube de 39 a 40 y la cota baja de 41,25 a 40. La estrategia (profundidad o mejor cota) cambia cuántos nodos se visitan, y la **brecha** $(\text{cota} - \text{incumbente})/|\text{incumbente}|$ dice cuándo detenerse. Un **corte de Gomory**, $3G + 2P \le 15$, recorta la región a la envolvente convexa de los enteros y deja el vértice óptimo $(5, 0)$ entero. Los solucionadores modernos mezclan las dos ideas (**ramificación y corte**) con heurísticas que dan un buen primer plan.

## Pruébate

### Pruébate

- **En el nodo raíz de la compra de camiones la solución es $(3{,}75;\ 2{,}25)$. ¿Qué dos restricciones se agregan si se ramifica en $P$ en vez de en $G$?**
  Respuesta: $P \le 2$ y $P \ge 3$, porque $\lfloor 2{,}25 \rfloor = 2$ y $\lceil 2{,}25 \rceil = 3$.
- **El nodo $G \le 4$, $P \le 1$ tiene relajación $(4, 1)$ con 37, y la incumbente es 39. ¿Qué se hace con él y por qué es seguro?**
  Respuesta: Se poda por cota: 37 no supera a 39, y ningún plan entero de ese subárbol puede valer más que su relajación (teorema de la poda).
- **¿Cuántos nodos tendría el árbol si la relajación de la raíz ya fuera entera?**
  Respuesta: Uno solo: es el óptimo y no hay nada que ramificar. Es lo que pasa con 55 mil de presupuesto, donde el óptimo lineal es $(6, 0)$ con 48.
- **Con incumbente 40 y la mejor cota abierta en 41, ¿cuál es la brecha y qué dice?**
  Respuesta: $(41 - 40)/40 = 2{,}5\ \%$: el plan en mano está a lo sumo 2,5 % por debajo del mejor posible.
- **¿Por qué «mejor cota primero» gasta más memoria que «profundidad primero»?**
  Respuesta: Porque debe guardar todos los nodos abiertos de todo el árbol, que pueden ser millones, mientras que la profundidad solo guarda el camino actual y los hermanos pendientes.
- **En un corte de Gomory, ¿por qué hace falta que las holguras sean enteras?**
  Respuesta: La demostración usa que $x_B + \sum \lfloor a_j \rfloor x_j$ es entero; si una holgura puede ser fraccionaria, esa suma no es entera y el razonamiento falla. Con coeficientes y lados derechos enteros, las holguras son enteras.
- **Con la fila de $P$ se obtiene el corte $7G + 4P \le 35$. Comprueba que deja fuera a $(3{,}75;\ 2{,}25)$ pero no a $(5, 0)$.**
  Respuesta: $7 \cdot 3{,}75 + 4 \cdot 2{,}25 = 35{,}25 > 35$, así que queda fuera; $7 \cdot 5 + 4 \cdot 0 = 35 \le 35$, así que $(5, 0)$ se conserva.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La ramificación por confiabilidad (*reliability branching*) usa ramificación fuerte en los primeros nodos y pseudocostos después. ¿Cuándo decide que un pseudocosto ya es confiable, y cuánto tiempo por nodo ahorra con números reales?
   Pista: busca «reliability branching Achterberg Koch Martin».
2. ¿Por qué la bomba de factibilidad (*feasibility pump*) encuentra soluciones enteras donde el redondeo simple falla?
   Pista: busca «feasibility pump Fischetti Glover Lodi».
3. ¿Qué es una desigualdad de cobertura (*cover inequality*) para una mochila y cómo se separa de la solución fraccionaria?
   Pista: busca «knapsack cover inequality separation lifting».
4. ¿Qué es el rango de Chvátal-Gomory de una desigualdad válida y qué dice del número de rondas de cortes que hacen falta?
   Pista: busca «Chvátal-Gomory closure rank cutting plane».
5. ¿Cómo se paraleliza un árbol de ramificar y acotar entre varios hilos sin que los resultados dependan del orden en que terminan?
   Pista: busca «parallel branch and bound deterministic MIP solver».

## Para saber más

### Para saber más

- [Wikipedia, «Branch and bound»](https://en.wikipedia.org/wiki/Branch_and_bound) · el algoritmo y su historia, desde Land y Doig (1960), en inglés
- [Wikipedia, «Cutting-plane method»](https://en.wikipedia.org/wiki/Cutting-plane_method) · los cortes de Gomory y sus variantes, en inglés
- [Wikipedia, «Branch and cut»](https://en.wikipedia.org/wiki/Branch_and_cut) · cómo se combinan los dos métodos, en inglés
- [Documentación de HiGHS](https://ergo-code.github.io/HiGHS/) · el solucionador de enteros libre de las prácticas, en inglés
- [Documentación de SciPy: la función milp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html) · la función de SciPy que llama a HiGHS, en inglés
