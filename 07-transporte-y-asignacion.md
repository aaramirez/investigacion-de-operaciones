---
titulo: "Problemas en redes: transporte, transbordo y asignación"
curso: "Investigación de operaciones"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Problemas en redes: transporte, transbordo y asignación

*La distribuidora manda cada día 150 palés desde tres almacenes hasta ocho barrios, y cada envío tiene su precio. Hay 24 rutas posibles y un número inmenso de planes; el mejor cuesta 674 USD por día, y una regla ingenua cuesta 734. Este capítulo muestra dos problemas que parecen distintos, repartir mercancía y asignar cuatro choferes a cuatro rutas, y que son el mismo tipo de programa lineal: uno cuya solución sale entera sin pedirlo. Se resuelven con métodos mucho más baratos que el símplex general, y se explica por qué.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema de transporte: oferta, demanda y costos por ruta

> **Imagínalo así.** Piensa en un cuaderno con tres filas, una por almacén, y ocho columnas, una por barrio. En el margen derecho escribes cuánto puede despachar cada almacén; en el inferior, cuánto pide cada barrio. En cada casilla anotas cuánto cuesta mandar un palé por esa ruta. Tu trabajo es llenar las casillas con cantidades de modo que cada fila gaste lo que tiene, cada columna reciba lo que pide y la suma de cantidad por precio sea la menor posible.

El **problema de transporte** (*transportation problem*) tiene $m$ orígenes, cada uno con una **oferta** (*supply*) $a_i$, y $n$ destinos, cada uno con una **demanda** (*demand*) $b_j$. Mandar una unidad del origen $i$ al destino $j$ cuesta $c_{ij}$. La variable de decisión es $x_{ij}$, las unidades que viajan por esa ruta, y el modelo es:

$$
\min \sum_{i=1}^{m}\sum_{j=1}^{n} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} = a_i,\quad \sum_{i} x_{ij} = b_j,\quad x_{ij} \ge 0.
$$

Se llama **balanceado** (*balanced*) cuando $\sum a_i = \sum b_j$. Si sobra oferta, se agrega un destino ficticio que «recibe» lo que no se envía, con costo 0; si falta, un origen ficticio. Así todo problema se reduce al balanceado.

La distribuidora es un caso así. Sus orígenes son los tres almacenes (Puerto 60 palés por día, La Vega 50 y Bellavista 40) y sus destinos, los ocho barrios con su demanda: Centro 30, Puerto 14, Mirador 21, La Vega 14, El Prado 21, San Rafael 14, Los Cedros 18 y Bellavista 18. Suman 150 de cada lado. El costo de cada ruta es 2 USD por palé y por kilómetro de la ruta más corta por las avenidas (el mapa de [Ciudad Ejemplo](https://aaramirez.github.io/matematicas-discretas/08-grafos.html)), así que, por ejemplo, de Puerto a Los Cedros por Centro y El Prado son 11 km y 22 USD por palé:

| Almacén \ barrio | Centro | Puerto | Mirador | La Vega | El Prado | San Rafael | Los Cedros | Bellavista |
|---|---|---|---|---|---|---|---|---|
| Puerto | 6 | 0 | 8 | 14 | 16 | 16 | 22 | 12 |
| La Vega | 8 | 14 | 6 | 0 | 4 | 8 | 10 | 12 |
| Bellavista | 18 | 12 | 18 | 12 | 16 | 4 | 12 | 0 |

Son $3 \times 8 = 24$ variables y $3 + 8 = 11$ restricciones. Como las ofertas y las demandas suman lo mismo, una restricción sobra: la suma de las tres de oferta es igual a la suma de las ocho de demanda. El modelo tiene entonces 10 restricciones independientes, y eso fija el tamaño de todo lo que sigue.

*Diagrama: **El problema de transporte de la distribuidora, resuelto.** Una fila por almacén y una columna por barrio. En la esquina de cada casilla está el costo del palé en USD; el número grande es lo que manda el plan óptimo por esa ruta (casillas azules). El plan usa 10 de las 24 rutas y cuesta 674 USD por día: Puerto manda 30 a Centro, 14 a su propio barrio y 16 a Mirador; La Vega, 5 a Mirador, 14 a su barrio, 21 a El Prado y 10 a Los Cedros; Bellavista, 14 a San Rafael, 8 a Los Cedros y 18 a su barrio.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-1))

Es un programa lineal como los del [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html), y el [símplex](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) lo resuelve. Pero su estructura es tan regular que admite algoritmos más baratos y una propiedad que casi ningún programa lineal tiene: con ofertas y demandas enteras, hay un plan óptimo entero. La última sección demuestra por qué.

## Soluciones iniciales: esquina noroeste, costo mínimo y Vogel

Antes de optimizar hace falta un plan factible cualquiera. Hay tres recetas clásicas para armarlo, de menos a más cuidadosa. Ninguna garantiza el óptimo, y todas ocupan a lo sumo $m + n - 1 = 10$ casillas, que es lo que necesita el método de la sección siguiente.

> **Imagínalo así.** Es como repartir las mesas de un banquete entre los meseros. La esquina noroeste los reparte por orden de lista. El costo mínimo da primero a cada mesero la mesa más cercana de todo el salón, sin pensar en lo que deja a los demás. Vogel atiende primero a quien más pierde si no recibe su mejor opción.

**Esquina noroeste** (*northwest corner rule*). Se empieza arriba a la izquierda y se manda lo máximo posible: el menor entre la oferta que queda de la fila y la demanda que falta de la columna. Si se agota la fila se baja; si se agota la columna se avanza. No mira ningún costo. Con los barrios en el orden de la tabla:

1. Puerto manda 30 a Centro (la demanda de Centro queda cubierta) y 14 al barrio Puerto: le quedan 16.
2. Puerto manda 16 a Mirador y agota sus 60. Mirador aún pide 5.
3. La Vega manda 5 a Mirador, 14 a su barrio, 21 a El Prado y 10 a San Rafael: agota sus 50.
4. Bellavista manda 4 a San Rafael, 18 a Los Cedros y 18 a su barrio.

Cuesta $30 \cdot 6 + 14 \cdot 0 + 16 \cdot 8 + 5 \cdot 6 + 14 \cdot 0 + 21 \cdot 4 + 10 \cdot 8 + 4 \cdot 4 + 18 \cdot 12 + 18 \cdot 0 = 734$ USD por día.

**Costo mínimo** (*least-cost method*). Se ordenan las 24 casillas de la más barata a la más cara y se llena cada una con lo máximo posible, en ese orden. Primero caen las tres de costo 0 (cada almacén abastece su propio barrio: 14, 14 y 18), después las de costo 4 (La Vega a El Prado, 21; Bellavista a San Rafael, 14), después las de 6 (Puerto a Centro, 30; La Vega a Mirador, los 15 que le quedan), y por último, a la fuerza, Puerto a Mirador (6), Bellavista a Los Cedros (8) y Puerto a Los Cedros (10, a 22 USD cada uno). Cuesta **774**: peor que la esquina noroeste, a pesar de mirar los costos. La Vega gastó sus últimos 15 palés en Mirador a 6 y dejó a Los Cedros sin su mejor opción; el costo se lo cobró Puerto, que tuvo que llegar hasta allá por 22 el palé, y no La Vega, que habría llegado por 10. La regla es codiciosa: decide cada paso mirando solo el costo de esa casilla, no lo que cuesta no usar las demás.

**Aproximación de Vogel** (*Vogel's approximation method*, Reinfeld y Vogel, 1958). Corrige ese defecto con una idea de arrepentimiento: para cada fila y cada columna se calcula su **penalización**, la diferencia entre sus dos costos más bajos. Una fila con penalización 12 pierde 12 USD por palé si no puede usar su casilla más barata y tiene que usar la segunda. Se elige la fila o columna de mayor penalización, se llena su casilla más barata y se repiten los cálculos con lo que queda. En la distribuidora, las penalizaciones iniciales son 6, 4 y 4 para las filas y 2, 12, 2, 12, 12, 4, 2 y 12 para las columnas. Gana la columna del barrio Puerto (12; empates, por orden de lista), y su casilla más barata es Puerto a Puerto, 14 palés a costo 0. Siguen La Vega a su barrio (14), La Vega a El Prado (21), Bellavista a su barrio (18), Bellavista a San Rafael (14), Bellavista a Los Cedros (8), La Vega a Los Cedros (10), Puerto a Centro (30), Puerto a Mirador (16) y La Vega a Mirador (5). Cuesta **674**, y es el óptimo.

*Diagrama: **Tres formas de empezar.** Cada tabla es una solución inicial. El número pequeño en cada casilla es el orden en que se llenó, y el grande, los palés. La esquina noroeste (naranja) cuesta 734 USD por día; el costo mínimo (violeta), 774; Vogel (verde), 674, el óptimo de este problema. Los tres usan 10 casillas.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-2))

Que Vogel dé el óptimo aquí no es una garantía: suele quedar cerca, pero no siempre acierta. Es un punto de partida, no una respuesta. El simulador mueve ofertas, demandas y costos para ver cuánto se equivoca cada receta.

> **Laboratorio interactivo: Transporte en la red de la distribuidora: mueve ofertas, demandas y costos y mira las rutas y el costo total**
>
> Con los datos del curso, elige «Esquina noroeste» (734 USD por día), «Costo mínimo» (774), «Vogel» (674) y «Óptimo» (674). Sube la oferta de Puerto a 70: sobran 10 palés y el modelo los deja sin enviar. Baja a 20: faltan 40 y aparecen barrios sin atender. Prohíbe Puerto → Centro y mira cuánto sube el óptimo y que la esquina noroeste ni se entera. Sube la tarifa a 3 USD por palé y km y comprueba que el plan óptimo no cambia, solo su costo.
>
> Con los datos del curso: esquina noroeste 734, costo mínimo 774, Vogel 674 y el óptimo 674 USD por día. Las líneas finas son las rutas posibles; las gruesas, las que usa el plan. Un plan básico usa a lo sumo m + n − 1 = 10 rutas. Si la oferta total no es igual a la demanda, el modelo agrega un destino o un origen ficticio de costo 0: lo que queda «sin enviar» o «sin atender» se muestra en el nodo.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-lab-1

### Práctica (en la terminal): Resuelve el transporte de la distribuidora con PuLP y el solucionador HiGHS

Vas a crear una carpeta con un entorno virtual de Python, instalar las bibliotecas del curso y resolver el problema de la tabla. Solo calcula y escribe en pantalla.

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

Guarda este programa como `transporte.py` dentro de la carpeta. Con PuLP 4 las variables se crean con `add_variable` y el solucionador por omisión es HiGHS:

```
import pulp

oferta = {"Puerto": 60, "La Vega": 50, "Bellavista": 40}
barrios = ["Centro", "Puerto", "Mirador", "La Vega", "El Prado", "San Rafael", "Los Cedros", "Bellavista"]
demanda = dict(zip(barrios, [30, 14, 21, 14, 21, 14, 18, 18]))
km = {"Puerto": [3, 0, 4, 7, 8, 8, 11, 6],
      "La Vega": [4, 7, 3, 0, 2, 4, 5, 6],
      "Bellavista": [9, 6, 9, 6, 8, 2, 6, 0]}
costo = {(a, b): 2 * km[a][j] for a in oferta for j, b in enumerate(barrios)}

prob = pulp.LpProblem("transporte", pulp.LpMinimize)
x = {(a, b): prob.add_variable(f"x{i}_{j}", lowBound=0)
     for i, a in enumerate(oferta) for j, b in enumerate(barrios)}
prob += pulp.lpSum(costo[k] * x[k] for k in costo)
for i, (a, cap) in enumerate(oferta.items()):
    prob += pulp.lpSum(x[a, b] for b in barrios) <= cap, f"oferta{i}"
for j, (b, dem) in enumerate(demanda.items()):
    prob += pulp.lpSum(x[a, b] for a in oferta) == dem, f"demanda{j}"

res = prob.solve(pulp.HiGHS(msg=False))
print("estado:", res.status.name, "| costo óptimo:", pulp.value(prob.objective), "USD/día")
for (a, b), v in x.items():
    if v.value() > 1e-9:
        print(f"  {a:10s} -> {b:10s} {v.value():5.1f} palés  (costo {costo[a, b]})")
print("¿todas las cantidades son enteras?", all(abs(v.value() - round(v.value())) < 1e-9 for v in x.values()))

# esquina noroeste: recorre la tabla sin mirar costos
quedan, faltan = dict(oferta), dict(demanda)
filas, cols = list(oferta), barrios
i = j = 0
total = 0
while i < len(filas) and j < len(cols):
    q = min(quedan[filas[i]], faltan[cols[j]])
    total += q * costo[filas[i], cols[j]]
    quedan[filas[i]] -= q
    faltan[cols[j]] -= q
    if quedan[filas[i]] == 0:
        i += 1
    else:
        j += 1
print("esquina noroeste:", total, "USD/día")
```

```
# Windows, macOS y Linux
python transporte.py
```

1. Compara las diez líneas del plan con la figura 1 de la sección 1.
2. Cambia `lowBound=0` por `lowBound=0, cat="Integer"` en `add_variable`: pide enteros de forma explícita y mira si el resultado cambia.
3. Sube la oferta de Puerto a 70 y mira qué pasa con la restricción de demanda; después sube la demanda de Centro a 45 y mira el estado que devuelve el solucionador.

**Qué observar:** que el óptimo es 674 y la esquina noroeste da 734; que el plan tiene diez rutas, el máximo de un plan básico; y que todas las cantidades salen enteras sin pedirlo, la propiedad de la última sección. Con la oferta de 70 hay solución (las ofertas son restricciones de $\le$); con la demanda de 45 la oferta no alcanza y el estado es `Infeasible`.

## El método de transporte como símplex especializado

El [símplex](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) salta de vértice en vértice, y cada vértice corresponde a una **base**: las variables que pueden ser positivas, con el resto en cero. En el transporte cada columna de la matriz tiene exactamente dos unos, y eso da a las bases una forma visual.

La base de un problema de transporte tiene $m + n - 1$ variables, una menos que restricciones porque una de ellas sobra, y las casillas básicas, vistas como arcos entre almacenes y barrios, forman siempre un **árbol** (*spanning tree*): conectan los $m + n$ nodos sin cerrar ningún circuito. Cada casilla básica se calcula sumando y restando, así que con ofertas y demandas enteras las cantidades también lo son.

Las variables duales del [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) toman aquí un papel simple. El dual del transporte tiene una variable $u_i$ por cada almacén y una $v_j$ por cada barrio, con la restricción $u_i + v_j \le c_{ij}$ en cada ruta. Para una base, se fijan las variables duales con $u_i + v_j = c_{ij}$ en las diez casillas básicas (diez ecuaciones, once incógnitas: se fija $u_{\text{Puerto}} = 0$ y el resto se despeja de casilla en casilla). Este cálculo es el **método de los multiplicadores** $u$-$v$ (MODI, *modified distribution method*). Para cada casilla no básica se define su **costo reducido** (*reduced cost*):

$$
\bar{c}_{ij} = c_{ij} - u_i - v_j.
$$

Es lo que costaría, por palé, abrir esa ruta, frente a lo que ya se paga por el sistema de precios de la base. Si todos los $\bar{c}_{ij}$ son no negativos, la base es óptima: es la prueba de optimalidad del símplex de siempre. Si alguno es negativo, esa ruta conviene, y el método de transporte la hace entrar:

1. Se agrega la casilla que entra (la de costo reducido más negativo) a las básicas. Aparece un único **ciclo** (*cycle*) que usa esa casilla y casillas básicas, alternando horizontal y vertical.
2. En el ciclo se marcan signos alternados, $+$ en la casilla que entra, $-$ en la siguiente, $+$ en la otra: mandar más por la nueva ruta obliga a mandar menos por una y más por otra para que las filas y las columnas sigan cuadrando.
3. Se mueve $\theta$ palés, el menor valor de las casillas con $-$. La casilla que llega a cero sale de la base.

Es el pivoteo del símplex, solo que sin tabla: sale el cociente mínimo y entra la variable con mejor costo reducido. Aplicado al plan de la esquina noroeste, 734 USD por día:

- Con $u = (0, -2, -6)$ para Puerto, La Vega y Bellavista y $v = (6, 0, 8, 2, 6, 10, 18, 6)$ para los ocho barrios en orden, el único costo reducido negativo es el de La Vega a Los Cedros: $10 - (-2) - 18 = -6$.
- El ciclo es La Vega–Los Cedros $(+)$, Bellavista–Los Cedros $(-)$, Bellavista–San Rafael $(+)$ y La Vega–San Rafael $(-)$. Las casillas con $-$ llevan 18 y 10: $\theta = 10$, y sale La Vega–San Rafael.
- Cada palé que se mueve ahorra 6 USD: $734 - 10 \cdot 6 = 674$. Con el plan nuevo ($u = (0, -2, 0)$, $v = (6, 0, 8, 2, 6, 4, 12, 0)$) ningún costo reducido es negativo, y el menor es 4. Se acabó: 674 es el óptimo, **y es el único**, porque ninguna casilla fuera de la base tiene costo reducido cero.

*Diagrama: **Un pivote del método de transporte.** Arriba, el plan de la esquina noroeste con sus multiplicadores $u$ y $v$; la casilla La Vega–Los Cedros (rosa) tiene costo reducido $-6$, y el cuadro punteado es su ciclo, con $+10$ y $-10$ en las cuatro esquinas. Abajo, el plan después de mover 10 palés: 674 USD por día, con las tres casillas que cambiaron en verde.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-3))

Los multiplicadores se leen como precios. Como el objetivo del dual es $\sum_i a_i u_i + \sum_j b_j v_j$, cambiar la demanda de un barrio en un palé, manteniendo las mismas rutas, cambia el costo en lo que vale su $v_j$; pasar un palé de demanda de Centro ($v = 6$) a Los Cedros ($v = 12$) sube el plan 6 USD por día. Es la misma lectura de los precios sombra del capítulo 4, y vale mientras la base no cambie.

A veces dos sumas parciales coinciden y una casilla básica queda con cantidad cero: el plan es **degenerado** (*degenerate*, como en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html)) y el método sigue igual. Esta versión del símplex solo suma y resta enteros: no hay inversas de matrices ni redondeos. Es el caso más simple del **símplex de redes** (*network simplex*), que el [capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html) extiende a redes con capacidades y que usa NetworkX en `network_simplex`.

## Transbordo: pasar por centros intermedios

Hasta ahora cada palé viaja de un almacén a un barrio y el costo ya incluye el camino. Pero los palés pasan por barrios intermedios: de Puerto a Los Cedros no hay avenida, se va por Centro y El Prado. El **problema de transbordo** (*transshipment problem*) modela la red tal como es: los nodos son los ocho barrios, los arcos son las catorce avenidas (en los dos sentidos) y un palé puede pasar por cualquier nodo.

La formulación cambia poco. En cada nodo $k$ se define la oferta neta $b_k$: lo que el nodo produce menos lo que consume (por ejemplo, Puerto ofrece 60 y su propio barrio pide 14, así que $b_{\text{Puerto}} = +46$; Centro, que solo pide, tiene $b = -30$). La variable $x_{uv}$ es lo que viaja por el arco $(u, v)$, y la regla es la **conservación del flujo** (*flow conservation*):

$$
\sum_{v} x_{kv} - \sum_{u} x_{uk} = b_k \quad \text{para cada nodo } k, \qquad x \ge 0.
$$

Los nodos de paso, sin oferta ni demanda, tienen $b = 0$: lo que entra es lo que sale. Es el mismo programa del transporte, con una restricción por nodo.

Con costo de 2 USD por kilómetro en cada arco y sin límites de capacidad, el óptimo del transbordo es **674 USD por día**, igual que el del transporte. No es una coincidencia: la tabla de costos del transporte se calculó con las rutas más cortas, y cada palé de un problema de transbordo sin capacidades puede ir por su ruta más corta sin estorbar a los demás. Por eso, en este problema, el transbordo no ahorra nada. El plan pasa, eso sí, por nodos de paso: La Vega manda 31 palés a El Prado, de los cuales 10 siguen a Los Cedros.

*Diagrama: **Transbordo en Ciudad Ejemplo.** Los barrios son nodos y las avenidas, arcos; los números azules son los palés por día que el plan óptimo manda por cada una (674 USD por día). La Vega manda 31 a El Prado y 10 de ellos siguen a Los Cedros: El Prado es un nodo de paso. Las avenidas punteadas no se usan. Cada barrio indica lo que ofrece y lo que pide.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-4))

El transbordo cobra valor cuando la red restringe: nodos de paso que no se pueden usar, costos que no son proporcionales a la distancia (tarifas, peajes) o, sobre todo, arcos con **capacidad**. Con las avenidas limitadas el costo sube a 722 USD por día y el modelo ya no es una tabla de costos, sino una red: el flujo de costo mínimo del [capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html). Un truco clásico lo reduce al transporte: se da a cada nodo de paso una oferta y una demanda iguales a la oferta total (150 aquí).

## El problema de asignación y el método húngaro (Kuhn, 1955)

> **Imagínalo así.** Cuatro choferes y cuatro rutas, cada chofer con las horas que tarda en cada una. La gerencia quiere una ruta distinta por chofer y la menor suma de horas. Probar todas las combinaciones son $4! = 24$; con 20 choferes serían $20! \approx 2{,}4 \cdot 10^{18}$. Hace falta un método que no pruebe.

El **problema de asignación** (*assignment problem*) es el transporte más pequeño posible: $n$ orígenes y $n$ destinos, todas las ofertas y todas las demandas iguales a 1. El costo $c_{ij}$ es lo que cuesta que $i$ haga $j$ (aquí, horas), y la variable $x_{ij}$ vale 1 si $i$ hace $j$ y 0 si no:

$$
\min \sum_{i,j} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} = 1\ \ \forall i,\quad \sum_{i} x_{ij} = 1\ \ \forall j,\quad x_{ij} \in \{0, 1\}.
$$

Las horas de los cuatro choferes en las cuatro rutas son:

|  | Ruta Norte | Ruta Sur | Ruta Este | Ruta Oeste |
|---|---|---|---|---|
| Chofer 1 | 9 | 11 | 14 | 11 |
| Chofer 2 | 6 | 15 | 13 | 13 |
| Chofer 3 | 12 | 13 | 6 | 8 |
| Chofer 4 | 11 | 9 | 10 | 12 |

Se podría llamar a la [programación entera](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) con $x_{ij} \in \{0,1\}$; no hace falta, porque basta $x_{ij} \ge 0$, como se verá. Hay además un método propio, el **método húngaro** (*Hungarian method*), publicado por Harold Kuhn en 1955 y refinado por James Munkres en 1957. Se llama así porque Kuhn lo construyó sobre los trabajos de los húngaros Dénes Kőnig y Jenő Egerváry. Se apoya en dos observaciones.

**Teorema 7.1** (restar una constante a una fila no cambia el óptimo). Si a todos los costos de una fila, o de una columna, se les resta una misma constante $k$, las asignaciones óptimas son las mismas, y el costo de cada asignación baja exactamente $k$.

**Demostración · [Teorema 7.1](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-restar).** Toda asignación completa usa exactamente una casilla de cada fila y una de cada columna. Si se resta $k$ a la fila $i$, el costo de cada asignación baja $k$, porque contiene una sola casilla de esa fila. Todas bajan lo mismo, y el orden entre ellas no cambia. Con una columna, el argumento es igual. $\blacksquare$

∎

La segunda es que, si en una matriz con costos no negativos se puede elegir una casilla de cero por fila y por columna, esa asignación cuesta 0 en la matriz reducida y, como nada puede costar menos que 0, es óptima. El método busca producir esos ceros restando constantes. Los pasos, con el ejemplo:

1. **Restar el mínimo de cada fila.** Los mínimos son 9, 6, 6 y 9: cada fila queda con un cero.
2. **Restar el mínimo de cada columna.** Los mínimos de lo que quedó son 0, 0, 0 y 2: cada columna tiene un cero.
3. **Cubrir todos los ceros con el menor número de líneas** (filas o columnas). Si hacen falta $n$ líneas, hay $n$ ceros en filas y columnas distintas (ver abajo): se asigna entre ellos y se termina. Si hacen falta menos, hay que crear ceros nuevos.
4. **Ajustar.** Se toma $\delta$, el menor número que ninguna línea cubre; se resta de todo lo no cubierto y se suma a lo cubierto por dos líneas a la vez. Aparecen ceros sin perder los que ya servían. Se vuelve al paso 3.

*Diagrama: **El método húngaro.** Dos reducciones, una cobertura de los ceros y una decisión: si las líneas son $n$, se asigna; si son menos, se ajusta con $\delta$ y se vuelve a cubrir. Cada ajuste mejora el valor del dual, así que termina.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-5))

Con la matriz de los choferes, las dos reducciones ya dejan cuatro ceros en filas y columnas distintas. Se cubren con cuatro líneas y la asignación es Chofer 1 a la Ruta Oeste (11 horas), Chofer 2 al Norte (6), Chofer 3 al Este (6) y Chofer 4 al Sur (9): **32 horas**, la mejor de las 24. Para ver un ajuste hace falta una matriz más tramposa: si el Chofer 3 tarda 30 horas en la Ruta Este (un puente cerrado), los ceros se cubren con solo tres líneas, $\delta = 2$ y la asignación cuesta 35 horas.

*Diagrama: **El método húngaro sobre la matriz de los choferes.** Arriba, la matriz del curso: tras las dos reducciones ya hay cuatro ceros independientes y la asignación cuesta 32 horas. Abajo, con el Chofer 3 a 30 horas en la Ruta Este: tras las reducciones, tres líneas (rojo) no alcanzan, se ajusta con $\delta = 2$ y la asignación de 35 horas aparece.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-6))

Dos puntos de rigor. El primero es qué significa «cubrir con el menor número de líneas», y por qué $n$ líneas bastan para asignar.

**Teorema 7.2** (Kőnig y Egerváry (1931)). En una matriz de ceros y unos, el mayor número de ceros que no comparten fila ni columna es igual al menor número de líneas (filas o columnas) que cubren todos los ceros.

Es el teorema de Kőnig sobre grafos bipartitos (emparejamiento máximo igual a cobertura mínima), que se demuestra con caminos alternantes y usa el grafo bipartito, que se define en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html) (capítulo 8). Con $n$ líneas hay $n$ ceros independientes. El segundo punto es que el método termina con el óptimo.

**Teorema 7.3** (el método húngaro es correcto y termina). Con costos enteros, el método húngaro termina en a lo sumo $n \cdot \max c_{ij}$ ajustes y entrega una asignación de costo mínimo.

**Demostración · [Teorema 7.3](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-hungaro).** Cada resta de una fila $i$ o de una columna $j$ equivale a fijar una variable dual: $u_i$ en la fila, $v_j$ en la columna, con la matriz reducida igual a $c_{ij} - u_i - v_j \ge 0$. Mientras las entradas no sean negativas, $(u, v)$ es factible para el dual, y el valor $\sum u_i + \sum v_j$ es una cota inferior del costo de cualquier asignación. Un ajuste con $\delta$ sube $u_i$ en $\delta$ en las filas no cubiertas y baja $v_j$ en $\delta$ en las columnas cubiertas, que es exactamente restar $\delta$ a lo no cubierto y sumarlo a lo cubierto dos veces; las entradas siguen siendo no negativas por la elección de $\delta$. Si $r$ filas y $s$ columnas están cubiertas, con $r + s = k < n$, el dual cambia en $\delta\,[(n - r) - s] = \delta\,(n - k) > 0$. Como el dual está acotado por el costo de una asignación cualquiera, y con costos enteros $\delta \ge 1$, el número de ajustes es finito. Al terminar hay una asignación entre ceros de la matriz reducida: su costo es $\sum u_i + \sum v_j$, igual a la cota inferior, así que es óptima. $\blacksquare$

∎

Una implementación ingenua es $O(n^4)$; con las mejoras de Tomizawa (1971) y de Edmonds y Karp (1972) se llega a $O(n^3)$, que es lo que usan las bibliotecas.

> **Laboratorio interactivo: El método húngaro paso a paso sobre la matriz de choferes y rutas, con las líneas que cubren los ceros**
>
> Recorre los cinco pasos de la matriz del curso: dos reducciones, cuatro líneas y la asignación de 32 horas. Cambia a la matriz con el puente cerrado (Chofer 3 en la Ruta Este, 30 horas) y mira el ajuste con $\delta = 2$. Después edita las casillas con tus propias horas: el método siempre da el mismo total que probar las 24 asignaciones.
>
> Con la matriz del curso, restar el mínimo de cada fila y de cada columna ya deja cuatro ceros independientes: Chofer 1 Oeste, Chofer 2 Norte, Chofer 3 Este y Chofer 4 Sur, 32 horas. Con el puente cerrado hace falta un ajuste (δ = 2) y el total sube a 35. Las líneas rojas cubren todos los ceros con el menor número posible de líneas (por el teorema de Kőnig es igual al mayor número de ceros independientes). Edita cualquier casilla para probar tu propia matriz.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-lab-2

## Unimodularidad total: por qué estos problemas dan soluciones enteras gratis

El plan de transporte dio palés enteros y la asignación dio ceros y unos, sin declarar ninguna variable entera. Casi cualquier programa lineal se negaría: la compra de camiones del [capítulo 5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) daba $G = 3{,}75$. ¿Qué tienen de especial estos?

Un vértice de $\{x : Ax = b,\ x \ge 0\}$ es una solución básica: $x_B = B^{-1}b$, con $B$ una submatriz cuadrada no singular de $A$. Si $B$ tiene determinante $\pm 1$, la fórmula de la inversa por cofactores, $B^{-1} = \operatorname{adj}(B)/\det B$, solo tiene enteros, y con $b$ entero, $x_B$ es entero. De ahí la definición que importa.

**Definición 7.4** (matriz totalmente unimodular). Una matriz $A$ es **totalmente unimodular** (*totally unimodular*, TU) si todo determinante de una submatriz cuadrada de $A$ vale $0$, $1$ o $-1$.

**Teorema 7.5** (Hoffman y Kruskal (1956)). Si $A$ es totalmente unimodular y $b$ es un vector entero, todos los vértices de $\{x : Ax = b,\ x \ge 0\}$ son enteros. Por tanto, si el programa lineal $\min c^{\top}x$ sobre ese conjunto tiene óptimo, tiene un óptimo entero.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-vertices-enteros).** Un vértice es una solución básica $x_B = B^{-1}b$, $x_N = 0$, con $B$ una submatriz cuadrada no singular de $A$ (un conjunto de columnas linealmente independientes que completan una base; si $A$ tiene filas redundantes, se quita una antes). Su determinante es $\pm 1$ porque es no nulo y $A$ es TU. Por la fórmula de cofactores, $B^{-1} = \operatorname{adj}(B)/\det B$ tiene entradas enteras, y $x_B = B^{-1}b$ es entero porque $b$ lo es. El teorema fundamental del [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) asegura que, si hay óptimo, hay uno en un vértice. $\blacksquare$

∎

Falta ver que las matrices del transporte y de la asignación son TU. Y es un caso de un resultado más general, el de las redes.

**Teorema 7.6** (la matriz de incidencia de una red es TU). Sea $A$ la matriz de incidencia nodo-arco de un grafo dirigido: una fila por nodo, una columna por arco, con $+1$ en el nodo de donde sale el arco, $-1$ en el nodo a donde llega y $0$ en los demás. Entonces $A$ es totalmente unimodular.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-incidencia).** Por inducción sobre el tamaño $k$ de una submatriz cuadrada $C$. Para $k = 1$ la entrada es $0$ o $\pm 1$. Sea $k > 1$. Cada columna de $A$ tiene a lo sumo un $+1$ y un $-1$, y lo mismo vale para $C$. Hay tres casos. Si alguna columna de $C$ es todo ceros, $\det C = 0$. Si alguna columna de $C$ tiene exactamente un elemento no nulo, se desarrolla el determinante por esa columna: $\det C = \pm\det C'$, con $C'$ de tamaño $k - 1$, que por hipótesis vale $0$ o $\pm 1$. Si toda columna de $C$ tiene dos elementos no nulos, uno es $+1$ y el otro $-1$: la suma de todas las filas de $C$ es el vector cero, las filas son linealmente dependientes y $\det C = 0$. En los tres casos, $\det C \in \{0, \pm 1\}$. $\blacksquare$

∎

El transporte es una red: el grafo bipartito de almacenes a barrios, con un arco por ruta. Sus restricciones son la matriz de incidencia con las filas de los barrios cambiadas de signo (la demanda entra, no sale), y multiplicar una fila por $-1$ no cambia que los determinantes valgan $0$ o $\pm 1$. La asignación es el caso con todas las ofertas y demandas iguales a 1. Por los dos teoremas, **si las ofertas y las demandas son enteras, el programa lineal del transporte tiene un óptimo entero**, y la relajación lineal de la asignación tiene una solución con ceros y unos. El mismo argumento cubre todos los problemas de redes del [capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html): flujo máximo, ruta más corta y flujo de costo mínimo con capacidades enteras. Para la asignación hay incluso una descripción exacta, el **teorema de Birkhoff y von Neumann** (1946): los vértices del conjunto de matrices con filas y columnas que suman 1 son justo las matrices de permutación.

Lo que viene en el [capítulo 5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) es lo opuesto: qué pasa cuando la matriz no es TU. Un ejemplo mínimo, un triángulo, sin dirección. Su matriz de incidencia, $\begin{pmatrix}1&1&0\\0&1&1\\1&0&1\end{pmatrix}$, tiene determinante $2$, y la relajación lineal de «elegir aristas, a lo sumo una por nodo» tiene el vértice fraccionario $(\tfrac12, \tfrac12, \tfrac12)$, aunque el emparejamiento entero máximo sea de una sola arista. Los grafos **bipartitos** (sin ciclos de largo impar) son exactamente donde eso no pasa, y por eso el transporte y la asignación son «fáciles»: la asignación se resuelve en $O(n^3)$, mientras que su versión tridimensional (asignar choferes a rutas y a horarios a la vez) es [NP-completa](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) (*NP-complete*).

La propiedad se pierde con casi cualquier restricción extra: «Chofer 1 y Chofer 2 no pueden salir juntos» agrega una fila que rompe la estructura de red, y la relajación puede volver a ser fraccionaria. Y se conserva en modelos que no parecen redes: el turno del muelle del [capítulo 1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html) (el de $x_A$, $x_B$ y $x_C$, con solución 4, 3 y 6) tiene en cada columna unos seguidos, una **matriz de intervalos**, que también es TU, y por eso salió entero «por casualidad».

### Práctica (en la terminal): Asignación como programa lineal: mira ceros y unos sin pedirlos

Vas a resolver la asignación de los choferes con tres métodos distintos y a comparar. Usa el entorno virtual de la práctica anterior (si abres una terminal nueva, vuelve a activarlo con el mismo comando de esa práctica). Solo calcula.

Guarda el programa como `choferes.py`:

```
import itertools
import numpy as np
from scipy.optimize import linear_sum_assignment, linprog

choferes = ["Chofer 1", "Chofer 2", "Chofer 3", "Chofer 4"]
rutas = ["Norte", "Sur", "Este", "Oeste"]
horas = np.array([[9, 11, 14, 11],
                  [6, 15, 13, 13],
                  [12, 13, 6, 8],
                  [11, 9, 10, 12]])

# 1. el algoritmo de asignación de SciPy (de la familia del método húngaro)
filas, cols = linear_sum_assignment(horas)
print("asignación:", [(choferes[i], rutas[j], int(horas[i, j])) for i, j in zip(filas, cols)])
print("total:", int(horas[filas, cols].sum()), "horas")

# 2. el mismo problema como programa lineal, SIN pedir que las variables sean enteras
n = 4
A_eq = []
for i in range(n):                      # cada chofer hace exactamente una ruta
    fila = np.zeros((n, n)); fila[i, :] = 1; A_eq.append(fila.ravel())
for j in range(n):                      # cada ruta la hace exactamente un chofer
    col = np.zeros((n, n)); col[:, j] = 1; A_eq.append(col.ravel())
res = linprog(horas.ravel(), A_eq=np.array(A_eq), b_eq=np.ones(2 * n), bounds=(0, None), method="highs")
print("programa lineal:", res.fun, "horas")
print(np.round(res.x.reshape(n, n), 6) + 0.0)

# 3. fuerza bruta: las 4! = 24 asignaciones
todas = sorted((int(sum(horas[i, p[i]] for i in range(n))), p) for p in itertools.permutations(range(n)))
print("fuerza bruta, las tres mejores:", todas[:3])
```

```
# Windows, macOS y Linux
python choferes.py
```

1. Compara el total de los tres métodos y la matriz de `res.x`.
2. Cambia `horas[2][2]` de 6 a 30 y vuelve a correr: el total debe ser 35, como en el simulador.
3. Pon `horas[3][1] = 999` para que el Chofer 4 no pueda hacer la Ruta Sur, y mira cómo se reasignan los demás y cuánto sube el total.

**Qué observar:** los tres dan 32 horas, y la matriz del programa lineal tiene solo ceros y unos aunque nunca se pidió que fueran enteros: es la unimodularidad total en acción. La fuerza bruta también halla 32, y la siguiente mejor asignación cuesta 35. Con la Ruta Sur prohibida para el Chofer 4, el total sube de 32 a 35 horas y cambian dos asignaciones (Chofer 1 pasa al Sur y Chofer 4 al Oeste). Con 100 choferes la fuerza bruta es imposible (100! asignaciones), pero `linear_sum_assignment` resuelve la matriz en una fracción de milisegundo y `linprog`, en una décima de segundo.

> **En la práctica.** **Dónde vive la idea.** El reparto de mercancía se modela como transporte o flujo de costo mínimo en los módulos de planificación de los sistemas de gestión de transporte (TMS, *transportation management systems*). En Python, `scipy.optimize.linear_sum_assignment` resuelve asignaciones; OR-Tools tiene `LinearSumAssignment` y `SimpleMinCostFlow`; NetworkX trae `network_simplex`. La asignación aparece lejos de la logística: los rastreadores de objetos en video emparejan, cuadro tras cuadro, detecciones y trayectorias con el algoritmo húngaro, como el rastreador SORT (*Simple Online and Realtime Tracking*, 2016).

## La idea clave

El transporte, el transbordo y la asignación son programas lineales sobre una **red**: cada restricción es el balance de un nodo. Se arrancan con una solución inicial (esquina noroeste, 734; costo mínimo, 774; Vogel, 674) y el **método de transporte** la mejora con un símplex sin tabla: multiplicadores $u$ y $v$, costos reducidos $c_{ij} - u_i - v_j$ y un ciclo de $\theta$ palés. En la distribuidora basta un pivote para pasar de 734 a 674 USD por día. La asignación tiene su método, el húngaro, que resta mínimos y cubre ceros: 32 horas para cuatro choferes. Todos dan soluciones enteras gratis porque la matriz de incidencia de una red es **totalmente unimodular**. Si la matriz es totalmente unimodular, la relajación lineal ya da la solución entera.

## Pruébate

### Pruébate

- **Un problema de transporte tiene 4 almacenes y 6 destinos. ¿Cuántas variables tiene, cuántas restricciones independientes y cuántas casillas ocupa un plan básico?**
  Respuesta: $4 \times 6 = 24$ variables; $4 + 6 = 10$ restricciones, de las cuales una sobra, así que 9 independientes; y un plan básico ocupa $m + n - 1 = 9$ casillas.
- **Dos almacenes con 40 y 30 palés atienden dos barrios que piden 35 y 45. ¿Qué hay que agregar para balancear, y de qué tamaño?**
  Respuesta: Un origen ficticio con 10 palés ($80 - 70$), con costo 0: lo que reciba de él un barrio es lo que queda sin atender.
- **¿Por qué el método del costo mínimo puede perder frente a la esquina noroeste, como pasa en la distribuidora (774 contra 734)?**
  Respuesta: Porque es codicioso: llena la casilla más barata sin considerar lo que le cuesta a las demás. En la distribuidora, La Vega gastó sus últimos 15 palés en Mirador y Puerto tuvo que llevar 10 a Los Cedros a 22 USD cada uno, en vez de los 10 de La Vega.
- **Con $u = (0, -2, -6)$ y $v_{\text{Los Cedros}} = 18$, ¿cuál es el costo reducido de La Vega a Los Cedros si su costo es 10, y qué significa?**
  Respuesta: $10 - (-2) - 18 = -6$: cada palé que se mande por esa ruta (reacomodando el ciclo) ahorra 6 USD, así que el plan no es óptimo.
- **Si se resta 5 a toda la fila 2 de una matriz de asignación, ¿cambia la asignación óptima y su costo?**
  Respuesta: La asignación es la misma y su costo baja exactamente 5: toda asignación usa una casilla de esa fila.
- **¿Por qué la matriz de un triángulo sin dirección no es totalmente unimodular y por qué importa?**
  Respuesta: Su determinante es 2, no 0 ni $\pm 1$. Importa porque con una matriz así la relajación lineal puede tener un vértice fraccionario, $(\tfrac12, \tfrac12, \tfrac12)$, y ya no se puede garantizar una solución entera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la aproximación de Vogel se conoce también como el método de las diferencias, y qué variantes de la penalización existen?
   Pista: busca «Vogel's approximation method regret penalty transportation problem».
2. ¿En qué se diferencia el método de la piedra al andar (*stepping stone*), que evalúa un ciclo por casilla, de calcular los multiplicadores $u$ y $v$ de una vez?
   Pista: busca «MODI method u-v transportation stepping-stone».
3. ¿Qué es el algoritmo de Jonker y Volgenant para asignación y por qué SciPy lo usa en lugar del húngaro clásico?
   Pista: busca «Jonker Volgenant linear assignment algorithm».
4. Según Birkhoff (1946) y von Neumann (1953), ¿cómo se descompone una matriz doblemente estocástica de $3 \times 3$ en permutaciones?
   Pista: busca «Birkhoff polytope doubly stochastic permutation matrices».
5. ¿Qué son las matrices de intervalos y las de unos consecutivos, y qué otros modelos de turnos son totalmente unimodulares?
   Pista: busca «consecutive ones property totally unimodular».

## Para saber más

### Para saber más

- [Wikipedia, «Hungarian algorithm»](https://en.wikipedia.org/wiki/Hungarian_algorithm) · el método de Kuhn y Munkres, con la historia y las mejoras a O(n³), en inglés
- [Wikipedia, «Transportation theory»](https://en.wikipedia.org/wiki/Transportation_theory_%28mathematics%29) · el problema de transporte y su historia, en inglés
- [Wikipedia, «Unimodular matrix»](https://en.wikipedia.org/wiki/Unimodular_matrix) · matrices unimodulares y totalmente unimodulares, y el teorema de Hoffman y Kruskal, en inglés
- [SciPy, linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html) · la función de asignación que se usa en la práctica, en inglés
- [Google OR-Tools, asignación lineal](https://developers.google.com/optimization/assignment/assignment_example) · asignación y flujo de costo mínimo en Python, con ejemplos, en inglés
