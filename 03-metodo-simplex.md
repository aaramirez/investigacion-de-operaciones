---
titulo: "El método símplex"
curso: "Investigación de operaciones"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El método símplex

*El plan semanal de armado de la distribuidora tiene cinco vértices y el símplex solo pisa cuatro: sale del origen, sube de arista en arista y se detiene en (20, 60), con 2.600 USD, tras tres pivotes. Es el método que George Dantzig inventó en 1947: no revisa todos los vértices, camina por los vecinos mejorando el objetivo en cada paso. Este capítulo lo convierte en una tabla de números y una regla de cuatro pasos, y muestra cuándo se atasca (la degeneración y los ciclos), cuándo tarda una barbaridad (el cubo de Klee-Minty) y por qué, aun así, sigue siendo el caballo de batalla de los solucionadores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html.

El material de Computación está en proceso de curado: puede tener errores.

## La idea: caminar por las aristas del poliedro hacia arriba

En [Programación lineal: la geometría de la región factible](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) quedó demostrado que, si un problema lineal tiene óptimo, alguno de los vértices del poliedro factible lo alcanza. Eso reduce un problema con infinitas soluciones a uno con un número finito: basta revisar los vértices. Pero finito no es pequeño. Un problema con $m$ restricciones y $n$ variables puede tener hasta $\binom{m+n}{m}$ vértices, y con 50 restricciones y 50 variables son más de $10^{29}$. Hacer una lista de todos y quedarse con el mejor no sirve.

El **método símplex** (*simplex method*), de George Dantzig (1947), evita la lista con una idea sencilla: parte de un vértice, mira sus vecinos (los que se alcanzan caminando por una sola arista) y se muda a uno que mejore el objetivo. Si ningún vecino es mejor, el vértice actual es el óptimo. Funciona porque el poliedro es **convexo** (*convex*): un vértice sin vecinos mejores es mejor que todos, no solo que sus vecinos.

> **Imagínalo así.** Estás en un cerro con niebla y quieres llegar a la cima. No ves el mapa, pero sí puedes tantear alrededor: si algún sendero sube, lo tomas; si todos bajan, estás arriba. En un cerro normal esa regla te deja en una cumbre cualquiera, no necesariamente la más alta. En un poliedro convexo no hay cumbres falsas: cada «cima local» es la cima. Por eso en programación lineal esa regla ingenua da el óptimo de verdad.

Con los datos del plan semanal de armado, $\max z = 40x_1 + 30x_2$ con armado $2x_1 + x_2 \le 100$, muelle $x_1 + x_2 \le 80$ y demanda de Caja Hogar $x_1 \le 40$, el símplex hace esto:

*Diagrama: **El símplex en el polígono del plan de armado.** Los cinco vértices del polígono verde y las tres rectas: armado ①, muelle ② y demanda ③. La recta naranja punteada es la ganancia z = 2.600, que toca el polígono solo en el óptimo. Las flechas gruesas son el camino: del origen (0, 0) a (40, 0), a (40, 20) y a (20, 60), con z = 0, 1.600, 2.200 y 2.600. A la derecha, cada pivote con la variable que entra, la que sale y el cociente. El vértice (0, 80), de círculo vacío, no se visita.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-diagrama-1))

Cada salto es una arista y cada llegada es un vértice mejor que el anterior. Para que una computadora lo haga sin dibujar nada, hay que traducirlo al lenguaje del capítulo 2: un vértice es una **solución básica factible** (*basic feasible solution*). En la forma estándar con una holgura por restricción, el plan tiene cinco variables ($x_1$, $x_2$ y las holguras $s_1$, $s_2$, $s_3$) y tres ecuaciones:

$$
2x_1 + x_2 + s_1 = 100, \qquad x_1 + x_2 + s_2 = 80, \qquad x_1 + s_3 = 40.
$$

Una solución básica deja en cero dos variables (las **no básicas**, *nonbasic*) y despeja las otras tres (las **básicas**, *basic*). El origen es la base $\{s_1, s_2, s_3\}$: $x_1 = x_2 = 0$ y las holguras valen 100, 80 y 40. Moverse a un vértice vecino es cambiar una sola variable de la base: una sale (pasa a valer cero) y otra entra (deja de valer cero). Esa operación se llama **pivote** (*pivot*) y es todo el algoritmo: elegir quién entra, quién sale y actualizar los números.

*Diagrama: **El ciclo del símplex.** Cinco pasos: preparar la forma estándar con las holguras como base; preguntar si algún costo reducido es negativo (si no, parar: óptimo); elegir la variable que entra; elegir la que sale con el cociente mínimo (si ninguna fila tiene coeficiente positivo, el problema es ilimitado); pivotear y volver a la pregunta. En el plan de armado se dan tres vueltas completas y una cuarta que solo pregunta.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-diagrama-2))

## La tabla símplex: variables básicas, costos reducidos y la prueba de optimalidad

La **tabla símplex** (*simplex tableau*) es una hoja con todo lo que el algoritmo necesita: una fila por restricción, una columna por variable y una columna final con el lado derecho $b$. Cada fila dice cuánto vale su variable básica ($x_B = b$ cuando las no básicas valen cero), y la última fila, la del objetivo, dice si conviene cambiar la base.

Esta es la tabla del origen. Las filas llevan el nombre de la variable básica de cada una:

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $b$ |
|---|---|---|---|---|---|---|
| $s_1$ | 2 | 1 | 1 | 0 | 0 | 100 |
| $s_2$ | 1 | 1 | 0 | 1 | 0 | 80 |
| $s_3$ | 1 | 0 | 0 | 0 | 1 | 40 |
| $z$ | −40 | −30 | 0 | 0 | 0 | 0 |

Las tres primeras filas son las ecuaciones de arriba; las columnas de las básicas ($s_1$, $s_2$, $s_3$) forman una matriz identidad, que es lo que hace que la base se lea de un vistazo. La fila $z$ escribe el objetivo como $z - 40x_1 - 30x_2 = 0$: los números $-40$ y $-30$ son los **costos reducidos** (*reduced costs*) del problema de maximizar con esta convención, que es la de la mayoría de los textos de cómputo (otros usan el signo contrario; lo que importa es leerlo igual en todo el cálculo).

¿Qué dice un costo reducido? Cuánto cambia $z$ por cada unidad que entre esa variable, con las demás no básicas en cero y las básicas ajustándose para que se sigan cumpliendo las ecuaciones. Un costo de $-40$ en $x_1$ significa: «cada palé de Caja Hogar que se arme sube $z$ en 40 USD». Si es negativo, la variable mejora el objetivo; si es positivo, lo empeora; si es cero, lo deja igual.

De ahí sale la **prueba de optimalidad** (*optimality test*): si **todos** los costos reducidos son mayores o iguales a cero, ninguna variable puede mejorar el objetivo y la base actual es óptima. Si alguno es negativo, entrar esa variable lo mejora, al menos mientras no choque con una restricción. Dos detalles que conviene fijar:

- El valor de $z$ está en la esquina de la fila $z$: es 0 en el origen. Cada pivote lo actualiza solo.
- Las columnas de las holguras en la fila $z$ guardarán, al final, los **precios sombra** (*shadow prices*): ahí aparecerán 10, 20 y 0 (se explican en el capítulo 4).

**Teorema 3.1** (prueba de optimalidad). Sea $B$ una base factible de $\max\{c^\top x : Ax = b,\ x \ge 0\}$ y sea $d_j = c_B^\top B^{-1} a_j - c_j$ el costo reducido de la variable $j$ (cero para las básicas). Si $d_j \ge 0$ para todo $j$, la solución básica de $B$ es óptima.

**Demostración · [Teorema 3.1](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#c3-optimalidad).** Sea $x$ cualquier solución factible. Con $y^\top = c_B^\top B^{-1}$ se tiene $c^\top x = \sum_j c_j x_j = \sum_j (y^\top a_j - d_j)\,x_j = y^\top A x - d^\top x = y^\top b - d^\top x$, porque $Ax = b$. Como $d \ge 0$ y $x \ge 0$, resulta $c^\top x \le y^\top b$. Para la solución básica de $B$ las variables no básicas valen cero y las básicas tienen $d_j = 0$, así que $d^\top x = 0$ y $c^\top x = y^\top b$. Ninguna solución factible supera ese valor. $\blacksquare$

∎

Dos cosas se ganan de paso. La primera: $y^\top b$ es una cota superior para todos los planes factibles, igual que lo será el **dual** (*dual problem*, un problema espejo del original) en el capítulo 4 (aquí $y$ ya tiene nombre: es el vector de precios). La segunda: la prueba usa el vector $y = c_B^\top B^{-1}$, que se lee en las columnas de las holguras de la fila $z$ y que, al terminar, resulta ser la solución del problema dual.

## El pivoteo: quién entra, quién sale y la prueba del cociente mínimo

Un pivote tiene tres decisiones y una operación.

**Quién entra.** Cualquier variable con costo reducido negativo mejora el objetivo. La regla de **Dantzig** (*Dantzig's rule*, «del mayor costo reducido») elige la más negativa. Otras reglas existen: la de **Bland** (*Bland's rule*), que elige la de menor índice y veremos en la sección 5, y la de **mayor mejora** (*greatest improvement*), que calcula cuánto subiría $z$ con cada candidata y elige la de más ganancia.

**Quién sale.** Al entrar, la variable crece desde cero; las básicas cambian a medida que crece, y el crecimiento termina cuando la primera básica llega a cero. Esa es la que sale. Se calcula con la **prueba del cociente mínimo** (*minimum ratio test*): para cada fila con coeficiente positivo $a_{ie}$ en la columna de la variable que entra, el cociente $b_i / a_{ie}$ es hasta dónde puede crecer sin que la básica $i$ se vuelva negativa. Sale la fila con el cociente más pequeño. Las filas con coeficiente cero o negativo no limitan: la variable básica se queda igual o crece. Si **ninguna** fila tiene coeficiente positivo, la variable que entra puede crecer sin tope y el problema es **no acotado** (*unbounded*).

**La operación.** El elemento donde se cruzan la columna que entra y la fila que sale se llama **pivote**. Se divide su fila entre el pivote (para que quede un 1) y se resta un múltiplo de ella a todas las demás filas, incluida la $z$, para anular el resto de la columna. Son las mismas operaciones de fila de la eliminación gaussiana del curso de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).

Con el plan de armado:

**Pivote 1.** Los costos reducidos negativos son $-40$ ($x_1$) y $-30$ ($x_2$): con Dantzig entra $x_1$. Los cocientes son $100/2 = 50$, $80/1 = 80$ y $40/1 = 40$: sale $s_3$, con 40. Se resta 2 veces la fila de $s_3$ a la de $s_1$, 1 vez a la de $s_2$, y se suma 40 veces a la fila $z$:

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $b$ |
|---|---|---|---|---|---|---|
| $s_1$ | 0 | 1 | 1 | 0 | −2 | 20 |
| $s_2$ | 0 | 1 | 0 | 1 | −1 | 40 |
| $x_1$ | 1 | 0 | 0 | 0 | 1 | 40 |
| $z$ | 0 | −30 | 0 | 0 | 40 | 1.600 |

El punto es $(40, 0)$ y $z = 1.600$: es el vértice de la arista de la demanda de Caja Hogar. Falta un costo negativo, $-30$.

**Pivote 2.** Entra $x_2$. Cocientes: $20/1 = 20$ ($s_1$), $40/1 = 40$ ($s_2$); la fila de $x_1$ tiene coeficiente 0 y no cuenta. Sale $s_1$, con 20:

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $b$ |
|---|---|---|---|---|---|---|
| $x_2$ | 0 | 1 | 1 | 0 | −2 | 20 |
| $s_2$ | 0 | 0 | −1 | 1 | 1 | 20 |
| $x_1$ | 1 | 0 | 0 | 0 | 1 | 40 |
| $z$ | 0 | 0 | 30 | 0 | −20 | 2.200 |

Ahora el punto es $(40, 20)$ y $z = 2.200$. Queda un costo negativo: $-20$ en $s_3$.

**Pivote 3.** Entra $s_3$ (la holgura de la demanda: quiere decir que conviene no llegar al tope de demanda, es decir, armar menos Caja Hogar de lo que los clientes piden). Cocientes: $20/1 = 20$ ($s_2$) y $40/1 = 40$ ($x_1$); en la fila de $x_2$ el coeficiente es $-2$, que no limita. Sale $s_2$, con 20:

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $b$ |
|---|---|---|---|---|---|---|
| $x_2$ | 0 | 1 | −1 | 2 | 0 | 60 |
| $s_3$ | 0 | 0 | −1 | 1 | 1 | 20 |
| $x_1$ | 1 | 0 | 1 | −1 | 0 | 20 |
| $z$ | 0 | 0 | 10 | 20 | 0 | 2.600 |

Todos los costos reducidos son mayores o iguales a cero: la base $\{x_2, s_3, x_1\}$ es óptima. El plan es $x_1 = 20$, $x_2 = 60$, $z = 2.600$, y la holgura $s_3 = 20$ dice que la demanda de Caja Hogar sobra en 20 palés; el armado ($s_1 = 0$) y el muelle ($s_2 = 0$) están llenos. Los números $10$ y $20$ de la fila $z$, bajo las holguras del armado y del muelle, son los precios sombra: cada hora de armado más vale 10 USD, y cada hora de muelle, 20 (el capítulo [Dualidad y análisis de sensibilidad](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) explica por qué).

*Diagrama: **Las cuatro tablas del plan de armado.** La tabla del origen y la que resulta de cada pivote, con la celda pivote de cada paso rodeada: la columna de la variable que entra (en rosa) y la fila de la que sale. En cada título, el punto, el valor de z y, debajo, lo que sigue. Se ve cómo la columna de las básicas se mantiene como una identidad y cómo la fila z sube de 0 a 2.600.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-diagrama-3))

Se hicieron tres pivotes con la regla de Dantzig. La de Bland da el mismo camino en este problema. Pero entrar $x_2$ primero habría llegado antes: sale $s_2$ (cociente 80), el punto es $(0, 80)$ con $z = 2.400$; después entra $x_1$, sale $s_1$ (cociente 20) y se llega a $(20, 60)$: **dos pivotes**. El camino cambia con la regla; el resultado, no. El laboratorio siguiente deja probar las dos.

> **Laboratorio interactivo: El símplex paso a paso: la tabla y el polígono lado a lado, con el vértice actual resaltado en cada pivote**
>
> Pulsa «Hacer el siguiente pivote» con la regla de Dantzig: el punto pasa de (0, 0) a (40, 0), (40, 20) y (20, 60), y z de 0 a 1.600, 2.200 y 2.600. Antes de cada pivote mira la columna azul (la que entra), los cocientes b/a de la tabla (el menor, en naranja) y la celda pivote. Cambia a «Mayor mejora» y comprueba que llega en dos pivotes pasando por (0, 80).
>
> Antes de cada pivote la tabla marca la columna que entra (azul), el cociente b/a de cada fila con a > 0 (el menor, en naranja) y la celda pivote. El polígono muestra el vértice al que corresponde la base actual. Con los datos por omisión, Dantzig y Bland hacen tres pivotes (z = 1.600, 2.200 y 2.600); la regla de mayor mejora hace dos: de (0, 0) a (0, 80) y de ahí a (20, 60).
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-lab-1

### Práctica (en la terminal): Resuelve el plan de armado con `scipy.optimize.linprog` y compara con tu tabla final

Vas a crear una carpeta de trabajo con un entorno virtual de Python, instalar SciPy y resolver el modelo de la distribuidora con HiGHS, el solucionador que `linprog` trae por dentro. Guarda este programa como `plan_armado.py`. No toca archivos ni red: hace cuentas e imprime.

```
from scipy.optimize import linprog

c = [-40, -30]                      # linprog minimiza: se cambia el signo para maximizar
A = [[2, 1], [1, 1], [1, 0]]        # armado, muelle, demanda de Caja Hogar
b = [100, 80, 40]
nombres = ["armado", "muelle", "demanda"]

for metodo in ("highs-ds", "highs-ipm"):
    r = linprog(c, A_ub=A, b_ub=b, bounds=[(0, None), (0, None)], method=metodo)
    print(f"{metodo}: x = {r.x.round(2)}, z = {-r.fun:.2f}, iteraciones = {r.nit}")

r = linprog(c, A_ub=A, b_ub=b, bounds=[(0, None), (0, None)], method="highs-ds")
print("x1, x2 =", r.x)
print("z =", -r.fun)
for n, h, p in zip(nombres, r.slack, r.ineqlin.marginals):
    print(f"{n:8s} holgura {h:5.1f}   precio sombra {-p:5.1f}")
```

```
# Windows (PowerShell)
mkdir operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install scipy numpy

# macOS y Linux
mkdir operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install scipy numpy
```

Si ya tienes la carpeta `operaciones` del capítulo 1, no repitas el bloque: entra a ella con `cd operaciones` y activa el entorno con `.venv\Scripts\Activate.ps1` (Windows) o `source .venv/bin/activate` (macOS y Linux).

```
# Windows, macOS y Linux
python plan_armado.py
```

1. Prepara la carpeta y el entorno con el primer bloque (o entra a la que ya tienes), guarda el programa como `plan_armado.py` dentro de la carpeta `operaciones` (con cualquier editor de texto) y ejecútalo con el segundo bloque.
2. Compara `x1, x2` y `z` con la última tabla del capítulo: $x_1 = 20$, $x_2 = 60$, $z = 2.600$.
3. Mira las holguras: 0, 0 y 20. Son las columnas $s_1$, $s_2$ y $s_3$ de la tabla, en el lado derecho: $s_3 = 20$.
4. Mira los «precios sombra»: 10, 20 y 0, la fila $z$ de tu tabla bajo las holguras.

**Qué observar:** que los valores de las variables, el objetivo y las holguras de cada restricción coinciden con los de tu último pivote, y que los precios sombra son los números de la fila $z$ bajo las holguras. El número de iteraciones de `highs-ds` (2 en una corrida con SciPy 1.18) no coincide con tus tres pivotes: HiGHS usa el **símplex dual** (*dual simplex*, que aplica el símplex al problema dual) y simplifica el modelo antes de resolverlo, así que sigue otro camino al mismo vértice. `highs-ipm` es el método de puntos interiores de la sección 7: llega al mismo óptimo sin pasar por vértices.

## Encontrar un primer vértice: el método de dos fases y el de la M grande

El símplex necesita un vértice de partida. En el plan de armado es gratis: todas las restricciones son $\le$ con lado derecho positivo, así que el origen es factible y la base de las holguras sirve. Pero basta una restricción de tipo $\ge$ o de igualdad para que el origen deje de serlo.

Suponga que una cadena de tiendas firma un contrato por **al menos 30 palés de Caja Hogar por semana**: $x_1 \ge 30$. El origen ya no cumple. En la forma estándar la restricción se escribe con una variable de **exceso** (*surplus*) $e_4$ que se resta: $x_1 - e_4 = 30$. Pero $e_4$ no sirve de base: en el origen valdría $-30$, negativa. Falta una variable básica positiva en esa fila.

La salida es agregar una variable **artificial** (*artificial*) $a_1$ que sí cumple ese papel: $x_1 - e_4 + a_1 = 30$, con $a_1 = 30$ en el origen. La base inicial es $\{s_1, s_2, s_3, a_1\}$, que es factible para el problema ampliado. El truco es que $a_1$ no pertenece al modelo real: hay que sacarla de la base y que valga cero. Dos formas de hacerlo.

El **método de dos fases** (*two-phase method*) separa el trabajo:

- **Fase 1.** Se resuelve otro problema, cuyo único objetivo es minimizar la suma de las artificiales, $w = a_1$. Ese problema tiene una base factible a mano y se resuelve con el símplex normal. Si termina con $w = 0$, se encontró un vértice del problema real (la base que quedó, sin artificiales). Si termina con $w > 0$, no hay forma de cumplir todas las restricciones: el modelo es **infactible** (*infeasible*).
- **Fase 2.** Se borran las artificiales, se vuelve a escribir el objetivo original $z = 40x_1 + 30x_2$ en términos de la base que dejó la fase 1, y se sigue con el símplex.

*Diagrama: **El método de dos fases.** Un modelo con una restricción de tipo ≥ no tiene un vértice de partida evidente. La fase 1 agrega una artificial y minimiza su suma; si termina con w = 0, la base resultante es un vértice del problema real y la fase 2 sigue con el objetivo original; si w > 0, el modelo es infactible. Con el contrato x₁ ≥ 30, la fase 1 usa un pivote y la fase 2, tres, hasta (30, 40) con z = 2.400. Abajo a la derecha, la variante de la M grande.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-diagrama-4))

En el ejemplo, la fase 1 tiene la tabla inicial con la fila $w$ ya limpia en la columna de $a_1$ (se le resta la fila de $a_1$ a la fila del objetivo):

| base | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | $e_4$ | $a_1$ | $b$ |
|---|---|---|---|---|---|---|---|---|
| $s_1$ | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 100 |
| $s_2$ | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 80 |
| $s_3$ | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 40 |
| $a_1$ | 1 | 0 | 0 | 0 | 0 | −1 | 1 | 30 |
| $w$ | −1 | 0 | 0 | 0 | 0 | 1 | 0 | −30 |

Entra $x_1$; los cocientes son 50, 80, 40 y 30; sale $a_1$. Un pivote y $w = 0$: el punto es $(30, 0)$, que ya cumple el contrato. En la fase 2 se sigue con $z = 40x_1 + 30x_2$ desde $(30, 0)$, $z = 1.200$: entra $e_4$ (cociente 10, sale $s_3$) y se llega a $(40, 0)$ con 1.600; entra $x_2$ (cociente 20, sale $s_1$) y se llega a $(40, 20)$ con 2.200; entra $s_3$ (cociente 10, sale $e_4$) y se llega a $(30, 40)$ con 2.400. Nadie más mejora: el contrato cuesta 200 USD semanales frente al plan sin contrato de 2.600 (en $(20, 60)$ no cumple $x_1 \ge 30$, así que el contrato es una restricción que ata).

El **método de la M grande** (*big-M method*) hace lo mismo en una sola fase: la artificial entra al objetivo con un costo tan malo que cualquier solución decente la saca. Se resuelve $\max\ 40x_1 + 30x_2 - M a_1$ con $M$ un número enorme (por ejemplo, $10^6$). Es más corto de explicar y peor de programar: una $M$ demasiado grande estropea el redondeo del computador, y demasiado chica no saca la artificial. Por eso los solucionadores usan variantes de la fase 1 (o el símplex dual, que se ve en el capítulo 4). La técnica de la «M grande» reaparece en [Programación entera](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) con otro uso: modelar decisiones de sí o no.

## Degeneración, ciclos y la regla de Bland

Hasta ahora cada pivote subió $z$ (de 0 a 1.600, 2.200 y 2.600). No siempre es así. Una solución básica es **degenerada** (*degenerate*) si alguna variable básica vale cero: el vértice tiene más restricciones activas de las necesarias para definirlo. En dos dimensiones, es un punto donde se cruzan tres rectas en lugar de dos.

El plan de armado lo muestra con un pequeño cambio: agrega una restricción de espacio, $x_1 + 2x_2 \le 140$, que pasa justo por el óptimo $(20, 60)$ ($20 + 120 = 140$). El símplex da los mismos tres pivotes, pero la tabla final trae una variable básica en cero: la holgura $s_4$ de la restricción nueva, con $b = 0$. Tres rectas cruzan el vértice (20, 60) y la base solo necesita dos. En este problema la degeneración no estorba. En otros, el cociente mínimo da 0: la variable entra, la base cambia, pero el punto no se mueve y $z$ no sube. A ese pivote se le llama **pivote degenerado** (*degenerate pivot*): cambia la descripción algebraica del vértice, no el vértice.

Si hay muchos pivotes degenerados seguidos, puede ocurrir lo peor: una secuencia de bases que **vuelve a la primera**, y el algoritmo da vueltas para siempre. Es un **ciclo** (*cycling*). El primer ejemplo lo publicó Alan Hoffman en 1953 y el más citado es de E. M. L. Beale (1955). Con cuatro variables, tres restricciones y las holguras:

$$
\max\ \tfrac{3}{4}x_1 - 20x_2 + \tfrac{1}{2}x_3 - 6x_4
$$

$$
\tfrac{1}{4}x_1 - 8x_2 - x_3 + 9x_4 \le 0, \qquad \tfrac{1}{2}x_1 - 12x_2 - \tfrac{1}{2}x_3 + 3x_4 \le 0, \qquad x_3 \le 1.
$$

Con la regla de Dantzig y desempatando por menor índice, el símplex hace seis pivotes (entran $x_1$, $x_2$, $x_3$, $x_4$, $s_1$ y $s_2$; salen $s_1$, $s_2$, $x_1$, $x_2$, $x_3$ y $x_4$) y vuelve a la base $\{s_1, s_2, s_3\}$ con $z = 0$ todo el tiempo. Cada pivote tuvo cociente 0. Si se deja correr, no termina nunca. El óptimo existe ($z = 5/4$, con $x_1 = 1$ y $x_3 = 1$), y el algoritmo no lo encuentra por culpa de la regla.

La salida más elegante la dio Robert Bland en 1977: una regla que **nunca cicla**. La **regla de Bland** (*Bland's rule*) dice: entre las variables con costo reducido negativo, entra la de **menor índice**; entre las filas empatadas en el cociente mínimo, sale la variable de **menor índice**. Con ella, el ejemplo de Beale termina en seis pivotes, con $z = 5/4$.

**Teorema 3.2** (Bland (1977)). Con la regla de Bland, el método símplex no repite ninguna base y, por tanto, termina en un número finito de pivotes.

La idea de la demostración: si hubiera un ciclo, las variables que entran a la base dentro de él son las mismas que salen (cada una que entra, sale después). Sea $t$ la de mayor índice. En el pivote en que $t$ vuelve a entrar, la regla dice que es la de menor índice con costo reducido negativo, así que todas las de índice menor tienen costo reducido no negativo; en el pivote en que $t$ salió, entró otra variable de índice menor, y la regla de salida eligió a $t$ entre las empatadas. Combinando las dos tablas, un mismo número sería a la vez positivo y no positivo: imposible. La demostración completa está en *Introduction to Linear Optimization*, de Bertsimas y Tsitsiklis.

El precio es la velocidad: la regla de Bland suele hacer más pivotes que la de Dantzig. En la práctica los solucionadores no ciclan por otra vía más sencilla: **perturban** (*perturbation*, mover un poco los datos) el lado derecho (le suman cantidades diminutas distintas a cada $b_i$) para que ningún cociente empate; y la degeneración, que es muy común en los problemas reales (de planificación y de redes), se resuelve sin ciclos.

> **Laboratorio interactivo: Elige tú la variable que entra y compara cuántos pivotes necesitas frente a la regla de Dantzig y la de Bland**
>
> Con el plan de armado, entra x₁ primero y cuenta tres pivotes; entra x₂ primero y bastan dos. Cambia al cubo de Klee-Minty: Dantzig hace 7, Bland 5 y la mejor secuencia, 1 (entra x₃). Con el ejemplo de Beale, la regla de Dantzig cicla cada seis pivotes (la barra dice «cicla»); elige tú las variables hasta llegar a z = 5/4 y compara con Bland, que lo logra en seis pivotes.
>

>
> Cuando la tabla llega al óptimo, los pivotes que hiciste se comparan con los de las tres reglas automáticas. En el plan de armado entrar primero x₂ lleva al óptimo en dos pivotes; en Klee-Minty entrar x₃ lo logra en uno. En el ejemplo de Beale, la regla de Dantzig con el desempate por menor índice vuelve a la misma base cada seis pivotes y nunca termina; Bland sí termina.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-lab-2

## Cuánto tarda: el cubo de Klee-Minty y por qué en la práctica es rápido

El símplex es rapidísimo en la práctica y, a la vez, existe un poliedro donde la regla de Dantzig visita **todos** los vértices. En 1972 Victor Klee y George Minty construyeron un cubo deformado de $n$ dimensiones con $2^n$ vértices, en el que cada pivote de Dantzig sube un poquito el objetivo y recorre el cubo por una trayectoria que pasa por todos. En tres variables:

$$
\max\ 4x_1 + 2x_2 + x_3 \quad \text{con} \quad x_1 \le 5,\quad 4x_1 + x_2 \le 25,\quad 8x_1 + 4x_2 + x_3 \le 125.
$$

Tiene ocho vértices. Dantzig sale de $(0, 0, 0)$ y los visita todos, en siete pivotes, así:

| pivote | entra | sale | vértice | $z$ |
|---|---|---|---|---|
| 0 |  |  | (0, 0, 0) | 0 |
| 1 | $x_1$ | $s_1$ | (5, 0, 0) | 20 |
| 2 | $x_2$ | $s_2$ | (5, 5, 0) | 30 |
| 3 | $s_1$ | $x_1$ | (0, 25, 0) | 50 |
| 4 | $x_3$ | $s_3$ | (0, 25, 25) | 75 |
| 5 | $x_1$ | $s_1$ | (5, 5, 65) | 95 |
| 6 | $s_2$ | $x_2$ | (5, 0, 85) | 105 |
| 7 | $s_1$ | $x_1$ | (0, 0, 125) | 125 |

Cada pivote es no degenerado y sube $z$ un poco; el último vértice es el óptimo, con 125. En cambio, la regla de Bland usa cinco pivotes (se salta $(0, 25, 0)$ y $(0, 25, 25)$) y la de mayor mejora, uno solo: entrar $x_3$ lleva directo de $(0, 0, 0)$ a $(0, 0, 125)$.

*Diagrama: **El cubo de Klee-Minty en 3D.** Un cubo deformado con ocho vértices, en perspectiva (x₁ hacia la derecha, x₂ hacia el fondo, x₃ hacia arriba). Los círculos numerados son los vértices que visita la regla de Dantzig, en orden, y las flechas rosas son sus siete pivotes; la flecha verde punteada es el atajo de Bland, de (5, 5, 0) a (5, 5, 65); la naranja, el pivote único de mayor mejora, de (0, 0, 0) a (0, 0, 125). Las aristas grises no se recorren.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-diagrama-5))

*Diagrama: **Pivotes en el cubo de Klee-Minty de n variables, en escala logarítmica.** Una pareja de barras por tamaño, de n = 2 a n = 10: la regla de Dantzig (rosa) hace 2ⁿ − 1 pivotes (3, 7, 15, …, 1.023) y la de Bland (verde), 3, 5, 9, 15, 25, 41, 67, 109 y 177. Cada vez que n sube en 1, Dantzig duplica el trabajo; Bland también crece como una sucesión de Fibonacci (cada valor es la suma de los dos anteriores más uno), más despacio, pero sin dejar de ser exponencial.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-diagrama-6))

La generalización es el mismo patrón en $n$ variables, $\max \sum_j 2^{n-j} x_j$ con $2\sum_{i<j} 2^{j-i} x_i + x_j \le 5^j$: con la regla de Dantzig, el símplex hace $2^n - 1$ pivotes (en este mismo cubo, $2^{100} - 1 \approx 1{,}3 \times 10^{30}$ pivotes con $n = 100$). Avis y Chvátal mostraron en 1978 que la regla de Bland también tiene ejemplos exponenciales. Hubo esperanzas de un símplex rápido en la **conjetura de Hirsch** (*Hirsch conjecture*): dos vértices cualesquiera de un poliedro acotado de $d$ dimensiones con $n$ restricciones estarían a lo sumo a $n - d$ aristas. Francisco Santos la refutó en 2010 con un poliedro de 43 dimensiones y 86 restricciones. No se sabe todavía si existe una regla de pivoteo con pasos polinomiales.

¿Entonces por qué el símplex sigue siendo el método de uso cotidiano en la industria? Porque los casos como Klee-Minty son una rareza geométrica, y el comportamiento típico es otro:

- En problemas reales, el número de pivotes crece más o menos como un múltiplo pequeño del número de restricciones $m$ (lo habitual que reportan los textos es entre $m$ y unas pocas veces $m$), no como una potencia de $n$.
- Karl-Heinz Borgwardt (1982) mostró que, con datos aleatorios de cierto tipo, el número esperado de pivotes es polinomial.
- Daniel Spielman y Shang-Hua Teng (2004) dieron el argumento que hoy se tiene por más convincente: el **análisis suavizado** (*smoothed analysis*). Si a un problema malo se le suma un ruido gaussiano pequeño a los datos, una variante del símplex (la del «**vértice sombra**», *shadow vertex*, que sigue la sombra del poliedro sobre un plano) tarda un tiempo polinomial en promedio. Los casos como Klee-Minty son agujas en un pajar: cualquier perturbación diminuta las deshace. Por ese trabajo recibieron el premio Gödel en 2008.

> **Laboratorio interactivo: El cubo de Klee-Minty en 3D: el símplex visita los ocho vértices**
>
> Con la regla de Dantzig, pulsa «Reproducir»: el círculo naranja recorre los ocho vértices en siete pivotes y z sube 0, 20, 30, 50, 75, 95, 105, 125. Cambia a Bland (cinco pivotes: se salta (0, 25, 0) y (0, 25, 25)) y a «Mayor mejora» (uno solo: salta de (0, 0, 0) a (0, 0, 125)). La tabla de la derecha marca los vértices visitados y su orden.
>
> El problema es max 4x₁ + 2x₂ + x₃ con x₁ ≤ 5, 4x₁ + x₂ ≤ 25 y 8x₁ + 4x₂ + x₃ ≤ 125. Con Dantzig el símplex visita los ocho vértices en siete pivotes (z = 0, 20, 30, 50, 75, 95, 105 y 125); con Bland usa cinco y se salta (0, 25, 0) y (0, 25, 25); con mayor mejora basta uno, de (0, 0, 0) a (0, 0, 125). La perspectiva dibuja x₁ hacia la derecha, x₂ hacia el fondo y x₃ hacia arriba.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html#03-lab-3

## Más allá del símplex: el elipsoide de Khachiyan y los puntos interiores de Karmarkar

Si el símplex puede tardar un tiempo exponencial, ¿hay un método de tiempo polinomial para la programación lineal? Sí, desde 1979. Leonid Khachiyan (1979) adaptó el **método del elipsoide** (*ellipsoid method*) de Naum Shor y de Arkadi Nemirovski y David Yudin: se encierra la región factible en un elipsoide, se pregunta si su centro es factible y, si no lo es, se corta el elipsoide con una restricción violada y se encierra la mitad que queda en uno más pequeño. Cada paso reduce el volumen en un factor fijo, y en un número polinomial de pasos se llega a una solución o a la certeza de que no hay. Fue la primera demostración de que la programación lineal está en **P** (la clase de los problemas resolubles en tiempo polinomial, que se estudia en [P y NP](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html), de Teoría de la computación).

En la práctica, el elipsoide es lentísimo y nunca desplazó al símplex. Su valor es teórico: demostró que la programación lineal es de la clase fácil, y se usa para probar lo mismo de otros problemas de optimización.

Cinco años después, Narendra Karmarkar (1984) publicó un método distinto: en vez de caminar por la frontera del poliedro (los vértices y las aristas), avanza **por dentro**, por una trayectoria de puntos estrictamente factibles que se acerca al óptimo. Es un **método de puntos interiores** (*interior-point method*). La idea: se cambia la restricción $x \ge 0$ por un término de castigo que crece sin límite cuando una variable se acerca a cero, y se resuelve una familia de problemas suavizados que se acerca al óptimo; la sucesión de soluciones se llama **camino central** (*central path*). Cada iteración resuelve un sistema lineal grande y **ralo** (*sparse*, con casi todos sus coeficientes en cero); con las variantes modernas bastan decenas de iteraciones, casi sin importar el tamaño, y el número de iteraciones está acotado por un polinomio.

Hoy conviven los dos. El símplex es mejor cuando hay que resolver muchas veces problemas parecidos (se arranca desde la base anterior, como en el capítulo 6, Ramificación y acotamiento) y cuando se quiere una solución en un vértice, que es la que da los precios sombra más claros. Los puntos interiores ganan en problemas muy grandes, y se les suele agregar un paso final, el **cruce** (*crossover*), que convierte la solución interior en una básica. Los solucionadores traen los dos: HiGHS tiene un símplex dual y un método de puntos interiores, y `linprog` de SciPy los expone como `highs-ds` y `highs-ipm` (en la práctica de arriba corrieron los dos).

> **En la práctica.** **Dónde vive la idea.** Ningún solucionador guarda la tabla completa: usan el **símplex revisado** (*revised simplex*), que mantiene solo la factorización de la base $B$ (una descomposición LU (*lower-upper*, en triangular inferior y superior), de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)) y calcula las columnas que necesita en cada pivote. Eligen la variable que entra con reglas de precio más finas que la de Dantzig (*Devex*, *steepest edge*), hacen un preproceso (*presolve*) que quita restricciones y variables redundantes, perturban los datos para evitar ciclos y suelen usar el símplex dual por omisión. HiGHS, GLPK, Gurobi, CPLEX y el motor de LP de OR-Tools son ejemplos de solucionadores que lo implementan. En la hoja de cálculo, el «Solver» de Excel usa un símplex para los modelos lineales.

## La idea clave

El **símplex** resuelve un problema lineal caminando por los vértices del poliedro factible: parte de un vértice, pasa a un vecino mejor y se detiene cuando ningún vecino lo es. Cada vértice es una **base**, cada salto es un **pivote**: entra una variable con **costo reducido** negativo, sale la de **cociente mínimo** y las operaciones de fila actualizan la **tabla**. Si todos los costos reducidos son no negativos, la base es óptima. Con el plan de armado son tres pivotes: de (0, 0) a (40, 0), a (40, 20) y a (20, 60), con $z$ = 0, 1.600, 2.200 y 2.600. Si no hay un vértice inicial, el **método de dos fases** lo busca con variables artificiales. La **degeneración** puede producir ciclos y la **regla de Bland** los evita. En el peor caso (el **cubo de Klee-Minty**) la regla de Dantzig visita los $2^n$ vértices, pero en la práctica es rápido, y los métodos de **elipsoide** y **puntos interiores** muestran que la programación lineal es de tiempo polinomial.

## Pruébate

### Pruébate

- **¿Qué es una solución básica factible y qué relación tiene con los vértices del poliedro?**
  Respuesta: Es la solución que se obtiene dejando en cero las variables no básicas y despejando las básicas, con todas $\ge 0$. Corresponde a un vértice del poliedro: moverse entre bases que difieren en una variable es moverse por una arista.
- **En la tabla del origen del plan de armado, ¿qué variable entra con la regla de Dantzig y qué variable sale? Muestra los cocientes.**
  Respuesta: Entra $x_1$ (costo reducido $-40$, el más negativo). Los cocientes son $100/2 = 50$, $80/1 = 80$ y $40/1 = 40$: sale $s_3$, con 40.
- **Después del pivote 2 los costos reducidos son 0, 0, 30, 0 y −20. ¿Qué variable entra y por qué sale $s_2$ y no $x_1$?**
  Respuesta: Entra $s_3$ (la única con costo negativo). En su columna $x_2$ tiene $-2$ (no limita), $s_2$ tiene 1 y $x_1$ tiene 1: los cocientes son $20/1 = 20$ y $40/1 = 40$; gana $s_2$.
- **¿Qué indica que ninguna fila tenga coeficiente positivo en la columna de la variable que entra?**
  Respuesta: Que la variable puede crecer sin tope sin que ninguna básica se vuelva negativa: el objetivo mejora sin límite y el problema es no acotado.
- **¿Por qué el método de dos fases termina con $w > 0$ cuando el modelo es infactible?**
  Respuesta: Porque $w$ es la suma de las artificiales, y el mínimo de $w$ es cero exactamente cuando existe una solución factible del problema real; si el mínimo es positivo, ninguna solución cumple todas las restricciones.
- **¿Qué es un pivote degenerado y qué riesgo trae?**
  Respuesta: Es un pivote con cociente mínimo 0: cambia la base pero no mueve el punto ni sube $z$. Una cadena de ellos puede volver a una base anterior y hacer que el algoritmo cicle; la regla de Bland lo evita.
- **En el cubo de Klee-Minty de 4 variables, ¿cuántos pivotes hace Dantzig y cuántos Bland?**
  Respuesta: Dantzig hace $2^4 - 1 = 15$ y Bland 9 (datos de la gráfica de la sección 6).
- **¿Por qué los solucionadores no guardan la tabla completa?**
  Respuesta: Usan el símplex revisado: guardan solo la factorización de la base y calculan las columnas que necesitan en cada pivote.
- **¿Por qué el símplex es rápido en la práctica si su peor caso es exponencial?**
  Respuesta: Porque los problemas como el de Klee-Minty son raros: con datos aleatorios el número esperado de pivotes es polinomial (Borgwardt) y, en el análisis suavizado de Spielman y Teng, un poco de ruido en los datos basta para que el tiempo esperado sea polinomial.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las reglas de precio *Devex* y *steepest edge* y por qué superan a la regla de Dantzig?
   Pista: busca «steepest edge pricing simplex Devex Forrest Goldfarb».
2. ¿Cómo construyó Francisco Santos su contraejemplo a la conjetura de Hirsch con prismatoides, y por qué hizo falta tanta dimensión?
   Pista: busca «Santos prismatoid counterexample Hirsch conjecture».
3. ¿Qué es la perturbación lexicográfica y cómo evita los ciclos sin escoger una regla de entrada especial?
   Pista: busca «lexicographic pivoting rule simplex cycling».
4. ¿Cómo se actualiza la factorización de la base después de cada pivote sin volver a factorizar todo (actualización de Forrest-Tomlin)?
   Pista: busca «Forrest Tomlin update basis factorization simplex».
5. ¿Qué es la descomposición de Dantzig-Wolfe y para qué problemas grandes sirve?
   Pista: busca «Dantzig-Wolfe decomposition linear programming».

## Para saber más

### Para saber más

- [Wikipedia, «George Dantzig»](https://en.wikipedia.org/wiki/George_Dantzig) · la vida de quien inventó el símplex y cómo nació el método, en inglés
- [Wikipedia, «Simplex algorithm»](https://en.wikipedia.org/wiki/Simplex_algorithm) · una descripción completa con ejemplos de la tabla y variantes, en inglés
- [Wikipedia, «Klee–Minty cube»](https://en.wikipedia.org/wiki/Klee%E2%80%93Minty_cube) · la construcción del cubo y sus consecuencias, en inglés
- [Spielman y Teng, «Smoothed Analysis of Algorithms»](https://arxiv.org/abs/cs/0111050) · por qué el símplex suele tardar un tiempo polinomial, en inglés
- [SciPy: la función linprog](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · los métodos HiGHS y sus opciones, en inglés
- [HiGHS, solucionador de programación lineal](https://highs.dev/) · el solucionador de código abierto que usan SciPy y PuLP 4, en inglés
