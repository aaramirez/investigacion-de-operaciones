---
titulo: "Programación lineal: la geometría de la región factible"
curso: "Investigación de operaciones"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Programación lineal: la geometría de la región factible

*Entre todos los planes de armado posibles de la semana hay infinitos, y sin embargo el mejor siempre está en una esquina. Este capítulo dibuja el plan de la distribuidora en el plano, lo resuelve con una regla y una recta que se desliza, y demuestra por qué funciona: la región de planes factibles es un poliedro convexo y, si el objetivo tiene un máximo, ese máximo se alcanza en uno de sus vértices. Es el teorema que justifica el método símplex, y se demuestra completo, con una caminata de vértice en vértice que no pierde nunca el óptimo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html.

El material de Computación está en proceso de curado: puede tener errores.

## Forma general, forma canónica y forma estándar; variables de holgura y de exceso

> **Imagínalo así.** Los enchufes de distintos países tienen formas distintas, pero un adaptador los vuelve compatibles con el mismo aparato. Un problema lineal puede escribirse de muchas maneras (maximizar o minimizar, con $\le$, $\ge$ o $=$), y los algoritmos son como el aparato: esperan una sola forma. Las formas **canónica** y **estándar** son los adaptadores.

Una **programación lineal** (*linear programming*) o problema lineal pide maximizar o minimizar una función lineal de las variables $x_1, \ldots, x_n$ sujeta a restricciones lineales. En la **forma general** (*general form*) cada restricción puede ser $\le$, $\ge$ o $=$ y cada variable puede ser no negativa, no positiva o **libre** (*free*, de cualquier signo). Para trabajar con una sola manera de escribirlo se usan dos formas fijas, la **canónica** (*canonical form*) y la **estándar** (*standard form*), en notación de matrices con $c \in \mathbb{R}^n$, $A \in \mathbb{R}^{m \times n}$ y $b \in \mathbb{R}^m$:

$$
\textbf{Canónica (máximo):}\quad \max\ c^{\top}x \quad \text{s.a.}\quad Ax \le b,\ \ x \ge 0 \qquad\qquad \textbf{Estándar:}\quad \max\ c^{\top}x \quad \text{s.a.}\quad Ax = b,\ \ x \ge 0,\ b \ge 0.
$$

El plan semanal de la distribuidora, el modelo del [capítulo 1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html), ya está en forma canónica: $c = (40, 30)$ y

$$
A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \\ 1 & 0 \end{pmatrix}, \qquad b = \begin{pmatrix} 100 \\ 80 \\ 40 \end{pmatrix}.
$$

La forma estándar se obtiene con cuatro reglas, que muestra la figura:

- **Minimizar** $f$ equivale a **maximizar** $-f$: el óptimo es el mismo y el valor cambia de signo.
- Una restricción $a^{\top}x \ge b$ se multiplica por $-1$ y queda $(-a)^{\top}x \le -b$; una igualdad $a^{\top}x = b$ son dos desigualdades, $\le$ y $\ge$.
- Una variable **libre** se escribe como una diferencia de dos no negativas, $x = x^{+} - x^{-}$ con $x^{+}, x^{-} \ge 0$. Útil, por ejemplo, para el inventario neto, que puede ser positivo (hay mercancía) o negativo (faltan pedidos por entregar).
- Una desigualdad $\le$ se vuelve igualdad sumando una **variable de holgura** (*slack variable*) $s \ge 0$, lo que sobra del recurso; una desigualdad $\ge$ se vuelve igualdad restando una **variable de exceso** (*surplus variable*) $e \ge 0$, lo que se pasa del mínimo.

*Diagrama: **De la forma general a la estándar.** Tres cajas de izquierda a derecha: la forma general, la canónica y la estándar. El paso ① convierte la general en canónica (minimizar se vuelve maximizar el negativo, un ≥ se multiplica por −1, una igualdad son dos desigualdades y una variable libre se parte en dos no negativas). El paso ② añade holguras y excesos para tener igualdades. Abajo, el plan de armado en forma estándar: tres ecuaciones y cinco variables.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-diagrama-1))

Para el plan, se agrega una holgura a cada restricción:

$$
\begin{aligned}
2x_1 + x_2 + s_1 &= 100 && (s_1 = \text{horas de armado sin usar})\\
x_1 + x_2 + s_2 &= 80 && (s_2 = \text{horas de muelle sin usar})\\
x_1 + s_3 &= 40 && (s_3 = \text{palés de Caja Hogar de demanda sin atender})
\end{aligned}
$$

con $x_1, x_2, s_1, s_2, s_3 \ge 0$. El modelo ahora tiene 5 variables y 3 ecuaciones, y las holguras no son un truco de álgebra: dicen cuánto sobra de cada recurso. En el plan óptimo (que se verá en la sección 3) valen $(0, 0, 20)$: el armado y el muelle se agotan, y sobran 20 palés de demanda. Un pedido mínimo de 60 palés, $x_1 + x_2 \ge 60$, se escribiría $x_1 + x_2 - e = 60$, con $e$ los palés que se arman por encima del pedido.

## La región factible como poliedro convexo

> **Imagínalo así.** Un terreno cercado con varias vallas rectas es una región limitada por semiplanos: cada valla deja un lado permitido y el otro prohibido. El terreno es lo que queda permitido por todas a la vez. Si caminas en línea recta entre dos puntos del terreno, nunca sales de él: por eso se llama convexo.

Cada restricción $a^{\top}x \le b$ divide el espacio en dos mitades y deja una: un **semiespacio** (*half-space*), que en el plano es un semiplano. La **región factible** (*feasible region*, los planes que cumplen todas las restricciones) es la intersección de todos los semiespacios, incluidos los de $x_j \ge 0$.

**Definición 2.1** (conjunto convexo). Un conjunto $C \subseteq \mathbb{R}^n$ es **convexo** (*convex*) si para todo par de puntos $x, y \in C$ y todo $\lambda \in [0, 1]$, el punto $\lambda x + (1 - \lambda)y$ también está en $C$: el segmento entre dos puntos del conjunto queda dentro.

**Teorema 2.2** (la región factible es convexa). Todo semiespacio es convexo y toda intersección de conjuntos convexos es convexa. En consecuencia, la región factible $P = \{x : Ax \le b,\ x \ge 0\}$ es un conjunto convexo.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#c02-conv).** Sea $H = \{x : a^{\top}x \le \beta\}$ y sean $x, y \in H$, $\lambda \in [0, 1]$. Entonces $a^{\top}(\lambda x + (1-\lambda)y) = \lambda\, a^{\top}x + (1-\lambda)\, a^{\top}y \le \lambda\beta + (1-\lambda)\beta = \beta$, así que el punto está en $H$. Si $x$ e $y$ están en cada $C_k$ de una familia de convexos, el segmento que los une está en cada $C_k$, y por tanto en su intersección. $P$ es la intersección de los $m + n$ semiespacios de $Ax \le b$ y $-x_j \le 0$. $\blacksquare$

∎

Un conjunto que es la intersección de un número finito de semiespacios se llama **poliedro** (*polyhedron*); si además es acotado, **politopo** (*polytope*). En dos variables es un polígono; en tres, un sólido con caras planas. Sus partes tienen nombre:

**Definición 2.3** (vértice). Un punto $x \in P$ es un **vértice** (*vertex*, o **punto extremo**, *extreme point*) si no se puede escribir como $x = \lambda y + (1-\lambda)z$ con $y, z \in P$, $y \ne z$ y $0 < \lambda < 1$: no está en el interior de ningún segmento contenido en $P$.

En el plano, los vértices son las esquinas del polígono y las **aristas** (*edges*) son los lados que los unen. La figura dibuja la región del plan de armado y la compara con dos conjuntos: uno convexo y uno que no lo es.

*Diagrama: **Convexo y no convexo.** A la izquierda, un conjunto convexo: el segmento rojo entre dos de sus puntos queda dentro. En el centro, una media luna: el segmento entre dos de sus puntos sale. A la derecha, la región factible del plan de armado, la intersección de cinco semiplanos (armado, muelle, demanda de Caja Hogar y los dos ejes), con sus cinco vértices marcados y sus cinco aristas. Las rectas punteadas son las fronteras de las restricciones.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-diagrama-2))

Esa convexidad tiene una consecuencia práctica: el conjunto de planes óptimos de un problema lineal también es convexo (ejercicio 3), de modo que si dos planes distintos son óptimos, todos los planes intermedios lo son. Y nunca hay un óptimo «local» que no sea global, trampa que sí existe en problemas no convexos.

## Solución gráfica en dos variables: curvas de nivel del objetivo

Con dos variables se puede resolver un problema a mano, con regla y lápiz. El procedimiento es el mismo que sigue un mapa topográfico.

> **Imagínalo así.** Un mapa de montaña dibuja **curvas de nivel**: líneas que unen los puntos de la misma altura. Para llegar lo más alto posible sin salir de un parque, caminas cuesta arriba hasta que la siguiente curva ya cae fuera del parque. La función objetivo es la altura; la región factible, el parque; y como el objetivo es lineal, las curvas de nivel son rectas paralelas.

Los pasos para el plan de armado:

1. **Dibujar la región factible.** Cada restricción es una recta: $2x_1 + x_2 = 100$ pasa por $(50, 0)$ y $(0, 100)$; $x_1 + x_2 = 80$, por $(80, 0)$ y $(0, 80)$; $x_1 = 40$ es una vertical. Se queda el lado que cumple la desigualdad, y el resultado es el polígono de 5 vértices de la figura siguiente.
2. **Calcular los vértices.** Cada vértice es la intersección de dos rectas: $(0, 0)$; $(40, 0)$ (demanda con el eje $x_1$); $(40, 20)$ (demanda con armado: $2\cdot 40 + x_2 = 100$); $(20, 60)$ (armado con muelle: restando, $x_1 = 20$, y $x_2 = 60$); $(0, 80)$ (muelle con el eje $x_2$).
3. **Dibujar una curva de nivel** del objetivo, $40x_1 + 30x_2 = z$. Es una recta de pendiente $-40/30 = -4/3$; para $z = 1.200$ pasa por $(30, 0)$ y $(0, 40)$.
4. **Deslizarla** en la dirección en que $z$ crece, la del vector $c = (40, 30)$, que es perpendicular a las rectas y se llama **gradiente** (*gradient*) del objetivo. Cuando la recta ya no toca la región, el último punto que tocó es el óptimo.

*Diagrama: **Solución gráfica del plan de armado.** La región factible con sus cinco vértices y la ganancia en cada uno: (0, 0) da 0; (40, 0), 1.600; (40, 20), 2.200; (20, 60), 2.600 y (0, 80), 2.400. Tres rectas de nivel (z = 1.200, 2.000 y 2.600) son paralelas y se desplazan en la dirección de c = (40, 30). La de 2.600 es la última que toca la región, en el vértice (20, 60): el óptimo. A la derecha, la tabla de los vértices con sus cuentas.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-diagrama-3))

El máximo es $(x_1, x_2) = (20, 60)$ con $z = 40 \cdot 20 + 30 \cdot 60 = 2.600$ USD por semana: 20 palés de Caja Hogar y 60 de Caja Negocio. Las holguras de ese plan son $s_1 = 100 - (2\cdot20 + 60) = 0$, $s_2 = 80 - (20 + 60) = 0$ y $s_3 = 40 - 20 = 20$. El armado y el muelle son las restricciones **activas** (*binding*) del óptimo: son las que limitan la ganancia. Cualquier otra recta de nivel con $z > 2.600$ queda fuera de la región.

Una observación que será ley: el óptimo cayó en un vértice, y no en un punto cualquiera del interior ni de un lado. El laboratorio permite mover las restricciones y mirar qué le pasa al polígono y al óptimo.

> **Laboratorio interactivo: Arrastra las restricciones de un problema de dos variables y mira cómo cambia el polígono factible y el vértice óptimo**
>
> Arrastra los círculos de las rectas, o usa las barras. Con los valores por omisión el óptimo es (20, 60) con 2.600 USD, y las holguras son 0, 0 y 20. Sube el muelle a 100 y mira cuándo el óptimo cambia de vértice; baja la demanda a 20 y mira cómo el óptimo se pega a esa recta; sube el armado hasta que la restricción de armado deje de ser activa.
>
> Arrastra los círculos de las rectas (o usa las barras con el teclado). Con los valores por omisión, el óptimo es (20, 60) con 2.600 USD; las holguras son 0 de armado, 0 de muelle y 20 palés de demanda. Cuando una recta se aleja de la región sin tocarla, esa restricción sobra: no está activa en ningún vértice.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-lab-1

## Teorema fundamental: si hay óptimo, hay un vértice óptimo (con demostración)

La solución gráfica sugiere que basta mirar los vértices. Esa sospecha es un teorema. Antes de enunciarlo hace falta una forma algebraica de reconocer un vértice. Escribe $P = \{x \in \mathbb{R}^n : a_i^{\top}x \le b_i,\ i = 1, \ldots, m+n\}$, donde las últimas $n$ filas son $-x_j \le 0$. Una restricción es **activa** en $x$ si se cumple con igualdad, $a_i^{\top}x = b_i$.

**Lema 2.4** (un vértice es un punto con n restricciones activas independientes). Sea $x \in P$. Entonces $x$ es un vértice de $P$ si y solo si las filas $a_i$ de las restricciones activas en $x$ tienen rango $n$ (es decir, contienen $n$ filas linealmente independientes).

**Demostración · [Lema 2.4](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#c02-lema-vertice).** ($\Leftarrow$) Sea $x = \lambda y + (1-\lambda)z$ con $y, z \in P$ y $0 < \lambda < 1$. Para cada $i$ activa en $x$: $a_i^{\top}y \le b_i$, $a_i^{\top}z \le b_i$ y $\lambda\, a_i^{\top}y + (1-\lambda)\, a_i^{\top}z = b_i$. Una combinación con pesos positivos de dos números $\le b_i$ solo da $b_i$ si ambos valen $b_i$: así $a_i^{\top}y = a_i^{\top}z = b_i$. Tanto $y$ como $z$ resuelven el sistema de las ecuaciones activas, que tiene rango $n$ y por tanto una única solución, $x$. Entonces $y = z = x$, y $x$ es un vértice.

($\Rightarrow$) Si el rango es menor que $n$, existe $d \ne 0$ con $a_i^{\top}d = 0$ para toda $i$ activa. Para las $i$ no activas, $a_i^{\top}x < b_i$, y para $\varepsilon > 0$ suficientemente pequeño $a_i^{\top}(x \pm \varepsilon d) \le b_i$. Las activas se cumplen con igualdad. Entonces $x \pm \varepsilon d \in P$, y $x = \tfrac12(x + \varepsilon d) + \tfrac12(x - \varepsilon d)$ está en el interior de un segmento: no es un vértice. $\blacksquare$

∎

En el plan, $(20, 60)$ tiene dos restricciones activas independientes (armado y muelle: rango 2 = $n$), y $(30, 30)$ no tiene ninguna: está en el interior de segmentos de $P$. Ahora, el **teorema fundamental** (*fundamental theorem of linear programming*).

**Teorema 2.5** (teorema fundamental de la programación lineal). Sea $P = \{x \in \mathbb{R}^n : Ax \le b,\ x \ge 0\}$ no vacío. Si el problema $\max\ c^{\top}x$ sobre $P$ tiene un valor óptimo finito, entonces alguno de los vértices de $P$ es una solución óptima.

La idea es caminar. Se parte de un óptimo cualquiera. Si no es un vértice, hay una dirección en la que se puede mover sin tocar las restricciones que ya estaban activas; se camina por ella, sin que el objetivo cambie, hasta que una restricción nueva se activa. Cada paso suma una restricción activa independiente, y después de a lo más $n$ pasos se llega a un vértice, todavía óptimo.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#c02-fundamental).** Sea $x$ un óptimo y sea $r$ el rango de sus restricciones activas. Se prueba que si $r < n$ existe otro óptimo $x'$ con rango mayor que $r$. Repitiendo a lo más $n$ veces se llega a un óptimo con rango $n$, que por el lema [Lema 2.4](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#c02-lema-vertice) es un vértice.

Sea $r < n$. Existe $d \ne 0$ con $a_i^{\top}d = 0$ para toda restricción activa $i$. Se estudia el segmento $x + td$, $t \ge 0$. Las restricciones activas se mantienen con igualdad. Una inactiva $i$ solo se puede violar si $a_i^{\top}d > 0$, y lo hace cuando $t > (b_i - a_i^{\top}x)/(a_i^{\top}d)$. Sea $t^{*}$ el menor de esos cocientes (con $t^{*} = \infty$ si no hay ninguno). Como las inactivas tienen holgura positiva en $x$, $t^{*} > 0$, y $x + td \in P$ para $0 \le t \le t^{*}$.

*Primero: $c^{\top}d = 0$.* Si $c^{\top}d \ne 0$, cambia $d$ por $-d$ si hace falta para que $c^{\top}d > 0$ (el $-d$ también cumple $a_i^{\top}(-d) = 0$). Si $t^{*} = \infty$, el objetivo en $x + td$ crece sin límite con $t$, lo que contradice que el valor óptimo sea finito. Si $t^{*} < \infty$, el punto $x + t^{*}d$ está en $P$ y vale $c^{\top}x + t^{*}c^{\top}d > c^{\top}x$, lo que contradice que $x$ sea óptimo. Entonces $c^{\top}d = 0$ para toda dirección $d$ de ese tipo.

*Segundo: se llega a una restricción nueva.* Como $d \ne 0$, tiene alguna componente $d_j \ne 0$; escoge el signo de $d$ para que $d_j < 0$ (con ese signo se recalcula $t^{*}$). La restricción $-x_j \le 0$ no es activa en $x$ (si lo fuera, $-d_j = 0$), y $a_i = -e_j$ cumple $a_i^{\top}d = -d_j > 0$: así que hay una restricción inactiva que se viola para $t$ grande, y $t^{*}$ es finito y positivo. Sea $x' = x + t^{*}d \in P$. Su valor es $c^{\top}x' = c^{\top}x$, así que $x'$ también es óptimo.

*Tercero: el rango sube.* En $x'$ siguen activas todas las que lo eran en $x$, y además la restricción $k$ que alcanzó el mínimo $t^{*}$, que cumple $a_k^{\top}d \ne 0$. Pero toda fila activa en $x$ es ortogonal a $d$, y por tanto también toda combinación lineal de ellas; luego $a_k$ no es combinación de las filas activas en $x$. El rango en $x'$ es al menos $r + 1$. $\blacksquare$

∎

La figura ejecuta la demostración sobre una versión del plan en la que la ganancia es 30 por palé de cualquier caja. Entonces la recta de nivel $30x_1 + 30x_2 = 2.400$ coincide con el muelle y todos los puntos del lado entre $(20, 60)$ y $(0, 80)$ son óptimos. Se parte del punto $(10, 70)$, que es óptimo y no es vértice (solo una restricción activa, el muelle). La dirección $d = (-1, 1)$ corre a lo largo del muelle, con $c^{\top}d = 0$. Se camina hasta $t^{*} = 10$, donde $x_1 \ge 0$ se activa, y se llega a $(0, 80)$, un vértice con 2.400.

*Diagrama: **La demostración en acción.** A la izquierda, la región del plan con la ganancia cambiada a 30 y 30: el lado grueso entre (20, 60) y (0, 80) es todo óptimo, con z = 2.400. Un punto naranja, (10, 70), no es vértice; una flecha lo lleva a lo largo del muelle hasta el vértice (0, 80). A la derecha, los cinco pasos: hay un óptimo que no es vértice; existe una dirección d que no toca las activas; c·d debe ser cero porque si no se mejoraría el óptimo; se camina hasta que una restricción nueva se activa; el rango sube y se repite.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-diagrama-4))

**Qué dice y qué no dice el teorema.** Dice que basta buscar entre los vértices: el óptimo, si existe, está en uno (aunque puede haber óptimos que no son vértices, siempre hay un vértice entre ellos). No dice que exista el óptimo: el problema puede ser infactible o no acotado (sección 6). Cuando la región es un politopo no vacío, el óptimo existe siempre, porque una función lineal alcanza su máximo en un conjunto cerrado y acotado.

**La consecuencia algorítmica.** Un vértice queda fijado por $n$ restricciones independientes entre las $m + n$ que hay, así que hay a lo sumo $\binom{m+n}{n}$ vértices: un número finito. Un algoritmo ingenuo evalúa todos y se queda con el mejor. En el plan son $\binom{5}{2} = 10$ pares de rectas, de los que 9 se cortan (un par, la demanda y $x_1 \ge 0$, es paralelo) y 5 dan vértices. Pero con 50 variables y 50 restricciones el límite es $\binom{100}{50} \approx 1{,}0 \times 10^{29}$: aunque se revisara mil millones por segundo, tomaría unos tres billones de años, más de 200 veces la edad del universo. El método símplex del [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) evita la enumeración: salta de un vértice a un vecino que mejora el objetivo, y rara vez visita más que una fracción minúscula.

## Soluciones básicas factibles y vértices: la misma cosa vista desde el álgebra

El lema anterior es geométrico. En la forma estándar, con ecuaciones, la misma idea se dice con columnas de la matriz, que es como la usa el símplex. Sea $A \in \mathbb{R}^{m \times n}$ con $n > m$ y de rango $m$ (columnas $A_1, \ldots, A_n$), y $P' = \{x : Ax = b,\ x \ge 0\}$.

**Definición 2.6** (solución básica factible). Una **base** (*basis*) es un conjunto $B$ de $m$ columnas linealmente independientes de $A$. La **solución básica** (*basic solution*) correspondiente pone en cero las $n - m$ variables **no básicas** y resuelve $B x_B = b$ para las $m$ **básicas**: $x_B = B^{-1}b$. Si además $x_B \ge 0$, es una **solución básica factible** (*basic feasible solution*, BFS).

**Teorema 2.7** (vértice y solución básica factible son lo mismo). Un punto $x \in P'$ es un vértice de $P'$ si y solo si es una solución básica factible.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#c02-bfs).** Sea $S = \{j : x_j > 0\}$ el **soporte** (*support*, las posiciones donde $x$ no vale cero) de $x \in P'$. Primero: *$x$ es vértice si y solo si las columnas $A_j$, $j \in S$, son linealmente independientes.*

($\Rightarrow$) Si fueran dependientes, existe $d \ne 0$ con $d_j = 0$ fuera de $S$ y $Ad = 0$. Para $\varepsilon$ pequeño, $x \pm \varepsilon d \ge 0$ (las componentes positivas siguen positivas y las nulas siguen en cero) y $A(x \pm \varepsilon d) = b$. Entonces $x$ es el punto medio de dos puntos distintos de $P'$: no es vértice.

($\Leftarrow$) Sea $x = \lambda y + (1-\lambda)z$, con $y, z \in P'$ y $0 < \lambda < 1$. Si $x_j = 0$, como $y_j, z_j \ge 0$, forzosamente $y_j = z_j = 0$. Entonces $y - z$ tiene soporte dentro de $S$ y $A(y - z) = b - b = 0$; por la independencia de las columnas de $S$, $y - z = 0$. Luego $x$ es vértice.

Segundo: *esa condición equivale a ser BFS.* Si $x$ es una BFS con base $B$, su soporte está dentro de $B$ y sus columnas son independientes. Al revés, si las columnas del soporte son independientes, como $A$ tiene rango $m$ se completan a una base $B$ de $m$ columnas; $x$ tiene en cero todo lo que no está en $B$ y resuelve $Ax = b$, es decir, $x_B = B^{-1}b$ y $x$ es la solución básica de $B$, factible porque $x \ge 0$. $\blacksquare$

∎

Para un problema $Ax \le b$, $x \ge 0$, las holguras lo llevan a esta forma: $x \mapsto (x, b - Ax)$ es una biyección afín entre ambos poliedros que conserva las combinaciones convexas, así que los vértices de uno corresponden uno a uno a los del otro. Para el plan, con tres ecuaciones y cinco variables, hay a lo sumo $\binom{5}{3} = 10$ bases. De ellas, la décima combinación $\{x_2, s_1, s_2\}$ tiene columnas dependientes y no es base; de las otras nueve, cinco dan $x \ge 0$ y son los cinco vértices, y cuatro dan alguna variable negativa: son puntos de intersección de rectas que están fuera de la región.

*Diagrama: **Cada vértice es una solución básica factible.** A la izquierda, el plano con las cinco rectas del plan y los puntos donde se cortan de a dos. Los cinco puntos verdes, (0, 0), (40, 0), (40, 20), (20, 60) y (0, 80), son vértices; los cuatro puntos rosa vacíos, (50, 0), (80, 0), (0, 100) y (40, 40), están fuera de la región y en cada uno una variable básica es negativa (por ejemplo s₁ = −20 en (40, 40)). A la derecha, la tabla de las diez combinaciones de variables básicas.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-diagrama-6))

Vértice y BFS son dos nombres de lo mismo: el vértice es el nombre del dibujo, y la solución básica, el del cálculo. Una BFS con una variable básica igual a cero se llama **degenerada** (*degenerate*): varias bases distintas describen el mismo vértice (sección 6). El laboratorio muestra la correspondencia en un poliedro de tres variables, el «cubo deformado» de Klee y Minty que reaparece en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html): la tabla lista las 14 soluciones básicas con solución, y 8 resultan ser vértices.

> **Laboratorio interactivo: Un poliedro en 3D: recorre sus vértices y compara cada uno con su solución básica en la tabla**
>
> Gira el poliedro con las barras. Pulsa un vértice (o una fila de la tabla, o «Vértice siguiente») y mira sus coordenadas, sus tres variables en cero y sus tres vecinos. Activa las soluciones básicas infactibles y compara: tienen una variable negativa y no están en el poliedro. Recorre los 8 vértices en orden: el objetivo va de 0 a 125.
>
> El poliedro es max 4 x₁ + 2 x₂ + x₃ con x₁ ≤ 5, 4 x₁ + x₂ ≤ 25 y 8 x₁ + 4 x₂ + x₃ ≤ 125; con las holguras s₁, s₂ y s₃ son 3 ecuaciones y 6 variables. Cada solución básica pone 3 variables en cero: hay 20 maneras de elegirlas; 6 no tienen solución y de las 14 restantes, 8 son vértices. Los vértices se numeran por valor del objetivo (de 0 a 125); recorrerlos en ese orden es el camino del capítulo 3.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-lab-3

### Práctica (en la terminal): Enumera los vértices del plan de armado y compara con el óptimo de SciPy

Con el entorno de la carpeta `operaciones` activado (el del [capítulo 1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html)), guarda este programa como `vertices.py`. Escribe las cinco restricciones como $Ax \le b$ (incluidas $x \ge 0$), corta cada par de rectas, comprueba cuáles puntos cumplen todas las restricciones y evalúa la ganancia; al final llama a `linprog`.

```
import itertools

import numpy as np
from scipy.optimize import linprog

# las cinco restricciones como A x <= b: armado, muelle, demanda, x1 >= 0 y x2 >= 0
A = np.array([[2, 1], [1, 1], [1, 0], [-1, 0], [0, -1]], float)
b = np.array([100, 80, 40, 0, 0], float)
c = np.array([40, 30], float)

print("Intersección de cada par de rectas:")
for i, j in itertools.combinations(range(5), 2):
    try:
        p = np.linalg.solve(A[[i, j]], b[[i, j]]) + 0.0
    except np.linalg.LinAlgError:
        print(f"  rectas {i + 1} y {j + 1}: paralelas, no se cortan")
        continue
    cabe = bool(np.all(A @ p <= b + 1e-9))
    print(f"  rectas {i + 1} y {j + 1}: ({p[0]:.0f}, {p[1]:.0f})  z = {c @ p:.0f}  {'vértice' if cabe else 'fuera de la región'}")

r = linprog(-c, A_ub=A[:3], b_ub=b[:3], method="highs")
print(f"linprog: x = ({r.x[0]:.0f}, {r.x[1]:.0f}), z = {-r.fun:.0f}, holguras = {r.slack}")
```

```
# Windows, macOS y Linux
python vertices.py
```

1. Cuenta cuántas de las diez combinaciones son vértices.
2. Cambia el 100 del armado por 120 (`b = [120, 80, 40, 0, 0]`) y vuelve a correr. ¿Cambian los vértices? ¿Y el óptimo?
3. Cambia `c` a `[30, 30]` y compara lo que devuelve `linprog` con los vértices de mayor `z`.

**Qué observar:** de las 10 combinaciones, 5 son vértices: (20, 60), (40, 20), (0, 80), (40, 0) y (0, 0); las rectas 3 y 4 (demanda y $x_1 \ge 0$) son paralelas y no se cortan, y las otras 4 intersecciones, (0, 100), (50, 0), (40, 40) y (80, 0), caen fuera de la región. `linprog` devuelve (20, 60), 2.600 USD y las holguras (0, 0, 20), y coincide con el mayor `z` entre los vértices. Con `c = [30, 30]` los vértices (20, 60) y (0, 80) empatan en 2.400, y `linprog` devuelve uno de los dos: un solucionador entrega un vértice aunque haya infinitos óptimos.

## Casos especiales: infactible, no acotado, óptimos múltiples y degenerado

No todo problema lineal tiene un único óptimo en un vértice. Hay cuatro situaciones especiales, todas con variantes del plan de armado.

*Diagrama: **Cuatro casos especiales.** Cuatro recuadros con el plano de (x₁, x₂). Infactible: un contrato de al menos 50 palés de Caja Hogar choca con una demanda máxima de 40, y las dos franjas no se tocan. No acotado: con solo la demanda, la región se abre hacia arriba y la flecha de $z$ no tiene fin. Óptimos múltiples: con ganancia 30 y 30 la recta de nivel coincide con el muelle y todo el lado entre (0, 80) y (20, 60) es óptimo. Degenerado: con la restricción x₁ + 2x₂ ≤ 140, tres rectas se cortan en (20, 60).* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-diagrama-5))

**Infactible** (*infeasible*). La región factible está vacía: ningún plan cumple todas las restricciones. Si un cliente firma un contrato por al menos 50 palés de Caja Hogar por semana, $x_1 \ge 50$, y la demanda máxima es $x_1 \le 40$, no hay plan posible. No es un fallo del algoritmo: es el modelo, o la realidad, diciendo que hay un conflicto. La respuesta útil es encontrar qué restricciones chocan (el [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) da una herramienta).

**No acotado** (*unbounded*). La región se extiende sin fin en una dirección en la que el objetivo mejora: el valor óptimo es $+\infty$. Si en el modelo solo queda la demanda, $x_1 \le 40$, la ganancia $40x_1 + 30x_2$ crece sin límite al subir $x_2$. En una empresa real, un modelo no acotado casi siempre quiere decir que falta una restricción (aquí, el armado y el muelle). Recuerda lo que dice el teorema fundamental: *si hay óptimo finito, hay un vértice óptimo*; un problema no acotado no tiene óptimo y el teorema no se aplica.

**Óptimos múltiples** (*alternative optima*). Varios planes distintos, a veces infinitos, dan el mismo valor óptimo. Ocurre cuando la recta de nivel del objetivo es paralela a un lado de la región, y entonces ese lado entero es óptimo. Con ganancia de 30 USD por palé de cualquier caja, $z = 30(x_1 + x_2)$ es paralela al muelle: todo el lado de $(0, 80)$ a $(20, 60)$ da 2.400, y también $(10, 70)$. Para la gerencia es una buena noticia: puede escoger entre planes igual de rentables el que prefiera por otras razones. El rango de la ganancia de Caja Hogar en que $(20, 60)$ sigue siendo el único óptimo, con 30 para Negocio, es de 30 a 60 USD; en el 30 exacto aparece el lado de óptimos, y por debajo el óptimo salta a $(0, 80)$.

**Degenerado** (*degenerate*). Un vértice con más de $n$ restricciones activas, o en la forma estándar, con una variable básica igual a cero. Si el área de despacho agrega la restricción $x_1 + 2x_2 \le 140$ (horas de despacho), la recta pasa exactamente por $(20, 60)$: ahora en ese vértice hay tres restricciones activas en el plano, una de más. El óptimo sigue siendo $(20, 60)$ con 2.600, pero hay una holgura que vale cero sin que la restricción cambie el plan, y varias bases describen el mismo punto. La degeneración no cambia la respuesta; sí puede hacer que el símplex dé vueltas sin avanzar, un riesgo que el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) resuelve con la regla de Bland.

> **Laboratorio interactivo: Gira la recta del objetivo y mira en qué momento el óptimo salta a otro vértice o se vuelve un segmento entero**
>
> Gira la dirección del objetivo con la barra de grados. Con 36,87° el vector es (40, 30) y el óptimo es (20, 60). Pulsa «paralela al armado» (26,57°) y «paralela al muelle» (45°): en esos dos ángulos el óptimo es un lado entero; entre ellos es (20, 60), y fuera, otro vértice. Recorre los 360° y anota el rango de cada vértice. Con «minimizar» mira cómo el óptimo es el origen.
>
> Se maximiza c·x. El vector c es el gradiente: la recta de nivel es perpendicular a él y se desplaza hacia donde apunta. Cada vértice es óptimo en un rango de ángulos (su «cono normal»); en los ángulos que separan dos rangos hay un lado entero de óptimos. Con 36,87° el vector es (40; 30), la ganancia del plan.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#02-lab-2

### Práctica (en la terminal): Provoca los casos especiales y mira qué responde HiGHS

Con el mismo entorno, guarda este programa como `casos.py`. Resuelve el plan con distintas variantes y muestra el estado que informa PuLP 4 (`Optimal`, `Infeasible`, `Unbounded`). Las restricciones se pasan como funciones para escribirlas en una sola línea.

```
import pulp

def resolver(nombre, c1, c2, restricciones):
    prob = pulp.LpProblem("modelo", pulp.LpMaximize)
    x1 = prob.add_variable("x1", lowBound=0)
    x2 = prob.add_variable("x2", lowBound=0)
    prob += c1 * x1 + c2 * x2
    for r in restricciones:
        prob += r(x1, x2)
    res = prob.solve(pulp.HiGHS(msg=False))
    if res.status.name == "Optimal":
        print(f"{nombre}: {res.status.name}, x1 = {x1.value():.0f}, x2 = {x2.value():.0f}, z = {pulp.value(prob.objective):.0f}")
    else:
        print(f"{nombre}: {res.status.name}")

base = [lambda a, b: 2 * a + b <= 100, lambda a, b: a + b <= 80, lambda a, b: a <= 40]
resolver("plan", 40, 30, base)
resolver("contrato de 50 palés de Hogar", 40, 30, base + [lambda a, b: a >= 50])
resolver("solo la demanda", 40, 30, [lambda a, b: a <= 40])
resolver("ganancia 30 y 30", 30, 30, base)
resolver("ganancia 30 y 31", 30, 31, base)
resolver("ganancia 31 y 30", 31, 30, base)
resolver("con x1 + 2 x2 <= 140", 40, 30, base + [lambda a, b: a + 2 * b <= 140])
```

```
# Windows, macOS y Linux
python casos.py
```

1. Corre el programa y compara los estados con la figura de los cuatro casos.
2. En «ganancia 30 y 30», anota el plan que devuelve. Es uno de los vértices del lado de óptimos.
3. Agrega una línea con `resolver("muelle de 100 horas", 40, 30, [lambda a, b: 2 * a + b <= 100, lambda a, b: a + b <= 100, lambda a, b: a <= 40])` y mira el vértice que da: es (0, 100) con 3.000 USD, porque con 100 horas de muelle esa restricción deja de limitar.

**Qué observar:** el plan devuelve `Optimal` con (20, 60) y 2.600; el contrato da `Infeasible`; solo la demanda da `Unbounded`. Con ganancia 30 y 30 el estado es `Optimal` y z = 2.400 en un vértice del lado (el solucionador no avisa que hay más óptimos); con 30 y 31 el óptimo salta a (0, 80), y con 31 y 30 se queda en (20, 60): el rango de 30 a 60 del texto. Con la restricción de despacho el óptimo sigue siendo (20, 60), aunque el vértice sea degenerado.

## La idea clave

En programación lineal basta mirar los vértices: el óptimo, si existe, está en uno de ellos. Un problema lineal se escribe en forma canónica o estándar, con **holguras** que miden lo que sobra de cada recurso. Su región factible es un **poliedro convexo**, intersección de semiplanos, cuyos vértices son los puntos con $n$ restricciones activas independientes, y en la forma estándar son exactamente las **soluciones básicas factibles**. Con dos variables se resuelve deslizando una recta de nivel: el plan de armado tiene óptimo $(20, 60)$ con 2.600 USD, donde se agotan el armado y el muelle y sobran 20 palés de demanda. El **teorema fundamental** lo garantiza: si el valor óptimo es finito, se llega a un vértice óptimo caminando por una dirección que no cambia el objetivo hasta activar una restricción nueva. Como los vértices son finitos, el problema se reduce a elegir entre ellos, y el símplex lo hace sin recorrerlos todos. Los casos especiales (infactible, no acotado, óptimos múltiples y degenerado) casi siempre cuentan algo del modelo.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Escribe en forma estándar: minimizar $3x_1 - x_2$ sujeto a $x_1 + 2x_2 \ge 4$, $x_1 - x_2 = 1$, con $x_1 \ge 0$ y $x_2$ libre.

**Pista.** Parte $x_2 = u - v$, convierte el mínimo en máximo y resta una variable de exceso.

**Solución.** Con $x_2 = u - v$, $u, v \ge 0$: $\max\ -3x_1 + u - v$ sujeto a $x_1 + 2u - 2v - e = 4$, $x_1 - u + v = 1$, con $x_1, u, v, e \ge 0$. El valor óptimo del original es el negativo del de este problema.

**Ejercicio 2.2** ★★☆. Al plan de armado se le agrega la restricción $x_1 + 2x_2 \le 140$ (horas de despacho). Encuentra los vértices de la nueva región, indica cuál es el óptimo con $c = (40, 30)$ y di por qué $(20, 60)$ es degenerado.

**Pista.** La recta $x_1 + 2x_2 = 140$ pasa por $(20, 60)$ y corta el eje $x_2$ en $(0, 70)$.

**Solución.** Los vértices son $(0, 0)$, $(40, 0)$, $(40, 20)$, $(20, 60)$ y $(0, 70)$ (el punto $(0, 80)$ ya no cumple $0 + 160 \le 140$). Las ganancias son 0, 1.600, 2.200, 2.600 y 2.100: el óptimo es $(20, 60)$. Ahí están activas tres restricciones (armado, muelle y despacho) con $n = 2$: una de más, por eso es degenerado.

**Ejercicio 2.3** ★★☆. Demuestra que si $x^{*}$ e $y^{*}$ son óptimos de un problema lineal de máximo, todo punto $\lambda x^{*} + (1-\lambda)y^{*}$ con $\lambda \in [0, 1]$ también lo es.

**Pista.** Es factible por la convexidad de la región (teorema [Teorema 2.2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html#c02-conv)). Calcula su valor objetivo.

**Solución.** El punto es factible por convexidad. Su valor es $c^{\top}(\lambda x^{*} + (1-\lambda)y^{*}) = \lambda\, c^{\top}x^{*} + (1-\lambda)\, c^{\top}y^{*} = \lambda v + (1-\lambda)v = v$, el valor óptimo $v$. Por tanto el conjunto de óptimos es convexo; si hay dos, hay infinitos.

## Pruébate

### Pruébate

- **¿Qué hace una variable de holgura y qué una de exceso?**
  Respuesta: La holgura se suma a una restricción $\le$ y mide lo que sobra del recurso; el exceso se resta de una restricción $\ge$ y mide lo que se pasa del mínimo. Las dos son $\ge 0$.
- **¿Por qué la región factible de un problema lineal es convexa?**
  Respuesta: Porque cada restricción define un semiespacio convexo y la región es su intersección; la intersección de conjuntos convexos es convexa.
- **En el plan de armado, ¿cuál es el óptimo, cuánto vale y qué restricciones están activas?**
  Respuesta: $(20, 60)$ con 2.600 USD por semana; están activas el armado y el muelle (holguras 0), y sobran 20 palés de demanda.
- **¿Qué dice el teorema fundamental de la programación lineal y qué hace falta para que se aplique?**
  Respuesta: Que si el valor óptimo es finito, algún vértice de la región es óptimo. Hace falta que el problema tenga óptimo finito: no se aplica si es infactible o no acotado.
- **¿Cuál es la relación entre un vértice y una solución básica factible?**
  Respuesta: Son lo mismo: un punto de $\{Ax = b, x \ge 0\}$ es vértice si y solo si sus variables positivas corresponden a columnas independientes de $A$, es decir, es una solución básica factible.
- **¿Cuántos vértices puede tener, a lo más, un problema con $n$ variables y $m$ restricciones, y por qué no sirve enumerarlos?**
  Respuesta: A lo más $\binom{m+n}{n}$; con 50 variables y 50 restricciones es del orden de $10^{29}$, imposible de recorrer. Por eso se necesita un algoritmo como el símplex.
- **¿Qué pasa con el óptimo si la recta de nivel es paralela a un lado de la región?**
  Respuesta: Todo el lado es óptimo: hay óptimos múltiples. Un solucionador devuelve uno de los vértices del lado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de Minkowski-Weyl y cómo dice que todo politopo es la envoltura convexa de sus vértices?
   Pista: busca «Minkowski–Weyl theorem polytope convex hull of vertices».
2. ¿Qué es el lema de Farkas y qué relación tiene con la infactibilidad de un sistema de desigualdades?
   Pista: se ve más adelante, en el [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html); para adelantarte, busca «Farkas lemma certificate of infeasibility linear inequalities».
3. ¿Qué es un rayo extremo (*extreme ray*) y cómo describe la dirección en que un problema es no acotado?
   Pista: busca «extreme rays unbounded polyhedron recession cone».
4. ¿Cómo se ve un vértice degenerado en el caso de tres variables, y qué es el ciclado del símplex?
   Pista: se ve más adelante, en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html); para adelantarte, busca «degenerate vertex cycling simplex Beale example».
5. ¿Qué es el algoritmo de puntos interiores (Karmarkar, 1984) y por qué no recorre vértices?
   Pista: se ve más adelante, en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html); para adelantarte, busca «Karmarkar interior point method polynomial time».

## Para saber más

### Para saber más

- [Wikipedia, «Linear programming»](https://en.wikipedia.org/wiki/Linear_programming) · las formas canónica y estándar, la dualidad y la historia, en inglés
- [Wikipedia, «Klee–Minty cube»](https://en.wikipedia.org/wiki/Klee%E2%80%93Minty_cube) · el cubo deformado del laboratorio 3, en inglés
- [Wikipedia, «Convex polytope»](https://en.wikipedia.org/wiki/Convex_polytope) · vértices, aristas y caras de un politopo convexo, en inglés
- [Documentación de linprog de SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · la función usada en las prácticas, en inglés
- [HiGHS, el solucionador de código abierto](https://highs.dev/) · el solucionador que usan SciPy y PuLP 4, en inglés
