---
titulo: "Solucionadores en la práctica y el plan completo de la distribuidora"
curso: "Investigación de operaciones"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Solucionadores en la práctica y el plan completo de la distribuidora

*En 13 capítulos se modeló y se resolvió a mano cada decisión de la distribuidora: qué armar, qué almacenes abrir, por qué ruta, cuántas cuadrillas, cuánto pedir. En la práctica nadie programa un símplex ni un árbol de ramificación: se escribe el modelo en un lenguaje de modelado y se le entrega a un solucionador. Este capítulo muestra esa herramienta por dentro: cómo se lee su registro (cotas, brecha, nodos y tiempo), cuándo conviene la programación con restricciones, qué hacer cuando un modelo no escala y cómo comunicar la respuesta. Termina con un solo modelo que junta almacenes, transporte, turnos del muelle e inventario: 3.579 USD por día con Puerto abierto, 100 menos que la red actual y 70 más que el óptimo libre del capítulo 5.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html.

El material de Computación está en proceso de curado: puede tener errores.

## Lenguajes de modelado: PuLP, Pyomo, JuMP y OR-Tools

> **Imagínalo así.** Un arquitecto dibuja los planos y una constructora los levanta. El arquitecto no pone ladrillos, y la constructora no decide cuántas habitaciones lleva la casa. Un **lenguaje de modelado** (*modeling language*) son los planos: se escriben variables, objetivo y restricciones con nombres y sumas legibles. El **solucionador** (*solver*) es la constructora: recibe el modelo y devuelve la mejor respuesta. Separar las dos tareas permite cambiar de constructora sin redibujar la casa.

El modelo viaja en un archivo de texto en formato **LP** (*linear programming*, programación lineal) o **MPS** (*Mathematical Programming System*), y para horarios existe además el solucionador **CP-SAT** (*constraint programming with SAT*, programación con restricciones y satisfacibilidad booleana, *Boolean satisfiability*). Todo eso se explica en las secciones que siguen.

Un solucionador no entiende «qué almacenes abrir». Entiende una lista de variables, una función objetivo y una matriz de restricciones. Escribir esa matriz a mano, con 53 variables y 27 restricciones como las del plan completo de este capítulo, ya es una invitación a errores; con las 420 variables del reparto de las 20 tiendas, es imposible. El lenguaje de modelado traduce una descripción cercana al papel a esa matriz.

*Diagrama: **El ciclo de trabajo con un solucionador.** Siete pasos: la decisión de negocio, el modelo (variables, objetivo y restricciones), su escritura en un lenguaje de modelado como PuLP, el archivo LP o MPS, el solucionador (HiGHS, *High-performance Software for linear optimization*, o CP-SAT), el registro y la solución, y la comunicación con escenarios. Una flecha de regreso marca la regla de oro: si la respuesta no cuadra con la realidad, se corrige el modelo, no el solucionador.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-diagrama-1))

Los más usados en el mundo de Python y más allá:

- **PuLP** (en Python): el más sencillo. Sirve para programas lineales y enteros; es el de las prácticas de los capítulos 5 y siguientes. La versión 4 crea las variables con `add_variable` y usa HiGHS por omisión.
- **Pyomo** (*Python Optimization Modeling Objects*, en Python): más completo, con modelos no lineales y estructuras por bloques. Más verboso.
- **JuMP** (*Julia for Mathematical Programming*, en el lenguaje Julia): modelado muy rápido y legible, con una notación casi igual a la matemática.
- **OR-Tools** (*Operations Research Tools*, de Google; Python, C++, Java y .NET): además de modelar programas lineales, trae sus propios solucionadores de ruteo y de **programación con restricciones**, de los que se habla en la sección 4.

El mismo problema, escrito en PuLP 4. Es el plan de armado de los capítulos 1 a 4 (ganancia 40 y 30 por unidad, horas de armado, horas del muelle y un tope de demanda):

```
import pulp

p = pulp.LpProblem("armado", pulp.LpMaximize)
x1 = p.add_variable("x1", lowBound=0)
x2 = p.add_variable("x2", lowBound=0)
p += 40 * x1 + 30 * x2                 # ganancia
p += 2 * x1 + x2 <= 100, "armado"      # horas de armado
p += x1 + x2 <= 80, "muelle"           # horas del muelle
p += x1 <= 40, "demanda"               # tope de demanda
p.solve(pulp.HiGHS(msg=False))
print(x1.value(), x2.value(), pulp.value(p.objective))   # 20.0 60.0 2600.0
```

Cada lenguaje de modelado puede escribir el modelo en un archivo que cualquier solucionador sabe leer. Los dos formatos más conocidos son el **LP** (legible por una persona, con `Maximize`, `Subject To` y `Bounds`) y el **MPS** (*Mathematical Programming System*, de IBM en los años 60, columnar y compacto; es el que usan las competencias y los intercambios entre programas). En la sección siguiente se escriben y se leen.

## Solucionadores: HiGHS, CBC y SCIP libres; Gurobi y CPLEX como ejemplos comerciales

Los lenguajes de modelado no resuelven nada: llaman a un solucionador. Estos son los del mercado, siempre como ejemplos: **HiGHS**, **CBC** (*COIN-OR Branch and Cut*) y **SCIP** (*Solving Constraint Integer Programs*), libres, y **Gurobi** y **CPLEX** (de IBM; el nombre viene de «simplex» escrito en C), comerciales.

*Diagrama: **Lenguajes, formatos y solucionadores.** Arriba, los lenguajes de modelado: PuLP y Pyomo (Python), JuMP (Julia) y OR-Tools (Python, C++, Java y .NET). En el medio, los formatos de archivo LP y MPS que los conectan. Abajo, los solucionadores: libres (HiGHS, CBC y SCIP), comerciales (Gurobi y CPLEX) y el solucionador de restricciones CP-SAT de OR-Tools.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-diagrama-2))

- **HiGHS** (de la Universidad de Edimburgo): libre, con licencia MIT. Resuelve programas lineales, enteros y cuadráticos. Es el que PuLP 4 usa por omisión y el de las prácticas de este curso.
- **CBC**: libre; fue el solucionador por omisión de PuLP hasta la versión 3.
- **SCIP**: libre, flexible y muy usado en investigación.
- **Gurobi** y **CPLEX**: comerciales, con licencias de pago (gratis para estudiantes y universidades). Suelen ser mucho más rápidos que los libres en modelos grandes y difíciles, sobre todo en enteros: la competencia entre ellos mueve el estado del arte.

Cuál usar es cuestión de tamaño y de presupuesto. Con unos cientos o miles de variables y una estructura sencilla, como el plan de la distribuidora, un libre basta. Con cientos de miles de variables enteras y pocos minutos para decidir, un comercial puede ser la diferencia entre una respuesta y ninguna. Como todos aceptan los mismos archivos, el modelo no cambia: se cambia el solucionador.

Para resolver un programa lineal chico no hace falta instalar nada: HiGHS está compilado a **WebAssembly** (*WebAssembly*, formato binario que los navegadores ejecutan a velocidad casi nativa) y corre dentro de la página.

> **Laboratorio interactivo: Un editor de modelos en la página: escribe el modelo en formato LP, resuélvelo con HiGHS en WebAssembly y mira la solución**
>
> Parte del plan de armado (ganancia 2.600 con 20 y 60 unidades) y pulsa «Resolver»: la primera vez descarga HiGHS. Mira los precios sombra: 10 y 20 en las restricciones que se agotan y 0 en la que sobra. Cambia el ejemplo a la compra de camiones o a la mochila y mira cómo las variables enteras se resuelven con ramificación y acotamiento. Prueba el modelo infactible y el no acotado, y activa el «respaldo» para ver el mismo resultado con un símplex propio de la página.
>
> El modelo se escribe en el formato LP (el de CPLEX, que lee HiGHS): `Maximize` o `Minimize`, `Subject To`, `Bounds`, `General` para enteras y `Binary` para 0 o 1, y `End`. Al pulsar **Resolver** la página intenta cargar HiGHS compilado a WebAssembly (la versión 1.16.0 del paquete `highs`, desde jsDelivr): resuelve en tu navegador, sin enviar nada a ningún servidor. Si no hay red o el navegador no puede, usa un respaldo propio (símplex más ramificación y acotamiento, solo para modelos chicos) y lo dice en la lectura. Los precios sombra (la columna «dual») salen solo en modelos sin variables enteras.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-lab-1

## Leer el registro del solucionador: cotas, brecha, nodos y tiempo

Un solucionador entero escribe un **registro** (*log*) mientras trabaja. Parece ruido, pero es la fuente más importante para saber cómo va y cuánto falta. Casi todos los registros tienen la misma forma, y la mejor manera de verla es con un problema difícil de verdad: el agente viajero de las 20 tiendas del capítulo 13, escrito con la formulación de Miller, Tucker y Zemlin (*Miller-Tucker-Zemlin formulation*, MTZ), que usa 420 variables binarias, una por tramo posible entre dos puntos. HiGHS lo recibe así (`MIP` es *mixed-integer programming*, programación entera mixta):

```
MIP ruta has 422 rows; 440 cols; 1980 nonzeros; 420 integer variables (420 binary)
```

Y mientras explora el árbol imprime una tabla. Estas son algunas filas de la corrida real (HiGHS 1.16, cuatro hilos):

```
        Nodes      |    B&B Tree     |            Objective Bounds              |
Src  Proc. InQueue |  Leaves   Expl. | BestBound       BestSol              Gap |  ...  Time
 L       0       0         0   0.00%   34.2283         46.4753           26.35%   ...  1.7s
 L    1619      74       743  10.40%   37.82130583     40.7607            7.21%   ...  6.8s
 L   14123     316      6472  49.89%   38.80013333     40.7119            4.70%   ...  18.2s
Solving report
  Status            Optimal
  Primal bound      40.7119
  Dual bound        40.70787
  Gap               0.0099% (tolerance: 0.01%)
  Nodes             22730
  LP iterations     251561
  Timing            30.73
```

Cuatro columnas cuentan la historia:

- **BestSol** (*primal bound*, la **mejor solución**): el costo de la mejor ruta entera encontrada hasta ahora, la **incumbente** (*incumbent*). Solo baja. Aparece por primera vez en 46,48 km, a los 1,7 s.
- **BestBound** (*dual bound*, la **cota**): el mejor valor que el solucionador puede **demostrar** que no se puede superar; en un problema de minimizar, ninguna ruta es mejor que este número. Solo sube. Arranca en 22,88 km (la relajación lineal del modelo MTZ, muy floja) y ya vale 34,23 km en la primera fila del registro, a los 1,7 s, después de agregar **cortes** (*cuts*: desigualdades que recortan la relajación sin quitar ninguna solución entera, [capítulo 6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html)).
- **Gap** (la **brecha**): la distancia entre las dos, en porcentaje, $\text{brecha} = (\text{BestSol} - \text{BestBound})/\text{BestSol}$. Es la garantía: la mejor ruta que se tiene está a lo sumo a esa brecha del óptimo.
- **Nodos** y **tiempo**: cuántos subproblemas del árbol de ramificación y acotamiento del [capítulo 6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html) se exploraron y cuánto se tardó. Al final: 22.730 nodos y 251.561 iteraciones del símplex en unos 31 s.

*Diagrama: **El registro de HiGHS como una gráfica.** La mejor solución baja de 46,48 km (1,7 s) a 40,76 km (6,8 s) y a 40,71 km (18,2 s); la cota inferior sube de 22,88 km a 40,71 km; la brecha cae de 26 % a 0,01 % a los 30,7 s. La ruta óptima aparece mucho antes de que el solucionador pueda **probar** que es óptima.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-diagrama-3))

Eso último es lo que más sorprende al leer registros. La ruta de 40,71 km, la misma que el 2-opt del [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) halló en milisegundos, aparece a los 18 s; los 12 s siguientes se gastan en subir la cota hasta tocarla y **demostrar** que no hay otra mejor. El solucionador se detiene cuando la brecha baja de la tolerancia (`mip_rel_gap`, por omisión 0,01 %), o cuando se acaba el tiempo (`time_limit`).

Ese par de controles es una decisión de negocio y no un detalle técnico. Si se acepta una brecha del 5 %, el solucionador se habría detenido a los 18 s; con el 10 %, a los 7 s con una ruta que ya estaba a 0,12 % del óptimo, pero sin poder asegurarlo. Si hay un límite de tiempo antes de que aparezca una solución, el solucionador devuelve el error y no una ruta: por eso conviene darle una buena solución de partida (el 2-opt, por ejemplo).

> **Laboratorio interactivo: Cambia el límite de tiempo y la brecha permitida y mira la calidad de la solución que devuelve el solucionador**
>
> Reproduce el registro real de la corrida del agente viajero. Parte con 60 s y brecha de 0,01 %: llega al óptimo de 40,71 km en 30,7 s. Baja el tiempo a 1 s y mira que no hay ninguna ruta; a 10 s la ruta es 0,12 % más larga que la óptima pero la brecha dice 7,21 %. Sube la brecha permitida al 5 % y mira cuánto tiempo se ahorra.
>
> Es el registro real de una corrida de HiGHS 1.16 (cuatro hilos) sobre el modelo del agente viajero de las 20 tiendas con la formulación MTZ: 420 variables binarias y 422 restricciones. Cada fila es una línea de la tabla que HiGHS imprime mientras trabaja. Los instantes de parada se aproximan con esas líneas: el solucionador se detiene en la primera fila en que la brecha baja de lo permitido o el tiempo llega al límite. En otra máquina los tiempos cambian, pero la forma de las curvas es la misma. El óptimo (40,71 km) lo encuentra el 2-opt del capítulo 13 en milisegundos; el solucionador tarda 30 segundos en *demostrarlo*.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-lab-2

## Programación con restricciones y CP-SAT para turnos y horarios

La programación lineal entera es muy buena cuando el costo y las restricciones son sumas. Pero hay problemas donde lo difícil no es el costo sino la **factibilidad**: armar el horario de la semana de siete cuadrillas, con turnos que cubran cada hora, dos días libres seguidos, un máximo de cinco días y reglas de descanso. Para eso existe la **programación con restricciones** (*constraint programming*, CP): se declaran variables que toman valores de un conjunto pequeño (aquí, «¿esta cuadrilla trabaja el martes en el turno de la mañana, sí o no?») y reglas lógicas entre ellas, y el solucionador busca asignaciones que las cumplan todas.

El solucionador de OR-Tools se llama **CP-SAT**. Combina las dos ideas: propaga las restricciones como la programación con restricciones y aprende de sus fracasos como un solucionador de **satisfacibilidad booleana** (SAT; el problema SAT se trata en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html)). Es muy bueno en horarios, turnos, asignaciones y rutas con muchas reglas lógicas, donde un lineal entero con $M$ grandes se vuelve un lío.

El muelle de carga abre de 6:00 a 18:00. El capítulo 10, [«Teoría de colas: esperas, servidores y turnos»](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html), calculó cuántas cuadrillas hacen falta cada hora (1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2, 1: 27 cuadrilla-horas por día). Hay tres turnos: mañana (6 a 12), central (9 a 17) y tarde (12 a 18), y cada cuadrilla cuesta 25 USD por hora. El capítulo 5, [«Programación entera: modelar con variables binarias»](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html), resolvió un día; aquí se resuelve la **semana**, con 7 cuadrillas.

*Diagrama: **El horario semanal del muelle.** A la izquierda, una tabla de siete cuadrillas por siete días con los turnos de mañana (M), central (C) y tarde (T) y dos días libres seguidos por cuadrilla. A la derecha, la cobertura de un día frente a las cuadrillas necesarias hora por hora: el horario cumple, con 32 cuadrilla-horas por día frente a las 27 del ideal.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-diagrama-4))

Por qué 32 y no 27: los turnos son de 6, 8 y 6 horas, así que una cuadrilla no puede entrar «solo a la hora pico». El modelo elige los turnos y paga por horas completas. El óptimo que encuentra CP-SAT cuesta **224 cuadrilla-horas por semana, 5.600 USD**: 32 por día, 800 USD por día, frente a los 675 que costarían 27 cuadrilla-horas, que ningún turno de 6 horas o más permite alcanzar.

### Práctica (en la terminal): Arma con CP-SAT los turnos de una semana del muelle de carga

Vas a escribir el modelo de turnos con OR-Tools, correrlo con y sin una regla de descanso y mirar cuántas soluciones factibles encuentra antes de probar la óptima. Necesitas la carpeta `operaciones` de los capítulos anteriores; si no la tienes, los comandos la crean. El programa solo calcula e imprime.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install ortools pulp highspy

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install ortools pulp highspy
```

Guarda el programa como `turnos_muelle.py`. Cada variable `x[k, d, t]` vale 1 si la cuadrilla $k$ trabaja el día $d$ en el turno $t$; la función `Registro` imprime cada solución factible que encuentra CP-SAT.

```
"""Turnos de una semana del muelle de carga con CP-SAT (OR-Tools).

Uso: python turnos_muelle.py            (sin regla de descanso)
     python turnos_muelle.py --descanso (con la regla: tras un turno de tarde no hay turno de mañana)
"""
import sys

from ortools.sat.python import cp_model

CON_DESCANSO = "--descanso" in sys.argv

# Cuadrillas necesarias por hora de 6:00 a 18:00 (las del modelo de colas del capítulo 10)
NECESARIAS = [1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2, 1]
TURNOS = {"M": (6, 12), "C": (9, 17), "T": (12, 18)}  # mañana, central, tarde: (entra, sale)
DIAS = ["lun", "mar", "mié", "jue", "vie", "sáb", "dom"]
K = int(sys.argv[sys.argv.index("--k") + 1]) if "--k" in sys.argv else 7   # cuadrillas disponibles
MAX_DIAS = 5       # una cuadrilla trabaja a lo sumo 5 días por semana
USD_HORA = 25

def usd(v):
    return f"{v:,.0f}".replace(",", ".")

# Días que cada cuadrilla pide libres (cuadrilla, día): se cumplen si se puede; cada uno incumplido cuesta 1 punto
PEDIDOS = [(0, 4), (0, 5), (1, 0), (1, 1), (2, 2), (3, 5), (3, 6), (4, 0), (5, 3), (5, 4), (6, 1), (6, 2), (2, 6), (4, 6)]

m = cp_model.CpModel()
x = {(k, d, t): m.new_bool_var(f"x_{k}_{d}_{t}") for k in range(K) for d in range(7) for t in TURNOS}

for k in range(K):
    for d in range(7):
        m.add_at_most_one(x[k, d, t] for t in TURNOS)          # un turno por día
    m.add(sum(x[k, d, t] for d in range(7) for t in TURNOS) <= MAX_DIAS)
    # los dos días libres van seguidos (la semana es circular: del domingo al lunes cuenta)
    libre = [m.new_bool_var(f"libre_{k}_{d}") for d in range(7)]
    for d in range(7):
        m.add(sum(x[k, d, t] for t in TURNOS) == 0).only_enforce_if(libre[d])
        m.add(sum(x[k, d, t] for t in TURNOS) == 1).only_enforce_if(libre[d].negated())
    seguidos = [m.new_bool_var(f"seg_{k}_{d}") for d in range(7)]
    for d in range(7):
        m.add_bool_and([libre[d], libre[(d + 1) % 7]]).only_enforce_if(seguidos[d])
    m.add_bool_or(seguidos)
    if CON_DESCANSO:
        for d in range(6):
            m.add(x[k, d, "T"] + x[k, d + 1, "M"] <= 1)         # de tarde no se pasa a mañana

for d in range(7):
    for h in range(12):
        hora = h + 6
        m.add(sum(x[k, d, t] for k in range(K) for t, (a, b) in TURNOS.items() if a <= hora < b) >= NECESARIAS[h])

# Costo: horas pagadas por 25 USD; de desempate, repartir las tardes y atender los pedidos de días libres
horas = sum(x[k, d, t] * (b - a) for k in range(K) for d in range(7) for t, (a, b) in TURNOS.items())
dias_k = [sum(x[k, d, t] for d in range(7) for t in TURNOS) for k in range(K)]
pedidos_fallidos = sum(x[k, d, t] for k, d in PEDIDOS if k < K for t in TURNOS)
tardes_k = [sum(x[k, d, "T"] for d in range(7)) for k in range(K)]
mayor = m.new_int_var(0, 7, "mayor")
for k in range(K):
    m.add(tardes_k[k] <= mayor)
m.minimize(USD_HORA * 100 * horas + 10 * mayor + pedidos_fallidos)  # primero el costo, luego repartir las tardes, luego los pedidos

class Registro(cp_model.CpSolverSolutionCallback):
    def __init__(self):
        super().__init__()
        self.n = 0

    def on_solution_callback(self):
        self.n += 1
        print(f"  solución factible n.º {self.n} a los {self.wall_time:.2f} s: "
              f"{usd(self.value(horas) * USD_HORA)} USD, tardes de la más cargada {self.value(mayor)}, "
              f"pedidos incumplidos {self.value(pedidos_fallidos)}")

s = cp_model.CpSolver()
s.parameters.max_time_in_seconds = 60
s.parameters.num_workers = 1
s.parameters.random_seed = 1
reg = Registro()
estado = s.solve(m, reg)
print(s.status_name(estado), f"en {s.wall_time:.2f} s,", reg.n, "soluciones factibles encontradas")
if estado in (cp_model.OPTIMAL, cp_model.FEASIBLE):
    h = sum(s.value(x[k, d, t]) * (b - a) for k in range(K) for d in range(7) for t, (a, b) in TURNOS.items())
    print(f"{h} cuadrilla-horas por semana = {usd(h * USD_HORA)} USD; ninguna cuadrilla pasa de {s.value(mayor)} tardes; pedidos sin cumplir: {s.value(pedidos_fallidos)}")
    for k in range(K):
        fila = []
        for d in range(7):
            t = next((t for t in TURNOS if s.value(x[k, d, t])), "-")
            fila.append(t)
        print(f"  Cuadrilla {k + 1}:", " ".join(f"{DIAS[d]}={f}" for d, f in enumerate(fila)))
```

```
# Windows (PowerShell)
python turnos_muelle.py
python turnos_muelle.py --descanso
python turnos_muelle.py --k 6
python turnos_muelle.py --k 8

# macOS y Linux
python3 turnos_muelle.py
python3 turnos_muelle.py --descanso
python3 turnos_muelle.py --k 6
python3 turnos_muelle.py --k 8
```

1. Corre sin argumentos y cuenta las líneas «solución factible n.º».
2. Corre con `--descanso`, que agrega la regla «tras un turno de tarde no hay turno de mañana al día siguiente», y compara el tiempo.
3. Corre con `--k 6` (6 cuadrillas) y mira qué responde el solucionador. Después con `--k 8`.

**Qué observar:** sin la regla, CP-SAT encuentra **3 soluciones factibles** (con 5, 3 y 1 pedidos de día libre incumplidos) antes de probar que la tercera es la óptima, en una fracción de segundo; todas cuestan lo mismo, 5.600 USD, y lo que mejora es el desempate (los pedidos de días libres). Con `--descanso` encuentra también 3 soluciones y el mismo costo, pero suele tardar más, aunque en la primera ejecución puede ser al revés: la regla recorta el espacio de búsqueda, pero lo hace más difícil de explorar. Con 6 cuadrillas responde `INFEASIBLE` en una décima de segundo: no hay horario posible. Con 8 cuadrillas todas las peticiones de días libres se cumplen. Los tiempos cambian de un computador a otro y de una corrida a otra, pero el orden se mantiene.

Un detalle de método: CP-SAT trabaja con enteros. Por eso el programa multiplica el costo por 100 y suma los desempates como términos pequeños del mismo objetivo; es la forma de decir «primero el costo, después repartir las tardes, después los pedidos» sin tres corridas.

## Modelos que no escalan: reformular, descomponer y la generación de columnas

A veces el modelo es correcto y el solucionador no termina. Hay tres cosas por probar antes de comprar una licencia.

**Reformular.** Dos modelos del mismo problema pueden tener tamaños de árbol muy distintos. El capítulo 5 mostró cómo agregar $x_{ad} \le D_d\,y_a$ en la localización de almacenes cierra la brecha de la relajación; la regla es la misma: **una formulación más fuerte** (*tighter formulation*) vale más que un computador más rápido. El agente viajero con MTZ de la sección 3, por ejemplo, tiene una relajación muy débil (la cota arranca en 22,88 y solo llega a 34,23 tras los cortes, contra el óptimo de 40,71) y por eso necesita 22.730 nodos; las formulaciones con cortes de subciclos son mucho más fuertes.

**Descomponer.** Muchos problemas grandes son varios problemas pequeños pegados por unas pocas restricciones. Si se separan, se resuelven por pedazos y se coordinan. Eso hace la **generación de columnas** (*column generation*) con el reparto de las 20 tiendas en camiones de 8 palés (4 tiendas por ruta): en vez de decidir tienda por tienda, se decide **qué rutas completas** usar. Hay 6.195 rutas posibles (conjuntos de hasta 4 tiendas), demasiadas para escribirlas todas en un modelo grande, pero no hace falta:

1. El **maestro restringido** (*restricted master problem*) arranca con unas pocas rutas (aquí 20, una por tienda) y elige cuáles usar para cubrir cada tienda una vez al menor costo.
2. De ese modelo salen los **precios duales** del capítulo 4, uno por tienda: cuánto vale cubrirla.
3. El **subproblema de precios** (*pricing problem*) busca la ruta cuyo costo, menos lo que valen sus tiendas, sea más negativo: el **costo reducido** (*reduced cost*), igual que en el símplex del capítulo 3. Si es negativo, esa ruta mejoraría el maestro: se agrega como columna y se repite. Cuando ya no hay ninguna negativa, el maestro lineal es óptimo.

*Diagrama: **Generación de columnas.** Un maestro restringido con pocas rutas calcula precios duales por tienda; un subproblema de precios busca la ruta de menor costo reducido; si es negativo se agrega al maestro y se repite. Con 20 rutas iniciales se llega a 89 columnas (69 generadas) de las 6.195 posibles, con una cota de 78,04 km; el óptimo entero es 79,56 km. Resolver como entero solo con las columnas generadas daría 88,49 km.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-diagrama-5))

En 70 iteraciones, el método llegó a una cota de **78,04 km** usando 89 de las 6.195 rutas. La cota lineal no es la solución entera, pero se acerca a ella: el óptimo entero con todas las rutas es 79,56 km, la misma que dio el algoritmo genético y OR-Tools en el capítulo 13. Fíjate también en esto: si se resuelve como entero **solo con las columnas generadas**, el resultado es 88,49 km, 11 % peor. Las columnas que sirvieron para la cota lineal no son las del plan entero. Para tener garantía se necesita **ramificar y generar columnas a la vez** (*branch and price*, ramificación y precio). El *branch and price* se usa en rutas, en horarios de tripulaciones y en otros problemas con muchísimas rutas o patrones posibles; los sistemas de reparto del día a día suelen usar heurísticas y búsqueda local, como las del capítulo 13. Para el ruteo exacto existe también el *branch and cut*, y los mejores métodos combinan cortes y precios. Todo eso se sale del curso.

**Aceptar menos.** Cuando nada de eso alcanza, se vuelve al capítulo 13: una heurística da una buena solución y el solucionador, con un límite de tiempo, la mejora o la acota.

## Comunicar la solución: escenarios, sensibilidad y lo que el modelo no sabe

Un modelo no se entrega con un número; se entrega con un plan, sus supuestos y lo que pasa si cambian. Tres ideas para hacerlo.

**La respuesta con su contexto.** «Abrir Puerto, La Vega y San Rafael» no es una recomendación hasta que se compara con lo que hay: la red actual (Puerto, La Vega y Bellavista) cuesta 3.679 USD por día; el plan, con Puerto abierto por decisión del negocio (se explica en la sección 7), 3.579. El ahorro de 100 USD por día (unos 24.000 al año con 240 días hábiles) es la cifra que entiende un gerente.

**Escenarios** (*scenarios*): se vuelve a correr el modelo con los datos cambiados. Con el plan de la distribuidora (sección 7):

| Escenario | Costo del plan (USD/día) |
|---|---|
| Demanda $\times 0{,}9$ | 3.493,6 |
| Plan base | 3.579 |
| Demanda $\times 1{,}1$ | 4.150,2 |
| Demanda $\times 1{,}2$ | 4.300,2 |
| Demanda $\times 1{,}3$ | 4.607,6 |
| Demanda $\times 1{,}5$ | 5.094 |
| Se cierra La Vega | 4.007 |
| Se cierra San Rafael | 3.679 |
| Transporte a 1 USD por palé-km | 3.242 |
| Transporte a 3 USD por palé-km | 3.916 |

El costo **no crece parejo** con la demanda: de 0,9 a 1,0 sube 85, de 1,0 a 1,1 sube 571. Es el salto de abrir otro almacén cuando se acaba la capacidad.

**La sensibilidad en lugar del precio sombra.** En un programa lineal, el precio sombra del capítulo 4 dice cuánto cuesta un palé más de capacidad. Un modelo entero no tiene precios sombra de verdad, porque no es una función suave de los datos. En el plan de la distribuidora, un palé más de demanda en un barrio no cuesta 2 USD por kilómetro: cuesta entre **428 y 446 USD**, porque lleva el plan a un punto donde hace falta abrir otro almacén. Quien lea «cada palé cuesta 428» y lo multiplique por el volumen se equivoca. Hay que volver a resolver.

**Lo que el modelo no sabe.** Cada plan es tan bueno como sus supuestos. El del plan completo supone que las avenidas son las del mapa, que el costo del transporte es 2 USD por palé y kilómetro, que Puerto debe estar abierto (el muelle y el armado de las cajas están allí) y que los 240 días hábiles al año son los de siempre. Sin forzar Puerto, el modelo prefiere La Vega, Centro y San Rafael por 3.509 USD por día: forzarlo cuesta 70 USD diarios, y el ahorro frente a la red actual sería de 170 y no de 100. Esa cifra es información: la **decisión de mantener Puerto abierto tiene un precio**, y la tiene el negocio, no el modelo. Una regla práctica: junto con la respuesta, entregar **los tres supuestos que más la mueven** y el escenario en que dejaría de ser la mejor.

## Proyecto: el plan de la distribuidora, con almacenes, rutas, turnos e inventario

El curso termina con un solo modelo que junta cuatro decisiones que se resolvieron por separado, cada una en su capítulo:

- **Almacenes** (capítulo 5, [«Programación entera: modelar con variables binarias»](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html)): qué almacenes abrir entre Puerto, La Vega, Bellavista, Centro y San Rafael, con su costo fijo y su capacidad y con una regla que el capítulo 5 no tenía: Puerto siempre se abre (se explica más abajo).
- **Transporte** (capítulo 7, [«Problemas en redes: transporte, transbordo y asignación»](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html)): cuántos palés lleva cada almacén a cada barrio, a 2 USD por palé y kilómetro.
- **Turnos del muelle** (capítulo 10, [«Teoría de colas: esperas, servidores y turnos»](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html)): cuántas cuadrillas entran en cada turno para cubrir las necesidades de cada hora.
- **Inventario** (capítulo 11, [«Modelos de inventario»](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html)): el tamaño de pedido de la Caja Hogar, entre 100, 150, 200, 300 y 400 unidades (1.200 USD por año con 200, que dividido entre los 240 días hábiles da 5 USD por día).

Las cuatro decisiones comparten una sola función objetivo, el **costo por día**, así que se suman y un solo solucionador las decide a la vez. No hay restricciones que las unan (el modelo no hace que los turnos dependan de los almacenes), y así se vuelve más fácil de leer, aunque sea menos realista. Un modelo más fino ligaría el volumen de cada almacén con las necesidades de cuadrillas. Es una buena extensión.

**Una regla que el capítulo 5 no tenía.** Aquí Puerto es obligatorio (en el código de la práctica, `abre["P"] == 1`): allí están el muelle del capítulo 10, el armado y la Caja Hogar, y el negocio no lo cerraría. Sin esa regla, el óptimo libre del capítulo 5 abre La Vega, Centro y San Rafael por 2.704 USD por día; con Puerto obligatorio, lo mejor es Puerto, La Vega y San Rafael, 2.774. La conciliación completa es: 2.704 (óptimo libre) → 2.774 (con Puerto obligatorio) → más 800 de turnos y 5 de inventario → **3.579**. La red actual hace lo mismo: 2.874 + 805 = 3.679. Con la regla el ahorro es de 100 USD por día; sin ella habría sido de 170 (3.679 − 3.509), y la regla cuesta 70.

Tres cifras se parecen a otras del curso, y conviene aclarar por qué. El transporte de 674 coincide con el del capítulo [7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html) por simetría: San Rafael y Bellavista despachan sus 40 palés al mismo costo (152 USD cada uno), aunque los flujos son otros. Los 800 USD de turnos (32 cuadrilla-horas, con turnos de 6, 8 y 6 horas, como en la sección 4) no son los 675 del capítulo [10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) (27 cuadrilla-horas, cuadrillas que entran y salen hora por hora) ni las 36 cuadrilla-horas del capítulo [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) (turnos de 6 horas que arrancan a cualquier hora): cada uno parte de otra regla de turnos. Y el inventario, 5 USD por día, sale de la tabla del capítulo [11](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) y no interactúa con el resto.

*Diagrama: **El plan completo.** Cuatro piezas en un solo modelo: abrir Puerto, La Vega y San Rafael cuesta 2.100 USD por día de costo fijo; el transporte, 674; los turnos del muelle, 800; el inventario de la Caja Hogar, 5. Total: 3.579 USD por día con Puerto obligatorio. La red actual (Puerto, La Vega y Bellavista) cuesta 3.679, así que el plan ahorra 100 USD por día; sin obligar a Puerto serían 3.509 y el ahorro, 170. El reparto de las 20 tiendas desde Puerto mide 40,71 km (capítulo 13).* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html#14-diagrama-6))

El modelo tiene 53 variables y 27 restricciones, y HiGHS lo resuelve en un solo nodo del árbol: los 3.579 USD por día se desglosan en 2.100 de costo fijo, 674 de transporte, 800 de turnos (2 cuadrillas de mañana, 1 central y 2 de tarde) y 5 de inventario (pedir 200 unidades por vez, la opción de 1.200 USD por año de los 240 días). El reparto de las 20 tiendas, con 40,71 km, se calcula aparte con las heurísticas del [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) o con el modelo MTZ de la sección 3.

### Práctica (en la terminal): Escribe el plan de la distribuidora con PuLP, expórtalo a MPS y resuélvelo con HiGHS mostrando el registro

Vas a escribir el modelo del plan con PuLP 4, guardarlo en un archivo MPS, leerlo con HiGHS y ver su registro línea por línea. Hay una advertencia sobre las herramientas: **`pip install highspy` instala la biblioteca de Python de HiGHS, pero no el programa `highs` para la terminal**; ese ejecutable viene con el código del proyecto o con conda, y no es necesario aquí. Lo que se usa es `highspy`, que lee el mismo archivo MPS y escribe el mismo registro. Necesitas la carpeta `operaciones` y su entorno virtual de la práctica anterior.

Guarda el programa como `plan_distribuidora.py`. Con `--ruta` en lugar del plan se exporta el agente viajero de las 20 tiendas, que tiene el registro largo de la sección 3.

```
"""El plan de la distribuidora en un solo modelo (PuLP 4), exportado a MPS y resuelto con HiGHS (highspy).

Uso: python plan_distribuidora.py          modelo del plan (almacenes, transporte, muelle e inventario)
     python plan_distribuidora.py --ruta   modelo del reparto de las 20 tiendas (agente viajero, formulación MTZ)
"""
import math
import sys

import highspy
import pulp

# --- Datos de la distribuidora (capítulos 5, 7, 10 y 11) -------------------------------------------------------
KM = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6, ("M", "V"): 3,
      ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2, ("E", "B"): 6, ("M", "R"): 7}
BARRIOS = ["C", "P", "M", "V", "D", "R", "E", "B"]
DEMANDA = {"C": 30, "P": 14, "M": 21, "V": 14, "D": 21, "R": 14, "E": 18, "B": 18}   # palés por día
ALMACEN = {"P": (900, 60), "V": (700, 50), "B": (600, 40), "C": (1000, 70), "R": (500, 40)}  # USD/día fijo, palés/día
USD_PALE_KM = 2

def distancias():
    """Ruta más corta entre barrios por las avenidas (Floyd-Warshall, 8 barrios)."""
    d = {(a, b): (0 if a == b else math.inf) for a in BARRIOS for b in BARRIOS}
    for (a, b), km in KM.items():
        d[a, b] = d[b, a] = km
    for k in BARRIOS:
        for i in BARRIOS:
            for j in BARRIOS:
                d[i, j] = min(d[i, j], d[i, k] + d[k, j])
    return d

def modelo_plan():
    dist = distancias()
    p = pulp.LpProblem("plan_distribuidora", pulp.LpMinimize)

    # 1) Almacenes y transporte: qué almacenes abrir y cuántos palés lleva cada uno a cada barrio
    abre = {a: p.add_variable(f"abre_{a}", cat="Binary") for a in ALMACEN}
    lleva = {(a, b): p.add_variable(f"lleva_{a}_{b}", lowBound=0) for a in ALMACEN for b in BARRIOS}
    for b in BARRIOS:
        p += pulp.lpSum(lleva[a, b] for a in ALMACEN) == DEMANDA[b], f"demanda_{b}"
    for a, (_, cap) in ALMACEN.items():
        p += pulp.lpSum(lleva[a, b] for b in BARRIOS) <= cap * abre[a], f"capacidad_{a}"
    p += abre["P"] == 1, "puerto_abierto"          # el muelle y el armado de las cajas están en Puerto

    # 2) Turnos del muelle: cuántas cuadrillas entran en cada turno (6:00 a 18:00; 25 USD por cuadrilla-hora)
    necesarias = [1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2, 1]
    turnos = {"M": (6, 12), "C": (9, 17), "T": (12, 18)}
    entra = {t: p.add_variable(f"turno_{t}", lowBound=0, cat="Integer") for t in turnos}
    for h, n in enumerate(necesarias):
        p += pulp.lpSum(entra[t] for t, (a, b) in turnos.items() if a <= h + 6 < b) >= n, f"cuadrillas_{h + 6}h"

    # 3) Inventario de la Caja Hogar: el tamaño de pedido entre las opciones del capítulo 11
    opciones = {100: 1500, 150: 1250, 200: 1200, 300: 1300, 400: 1500}   # USD por año de cada Q
    pide = {q: p.add_variable(f"pide_{q}", cat="Binary") for q in opciones}
    p += pulp.lpSum(pide.values()) == 1, "un_solo_Q"

    fijo = pulp.lpSum(ALMACEN[a][0] * abre[a] for a in ALMACEN)
    transporte = pulp.lpSum(USD_PALE_KM * dist[a, b] * lleva[a, b] for a in ALMACEN for b in BARRIOS)
    muelle = pulp.lpSum(25 * (b - a) * entra[t] for t, (a, b) in turnos.items())
    inventario = pulp.lpSum(opciones[q] / 240 * pide[q] for q in opciones)   # 240 días hábiles al año
    p += fijo + transporte + muelle + inventario
    return p, dict(abre=abre, lleva=lleva, entra=entra, pide=pide, fijo=fijo, transporte=transporte,
                   muelle=muelle, inventario=inventario)

def modelo_ruta():
    """Agente viajero con las 20 tiendas y el Almacén Puerto (formulación de Miller, Tucker y Zemlin)."""
    barrio = {"C": (2.6, 4.6), "P": (1.8, 1.4), "M": (5.8, 2.6), "V": (5.8, 5.8), "D": (3.4, 7.8),
              "R": (9.4, 4.2), "E": (9.8, 7.8), "B": (12.2, 1.4)}
    tiendas = {"C": 4, "P": 2, "M": 3, "V": 2, "D": 3, "R": 2, "E": 2, "B": 2}
    corrimiento = [(-0.5, -0.4), (0.6, -0.3), (-0.3, 0.6), (0.5, 0.5)]
    pts = [(1.8, 1.4)]
    for b, k in tiendas.items():
        for i in range(k):
            pts.append((round(barrio[b][0] + corrimiento[i][0], 1), round(barrio[b][1] + corrimiento[i][1], 1)))
    n = len(pts)
    p = pulp.LpProblem("ruta_reparto", pulp.LpMinimize)
    x = {(i, j): p.add_variable(f"e_{i}_{j}", cat="Binary") for i in range(n) for j in range(n) if i != j}
    u = {i: p.add_variable(f"u_{i}", 1, n - 1) for i in range(1, n)}
    p += pulp.lpSum(round(math.dist(pts[i], pts[j]), 4) * x[i, j] for i, j in x)
    for i in range(n):
        p += pulp.lpSum(x[i, j] for j in range(n) if j != i) == 1
        p += pulp.lpSum(x[j, i] for j in range(n) if j != i) == 1
    for i in range(1, n):
        for j in range(1, n):
            if i != j:
                p += u[i] - u[j] + (n - 1) * x[i, j] <= n - 2
    return p, None

if __name__ == "__main__":
    ruta = "--ruta" in sys.argv
    problema, v = modelo_ruta() if ruta else modelo_plan()
    archivo = "ruta_reparto.mps" if ruta else "plan_distribuidora.mps"
    problema.writeMPS(archivo)
    print(f"Modelo escrito en {archivo}")

    h = highspy.Highs()                    # HiGHS por dentro: es lo que PuLP 4 usa por omisión
    h.readModel(archivo)
    h.setOptionValue("log_to_console", True)   # el registro del solucionador, línea por línea
    h.run()
    info = h.getInfo()
    print(f"\nEstado: {h.modelStatusToString(h.getModelStatus())}; objetivo {info.objective_function_value:.2f}; "
          f"brecha {info.mip_gap:.4%}; nodos {info.mip_node_count}")

    if not ruta:
        sol = h.getSolution().col_value
        nombres = [h.getColName(i)[1] for i in range(h.getNumCol())]
        val = dict(zip(nombres, sol))
        print("Almacenes abiertos:", [a for a in ALMACEN if val[f"abre_{a}"] > 0.5])
        print("Cuadrillas por turno (M, C, T):", [round(val[f"turno_{t}"]) for t in "MCT"])
        print("Tamaño de pedido Q:", [q for q in (100, 150, 200, 300, 400) if val[f"pide_{q}"] > 0.5])
        print("Envíos (almacén -> barrio: palés):",
              {f"{a}->{b}": round(val[f"lleva_{a}_{b}"]) for a in ALMACEN for b in BARRIOS if val[f"lleva_{a}_{b}"] > 1e-6})
```

```
# Windows (PowerShell)
python plan_distribuidora.py
python plan_distribuidora.py --ruta

# macOS y Linux
python3 plan_distribuidora.py
python3 plan_distribuidora.py --ruta
```

1. Corre `plan_distribuidora.py` y abre `plan_distribuidora.mps` con un editor de texto: son las secciones `ROWS`, `COLUMNS`, `RHS` y `BOUNDS` del modelo.
2. Mira el registro que HiGHS imprime y busca `Nodes`, `LP iterations`, `Primal bound` y `Dual bound`.
3. Corre con `--ruta` (tarda de medio minuto a un par de minutos). Observa las columnas `BestBound`, `BestSol` y `Gap` mientras se acercan.
4. Cambia en el código `USD_PALE_KM = 2` por 3 y vuelve a correr el plan.

**Qué observar:** el plan tiene 27 filas, 53 columnas y 111 elementos no nulos; HiGHS lo resuelve en 1 nodo y 27 iteraciones del símplex, y el registro termina con `Status Optimal`, `Primal bound 3579`, `Dual bound 3579` y `Gap 0%`: la brecha se cierra en la raíz, sin ramificar. Imprime Puerto, La Vega y San Rafael abiertos, 2, 1 y 2 cuadrillas en los turnos M, C y T, y pedidos de 200. Con `--ruta` el registro es largo: la columna `BestSol` baja de 46,48 a 40,71 y `BestBound` sube de 22,88 a 40,71; la fila final trae `Gap 0.0099% (tolerance: 0.01%)`, cerca de 22.730 nodos y 30 segundos, o más en un computador más lento. Con 3 USD por palé-kilómetro el plan sube a 3.916 USD por día. HiGHS 1.16 escribe el punto decimal; en el texto va la coma.

> **Un caso real.** **Un plan que se vuelve a correr cada semana.** Un operador de distribución de la región guarda su modelo de red de almacenes como un archivo y un guion que lo regenera con los datos de la semana: demanda por barrio, costos y capacidades. Cada lunes se resuelve en segundos, se compara con el plan de la semana anterior y se revisan los escenarios de cierres. Lo que le importa a la gerencia no es el solucionador, sino que el modelo esté bien escrito y que alguien lea el registro: si la brecha no cierra, se sabe antes de que alguien se pregunte por qué el plan no se aplica.

> **En la práctica.** **Del modelo a la herramienta.** El trabajo humano está en tres lugares: escribir el modelo (qué se decide, qué se minimiza, qué no puede pasar), leer el registro (cuánto falta de verdad) y comunicar la respuesta (con escenarios y supuestos). El algoritmo lo hace el solucionador, y se cambia por otro sin tocar el modelo. Por eso conviene guardar el modelo en un archivo LP o MPS, con un nombre que diga qué decide cada variable: dentro de un año nadie recordará qué era `x_17`.

## La idea clave

Un **lenguaje de modelado** (PuLP, Pyomo, JuMP, OR-Tools) escribe variables, objetivo y restricciones, y un **solucionador** (HiGHS, CBC, SCIP; Gurobi y CPLEX en el mundo comercial) los resuelve; se separan para poder cambiar uno sin tocar el otro. El **registro** del solucionador muestra la mejor solución que baja, la cota que sube y la brecha entre las dos, que es la garantía de calidad: la ruta óptima de las 20 tiendas apareció a los 18 s, pero demostrarlo tomó 31. Para horarios y turnos con reglas lógicas conviene **CP-SAT**; para modelos que no escalan, reformular con una formulación más fuerte o descomponer con **generación de columnas**. Y la respuesta no es un número: es un plan comparado con lo que hay (3.579 contra 3.679 USD por día, con Puerto abierto: 70 más que el óptimo libre del capítulo 5), con escenarios (la demanda, los cierres, el costo del transporte) y con los supuestos que más lo mueven. Modela con cuidado y deja el algoritmo al solucionador: el trabajo humano está en el modelo y en leer la respuesta.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un lenguaje de modelado y un solucionador?**
  Respuesta: El lenguaje escribe el modelo (variables, objetivo, restricciones) de forma legible; el solucionador lo resuelve. Se pueden cambiar por separado: el mismo modelo en PuLP corre con HiGHS, CBC, Gurobi o CPLEX.
- **`pip install highspy` ¿instala el programa `highs` para la terminal?**
  Respuesta: No: instala la biblioteca de Python. El ejecutable `highs` viene con el código del proyecto o con conda; en las prácticas se usa `highspy` para leer el MPS y ver el registro.
- **En un problema de minimizar, el registro muestra BestBound 38,80 y BestSol 40,71. ¿Qué se sabe del óptimo y cuál es la brecha?**
  Respuesta: El óptimo está entre 38,80 y 40,71 km. La brecha es $(40{,}71 - 38{,}80)/40{,}71 \approx 4{,}7\ \%$.
- **¿Por qué la ruta óptima puede aparecer en el registro mucho antes de que el solucionador se detenga?**
  Respuesta: Porque para detenerse hay que **demostrar** que no hay una mejor, es decir, subir la cota hasta alcanzar la mejor solución; encontrarla y probarla son trabajos distintos.
- **¿Qué pasa si se fija un límite de tiempo de 1 segundo en el agente viajero de las 20 tiendas con MTZ?**
  Respuesta: Se acaba el tiempo antes de la primera solución entera (aparece a los 1,7 s): el solucionador devuelve la cota pero ninguna ruta. Conviene darle una solución de partida.
- **Con 6 cuadrillas, CP-SAT responde `INFEASIBLE`. ¿Qué significa y qué se hace?**
  Respuesta: Que ningún horario cumple todas las reglas con 6 cuadrillas. Hay que contratar más (con 7 hay solución), relajar una regla o pedir menos cobertura.
- **¿En qué se parece y en qué se diferencia CP-SAT de un solucionador lineal entero como HiGHS?**
  Respuesta: HiGHS resuelve relajaciones lineales y ramifica; CP-SAT propaga reglas lógicas entre variables y aprende de sus fracasos, como un solucionador SAT. CP-SAT gana cuando lo difícil es cumplir reglas (horarios, turnos) más que minimizar una suma de costos.
- **En un modelo entero, ¿se puede usar el costo de un palé más como un precio sombra?**
  Respuesta: No. Las variables enteras hacen que el costo salte (aquí, entre 428 y 446 USD por palé, porque obliga a abrir otro almacén); hay que volver a resolver el modelo con el dato cambiado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los cortes de Gomory y el *branch and cut*, y cuándo se prefiere frente a *branch and price* para el ruteo exacto?
   Pista: busca «Gomory cuts branch and cut versus branch and price vehicle routing».
2. ¿Qué es la descomposición de Benders y cuándo es mejor que la generación de columnas?
   Pista: busca «Benders decomposition mixed integer programming».
3. ¿Qué son MIPLIB y las comparativas de solucionadores de Mittelmann, y qué dicen de los libres frente a los comerciales?
   Pista: busca «MIPLIB benchmark Mittelmann MIP solvers».
4. ¿Qué hace el *presolve* de un solucionador antes de ramificar y por qué un buen presolve cambia el tiempo de resolución?
   Pista: busca «MIP presolve techniques».
5. ¿Qué es un arranque en caliente (*warm start*) y cómo se le entrega una solución inicial a un solucionador?
   Pista: busca «warm start MIP solver initial solution».

## Para saber más

### Para saber más

- [Documentación de HiGHS](https://ergo-code.github.io/HiGHS/) · el solucionador libre de las prácticas y su registro, en inglés
- [Documentación de PuLP](https://coin-or.github.io/pulp/) · la biblioteca de modelado de las prácticas, en inglés
- [Programación con restricciones en OR-Tools](https://developers.google.com/optimization/cp) · CP-SAT y sus ejemplos de turnos, en inglés
- [Documentación de Pyomo](https://www.pyomo.org/) · el lenguaje de modelado más completo de Python, en inglés
- [Documentación de JuMP](https://jump.dev/JuMP.jl/stable/) · el lenguaje de modelado de Julia, en inglés
- [Wikipedia, «Column generation»](https://en.wikipedia.org/wiki/Column_generation) · la técnica de la sección 5, en inglés
- [Wikipedia, «MPS (format)»](https://en.wikipedia.org/wiki/MPS_%28format%29) · el formato de archivo de los modelos, en inglés
