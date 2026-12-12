---
titulo: "Flujo máximo, ruta más corta y costo mínimo"
curso: "Investigación de operaciones"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Flujo máximo, ruta más corta y costo mínimo

*Cuántos camiones por hora pueden llegar a Los Cedros, por qué camino conviene ir y cuánto cuesta mover los palés cuando las avenidas tienen un límite: tres preguntas sobre la misma red. En la ciudad de la distribuidora, la respuesta a la primera es 21 camiones por hora, y está escrita en tres avenidas, las que llegan a ese barrio: ahí está el cuello de botella. Este capítulo muestra que las tres preguntas son programas lineales sobre una red, demuestra que el flujo máximo es igual al corte mínimo y termina con el flujo de costo mínimo, el modelo que contiene a todos los demás: 722 USD por día.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html.

El material de Computación está en proceso de curado: puede tener errores.

## La red como modelo: nodos, arcos, capacidades y conservación del flujo

> **Imagínalo así.** Una red de carreteras es un sistema de tuberías. Los barrios son las uniones, las avenidas son los tubos, y cada tubo deja pasar a lo sumo cierta cantidad por hora. Si abres una llave en un extremo y un desagüe en el otro, lo que entra en cada unión tiene que salir: nada se acumula. Y el caudal total nunca puede superar al tubo más angosto del camino... ni, en general, al conjunto de tubos más angosto que separe la llave del desagüe.

Una **red** (*network*) es un grafo dirigido con números en sus arcos. Sus piezas son:

- **Nodos** (*nodes*): los puntos. Aquí, los ocho barrios de Ciudad Ejemplo.
- **Arcos** (*arcs*): las conexiones con dirección. Cada avenida son dos arcos, uno por sentido.
- **Capacidad** $k_{ij}$ de un arco: lo máximo que puede pasar por él. Aquí, camiones por hora (o palés por día).
- **Costo** $c_{ij}$ de un arco: lo que cuesta cada unidad que pasa. Aquí, 2 USD por palé y por kilómetro.
- **Oferta neta** (*net supply*) $b_i$ de un nodo: lo que el nodo aporta menos lo que consume. Positiva si es origen, negativa si es destino, cero si es de paso.

La variable es el **flujo** (*flow*) $x_{ij}$, lo que pasa por cada arco, y siempre se piden dos cosas. Los límites, $0 \le x_{ij} \le k_{ij}$, y la **conservación del flujo** (*flow conservation*) en cada nodo, lo que sale menos lo que entra es la oferta neta:

$$
\sum_{j} x_{ij} - \sum_{j} x_{ji} = b_i \quad \text{para cada nodo } i.
$$

Es la misma ecuación del transbordo del [capítulo 7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html). La matriz de esas ecuaciones es la de incidencia nodo-arco, que ese capítulo demostró totalmente unimodular: con capacidades y ofertas enteras, los vértices del poliedro tienen flujos enteros. Esa es la razón de fondo de que todo lo que sigue dé camiones y palés completos.

El mapa de la ciudad (el de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html)) es la red del capítulo. Las capacidades, en camiones por hora y en cada sentido, son:

| Avenida | Cap. | Avenida | Cap. | Avenida | Cap. |
|---|---|---|---|---|---|
| Centro–Puerto | 12 | Puerto–Bellavista | 6 | El Prado–Los Cedros | 10 |
| Centro–Mirador | 8 | Mirador–La Vega | 6 | San Rafael–Los Cedros | 7 |
| Centro–La Vega | 10 | La Vega–El Prado | 8 | San Rafael–Bellavista | 8 |
| Centro–El Prado | 9 | La Vega–San Rafael | 5 | Los Cedros–Bellavista | 4 |
| Puerto–Mirador | 7 | Mirador–San Rafael | 3 |  |  |

*Diagrama: **La red de flujo de la distribuidora.** Ocho barrios, catorce avenidas y su capacidad en camiones por hora en cada sentido; el grosor de la línea es proporcional a ella. Puerto es la fuente (*source*, de donde sale el flujo; verde) y Los Cedros, el sumidero (*sink*, donde llega; rosa). Los tres problemas del capítulo viven sobre este mapa.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-1))

## Ruta más corta como programa lineal; Dijkstra y Bellman-Ford están en Algoritmos

La pregunta más simple sobre la red es por dónde ir. Con un solo camión que sale de Puerto y llega a Los Cedros, la oferta neta es $b_{\text{Puerto}} = +1$, $b_{\text{Los Cedros}} = -1$ y cero en los demás nodos, sin capacidades. Minimizar el costo de ese camión es el **problema de la ruta más corta** (*shortest path problem*):

$$
\min \sum_{(i,j)} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} - \sum_{j} x_{ji} = b_i,\quad x \ge 0.
$$

Por la unimodularidad total, el óptimo es un vértice entero, es decir, ceros y unos, y un vértice así es un camino: los arcos que llevan flujo 1. Con las avenidas en kilómetros, el óptimo es de **11 km**: Puerto–Centro–El Prado–Los Cedros ($3 + 5 + 3$), que es el recorrido que sale en el mapa. El dual del capítulo 4 da una lectura de oro. Tiene una variable $\pi_i$ por nodo, un **potencial** (*potential*):

$$
\max\ \pi_{\text{Los Cedros}} - \pi_{\text{Puerto}} \quad \text{s.a.} \quad \pi_j - \pi_i \le c_{ij}\ \text{ para cada arco } (i,j).
$$

Con $\pi_{\text{Puerto}} = 0$, $\pi_i$ es la distancia más corta de Puerto a $i$: la restricción es la **desigualdad triangular** (llegar a $j$ por $i$ no puede ser más corto que la distancia a $j$), y los arcos del camino óptimo cumplen la igualdad, por holgura complementaria. Lo que hacen los algoritmos de caminos mínimos es construir ese vector $\pi$.

*Diagrama: **La ruta más corta de Puerto a Los Cedros.** Cada avenida con sus kilómetros; en rosa, Puerto–Centro–El Prado–Los Cedros, 11 km. Junto a cada barrio, $\pi$: su distancia más corta desde Puerto (Centro 3, Mirador 4, Bellavista 6, La Vega 7, El Prado 8, San Rafael 8, Los Cedros 11). Son las variables del programa dual.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-2))

¿Para qué plantear como programa lineal lo que Dijkstra resuelve en un instante? **[Dijkstra](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html)** (1959) y **Bellman-Ford** (que también se explica en ese capítulo de Algoritmos, y que acepta arcos negativos) son más rápidos que cualquier solucionador general y son lo que se usa cuando solo se necesita la ruta. El valor del modelo lineal está en lo que se le puede agregar: si el camión tiene que pasar por un barrio, si el viaje no puede superar un tiempo, o si se reparten muchos camiones a la vez y las avenidas tienen capacidad, el modelo crece con filas nuevas y Dijkstra ya no sirve. La ruta más corta es el caso simple del que parten los demás.

### Práctica (en la terminal): La ruta más corta como programa lineal, con PuLP y HiGHS, y sus precios duales

Vas a resolver la ruta de Puerto a Los Cedros con un programa lineal y a compararla con Dijkstra. Solo calcula. Si no hiciste el capítulo 7, crea la carpeta de trabajo; si ya la tienes, entra y activa el entorno.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pulp highspy scipy networkx numpy

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pulp highspy scipy networkx numpy
```

Guarda este programa como `ruta_corta.py`:

```
import networkx as nx
import pulp

km = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6,
      ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2,
      ("E", "B"): 6, ("M", "R"): 7}
arcos = {}
for (a, b), k in km.items():            # cada avenida son dos arcos, uno por sentido
    arcos[a, b] = k
    arcos[b, a] = k

# programa lineal: mandar UN camión de Puerto (P) a Los Cedros (E)
prob = pulp.LpProblem("ruta_mas_corta", pulp.LpMinimize)
x = {k: prob.add_variable(f"x_{k[0]}_{k[1]}", lowBound=0) for k in arcos}
prob += pulp.lpSum(arcos[k] * x[k] for k in arcos)
for n in "CPMVDREB":
    b = 1 if n == "P" else (-1 if n == "E" else 0)          # sale - entra = b
    prob += (pulp.lpSum(x[k] for k in x if k[0] == n) - pulp.lpSum(x[k] for k in x if k[1] == n) == b), f"balance_{n}"

res = prob.solve(pulp.HiGHS(msg=False))
print(res.status.name, "| km:", pulp.value(prob.objective))
print("arcos con flujo:", {k: v.value() for k, v in x.items() if v.value() > 1e-9})
print("precios duales de los nodos de la ruta:", {n: prob.get_constraint_by_name(f"balance_{n}").pi for n in "PCDE"})

# la misma pregunta con Dijkstra (que está en el curso de Algoritmos)
g = nx.Graph()
g.add_weighted_edges_from((a, b, k) for (a, b), k in km.items())
print("Dijkstra:", nx.dijkstra_path(g, "P", "E"), nx.dijkstra_path_length(g, "P", "E"), "km")
```

```
# Windows, macOS y Linux
python ruta_corta.py
```

1. Compara los tres arcos con flujo 1 y los kilómetros con los de la figura 2.
2. Resta las diferencias entre los precios duales de los nodos consecutivos de la ruta.
3. Cambia el costo de la avenida El Prado–Los Cedros de 3 a 6 en `km` y vuelve a correr: ¿qué ruta aparece y cuántos kilómetros mide?

**Qué observar:** el programa lineal da 11 km, con flujo 1 exactamente en los tres arcos de la ruta, y coincide con Dijkstra, sin haber declarado ninguna variable entera. Las diferencias entre los precios de nodos consecutivos son 3, 5 y 3, los kilómetros de cada avenida: los potenciales miden distancias, como dice el dual. Con El Prado–Los Cedros a 6 km, la ruta pasa a ser Puerto–Bellavista–Los Cedros, de 12 km (6 + 6), y es la única más corta: tanto el programa lineal como Dijkstra la devuelven. Los precios de los nodos fuera de la ruta no son únicos y pueden variar entre versiones.

## Flujo máximo y el teorema de flujo máximo y corte mínimo (con demostración)

Ahora la pregunta es de capacidad: ¿cuántos camiones por hora pueden ir de Puerto a Los Cedros si cada avenida solo deja pasar su capacidad? Un **flujo factible** (*feasible flow*) de la **fuente** $s$ (Puerto) al **sumidero** $t$ (Los Cedros) cumple $0 \le x_{ij} \le k_{ij}$ y la conservación en todos los nodos menos $s$ y $t$. Su **valor** $|x|$ es lo que sale neto de $s$:

$$
|x| = \sum_j x_{sj} - \sum_j x_{js}.
$$

El **problema de flujo máximo** (*maximum flow problem*) es el programa lineal $\max |x|$ sobre esos flujos. Para acotar el valor de cualquier flujo, se mira un conjunto de avenidas que separe la fuente del sumidero. Un **corte** (*cut*) es una partición de los nodos en dos conjuntos, $S$ con la fuente y $T$ con el sumidero. Su **capacidad** es la suma de las capacidades de los arcos que van de $S$ a $T$:

$$
k(S, T) = \sum_{i \in S,\ j \in T} k_{ij}.
$$

Si se cierran esos arcos, no se puede ir de $s$ a $t$: es un cuello de botella, como la sección más angosta de una carretera de varios tramos.

**Teorema 8.1** (un flujo nunca supera a un corte). Para cualquier flujo factible $x$ y cualquier corte $(S, T)$, $|x| \le k(S, T)$.

**Demostración · [Teorema 8.1](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#c8-debil).** Se suman las ecuaciones de conservación de todos los nodos de $S$: solo la fuente tiene oferta neta, así que la suma da $|x|$. En la suma, el flujo de un arco con ambos extremos en $S$ aparece una vez sumando y una restando, y se cancela. Queda $|x| = \sum_{i \in S, j \in T} x_{ij} - \sum_{j \in T, i \in S} x_{ji}$. El primer término es a lo sumo $k(S,T)$, porque $x_{ij} \le k_{ij}$; el segundo no es negativo. Entonces $|x| \le k(S,T)$. $\blacksquare$

∎

Dos cosas siguen de aquí. Un solo corte de capacidad pequeña basta para dar una cota de cualquier flujo. Y si algún día un flujo y un corte coinciden, el flujo es máximo y el corte es mínimo, sin más trámite. El teorema central dice que siempre coinciden. Hace falta una pieza más: la **red residual** (*residual network*), que dice qué se puede todavía hacer con un flujo dado. Por cada arco $(i,j)$ con flujo $x_{ij}$, la red residual tiene un arco **hacia delante** $i \to j$ con capacidad residual $k_{ij} - x_{ij}$ (lo que todavía cabe) y un arco **hacia atrás** $j \to i$ con capacidad residual $x_{ij}$ (lo que se puede deshacer). Un **camino de aumento** (*augmenting path*) es un camino de $s$ a $t$ por arcos de capacidad residual positiva.

*Diagrama: **La red residual de un arco.** Un arco de capacidad 12 con flujo 9 (izquierda) se vuelve, en la red residual (derecha), un arco hacia delante de capacidad 3 y uno hacia atrás de capacidad 9. Mandar flujo por el de atrás es cancelar flujo que ya se mandó.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-3))

**Teorema 8.2** (flujo máximo y corte mínimo (Ford y Fulkerson, 1956)). En toda red con capacidades, el valor del flujo máximo es igual a la capacidad del corte mínimo:

$$
\max_x |x| = \min_{(S,T)} k(S,T).
$$

Además, si las capacidades son enteras, hay un flujo máximo de flujos enteros.

El resultado se publicó en 1956 y lo demostraron, casi a la vez, Lester Ford y Delbert Fulkerson y, por su cuenta, Peter Elias, Amiel Feinstein y Claude Shannon. El problema nació de un estudio de RAND (*Research and Development*, una organización de investigación de Estados Unidos) de 1955 sobre la capacidad de la red ferroviaria de la Unión Soviética y Europa del Este.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#c8-maxflow-mincut).** **El flujo máximo existe.** El flujo cero es factible y el valor está acotado por la capacidad de cualquier corte, así que el programa lineal tiene óptimo. Sea $x$ un flujo máximo.

**Un camino de aumento contradice el máximo.** Si hubiera un camino de aumento en la red residual de $x$, con cuello de botella $\delta > 0$, se sumaría $\delta$ en los arcos hacia delante del camino y se restaría en los arcos de vuelta. La conservación se mantiene en cada nodo intermedio (lo que entra aumenta lo mismo que lo que sale), se respetan $0 \le x \le k$ por la definición de capacidad residual y el valor sube $\delta$: $x$ no sería máximo. Luego en la red residual de $x$ no hay camino de $s$ a $t$.

**El corte.** Sea $S$ el conjunto de nodos que se alcanzan desde $s$ por arcos residuales y $T$ el resto. Contiene a $s$, y no a $t$ por el párrafo anterior. Para un arco $(i,j)$ con $i \in S$ y $j \in T$: si $x_{ij} < k_{ij}$, habría un arco residual hacia delante de $i$ a $j$ y $j$ estaría en $S$; luego $x_{ij} = k_{ij}$. Para un arco $(j,i)$ con $j \in T$ e $i \in S$: si $x_{ji} > 0$, habría un arco residual hacia atrás de $i$ a $j$, y de nuevo $j \in S$; luego $x_{ji} = 0$. Con la identidad de la demostración anterior,

$$
|x| = \sum_{i \in S,\, j \in T} x_{ij} - \sum_{j \in T,\, i \in S} x_{ji} = \sum_{i \in S,\, j \in T} k_{ij} - 0 = k(S, T).
$$

Un flujo y un corte de igual valor: por el teorema anterior, el corte es mínimo y la igualdad queda demostrada.

**Enteros.** Con capacidades enteras, la red residual tiene capacidades enteras, y cada aumento suma un entero; la matriz de incidencia es totalmente unimodular ([capítulo 7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html)), y por eso hay un óptimo entero. $\blacksquare$

∎

Dicho de otro modo, el corte mínimo es el dual del flujo máximo: la **dualidad fuerte** del [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html), vista en una red. El flujo máximo es el primal; los cortes, el dual; y no hay brecha entre ellos.

En la ciudad: el flujo máximo de Puerto a Los Cedros es **21 camiones por hora**, y el corte mínimo es el conjunto de las tres avenidas que llegan a Los Cedros: El Prado–Los Cedros (10), San Rafael–Los Cedros (7) y Los Cedros–Bellavista (4), de capacidad $10 + 7 + 4 = 21$. Todo lo que quiera llegar a ese barrio tiene que pasar por ellas. Los otros cortes cuestan más: aislar a Puerto cuesta $12 + 7 + 6 = 25$, y el corte que deja a {Puerto, Centro, Mirador, La Vega, El Prado} de un lado cuesta 24. Un cuello de botella no tiene por qué ser un arco: puede ser un conjunto, y el teorema dice cuál.

*Diagrama: **Flujo máximo = corte mínimo = 21 camiones por hora.** El flujo de cada avenida sobre su capacidad. En rosa, las avenidas llenas; las tres que entran a Los Cedros forman el corte mínimo, marcado con el círculo punteado: $10 + 7 + 4 = 21$. Puerto–Mirador lleva 3 de 7 y Centro–Mirador no se usa.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-4))

## Ford-Fulkerson y caminos de aumento; las variantes eficientes están en Algoritmos avanzados

La demostración del teorema es también un algoritmo. El **método de Ford y Fulkerson** (*Ford-Fulkerson method*) dice: parte del flujo cero; mientras haya un camino de aumento en la red residual, manda por él su cuello de botella; cuando no haya, el flujo es máximo, y los nodos que todavía se alcanzan desde $s$ son el lado $S$ del corte mínimo. Con capacidades enteras cada aumento suma al menos 1, así que termina en a lo sumo $|x^{*}|$ pasos, el valor del flujo máximo. Elegir caminos al azar puede ser lento, y con capacidades irracionales el método puede ni terminar.

La elección clásica es la de **Edmonds y Karp** (1972): usar siempre el camino de aumento con menos arcos, que se encuentra con una búsqueda en anchura (*breadth-first search*: explorar primero los vecinos, luego los vecinos de estos). Así los aumentos son a lo sumo $O(|N|\,|A|)$ y el método es $O(|N|\,|A|^2)$ en total, sin importar las capacidades. Así queda en la ciudad, con los vecinos en el orden Centro, Puerto, Mirador, La Vega, El Prado, San Rafael, Los Cedros y Bellavista: seis caminos de aumento.

| Paso | Camino de aumento | Cuello de botella | Flujo acumulado |
|---|---|---|---|
| 1 | Puerto–Bellavista–Los Cedros | 4 | 4 |
| 2 | Puerto–Centro–El Prado–Los Cedros | 9 | 13 |
| 3 | Puerto–Mirador–San Rafael–Los Cedros | 3 | 16 |
| 4 | Puerto–Bellavista–San Rafael–Los Cedros | 2 | 18 |
| 5 | Puerto–Centro–La Vega–El Prado–Los Cedros | 1 | 19 |
| 6 | Puerto–Centro–La Vega–San Rafael–Los Cedros | 2 | 21 |

Después del sexto camino, desde Puerto solo se alcanza a {Puerto, Centro, Mirador, La Vega, El Prado, San Rafael, Bellavista}. Los Cedros queda fuera: ese es el corte. Los flujos de las avenidas no son únicos (otro orden de caminos da otro reparto) pero el valor, 21, y el corte mínimo sí lo son.

*Diagrama: **Ford-Fulkerson con caminos más cortos.** Cada fila es un camino de aumento con su cuello de botella y la barra del flujo acumulado, hasta 21. Después del sexto, no queda camino en la red residual.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-5))

En esta ciudad el método nunca necesita cancelar flujo: todos los caminos usan solo arcos hacia delante. El arco hacia atrás se vuelve imprescindible en redes donde un camino codicioso bloquea a otro. El ejemplo mínimo: cuatro nodos $s, a, b, t$ con arcos $s \to a$, $s \to b$, $a \to b$, $a \to t$ y $b \to t$, todos de capacidad 1. Si el primer camino es $s \to a \to b \to t$, el flujo vale 1 y todo parece lleno, pero el máximo es 2: el segundo camino de aumento es $s \to b \to a \to t$, que recorre $b \to a$, el arco hacia atrás de $a \to b$, y lo cancela.

Las variantes eficientes (Dinic, 1970; empuje y reetiquetado, de Goldberg y Tarjan, 1988; los métodos con escalamiento de capacidades) y los flujos con garantías mejores son tema de [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html). Los solucionadores lineales no las usan: para ellos el flujo máximo es un programa lineal más, y por eso las bibliotecas de grafos suelen ser más rápidas.

> **Laboratorio interactivo: Flujo máximo en la red de carreteras de la distribuidora: mira los caminos de aumento y el corte mínimo que aparece al final**
>
> Avanza camino por camino: el primero es Puerto–Bellavista–Los Cedros con 4, y a los seis pasos el flujo es 21 y el corte son las tres avenidas que llegan a Los Cedros. Cambia la capacidad de El Prado–Los Cedros: de 10 a 14 el flujo sube de 21 a 25, y con 14 hay dos cortes empatados de 25: Los Cedros (4 + 14 + 7) y Puerto (12 + 7 + 6), el que dibuja el laboratorio. Desde 15 el cuello de botella es solo Puerto y subir más la capacidad ya no ayuda. Prueba también bajar Puerto–Bellavista a 2 y mira qué cambia.
>
> Puerto es la fuente y Los Cedros el sumidero. Cada avenida son dos arcos con la misma capacidad. Cada paso busca por anchura el camino de aumento con menos avenidas (Edmonds-Karp) y manda por él el cuello de botella. Con los datos del curso son seis caminos y 21 camiones por hora; al final, los nodos que todavía se alcanzan desde Puerto (azules) quedan de un lado del corte, y las avenidas marcadas en naranja cruzan el corte y están llenas. Cambia la capacidad de una avenida para ver cuándo el cuello de botella se mueve.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-lab-1

### Práctica (en la terminal): Flujo máximo y corte mínimo con NetworkX y con un programa lineal

Vas a calcular el flujo máximo de la ciudad de dos maneras y a leer el corte. Usa el entorno virtual de la práctica anterior (activado con el mismo comando). Solo calcula.

Guarda este programa como `flujo_maximo.py`:

```
import networkx as nx
import pulp

# capacidad en camiones por hora, igual en cada sentido
cap = {("C", "P"): 12, ("C", "M"): 8, ("C", "V"): 10, ("C", "D"): 9, ("P", "M"): 7, ("P", "B"): 6,
       ("M", "V"): 6, ("V", "D"): 8, ("V", "R"): 5, ("D", "E"): 10, ("R", "E"): 7, ("R", "B"): 8,
       ("E", "B"): 4, ("M", "R"): 3}
arcos = {}
for (a, b), k in cap.items():
    arcos[a, b] = k
    arcos[b, a] = k

origen, destino = "P", "E"              # Puerto y Los Cedros

# 1. networkx: flujo máximo y corte mínimo del origen al destino
red = nx.DiGraph()
for (a, b), k in arcos.items():
    red.add_edge(a, b, capacity=k)
valor, flujo = nx.maximum_flow(red, origen, destino)
corte, (lado_s, lado_t) = nx.minimum_cut(red, origen, destino)
print("networkx: flujo máximo =", valor, "| corte mínimo =", corte)
print("lado del origen:", sorted(lado_s), "| lado del destino:", sorted(lado_t))
print("arcos del corte:", sorted((u, v, arcos[u, v]) for (u, v) in arcos if u in lado_s and v in lado_t))

# 2. el mismo problema como programa lineal con PuLP 4 y HiGHS
prob = pulp.LpProblem("flujo_maximo", pulp.LpMaximize)
f = {k: prob.add_variable(f"f_{k[0]}_{k[1]}", lowBound=0, upBound=cap_k) for k, cap_k in arcos.items()}
prob += pulp.lpSum(f[origen, v] for (u, v) in arcos if u == origen) - pulp.lpSum(f[v, origen] for (v, u) in arcos if u == origen)
for n in "CPMVDREB":                    # conservación en todos los nodos menos origen y destino
    if n in (origen, destino):
        continue
    prob += (pulp.lpSum(f[u, v] for (u, v) in arcos if v == n) ==
             pulp.lpSum(f[u, v] for (u, v) in arcos if u == n)), f"conservacion_{n}"
res = prob.solve(pulp.HiGHS(msg=False))
print("PuLP + HiGHS:", res.status.name, "| flujo máximo =", pulp.value(prob.objective))
print("flujo que llega al destino por cada avenida:", {u: f[u, destino].value() for (u, v) in arcos if v == destino})
```

```
# Windows, macOS y Linux
python flujo_maximo.py
```

1. Compara el valor y el corte con la figura 4.
2. Cambia la capacidad `("D", "E"): 10` por 14 y vuelve a correr: mira el valor y el corte. Luego prueba con 15.
3. Deja `("D", "E")` en 10 y cambia el destino: `origen, destino = "P", "B"` (de Puerto a Bellavista). Mira el valor y el corte.

**Qué observar:** los dos métodos dan 21 y el corte mínimo, `['B', 'C', 'D', 'M', 'P', 'R', 'V']` contra `['E']`, tiene exactamente las tres avenidas D–E 10, R–E 7 y B–E 4. En el programa lineal, los tres arcos hacia Los Cedros llevan 10, 7 y 4: están llenos, que es lo que dice la holgura complementaria. Con D–E en 14, el flujo sube a 25 y hay dos cortes de 25, el de Los Cedros (4 + 14 + 7) y el de Puerto (12 + 7 + 6): NetworkX devuelve el de Los Cedros, lado `['E']`. Con 15 el corte de Los Cedros cuesta 26 y el único mínimo es el de Puerto (lado `['P']`): el cuello de botella se trasladó. Con destino `"B"` el flujo máximo es 18 y el corte, `['B']` contra el resto, son las tres avenidas que llegan a Bellavista (4, 6 y 8): lo que se cambia al mover el destino es dónde está el cuello de botella.

## Flujo de costo mínimo: el modelo que contiene a todos los demás

Hay una pregunta que junta las dos anteriores: ¿cuál es la forma más barata de mover una cantidad dada por una red con capacidades? Es el **problema de flujo de costo mínimo** (*minimum-cost flow problem*), el programa lineal que se anunció al inicio del capítulo:

$$
\min \sum_{(i,j)} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} - \sum_{j} x_{ji} = b_i,\quad 0 \le x_{ij} \le k_{ij}.
$$

Tiene costos, capacidades y ofertas netas, y cada problema de redes anterior es un caso particular.

| Problema | Cómo se escribe como flujo de costo mínimo |
|---|---|
| Ruta más corta | $b_s = +1$, $b_t = -1$, sin capacidades |
| Flujo máximo | costo 0 en las avenidas y un arco extra $t \to s$ de costo $-1$ y sin tope: el flujo que circula por él es el valor |
| Transporte | nodos de oferta y de demanda, un arco por ruta, sin capacidades |
| Asignación | transporte con todas las ofertas y demandas iguales a 1 |
| Transbordo | la red completa, con nodos de paso de $b = 0$ |

*Diagrama: **Un solo modelo.** El flujo de costo mínimo, con capacidades, costos y ofertas netas, contiene a la ruta más corta, el flujo máximo, el transporte, la asignación y el transbordo. En la ciudad: 11 km, 21 camiones por hora, 674 USD por día, 32 horas, 674 y, con capacidades, 722.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-6))

Por eso un solucionador de flujo de costo mínimo (el **símplex de redes**, *network simplex*, que mencionó el capítulo 7) resuelve todos con el mismo código. Y por la unimodularidad total, con capacidades y ofertas enteras el óptimo es entero.

Falta lo que ningún caso anterior capturaba: las avenidas **limitadas** y el transporte juntos. En la distribuidora, la capacidad de cada avenida en palés por día es tres veces la de camiones por hora de la tabla de arriba (el plan de camiones del [capítulo 1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html) supone unos pocos viajes de unos pocos palés), y cada palé cuesta 2 USD por kilómetro de avenida que recorre. Las ofertas netas son: Puerto $+46$ (ofrece 60 y su barrio pide 14), La Vega $+36$ y Bellavista $+22$; los demás nodos piden Centro 30, Mirador 21, El Prado 21, San Rafael 14 y Los Cedros 18. Suman cero. El óptimo es **722 USD por día**, 48 más que los 674 del transporte sin capacidades:

- Puerto manda 30 a Centro y 16 a Mirador.
- La Vega manda 5 a Mirador, 24 a El Prado (la avenida llena) y 7 a San Rafael.
- Bellavista manda 10 a San Rafael y 12 a Los Cedros (la avenida llena).
- El Prado y San Rafael completan Los Cedros con 3 cada uno.

El plan sin capacidades mandaba 31 palés por La Vega–El Prado y 8 de Bellavista a Los Cedros. Con las capacidades, ni cabe lo uno ni lo otro: las avenidas llenas desvían carga por rutas más largas, y esos 48 USD por día son lo que cuesta el límite. Además, tienen precio: la holgura complementaria dice que solo las avenidas llenas lo tienen. Un palé por día más de capacidad en La Vega–El Prado ahorra 8 USD por día; en Los Cedros–Bellavista, 2; en las demás, nada. Es el **precio sombra** del [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html), ahora de una avenida, y vale hasta que otra avenida se llene.

*Diagrama: **El flujo de costo mínimo de la distribuidora.** Palés por día sobre capacidad en cada avenida. En rosa las dos avenidas llenas, La Vega–El Prado (24 de 24) y Los Cedros–Bellavista (12 de 12); en azul, las que llevan flujo; punteadas, las que no se usan. Cuesta 722 USD por día, contra 674 sin capacidades.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-7))

Cerrar una avenida es quitar su arco, y el modelo responde cuánto cuesta. Algunas no importan, otras duelen mucho, y una hace el problema imposible:

| Avenida cerrada | Costo (USD por día) | Diferencia |
|---|---|---|
| ninguna | 722 | 0 |
| Centro–Mirador, Centro–La Vega, Centro–El Prado, Puerto–Bellavista, Mirador–San Rafael | 722 | 0 |
| Los Cedros–San Rafael | 728 | +6 |
| Mirador–La Vega | 742 | +20 |
| La Vega–San Rafael, El Prado–Los Cedros, Los Cedros–Bellavista | 746 | +24 |
| Puerto–Mirador | 818 | +96 |
| San Rafael–Bellavista | 928 | +206 |
| La Vega–El Prado | 1.016 | +294 |
| Centro–Puerto | infactible |  |

Cerrar Centro–Puerto es imposible por un argumento de corte: Puerto tiene que sacar 46 palés netos, y por sus otras dos avenidas, Puerto–Mirador (21) y Puerto–Bellavista (18), solo caben 39. Es el teorema del flujo máximo de la sección anterior, ahora con costos: un corte con menos capacidad que la oferta deja el problema sin solución.

> **Laboratorio interactivo: Cierra una carretera o cambia una capacidad y mira cómo se reorganiza el flujo de costo mínimo**
>
> Con los datos del curso el costo es 722 USD por día. Cierra La Vega–El Prado y sube a 1.016; cierra San Rafael–Bellavista y sube a 928; cierra Centro–Puerto y el modelo dice que es infactible. Mueve la capacidad de 3 a 4 palés por camión-hora y mira cómo el costo baja a 674, el del transporte sin límites, cuando ninguna avenida se llena.
>
> Con los datos del curso el plan cuesta 722 USD por día (674 si las avenidas no tuvieran límite). Cierra La Vega–El Prado y sube a 1.016; cierra San Rafael–Bellavista, 928; Puerto–Mirador, 818; Centro–Puerto deja a Puerto sin salida suficiente y el problema es infactible. Las demás avenidas casi no importan: hay rutas alternas. Cada avenida son dos arcos, uno por sentido, con la misma capacidad. Rojo: avenida llena (flujo = capacidad). Azul: con flujo. Gris: sin uso.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-lab-2

### Práctica (en la terminal): El flujo de costo mínimo de la distribuidora y el cierre de cada avenida

Vas a resolver el flujo de costo mínimo con PuLP y HiGHS, y a repetirlo cerrando cada avenida con NetworkX. Usa el entorno virtual de las prácticas anteriores. Solo calcula.

Guarda este programa como `costo_minimo.py`:

```
import networkx as nx
import pulp

km = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6,
      ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2,
      ("E", "B"): 6, ("M", "R"): 7}
camiones = {("C", "P"): 12, ("C", "M"): 8, ("C", "V"): 10, ("C", "D"): 9, ("P", "M"): 7, ("P", "B"): 6,
            ("M", "V"): 6, ("V", "D"): 8, ("V", "R"): 5, ("D", "E"): 10, ("R", "E"): 7, ("R", "B"): 8,
            ("E", "B"): 4, ("M", "R"): 3}
oferta = {"P": 60, "V": 50, "B": 40}
demanda = {"C": 30, "P": 14, "M": 21, "V": 14, "D": 21, "R": 14, "E": 18, "B": 18}
neto = {n: oferta.get(n, 0) - demanda[n] for n in demanda}          # > 0: sobra; < 0: falta

def arcos(cerrada=None):
    """Cada avenida son dos arcos; capacidad = 3 palés/día por camión/hora; costo = 2 USD por km."""
    return {(u, v): (3 * camiones[a, b], 2 * km[a, b])
            for (a, b) in km if (a, b) != cerrada for (u, v) in ((a, b), (b, a))}

# 1. PuLP 4 con HiGHS: sale - entra = oferta neta, 0 <= x <= capacidad
prob = pulp.LpProblem("costo_minimo", pulp.LpMinimize)
x = {k: prob.add_variable(f"x_{k[0]}_{k[1]}", lowBound=0, upBound=c) for k, (c, _) in arcos().items()}
prob += pulp.lpSum(costo * x[k] for k, (_, costo) in arcos().items())
for n in demanda:
    prob += (pulp.lpSum(x[k] for k in x if k[0] == n) - pulp.lpSum(x[k] for k in x if k[1] == n)
             == neto[n]), f"balance_{n}"
res = prob.solve(pulp.HiGHS(msg=False))
print("PuLP + HiGHS:", res.status.name, "| costo mínimo =", pulp.value(prob.objective), "USD/día")
print({k: v.value() for k, v in x.items() if v.value() > 1e-9})

# 2. cerrar cada avenida, una por una, con networkx
def costo_con(cerrada):
    g = nx.DiGraph()
    for (u, v), (c, costo) in arcos(cerrada).items():
        g.add_edge(u, v, capacity=c, weight=costo)
    for n, b in neto.items():
        g.nodes[n]["demand"] = -b                                   # networkx: demand > 0 es lo que falta
    return nx.network_simplex(g)[0]

for a in km:
    try:
        print(f"cerrada {a[0]}-{a[1]}: {costo_con(a)} USD/día")
    except nx.NetworkXUnfeasible:
        print(f"cerrada {a[0]}-{a[1]}: infactible")
```

```
# Windows, macOS y Linux
python costo_minimo.py
```

1. Compara el costo y los nueve arcos con flujo con la figura 7 de esta sección.
2. Cambia `3 * camiones[a, b]` por `4 * camiones[a, b]` en `arcos` y mira cuánto baja el costo.
3. En la parte 1, sube la capacidad de `("V", "D")` en uno (`3 * camiones[a, b] + 1` solo para esa avenida) y compara el costo: ¿cuánto vale ese palé más?

**Qué observar:** el costo mínimo es 722 USD por día, con nueve avenidas en uso y dos llenas (La Vega–El Prado, 24, y Bellavista–Los Cedros, 12). La lista de cierres tiene los mismos valores de la tabla: 1.016 para La Vega–El Prado, 928 para San Rafael–Bellavista, 818 para Puerto–Mirador e infactible para Centro–Puerto. Con capacidad 4 en lugar de 3, el costo baja a 674: sin avenidas llenas, el modelo es el del transporte. Con un palé más en La Vega–El Prado, el costo baja 8.

## Árbol de expansión mínima y el problema del agente viajero como puente a la parte 4

Otras dos preguntas sobre la misma red cierran el capítulo. No son flujos, y por eso son un puente. La primera: ¿cuánta fibra, o cuántas avenidas de lanzadera, hacen falta como mínimo para que todos los barrios queden conectados? El **árbol de expansión mínima** (*minimum spanning tree*) conecta los $n$ nodos con $n - 1$ arcos de menor largo total, y en Ciudad Ejemplo son 7 avenidas y **19 km**: Centro–Mirador (2), La Vega–El Prado (2), San Rafael–Bellavista (2), Centro–Puerto (3), Mirador–La Vega (3), El Prado–Los Cedros (3) y La Vega–San Rafael (4). Los algoritmos de **Kruskal** y **Prim**, voraces y rápidos, están en [Árboles generadores](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html) de Algoritmos. Aquí solo sirve como contraste: es un problema de redes que se resuelve con un algoritmo voraz y no con un programa lineal, y de los pocos de esta parte que no son un flujo.

La segunda es el **problema del agente viajero** (*traveling salesman problem*, TSP): visitar cada barrio una sola vez, volviendo al inicio, con el menor recorrido. En la ciudad, el mejor circuito tiene 26 km: Centro–Puerto–Bellavista–San Rafael–Los Cedros–El Prado–La Vega–Mirador–Centro. Se parece mucho a la asignación: en lugar de «a cada chofer una ruta», «a cada barrio un siguiente», con exactamente un siguiente y un anterior por barrio. Si se resuelve esa asignación con las distancias entre barrios (con la diagonal prohibida), el método húngaro da una cota inferior de **22 km**, y la solución no es un circuito sino cuatro vueltas de ida y vuelta: Centro–Puerto, Mirador–La Vega, El Prado–Los Cedros y San Rafael–Bellavista. Para convertirla en un recorrido hay que agregar restricciones que prohíban los subciclos, y con ellas la matriz deja de ser totalmente unimodular: hay que volver a la programación entera de los capítulos [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) y [6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html).

Las cotas se ordenan: el árbol de 19 km no supera al circuito, porque un circuito sin uno de sus arcos es un árbol; la asignación de 22 km tampoco, porque relaja el problema; y el óptimo es 26. Con ocho barrios hay $7!/2 = 2.520$ circuitos y se prueban todos en un instante; con las 20 tiendas de la distribuidora son $20!/2 \approx 1{,}2 \cdot 10^{18}$, y ahí se acaba la fuerza bruta: el agente viajero es NP-difícil (*NP-hard*: al menos tan difícil como los problemas NP-completos; ver [NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html)). La [ramificación y poda sobre la ciudad](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html) y las heurísticas del [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) son los caminos que siguen.

## La idea clave

Un problema de redes se escribe con nodos, arcos, capacidades y la conservación del flujo en cada nodo, y todos son programas lineales de matriz totalmente unimodular: los flujos salen enteros. La **ruta más corta** (11 km de Puerto a Los Cedros) es un flujo de una unidad cuyo dual son las distancias. El **flujo máximo** (21 camiones por hora) es igual al **corte mínimo**: las tres avenidas que llegan a Los Cedros. El **flujo de costo mínimo** (722 USD por día con capacidades, contra 674 sin ellas) contiene a los anteriores y al transporte y la asignación. El cuello de botella de una red es lo que limita todo lo que pasa por ella, y el modelo lo muestra: flujo máximo es igual a corte mínimo.

## Pruébate

### Pruébate

- **¿Qué dice la ecuación de conservación en un nodo de paso, y qué en la fuente de una red de flujo máximo?**
  Respuesta: En un nodo de paso lo que entra es lo que sale. En la fuente sale más de lo que entra, y la diferencia es el valor del flujo.
- **Una red tiene un corte de capacidad 15 y un flujo de valor 12. ¿Se puede asegurar que el flujo es máximo? ¿Y si el flujo vale 15?**
  Respuesta: Con 12, no: solo se sabe que el máximo es a lo sumo 15. Con 15, sí: ningún flujo supera a ningún corte, así que ese flujo es máximo y ese corte, mínimo.
- **En la ciudad, ¿cuál es la capacidad del corte que aísla Puerto de todo lo demás y por qué no es el mínimo?**
  Respuesta: $12 + 7 + 6 = 25$ (Centro, Mirador y Bellavista). No es el mínimo porque el corte que aísla Los Cedros cuesta 21.
- **¿Qué es un arco hacia atrás de la red residual y para qué sirve?**
  Respuesta: Es el arco inverso de uno que lleva flujo, con capacidad igual a ese flujo. Mandar flujo por él cancela flujo mandado antes; permite corregir un camino codicioso.
- **¿Por qué la ruta más corta de Puerto a Los Cedros, formulada como programa lineal, no necesita variables enteras?**
  Respuesta: Porque la matriz de incidencia es totalmente unimodular y la oferta es entera: el vértice óptimo es entero, y es un camino de arcos con flujo 1.
- **Al cerrar la avenida Centro–Puerto, el flujo de costo mínimo es infactible. ¿Cómo se puede saber sin resolver nada?**
  Respuesta: Puerto tiene que sacar 46 palés netos y sus otras avenidas, Puerto–Mirador (21) y Puerto–Bellavista (18), solo dejan salir 39: hay un corte con menos capacidad que la oferta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Una circulación es un flujo con oferta neta cero en todos los nodos. Si cada arco tiene también una cota inferior de flujo, ¿qué dice la condición de Hoffman sobre cuándo existe una circulación factible?
   Pista: busca «Hoffman circulation theorem feasible circulation lower bounds».
2. ¿Cómo se usa el flujo máximo para resolver el emparejamiento máximo en grafos bipartitos y el problema de selección de proyectos?
   Pista: busca «bipartite matching max flow reduction» y «project selection problem min cut».
3. ¿Qué es el algoritmo de Dinic y por qué su complejidad es mejor que la de Edmonds y Karp?
   Pista: busca «Dinic's algorithm level graph blocking flow».
4. ¿Qué es el teorema de Menger y cómo se relaciona con el corte mínimo?
   Pista: busca «Menger's theorem edge-disjoint paths max flow».
5. En el símplex de redes, ¿cómo decide qué arco sale del árbol y cómo actualiza los potenciales sin recalcularlos todos?
   Pista: busca «network simplex tree update potentials strongly feasible basis».

## Para saber más

### Para saber más

- [Wikipedia, «Max-flow min-cut theorem»](https://en.wikipedia.org/wiki/Max-flow_min-cut_theorem) · el teorema, su historia y sus aplicaciones, en inglés
- [Wikipedia, «Minimum-cost flow problem»](https://en.wikipedia.org/wiki/Minimum-cost_flow_problem) · el modelo general y los algoritmos que lo resuelven, en inglés
- [Wikipedia, «Edmonds–Karp algorithm»](https://en.wikipedia.org/wiki/Edmonds%E2%80%93Karp_algorithm) · la elección del camino de aumento más corto y su análisis, en inglés
- [NetworkX, flujos de red](https://networkx.org/documentation/stable/reference/algorithms/flow.html) · las funciones de flujo máximo, corte mínimo y flujo de costo mínimo que usa la práctica, en inglés
- [Google OR-Tools, flujo máximo y de costo mínimo](https://developers.google.com/optimization/flow/maxflow) · ejemplos en Python con solucionadores de flujo, en inglés
