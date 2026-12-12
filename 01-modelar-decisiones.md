---
titulo: "Modelar decisiones: variables, objetivo y restricciones"
curso: "Investigación de operaciones"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelar decisiones: variables, objetivo y restricciones

*Cuántos palés de cada caja se arman esta semana, cuántas personas cargan camiones a las diez de la mañana, qué almacén conviene abrir: son decisiones que casi siempre se toman a ojo, con la experiencia de quien lleva años en la bodega. La investigación de operaciones las escribe como un modelo matemático: unas variables que se pueden elegir, un objetivo que se quiere lograr y unas restricciones que la realidad no deja romper. Este capítulo enseña a escribir ese modelo con unidades claras, presenta la distribuidora que acompaña todo el curso y avisa de los errores que casi todos cometen la primera vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué es la investigación de operaciones: de la logística de la Segunda Guerra Mundial a las aerolíneas y las cadenas de suministro

> **Imagínalo así.** Imagina a la persona que coordina el despacho de una bodega. Sabe de memoria qué camión sale primero, qué tienda se queja si se retrasa y cuánto tarda cargar un palé. Decide bien, casi siempre. Pero un día la bodega crece, hay tres almacenes en vez de uno, y ya no cabe en la cabeza de nadie cuál de las miles de combinaciones posibles es la mejor. La **investigación de operaciones** es el oficio de convertir esa experiencia en un modelo escrito que un computador pueda explorar por completo.

La **investigación de operaciones** (*operations research*, y en el Reino Unido *operational research*; en este capítulo, IO) es la disciplina que usa modelos matemáticos y algoritmos para tomar mejores decisiones en organizaciones: qué producir, cómo repartir, cuántos recursos asignar, cuándo reponer. Es la parte de las matemáticas aplicadas que responde a «¿qué debo hacer?», y no solo a «¿qué va a pasar?».

Su origen es la guerra. En 1937, en la estación de investigación de Bawdsey, en el Reino Unido, un grupo estudió cómo sacar el mejor partido de la red de radares de alerta temprana *Chain Home*; de ahí viene el nombre *operational research*, la investigación sobre las operaciones y no sobre los aparatos. Durante la Segunda Guerra Mundial, equipos como el de Patrick Blackett (el «circo» de Blackett) estudiaron la protección de los convoyes de barcos, la cobertura de las patrullas aéreas y el uso de los recursos escasos. En Estados Unidos y Canadá se formaron grupos parecidos, y al terminar la guerra sus integrantes llevaron el método a la industria.

Dos fechas completan el cuadro de la **programación lineal** (*linear programming*, LP), la rama de la optimización cuyas fórmulas son todas rectas, que ocupa la primera parte del curso. En 1939 el matemático soviético Leonid Kantorovich formuló un problema de producción de una fábrica de contrachapado como un **programa lineal** (*linear program*, el modelo concreto que se resuelve); compartiría en 1975 el premio Nobel de Economía con Tjalling Koopmans por sus trabajos sobre la asignación óptima de recursos. En 1947, George Dantzig, que planificaba recursos para la fuerza aérea de Estados Unidos, inventó el **método símplex** (*simplex method*), el algoritmo que resuelve esos programas y que este curso recorre pivote a pivote en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html). Más tarde llegaron los computadores, y con ellos los **solucionadores** (*solvers*, programas que resuelven el modelo) que hoy resuelven en segundos lo que antes tomaba semanas.

Hoy la IO está donde hay recursos escasos y decisiones que se repiten. Las aerolíneas deciden qué tipo de avión vuela cada ruta y qué tripulación lo acompaña; las cadenas de suministro, dónde ubicar almacenes y cuánto mantener en cada uno; las empresas de reparto, qué ruta hace cada camión; los hospitales, los turnos de enfermería; las compañías eléctricas, qué centrales encender cada hora. Una de las primeras aplicaciones civiles, además, fue un problema doméstico: el de la dieta. En 1945 el economista George Stigler buscó a mano la comida más barata que cubriera los nutrientes de una persona, entre 77 alimentos: encontró una dieta de 39,93 dólares al año (a precios de 1939). En 1947 un equipo de la Oficina Nacional de Normas de Estados Unidos la resolvió con el símplex, con una solución de 39,69. La diferencia es de 24 centavos, pero la idea importa: lo que un experto razonable encuentra por intuición no suele ser el óptimo.

## Las tres piezas de un modelo: variables de decisión, función objetivo y restricciones

> **Imagínalo así.** Una receta de cocina es un modelo en pequeño. Tiene ingredientes cuyas cantidades puedes elegir (la cantidad de harina, la de azúcar), un propósito (el pastel más rico, o el más barato) y límites (el horno solo recibe dos moldes y en la despensa quedan tres huevos). Cambia el propósito y cambia la receta; cambia un límite y quizá ya no se puede cocinar. Un modelo de IO tiene exactamente esas tres piezas.

Un **modelo de optimización** (*optimization model*) tiene tres piezas:

- Las **variables de decisión** (*decision variables*): las cantidades que quien decide puede elegir. Son las incógnitas. Por ejemplo, los palés de cada producto que se arman en la semana.
- La **función objetivo** (*objective function*): una fórmula con las variables que mide qué tan buena es una decisión y que se quiere **maximizar** (una ganancia) o **minimizar** (un costo, un tiempo).
- Las **restricciones** (*constraints*): igualdades y desigualdades con las variables que dicen qué decisiones son posibles: capacidades de las máquinas, horas de personal, demanda que atender, inventarios que no pueden ser negativos.

Todo lo demás son **parámetros** (*parameters*) o datos: números que el modelo recibe y no decide, como la ganancia por palé o las horas que dura armar uno. Una decisión que cumple todas las restricciones es una **solución factible** (*feasible solution*); el conjunto de todas ellas es la **región factible** (*feasible region*); y la factible con mejor valor del objetivo es la **solución óptima** (*optimal solution*). Resolver un modelo es encontrar esa solución, o demostrar que no existe.

La regla de oro de la escritura es una: **cada símbolo lleva su unidad**. «x₁ es la cantidad de Caja Hogar» no basta; «x₁ son los palés de Caja Hogar que se arman por semana» sí. Con la unidad escrita se descubren los errores antes de calcular nada: si una restricción suma horas con palés, algo está mal.

Modelar no es un acto, es un ciclo: se entiende el problema, se escribe el modelo, se resuelve, se mira la respuesta contra la realidad y, casi siempre, se corrige. La figura muestra el ciclo.

*Diagrama: **El ciclo de modelar.** De izquierda a derecha, cinco cajas: el problema (¿cuántos palés de cada caja armamos esta semana?), el modelo (variables, objetivo y restricciones con unidades), la solución (20 palés de Caja Hogar y 60 de Caja Negocio, 2.600 USD), la validación (¿cabe en el muelle?, ¿lo aprobaría la gerencia?) y la decisión que se implanta. Una flecha punteada regresa de la validación al modelo: cuando la respuesta no tiene sentido, se revisan unidades, datos y supuestos y se vuelve a resolver.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-diagrama-1))

El paso 4 es el que más se olvida. Un solucionador devuelve siempre una respuesta, correcta para el modelo que se le dio; si el modelo no describe la realidad, la respuesta tampoco. Por eso este capítulo termina con los errores típicos.

## La distribuidora: almacenes, camiones, tiendas y un muelle de carga

El curso entero trabaja con una empresa, la **Distribuidora Ejemplo**, mayorista de abarrotes, bebidas y limpieza de Ciudad Ejemplo, la misma ciudad de ocho barrios y catorce avenidas de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html). Su unidad de carga es el **palé** (*pallet*, la plataforma de madera sobre la que se apilan las cajas). Esta es su operación:

- **Tres almacenes:** Puerto (60 palés por día), La Vega (50) y Bellavista (40): 150 palés por día en total.
- **Veinte tiendas clientas**, tiendas de barrio repartidas en los ocho barrios, con su demanda diaria:

| Barrio | Tiendas | Demanda (palés/día) |
|---|---|---|
| Centro | 4 (C1 a C4) | 30 |
| Puerto | 2 (P1, P2) | 14 |
| Mirador | 3 (M1 a M3) | 21 |
| La Vega | 2 (V1, V2) | 14 |
| El Prado | 3 (D1 a D3) | 21 |
| San Rafael | 2 (R1, R2) | 14 |
| Los Cedros | 2 (E1, E2) | 18 |
| Bellavista | 2 (B1, B2) | 18 |
| **Total** | **20** | **150** |

- **Transporte:** cuesta 2 USD por palé y por kilómetro de la ruta más corta por las avenidas.
- **Flota:** camiones grandes, que llevan 8 palés por viaje, y pequeños, de 5.
- **El muelle de carga** del almacén de Puerto, donde cuadrillas cargan los camiones.
- **Dos productos armados en el almacén de Puerto:** la **Caja Hogar** y la **Caja Negocio**, cajas surtidas que se arman y se despachan en palés.

*Diagrama: **La distribuidora en Ciudad Ejemplo.** Los ocho barrios son los nodos; las catorce avenidas, con su largo en kilómetros, son las aristas. Los cuadrados naranja son los tres almacenes (Puerto, La Vega y Bellavista) con su capacidad diaria; cada barrio indica cuántas tiendas tiene y cuánto demandan en total. La suma de las capacidades (150) es igual a la de las demandas (150).* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-diagrama-3))

De esta operación salen todas las decisiones del curso. La tabla dice dónde se resuelve cada una:

| Decisión de la distribuidora | Capítulo |
|---|---|
| Qué cantidad de cada caja armar cada semana | [2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html), [3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) y [4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) |
| Qué camiones comprar y qué almacenes abrir | [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) y [6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html) |
| De qué almacén sale cada palé; qué chofer toma qué ruta | [7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html) |
| Cuánto cabe por las avenidas y por cuál ir | [8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html) |
| Cuándo reemplazar un camión; producir mes a mes | [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html) |
| Cuántas cuadrillas atienden el muelle en cada hora | [10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) |
| Cuánto y cuándo pedir de cada producto | [11](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) |
| Abrir o no una ruta nueva | [12](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html) |
| El recorrido de reparto por las veinte tiendas | [13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) |
| Todo junto, en un solucionador | [14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) |

### El plan semanal de armado

La primera decisión es la que recorre los capítulos 1 a 4. Cada semana el área de planificación debe decidir cuántos palés de cada caja armar. Los datos:

- Cada palé de **Caja Hogar** deja 40 USD de ganancia y cada palé de **Caja Negocio**, 30 USD.
- Armar un palé de Caja Hogar toma 2 horas-persona y uno de Caja Negocio, 1 hora-persona. Hay **100 horas-persona** de armado por semana.
- Cada palé, de cualquier caja, ocupa 1 hora del muelle para cargarse, y el muelle tiene **80 horas** por semana.
- Los clientes piden como máximo **40 palés de Caja Hogar** por semana; de Caja Negocio piden todo lo que haya.

Siguiendo la receta de las tres piezas:

- **Variables:** $x_1$ = palés de Caja Hogar por semana; $x_2$ = palés de Caja Negocio por semana.
- **Objetivo:** maximizar la ganancia $z = 40x_1 + 30x_2$, en USD por semana.
- **Restricciones:**

$$
\begin{aligned}
\text{max}\quad & z = 40x_1 + 30x_2 \\
\text{sujeto a}\quad & 2x_1 + x_2 \le 100 && \text{(armado)}\\
& x_1 + x_2 \le 80 && \text{(muelle)}\\
& x_1 \le 40 && \text{(demanda)}\\
& x_1,\ x_2 \ge 0
\end{aligned}
$$

La última línea, la **no negatividad** (*non-negativity*), es una restricción más: nadie arma palés negativos.

*Diagrama: **Las tres piezas del plan semanal.** A la izquierda, el modelo completo. A la derecha, tres recuadros señalan cada pieza con sus unidades: las variables (palés por semana), el objetivo (dólares por semana, con 40 y 30 USD por palé) y las restricciones (horas-persona de armado, horas de muelle, palés de demanda).* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-diagrama-2))

Prueba un plan a mano. Con $(x_1, x_2) = (30, 30)$: armado $2 \cdot 30 + 30 = 90 \le 100$; muelle $30 + 30 = 60 \le 80$; demanda $30 \le 40$. Es factible y gana $40 \cdot 30 + 30 \cdot 30 = 2.100$ USD. Con $(40, 40)$: ganaría 2.800, pero armado exigiría $2 \cdot 40 + 40 = 120$ horas y solo hay 100: no es factible. ¿Existe un plan mejor que el de 2.100 que sí quepa? El laboratorio te deja buscarlo; el [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) lo resuelve con geometría.

> **Laboratorio interactivo: Arma el modelo de producción de la distribuidora: elige variables, escribe restricciones y mira si el plan que propones es factible**
>
> Marca qué restricciones incluye tu modelo y propón un plan (haz clic en el plano o usa las barras). Con las tres restricciones y el plan (40, 20) ganas 2.200 USD y cumples todo; el mejor plan de tu modelo es (20, 60) con 2.600. Quita el muelle: el «mejor plan» de tu modelo pasa a ser (0, 100) con 3.000 USD, que en la realidad pide 100 horas de muelle y solo hay 80. Quita también el armado y mira lo que dice el modelo cuando solo queda la demanda.
>
> Tu modelo incluye las restricciones que marques. La realidad siempre tiene las tres.
>
> Haz clic en el plano o mueve las barras para proponer un plan. Con las tres restricciones, el mejor plan es 20 palés de Hogar y 60 de Negocio: 2.600 USD por semana. Prueba a quitar el muelle: el «mejor» plan de tu modelo ya no se puede armar en la realidad.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-lab-1

### Práctica (en la terminal): Escribe el plan semanal con PuLP y pídele el óptimo a HiGHS

Vas a crear una carpeta `operaciones` con un entorno virtual de Python, instalar PuLP (la biblioteca para escribir modelos de optimización) y HiGHS (un solucionador libre de programación lineal y entera) y resolver el modelo de la distribuidora. Todo ocurre en tu carpeta; no se toca nada más. Si PowerShell bloquea la activación del entorno, corre antes `Set-ExecutionPolicy -Scope Process RemoteSigned`, que vale solo para esa ventana.

```
# Windows (PowerShell)
mkdir operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install pulp highspy scipy numpy

# macOS y Linux
mkdir operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install pulp highspy scipy numpy
```

Guarda este programa como `primer_modelo.py`. Está escrito para PuLP 4, que ya no trae el solucionador CBC (el que traía hasta la versión 3) y usa HiGHS por omisión: las variables se crean con `add_variable`.

```
import pulp

prob = pulp.LpProblem("plan_semanal", pulp.LpMaximize)
hogar = prob.add_variable("hogar", lowBound=0)
negocio = prob.add_variable("negocio", lowBound=0)
prob += 40 * hogar + 30 * negocio
prob += 2 * hogar + negocio <= 100, "armado"
prob += hogar + negocio <= 80, "muelle"
prob += hogar <= 40, "demanda_hogar"
resultado = prob.solve(pulp.HiGHS(msg=False))
print("estado:", resultado.status.name)
if resultado.status.name == "Optimal":
    print(f"Caja Hogar: {hogar.value():.0f} palés; Caja Negocio: {negocio.value():.0f} palés")
    print(f"Ganancia: {pulp.value(prob.objective):.0f} USD por semana")
    for c in prob.constraints():
        print(f"{c.name}: sobran {c.slack + 0:.0f}")
else:
    print("No hay plan óptimo: revisa las restricciones del modelo.")
```

```
# Windows, macOS y Linux
python primer_modelo.py
```

1. Compara la salida con lo que calculaste a mano en el laboratorio.
2. Comenta (con `#`) la línea del muelle y vuelve a correr. Anota el plan y calcula las horas de muelle que necesita.
3. Descomenta el muelle y agrega la línea `prob += hogar >= 50, "contrato"`, un contrato de al menos 50 palés de Caja Hogar, y corre otra vez. Luego quita el contrato y borra las líneas de armado y de muelle, para que solo quede la de demanda.

**Qué observar:** con las tres restricciones, `estado: Optimal`, 20 palés de Hogar, 60 de Negocio y 2.600 USD; las horas sobrantes son 0 de armado, 0 de muelle y 20 palés de demanda. Sin el muelle, el plan es 0 de Hogar y 100 de Negocio, con 3.000 USD, y pide 100 horas de muelle cuando solo hay 80: el solucionador no se queja, porque le diste un modelo al que le falta una restricción. Con el contrato el estado es `Infeasible` (no hay plan que cumpla todo, porque la demanda deja a lo más 40) y con una sola restricción de demanda es `Unbounded` (la ganancia crece sin tope). En esos dos casos el programa no imprime plan, porque no tendría sentido; los dos casos se explican en el [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html).

## Modelos clásicos: mezcla de productos, dieta, planificación de producción y asignación de personal

Casi todos los problemas de programación lineal de oficina caen en cuatro familias. El plan de armado es la primera; veamos las otras tres, todas con la distribuidora y todas lineales.

### Mezcla de productos

Se elige cuánto producir de cada producto para maximizar la ganancia, sin pasarse de los recursos compartidos (horas, materia prima, espacio). Con $n$ productos y $m$ recursos, la forma general es

$$
\max \sum_{j=1}^{n} c_j x_j \quad \text{sujeto a} \quad \sum_{j=1}^{n} a_{ij} x_j \le b_i \ (i = 1, \ldots, m), \quad x_j \ge 0,
$$

donde $c_j$ es la ganancia del producto $j$, $a_{ij}$ las unidades del recurso $i$ que consume una unidad del producto $j$ y $b_i$ lo que hay disponible. El plan semanal es esto con $n = 2$ y $m = 3$.

### La dieta

Se elige cuánto comer de cada alimento para cubrir mínimos de nutrientes al menor costo. Es la inversa de la mezcla: se **minimiza** y las restricciones son de **mínimo** ($\ge$). Un ejemplo con la cuadrilla del muelle, que almuerza en el almacén. Cada ración de arroz cuesta 0,25 USD y aporta 200 kcal y 4 g de proteína; una de frijoles, 0,45 USD, 200 kcal y 16 g; un huevo, 0,30 USD, 70 kcal y 6 g. El almuerzo debe dar al menos 800 kcal y 40 g de proteína. Con $a$, $f$ y $h$ las raciones de arroz, frijoles y huevo:

$$
\min\ 0{,}25a + 0{,}45f + 0{,}30h \quad \text{s.a.} \quad 200a + 200f + 70h \ge 800,\quad 4a + 16f + 6h \ge 40,\quad a, f, h \ge 0.
$$

El óptimo es 2 raciones de arroz y 2 de frijoles, a 1,40 USD: el huevo, más barato por ración que los frijoles, da menos proteína por dólar que los frijoles y menos calorías por dólar que el arroz, así que sobra. La solución no es obvia sin calcular, y con 77 alimentos y 9 nutrientes, como en el problema de Stigler, es imposible a ojo.

### Práctica (en la terminal): Resuelve la dieta con SciPy

Con el entorno de la práctica anterior activo, guarda este programa como `dieta.py`. Usa `scipy.optimize.linprog`, la función de SciPy para programación lineal, que por dentro usa HiGHS. Observa que `linprog` siempre minimiza y escribe las restricciones como `A x ≤ b`: un mínimo ($\ge$) se multiplica por −1.

```
from scipy.optimize import linprog

alimentos = ["arroz", "frijoles", "huevo"]
costo = [0.25, 0.45, 0.30]      # USD por ración
kcal = [200, 200, 70]           # kilocalorías por ración
proteina = [4, 16, 6]           # gramos por ración

A = [[-k for k in kcal], [-p for p in proteina]]
b = [-800, -40]
r = linprog(costo, A_ub=A, b_ub=b, bounds=[(0, None)] * 3, method="highs")
print(r.message)
for nombre, raciones in zip(alimentos, r.x):
    print(f"{nombre}: {raciones:.2f} raciones")
print(f"Costo: {r.fun:.2f} USD")
print(f"Calorías: {sum(k * x for k, x in zip(kcal, r.x)):.0f}; proteína: {sum(p * x for p, x in zip(proteina, r.x)):.0f} g")
```

```
# Windows, macOS y Linux
python dieta.py
```

1. Corre el programa y compara con el óptimo del texto.
2. Sube la proteína mínima de 40 a 60 g (cambia el `-40` por `-60`) y vuelve a correr.
3. Sube el precio del arroz a 0,60 y mira si cambia la mezcla.

**Qué observar:** con los datos del texto, 2 raciones de arroz, 2 de frijoles, ninguna de huevo y 1,40 USD, con las dos restricciones justas (800 kcal y 40 g). Al pedir 60 g de proteína entran más frijoles (3,67) y baja el arroz (0,33), sin huevo, y el costo sube a 1,73 USD; al encarecer el arroz, la mezcla se desplaza hacia los frijoles. Siempre son pocos alimentos distintos: el óptimo de un problema lineal se pega a las restricciones, idea que se demuestra en el [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html).

### Planificación de producción

Se decide cuánto producir cada mes para atender una demanda que cambia, con una capacidad limitada y un costo por guardar lo que sobra. Aparece una variable nueva, el **inventario** (*inventory*), ligada a las demás por una ecuación de balance. Con la demanda de la distribuidora de 30, 50, 40 y 60 palés en los cuatro meses, una capacidad de 50 palés por mes, 10 USD por palé producido y 2 USD por palé guardado un mes, sean $q_t$ lo producido y $s_t$ el inventario al final del mes $t$:

$$
\min \sum_{t=1}^{4} (10\,q_t + 2\,s_t) \quad \text{s.a.} \quad s_t = s_{t-1} + q_t - d_t,\quad q_t \le 50,\quad s_0 = 0,\quad q_t, s_t \ge 0,
$$

con $d = (30, 50, 40, 60)$. El mes 4 pide 60 y solo se pueden producir 50: hay que haber guardado 10 palés antes. El óptimo es producir 30, 50, 50 y 50 palés, con un inventario de 10 al final del mes 3, a un costo de $1.800 + 2 \cdot 10 = 1.820$ USD. Si además cada mes que se arranca la línea cuesta 80 USD de preparación, el modelo deja de ser un modelo lineal continuo y pasa a ser lineal entero («arrancar o no» es un sí o un no) y el óptimo sube a 2.140 USD: se resuelve con **programación entera** (*integer programming*, variables que solo toman valores enteros) en los capítulos [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) y [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html).

### Asignación de personal

Se decide cuánta gente contratar en cada turno para cubrir el mínimo que pide cada franja horaria. El muelle de Puerto trabaja de 6:00 a 18:00, dividido en cuatro franjas de tres horas, y necesita al menos 4, 7, 9 y 6 cargadores presentes en cada una. Cada persona trabaja un turno de dos franjas seguidas: el turno A cubre las franjas 1 y 2; el B, las 2 y 3; el C, las 3 y 4. Con $x_A$, $x_B$ y $x_C$ personas en cada turno, se minimiza el total:

$$
\min\ x_A + x_B + x_C \quad \text{s.a.} \quad x_A \ge 4,\quad x_A + x_B \ge 7,\quad x_B + x_C \ge 9,\quad x_C \ge 6,\quad x \ge 0.
$$

La solución es 4, 3 y 6 personas: 13 en total. Cumple justas la primera, la segunda ($4 + 3 = 7$), la tercera ($3 + 6 = 9$) y la cuarta. Aquí el resultado salió entero por casualidad (y por una razón profunda que se verá en el [capítulo 7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html)); en general, no se puede contratar a 3,4 personas y el problema es de programación entera. Los turnos reales del muelle, hora por hora, son el tema del [capítulo 10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html).

| Familia | Variables | Objetivo | Restricciones |
|---|---|---|---|
| Mezcla de productos | cuánto producir | maximizar ganancia | recursos (≤) |
| Dieta | cuánto de cada alimento | minimizar costo | nutrientes (≥) |
| Producción por meses | producción e inventario | minimizar costo | balance (=) y capacidad (≤) |
| Personal por turnos | personas por turno | minimizar personas | cobertura (≥) |

## Supuestos de la linealidad: proporcionalidad, aditividad, divisibilidad y certeza

Los cuatro modelos anteriores son **lineales**: el objetivo y las restricciones son sumas de variables multiplicadas por constantes, sin productos entre variables ni potencias. Eso permite algoritmos muy potentes, pero exige cuatro supuestos que conviene mirar de frente.

> **Imagínalo así.** La cuenta del supermercado es lineal: si una caja cuesta 5 USD, diez cajas cuestan 50 y veinte, 100; y el total es la suma de lo que lleva el carrito. Pero si el mayorista te da un 10 % de descuento después de las cien cajas, o si dos productos se estorban en el estante, la cuenta deja de ser una simple suma. Esos son los casos en que el modelo lineal se aleja de la realidad.

- **Proporcionalidad** (*proportionality*): el aporte de cada variable es proporcional a su valor. Producir el doble gana el doble y consume el doble de horas. Falla con los descuentos por volumen, los costos de arranque y las economías de escala.
- **Aditividad** (*additivity*): el efecto total es la suma de los efectos individuales, sin interacciones. Si Caja Hogar y Caja Negocio compiten por los mismos clientes, la ganancia de producir ambas no es $40 + 30$.
- **Divisibilidad** (*divisibility*): las variables pueden valer cualquier número real, 3,75 incluido. Para palés de una línea de armado que se mide por semana, es una buena aproximación; para camiones, no. La **compra de camiones** de la distribuidora lo muestra: con un presupuesto de 45 mil USD, un estacionamiento de 6 lugares y camiones grandes (9 mil USD, 8 palés por viaje) y pequeños (5 mil USD, 5 palés), el modelo lineal pide 3,75 camiones grandes y 2,25 pequeños, con 41,25 palés por viaje; pero el mejor plan que se puede comprar de verdad tiene 5 grandes, ninguno pequeño y 40 palés por viaje. Los capítulos [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) y [6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html) resuelven esto con variables enteras.
- **Certeza** (*certainty*): los parámetros son números conocidos. La demanda de 40 palés de Caja Hogar es en realidad una predicción: la de la semana próxima será 36 o 47. Los capítulos [10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html), [11](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) y [12](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html) tratan la incertidumbre de frente.

*Diagrama: **Los cuatro supuestos y cómo se rompen.** Cuatro recuadros, uno por supuesto. Proporcionalidad: una recta de costo contra palés y, punteada, la curva que baja con un descuento por volumen. Aditividad: la ganancia de 40 de Caja Hogar y 30 de Caja Negocio suma 70, pero si se estorban solo llega a 60. Divisibilidad: el modelo da (3,75; 2,25) camiones y solo los puntos enteros se pueden comprar, como (5; 0). Certeza: el modelo usa 40 palés de demanda y la real es una banda entre 30 y 50.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-diagrama-4))

Ningún supuesto es verdadero en sentido estricto; la pregunta es si su error importa para la decisión. Un modelo lineal que se equivoca en 2 % y se resuelve en un segundo suele ser más útil que uno exacto que nadie logra resolver. Y cuando un supuesto sí importa, hay modelos más ricos: enteros, **no lineales** (*nonlinear*, con productos o potencias de las variables), estocásticos, con simulación.

## Modelos deterministas y estocásticos, exactos y heurísticos: un mapa del curso

Los modelos se clasifican con dos preguntas. Primera: ¿son los datos conocidos o azarosos? Un modelo **determinista** (*deterministic*) supone que cada parámetro es un número; uno **estocástico** (*stochastic*) incluye variables aleatorias, como la demanda o el tiempo de llegada de un camión. Segunda: ¿garantiza el método el mejor resultado? Un método **exacto** (*exact*) encuentra el óptimo y lo demuestra; una **heurística** (*heuristic*) busca buenas soluciones sin esa garantía, y se usa cuando el problema es tan grande o tan difícil que lo exacto tardaría demasiado, como pasa con los problemas más difíciles de la computación, que presenta [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html).

*Diagrama: **Un mapa del curso.** Una tabla de dos por dos: filas de modelo determinista y estocástico, columnas de método exacto y heurístico. Determinista y exacto: programación lineal y símplex, dualidad, enteros, transporte y asignación, flujos y rutas, y programación dinámica (capítulos 2 a 9). Determinista y heurístico: heurísticas y metaheurísticas (capítulo 13). Estocástico y exacto: colas, inventarios y decisiones bajo incertidumbre (capítulos 10 a 12). Estocástico y heurístico: la simulación, que es de otro curso. Una columna a la derecha marca el capítulo 14, que junta todo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-diagrama-5))

La primera parte del curso, capítulos 2 a 4, es programación lineal; la segunda, capítulos 5 a 8, enteros y redes; la tercera, capítulos 9 a 12, la programación dinámica y los modelos con azar; la cuarta, los capítulos 13 y 14, heurísticas y solucionadores. Varias ideas se desarrollan a fondo en otros cursos y aquí solo se usan: la técnica algorítmica de la [programación dinámica](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html) y los [problemas difíciles](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html) están en Algoritmos, y la simulación de eventos discretos, en [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html). El álgebra lineal de fondo (sistemas de ecuaciones, matrices) está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).

## Los errores típicos al modelar: unidades, restricciones que sobran y objetivos que no miden lo que importa

Un solucionador no sabe de bodegas. Resuelve lo que se le escribió, sin preguntar si tiene sentido. Estos son los errores más comunes y cómo reconocerlos.

**Unidades.** Es el error más frecuente y el más caro. Suponga que el límite de armado se escribe en minutos, «6.000», pero los coeficientes siguen en horas (2 y 1). La restricción $2x_1 + x_2 \le 6.000$ nunca limita nada, el solucionador la ignora y recomienda $(40, 40)$, con 2.800 USD: un plan que en la realidad necesita 120 horas-persona de armado, no 100. La defensa es escribir la unidad al lado de cada coeficiente y comprobar que cada restricción es coherente: horas con horas, palés con palés.

**Restricciones que sobran y que faltan.** Una restricción redundante, como $x_1 + x_2 \le 90$ junto a la del muelle ($\le 80$), no cambia la respuesta, y solo ensucia el modelo. Más peligrosas son las que faltan: sin el muelle, el modelo del laboratorio recomienda un plan que no se puede ejecutar. Y están las que se contradicen: un contrato que exige 50 palés de Caja Hogar, con una demanda máxima de 40, deja un modelo **infactible** (*infeasible*) que no tiene solución. Cuando el solucionador dice «infactible» o «no acotado» (*unbounded*, el objetivo crece sin tope), lo normal es que el modelo esté mal escrito, no que el problema sea imposible.

**Objetivos que no miden lo que importa.** El modelo optimiza lo que se le pide, no lo que se quiso pedir. Maximizar las **ventas** en vez de la ganancia lleva, con precios de 70 y 80 USD por palé, a armar solo Caja Negocio (0, 80): ventas de 6.400, pero una ganancia de 2.400, 200 USD menos que el mejor plan. Minimizar costos sin una meta que cumplir recomienda no producir nada. Un objetivo mal escogido mueve a toda la organización hacia el lugar equivocado.

> **Laboratorio interactivo: Cambia la función objetivo (ganancia, costo, tiempo) y mira cómo cambia la decisión recomendada**
>
> Con «Maximizar la ganancia» el plan es (20, 60) y 2.600 USD. Pasa a maximizar las ventas y el plan cambia a (0, 80). Con «Maximizar los palés despachados» aparece un lado entero de planes igual de buenos. Minimiza las horas de armado y mira lo que pasa sin y con el pedido mínimo de 60 palés. Mueve los coeficientes y mira cuándo la decisión salta de un vértice a otro.
>
> Las ventas usan 70 USD por palé de Caja Hogar y 80 por palé de Caja Negocio: cifras de este laboratorio, para mostrar un criterio que se parece a la ganancia pero decide distinto. Minimizar sin un pedido mínimo da siempre «no producir», porque el cero es lo más barato.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html#01-lab-2

**Cómo revisar un modelo.** Cuatro pruebas baratas: (1) *unidades:* comprueba cada restricción con sus unidades; (2) *un plan conocido:* evalúa en el modelo un plan que ya sabes que funciona, y debe salir factible; (3) *casos extremos:* sube la demanda a un millón o baja una capacidad a cero y mira si la respuesta tiene sentido; (4) *explícalo en voz alta:* léele cada restricción a quien conoce la bodega y pregúntale si la reconoce. Empieza siempre por un modelo chico que entiendas por completo y agrégale detalle poco a poco.

> **Un caso real.** **Así lo hace un operador de reparto.** Un mayorista de la región que reparte a tiendas de barrio no empieza por un modelo de miles de variables. Empieza con una hoja de cálculo de un solo producto y un solo almacén, la compara con lo que hace el despachador de memoria y, al coincidir, la va ampliando: un segundo almacén, las capacidades de los camiones, los horarios de las tiendas. En cada paso la planificación y la bodega revisan juntas que las restricciones representen lo que de verdad ocurre en el muelle. El lenguaje de modelado y el solucionador son lo último que se elige.

> **En la práctica.** **Dónde vive la idea.** Los modelos se escriben en **lenguajes de modelado** (*modeling languages*), que separan el modelo de los datos y del solucionador: **AMPL** (*A Mathematical Programming Language*) y **GAMS** (*General Algebraic Modeling System*) son los clásicos comerciales; **Pyomo** (*Python Optimization Modeling Objects*) y **PuLP** (*Python Linear Programming*), bibliotecas de Python; **JuMP** (*Julia for Mathematical Programming*), la de Julia; y **OR-Tools** (herramientas de investigación de operaciones de Google), una biblioteca que incluye el solucionador **CP-SAT** (de programación con restricciones). Los solucionadores son programas aparte que resuelven el modelo: **Gurobi** (de los apellidos de sus fundadores: Gu, Rothberg y Bixby), **CPLEX** (de *C* y *simplex*, el método en que nació) y **XPRESS** (*Xpress Optimizer*), comerciales; y **HiGHS** (*High-performance Software for Linear Optimization*) y **SCIP** (*Solving Constraint Integer Programs*), libres, en los que se apoyan muchas herramientas gratuitas. Las hojas de cálculo traen el suyo, el Solver de Excel y el de Google Sheets. Todos aceptan los mismos modelos lineales de este capítulo; cambian la sintaxis y la velocidad. El [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) compara varios.

## La idea clave

Antes de resolver hay que modelar: variables, objetivo y restricciones escritos con unidades claras. Las **variables de decisión** son lo que se puede elegir; la **función objetivo**, lo que se quiere maximizar o minimizar; las **restricciones**, lo que la realidad no permite romper. Un modelo es **lineal** si cumple proporcionalidad, aditividad, divisibilidad y certeza; cuando alguno falla se pasa a enteros o a probabilidad. El plan semanal de la distribuidora, $\max\ 40x_1 + 30x_2$ con armado, muelle y demanda, es el modelo que recorre los capítulos 1 a 4. Los errores típicos son los mismos de siempre: unidades mezcladas, una restricción olvidada y un objetivo que mide otra cosa. Un solucionador responde bien a la pregunta que se le hace; la mitad del trabajo es hacer la pregunta correcta.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Se agrega un tercer producto a la línea de armado: la Caja Fiesta, que deja 35 USD por palé, toma 1,5 horas-persona de armado y 1 hora de muelle. Escribe el modelo completo del plan semanal con $x_1$, $x_2$ y $x_3$ (Fiesta), sin cambiar los demás datos.

**Pista.** Cada restricción gana un término $a_{i3} x_3$. La demanda de Caja Hogar no se ve afectada.

**Solución.** $\max\ 40x_1 + 30x_2 + 35x_3$ sujeto a $2x_1 + x_2 + 1{,}5x_3 \le 100$ (armado), $x_1 + x_2 + x_3 \le 80$ (muelle), $x_1 \le 40$ (demanda de Caja Hogar) y $x_1, x_2, x_3 \ge 0$.

**Ejercicio 1.2** ★☆☆. Dos modelos de un mismo problema de armado dicen: (A) «$x_1$ = cajas de Caja Hogar» y la restricción de armado $0{,}25x_1 + 0{,}125x_2 \le 100$; (B) «$x_1$ = palés de Caja Hogar» y $2x_1 + x_2 \le 100$. Si un palé tiene 8 cajas, ¿qué unidad tiene el 0,25 del modelo A y por qué las dos son equivalentes?

**Pista.** Un palé son 8 cajas y toma 2 horas-persona.

**Solución.** En A, el 0,25 son horas-persona por caja: 2 horas por palé entre 8 cajas por palé. Para la Caja Negocio, 1 hora entre 8 cajas es 0,125. Si $y_1 = 8x_1$ son las cajas, $0{,}25y_1 = 2x_1$: es la misma restricción en otra unidad. Lo que no se puede es mezclar: poner 0,25 con una variable en palés.

**Ejercicio 1.3** ★★☆. En el modelo de turnos del muelle, la franja 2 pide ahora 9 cargadores en vez de 7. Resuélvelo a mano (las otras franjas siguen: 4, 9 y 6) y di si el resultado sigue siendo 13 personas.

**Pista.** Con $x_A \ge 4$ y $x_C \ge 6$, ¿cuánto vale $x_B$ como mínimo para cubrir las franjas 2 y 3?

**Solución.** Las restricciones son $x_A \ge 4$, $x_A + x_B \ge 9$, $x_B + x_C \ge 9$, $x_C \ge 6$. Se necesita $x_B \ge 9 - x_A$ y $x_B \ge 9 - x_C$. Con $x_A = 4$ y $x_C = 6$ el máximo de las dos cotas es $x_B \ge 5$, y el total es $4 + 5 + 6 = 15$. Subir $x_A$ o $x_C$ para bajar $x_B$ cuesta lo mismo que ahorra, así que 15 es el mínimo (se puede comprobar con `linprog`): ya no son 13, sino 15 personas.

## Pruébate

### Pruébate

- **¿Cuáles son las tres piezas de un modelo de optimización y qué es un parámetro?**
  Respuesta: Las variables de decisión (lo que se elige), la función objetivo (lo que se maximiza o minimiza) y las restricciones (lo que no se puede romper). Un parámetro es un dato que el modelo recibe y no decide, como la ganancia por palé o las horas de muelle.
- **En el plan semanal, ¿por qué $(40, 40)$ no es una decisión factible aunque dé 2.800 USD?**
  Respuesta: Porque el armado necesitaría $2 \cdot 40 + 40 = 120$ horas-persona y solo hay 100. Una solución factible debe cumplir todas las restricciones, no solo la mayoría.
- **¿Qué cambia entre un modelo de dieta y uno de mezcla de productos?**
  Respuesta: La dieta minimiza un costo y sus restricciones son de mínimo ($\ge$, nutrientes); la mezcla maximiza una ganancia y sus restricciones son de máximo ($\le$, recursos).
- **¿Cuál de los cuatro supuestos de la linealidad falla cuando se piden 3,75 camiones, y qué tipo de modelo lo repara?**
  Respuesta: La divisibilidad: los camiones se compran enteros. Se repara con programación entera (capítulos 5 y 6).
- **¿Por qué maximizar las ventas puede dar un plan peor que maximizar la ganancia?**
  Respuesta: Porque las ventas no descuentan los costos. Con 70 y 80 USD por palé, las ventas llevan a armar solo Caja Negocio (6.400 USD de ventas) con una ganancia de 2.400, 200 menos que el máximo de 2.600.
- **¿Qué significa que un solucionador responda «infactible»?**
  Respuesta: Que ningún plan cumple a la vez todas las restricciones. Por ejemplo, un contrato de al menos 50 palés de Caja Hogar con una demanda máxima de 40. Casi siempre indica una restricción mal escrita o datos contradictorios.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue el proyecto SCOOP (*Scientific Computation of Optimum Programs*) de la fuerza aérea de Estados Unidos y por qué hacía falta un computador para resolver sus problemas de planificación?
   Pista: busca «Project SCOOP Air Force Dantzig linear programming».
2. ¿Qué dice la «ley de Goodhart» sobre las medidas que se vuelven metas, y cómo se relaciona con escoger mal una función objetivo?
   Pista: busca «Goodhart's law when a measure becomes a target».
3. ¿Qué es la optimización multiobjetivo (*multi-objective optimization*) y qué es un frente de Pareto?
   Pista: busca «Pareto front multi-objective optimization».
4. ¿Cómo se parece un modelo de optimización a un modelo de simulación o de aprendizaje automático, y en qué se distinguen?
   Pista: busca «prescriptive vs predictive analytics».
5. ¿Cómo escribe un problema el formato **MPS** (*Mathematical Programming System*), que usan casi todos los solucionadores como lenguaje común?
   Pista: busca «MPS file format linear programming».

## Para saber más

### Para saber más

- [Wikipedia, «Operations research»](https://en.wikipedia.org/wiki/Operations_research) · el origen y las áreas de la disciplina, en inglés
- [Wikipedia, «Stigler diet»](https://en.wikipedia.org/wiki/Stigler_diet) · el problema de la dieta de 1945 y su solución con el símplex, en inglés
- [Wikipedia, «Programación lineal»](https://es.wikipedia.org/wiki/Programaci%C3%B3n_lineal) · una introducción en castellano
- [Documentación de PuLP](https://coin-or.github.io/pulp/) · la biblioteca de modelado que usan las prácticas del curso, en inglés
- [Documentación de linprog de SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · la función de SciPy para programas lineales, en inglés
