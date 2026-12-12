---
titulo: "Decisiones bajo incertidumbre y teoría de juegos"
curso: "Investigación de operaciones"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Decisiones bajo incertidumbre y teoría de juegos

*La distribuidora piensa abrir una ruta de reparto nueva. Si la demanda resulta alta, la ruta deja 120 mil USD al año; si resulta baja, pierde 60 mil. Nadie sabe cuál será, y aun así hay que decidir. Este capítulo muestra cinco maneras de hacerlo: criterios para cuando no hay probabilidades, el árbol de decisión con valor esperado, el precio de saber antes de decidir, la aversión al riesgo y la programación estocástica. Al final, la incertidumbre ya no viene del azar, sino de otra persona que también decide: los juegos de suma cero, que se resuelven con un programa lineal, y el equilibrio de Nash.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html.

El material de Computación está en proceso de curado: puede tener errores.

## Criterios sin probabilidades: maximin, minimax de arrepentimiento y Hurwicz

Hasta aquí casi todos los datos del curso eran ciertos: las horas de armado, las distancias, las capacidades. La incertidumbre apareció solo en la demanda de la tienda (capítulo [11](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html)) y en las llegadas al muelle (capítulo [10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html)), y allí se trató con una distribución conocida. Muchas decisiones importantes, en cambio, se toman antes de saber qué va a pasar. La distribuidora estudia una **ruta nueva** de reparto y tiene tres opciones: **abrirla** con camiones propios, **compartirla** con los camiones que ya pasan cerca, o **no abrirla**. El resultado, en miles de USD al año, depende de la demanda, que puede salir alta, media o baja:

| Acción | Demanda alta | Demanda media | Demanda baja |
|---|---|---|---|
| Abrir la ruta | 120 | 40 | −60 |
| Ruta compartida | 60 | 30 | −10 |
| No abrir | 0 | 0 | 0 |

Esta tabla es una **tabla de pagos** (*payoff table*). En ella aparece la estructura de todas las decisiones bajo incertidumbre: **acciones** que se eligen, **estados de la naturaleza** (*states of nature*) que no se eligen, y un **pago** para cada pareja. Abrir es lo más rentable si la demanda es alta y lo más caro si es baja. Cuando no se puede asignar una probabilidad a cada estado (el mercado es nuevo, no hay historia), la teoría ofrece criterios que usan solo la tabla. Ninguno es «el correcto»: cada uno es una actitud.

> **Imagínalo así.** Sales de casa y el cielo está raro. Hay tres tipos de personas. La pesimista lleva paraguas, abrigo y botas, porque no quiere mojarse nunca: se fija en lo peor que puede pasar. La optimista sale en camiseta, porque confía en que saldrá el sol: se fija en lo mejor. La tercera lleva un paraguas pequeño y se arrepiente poco si se equivoca: se fija en cuánto lamentaría haber elegido otra cosa. Y hay quien promedia las dos primeras. Son criterios, no verdades, y por eso importa saber cuál se está usando.

- **Maximin** (*maximin*, criterio de Wald, 1950): para cada acción se mira su **peor** pago y se elige la acción cuyo peor pago es el **mejor**. Es el criterio del pesimista: abrir (−60), compartida (−10), no abrir (0). Gana **no abrir**. Garantiza el mejor mínimo, pero a costa de renunciar a toda ganancia: no abrir nunca pierde, y nunca gana.
- **Maximax** (*maximax*): lo contrario, elegir la acción de mejor pago máximo. Gana **abrir** (120). Es la actitud del optimista.
- **Minimax de arrepentimiento** (*minimax regret*, de Savage, 1951): el **arrepentimiento** (*regret*) de elegir una acción en un estado es lo que se deja de ganar frente a la mejor acción de ese estado. Se construye la tabla de arrepentimientos y se elige la acción de **menor arrepentimiento máximo**.
- **Hurwicz** (1951): una mezcla de los dos extremos con un **coeficiente de optimismo** (*coefficient of optimism*) $\alpha$ entre 0 y 1. Cada acción vale $H = \alpha \cdot \max + (1 - \alpha)\cdot \min$, y se elige la mayor. Con $\alpha = 0$ es maximin y con $\alpha = 1$ es maximax.
- **Laplace** (el **principio de razón insuficiente**, *principle of insufficient reason*): si no hay motivo para creer un estado más probable que otro, se les da igual probabilidad y se promedia. Abrir vale 33,3; compartida, 26,7; no abrir, 0.

La tabla de arrepentimientos se construye restando cada pago del mejor de su columna. Si la demanda es alta, lo mejor es abrir (120), y el arrepentimiento de compartir es $120 - 60 = 60$, y el de no abrir, 120:

| Acción | Alta | Media | Baja | Arrepentimiento máximo |
|---|---|---|---|---|
| Abrir la ruta | 0 | 0 | 60 | **60** |
| Ruta compartida | 60 | 10 | 10 | **60** |
| No abrir | 120 | 40 | 0 | 120 |

Abrir y compartir **empatan** con 60: lo peor que puede pasarse en cada una es lamentarse de 60 mil USD. Con Hurwicz, $\alpha = 0{,}3$ da −6 para abrir, 11 para compartida y 0 para no abrir (gana compartir); con $\alpha = 0{,}5$ da 30, 25 y 0 (gana abrir). Abrir y compartir se igualan en $\alpha = 5/11 \approx 0{,}4545$: por debajo de ese nivel de optimismo conviene compartir, por encima conviene abrir.

*Diagrama: **Una tabla de pagos, cuatro criterios.** A la izquierda, los pagos de las tres acciones en cada estado (los negativos, en rojo). A la derecha, el valor que cada criterio asigna a cada acción; la celda marcada es la que el criterio elige. Maximin elige no abrir, el minimax de arrepentimiento empata abrir y compartida, y Hurwicz con $\alpha = 0{,}5$ y el valor esperado eligen abrir. La última columna usa las probabilidades de la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-1))

Lo que enseña la tabla es que **los criterios discrepan**: según la actitud, la respuesta es no abrir, compartir o abrir. Por eso son útiles solo cuando de verdad no se sabe nada. En cuanto hay alguna información sobre qué tan probable es cada estado, conviene usarla.

## Árboles de decisión y valor esperado

Supón que el equipo comercial, con datos de ventas de rutas parecidas, estima las probabilidades: demanda alta **0,3**, media **0,5** y baja **0,2**. Con ellas, cada acción es una **lotería**: un conjunto de pagos con sus probabilidades. El criterio más natural es el **valor esperado** (*expected value*, VE): el promedio de los pagos ponderado por sus probabilidades.

$$
\text{VE(abrir)} = 0{,}3 \times 120 + 0{,}5 \times 40 + 0{,}2 \times (-60) = 36 + 20 - 12 = 44
$$

$$
\text{VE(compartida)} = 0{,}3 \times 60 + 0{,}5 \times 30 + 0{,}2 \times (-10) = 18 + 15 - 2 = 31 \qquad \text{VE(no abrir)} = 0
$$

Gana **abrir**, con 44 mil USD al año. El valor esperado no es lo que ocurrirá (ocurrirá 120, 40 o −60, nunca 44), sino lo que se obtendría en promedio si la decisión se repitiera muchas veces en condiciones iguales.

Cuando la decisión tiene varias etapas, o cuando hay que mostrarla a otros, se dibuja un **árbol de decisión** (*decision tree*), que tiene tres clases de piezas. Un **nodo de decisión** (*decision node*, cuadrado) es donde elige quien decide. Un **nodo de azar** (*chance node*, círculo) es donde decide la naturaleza, y cada rama lleva su probabilidad. Las **hojas** (*leaves*) llevan el pago final. Se resuelve de derecha a izquierda, igual que la recursión hacia atrás del capítulo [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html): en cada nodo de azar se calcula el valor esperado de sus ramas, y en cada nodo de decisión se elige la rama de mayor valor.

*Diagrama: **Árbol de decisión para abrir una ruta nueva.** El cuadrado es la decisión; los círculos son nodos de azar, con el valor esperado de cada uno debajo (44 y 31). Las ramas de azar llevan su probabilidad y las hojas, el pago. La rama más gruesa es la que se elige al resolver hacia atrás: abrir.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-2))

El árbol da otra cosa que la tabla no da: permite preguntarse **cuánto aguanta la decisión** si las probabilidades estaban mal. Si la probabilidad de demanda baja sube y el resto se reparte en la misma proporción (3 a 5 entre alta y media), el valor esperado de abrir es $70 - 130\,q$ y el de compartir, $41{,}25 - 51{,}25\,q$, donde $q$ es la probabilidad de demanda baja. Con $q = 0{,}2$ dan 44 y 31, como arriba. Se igualan en $q \approx 0{,}365$: por encima de eso conviene compartir, y por encima de $q = 0{,}805$ (donde la ruta compartida vale 0) conviene no abrir. Es decir, **la decisión de abrir aguanta** hasta que la probabilidad de demanda baja casi se duplica respecto de la estimada. Mirar ese margen vale más que discutir si es 0,2 o 0,25.

> **Laboratorio interactivo: Un árbol de decisión para abrir una ruta nueva: cambia las probabilidades y mira qué rama gana**
>
> Con 30 %, 50 % y 20 % salen 44, 31 y 0, y gana abrir. Sube la probabilidad de demanda baja a 45 % y mira cambiar la ganadora a la ruta compartida (con 30 % de alta, abrir da 19 y compartida 21). Después activa «Aversión media» (R = 100): con las mismas probabilidades de siempre, la ruta compartida vale más para esta empresa que abrir. En la gráfica de abajo, la línea punteada es la probabilidad elegida y los cruces entre las curvas son los puntos donde cambia la mejor acción.
>
> Pagos en miles de USD por año, con demanda alta, media y baja: abrir 120, 40 y −60; ruta compartida 60, 30 y −10; no abrir 0. La probabilidad de demanda media es lo que queda. Con aversión al riesgo, cada acción vale su equivalente de certeza −R · ln Σ p · e^−x/R, que con R muy grande es el valor esperado. La gráfica de abajo reparte lo que no es «baja» entre alta y media en la proporción que elijas arriba.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-lab-1

## El valor de la información perfecta y de la muestra

Antes de abrir la ruta, la distribuidora puede encargar un estudio de mercado. ¿Cuánto vale? La respuesta tiene un techo exacto. Imagina que un adivino, que nunca se equivoca, le dice a la distribuidora qué demanda va a haber **antes** de decidir. Con ese aviso se elegiría lo mejor para cada caso: si la demanda va a ser alta, abrir (120); si media, abrir (40); si baja, no abrir (0). Como el adivino avisa «alta» el 30 % de las veces, «media» el 50 % y «baja» el 20 %:

$$
\text{VE con información perfecta} = 0{,}3 \times 120 + 0{,}5 \times 40 + 0{,}2 \times 0 = 56
$$

Sin información, lo mejor es 44. La diferencia es el **valor esperado de la información perfecta** (*expected value of perfect information*, VEIP, que en inglés se abrevia EVPI):

$$
\text{VEIP} = 56 - 44 = 12 \text{ mil USD al año.}
$$

**Teorema 12.1** (la información nunca estorba). Para cualquier tabla de pagos y cualquier distribución de probabilidad, VEIP $\ge 0$, y VEIP $= 0$ cuando una misma acción es la mejor en todos los estados que tienen probabilidad positiva.

**Demostración · [Teorema 12.1](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#c12-veip).** Sea $u(a, i)$ el pago de la acción $a$ en el estado $i$, con probabilidad $p_i$. Para cualquier acción $a$ se cumple $u(a, i) \le \max_{a'} u(a', i)$ en cada estado; multiplicando por $p_i \ge 0$ y sumando, $\sum_i p_i\,u(a, i) \le \sum_i p_i \max_{a'} u(a', i)$. Eso vale para toda $a$, en particular para la que maximiza el lado izquierdo, y entonces $\max_a \mathrm{VE}(a) \le$ VE con información perfecta. Si una acción $a^*$ es la mejor en todos los estados de probabilidad positiva, ambos lados son iguales. $\blacksquare$

∎

*Diagrama: **Cuánto vale saber antes de decidir.** Arriba a la izquierda, el valor esperado sin información (44) y con información perfecta (36 + 20 + 0 = 56); la diferencia, 12, es el VEIP. Abajo a la izquierda, qué se haría con cada aviso. A la derecha, el valor de un estudio imperfecto según su fiabilidad: 0 cuando es tan malo que nunca cambia la decisión, y 12 cuando es perfecto.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-3))

El VEIP es un **techo**: ningún estudio, por bueno que sea, vale más de 12 mil USD. Si el estudio cuesta 15, no conviene aunque nunca se equivoque. Los estudios reales se equivocan, y su valor se llama **valor esperado de la información de la muestra** (*expected value of sample information*, VEIM). Se calcula con la **regla de Bayes** (*Bayes' rule*), que corrige una probabilidad a la luz de una evidencia nueva. Supón un estudio de **fiabilidad** (*reliability*) del 80 %: acierta el estado con probabilidad 0,8, y reparte el resto en partes iguales entre los otros dos (0,1 cada uno). Para cada respuesta posible del estudio se calcula la probabilidad de cada estado y la mejor acción:

| El estudio dice | Probabilidad de esa respuesta | Mejor acción y su valor esperado | Aporta (probabilidad × valor) |
|---|---|---|---|
| «alta» | 0,31 | abrir, 95,5 | 29,6 |
| «media» | 0,45 | abrir, 40,9 | 18,4 |
| «baja» | 0,24 | ruta compartida, 7,1 | 1,7 |

La probabilidad de «alta» sale de $0{,}3 \times 0{,}8 + 0{,}5 \times 0{,}1 + 0{,}2 \times 0{,}1 = 0{,}31$, y con esa respuesta, la probabilidad de demanda alta sube de 0,3 a $0{,}24/0{,}31 = 0{,}77$. La suma de la última columna es **49,7**, y el estudio vale $49{,}7 - 44 = 5{,}7$ mil USD, casi la mitad del VEIP. Lo que cambia con el estudio es que, cuando dice «baja», ya no se abre: se comparte, y se evita la pérdida. Con fiabilidad del 90 % vale 8,0; del 70 %, 3,55; del 60 %, 1,4; y con fiabilidad del 50 % o menos no cambia nunca la decisión (siempre se abriría) y no vale nada.

> **Laboratorio interactivo: Cuánto pagarías por un estudio de mercado: el valor de la información en vivo**
>
> Con fiabilidad de 100 % y precio 0, el estudio es perfecto y vale 12: el VEIP del capítulo. Baja la fiabilidad a 80 % y mira que vale 5,7; la tabla muestra qué dice el estudio y qué se haría con cada respuesta. Bájala a 50 % y mira que ya no cambia la decisión. Sube el precio a 6 con fiabilidad de 80 % y mira que ya no conviene contratarlo.
>
> El estudio de mercado dice «alta», «media» o «baja». Con fiabilidad r, acierta el estado con probabilidad r y reparte el resto a partes iguales entre los otros dos. Por cada respuesta se calcula la probabilidad posterior (regla de Bayes) y se elige la mejor acción; el valor esperado con el estudio es la suma, sobre las tres respuestas, de la probabilidad de la respuesta por el valor de su mejor acción. El estudio vale lo que sube ese número sobre los 44 de decidir sin él.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-lab-2

## Utilidad y aversión al riesgo

El valor esperado trata igual un dólar ganado y un dólar perdido, y esa es una mala descripción de cómo decide casi todo el mundo. Una moneda que gana 100.000 USD o pierde 50.000 tiene valor esperado positivo (+25.000), y pocas personas la aceptan: perder la mitad de lo que se tiene duele más de lo que alegra ganar el doble. Abrir la ruta tiene una probabilidad de 20 % de perder 60 mil.

Daniel Bernoulli lo señaló en 1738 con un juego, la **paradoja de San Petersburgo** (*St. Petersburg paradox*): se lanza una moneda hasta que sale cara, y se paga $2^n$ si sale en el lanzamiento $n$. El valor esperado es infinito, y nadie pagaría mucho por jugar. Su explicación fue que lo que importa no es el dinero sino su **utilidad** (*utility*), y que cada dólar adicional vale menos que el anterior. John von Neumann y Oskar Morgenstern lo formalizaron en 1944: si las preferencias de una persona cumplen unos axiomas de coherencia, existe una función de utilidad $u$ tal que elige la acción de mayor **utilidad esperada** (*expected utility*).

Una utilidad **cóncava** (que sube cada vez más despacio) describe a quien tiene **aversión al riesgo** (*risk aversion*). Una muy usada es la **exponencial**:

$$
u(x) = 1 - e^{-x/R},
$$

donde $R$ es la **tolerancia al riesgo** (*risk tolerance*, en las mismas unidades que el pago): mide cuánto se atreve a arriesgar quien decide. Una regla práctica atribuida a Ronald Howard: $R$ es la cantidad tal que se acepta justo la moneda que gana $R$ o pierde $R/2$ con igual probabilidad. Con $R$ muy grande la curva es casi recta y la persona es neutral al riesgo; con $R$ pequeña, muy aversa.

La utilidad esperada se vuelve a dinero con el **equivalente de certeza** (*certainty equivalent*): la cantidad segura que da la misma utilidad que la lotería, $\mathrm{CE} = u^{-1}(\mathbb{E}[u])$. Con la utilidad exponencial, $\mathrm{CE} = -R \ln \mathbb{E}\!\left[e^{-X/R}\right]$. La diferencia entre el valor esperado y el equivalente de certeza es la **prima de riesgo** (*risk premium*): lo que se pagaría para no correr el riesgo.

Con $R = 100$ mil USD, abrir la ruta tiene utilidad esperada $1 - \bigl(0{,}3\,e^{-1{,}2} + 0{,}5\,e^{-0{,}4} + 0{,}2\,e^{0{,}6}\bigr) = 0{,}21$, que equivale a recibir **23,6** con certeza, pese a que su valor esperado es 44: la prima de riesgo es 20,4. La ruta compartida, de menor riesgo, tiene un equivalente de **28,0** (valor esperado 31). Con aversión media, **conviene compartir**. La respuesta se invierte con tolerancia mayor: con $R = 200$ los equivalentes son 33,9 y 29,5 (gana abrir), y con $R = 50$, 4,4 y 24,8 (gana compartir con holgura). El cambio ocurre en $R \approx 133$.

*Diagrama: **Utilidad y aversión al riesgo.** La curva es $u(x) = 1 - e^{-x/100}$. Los puntos rojos son los tres pagos de abrir la ruta. La utilidad esperada de la lotería (0,21, la línea punteada horizontal) corresponde a 23,6 en el eje del pago, mucho menos que el valor esperado de 44: la diferencia es la prima de riesgo. A la derecha, la tabla comparada con la ruta compartida.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-4))

Es útil recordar cuándo el valor esperado **sí** es adecuado: cuando la decisión es pequeña frente al capital de la empresa y se repite muchas veces, de modo que los buenos y malos resultados se compensan. Cuando la decisión es grande y única (una ruta nueva, una planta), la aversión al riesgo importa.

### Práctica (en la terminal): Compara los criterios, el valor de la información y la aversión al riesgo con unas pocas líneas

Con el entorno virtual de la carpeta `operaciones` activo (si no lo tienes, créalo como en el capítulo [1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html) e instala `numpy` con los comandos de abajo), guarda este programa como `decisiones.py`. Solo lee la tabla de pagos que está dentro del programa y escribe en la terminal.

```
import math
import numpy as np

# La ruta nueva (miles de USD por año). Estados: demanda alta, media y baja
estados = ["alta", "media", "baja"]
prob = np.array([0.3, 0.5, 0.2])
acciones = ["abrir", "ruta compartida", "no abrir"]
pagos = np.array([[120, 40, -60],
                  [60, 30, -10],
                  [0, 0, 0]], dtype=float)

ve = pagos @ prob
print("Valor esperado:      ", dict(zip(acciones, ve.tolist())))
print("Maximin (lo peor):   ", dict(zip(acciones, pagos.min(axis=1).tolist())))
arrepentimiento = pagos.max(axis=0) - pagos
print("Arrepentimiento máx.:", dict(zip(acciones, arrepentimiento.max(axis=1).tolist())))
for alfa in (0.3, 0.5, 0.7):
    h = alfa * pagos.max(axis=1) + (1 - alfa) * pagos.min(axis=1)
    print(f"Hurwicz alfa = {alfa}:", dict(zip(acciones, np.round(h, 1).tolist())))

con_informacion = pagos.max(axis=0) @ prob
print(f"\nCon información perfecta: {con_informacion:.0f}; sin ella: {ve.max():.0f}; VEIP = {con_informacion - ve.max():.0f}")

# Aversión al riesgo: utilidad exponencial u(x) = 1 - exp(-x / R); R grande es neutralidad
print("\nEquivalente de certeza según la tolerancia al riesgo R:")
for R in (200, 100, 50):
    ce = [-R * math.log((prob * np.exp(-fila / R)).sum()) + 0.0 for fila in pagos]
    print(f"R = {R:3d}:", dict(zip(acciones, np.round(ce, 1).tolist())))
```

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
pip install numpy
python decisiones.py

# macOS y Linux
cd operaciones
source .venv/bin/activate
pip install numpy
python3 decisiones.py
```

1. Compara los valores esperados con los de la sección 2 y los arrepentimientos con los de la tabla.
2. Cambia las probabilidades de `prob` a `[0.1, 0.4, 0.5]` y mira qué acción gana en valor esperado.
3. Agrega `R = 130` y `R = 140` a la lista del final y mira cómo cambia la decisión entre las dos.

**Qué observar:** que cada criterio elige una acción distinta (maximin, no abrir; arrepentimiento, empate; valor esperado, abrir), que el VEIP es 12 y que, al bajar la tolerancia al riesgo de 200 a 100, el equivalente de certeza de abrir cae de 33,9 a 23,6 y la ruta compartida pasa a ganar. Con `[0.1, 0.4, 0.5]` los valores esperados son −2 y 13: ya no conviene abrir.

## Programación estocástica de dos etapas

El árbol de decisión sirve cuando las acciones son pocas. Cuando la decisión es un plan con muchas variables (cuántos camiones, cuántas horas), cada acción es un vector, y la elección se escribe como un **programa lineal** con incertidumbre. La forma más usada es la **programación estocástica de dos etapas** (*two-stage stochastic programming*), que George Dantzig y E. M. L. Beale propusieron de forma independiente en 1955. Se llama de dos etapas porque la decisión se parte en dos tiempos:

1. **Primera etapa** («aquí y ahora»): se decide **antes** de conocer el azar. No puede depender del escenario, porque todavía no se sabe cuál será.
2. **Segunda etapa** (**recurso**, *recourse*): se conoce el escenario y se **corrige** lo que haga falta, a un costo. Cada escenario tiene su propia decisión de segunda etapa.

> **Imagínalo así.** Reservar la mesa de un banquete. Hoy, sin saber cuántos invitados vendrán, se reservan 8 mesas a precio fijo (primera etapa). El día del evento se sabe cuántos llegaron, y si faltan mesas, se alquilan más por el doble de precio (recurso). Reservar muchas mesas desperdicia dinero si llegan pocos; reservar pocas obliga a alquilar caro si llegan muchos. Lo que se busca es el mínimo **costo esperado**.

Es el caso de la ruta nueva si se abre y hay que decidir cuántos viajes diarios de flota propia contratar. Un viaje de capacidad propia cuesta 100 USD por día (se paga se use o no), y los viajes que falten se alquilan a 160 USD. La demanda de la ruta tiene tres escenarios, con las mismas probabilidades de la sección 2: **alta**, 12 viajes diarios (0,3); **media**, 8 (0,5); **baja**, 5 (0,2). Los 100, 160 y esos viajes son cifras de este ejemplo. Sea $x$ la flota propia (primera etapa) y $y_s$ los viajes alquilados en el escenario $s$ (segunda etapa). El modelo, en su **forma extensiva** (*extensive form*; se escriben juntos todos los escenarios), es:

$$
\min\; 100\,x + 0{,}3\,(160\,y_{\text{alta}}) + 0{,}5\,(160\,y_{\text{media}}) + 0{,}2\,(160\,y_{\text{baja}}) \quad \text{s.a.}\quad x + y_s \ge d_s \ \ \forall s,\quad x, y_s \ge 0
$$

Es un programa lineal de cuatro variables, que HiGHS resuelve al instante. El óptimo es **$x = 8$ viajes propios**, $y_{\text{alta}} = 4$ y los otros dos escenarios sin alquiler, con costo esperado de **992 USD por día** ($800 + 0{,}3 \times 160 \times 4$).

*Diagrama: **Dos etapas.** Primero se compromete la flota propia (100 USD por viaje y día). Luego el azar revela la demanda, y en cada escenario se alquila lo que falte (160 USD por viaje). El costo esperado de contratar 8 viajes es 992 USD por día; tratar la demanda media (8,6) como segura da 1.023,2.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-5))

Se aprende algo comparándolo con lo que haría quien ignora la incertidumbre y planea con la demanda media, $0{,}3 \times 12 + 0{,}5 \times 8 + 0{,}2 \times 5 = 8{,}6$ viajes: contrata 8,6 y cuando llega el escenario alto alquila 3,4. Su costo esperado real es $860 + 0{,}3 \times 160 \times 3{,}4 = 1.023{,}2$. La diferencia, $1.023{,}2 - 992 = 31{,}2$ USD por día, es el **valor de la solución estocástica** (*value of the stochastic solution*): lo que se gana por modelar la incertidumbre en lugar de promediarla. Y el valor de la información perfecta sale igual que antes: quien supiera la demanda de antemano contrataría justo lo necesario cada día, a 860 USD de promedio; el VEIP de la flota es $992 - 860 = 132$.

Esta forma es el vendedor de periódicos del capítulo [11](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) con otro vestido. Contratar un viaje propio de más ahorra 60 USD (160 − 100) si hace falta, y cuesta 100 si no, de modo que la razón crítica es $60/160 = 0{,}375$, y la mejor flota es la menor cuya probabilidad acumulada llega a 0,375: la demanda de 8 viajes ($F(5) = 0{,}2 < 0{,}375 \le F(8) = 0{,}7$). Los problemas con muchas variables siguen el mismo patrón, pero el modelo crece con el número de escenarios. Para miles de ellos se usa la **descomposición de Benders** (*Benders decomposition*), que aquí se llama método en L (*L-shaped method*), o se toma una muestra de escenarios.

## Juegos de suma cero: el teorema minimax de von Neumann resuelto con programación lineal

Hasta aquí la incertidumbre venía de la naturaleza, que no tiene intereses. Ahora el que decide se enfrenta a **otro que también decide** y cuyo interés es contrario. La **teoría de juegos** (*game theory*) estudia ese caso; el más sencillo es el **juego de suma cero** (*zero-sum game*) de dos jugadores: lo que gana uno lo pierde el otro. John von Neumann resolvió su forma básica en 1928.

Un ejemplo: dos mayoristas se disputan un mismo cliente grande y cada uno prepara su oferta del mes en secreto, entre dos posibles. La **fila** elige entre dos estrategias y la **columna** también; el pago es lo que gana la fila (en miles de USD al mes) y lo pierde la columna:

$$
A = \begin{pmatrix} 3 & -1 \\ -2 & 4 \end{pmatrix}
$$

¿Qué debe jugar la fila? Si juega la fila 1, el peor caso es $-1$; si juega la 2, es $-2$: el **maximin** es $-1$. ¿Y la columna? Si juega la columna 1, lo peor que le puede pasar (para ella) es perder 3; con la 2, perder 4: el **minimax** es 3. Como $-1 \ne 3$, **no hay punto de silla** (*saddle point*, una pareja de estrategias puras estable), y ninguna **estrategia pura** (*pure strategy*, jugar siempre lo mismo) sirve: quien la juegue será previsible y el otro lo explotará. La solución es **mezclar**: jugar con probabilidades, una **estrategia mixta** (*mixed strategy*).

Si la fila juega la fila 1 con probabilidad $p$, gana $3p - 2(1-p) = 5p - 2$ contra la columna 1 y $-p + 4(1-p) = 4 - 5p$ contra la columna 2. La columna responderá con lo que más le convenga, así que la fila **asegura** el menor de los dos, y quiere el $p$ que lo hace máximo. Eso ocurre donde las dos rectas se cruzan: $5p - 2 = 4 - 5p$, es decir, $p = 0{,}6$, con ganancia asegurada de **1**. La columna hace lo mismo con su probabilidad $q$ de jugar la columna 1: $3q - (1 - q) = -2q + 4(1 - q)$, que da $q = 0{,}5$ y el mismo valor 1. El **valor del juego** es 1: la fila gana 1 por partida en promedio, y ninguno puede mejorar cambiando solo.

*Diagrama: **Un juego de suma cero 2 × 2.** La matriz, arriba a la izquierda. A la derecha, lo que gana la fila según su probabilidad $p$ de jugar la fila 1: la recta rosa es contra la columna 1 y la verde, contra la columna 2. La línea gruesa es el mínimo de las dos, lo que la fila asegura, y su punto más alto, en $p = 0{,}6$, vale 1. Abajo a la izquierda, por qué no hay punto de silla.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-6))

Que siempre exista una solución así es el **teorema minimax de von Neumann**: en todo juego de suma cero entre dos jugadores con un número finito de estrategias, lo mejor que puede asegurar la fila es igual a lo peor que puede perder la columna. Cada jugador resuelve un programa lineal, y los dos son duales (capítulo [4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html)). Von Neumann lo vio en 1947, cuando Dantzig le describió el símplex.

**Teorema 12.2** (minimax de von Neumann). Sea $A$ una matriz $m \times n$. Existen vectores de probabilidad $p^* \in \mathbb{R}^m$ y $q^* \in \mathbb{R}^n$ y un número $v$ tales que

$$
\max_{p}\ \min_{j}\ (p^{\top}A)_j \;=\; v \;=\; \min_{q}\ \max_{i}\ (Aq)_i,
$$

donde $p$ y $q$ recorren los vectores de probabilidad. Además, $v$ se obtiene resolviendo un programa lineal.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#c12-minimax).** Se suma a todos los pagos una constante para que $A$ tenga todas las entradas positivas; esto suma esa constante a todos los valores y no cambia las estrategias óptimas. Como todas las entradas son positivas, $v > 0$. Se plantean los dos programas:

- Primal: $\min \sum_i x_i$ sujeto a $A^{\top}x \ge \mathbf{1}$, $x \ge 0$.
- Dual: $\max \sum_j y_j$ sujeto a $A\,y \le \mathbf{1}$, $y \ge 0$.

Son un par primal-dual del capítulo [4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html). Ambos son factibles: en el dual, $y = 0$; en el primal, $x = t\mathbf{1}$ con $t$ grande, porque las entradas de $A$ son positivas. Por la dualidad fuerte tienen el mismo valor óptimo $z^* > 0$. Sea $x^*$ el primal óptimo. Entonces $p^* = x^*/z^*$ es un vector de probabilidad y cumple $(p^{*\top}A)_j \ge 1/z^*$ para toda columna $j$: la fila asegura $1/z^*$ jugando $p^*$. Sea $y^*$ el dual óptimo. Entonces $q^* = y^*/z^*$ es un vector de probabilidad y $(Aq^*)_i \le 1/z^*$ para toda fila $i$: la columna jamás pierde más de $1/z^*$ jugando $q^*$. Como siempre máx-mín $\le$ mín-máx, y aquí la fila asegura al menos $1/z^*$ mientras la columna concede a lo sumo $1/z^*$, los dos extremos son iguales: $v = 1/z^*$. $\blacksquare$

∎

Para el juego del ejemplo, el programa de la fila escrito sin el truco de la constante es

$$
\max\ v \quad \text{s.a.}\quad 3p_1 - 2p_2 \ge v,\quad -p_1 + 4p_2 \ge v,\quad p_1 + p_2 = 1,\quad p \ge 0,
$$

y su solución es $p = (0{,}6;\ 0{,}4)$ con $v = 1$. Los precios sombra de sus dos restricciones son $(0{,}5;\ 0{,}5)$: justo la estrategia mixta de la columna, $q = (0{,}5;\ 0{,}5)$. Es la dualidad en acción: el dual del programa de un jugador **es** el programa del otro.

> **Laboratorio interactivo: Un juego de suma cero de 2×2: mueve los pagos y mira la estrategia mixta óptima de cada jugador**
>
> Con los pagos del capítulo (3, −1, −2, 4) salen p = 0,6, q = 0,5 y valor 1, y el símplex propio coincide con la fórmula. Mueve un pago y mira cómo se desplaza el punto donde se cruzan las rectas. Pulsa «Un juego con punto de silla»: la fila y la columna tienen una estrategia pura estable y la mezcla desaparece.
>
> Los pagos son lo que gana la fila y pierde la columna. La fila elige su probabilidad p de jugar la fila 1 para asegurar lo máximo posible contra la mejor respuesta de la columna; la columna hace lo mismo con q, para perder lo mínimo. La respuesta se calcula de dos formas: con la fórmula cerrada del 2 × 2 y con un símplex propio sobre el programa lineal del juego (se desplazan los pagos para que todos sean positivos, se maximiza la suma de las variables y el valor es el inverso de esa suma). Las dos deben coincidir.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-lab-3

### Práctica (en la terminal): Resuelve la flota de dos etapas con PuLP y el juego como programa lineal con SciPy

Con el entorno virtual de la carpeta `operaciones` activo (si no lo tienes, créalo como en el capítulo [1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html) e instala los paquetes con los comandos de abajo), guarda este programa como `dos_etapas_y_juego.py`. Está escrito para PuLP 4, que ya no trae el solucionador CBC (el que traía hasta la versión 3) y usa HiGHS por omisión: las variables se crean con `add_variable`. Solo calcula y escribe en la terminal.

```
import numpy as np
import pulp
from scipy.optimize import linprog

# ---- Programación estocástica de dos etapas: viajes diarios de flota propia para la ruta nueva
prob = {"alta": 0.3, "media": 0.5, "baja": 0.2}
demanda = {"alta": 12, "media": 8, "baja": 5}      # viajes por día que pide cada escenario
propio, alquilado = 100, 160                        # USD por viaje de capacidad y día

m = pulp.LpProblem("flota_ruta_nueva", pulp.LpMinimize)
x = m.add_variable("propios", lowBound=0)                                        # primera etapa
y = {e: m.add_variable(f"alquilados_{e}", lowBound=0) for e in prob}            # segunda etapa, por escenario
m.setObjective(propio * x + pulp.lpSum(prob[e] * alquilado * y[e] for e in prob))
for e in prob:
    m.addConstraint(x + y[e] >= demanda[e], f"cubrir_{e}")
m.solve(pulp.HiGHS(msg=False))
print(f"Flota propia óptima: {x.value():.1f} viajes por día; costo esperado {m.objective.value():.1f} USD por día")
for e in prob:
    print(f"  si la demanda es {e}: alquila {y[e].value():.1f} viajes")

media = sum(prob[e] * demanda[e] for e in prob)
costo_media = propio * media + sum(prob[e] * alquilado * max(demanda[e] - media, 0) for e in prob)
print(f"Con la demanda media ({media:.1f}) como si fuera segura: {costo_media:.1f} USD; el valor de la solución estocástica es {costo_media - m.objective.value():.1f}")

# ---- Juego de suma cero 2 x 2: max v tal que (M^T p)_j >= v, p suma 1
M = np.array([[3, -1], [-2, 4]], dtype=float)
r = linprog(c=[0, 0, -1],                                # variables: p1, p2, v
            A_ub=[[-M[0, j], -M[1, j], 1] for j in range(2)], b_ub=[0, 0],
            A_eq=[[1, 1, 0]], b_eq=[1],
            bounds=[(0, None), (0, None), (None, None)], method="highs")
print(f"\nFila: juega la primera con p = {r.x[0]:.2f}, valor del juego = {r.x[2]:.2f}")
# Los multiplicadores de las dos restricciones son la estrategia de la columna
print("Columna: juega la primera con q =", round(-r.ineqlin.marginals[0], 2))
```

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
pip install pulp highspy scipy numpy
python dos_etapas_y_juego.py

# macOS y Linux
cd operaciones
source .venv/bin/activate
pip install pulp highspy scipy numpy
python3 dos_etapas_y_juego.py
```

1. Cambia el alquiler `alquilado = 160` por `alquilado = 120` y mira cuánto baja la flota propia óptima.
2. Cambia `M` por `[[3, 2], [-1, 1]]`: ¿qué valor y qué estrategia da el programa?

**Qué observar:** que la flota óptima es 8 viajes propios, que el único escenario con alquiler es el de demanda alta (4 viajes), que el costo esperado es 992 y que el valor de la solución estocástica es 31,2, como en el capítulo. En el juego, $p = 0{,}60$, el valor es 1,00 y $q = 0{,}5$ sale de los multiplicadores del mismo programa, que es la dualidad del teorema. Con alquiler 120 la razón crítica es $20/120 = 0{,}167$ y la flota baja a 5; con `[[3, 2], [-1, 1]]` hay punto de silla y la solución es $p = 1$, valor 2.

## Juegos no cooperativos y el equilibrio de Nash

En un juego de suma cero lo que gana uno lo pierde el otro, y no hay nada que negociar. La mayoría de las situaciones reales no son así: dos distribuidoras que compiten por los mismos clientes pueden ganar o perder las dos. Son **juegos no cooperativos** (*non-cooperative games*): cada jugador decide por su cuenta, buscando su propio pago, sin acuerdos que obliguen. Ya no basta un número; cada celda de la matriz lleva **un pago por jugador**.

El ejemplo clásico es el **dilema del prisionero** (*prisoner's dilemma*), que se formuló en RAND (un centro de investigación de Estados Unidos) en 1950. Con la distribuidora: dos mayoristas atienden a las mismas tiendas y cada una decide su política de precios, **mantener** el precio o **bajarlo**. Los pagos, en miles de USD al mes, son (lo que gana la distribuidora, lo que gana la otra):

|  | La otra mantiene | La otra baja |
|---|---|---|
| **Mantengo** | (3, 3) | (0, 5) |
| **Bajo** | (5, 0) | (1, 1) |

Si las dos mantienen, ambas ganan 3. Pero si la otra mantiene, bajar da 5 en vez de 3; y si la otra baja, bajar da 1 en vez de 0. **Bajar es mejor sea lo que sea que haga la otra**: se llama **estrategia dominante** (*dominant strategy*). Las dos razonan igual, bajan, y terminan en (1, 1), peor que el (3, 3) que tenían a la vista. Cada decisión es racional, pero el resultado conjunto no lo es.

La idea general es el **equilibrio de Nash** (*Nash equilibrium*), de John Nash (1950): una combinación de estrategias, una por jugador, tal que **ningún jugador gana cambiando su estrategia por sí solo** mientras los demás mantienen la suya. En el dilema, (bajar, bajar) es el único equilibrio: si la otra baja, mantener da 0 y bajar da 1. En cambio (mantener, mantener) no lo es, porque cualquiera gana al desviarse (de 3 a 5). Para encontrar los equilibrios de dos jugadores se subraya, en cada columna, el mejor pago de la fila, y en cada fila, el mejor de la columna: las celdas con los dos números subrayados son los equilibrios.

*Diagrama: **El dilema de los precios.** Cada celda tiene el pago de cada una. El subrayado rojo marca la mejor respuesta de cada jugadora a lo que hace la otra. La celda con los dos pagos subrayados, (bajar, bajar), es el equilibrio de Nash, que no es lo que más conviene a las dos: (3, 3) sería mejor para ambas. A la derecha, el razonamiento de cada una.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html#12-diagrama-7))

No todos los juegos tienen un equilibrio en estrategias puras. El teorema de Nash (1950) dice que **todo juego finito tiene al menos un equilibrio**, si se permiten estrategias mixtas; los juegos de suma cero son el caso particular donde el equilibrio coincide con la solución minimax. Hay juegos con varios equilibrios. Por ejemplo, si dos distribuidoras pueden abrir una ruta al mismo barrio, y el barrio solo da para una, los pagos pueden ser (−2, −2) si abren las dos, (4, 0) si abre solo una y (0, 0) si ninguna. Hay dos equilibrios puros (abre una y la otra no) y uno mixto, en que cada una abre con probabilidad 2/3 (que es la que hace indiferente a la otra: $-2q + 4(1-q) = 0$), con pago esperado 0. Quién se queda con la ruta depende de quién se comprometa primero.

Calcular un equilibrio de Nash en juegos grandes es difícil: la clase de complejidad que lo describe se llama PPAD (*polynomial parity arguments on directed graphs*), y se demostró en 2006 que es completo en ella: Daskalakis, Goldberg y Papadimitriou lo probaron para tres y cuatro jugadores, y Chen y Deng, para dos.

> **En la práctica.** **Dónde vive la idea.** Los árboles de decisión se usan en exploración de petróleo y evaluación de proyectos. La programación estocástica de dos etapas es corriente en planeación de energía (cuántas centrales mantener ante demanda y precios inciertos), en logística y en finanzas; los modelos se escriben en lenguajes de modelado como PuLP y Pyomo (bibliotecas de Python) o JuMP (del lenguaje Julia) y se resuelven con HiGHS (*High-performance Software for linear optimization*) u otros solucionadores. La teoría de juegos sostiene el diseño de subastas: el espectro de radio se vende con subastas diseñadas con ella (Paul Milgrom y Robert Wilson recibieron el Nobel de Economía de 2020 por su teoría de subastas). En Python, la biblioteca `nashpy` (por Nash y Python) calcula equilibrios de juegos de dos jugadores.

## La idea clave

Decidir con incertidumbre es comparar **distribuciones de resultados**, no un solo número. Sin probabilidades, los criterios (maximin, arrepentimiento, Hurwicz) discrepan porque expresan actitudes distintas. Con probabilidades, el árbol de decisión elige el mayor valor esperado (44 para abrir la ruta), el VEIP (12) pone un techo a lo que vale saber antes de decidir, y la utilidad cambia la respuesta cuando el riesgo importa (con $R = 100$ gana la ruta compartida). La programación estocástica de dos etapas separa lo que se decide ahora de lo que se corrige después, y el vendedor de periódicos es su caso más sencillo. Y cuando la incertidumbre es otra persona que decide, el teorema minimax dice que los juegos de suma cero se resuelven con un programa lineal y su dual, y el equilibrio de Nash generaliza la idea a los juegos en que los intereses no son opuestos.

## Pruébate

### Pruébate

- **La tabla de pagos es [[10, 2], [6, 5]] (filas: acciones; columnas: estados). ¿Qué elige maximin y qué elige el minimax de arrepentimiento?**
  Respuesta: Maximin: los peores pagos son 2 y 5, así que elige la fila 2. Arrepentimientos: [[0, 3], [4, 0]]; el máximo de cada fila es 3 y 4, así que el minimax de arrepentimiento elige la fila 1. Los criterios discrepan.
- **Con probabilidades 0,1 / 0,4 / 0,5 para demanda alta, media y baja, ¿qué acción gana por valor esperado en la ruta nueva?**
  Respuesta: Abrir vale $12 + 16 - 30 = -2$, la ruta compartida $6 + 12 - 5 = 13$ y no abrir 0: gana compartir.
- **¿Por qué el VEIP nunca es negativo?**
  Respuesta: Porque con información se puede elegir al menos la misma acción que sin ella, y en cada estado se escoge la mejor; el promedio de los mejores pagos no puede quedar por debajo del mejor promedio.
- **Un estudio de mercado de fiabilidad 80 % vale 5,7 mil USD. ¿Conviene contratarlo si cobra 4? ¿Y si cobra 6?**
  Respuesta: A 4 conviene (queda una ganancia neta de 1,7); a 6 no (se pierden 0,3). Tampoco valdría más de 12 ni con fiabilidad perfecta.
- **En el juego [[3, −1], [−2, 4]], si la fila juega la fila 1 con probabilidad 0,5, ¿cuánto asegura?**
  Respuesta: Contra la columna 1 gana $5 \times 0{,}5 - 2 = 0{,}5$ y contra la columna 2, $4 - 2{,}5 = 1{,}5$. La columna elegirá la 1, así que la fila asegura 0,5: menos que el valor 1 que logra con $p = 0{,}6$.
- **¿Por qué (mantener, mantener) no es un equilibrio de Nash en el dilema de los precios?**
  Respuesta: Porque cada una gana desviándose: si la otra mantiene, bajar da 5 en vez de 3.
- **¿Por qué la decisión de primera etapa no puede depender del escenario?**
  Respuesta: Porque se toma antes de conocer el azar; solo la segunda etapa, el recurso, sabe cuál escenario ocurrió.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la teoría de la prospectiva (*prospect theory*) de Kahneman y Tversky sobre cómo deciden las personas, y en qué se aparta de la utilidad esperada?
   Pista: busca «prospect theory loss aversion Kahneman Tversky 1979».
2. ¿Qué es la paradoja de Allais y qué muestra sobre los axiomas de von Neumann y Morgenstern?
   Pista: busca «Allais paradox independence axiom».
3. ¿En qué se diferencian la optimización robusta y la programación estocástica, y cuándo se prefiere cada una?
   Pista: busca «robust optimization versus stochastic programming uncertainty set».
4. ¿Qué fue el torneo de Axelrod del dilema del prisionero repetido y por qué ganó la estrategia «ojo por ojo»?
   Pista: busca «Axelrod tournament tit for tat 1980».
5. ¿Qué es un equilibrio perfecto en subjuegos y por qué importa en juegos que se juegan por turnos?
   Pista: busca «subgame perfect equilibrium Selten backward induction».

## Para saber más

### Para saber más

- [Wikipedia, «Minimax theorem»](https://en.wikipedia.org/wiki/Minimax_theorem) · el teorema de von Neumann y su relación con la programación lineal, en inglés
- [Wikipedia, «Nash equilibrium»](https://en.wikipedia.org/wiki/Nash_equilibrium) · la definición, los ejemplos y la existencia, en inglés
- [Wikipedia, «Expected utility hypothesis»](https://en.wikipedia.org/wiki/Expected_utility_hypothesis) · la utilidad esperada y la paradoja de San Petersburgo, en inglés
- [Wikipedia, «Stochastic programming»](https://en.wikipedia.org/wiki/Stochastic_programming) · la forma de dos etapas, el recurso y los métodos de solución, en inglés
- [Documentación de nashpy](https://nashpy.readthedocs.io) · cómo calcular equilibrios de juegos de dos jugadores en Python, en inglés
