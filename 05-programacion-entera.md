---
titulo: "Programación entera: modelar con variables binarias"
curso: "Investigación de operaciones"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Programación entera: modelar con variables binarias

*El modelo lineal de la compra de camiones pide 3,75 camiones grandes y 2,25 pequeños. No se pueden comprar, y los redondeos cercanos fallan: uno se pasa del presupuesto y otro deja de lado el mejor plan, que es comprar 5 grandes y ninguno pequeño. Este capítulo enseña a modelar decisiones indivisibles, de sí o no, con variables enteras y binarias: abrir o no un almacén, pagar o no el arranque de la línea. Con la técnica de la M grande y las restricciones lógicas, un costo fijo y una regla de negocio se vuelven desigualdades lineales que un solucionador entiende, y la distribuidora descubre qué tres almacenes conviene abrir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué redondear la solución lineal no funciona

Una panadería puede hornear 3,75 bandejas de pan, porque la masa se parte. No puede comprar 3,75 hornos. La **distribuidora** (la Distribuidora Ejemplo, la mayorista de abarrotes, bebidas y limpieza de Ciudad Ejemplo que recorre el curso) está a punto de ampliar su flota y tiene una decisión así: qué camiones comprar.

Hay dos modelos. El **camión grande** lleva 8 palés por viaje y cuesta 9 mil USD; el **pequeño** lleva 5 palés y cuesta 5 mil USD. El presupuesto es de 45 mil USD y el estacionamiento tiene 6 plazas. Con $G$ camiones grandes y $P$ pequeños, el modelo es

$$
\max\ 8G + 5P \quad \text{sujeto a} \quad 9G + 5P \le 45,\quad G + P \le 6,\quad G, P \ge 0.
$$

Es un modelo lineal como los de los capítulos [2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) y [3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html), y su óptimo está en un vértice: el cruce de las dos rectas, donde $9G + 5(6 - G) = 45$, es decir $4G = 15$. La solución es $G = 3{,}75$, $P = 2{,}25$, con $8 \cdot 3{,}75 + 5 \cdot 2{,}25 = 41{,}25$ palés por viaje. Falta lo que el modelo lineal no sabe: que los camiones se compran de uno en uno. Esa exigencia hace que el problema sea de **programación entera** (*integer programming*), que es la programación lineal más la obligación de que algunas variables (o todas) valgan enteros. Si todas lo son, el problema es **entero puro** (*pure integer*); si solo algunas, **entero mixto** (*mixed-integer*, de ahí la sigla MILP, *mixed-integer linear programming*); si además valen solo 0 o 1, es **binario** (*binary* o *0-1*).

La salida más tentadora es redondear. Se resuelve el problema lineal, que se sabe resolver bien, y se lleva cada variable al entero más cercano. Con el camión grande hay 3,75 y con el pequeño 2,25, así que el redondeo al más cercano propone $(4, 2)$. Pero $9 \cdot 4 + 5 \cdot 2 = 46$: cuesta 46 mil USD y el presupuesto es de 45 mil. El plan **no es factible**. Redondear hacia abajo da $(3, 2)$, que sí cabe y lleva 34 palés por viaje; quitarle un pequeño al redondeo anterior, $(4, 1)$, lleva 37; y el mejor de los cuatro vecinos enteros de la solución lineal, $(3, 3)$, lleva 39. Ninguno es el óptimo. El mejor plan entero es $(5, 0)$, con $8 \cdot 5 = 40$ palés por viaje y 45 mil USD de gasto, y no es vecino de la solución lineal: está a 1,25 camiones grandes de distancia.

> **Imagínalo así.** Un jefe de cuadrilla tiene que repartir a 3,75 personas entre dos mesas del muelle. Contratar a 4 en una y a 2 en la otra cuesta más de lo que hay; dejar a 3 y a 2 desperdicia un sueldo ya pagado. El reparto que de verdad funciona (5 personas en una mesa y ninguna en la otra) no se parece a nada de lo que salió de dividir. Redondear es adivinar el entero cerca del punto fraccionario; el óptimo entero puede estar lejos.

*Diagrama: **Redondear la solución lineal.** El plano de camiones grandes ($G$) y pequeños ($P$) con la región factible y sus 25 puntos enteros factibles. La solución lineal (el rombo morado, $41{,}25$) no es un punto entero; su redondeo $(4, 2)$ cae fuera por 1 mil USD de presupuesto. A la derecha, los vecinos enteros y su valor; el óptimo entero, $(5, 0)$ con 40, está marcado con un anillo ámbar. Las rectas punteadas son las curvas de nivel $8G + 5P = 40$ y $8G + 5P = 41{,}25$.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-diagrama-1))

El problema no es de este ejemplo. Con $n$ variables enteras hay $2^n$ vecinos por revisar si se redondea cada una hacia arriba o hacia abajo, y la mayoría de las veces ninguno es factible. Una asignación de choferes a rutas, donde cada chofer toma exactamente una, redondeada, deja choferes sin ruta o rutas con dos. Y un redondeo factible puede ser malo sin avisar: $(3, 2)$ lleva 34 palés por viaje, 6 menos que el mejor plan, y nada en el redondeo lo delata. La solución lineal sirve para otra cosa: como **cota** (*bound*). Ningún plan entero puede superar 41,25, y por tanto el mejor plan entero queda a lo sumo 1,25 palés por viaje (3 %) por debajo del sueño fraccionario. Esa idea, usar el problema lineal como techo, es el motor de todo el capítulo siguiente.

> **Laboratorio interactivo: Redondea la solución lineal sobre la cuadrícula de puntos enteros**
>
> Deja el presupuesto en 45 mil y las plazas en 6, y cambia el redondeo: el más cercano cae fuera por 1 mil, hacia abajo da 34 y hacia arriba cae fuera por mucho. Compara 38 (el redondeo acierta) con 37 y 52 (falla) y mira por qué; con tu propuesta (arriba a la derecha) busca tú el mejor punto entero.
>
> Se maximiza 8 G + 5 P (palés por viaje) con 9 G + 5 P ≤ presupuesto (miles de USD) y G + P ≤ plazas. Con los valores por omisión (45 y 6) la solución lineal es (3,75; 2,25) con 41,25; el óptimo entero, (5, 0) con 40. Compara 38 (el redondeo acierta) con 37 y 52 (falla).
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-lab-1

## Variables binarias: decisiones de sí o no

Una **variable binaria** (*binary variable*) es una variable de decisión que solo puede valer 0 o 1: 1 es «sí» y 0 es «no». Es el interruptor de la luz: no tiene posición 0,6. Con una por cada decisión de sí o no, casi cualquier regla de negocio se escribe como una desigualdad.

Un ejemplo pequeño es la **carga de un camión**. Un camión de 10 palés puede llevar cinco lotes: bebidas (4 palés, 40 USD), limpieza (3 palés, 25 USD), abarrotes (5 palés, 45 USD), lácteos (2 palés, 22 USD) y snacks (1 palé, 9 USD). Cada lote va o no va: no se manda el 80 % de un lote de abarrotes. Con $y_i = 1$ si el lote $i$ se carga:

$$
\max\ 40y_1 + 25y_2 + 45y_3 + 22y_4 + 9y_5 \quad \text{s.a.} \quad 4y_1 + 3y_2 + 5y_3 + 2y_4 + y_5 \le 10,\quad y_i \in \{0, 1\}.
$$

Es la **mochila** (*knapsack*). Su relajación lineal, que deja que $y_i$ valga cualquier número entre 0 y 1, carga lácteos y bebidas completos (6 palés) y el 80 % de los abarrotes, y vale 98 USD. El óptimo entero es 96 USD: bebidas, limpieza, lácteos y snacks, con los 10 palés. De las $2^5 = 32$ combinaciones, 25 caben en el camión. En el [capítulo 9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html) la misma mochila se resuelve con programación dinámica.

Las variables binarias aparecen en tres papeles:

- **Elegir** (*selection*): cargar o no un lote, comprar o no un camión, asignar o no a un chofer a una ruta.
- **Activar** (*indicator*): señalar que algo pasó. «El almacén de Centro está abierto» activa su costo fijo y su capacidad.
- **Contar con lógica**: la suma de varias binarias cuenta cuántas decisiones se tomaron, y se puede limitar: $\sum y \le 3$.

Una variable **entera general** (*general integer*), como el número de camiones $G$ y $P$, es la hermana mayor: puede valer 0, 1, 2, 3… Una binaria es una entera con cota superior 1, y una entera con cota pequeña a veces se escribe como varias binarias. En la práctica casi todo el trabajo de modelar enteros es con binarias, porque con ellas se escribe la lógica.

## Costos fijos, restricciones lógicas (o, si entonces) y la técnica de la M grande

La distribuidora alquila un local para un almacén nuevo. El alquiler se paga completo si despacha un solo palé y no se paga si el local está cerrado. Un costo así, que es todo o nada, se llama **costo fijo** (*fixed cost*) y no es lineal: el costo no sube proporcionalmente con lo que se despacha, sino que da un salto en cero. Rompe la proporcionalidad, el primer supuesto de la linealidad (capítulo 1), y se repara con una binaria.

Sea $x$ lo que se despacha desde el almacén y $y$ la binaria «el almacén está abierto». El costo total es $F\,y + c\,x$, con $F$ el costo fijo y $c$ el costo por palé. Falta la regla que liga las dos: si $y = 0$, $x$ debe ser 0. Eso se escribe con la **técnica de la M grande** (*big-M*):

$$
x \le M\,y.
$$

Con $y = 1$ la desigualdad queda $x \le M$, que no estorba si $M$ es lo bastante grande. Con $y = 0$ queda $x \le 0$, y como $x \ge 0$, obliga a $x = 0$. Una sola desigualdad hace el trabajo de un «si no se abre, no se despacha». La $M$ se elige como el mayor valor que $x$ puede tomar de verdad: la capacidad del almacén, o la demanda total si es menor. Esta $M$ no es la «M grande» del [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html), que es un método para empezar el símplex con variables artificiales; comparten el nombre y la idea de «un número enorme», nada más.

**El valor de $M$ importa.** Es tentador poner 1.000.000 «por si acaso». Hay dos problemas. El primero, numérico: los solucionadores aceptan que una binaria valga $10^{-6}$ en lugar de 0 (la **tolerancia de integralidad**, *integrality tolerance*), y con $M = 10^6$ un «cero» de esos deja pasar un palé gratis. El segundo, de eficiencia: cuanto mayor es $M$, más pequeña puede ser $y$ en la relajación lineal, y la relajación paga una fracción minúscula del costo fijo. Se verá con números en la sección 5.

El mismo truco sirve para el **plan de producción por meses** del capítulo 1 (demanda 30, 50, 40 y 60 palés; capacidad de 50 por mes; 10 USD por palé, 2 USD por guardar un palé un mes). Si arrancar la línea cuesta 80 USD cada mes que se usa, la decisión «producir este mes» es una binaria $y_t$ y la desigualdad $x_t \le 50\,y_t$ la liga con lo que se produce. El óptimo es producir 30, 50, 50 y 50 palés, con 10 de inventario al final del mes 3: 2.140 USD, contra 1.820 USD sin preparación. Con $M = 50$, la capacidad, la relajación lineal vale 2.108 USD; con $M = 180$, la demanda total, 1.900; con $M = 1.000$, 1.834,4. El óptimo entero es 2.140 en todos los casos, pero cuanto más ajustada es $M$, más cerca queda la cota.

**Restricciones lógicas.** Con binarias se escribe cualquier combinación de «y», «o» y «si entonces». La tabla las resume, con $y_A$, $y_B$ las decisiones de abrir dos almacenes:

| Regla | Restricción |
|---|---|
| Al menos uno de los dos (*or*, «o») | $y_A + y_B \ge 1$ |
| A lo sumo uno | $y_A + y_B \le 1$ |
| Exactamente uno | $y_A + y_B = 1$ |
| Si A, entonces B (*implication*) | $y_A \le y_B$ |
| A solo si B, y B solo si A | $y_A = y_B$ |
| A lo sumo $k$ de un grupo | $\sum y \le k$ |

La de «si A entonces B» es la más usada. Si $y_A = 1$, obliga a $y_B = 1$; si $y_A = 0$, no dice nada de B. Y la de «o» entre dos **restricciones completas** (cumplir una u otra) también usa $M$: para exigir $g_1(x) \le b_1$ o $g_2(x) \le b_2$ se agregan $g_1(x) \le b_1 + M(1 - y)$ y $g_2(x) \le b_2 + M\,y$, de modo que con $y = 1$ la primera manda y la segunda queda relajada, y al revés con $y = 0$.

*Diagrama: **De la frase de la gerencia a la desigualdad.** Seis reglas de negocio sobre la apertura de almacenes, cada una con su restricción binaria y, a la derecha, el costo diario del plan óptimo cuando la regla se agrega (calculado con HiGHS, un solucionador libre de programación lineal y entera). Las reglas que ya se cumplen (San Rafael solo si abre La Vega) no cambian nada; las demás suben el costo respecto de los 2.704 USD por día del plan libre.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-diagrama-2))

El efecto en el plan es el que se espera. Si la gerencia exige que «si abre Centro, abra Puerto» ($y_C \le y_P$), el plan cambia a Puerto, La Vega y San Rafael, y el costo sube de 2.704 a 2.774 USD por día; si pide «abrir Puerto o Bellavista» pasa lo mismo, porque el plan libre no abre ninguno de los dos. Exigir exactamente cuatro almacenes cuesta 3.232.

*Diagrama: **Cómo se modela una decisión con costo fijo.** Cinco pasos: nombrar la decisión binaria, ligarla con la actividad ($x \le M\,y$), elegir la $M$ más chica válida, sumar el costo fijo al objetivo y agregar las reglas lógicas. Si la relajación lineal queda lejos del entero, se vuelve al paso de la $M$ (o se desagrega la restricción) antes de pedirle más trabajo al solucionador.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-diagrama-5))

## Modelos clásicos: mochila, localización de instalaciones, cobertura de conjuntos y turnos

Cuatro modelos aparecen una y otra vez, con nombres distintos, en logística, redes y personal. La mochila ya se vio en la sección 2; los otros tres se arman con las mismas piezas.

### Localización de instalaciones con costo fijo

La distribuidora tiene tres almacenes (Puerto, La Vega y Bellavista) y estudia cinco **candidatos**, cada uno con un costo fijo por día y una capacidad en palés por día:

| Candidato | Costo fijo (USD/día) | Capacidad (palés/día) |
|---|---|---|
| Puerto | 900 | 60 |
| La Vega | 700 | 50 |
| Bellavista | 600 | 40 |
| Centro | 1.000 | 70 |
| San Rafael | 500 | 40 |

Las tiendas piden 150 palés por día, repartidos por barrio (Centro 30, Puerto 14, Mirador 21, La Vega 14, El Prado 21, San Rafael 14, Los Cedros 18, Bellavista 18). El transporte cuesta 2 USD por palé y km de la ruta más corta por las avenidas. Es el **problema de localización con capacidades** (*capacitated facility location*). Sean $a$ los candidatos y $d$ los barrios, $F_a$ el costo fijo, $K_a$ la capacidad, $D_d$ la demanda y $c_{ad} = 2 \times$ (km de $a$ a $d$):

$$
\min \sum_a F_a\,y_a + \sum_{a,d} c_{ad}\,x_{ad} \quad \text{s.a.} \quad \sum_a x_{ad} = D_d\ \ \forall d,\quad \sum_d x_{ad} \le K_a\,y_a\ \ \forall a,\quad x_{ad} \ge 0,\ y_a \in \{0, 1\}.
$$

La primera familia exige que cada barrio reciba lo que pide; la segunda es la restricción con $M$ (aquí $M = K_a$, la capacidad: la $M$ más ajustada que existe). Son 5 binarias y 40 continuas. Con tan pocas binarias se puede mirar todo: 31 combinaciones posibles de almacenes abiertos, de las cuales solo 14 tienen capacidad para los 150 palés. Ningún par alcanza (el mayor, Centro y Puerto, suma 130), así que hay que abrir al menos tres. Los cinco mejores conjuntos:

| Almacenes abiertos | Fijo | Transporte | Total (USD/día) |
|---|---|---|---|
| La Vega, Centro, San Rafael | 2.200 | 504 | **2.704** |
| Puerto, La Vega, San Rafael | 2.100 | 674 | 2.774 |
| La Vega, Bellavista, Centro | 2.300 | 494 | 2.794 |
| Bellavista, Centro, San Rafael | 2.100 | 754 | 2.854 |
| Puerto, La Vega, Bellavista (los actuales) | 2.200 | 674 | 2.874 |

El óptimo abre Centro, el más caro (1.000 USD por día), porque despacha 65 palés (Centro 30, Puerto 14 y Mirador 21) con muy poco transporte: un costo fijo alto se paga si el almacén queda en el centro de la demanda. Mover la operación de los tres almacenes actuales al plan óptimo ahorra 170 USD por día. El plan completo del [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) deja Puerto abierto por su muelle, su armado y la Caja Hogar, y esa regla cuesta 70 USD por día (2.774 frente a 2.704).

*Diagrama: **La red óptima.** El mapa de Ciudad Ejemplo con sus catorce avenidas (kilómetros junto a cada línea) y los tres almacenes abiertos: Centro, La Vega y San Rafael. Cada flecha lleva los palés por día que viajan por esa avenida, en el color del almacén de origen; Los Cedros recibe 10 de La Vega y 8 de San Rafael. A la derecha, el desglose del costo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-diagrama-3))

> **Laboratorio interactivo: Decide qué almacenes abrir: marca los costos fijos y mira la red de distribución**
>
> Parte de los tres almacenes actuales (2.874 USD por día) y pulsa «Abrir el mejor conjunto» para ver los 2.704 con La Vega, Centro y San Rafael. Cierra Centro (queda infactible: La Vega y San Rafael suman solo 90 palés por día) y abre Puerto en su lugar; luego abre los cinco y compara. Cambia los costos fijos a la mitad y al doble y mira cuándo cambia el conjunto óptimo (con el doble, el plan pasa a Puerto, La Vega y San Rafael).
>
> Cada marca decide qué almacenes están abiertos (la variable binaria y). Con ellos, el transporte de menor costo se resuelve como un problema de transporte: 2 USD por palé y km de la ruta más corta por las avenidas. Si la capacidad abierta no llega a los 150 palés por día, el conjunto es infactible. La lista de abajo compara los 31 conjuntos posibles.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-lab-2

### Práctica (en la terminal): Modela la apertura de almacenes con PuLP y HiGHS y agrega candidatos

Vas a escribir el modelo de localización de arriba con PuLP 4 (una biblioteca de modelado en Python) y resolverlo con HiGHS (el solucionador libre de programación lineal y entera), y luego a agregarle candidatos sintéticos para ver qué le pasa al solucionador. Necesitas la carpeta `operaciones` y su entorno virtual de los capítulos anteriores; si no los tienes, los comandos los crean. El programa solo calcula y escribe `almacenes.log`, el registro de HiGHS, en la misma carpeta.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install pulp highspy networkx

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install pulp highspy networkx
```

Guarda el programa como `almacenes.py`. PuLP 4 crea las variables con `add_variable` y resuelve con HiGHS por omisión; `solve` devuelve un objeto con el estado, el tiempo y la brecha.

```
"""Abrir almacenes: localización con costo fijo, con PuLP 4 y HiGHS.

Uso: python almacenes.py [N_EXTRA] [--fuerte]
  N_EXTRA   candidatos sintéticos que se suman a los 5 del curso (por omisión, 0)
  --fuerte  agrega la restricción x[a, d] <= demanda[d] * y[a] (formulación desagregada)
"""
import os
import random
import re
import sys

import networkx as nx
import pulp

# Avenidas de Ciudad Ejemplo: (barrio, barrio): km
AV = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6,
      ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2,
      ("E", "B"): 6, ("M", "R"): 7}
NOMBRE = {"C": "Centro", "P": "Puerto", "M": "Mirador", "V": "La Vega", "D": "El Prado",
          "R": "San Rafael", "E": "Los Cedros", "B": "Bellavista"}
DEMANDA = {"C": 30, "P": 14, "M": 21, "V": 14, "D": 21, "R": 14, "E": 18, "B": 18}  # palés por día
# candidato: (barrio, costo fijo en USD por día, capacidad en palés por día)
CANDIDATOS = {"Puerto": ("P", 900, 60), "La Vega": ("V", 700, 50), "Bellavista": ("B", 600, 40),
              "Centro": ("C", 1000, 70), "San Rafael": ("R", 500, 40)}
COSTO_KM = 2  # USD por palé y km

args = [a for a in sys.argv[1:] if not a.startswith("--")]
n_extra = int(args[0]) if args else 0
fuerte = "--fuerte" in sys.argv

G = nx.Graph()
for (a, b), km in AV.items():
    G.add_edge(a, b, km=km)
dist = dict(nx.all_pairs_dijkstra_path_length(G, weight="km"))

azar = random.Random(7)
cand = dict(CANDIDATOS)
for i in range(n_extra):  # locales nuevos en barrios al azar, con costos y capacidades parecidos
    barrio = azar.choice(list(NOMBRE))
    cand[f"Local {i + 1} ({NOMBRE[barrio]})"] = (barrio, azar.randrange(500, 1100, 50), azar.randrange(30, 80, 10))

prob = pulp.LpProblem("abrir_almacenes", pulp.LpMinimize)
y = {a: prob.add_variable(f"y_{i}", cat="Binary") for i, a in enumerate(cand)}
x = {(a, d): prob.add_variable(f"x_{i}_{d}", lowBound=0) for i, a in enumerate(cand) for d in DEMANDA}

prob += (pulp.lpSum(cand[a][1] * y[a] for a in cand)
         + pulp.lpSum(COSTO_KM * dist[cand[a][0]][d] * x[a, d] for a, d in x))
for d in DEMANDA:  # cada barrio recibe lo que demanda
    prob += pulp.lpSum(x[a, d] for a in cand) == DEMANDA[d]
for a in cand:  # solo envía un almacén abierto, y hasta su capacidad
    prob += pulp.lpSum(x[a, d] for d in DEMANDA) <= cand[a][2] * y[a]
    if fuerte:
        for d in DEMANDA:
            prob += x[a, d] <= DEMANDA[d] * y[a]

if os.path.exists("almacenes.log"):
    os.remove("almacenes.log")  # HiGHS agrega al final del archivo
stats = prob.solve(pulp.HiGHS(msg=False, threads=1, logPath="almacenes.log"))

registro = open("almacenes.log", encoding="utf-8").read()  # el registro de HiGHS
nodos = re.search(r"^\s*Nodes\s+(\d+)", registro, re.M).group(1)
iteraciones = re.search(r"^\s*LP iterations\s+(\d+)", registro, re.M).group(1)

abiertos = [a for a in cand if y[a].value() > 0.5]
fijo = sum(cand[a][1] for a in abiertos)
total = pulp.value(prob.objective)
print(f"candidatos: {len(cand)}   estado: {stats.status_str}")
print(f"abrir: {', '.join(abiertos)}")
print(f"costo total {total:.0f} USD/día = {fijo:.0f} fijo + {total - fijo:.0f} transporte")
for a in abiertos:
    envios = {d: round(x[a, d].value()) for d in DEMANDA if x[a, d].value() > 1e-6}
    print(f"  {a}: {envios}")
print(f"nodos: {nodos}   iteraciones del símplex: {iteraciones}   tiempo: {stats.time:.2f} s   brecha: {stats.gap_rel:.2%}")
```

```
# Windows (PowerShell)
python almacenes.py
python almacenes.py 10
python almacenes.py 30
python almacenes.py 60
python almacenes.py 120
python almacenes.py 120 --fuerte

# macOS y Linux
python3 almacenes.py
python3 almacenes.py 10
python3 almacenes.py 30
python3 almacenes.py 60
python3 almacenes.py 120
python3 almacenes.py 120 --fuerte
```

1. Corre sin argumentos y compara con la tabla de arriba.
2. Agrega 10, 30, 60 y 120 candidatos sintéticos (locales nuevos en barrios al azar, con costos y capacidades parecidos y una semilla fija, así que todos ven los mismos) y anota nodos, iteraciones y tiempo.
3. Con 120 candidatos, compara con y sin `--fuerte`, que agrega $x_{ad} \le D_d\,y_a$ para cada par.
4. Abre `almacenes.log` y busca las columnas `BestBound`, `BestSol` y `Gap`.

**Qué observar:** sin argumentos, `Optimal`, La Vega, Centro y San Rafael, 2.704 USD por día (2.200 fijo y 504 de transporte), en un solo nodo. Con 5, 15 y 35 candidatos HiGHS sigue resolviendo en 1 nodo, con 66, 87 y 243 iteraciones del símplex. Con 65 candidatos necesita unos 29 nodos y 3.861 iteraciones; con 125, unos 51 nodos y 13.707 iteraciones, y el tiempo pasa de centésimas de segundo a varios segundos. Con `--fuerte` y 125 candidatos el mismo problema baja a unos 33 nodos. Las cifras exactas dependen de la versión de HiGHS y de la máquina; la tendencia no: cada candidato nuevo agrega una binaria, y el árbol de búsqueda crece mucho más rápido que el número de candidatos. En `almacenes.log`, la brecha (*gap*) empieza grande y se cierra a medida que `BestBound` sube hasta `BestSol`.

### Cobertura de conjuntos

Otra pregunta es cuántos almacenes hacen falta para que **todo barrio quede a menos de 4 km** de alguno. No hay costos ni capacidades: solo cobertura. Sea $N(d)$ el conjunto de barrios desde donde se llega a $d$ en 4 km o menos (incluido $d$ mismo):

$$
\min \sum_a y_a \quad \text{s.a.} \quad \sum_{a \in N(d)} y_a \ge 1\ \ \forall d,\quad y_a \in \{0, 1\}.
$$

Es el **problema de cobertura de conjuntos** (*set covering*): cada almacén cubre un conjunto de barrios, y se busca la menor colección de conjuntos que cubre todos. Con las distancias de Ciudad Ejemplo, Centro cubre Centro, Puerto, Mirador y La Vega; El Prado cubre El Prado, Los Cedros y La Vega; San Rafael cubre San Rafael, Bellavista y La Vega. Esos tres cubren los ocho barrios, y no hay ningún par que lo logre: el mínimo es 3 y hay 11 maneras de elegirlos. Si el radio sube a 5 km, bastan 2 (Centro y San Rafael). Una regla de $\ge$ con coeficientes 0 y 1 es la firma de la cobertura.

### Turnos

Un último clásico, el de los **turnos** (*shift scheduling*): **cuántas cuadrillas contratar y a qué hora arranca cada una** para cubrir la demanda de cuadrillas del muelle, hora por hora. Sea $z_s$ el número de cuadrillas que comienzan a la hora $s$ y trabajan 6 horas seguidas (las variables son **enteras generales**, no binarias):

$$
\min \sum_s z_s \quad \text{s.a.} \quad \sum_{s \,:\, s \le h < s + 6} z_s \ge r_h\ \ \forall h,\quad z_s \ge 0\ \text{entero},
$$

con $r_h$ las cuadrillas que hacen falta en la hora $h$. Con las cuadrillas por hora que calcula el [capítulo 10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) para el día de 6:00 a 18:00 (1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2, 1, que suman 27 cuadrilla-horas) y turnos de 6 horas, bastan 6 turnos: una cuadrilla que arranca a las 6:00, dos a las 7:00 y una a las 10:00, 11:00 y 12:00. Son 36 cuadrilla-horas pagadas contra 27 necesarias: ese es el precio de contratar turnos largos en vez de horas sueltas. Es una cobertura con una pequeña complicación (cada variable cubre horas consecutivas), y el [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) la resuelve con programación con restricciones.

| Modelo | Variables | Restricción típica |
|---|---|---|
| Mochila (lotes de un camión) | binaria por lote | $\sum w_i y_i \le W$ |
| Localización (qué almacenes abrir) | binaria por local | $\sum_d x_{ad} \le K_a y_a$ |
| Cobertura (todo barrio a 4 km) | binaria por candidato | $\sum_{a \in N(d)} y_a \ge 1$ |
| Turnos (cuadrillas del muelle) | entera por hora | cubrir cada hora |

## La relajación lineal y por qué una formulación es mejor que otra

Soltar la exigencia de enteros y resolver el problema lineal que queda se llama **relajación lineal** (*linear relaxation*). La sección 1 la usó sin nombrarla, y se vuelve un teorema.

**Teorema 5.1** (la relajación es una cota). En un problema entero de maximización, el valor óptimo de la relajación lineal es mayor o igual que el del problema entero ($z_{LP} \ge z_{IP}$); en uno de minimización, es menor o igual. Si la solución óptima de la relajación ya es entera, es óptima para el problema entero.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#c5-cota).** Toda solución factible del problema entero cumple las restricciones lineales y, además, la integralidad: es factible para la relajación, que solo omite la segunda exigencia. El conjunto factible del problema entero está, pues, contenido en el de la relajación. El máximo sobre un conjunto contenido en otro no puede superar al máximo sobre el conjunto mayor, así que $z_{IP} \le z_{LP}$. Para la última afirmación: si la solución óptima $x^*$ de la relajación es entera, es factible para el problema entero y vale $z_{LP}$; como ninguna factible del entero supera $z_{LP}$, $x^*$ es óptima para él. En minimización el argumento es el mismo con las desigualdades invertidas. $\blacksquare$

∎

Para la compra de camiones, $z_{LP} = 41{,}25$ y $z_{IP} = 40$: la **brecha** (*gap*) de la relajación es 1,25, un 3,1 % del óptimo. Con la mochila, 98 contra 96. Con la localización de almacenes, la cifra depende de cómo se escriba el modelo, y eso lleva al punto de la sección.

**Dos formulaciones del mismo problema** (*formulation*) tienen exactamente los mismos puntos enteros factibles, pero pueden tener relajaciones muy distintas. Una formulación es **mejor** cuanto más se parece su relajación a la **envolvente convexa** (*convex hull*) de los puntos enteros, que es el polígono más pequeño que los contiene a todos. Si la relajación fuera exactamente esa envolvente, su óptimo sería un vértice entero y el símplex resolvería el problema entero sin ramificar. Para la compra de camiones, la envolvente de los 25 puntos enteros factibles es el cuadrilátero con vértices $(0, 0)$, $(5, 0)$, $(3, 3)$ y $(0, 6)$, mucho más chico que el polígono original, y su vértice óptimo es el $(5, 0)$ de siempre. Una sola desigualdad más, $3G + 2P \le 15$, que no quita ningún punto entero, lo logra. El capítulo 6 muestra de dónde sale.

En la localización, la restricción $\sum_d x_{ad} \le K_a y_a$ es válida pero **débil**: dice que, en total, un almacén abierto despacha lo que su capacidad permite. En la relajación, $y_a$ puede ser $0{,}3$ y pagar el 30 % del costo fijo para despachar el 30 % de la capacidad. La **formulación desagregada** (*disaggregated*, *strong*) agrega, para cada almacén y cada barrio, $x_{ad} \le D_d\,y_a$: no se le puede enviar a un barrio más de lo que pide, y $y_a$ debe cubrir al menos la fracción del barrio que más recibe. Son $5 \times 8 = 40$ desigualdades más, y todas son válidas para los enteros porque con $y_a = 1$ solo exigen $x_{ad} \le D_d$, que ya se cumple. El efecto sobre la cota:

*Diagrama: **La cota de la relajación según la formulación.** El costo de la relajación lineal de la apertura de almacenes (el modelo es de minimizar, así que una cota más alta es mejor) con cinco formas de escribir el costo fijo. El óptimo entero, 2.704, es el mismo en todas. La brecha es lo que le falta a la cota para llegar a él.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html#05-diagrama-4))

Con $M = 1.000$ la cota es 462,9, el 83 % por debajo del óptimo; con $M = 150$, 1.114; con $M$ igual a la capacidad de cada almacén, 2.446,6 (9,5 % de brecha); con la formulación desagregada, 2.611,6 (3,4 %). En la última, la relajación abre Centro y San Rafael completos y La Vega al 80 %: está a un paso del óptimo. Esa diferencia se paga en el árbol: en la práctica de la sección 4, con 125 candidatos, la formulación débil necesita 51 nodos y la desagregada 33. La desagregada tiene más restricciones, pero casi siempre gana: una formulación **más grande pero más fuerte** suele resolverse más rápido.

La regla de oficio sale de ahí: la mejor $M$ es la más pequeña que sea válida, y si el modelo lo permite, conviene desagregar. Los solucionadores modernos hacen parte de ese trabajo solos (**preprocesar** o *presolve*: ajustar la $M$ con las cotas que encuentran, agregar desigualdades válidas), pero un modelo bien escrito parte con ventaja.

## Por qué es difícil: NP-completitud (la teoría está en Teoría de la computación)

La mochila, la localización y la cobertura tienen pocas variables aquí, y se pueden resolver mirando todas las combinaciones. Con 5 candidatos son 32; con 20, un poco más de un millón (1.048.576); con 40, más de un billón (1.099.511.627.776). Cada candidato que se agrega duplica el trabajo de revisarlos todos. Es el mismo muro del agente viajero.

Esa dureza no es una impresión: es un teorema de la teoría de la computación. En 1972 Richard Karp mostró que una lista de 21 problemas de decisión son **NP-completos** (*NP-complete*), entre ellos la **programación entera 0-1** (¿hay una solución binaria que cumpla un sistema de desigualdades?), la **mochila** y la **cobertura de conjuntos**. NP-completo quiere decir que, si alguno de ellos tuviera un algoritmo en tiempo polinomial, todos los problemas de la clase NP (*nondeterministic polynomial time*, tiempo polinomial no determinista) lo tendrían, y se sabría que P = NP, la pregunta abierta más famosa de la computación. Qué es la clase NP, qué es una reducción y por qué estos problemas están en la cima se explica en [P y NP](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html) y en [NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html); la localización de instalaciones y las versiones de optimización son **NP-difíciles** (*NP-hard*). Aquí basta la consecuencia práctica: **no se conoce un algoritmo que resuelva todos los problemas enteros rápido**, y se cree que no existe.

Hay un contraste útil. La programación **lineal** sí se resuelve en tiempo polinomial: el elipsoide de Khachiyan (1979) y los puntos interiores de Karmarkar (1984) lo garantizan (capítulo 3), y el símplex, aunque en el peor caso es exponencial (el cubo de Klee-Minty), en la práctica es rápido. Agregar la exigencia de integralidad cruza una frontera: de un problema que crece como un polinomio en el tamaño del modelo a uno que crece, en el peor caso, como $2^n$.

Esto tiene tres matices. Primero, hay **familias fáciles**: el transporte y la asignación (capítulo [7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html)) y los flujos en redes (capítulo [8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html)) son enteros que se resuelven como lineales, porque su matriz de restricciones es **totalmente unimodular** (*totally unimodular*) y todos los vértices son enteros. Segundo, la mochila tiene un algoritmo de programación dinámica «pseudopolinomial» que es práctico si la capacidad es pequeña (capítulo [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html)). Tercero, que un problema sea NP-difícil habla del peor caso: HiGHS resolvió 125 candidatos en pocos segundos. El árbol que ramifica y acota, con cotas buenas y cortes, **explora poco** en problemas con estructura. La dureza aparece cuando el modelo es débil, el problema no tiene estructura que explotar o el tamaño es enorme; y para esos casos, el [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) da soluciones muy buenas sin garantía de ser óptimas.

Queda por ver cómo hace un solucionador para no revisar los $2^n$ casos. De eso trata el [capítulo 6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html).

> **En la práctica.** **Dónde vive la idea.** Casi todo solucionador comercial o libre de uso general resuelve programas lineales enteros mixtos: Gurobi (de Gurobi Optimization) y CPLEX (de IBM), comerciales, y SCIP (*Solving Constraint Integer Programs*), HiGHS y CBC (*COIN-OR Branch and Cut*; libres, y CBC es el que traía PuLP hasta la versión 3). Se les habla desde un **lenguaje de modelado** (*modeling language*): PuLP, Pyomo y OR-Tools (la caja de herramientas de optimización de Google) en Python, JuMP en Julia (el lenguaje de cálculo científico), o AMPL (*A Mathematical Programming Language*) y GAMS (*General Algebraic Modeling System*), que son propios. La localización de almacenes y centros de distribución, la selección de proyectos, la cobertura de rutas y el armado de turnos son modelos de esta sección en producción en cadenas de suministro, aerolíneas y servicios públicos. Los solucionadores traen además **restricciones indicadoras** (*indicator constraints*: «si $y = 1$ entonces…») que evitan escribir la $M$ a mano, y su registro muestra los nodos, la cota y la brecha que se vieron en la práctica.

## La idea clave

Una variable binaria convierte una decisión lógica en una restricción lineal. Con $y \in \{0, 1\}$ se escriben los costos fijos ($x \le M\,y$), las reglas de «si entonces» ($y_A \le y_B$), el «al menos uno» y el «a lo sumo $k$». Redondear la solución lineal **no sirve**: en la compra de camiones $(3{,}75; 2{,}25)$ se redondea a $(4, 2)$, que no cabe en el presupuesto, y el óptimo es $(5, 0)$ con 40 palés por viaje. La relajación lineal es una **cota** (41,25 contra 40), y entre dos formulaciones del mismo problema es mejor la de relajación más ajustada: con $M$ pequeña y restricciones desagregadas, la cota de los almacenes pasa de 463 a 2.612 sobre un óptimo de 2.704. El problema es NP-difícil: no hay promesa de resolver siempre rápido, pero con buenas formulaciones los solucionadores llegan lejos.

## Pruébate

### Pruébate

- **En la compra de camiones, ¿por qué el redondeo $(4, 2)$ de la solución lineal no es un plan válido?**
  Respuesta: Cuesta $9 \cdot 4 + 5 \cdot 2 = 46$ mil USD y el presupuesto es de 45 mil: viola la primera restricción.
- **Si el redondeo de una solución lineal sale factible, ¿se puede asegurar que es el óptimo entero?**
  Respuesta: No. $(3, 3)$ y $(4, 1)$ son factibles y valen 39 y 37; el óptimo entero, $(5, 0)$, vale 40. La relajación solo da una cota: 41,25.
- **Escribe en una desigualdad: «el almacén de Centro solo despacha si está abierto, y no más de 70 palés».**
  Respuesta: $\sum_d x_{\text{Centro},d} \le 70\,y_{\text{Centro}}$, con $y_{\text{Centro}} \in \{0, 1\}$.
- **¿Qué restricción dice «si se abre La Vega, entonces se abre San Rafael», y cuál dice «a lo sumo uno de los dos»?**
  Respuesta: $y_V \le y_R$ y $y_V + y_R \le 1$, respectivamente.
- **Un modelo usa $M = 10^6$ y otro $M = 70$ para la misma capacidad. ¿Cuál tiene la mejor relajación y por qué?**
  Respuesta: El de $M = 70$: con $M = 10^6$, $y$ puede valer $10^{-6}$ en la relajación y pagar un costo fijo casi nulo, y la cota queda muy lejos del óptimo; además una tolerancia de integralidad de $10^{-6}$ dejaría pasar un palé gratis.
- **La relajación lineal de la mochila de un camión vale 98 y el óptimo entero es 96. ¿Puede existir un plan de carga que valga 97?**
  Respuesta: No: ningún plan entero supera el óptimo entero, 96. El 98 es solo un techo; el teorema dice que el óptimo entero no puede pasarlo, no que lo alcance.
- **Con 30 almacenes candidatos, ¿cuántas combinaciones de abrir o cerrar hay? ¿Por qué eso no prueba que el problema sea difícil por sí solo?**
  Respuesta: $2^{30} = 1.073.741.824$. Contar combinaciones solo da una cota del trabajo de la fuerza bruta; que sea difícil lo establece la NP-completitud, y que se resuelva rápido lo logran las cotas y el árbol (capítulo 6).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el escalado (*scaling*) de un modelo y por qué los solucionadores avisan cuando los coeficientes van de $10^{-3}$ a $10^{6}$?
   Pista: busca «MIP numerical issues scaling coefficient range».
2. ¿Qué es una formulación extendida (*extended formulation*) y por qué agregar variables puede dar una relajación más fuerte que la envolvente de la formulación original?
   Pista: busca «extended formulation integer programming stronger relaxation».
3. ¿Qué es el tiempo pseudopolinomial y por qué la mochila lo tiene aunque sea NP-difícil?
   Pista: busca «pseudo-polynomial time knapsack dynamic programming».
4. Cuando un solucionador recibe una restricción indicadora, ¿la traduce internamente a una $M$ o ramifica sobre ella, y cómo decide?
   Pista: busca «indicator constraint reformulation big-M branching presolve».
5. Karp trabajó con problemas de decisión («¿hay una solución con costo a lo sumo $k$?»). ¿Cómo se convierte la mochila, que maximiza, en uno de decisión, y por qué eso no la hace más fácil?
   Pista: busca «decision version optimization problem NP-hard knapsack».

## Para saber más

### Para saber más

- [Wikipedia, «Integer programming»](https://en.wikipedia.org/wiki/Integer_programming) · definiciones, formulaciones y complejidad, en inglés
- [Wikipedia, «Facility location problem»](https://en.wikipedia.org/wiki/Facility_location_problem) · la localización de instalaciones con sus variantes, en inglés
- [Wikipedia, «Karp's 21 NP-complete problems»](https://en.wikipedia.org/wiki/Karp%27s_21_NP-complete_problems) · la lista de 1972, en inglés
- [Documentación de PuLP](https://coin-or.github.io/pulp/) · la biblioteca de modelado de las prácticas, en inglés
- [Documentación de HiGHS](https://ergo-code.github.io/HiGHS/) · el solucionador libre que usa PuLP 4, en inglés
- [Documentación de SciPy: la función milp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html) · programación lineal entera mixta desde SciPy, en inglés
