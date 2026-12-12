---
titulo: "Dualidad y análisis de sensibilidad"
curso: "Investigación de operaciones"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Dualidad y análisis de sensibilidad

*Al final del símplex, la fila del objetivo del plan de armado trae dos números que nadie pidió: 10 y 20. Son lo que vale una hora más de armado y una hora más de muelle para la distribuidora, y salen gratis, como subproducto. Detrás hay una idea que Dantzig y von Neumann reconocieron en 1947: todo problema lineal tiene un gemelo, el dual, que en vez de decidir cuánto producir pone precio a lo que se consume, y los dos tienen el mismo óptimo. Este capítulo construye el gemelo, demuestra que sus valores coinciden y usa los precios para contestar las preguntas que importan después de resolver: cuánto vale un recurso, hasta dónde puede cambiar un dato sin cambiar el plan y cómo se corrige la respuesta cuando llega una restricción nueva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema dual: cómo se construye y qué significa económicamente

El plan semanal de armado de la distribuidora, que ya se resolvió en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html), pregunta cuántos palés de cada caja armar. Es el problema **primal** (*primal problem*), el original:

$$
\max\ z = 40x_1 + 30x_2 \quad \text{con} \quad 2x_1 + x_2 \le 100,\quad x_1 + x_2 \le 80,\quad x_1 \le 40,\quad x \ge 0.
$$

Hay otra pregunta, la del que mira desde afuera. Un contratista quiere **comprarle** a la distribuidora todos sus recursos de la semana: las 100 horas-persona de armado, las 80 horas de muelle y los 40 palés de demanda de Caja Hogar que el mercado le permite. Ofrece un precio por unidad de cada recurso: $y_1$ USD por hora de armado, $y_2$ por hora de muelle y $y_3$ por palé de demanda. Quiere gastar lo menos posible, y para que la distribuidora acepte debe cumplirse una condición: por cada palé de Caja Hogar que dejaría de armar, el contratista tiene que pagar por los recursos que ese palé consume (2 horas de armado, 1 de muelle y 1 palé de demanda) al menos lo que la distribuidora ganaría con él (40 USD). Lo mismo con la Caja Negocio (1 hora de armado y 1 de muelle, 30 USD). Si no, a la distribuidora le conviene armar y no vender. Esa es la pregunta del **dual** (*dual problem*, el problema espejo del original):

$$
\min\ w = 100y_1 + 80y_2 + 40y_3 \quad \text{con} \quad 2y_1 + y_2 + y_3 \ge 40,\quad y_1 + y_2 \ge 30,\quad y \ge 0.
$$

> **Imagínalo así.** Una panadería tiene harina para hacer pan y para hacer pasteles. El dueño decide cuánto hornear de cada uno (el problema original). Un inversionista le ofrece comprar toda la harina y el horno en vez de hornear: para que el dueño acepte, el precio que le pague por la harina y las horas de horno que gasta un pan tiene que ser por lo menos lo que el dueño ganaría con ese pan, y lo mismo con el pastel. El inversionista busca el precio más bajo que aun así convenza. Cuando el dueño ya hornea lo mejor posible, esos dos problemas, hornear y vender los recursos, valen exactamente lo mismo.

Los dos problemas usan los mismos números, leídos de otra manera: las filas de la matriz del primal son las columnas del dual.

*Diagrama: **El primal y su dual.** A la izquierda, el primal: cuánto armar de cada caja con tres restricciones de colores (armado, muelle y demanda). A la derecha, su dual: tres precios con los mismos colores, uno por recurso, y una restricción por producto. Las flechas unen cada restricción del primal con su variable dual. Abajo, las reglas: una restricción ≤ da una variable ≥ 0; una variable ≥ 0 da una restricción ≥; los coeficientes del objetivo y los lados derechos intercambian su lugar; maximizar pasa a minimizar.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-diagrama-1))

El pasaje es mecánico. Escribiendo el primal en la forma $\max\ c^\top x$ con $Ax \le b$ y $x \ge 0$, su dual es $\min\ b^\top y$ con $A^\top y \ge c$ y $y \ge 0$. Una variable de decisión del dual por cada restricción del primal, y una restricción del dual por cada variable del primal. Cuando el primal tiene otras formas, la traducción es:

| Primal (maximizar) | Dual (minimizar) |
|---|---|
| restricción $\le$ | variable $y_i \ge 0$ |
| restricción $\ge$ | variable $y_i \le 0$ |
| restricción $=$ | variable $y_i$ libre |
| variable $x_j \ge 0$ | restricción $\ge$ |
| variable $x_j \le 0$ | restricción $\le$ |
| variable $x_j$ libre | restricción $=$ |

Una regla de bolsillo: el dual del dual es el primal, de modo que no importa cuál de los dos se llame «el original».

¿Qué significan los precios? Cada $y_i$ está en unidades de objetivo por unidad de recurso: $y_1$ son dólares por hora-persona de armado; $y_2$, dólares por hora de muelle; $y_3$, dólares por palé de demanda. Las restricciones del dual dicen: «el valor de los recursos que gasta un palé no puede ser menor que su ganancia». Y el objetivo $w = 100y_1 + 80y_2 + 40y_3$ es lo que costaría comprar todos los recursos. El óptimo del dual para el plan de armado es

$$
y_1 = 10,\quad y_2 = 20,\quad y_3 = 0,\quad w = 100 \cdot 10 + 80 \cdot 20 + 40 \cdot 0 = 2.600,
$$

y cumple las dos restricciones con igualdad: $2 \cdot 10 + 20 + 0 = 40$ y $10 + 20 = 30$. El precio de la demanda es cero: sobran 20 palés de demanda, y un recurso que sobra no tiene valor para quien lo compra. Los tres números ya estaban en la fila $z$ de la última tabla del capítulo 3, bajo las holguras.

## Dualidad débil y dualidad fuerte (con demostración)

El primal y el dual no son dos problemas independientes: cada uno acota al otro. Eso es la **dualidad débil** (*weak duality*); cuando las dos cotas se encuentran, es la **dualidad fuerte** (*strong duality*).

**Teorema 4.1** (dualidad débil). Sea $x$ una solución factible del primal ($Ax \le b$, $x \ge 0$) y sea $y$ una solución factible del dual ($A^\top y \ge c$, $y \ge 0$). Entonces $c^\top x \le b^\top y$.

**Demostración · [Teorema 4.1](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#c4-debil).** Como $x \ge 0$ y $A^\top y \ge c$, multiplicar la segunda desigualdad por $x$ conserva el sentido: $c^\top x \le (A^\top y)^\top x = y^\top A x$. Como $y \ge 0$ y $Ax \le b$, multiplicar por $y$ también lo conserva: $y^\top A x \le y^\top b$. Encadenando, $c^\top x \le y^\top A x \le b^\top y$. $\blacksquare$

∎

Con el plan de armado: cualquier plan factible gana a lo sumo lo que paga cualquier juego de precios factible. El plan $(40, 0)$ gana 1.600 y los precios $(0, 40, 0)$ cuestan 3.200: $1.600 \le 3.200$. La figura pone en una sola recta los valores de planes factibles (que son cotas inferiores del óptimo) y los de precios factibles (cotas superiores).

*Diagrama: **Dos cotas que se encuentran.** Una recta de 0 a 3.400 USD. Arriba, los planes factibles del primal: (0, 0) con 0, (40, 0) con 1.600, (40, 20) con 2.200, (0, 80) con 2.400 y el óptimo (20, 60) con 2.600. Abajo, los precios factibles del dual: (0, 40, 0) con 3.200, (30, 0, 0) con 3.000, (0, 30, 10) con 2.800 y el óptimo (10, 20, 0) con 2.600. Todo valor de arriba queda a la izquierda de todo valor de abajo (dualidad débil) y los dos óptimos coinciden (dualidad fuerte).* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-diagrama-2))

La dualidad débil da, sin más, tres consecuencias útiles:

- **Prueba de optimalidad.** Si hay un $x$ factible del primal y un $y$ factible del dual con $c^\top x = b^\top y$, los dos son óptimos: ninguno se puede mejorar sin pasar al valor del otro. Es un certificado: con 2.600 de un lado y 2.600 del otro, nadie tiene que creerle al solucionador.
- **Cotas.** Cada plan factible es una cota inferior del óptimo y cada precio factible, una cota superior. En los métodos del capítulo 6, cada relajación da una cota que se usa para podar.
- **Qué se puede esperar.** Si el primal es **no acotado** (*unbounded*), no existe $y$ factible: el dual es infactible (si existiera, todos los valores del primal estarían acotados por $b^\top y$). Y a la inversa.

Eso deja cuatro casos posibles para un par primal y dual: los dos tienen óptimo (y por el teorema siguiente, el mismo); el primal es no acotado y el dual infactible; el dual es no acotado y el primal infactible; o los dos son infactibles. Lo notable es lo que no ocurre: nunca hay un óptimo de un lado y ninguno del otro.

**Teorema 4.2** (dualidad fuerte). Si el primal $\max\{c^\top x : Ax \le b,\ x \ge 0\}$ tiene solución óptima, el dual también la tiene y los dos valores óptimos son iguales: $\max c^\top x = \min b^\top y$.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#c4-fuerte).** Se supone $b \ge 0$, de modo que la base de las holguras es factible y no hace falta la fase 1 (con ella, el argumento es el mismo). Se escribe el primal con una holgura por restricción, $Ax + s = b$, y se resuelve con el símplex con la regla de Bland, que termina en un número finito de pasos (capítulo 3). Como el primal tiene óptimo, termina en una base $B$ óptima: todos los costos reducidos son no negativos. Sea $y^\top = c_B^\top B^{-1}$. Los costos reducidos son:

- Para cada variable de decisión $x_j$: $d_j = y^\top a_j - c_j \ge 0$, es decir, $(A^\top y)_j \ge c_j$. Es la restricción $j$ del dual.
- Para cada holgura $s_i$ (costo 0 y columna $e_i$): $d_{s_i} = y^\top e_i - 0 = y_i \ge 0$. Es la no negatividad de $y_i$.

Así, $y$ es una solución factible del dual. Su valor es $b^\top y = c_B^\top B^{-1} b = c_B^\top x_B = c^\top x$, el valor del óptimo del primal. Por dualidad débil, ningún $y'$ factible puede costar menos que $c^\top x$ (el valor de una solución factible del primal), así que $y$ es óptimo y $\min b^\top y = \max c^\top x$. $\blacksquare$

∎

Dos lecturas de la demostración. Primero, que **el dual se resuelve gratis**: los precios sombra son los costos reducidos de las holguras en la tabla final del símplex, y están ahí como subproducto. Con el plan de armado, la última tabla del capítulo 3 tiene $10$, $20$ y $0$ bajo $s_1$, $s_2$ y $s_3$, y $z = 2.600 = w$. Segundo, que el teorema vale para todas las formas del primal: una igualdad es dos desigualdades y una variable libre es la diferencia de dos no negativas, así que la tabla de equivalencias de arriba es suficiente.

> **Laboratorio interactivo: Primal y dual lado a lado: sigue cómo se acercan sus objetivos en cada pivote hasta encontrarse**
>
> Elige un camino del primal (Dantzig: 3 pivotes; mayor mejora: 2) y un punto de partida del dual (por ejemplo (30, 0, 0) con w = 3.000), y pulsa «Hacer un pivote en cada lado». A la izquierda, el símplex primal mantiene el plan factible y sube z de 0 a 1.600, 2.200 y 2.600; a la derecha, el símplex dual mantiene los precios factibles y baja w de 3.000 a 2.600 en un pivote. La recta numérica muestra la brecha entre la cota superior y la inferior, y el polígono, los puntos fuera de él que visita el dual.
>
> Cada base tiene un par de soluciones, el punto x (variables y holguras) y los precios y (la fila z bajo las holguras), y siempre z = w. El símplex primal mantiene x factible (cota inferior) y busca que y lo sea; el símplex dual hace lo contrario: mantiene y factible (cota superior) y busca que x lo sea. El óptimo es la base donde las dos cosas ocurren a la vez, y ahí las cotas se tocan en 2.600.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-lab-2

## Holgura complementaria: leer la solución del dual en la del primal

La demostración de la dualidad débil tenía dos desigualdades en cadena. En el óptimo, las dos se vuelven igualdades, y eso obliga a que ciertos productos valgan cero. Es la **holgura complementaria** (*complementary slackness*).

**Teorema 4.3** (holgura complementaria). Sean $x$ y $y$ soluciones factibles del primal y del dual. Son óptimas las dos si y solo si

$$
x_j \cdot \bigl((A^\top y)_j - c_j\bigr) = 0 \ \text{ para todo } j \qquad \text{y} \qquad y_i \cdot \bigl(b_i - (Ax)_i\bigr) = 0 \ \text{ para todo } i.
$$

**Demostración · [Teorema 4.3](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#c4-holgura).** Se retoma la cadena de la dualidad débil escribiendo las dos diferencias: $b^\top y - c^\top x = \bigl[y^\top b - y^\top A x\bigr] + \bigl[y^\top A x - c^\top x\bigr] = y^\top(b - Ax) + (A^\top y - c)^\top x$. Los dos sumandos son sumas de productos de números no negativos ($y \ge 0$ con $b - Ax \ge 0$; $A^\top y - c \ge 0$ con $x \ge 0$), así que cada uno es $\ge 0$. La diferencia $b^\top y - c^\top x$ es cero si y solo si los dos sumandos son cero, y una suma de términos no negativos es cero solo si cada término lo es: son las condiciones del enunciado. Y por la dualidad débil y fuerte, el par es óptimo si y solo si $b^\top y = c^\top x$. $\blacksquare$

∎

En palabras: **si una variable es positiva, su restricción del otro lado es exacta; si una restricción sobra, su precio es cero.** Con el plan de armado, la figura lista los cinco pares.

*Diagrama: **Los cinco pares de la holgura complementaria.** A la izquierda, las cantidades del primal; a la derecha, las del dual que les corresponden. En verde, lo positivo; en naranja, lo cero. x₁ = 20 y x₂ = 60 son positivas, así que las dos restricciones del dual se cumplen con igualdad; las holguras del armado y del muelle valen cero, así que sus precios pueden ser positivos (10 y 20); la demanda de Caja Hogar tiene holgura 20, y su precio sombra tiene que ser 0.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-diagrama-3))

Se usa de dos maneras. **Leer el dual a partir del primal:** como $x_1 = 20 > 0$ y $x_2 = 60 > 0$, las dos restricciones del dual son igualdades, $2y_1 + y_2 + y_3 = 40$ y $y_1 + y_2 = 30$; como la demanda sobra ($s_3 = 20 > 0$), $y_3 = 0$. Sustituyendo, $y_1 = 10$ y $y_2 = 20$, sin resolver otro problema. **Verificar un plan sin resolver nada:** la gerencia propone el plan $(40, 20)$, que es factible y rinde 2.200. Las holguras son $s_1 = 0$, $s_2 = 20$ y $s_3 = 0$; como $s_2 > 0$, $y_2 = 0$; como $x_1, x_2 > 0$, las dos restricciones del dual son iguales: $2y_1 + y_3 = 40$ y $y_1 = 30$, lo que da $y_3 = -20 < 0$, que no es factible. Es la prueba de que $(40, 20)$ no es óptimo: no hay unos precios que lo certifiquen (el símplex del capítulo 3 lo mejoraba un pivote más).

## Precios sombra: cuánto vale una hora más de muelle o un camión más

El **precio sombra** (*shadow price*) de una restricción es cuánto cambia el valor óptimo del objetivo si su lado derecho aumenta en una unidad. El teorema de la dualidad fuerte da la razón: $z^\star = w^\star = b^\top y^\star$, así que $\partial z^\star / \partial b_i = y_i^\star$ mientras la base óptima no cambie. Para el plan de armado:

| Restricción | Precio sombra | Unidad | Lectura |
|---|---|---|---|
| armado | 10 | USD por hora-persona | cada hora de armado extra sube la ganancia en 10 USD |
| muelle | 20 | USD por hora de muelle | cada hora de muelle extra sube la ganancia en 20 USD |
| demanda de Caja Hogar | 0 | USD por palé | un palé más de demanda no sube nada: ya sobran 20 |

Se comprueba resolviendo de nuevo: con 101 horas de armado el óptimo es 2.610 (+10) y con 81 horas de muelle, 2.620 (+20). Es un límite de decisión: **no vale la pena pagar por una hora de muelle más que 20 USD ni por una de armado más que 10**. Supón que la distribuidora puede contratar horas extra de muelle a 15 USD: conviene (ganan 20, pagan 15); a 25 USD, no.

El mismo vector $y$ sirve para valorar un **producto nuevo** sin resolver todo de nuevo. Supón que el equipo de ventas propone una Caja Premium con ganancia 45 USD por palé, que consume 3 horas de armado y 1 de muelle. Los recursos que gasta valen, a precios sombra, $3 \cdot 10 + 1 \cdot 20 = 50$ USD. Como $45 < 50$, el producto vale menos que los recursos que le quita al plan actual: no conviene: su costo reducido, $y^\top a - c = 50 - 45 = 5$, es positivo (cada palé que se arme baja $z$ en 5 USD). Con ganancia 55 el costo reducido es $-5$ y sí conviene: el óptimo pasa a $(0, 70)$ con 10 palés de Premium, $z = 2.650$ (se verifica con el solucionador). Es la misma prueba de optimalidad del símplex, ahora leída con precios.

*Diagrama: **El valor óptimo y el precio sombra del muelle según las horas disponibles.** Con el armado en 100 horas y la demanda en 40 palés. Arriba, z en función de las horas de muelle: una línea quebrada con pendientes 40, 30, 20 y 0, y los quiebres en 40, 60 y 100 horas; el punto grande es el plan actual (80 horas, z = 2.600). Abajo, el precio sombra, que es la pendiente de la curva de arriba: 40, 30, 20 y 0 USD por hora, constante en cada tramo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-diagrama-4))

El precio sombra no es una constante: es la pendiente de una curva que cambia de pendiente, y cada cambio de pendiente es un cambio de plan. Con el muelle, el precio es 40 USD por hora hasta 40 horas (solo se arma Caja Hogar), 30 con 40 a 60 horas, 20 con 60 a 100 horas (el tramo del plan actual) y 0 desde 100 horas: pasada esa cantidad, el muelle sobra. Con el armado, el precio es 30 USD por hora hasta 80 horas, 10 con 80 a 120 horas y 0 desde 120. Un precio sombra solo vale **dentro de su rango**, y de ahí viene la sección siguiente.

### Práctica (en la terminal): Lee los precios sombra del plan de armado con PuLP 4 y compáralos con el dual

Vas a resolver el plan con PuLP 4 (que usa HiGHS) y a leer el precio sombra de cada restricción en su atributo `pi`; después vas a resolver el dual escrito a mano con `linprog` y a comparar los dos óptimos. Guarda el programa como `dual_armado.py`; solo hace cuentas e imprime.

```
import pulp
from scipy.optimize import linprog

# El primal con PuLP 4 y HiGHS: el precio sombra de cada restricción es su atributo pi
prob = pulp.LpProblem("plan_armado", pulp.LpMaximize)
x1 = prob.add_variable("x1", lowBound=0)
x2 = prob.add_variable("x2", lowBound=0)
prob += 40 * x1 + 30 * x2
prob += (2 * x1 + x2 <= 100, "armado")
prob += (x1 + x2 <= 80, "muelle")
prob += (x1 <= 40, "demanda")
prob.solve(pulp.HiGHS(msg=False))
print("primal: x1 =", x1.value(), " x2 =", x2.value(), " z =", prob.objective.value())
for r in prob.constraints():
    print(f"  {r.name:8s} precio sombra {r.pi + 0.0:5.1f}   holgura {r.slack + 0.0:5.1f}")

# El dual, escrito a mano: min 100 y1 + 80 y2 + 40 y3 con 2 y1 + y2 + y3 >= 40 y y1 + y2 >= 30
# (las desigualdades >= se pasan a <= cambiando el signo)
d = linprog([100, 80, 40], A_ub=[[-2, -1, -1], [-1, -1, 0]], b_ub=[-40, -30], method="highs")
print("dual:   y =", d.x, " w =", d.fun)
print("w - z =", d.fun - prob.objective.value())
```

```
# Windows (PowerShell)
mkdir operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install scipy pulp highspy
python dual_armado.py

# macOS y Linux
mkdir operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install scipy pulp highspy
python dual_armado.py
```

1. Si ya tienes la carpeta `operaciones` y su entorno virtual del capítulo anterior, entra a ella, actívalo e instala solo `pulp` y `highspy`.
2. Ejecuta el programa y anota los tres precios sombra.
3. Cambia `muelle` a `x1 + x2 <= 81` y vuelve a correrlo. Mira cuánto sube `z`.
4. Cambia la ganancia de `x2` de 30 a 31 y mira qué pasa con `x1`, `x2` y `z`.

**Qué observar:** que el primal da `x1 = 20`, `x2 = 60` y `z = 2600`, que los precios sombra son 10, 20 y 0, que el dual da `y = (10, 20, 0)` con `w = 2600` y que `w - z` es cero: es la dualidad fuerte con números. En el paso 3, `z` sube 20 (a 2620): el precio sombra del muelle. En el paso 4, el plan no cambia (31 está dentro del rango de optimalidad de $c_2$, de 20 a 40) y `z` sube 60: los palés de Caja Negocio por la unidad de ganancia.

## Rangos de optimalidad y de factibilidad: hasta dónde puede cambiar un dato sin cambiar la base

El plan óptimo no cambia si los datos se mueven poco. El **análisis de sensibilidad** (*sensitivity analysis*) mide qué es poco, con dos clases de rangos. Los dos salen de la tabla final, con la base $\{x_1, x_2, s_3\}$ y su inversa

$$
B^{-1} = \begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & 0 \\ -1 & 1 & 1 \end{pmatrix}
$$

(sus columnas corresponden al armado, el muelle y la demanda; sus filas, a $x_1$, $x_2$ y $s_3$). Con ella, $x_B = B^{-1} b = (20, 60, 20)$ y $y^\top = c_B^\top B^{-1} = (10, 20, 0)$.

**Rango de optimalidad** (*optimality range*) de un coeficiente de la función objetivo: cuánto puede cambiar $c_j$ sin que la base óptima deje de serlo. La base sigue óptima mientras los costos reducidos sigan $\ge 0$; si $c_1$ y $c_2$ son variables, $y = (c_1 - c_2,\ 2c_2 - c_1,\ 0)$, y las dos condiciones $y_1 \ge 0$ y $y_2 \ge 0$ dan

$$
c_2 \le c_1 \le 2\,c_2.
$$

Con $c_2 = 30$ fija, $c_1$ puede ir de **30 a 60** (hoy 40); con $c_1 = 40$ fija, $c_2$ puede ir de **20 a 40** (hoy 30). Geométricamente: la recta de ganancia $c_1 x_1 + c_2 x_2 = z$ tiene pendiente $-c_1/c_2$, y el vértice $(20, 60)$ es el óptimo mientras esa pendiente esté entre la del muelle ($-1$) y la del armado ($-2$). Si $c_1$ pasa de 60, la recta se hace tan empinada que el óptimo salta a $(40, 20)$; si baja de 30, salta a $(0, 80)$.

*Diagrama: **Rangos de optimalidad.** A la izquierda, el polígono con los tres vértices que pueden ser óptimo: (0, 80) en la recta del muelle, (20, 60) en el cruce del armado y el muelle, y (40, 20) en la recta del armado. A la derecha, dos barras: con c₂ = 30, el plan (20, 60) es óptimo si c₁ está entre 30 y 60 (hoy 40); con c₁ = 40, si c₂ está entre 20 y 40 (hoy 30). Fuera de esos intervalos, el óptimo salta al vértice vecino.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-diagrama-5))

Dentro del rango el plan es el mismo, pero $z$ sí cambia: si $c_1$ sube de 40 a 45, $z$ pasa de 2.600 a 2.700 (cada USD de $c_1$ vale los 20 palés de $x_1$).

**Rango de factibilidad** (*feasibility range*) de un lado derecho: cuánto puede cambiar $b_i$ sin que la base deje de ser factible, es decir, sin que alguna variable básica se vuelva negativa. Si $b_i$ cambia en $\Delta$, $x_B$ cambia en $\Delta$ por la columna $i$ de $B^{-1}$, y el rango es donde $x_B \ge 0$:

- **Armado:** $x_B = (20 + \Delta,\ 60 - \Delta,\ 20 - \Delta) \ge 0$ si $-20 \le \Delta \le 20$: el armado puede ir de **80 a 120** horas.
- **Muelle:** $x_B = (20 - \Delta,\ 60 + 2\Delta,\ 20 + \Delta) \ge 0$ si $-20 \le \Delta \le 20$: el muelle, de **60 a 100** horas.
- **Demanda de Caja Hogar:** $x_B = (20,\ 60,\ 20 + \Delta) \ge 0$ si $\Delta \ge -20$: la demanda, **desde 20** palés, sin límite superior.

Dentro de esos rangos, la base no cambia y el precio sombra se mantiene (10, 20 y 0). Fuera, cambia la base y con ella el precio: el del muelle pasa de 20 a 30 si baja de 60 horas y a 0 si sube de 100. Los quiebres de esos rangos son los de la figura de la sección anterior, y se ven moviendo el recurso en el laboratorio.

Los rangos valen para un cambio a la vez. Si se mueven varios datos juntos, una regla suficiente (no necesaria) es la **regla del 100 %** (*100 % rule*): se calcula, para cada dato, qué fracción de su cambio permitido se usa, y si las fracciones suman a lo sumo 1, la base sigue óptima.

Los solucionadores entregan todo esto de fábrica. El «Informe de sensibilidad» del Solver de Excel y los atributos de sensibilidad de Gurobi (`Pi`, `SARHSLow`, `SARHSUp`, `SAObjLow`, `SAObjUp`) dan, por restricción, el precio sombra y cuánto se puede subir o bajar el lado derecho, y, por variable, el costo reducido y el rango de su coeficiente.

> **Laboratorio interactivo: Mueve la capacidad de un recurso y mira el precio sombra: constante dentro del rango, salto al salir de él**
>
> Elige el muelle y arrastra las horas: de 60 a 100 el precio sombra es 20 USD por hora y la curva de z es una recta; en 60 y en 100 el precio salta (a 30 y a 0). Con 80 horas: plan (20, 60), z = 2.600. Elige el armado (rango de 80 a 120, precio 10) y la demanda (precio 0 desde 20 palés) y compara en qué valores cambia el plan.
>
> Mueve la capacidad y mira la curva de arriba: es una línea quebrada, y su pendiente en cada tramo es el precio sombra. Dentro de un tramo el precio no cambia aunque cambie el plan; en cada quiebre, la base óptima cambia y el precio salta. Con los valores de hoy, el muelle (80 h) está en el tramo de 60 a 100 h con 20 USD por hora; el armado (100 h), en el de 80 a 120 h con 10 USD por hora; la demanda (40), en el tramo desde 20 palés, con precio 0.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-lab-1

### Práctica (en la terminal): Recorre el muelle de 0 a 120 horas y busca dónde cambia el precio sombra

Con la carpeta `operaciones` y su entorno virtual de la práctica anterior, guarda este programa como `tramos_muelle.py`. Resuelve el plan 13 veces, con distintas horas de muelle, e imprime la ganancia óptima y el precio sombra de cada una.

```
from scipy.optimize import linprog

A = [[2, 1], [1, 1], [1, 0]]
print("muelle (h)   z (USD)   precio sombra (USD/h)")
for horas in range(0, 121, 10):
    r = linprog([-40, -30], A_ub=A, b_ub=[100, horas, 40], method="highs")
    print(f"{horas:10d} {-r.fun + 0.0:9.0f} {-r.ineqlin.marginals[1]:12.0f}")
```

```
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
python tramos_muelle.py

# macOS y Linux
source .venv/bin/activate
python tramos_muelle.py
```

1. Ejecuta el programa y mira en qué filas cambia la columna del precio sombra.
2. Cambia el `range` a pasos de 5 y mira cuántas filas más cambian: no aparecen tramos nuevos.
3. Cambia el armado de 100 a 120 (`b_ub=[120, horas, 40]`) y busca los nuevos quiebres.

**Qué observar:** que el precio sombra del muelle es 40 con 0 a 30 horas, 30 con 40 a 60, 20 con 70 a 100 y 0 con 110 y 120. En los quiebres (40, 60 y 100 horas) el precio sombra depende del lado: la curva de $z$ tiene dos pendientes distintas, 40 y 30 en las 40 horas, 30 y 20 en las 60 y 20 y 0 en las 100. `linprog` devuelve una de las dos: en 40 horas la de la derecha (30) y en 60 y 100 la de la izquierda (30 y 20). Por eso la columna da 30, 30 y 20 en esos tres valores, y no 20 y 0 en 60 y 100, que es el precio de la derecha y el que muestra el laboratorio. Los quiebres son los extremos de los rangos del capítulo (60 y 100), más el de 40, donde cambia la pendiente por la demanda. Con 120 de armado los quiebres se mueven: el rango del muelle depende de los demás datos.

## El símplex dual y agregar una restricción después de resolver

Hay un tercer uso de la dualidad, el más práctico. El símplex del capítulo 3 parte de una base **factible** para el primal y busca que los costos reducidos se vuelvan no negativos (que la base sea **factible para el dual**). El **símplex dual** (*dual simplex*) hace el camino contrario: parte de una base cuyos costos reducidos ya son no negativos pero en la que algún $x_B$ es negativo, y mantiene los costos reducidos no negativos mientras arregla las negatividades. Son el mismo algoritmo, visto desde el problema que mantiene su factibilidad. En el laboratorio de la sección 2 se ven los dos moverse a la vez.

El símplex dual tiene un uso insustituible: **reoptimizar** (*reoptimize*, resolver otra vez a partir de la solución anterior) después de un cambio. Cuando se agrega una restricción a un problema ya resuelto, la tabla final sigue teniendo costos reducidos no negativos, que no dependen de las restricciones nuevas, y lo único que puede fallar es que el plan actual la viole. Pasa justo en este momento: un cliente exige que la distribuidora no arme más de **50 palés de Caja Negocio** por semana, $x_2 \le 50$. El plan $(20, 60)$ no la cumple.

*Diagrama: **Reoptimizar con el símplex dual.** Desde el plan óptimo guardado, llega la restricción x₂ ≤ 50 y el plan actual (x₂ = 60) la viola. Se agrega una fila a la tabla final (s₄ vale −10, infactible), pero los costos reducidos siguen siendo no negativos. Sale la fila de s₄; entra s₂, por el menor cociente entre el costo reducido y el coeficiente negativo (20 / 2). Un pivote da el nuevo óptimo: (25, 50) con z = 2.500.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#04-diagrama-6))

Se escribe la restricción con una holgura, $x_2 + s_4 = 50$, y se le resta la fila de $x_2$ de la tabla final (que dice $x_2 - s_1 + 2s_2 = 60$) para que $x_2$ no aparezca: queda $s_1 - 2s_2 + s_4 = -10$. La tabla extendida tiene a $s_4$ como variable básica con valor $-10$: **infactible**, aunque la fila $z$ sigue con $10$, $20$ y $0$.

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $s_4$ | $b$ |
|---|---|---|---|---|---|---|---|
| $x_2$ | 0 | 1 | −1 | 2 | 0 | 0 | 60 |
| $s_3$ | 0 | 0 | −1 | 1 | 1 | 0 | 20 |
| $x_1$ | 1 | 0 | 1 | −1 | 0 | 0 | 20 |
| $s_4$ | 0 | 0 | 1 | −2 | 0 | 1 | −10 |
| $z$ | 0 | 0 | 10 | 20 | 0 | 0 | 2.600 |

La regla del símplex dual es el espejo de la del primal. **Sale** la variable básica más negativa, $s_4$. **Entra** la que tiene el menor cociente $|d_j / a_{rj}|$ entre las columnas con coeficiente **negativo** en esa fila (así los costos reducidos se mantienen $\ge 0$): solo $s_2$ tiene coeficiente negativo, $-2$, con cociente $20/2 = 10$. Un pivote:

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $s_4$ | $b$ |
|---|---|---|---|---|---|---|---|
| $x_2$ | 0 | 1 | 0 | 0 | 0 | 1 | 50 |
| $s_3$ | 0 | 0 | −1/2 | 0 | 1 | 1/2 | 15 |
| $x_1$ | 1 | 0 | 1/2 | 0 | 0 | −1/2 | 25 |
| $s_2$ | 0 | 0 | −1/2 | 1 | 0 | −1/2 | 5 |
| $z$ | 0 | 0 | 20 | 0 | 0 | 10 | 2.500 |

Ahora todos los lados derechos son no negativos y los costos reducidos también: óptimo. El nuevo plan es $(25, 50)$ con $z = 2.500$. Reducir el límite de Caja Negocio costó 100 USD por semana. El 10 de la columna de $s_4$ es el precio sombra del límite nuevo: relajarlo en un palé valdría 10 USD. Y el precio del armado subió de 10 a 20, porque ahora el armado es el único recurso que frena la Caja Hogar.

Por eso los solucionadores de programación entera (capítulo 6) usan el símplex dual en cada nodo del árbol: cada rama agrega una cota a una variable, el nodo anterior ya era óptimo para el dual y se reoptimiza en pocos pivotes.

## El lema de Farkas y la conexión con los juegos de suma cero

Tras la dualidad queda una pregunta de fondo: ¿cómo se **prueba** que un sistema lineal no tiene solución? Para un sistema que sí la tiene, la solución misma es la prueba. Para que no tenga, hay que dar un certificado, y la dualidad lo produce.

**Teorema 4.4** (lema de Farkas (1902)). Sea $A$ una matriz y $b$ un vector. Se cumple exactamente una de las dos afirmaciones: (a) existe $x \ge 0$ con $Ax = b$; (b) existe $y$ con $A^\top y \ge 0$ y $b^\top y < 0$.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html#c4-farkas).** *No pueden cumplirse las dos.* Si $x \ge 0$ cumple $Ax = b$ y $y$ cumple $A^\top y \ge 0$, entonces $b^\top y = (Ax)^\top y = x^\top (A^\top y) \ge 0$, porque es una suma de productos de números no negativos; así $b^\top y < 0$ es imposible.

*Si (a) falla, (b) se cumple.* Considera el problema (P): $\max\{0^\top x : Ax = b,\ x \ge 0\}$ y su dual (D): $\min\{b^\top y : A^\top y \ge 0\}$, con $y$ libre. Si (a) falla, (P) es infactible. (D) es factible: $y = 0$. Si (D) tuviera una solución óptima, por la dualidad fuerte (que vale para todas las formas) (P) también la tendría y sería factible; no lo es, así que (D) no tiene óptimo. Siendo factible, es no acotado inferiormente: existe $y$ factible con $b^\top y < 0$. Es la afirmación (b). $\blacksquare$

∎

Geométricamente, (a) dice que $b$ está en el **cono** (*cone*, todas las combinaciones de las columnas de $A$ con coeficientes no negativos) generado por esas columnas, y (b) dice que hay un **hiperplano separador** (*separating hyperplane*, una recta en el plano o un plano en el espacio) que deja el cono de un lado y a $b$ del otro: Farkas es el teorema del hiperplano separador para conos poliédricos. Su uso práctico es el **certificado de infactibilidad** (*infeasibility certificate*): cuando un solucionador dice «el modelo es infactible», el vector $y$ del enunciado (b) es la prueba que cualquiera puede verificar con una multiplicación. Los solucionadores modernos lo calculan (el «rayo dual» o *Farkas ray*).

El mismo teorema, visto de otro lado, es la teoría de juegos. En un **juego de suma cero** (*zero-sum game*) de dos jugadores, lo que gana uno lo pierde el otro. La fila elige entre las filas de una **matriz de pagos** (*payoff matrix*, la tabla de lo que gana la fila contra cada columna) y la columna entre sus columnas, ambas con probabilidades (estrategias **mixtas**, *mixed strategies*). Con la matriz

$$
\begin{pmatrix} 3 & -1 \\ -2 & 4 \end{pmatrix}
$$

(pagos para el jugador de la fila), la fila busca una mezcla $p = (p_1, p_2)$ que maximice lo mínimo que gana contra cualquier columna: $\max\ v$ con $3p_1 - 2p_2 \ge v$, $-p_1 + 4p_2 \ge v$, $p_1 + p_2 = 1$, $p \ge 0$. Es un problema lineal. La columna busca una mezcla $q$ que minimice lo máximo que pierde: otro problema lineal, y resulta ser **el dual del anterior**. La dualidad fuerte dice que sus valores coinciden, que es el **teorema minimax** (*minimax theorem*) de von Neumann (1928): en todo juego de suma cero hay un valor y estrategias óptimas para los dos. Aquí la fila juega su primera opción con $p = 0{,}6$ y la columna la suya con $q = 0{,}5$, y el valor del juego es $1$: contra cualquier columna la fila gana 1 con $p = (0{,}6;\ 0{,}4)$, y contra cualquier fila la columna pierde 1 con $q = (0{,}5;\ 0{,}5)$. Dantzig contó que von Neumann le explicó la dualidad en 1947 a partir de ese vínculo. El capítulo [Decisiones bajo incertidumbre](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html) usa este juego para tomar decisiones frente a un adversario o a la naturaleza.

> **En la práctica.** **Dónde vive la idea.** Los precios sombra y los rangos son el informe que acompaña a cualquier solución de un modelo lineal grande: la planificación de la producción de una refinería, el despacho de una red eléctrica o la asignación de una flota usan el precio sombra de cada restricción como señal de qué recurso conviene ampliar. En los mercados de energía, el precio de cada nodo de la red sale de las variables duales de un modelo lineal de despacho. El símplex dual es el método que los solucionadores (HiGHS, GLPK (*GNU Linear Programming Kit*), Gurobi y CPLEX (de *C* y *simplex*, de IBM)) usan para reoptimizar después de agregar restricciones, cortes o cotas, y los certificados de Farkas son los que explican por qué un modelo no tiene solución.

## La idea clave

Todo problema lineal tiene un **dual** que pone precio a sus recursos: una variable por restricción y una restricción por variable. Por **dualidad débil**, cada plan factible vale a lo sumo lo que cuesta cada juego de precios factible; por **dualidad fuerte**, si hay óptimo, los dos valores coinciden: en el plan de armado, $z = w = 2.600$ con precios $(10, 20, 0)$. La **holgura complementaria** une los dos: si una variable es positiva, su restricción dual es exacta, y si un recurso sobra, su precio es cero. Los **precios sombra** (10 USD por hora de armado, 20 por hora de muelle, 0 por la demanda) dicen cuánto vale un recurso, pero solo dentro de los **rangos** (armado de 80 a 120, muelle de 60 a 100, demanda desde 20; $c_1$ de 30 a 60 y $c_2$ de 20 a 40); fuera, la base cambia y el precio salta. El **símplex dual** reoptimiza en pocos pivotes cuando llega una restricción nueva, y el **lema de Farkas** da el certificado de que un sistema no tiene solución y se conecta con el minimax de los juegos de suma cero.

## Pruébate

### Pruébate

- **Escribe el dual del problema $\max\ 40x_1 + 30x_2$ con $2x_1 + x_2 \le 100$, $x_1 + x_2 \le 80$, $x_1 \le 40$, $x \ge 0$.**
  Respuesta: $\min\ 100y_1 + 80y_2 + 40y_3$ con $2y_1 + y_2 + y_3 \ge 40$, $y_1 + y_2 \ge 30$ y $y \ge 0$.
- **Un plan factible gana 1.600 y unos precios factibles cuestan 3.000. ¿Qué dice la dualidad débil sobre el óptimo?**
  Respuesta: Que está entre 1.600 y 3.000: el plan es una cota inferior y los precios, una cota superior. (El óptimo real es 2.600.)
- **¿Por qué es suficiente que un $x$ factible y un $y$ factible den el mismo valor para saber que los dos son óptimos?**
  Respuesta: Porque por la dualidad débil ningún plan factible supera el valor de $y$ ni ningún precio factible baja del valor de $x$; con igualdad, ninguno puede mejorarse.
- **En la solución óptima del plan de armado, la holgura de la demanda de Caja Hogar es 20. ¿Qué dice la holgura complementaria de su precio sombra? ¿Y qué dice si el armado y el muelle están llenos?**
  Respuesta: Su precio sombra es 0: un recurso que sobra no vale nada. Si el armado y el muelle están llenos, sus precios pueden ser positivos (y lo son: 10 y 20).
- **¿Cuánto sube el valor óptimo si el muelle pasa de 80 a 90 horas, y cuánto si pasa de 80 a 110?**
  Respuesta: Sube 200 a 2.800 (precio 20 por hora, dentro del rango 60 a 100). De 80 a 110 sale del rango: de 80 a 100 sube 400 (a 3.000) y de 100 a 110 no sube nada, así que se queda en 3.000.
- **¿Qué pasa con el plan óptimo si $c_1$ baja de 40 a 25 y por qué?**
  Respuesta: Sale del rango de optimalidad (30 a 60): la recta de ganancia queda más plana que la del muelle, y el óptimo salta a $(0, 80)$ con $z = 2.400$.
- **¿Qué es la regla del 100 % y por qué es solo una condición suficiente?**
  Respuesta: Si cambian varios datos y las fracciones del cambio permitido suman a lo sumo 1, la base sigue óptima; si suman más, no se sabe.
- **¿Cómo se demuestra el teorema minimax con la dualidad fuerte?**
  Respuesta: Los problemas lineales de la fila y de la columna son duales entre sí, y la dualidad fuerte iguala sus valores.
- **¿Qué es el rayo de Farkas y para qué sirve?**
  Respuesta: Es el vector $y$ de la afirmación (b) de Farkas: la prueba de infactibilidad que entrega el solucionador.
- **¿Por qué el símplex dual es la herramienta natural para agregar una restricción a un problema ya resuelto?**
  Respuesta: Porque agregar la fila no cambia los costos reducidos (la base sigue siendo factible para el dual) y solo puede volver negativo un lado derecho; el símplex dual corrige eso en pocos pivotes sin empezar de cero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la degeneración dual y por qué hace que el precio sombra de una restricción no sea único en un quiebre?
   Pista: busca «dual degeneracy shadow price not unique left right derivative».
2. ¿Qué es la reducción de variables por costo reducido (*reduced cost fixing*) y cómo la usan los solucionadores enteros?
   Pista: busca «reduced cost fixing branch and bound».
3. ¿Qué es la programación paramétrica (*parametric programming*) y cómo recorre todos los tramos del precio sombra sin resolver el modelo una vez por cada valor?
   Pista: busca «parametric linear programming right-hand side ranging».
4. ¿Cómo se analiza la sensibilidad cuando cambia un coeficiente de la matriz $A$ y no solo un costo o un lado derecho?
   Pista: busca «sensitivity analysis change in constraint matrix coefficient linear programming».

## Para saber más

### Para saber más

- [Wikipedia, «Dual linear program»](https://en.wikipedia.org/wiki/Dual_linear_program) · la construcción del dual, la tabla de equivalencias y los teoremas de dualidad, en inglés
- [Wikipedia, «Farkas' lemma»](https://en.wikipedia.org/wiki/Farkas%27_lemma) · enunciados equivalentes y relación con la separación de conos, en inglés
- [Wikipedia, «Shadow price»](https://en.wikipedia.org/wiki/Shadow_price) · el concepto en economía y en programación lineal, en inglés
- [Documentación de PuLP](https://coin-or.github.io/pulp/) · cómo modelar y resolver, y los atributos pi y slack, en inglés
- [Curso 15.053 del MIT, «Optimization Methods in Management Science»](https://ocw.mit.edu/courses/15-053-optimization-methods-in-management-science-spring-2013/) · notas y ejercicios de dualidad y sensibilidad, en inglés
