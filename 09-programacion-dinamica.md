---
titulo: "Programación dinámica: decidir por etapas"
curso: "Investigación de operaciones"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Programación dinámica: decidir por etapas

*Un camión de la distribuidora cuesta 60 mil USD nuevo y cada año opera más caro. ¿Se vende al año, a los dos, a los tres? Hay 16 maneras de decidirlo en cinco años y 536.870.912 en treinta, pero una tabla de 10 casillas, llenada desde el final hacia el principio, da la mejor: 90 mil USD. Este capítulo enseña esa idea, el principio de optimalidad de Bellman, y la usa en tres decisiones de la distribuidora: cuándo reemplazar un camión, cuánto producir cada mes y qué cargar en un camión de 10 palés.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html.

El material de Computación está en proceso de curado: puede tener errores.

## Etapas, estados, decisiones y la función de valor

Hasta aquí las decisiones del curso se tomaron de una vez: cuánto armar de cada caja (capítulos [2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) a [4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html)), qué camiones comprar ([5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html)), qué enviar a cada barrio ([7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html)). Muchas decisiones, en cambio, son una **secuencia**: lo que se decide hoy cambia lo que se puede decidir mañana. La distribuidora tiene un camión que compró nuevo por 60 mil USD y debe decidir, cada fin de año, si lo conserva o lo vende para comprar otro. Cuanto más viejo, más cuesta operarlo y menos vale en reventa:

| Edad al empezar el año | Costo de operar ese año (miles USD) | Edad al vender | Reventa (miles USD) |
|---|---|---|---|
| 0 (nuevo) | 5 | 1 año | 45 |
| 1 año | 7 | 2 años | 36 |
| 2 años | 10 | 3 años | 28 |
| 3 años | 14 | 4 años | 21 |
| 4 años | 19 | 5 años | 15 |

El **horizonte** (*horizon*) es de cinco años; al terminar el quinto, el camión que se tenga se vende. ¿Qué política de reemplazo cuesta menos en total? Con cuatro puntos de decisión (los finales de los años 1 a 4) y dos opciones en cada uno hay $2^4 = 16$ políticas: se podrían probar todas. Con treinta años serían $2^{29} = 536.870.912$. La **programación dinámica** (*dynamic programming*) evita esa explosión con una observación simple: lo que importa de todo el pasado es solo **la edad del camión**.

> **Imagínalo así.** Piensa en un viaje en carretera con paradas. Para saber cuál es la mejor manera de llegar a la capital, no hace falta mirar todos los caminos posibles desde tu casa: basta que, en cada pueblo, sepas cuál es la mejor manera de seguir desde ahí. Empieza por los pueblos pegados a la capital (la respuesta es obvia), después los que les siguen, y así hacia atrás hasta tu casa. Un GPS (*Global Positioning System*, sistema de posicionamiento global) hace exactamente esto cuando recalcula la ruta desde cualquier esquina en que te equivocaste.

Los ingredientes de un problema de programación dinámica son cinco, y conviene nombrarlos antes de calcular:

- **Etapas** (*stages*), $t = 1, 2, \dots, T$: los momentos en que se decide. Aquí, el final de cada año.
- **Estado** (*state*), $s$: lo mínimo que hay que saber en la etapa $t$ para decidir bien. Aquí, la edad $e$ del camión. El estado resume el pasado: no importa cómo se llegó a «tres años de edad».
- **Decisión** (*decision*, *action*), $x$: lo que se elige en cada estado. Aquí, *conservar* o *reemplazar*.
- **Transición** (*transition*): a qué estado se pasa. Conservar lleva de edad $e$ a $e+1$; reemplazar lleva a la edad 1 (el camión nuevo ya operó un año).
- **Costo de la etapa** $c(t, s, x)$: lo que cuesta esa decisión ese año. Conservar cuesta operar el año siguiente; reemplazar cuesta $60 - \text{reventa} + 5$.

La pieza central es la **función de valor** (*value function*) $V_t(s)$: el costo mínimo de todo lo que falta, desde la etapa $t$ en el estado $s$ hasta el final. Si se conoce $V_{t+1}$, la de la etapa $t$ sale de comparar las decisiones posibles:

$$
V_t(s) = \min_{x} \Big\{ c(t, s, x) + V_{t+1}\big(g(t, s, x)\big) \Big\}, \qquad V_T(s) = \text{valor final de } s
$$

donde $g$ es la función de transición. En el camión, el valor final es el ingreso por vender: $V_5(e) = -\text{reventa}(e)$ (un costo negativo es un ingreso). Un ejemplo con las cuentas a la vista: al final del año 4, con un camión de 3 años, conservar cuesta $14 + V_5(4) = 14 - 21 = -7$ y reemplazar cuesta $(60 - 28 + 5) + V_5(1) = 37 - 45 = -8$. Gana reemplazar por un mil: $V_4(3) = -8$.

*Diagrama: **El reemplazo como una red por etapas.** Cada columna es el final de un año y cada fila, la edad del camión; el número de cada nodo es $V$, el costo mínimo desde ahí hasta el final (en miles de USD). De cada nodo salen dos flechas: conservar (pasa a la edad siguiente) y reemplazar (vuelve a la edad 1). En color, el camino óptimo desde un camión nuevo: conservar dos años, reemplazar al final del tercero y conservar el cuarto. Cuesta 60 + 5 + 25 = 90.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-diagrama-1))

Con cinco años la red tiene $1 + 2 + 3 + 4 = 10$ nodos de decisión, no 16 caminos que recorrer uno por uno. Con treinta años, como la edad no pasa de 5, la tabla tendría a lo sumo $5 \times 29 = 145$ estados, frente a los $2^{29}$ caminos. La programación dinámica cambia el número de caminos, que crece de forma exponencial ($2^T$), por el número de estados, que crece de forma lineal con el horizonte.

## El principio de optimalidad de Bellman (1957)

Richard Bellman formuló la idea en la década de 1950 mientras trabajaba en RAND (*Research and Development*, un centro de investigación de Estados Unidos), y la publicó como libro en 1957 (*Dynamic Programming*). Su enunciado original es una frase: una política óptima tiene la propiedad de que, cualquiera sea el estado inicial y la primera decisión, las decisiones que siguen forman una política óptima para el estado que resulta. Es la afirmación del GPS: si la mejor ruta de tu casa a la capital pasa por cierto pueblo, el tramo que sigue de ese pueblo a la capital es la mejor ruta *desde ese pueblo*.

> **Imagínalo así.** Un tendero reparte las ventas del año entre sus empleados y les pide a cada uno el mejor plan posible para su parte. Si alguno de los planes del tramo de diciembre se pudiera mejorar sin tocar lo ya decidido en enero a noviembre, el plan completo del año también mejoraría. Por eso nadie necesita revisar el año entero cada vez que mejora un tramo: se mejora cada tramo por separado, empezando por el último.

Conviene enunciarlo con la precisión de un teorema, porque de él depende todo el método.

**Teorema 9.1** (ecuación de Bellman para horizonte finito). Sea $V_t(s)$ el costo mínimo, sobre todas las políticas, de las etapas $t, t+1, \dots, T$ cuando la etapa $t$ empieza en el estado $s$, con costo final $V_T(s)$ conocido. Si el costo total es la suma de los costos de las etapas y el estado siguiente depende solo del estado y la decisión actuales, entonces para $t < T$

$$
V_t(s) = \min_{x}\Big\{ c(t,s,x) + V_{t+1}\big(g(t,s,x)\big)\Big\}.
$$

Además, una política que en cada $(t, s)$ elige un $x$ que alcanza el mínimo es óptima desde cualquier estado.

**Demostración · [Teorema 9.1](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#c9-bellman).** Fija $(t, s)$ y una decisión inicial $x$, que lleva al estado $s' = g(t, s, x)$. Cualquier política que empiece con $x$ cuesta $c(t,s,x)$ más el costo de lo que hace desde $(t+1, s')$. Por definición de $V_{t+1}$, ese resto cuesta al menos $V_{t+1}(s')$; así que toda política que empieza con $x$ cuesta al menos $c(t,s,x) + V_{t+1}(s')$. Por otro lado, la política que hace $x$ y después sigue la mejor política desde $(t+1, s')$ cuesta *exactamente* $c(t,s,x) + V_{t+1}(s')$. Entonces el mínimo de las políticas que empiezan con $x$ vale esa cantidad. Minimizar sobre $x$ da la ecuación. Para la última afirmación, por inducción hacia atrás: si desde $t+1$ la política elegida cuesta $V_{t+1}$ en todo estado, desde $t$ cuesta $c + V_{t+1}(s')$ con el $x$ que alcanza el mínimo, que es $V_t(s)$. $\blacksquare$

∎

Dos condiciones sostienen la demostración, y son también los dos límites del método. La primera es la **aditividad** (*additivity*): el costo total es una suma de costos por etapa (o una función que se puede calcular así, como un producto o un máximo). La segunda es la **propiedad de Markov** (*Markov property*) del estado: el futuro depende del pasado solo a través del estado. Si el precio de reventa dependiera del número de reparaciones que tuvo el camión, la edad no bastaría: habría que **ampliar el estado** (*state augmentation*) a (edad, reparaciones). Eso siempre se puede hacer, pero cada dato que se agrega multiplica el número de estados, y eso es el tema de la última sección.

*Diagrama: **El principio de optimalidad con el camión.** Un camino óptimo de 90 mil USD llega al final del año 3 con un camión de tres años, habiendo gastado 82, y desde ahí le faltan 8. Si desde ese nodo hubiera otra manera de seguir más barata, se la podría pegar al primer tramo y bajar el total; como no la hay, el segundo tramo debe ser el mejor posible desde ahí. Con un segundo tramo de 13 (por ejemplo, conservar un año más) el total sería 95.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-diagrama-3))

## Recursión hacia atrás y hacia adelante

La ecuación del teorema se evalúa en un orden obligado: para calcular la etapa $t$ hace falta haber calculado la $t+1$. Eso es la **recursión hacia atrás** (*backward recursion*): se empieza por el final, donde la respuesta se conoce, y se retrocede etapa por etapa llenando la tabla. Para el camión:

| Edad | V₅ (se vende) | V₄ | V₃ | V₂ | V₁ |
|---|---|---|---|---|---|
| 1 año | −45 | −29 conservar | −11 conservar | 7 conservar | 25 conservar |
| 2 años | −36 | −18 conservar | 0 reemplazar | 18 conservar |  |
| 3 años | −28 | −8 reemplazar | 8 reemplazar |  |  |
| 4 años | −21 | −1 reemplazar |  |  |  |
| 5 años | −15 |  |  |  |  |

*Diagrama: **Recursión hacia atrás del reemplazo, en siete pasos.** Se parte del final del año 5, donde $V$ es menos la reventa, y se llena una columna por vez, de derecha a izquierda; cada fila compara conservar (verde, C) con reemplazar (rosa, R) usando solo la columna ya calculada. Al final se suman la compra y el primer año a $V_1(1) = 25$ y se lee la política hacia adelante.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-diagrama-2))

Una columna se llena con cuentas pequeñas. Con $t = 2$ y edad 1 (el camión nuevo que ya operó un año): conservar cuesta $7 + V_3(2) = 7 + 0 = 7$ y reemplazar $(60 - 45 + 5) + V_3(1) = 20 - 11 = 9$; gana conservar con 7. Al llegar a $V_1(1) = 25$ se agrega lo que ya se pagó para empezar, 60 de la compra y 5 de operar el primer año: **90 mil USD**. La política sale leyendo la tabla hacia adelante, desde el camión nuevo: al final del año 1 (edad 1) conservar, al final del 2 (edad 2) conservar, al final del 3 (edad 3) reemplazar, y al final del 4 (edad 1) conservar. En años de operación: 5, 7 y 10 con el primer camión; se vende en 28; un camión nuevo opera 5 y 7 y se vende en 36. La suma, $60 + 5 + 7 + 10 - 28 + 60 + 5 + 7 - 36$, es 90.

La **recursión hacia adelante** (*forward recursion*) hace lo contrario: $F_t(s)$ es el costo mínimo de *llegar* al estado $s$ en la etapa $t$ desde el inicio, y se avanza con $F_{t+1}(s') = \min\{F_t(s) + c(t, s, x)\}$ sobre las decisiones que llevan a $s'$. Con el camión da, contando la venta del último camión, un costo mínimo de $92, 90, 90, 95$ y $100$ según el camión llegue con 1 a 5 años de edad. Y aparece algo que la tabla hacia atrás tapaba: **dos políticas empatan en 90**. Una es la ya vista (reemplazar al final del año 3); la otra reemplaza al final del año 2, porque en $V_2(2)$ conservar y reemplazar cuestan ambos 18. Los óptimos múltiples existen también aquí, como en la programación lineal (capítulo [2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html)).

¿Cuál usar? Las dos hacen el mismo trabajo, pero la de atrás deja una **política**: una decisión para *cada* estado, no solo para el camino que resultó óptimo. Es lo que se necesita cuando el mundo se desvía del plan: si el camión se daña al final del año 2 y hay que decidir con otro estado, la tabla ya lo contesta sin recalcular. La de adelante es natural cuando el estado final no está fijo o los datos de las etapas llegan a medida que avanza el tiempo. El costo de ambas es el mismo: **etapas × estados × decisiones por estado**. En el camión, 10 estados × 2 decisiones = 20 cuentas.

### Práctica (en la terminal): Llena la tabla del camión y la de la mochila con un programa de Python

Vas a guardar un programa corto que calcula la tabla de valores del reemplazo con memoización (*memoization*: `lru_cache` recuerda cada resultado para no recalcularlo) y la tabla de la mochila, y a comparar lo que imprime con las tablas del capítulo. No instala ninguna biblioteca, pero sí crea una carpeta `operaciones` con un entorno virtual y el archivo `dinamica.py`. La segunda mitad del programa calcula la mochila, que se explica en la sección siguiente: puedes correrla ya y volver a su tabla cuando llegues allá.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
```

Guarda esto como `dinamica.py` dentro de la carpeta `operaciones`:

```
from functools import lru_cache

# ---- Reemplazo de un camión (miles de USD) ----
PRECIO = 60
OPERACION = [5, 7, 10, 14, 19]      # operar un año, según la edad al empezarlo (0 a 4 años)
REVENTA = [45, 36, 28, 21, 15]      # reventa con 1 a 5 años
ANIOS = 5

@lru_cache(maxsize=None)
def valor(t, edad):
    """Costo mínimo desde el final del año t, con un camión de `edad` años."""
    if t == ANIOS:
        return -REVENTA[edad - 1], "vender"
    conservar = OPERACION[edad] + valor(t + 1, edad + 1)[0] if edad < 5 else None
    reemplazar = PRECIO - REVENTA[edad - 1] + OPERACION[0] + valor(t + 1, 1)[0]
    if conservar is not None and conservar <= reemplazar:
        return conservar, "conservar"
    return reemplazar, "reemplazar"

print("Tabla de valores V(t, edad), de atrás hacia adelante")
for t in range(ANIOS - 1, 0, -1):
    print(f"  final del año {t}:", {e: valor(t, e) for e in range(1, t + 1)})
total = PRECIO + OPERACION[0] + valor(1, 1)[0]
politica, edad = [], 1
for t in range(1, ANIOS):
    accion = valor(t, edad)[1]
    politica.append(accion)
    edad = edad + 1 if accion == "conservar" else 1
print("Costo mínimo:", total, "mil USD; política:", politica)

# ---- Mochila de un camión de 10 palés ----
LOTES = [("bebidas", 4, 40), ("limpieza", 3, 25), ("abarrotes", 5, 45), ("lácteos", 2, 22), ("snacks", 1, 9)]
CAPACIDAD = 10
f = [[0] * (CAPACIDAD + 1) for _ in range(len(LOTES) + 1)]
for k, (nombre, palés, usd) in enumerate(LOTES, start=1):
    for c in range(CAPACIDAD + 1):
        f[k][c] = f[k - 1][c]
        if palés <= c:
            f[k][c] = max(f[k][c], f[k - 1][c - palés] + usd)
print("\nTabla de la mochila (una fila por cada lote considerado)")
for fila in f:
    print(" ", fila)
c, elegidos = CAPACIDAD, []
for k in range(len(LOTES), 0, -1):
    if f[k][c] != f[k - 1][c]:
        elegidos.append(LOTES[k - 1][0])
        c -= LOTES[k - 1][1]
print("Valor máximo:", f[-1][-1], "USD; lotes:", elegidos[::-1])
```

```
python dinamica.py
```

1. Compara cada fila «final del año t» con la tabla del capítulo: el primer número de cada pareja es $V$ y el segundo, la decisión.
2. Cambia `PRECIO` a 70 y vuelve a correr. Restablécelo a 60 y cambia `REVENTA` a `[30, 25, 20, 15, 10]`. Anota cómo cambian el costo y la política en cada caso.
3. Cambia `CAPACIDAD` a 9 y mira qué lotes elige la mochila.

**Qué observar:** la tabla de atrás hacia adelante termina en 25 para el camión nuevo, y 60 + 5 + 25 = 90, la cifra del capítulo; con la política conservar, conservar, reemplazar, conservar. Con el precio de 70 el costo sube a 110 y ya no conviene reemplazar nunca (conservar los cuatro años); con la reventa más baja, el costo es 105 y pasa lo mismo: un camión nuevo cuesta demasiado frente a lo que se recupera. La mochila termina en 96 USD con bebidas, limpieza, lácteos y snacks. Con 9 palés el óptimo baja a 87 (bebidas, limpieza y lácteos): el mejor plan con menos espacio no es el mismo sin un lote.

> **Laboratorio interactivo: Reemplazo de un camión: la tabla de valores se llena etapa por etapa y aparece la política óptima**
>
> Pulsa «Vaciar la tabla» y después «Llenar el año siguiente» cuatro veces: cada columna sale de la que está a su derecha. Con los datos por omisión el costo mínimo es 90 mil USD. Sube el precio del camión nuevo a 70: pasa a costar 110 y deja de convenir reemplazar (conservar siempre). Bájalo a 55: conviene reemplazar todos los años (75). Con el precio en 60, sube el costo de operación a 200 %: la política pasa a conservar, reemplazar, conservar, reemplazar (121). Con los datos por omisión, busca el empate del final del año 2.
>
> V(t, e) es el costo mínimo, en miles de USD, desde el final del año t con un camión de e años hasta el final del año 5, cuando se vende. Conservar cuesta operar el año siguiente (5, 7, 10, 14 o 19 según la edad) más V(t + 1, e + 1); reemplazar cuesta 60 − reventa (45, 36, 28, 21 o 15) + 5 de operar el camión nuevo, más V(t + 1, 1). El costo total desde la compra es precio + 5 + V(1, 1). Si los dos cuestan lo mismo se muestra «conservar».
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-lab-1

## Casos: mochila, reemplazo de equipo y planificación de producción por meses

La misma ecuación resuelve problemas que no parecen secuencias. La clave siempre es la misma: **¿qué son las etapas y qué es el estado?**

**La mochila del camión** (*knapsack*). Un camión de 10 palés puede llevar cinco lotes: bebidas (4 palés, 40 USD), limpieza (3 palés, 25 USD), abarrotes (5 palés, 45 USD), lácteos (2 palés, 22 USD) y snacks (1 palé, 9 USD). Se elige un lote a la vez, así que las etapas son los lotes y el **estado es la capacidad que queda**. Sea $f(k, c)$ el mayor valor que se logra con los primeros $k$ lotes en un camión de $c$ palés. Con el lote $k$ hay dos opciones: dejarlo, o llevarlo y completar lo que cabe:

$$
f(k, c) = \max\big\{\, f(k-1, c),\ \ f(k-1,\, c - w_k) + v_k \,\big\}\ \ (\text{la segunda solo si } w_k \le c), \qquad f(0, c) = 0
$$

La tabla de $6 \times 11$ celdas se llena fila por fila; la celda $f(5, 10) = 96$ es la respuesta, y recorriéndola hacia atrás se ve qué lotes se llevan (si $f(k,c) \ne f(k-1,c)$, el lote $k$ está en la solución). Se llevan bebidas, limpieza, lácteos y snacks, con 10 palés y 96 USD.

*Diagrama: **La mochila como tabla.** Filas: los lotes considerados; columnas: palés disponibles de 0 a 10. En verde las celdas del recorrido hacia atrás donde el lote entró, en azul las del recorrido donde el lote no entró (el punto de partida, $f(0, 0)$, y los abarrotes con 7 palés, 65 USD) y en rosa la respuesta, 96. Los abarrotes (5 palés, 45 USD) no entran en el óptimo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-diagrama-4))

Una tentación es el criterio **voraz** (*greedy*): llevar primero lo que más vale por palé (lácteos 11, bebidas 10, abarrotes y snacks 9, limpieza 8,3). Con 10 palés da 96, igual que la tabla; pero con 9 palés el voraz lleva lácteos, bebidas y snacks (7 palés, 71 USD) y ya no le cabe nada más, mientras que la tabla encuentra 87 USD con bebidas, limpieza y lácteos (9 palés exactos). El voraz tuvo suerte en un caso y falló en otro; la programación dinámica no depende de la suerte. Es la diferencia entre [Algoritmos voraces](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html) y [Programación dinámica](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html), en el curso de Algoritmos, donde la mochila se estudia como técnica. Su costo es $O(nC)$: crece con el número de lotes $n$ y con la capacidad $C$, no con el tamaño en bits de $C$; por eso se llama **pseudopolinomial** (*pseudo-polynomial*), y por eso la mochila sigue siendo un problema del tipo NP (*nondeterministic polynomial time*, tiempo polinomial no determinista) y difícil de verdad (*NP-hard*: no se sabe resolverlo en tiempo polinomial; [NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html)): con capacidades enormes la tabla no cabe en memoria.

**El reemplazo de equipo.** Es el caso del camión que acompaña todo el capítulo. Bellman lo trató ya en la década de 1950 como uno de los primeros ejemplos del método, y sus variantes son la base de la gestión de flotas y de máquinas: cambia el horizonte (diez años, infinito), se agrega un costo de reparación que depende de la edad o se permite comprar un modelo mejor que el actual. En todas, el estado sigue siendo la edad (o la edad y el modelo) y la tabla se llena igual.

**La producción por meses.** La línea de armado de la distribuidora debe cubrir la demanda de cuatro meses, de 30, 50, 40 y 60 palés. Preparar la línea cuesta 80 USD cada mes en que se produce; cada palé, 10 USD; guardar un palé hasta el mes siguiente, 2 USD; la capacidad es de 50 palés por mes y al final no debe sobrar nada. Aquí las etapas son los meses, el **estado es el inventario** $s$ con que empieza el mes y la decisión es cuánto producir, $q$:

$$
V_t(s) = \min_{\substack{0 \le q \le 50\\ s + q \ge d_t}} \Big\{ 80\,[q > 0] + 10\,q + 2\,(s + q - d_t) + V_{t+1}(s + q - d_t) \Big\}
$$

Con $[q > 0]$ valiendo 1 si se produce y 0 si no. La condición $s + q \ge d_t$ exige cubrir la demanda de cada mes, y el valor final $V_5(0) = 0$, $V_5(s) = \infty$ para $s > 0$, prohíbe que sobre inventario. Un costo fijo (el 80) hace que el problema no sea lineal, y la programación dinámica lo resuelve sin cambios, porque solo necesita calcular el costo de cada decisión, no que sea una recta. Es una versión con capacidad del modelo de Wagner y Whitin (1958), que no la tiene.

*Diagrama: **Plan de producción por meses.** Arriba, la demanda (azul) y la producción óptima (verde) de cada mes: producir 30, 50, 50 y 50 palés, con 10 palés guardados al terminar el mes 3. Abajo, la tabla de $V_t(s)$ para inventarios de 0 a 60 palés; en verde el camino óptimo, que se lee de atrás hacia adelante.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-diagrama-5))

El plan óptimo cuesta **2.140 USD**: producir 30, 50, 50 y 50 palés, con inventario final de 0, 0, 10 y 0. Se ve en la tabla: $V_1(0) = 2.140$ sale de producir 30 en el mes 1 ($80 + 300 = 380$) y pasar a $V_2(0) = 1.760$. El mes 3 produce 50 aunque necesita 40, porque la capacidad del mes 4 (50) no alcanza para los 60 de la demanda: son 10 palés que se deben anticipar, y guardar un palé un mes (2 USD) sale más barato que otra preparación de línea (80). Es el tipo de razonamiento que no se ve a ojo y que la tabla hace solo.

### Práctica (en la terminal): Resuelve el plan de producción con programación dinámica y con PuLP 4 y compara

La misma decisión se puede escribir como un programa entero y dárselo a HiGHS, el solucionador que usa PuLP 4. Vas a resolverla de las dos formas y ver que dan el mismo plan. Necesitas Python y dos bibliotecas (`pulp` y `highspy`) en el entorno virtual de la carpeta `operaciones`.

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
pip install pulp highspy

# macOS y Linux
cd operaciones
source .venv/bin/activate
pip install pulp highspy
```

Guarda esto como `produccion.py`:

```
from functools import lru_cache

import pulp

DEMANDA = [30, 50, 40, 60]
CAPACIDAD, PREPARAR, UNITARIO, GUARDAR = 50, 80, 10, 2
MESES = len(DEMANDA)

@lru_cache(maxsize=None)
def costo(mes, inventario):
    """Costo mínimo de los meses mes..4 si empiezan con `inventario` palés."""
    if mes == MESES:
        return (0, None) if inventario == 0 else (float("inf"), None)
    mejor = (float("inf"), None)
    for q in range(CAPACIDAD + 1):
        final = inventario + q - DEMANDA[mes]
        if final < 0:
            continue
        c = (PREPARAR if q > 0 else 0) + UNITARIO * q + GUARDAR * final + costo(mes + 1, final)[0]
        mejor = min(mejor, (c, q), key=lambda x: x[0])
    return mejor

if costo(0, 0)[0] == float("inf"):
    print("Programación dinámica: no hay plan que cumpla la demanda")
else:
    plan, inv = [], 0
    for mes in range(MESES):
        q = costo(mes, inv)[1]
        plan.append(q)
        inv += q - DEMANDA[mes]
    print("Programación dinámica:", costo(0, 0)[0], "USD; producción", plan)

# el mismo problema como programa entero, con PuLP 4 y HiGHS
prob = pulp.LpProblem("produccion", pulp.LpMinimize)
q = [prob.add_variable(f"q{t}", 0, CAPACIDAD, cat="Integer") for t in range(MESES)]
s = [prob.add_variable(f"s{t}", 0, cat="Integer") for t in range(MESES)]
z = [prob.add_variable(f"z{t}", cat="Binary") for t in range(MESES)]
prob += pulp.lpSum(PREPARAR * z[t] + UNITARIO * q[t] + GUARDAR * s[t] for t in range(MESES))
for t in range(MESES):
    prob += (s[t - 1] if t else 0) + q[t] - DEMANDA[t] == s[t]
    prob += q[t] <= CAPACIDAD * z[t]
prob += s[MESES - 1] == 0
resultado = prob.solve(pulp.HiGHS(msg=False))
if resultado.has_solution:
    print("PuLP + HiGHS:", pulp.value(prob.objective), "USD; producción", [int(v.value()) for v in q])
else:
    print("PuLP + HiGHS:", resultado.status.name)
```

```
python produccion.py
```

1. Verifica que las dos líneas dan 2140 USD y la producción 30, 50, 50, 50.
2. Cambia la demanda del mes 2 a 70 en `DEMANDA` y vuelve a correr.
3. Cambia `DEMANDA` a `[60, 50, 40, 60]` y mira qué responde cada método.

**Qué observar:** los dos métodos coinciden: 2140 USD con producción 30, 50, 50, 50. Con 70 palés en el mes 2 el costo sube a 2380 y el plan produce 50 todos los meses. Con 60 palés en el mes 1 no hay manera de cumplir (la capacidad es 50): la programación dinámica dice que no hay plan y HiGHS declara el problema infactible (`Infeasible`). La diferencia está en lo que cada uno escala: la tabla crece con el número de estados (el inventario posible), el programa entero con el número de variables.

> **Laboratorio interactivo: Plan de producción por meses: cambia la demanda de un mes y mira cómo se recalcula todo hacia atrás**
>
> Mueve el deslizador de «Meses ya calculados» de 1 a 4 para ver cómo se llena la tabla desde el mes 4. Con 30, 50, 40 y 60 el plan cuesta 2.140 USD. Sube la demanda del mes 2 a 70: el costo pasa a 2.380 y se produce 50 todos los meses. Baja la del mes 4 a 40: pasa a 1.920 y la producción sigue la demanda. Sube la del mes 1 a 60: no hay plan posible.
>
> Cada curva es V_t(s): el costo mínimo de los meses t a 4 si el mes t empieza con s palés en el almacén. Producir q palés en un mes cuesta 80 si q > 0 (preparar la línea) más 10 por palé, y guardar un palé hasta el mes siguiente cuesta 2; la capacidad es de 50 por mes y al final no puede sobrar nada. V_t(s) = mín_q { costo del mes + V_t+1(s + q − demanda) }. Los puntos son el plan óptimo desde un almacén vacío. Donde la curva se corta no hay manera de cumplir la demanda.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-lab-2

## Programación dinámica estocástica; los procesos de decisión de Markov a fondo están en Aprendizaje por refuerzo

Hasta ahora todo era **determinista** (*deterministic*): se sabía a qué estado llevaba cada decisión. En la vida, la demanda del mes siguiente es incierta, el camión se descompone sin avisar. Cuando el estado siguiente es **aleatorio** (*stochastic*, de ahí el nombre de esta sección), la ecuación de Bellman guarda su forma y solo cambia el último término: en vez del valor del estado siguiente, el **valor esperado**:

$$
V_t(s) = \min_{x}\Big\{ c(t,s,x) + \sum_{s'} P(s' \mid s, x)\, V_{t+1}(s') \Big\}
$$

con $P(s' \mid s, x)$ la probabilidad de pasar a $s'$. Cambia también lo que sale de la tabla: ya no es un **plan** (una secuencia de decisiones fija) sino una **política** (*policy*), una regla que dice qué hacer en cada estado que pueda ocurrir, porque no se sabe cuál ocurrirá. Un plan se ejecuta; una política se consulta.

Un ejemplo con la producción. Supón que la demanda del mes 4 es de 50 o de 70 palés, cada una con probabilidad 0,5 (la media sigue siendo 60). Lo que falta es una **venta perdida** (*lost sales*) que cuesta 15 USD por palé faltante; lo que sobra se guarda y cuesta 2 USD por palé. En el mes 4 la mejor decisión depende del inventario $s$ con que se llega, y no hay una sola respuesta:

| Inventario al empezar el mes 4 | 0 | 10 | 20 | 30 | 40 |
|---|---|---|---|---|---|
| Producir | 50 | 40 | 30 | 20 | 0 |
| Costo esperado del mes (USD) | 730 | 630 | 530 | 430 | 300 |

Con $s = 0$ se produce toda la capacidad, 50, aunque con probabilidad 0,5 falten 20 palés. Con $s = 40$ conviene no producir: preparar la línea (80) y 10 palés más no compensan. Retrocediendo a los meses 1 a 3, el costo esperado óptimo es **2.170 USD**, y aparece un cambio que el modelo determinista no mostraba: en el mes 3 se producen 40 palés y no 50. Con una demanda incierta, guardar 10 palés cuesta 120 y ahorra solo 100 en el mes 4. La política sigue siendo una tabla, pero ahora con una fila de decisiones para cada inventario posible.

Los problemas de decisión de este tipo se llaman **procesos de decisión de Markov** (MDP, *Markov decision processes*): estados, acciones, probabilidades de transición y recompensas. Con horizonte infinito y descuento, la tabla ya no se llena de atrás hacia adelante porque no hay final, y se resuelve iterando la ecuación hasta que no cambie (**iteración de valor**, *value iteration*) o alternando evaluar y mejorar la política. Todo eso, y qué hacer cuando las probabilidades no se conocen y hay que aprender jugando, es el tema del curso de Aprendizaje por refuerzo: [Procesos de decisión de Markov](https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html) y [Programación dinámica](https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html). Aquí basta saber que la ecuación es la misma y que lo estocástico agrega solo un promedio.

## La maldición de la dimensionalidad

La programación dinámica tiene un límite, y Bellman mismo lo bautizó: la **maldición de la dimensionalidad** (*curse of dimensionality*). La tabla tiene una casilla por cada estado, y el número de estados crece **multiplicándose** con cada variable que se agrega al estado.

- **Inventario de varios productos.** Un almacén con un producto de 0 a 50 palés tiene 51 estados. Con dos productos, $51^2 = 2.601$. Con cinco, $51^5 = 345.025.251$: una tabla de más de trescientos millones de casillas, solo para guardar un número por casilla, para un almacén chico.
- **Visitar tiendas.** El agente viajero (capítulo [13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html)) tiene $n!/2$ recorridos distintos con $n$ tiendas y un depósito (un recorrido y el mismo al revés cuentan como uno). La programación dinámica de Held y Karp (1962) lo resuelve con estados «conjunto de tiendas ya visitadas y la última»: $n \cdot 2^{n-1}$ estados. Para 20 tiendas son $20 \cdot 2^{19} = 10.485.760$ estados contra $20!/2 = 1.216.451.004.088.320.000 \approx 1{,}2 \times 10^{18}$ recorridos: una mejora de más de once órdenes de magnitud. Pero con 25 tiendas ya son 419.430.400 estados, y con 30, 16.106.127.360. Es mejor que probar todos los recorridos y sigue siendo exponencial ([P y NP](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html)).

*Diagrama: **La maldición de la dimensionalidad.** A la izquierda, en escala logarítmica, los recorridos posibles de $n$ tiendas ($n!/2$) frente a los estados de la programación dinámica de Held y Karp ($n \cdot 2^{n-1}$). A la derecha, los estados de un inventario con $k$ productos de 0 a 50 palés ($51^k$). Cada dato que se agrega al estado multiplica la tabla.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html#09-diagrama-6))

### Práctica (en la terminal): Mide cómo crece la programación dinámica del agente viajero

Vas a programar Held-Karp para el depósito y las primeras tiendas de la distribuidora (coordenadas del mapa, en km) y a ver cómo crecen los estados y el tiempo al agregar tiendas. Solo usa la biblioteca estándar de Python. En un equipo de escritorio tarda unos segundos.

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1

# macOS y Linux
cd operaciones
source .venv/bin/activate
```

Guarda esto como `maldicion.py`:

```
import math
import time

# depósito y las primeras tiendas del mapa (km)
PUNTOS = [(1.8, 1.4), (2.1, 4.2), (3.2, 4.3), (2.3, 5.2), (3.1, 5.1), (1.3, 1.0), (2.4, 1.1), (5.3, 2.2),
          (6.4, 2.3), (5.5, 3.2), (5.3, 5.4), (6.4, 5.5), (2.9, 7.4), (4.0, 7.5), (3.1, 8.4), (8.9, 3.8)]

def recorrido_minimo(n):
    """Held-Karp: el recorrido más corto que sale del depósito, pasa por n tiendas y vuelve."""
    pts = PUNTOS[: n + 1]
    d = [[math.dist(a, b) for b in pts] for a in pts]
    # f[(S, j)]: el camino más corto que sale del depósito, visita el conjunto S y termina en j
    f = {(1 << j, j): d[0][j + 1] for j in range(n)}
    for tam in range(2, n + 1):
        for S in range(1 << n):
            if bin(S).count("1") != tam:
                continue
            for j in range(n):
                if not S & (1 << j):
                    continue
                resto = S ^ (1 << j)
                f[S, j] = min(f[resto, i] + d[i + 1][j + 1] for i in range(n) if resto & (1 << i))
    todos = (1 << n) - 1
    return min(f[todos, j] + d[j + 1][0] for j in range(n)), len(f)

print(" tiendas   estados   recorridos posibles   km mínimo   segundos")
for n in (8, 10, 12, 14, 15):
    t0 = time.perf_counter()
    km, estados = recorrido_minimo(n)
    seg = time.perf_counter() - t0
    print(f"{n:8d} {estados:9d} {math.factorial(n) // 2:21d} {km:11.2f} {seg:10.2f}")
```

```
python maldicion.py
```

1. Mira cuántas veces crece la columna «estados» al pasar de 8 a 10 tiendas y de 10 a 12.
2. Compara la columna de estados con la de recorridos posibles.
3. Anota el tiempo de cada fila: ¿cuánto crece al agregar dos tiendas?

**Qué observar:** los estados se multiplican por casi cinco cada dos tiendas (4 por el $2^n$ y algo menos de 1,25 por el factor $n$), mientras que los recorridos posibles se multiplican por 90 o más. Con 15 tiendas son 245.760 estados contra más de 650 mil millones de recorridos. El tiempo también crece varias veces por cada par de tiendas (las cifras exactas dependen del equipo y cambian de una corrida a otra): con 20 tiendas ya serían minutos o más en Python y con 30, inalcanzable.

¿Qué se hace cuando el estado es demasiado grande? Hay tres caminos, y cada uno es el tema de otro capítulo. Se puede **reformular** como un programa entero y dejar que ramificación y acotamiento ([capítulos 5 y 6](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html)) descarte casillas sin visitarlas. Se pueden usar **heurísticas** que renuncian a la garantía de optimalidad ([capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html)). Y se puede **aproximar la función de valor** con una fórmula o una red neuronal en lugar de una tabla, que es la programación dinámica aproximada y la base del aprendizaje por refuerzo profundo. Los tres renuncian a algo: la tabla exacta de Bellman solo funciona mientras el estado se mantenga pequeño.

> **Un caso real.** El algoritmo de Viterbi (1967) es programación dinámica: encuentra la secuencia de estados ocultos más probable de una señal, con la tabla de «mejor camino hasta aquí» que se llena etapa por etapa. Los decodificadores de los teléfonos móviles y de las redes inalámbricas lo usan para corregir errores del canal, y los reconocedores de voz para elegir la frase más probable. Las etapas son los instantes de la señal; el estado, lo que el código recuerda de los bits anteriores, que es una cantidad pequeña y fija. Por eso la tabla es chica y el algoritmo corre en tiempo real.

> **En la práctica.** **Dónde vive la idea.** La memoización está en cualquier lenguaje (`functools.lru_cache` en Python) y la mayoría de las comparaciones de texto, como `diff` y la alineación de secuencias de ADN (ácido desoxirribonucleico, *DNA* en inglés), son programación dinámica sobre tablas. En operaciones, los planificadores de producción por lotes, la gestión de ingresos de las aerolíneas y las políticas de inventario con demanda incierta se plantean como etapas, estados y decisiones; cuando el estado es grande, los solucionadores de enteros (capítulo [14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html)) y las heurísticas (capítulo [13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html)) toman el relevo. Para MDP de varios miles de estados se usan bibliotecas de aprendizaje por refuerzo, que resuelven la misma ecuación de Bellman con iteración de valor.

## La idea clave

Una **política óptima está hecha de subpolíticas óptimas**, y por eso se resuelve **desde el final hacia el principio**. Con etapas, estados y decisiones, la función de valor $V_t(s)$ guarda el costo mínimo de lo que falta; la **ecuación de Bellman** la calcula a partir de la de la etapa siguiente, y el costo es etapas × estados × decisiones, no el número de caminos. El reemplazo del camión sale en una tabla de 10 casillas (90 mil USD), el plan de producción en cuatro columnas (2.140 USD) y la mochila en una de $6 \times 11$ (96 USD). Funciona mientras el costo sea aditivo y el estado resuma el pasado; si la transición es aleatoria, se promedia y la política sustituye al plan. Su límite es la **maldición de la dimensionalidad**: cada dato que se agrega al estado multiplica la tabla.

## Pruébate

### Pruébate

- **Al final del año 4 la distribuidora tiene un camión de 2 años. ¿Conviene conservarlo o reemplazarlo, y cuánto vale $V_4(2)$?**
  Respuesta: Conservar cuesta $10 + V_5(3) = 10 - 28 = -18$; reemplazar, $(60 - 36 + 5) + V_5(1) = 29 - 45 = -16$. Conviene conservarlo: $V_4(2) = -18$.
- **Con 30 años de horizonte, ¿cuántas políticas hay y cuántos estados tiene la tabla del camión?**
  Respuesta: $2^{29} = 536.870.912$ políticas, y a lo sumo $5 \times 29 = 145$ estados (la edad no pasa de 5). La tabla crece con el horizonte; la enumeración, de forma exponencial.
- **En la mochila con 9 palés, ¿por qué falla el criterio voraz de «más valor por palé»?**
  Respuesta: Elige lácteos (2), bebidas (4) y snacks (1): 71 USD con 7 palés, y los 2 palés restantes no alcanzan para limpieza (3) ni abarrotes (5). El óptimo, 87 USD, es bebidas, limpieza y lácteos, con los 9 palés exactos.
- **¿Qué se pierde si el costo de una decisión depende de qué se decidió dos etapas atrás y eso no está en el estado?**
  Respuesta: El principio de optimalidad deja de valer: el mejor tramo final depende del pasado y no solo del estado. Se arregla ampliando el estado, a costa de más casillas.
- **¿Cuál es la diferencia entre un plan y una política en un problema estocástico?**
  Respuesta: Un plan es una secuencia fija de decisiones; una política dice qué hacer en cada estado posible. Con demanda incierta se necesita la segunda, porque no se sabe con qué inventario se llegará al mes siguiente.
- **Con horizonte infinito y descuento no hay etapa final desde la cual retroceder. ¿Cómo se resuelve la ecuación de Bellman?**
  Respuesta: Se itera la ecuación desde un valor inicial cualquiera hasta que no cambie (iteración de valor, *value iteration*); converge porque el descuento la vuelve una contracción.
- **¿Por qué la programación dinámica de la mochila es pseudopolinomial?**
  Respuesta: Su costo, $O(nC)$, crece con el valor de la capacidad $C$ y no con el número de dígitos que hacen falta para escribirla: agregar un dígito a $C$ multiplica por diez el tamaño de la tabla.
- **¿Qué pone la programación dinámica aproximada en lugar de la tabla de valores?**
  Respuesta: Una fórmula o una red neuronal, con pocos parámetros que se ajustan, que estima $V$ en cualquier estado sin guardar una casilla por cada uno.
- **Con el plan de producción, ¿por qué el mes 3 produce 50 palés si la demanda es 40?**
  Respuesta: Porque la capacidad de 50 del mes 4 no alcanza para su demanda de 60. Anticipar 10 palés cuesta guardarlos un mes (2 USD cada uno), menos que preparar la línea otra vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la propiedad de inventario cero del algoritmo de Wagner-Whitin y por qué deja de cumplirse cuando hay capacidad de producción, como en el plan 30, 50, 50, 50?
   Pista: busca «Wagner Whitin algorithm zero inventory ordering property capacitated lot sizing».
2. ¿Qué es la ecuación de Hamilton-Jacobi-Bellman y cómo es la programación dinámica cuando el tiempo no va por etapas sino de forma continua?
   Pista: busca «Hamilton Jacobi Bellman equation optimal control continuous time».
3. ¿Qué es la memoización frente a la programación dinámica de abajo hacia arriba (*top-down* y *bottom-up*), y cuándo conviene cada una?
   Pista: busca «memoization versus tabulation dynamic programming».
4. ¿Qué es la programación dinámica dual estocástica (SDDP, *stochastic dual dynamic programming*) y por qué se usa en la planificación de embalses y de la generación eléctrica?
   Pista: busca «stochastic dual dynamic programming SDDP Pereira Pinto hydrothermal».
5. ¿Cómo se usa la programación dinámica de la mochila para construir un esquema de aproximación completamente polinomial (FPTAS, *fully polynomial-time approximation scheme*) que redondea los valores?
   Pista: busca «knapsack FPTAS rounding values dynamic programming».

## Para saber más

### Para saber más

- [Wikipedia, «Dynamic programming»](https://en.wikipedia.org/wiki/Dynamic_programming) · la historia de la técnica y sus ejemplos, en inglés
- [Wikipedia, «Bellman equation»](https://en.wikipedia.org/wiki/Bellman_equation) · la ecuación en sus formas determinista y estocástica, en inglés
- [Wikipedia, «Knapsack problem»](https://en.wikipedia.org/wiki/Knapsack_problem) · la mochila, su programación dinámica y su relación con la complejidad, en inglés
- [Wikipedia, «Held–Karp algorithm»](https://en.wikipedia.org/wiki/Held%E2%80%93Karp_algorithm) · la programación dinámica del agente viajero, en inglés
- [Sutton y Barto, Reinforcement Learning: An Introduction (2.ª edición, borrador gratuito en PDF)](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf) · los procesos de decisión de Markov y la programación dinámica como base del aprendizaje por refuerzo, en inglés
