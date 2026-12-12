---
titulo: "Modelos de inventario"
curso: "Investigación de operaciones"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos de inventario

*Una tienda vende 10 cajas de Caja Hogar por día. Si pide una caja cada vez, paga 120.000 USD al año en pedidos; si pide el año entero de una sola vez, paga 7.250 USD, casi todo por guardar la mercancía. Entre los dos extremos hay un lote que cuesta lo menos posible: 200 cajas, 1.200 USD al año, y una fórmula de raíz cuadrada que lo encuentra en un renglón. Este capítulo la demuestra, agrega el cuándo pedir (el punto de reorden, *reorder point*, y las existencias de seguridad cuando la demanda es incierta) y termina con el vendedor de periódicos, que decide cuánto hornear sin saber cuánto se va a vender.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html.

El material de Computación está en proceso de curado: puede tener errores.

## Costos de pedir, de mantener y de quedarse sin existencias

Hasta aquí casi todas las decisiones del curso se resolvieron de una vez (la excepción es la programación dinámica del capítulo [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html), que decide por etapas). El **inventario** (*inventory*) es la decisión que se repite sin parar: cada día alguien tiene que decidir si hay mercancía suficiente en el estante, y de vez en cuando, si pedir más. En la distribuidora el problema aparece en cada tienda clienta. Una tienda de barrio vende cada día algunas cajas de la **Caja Hogar**, la caja surtida que se arma en el almacén de Puerto (capítulo [1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html)), y debe decidir **cuánto pedir** cada vez y **cuándo pedir**.

> **Imagínalo así.** Piensa en la despensa de tu casa y en el arroz. Si vas al supermercado cada vez que se acaba un kilo, pierdes la tarde entera cada semana: el viaje es lo caro. Si compras arroz para todo el año, ya no viajas, pero el arroz ocupa un armario, se llena de gorgojos y el dinero queda parado en la bolsa. Ninguna de las dos cosas es sensata, y la cantidad razonable está en medio. Y hay un tercer miedo: llegar a la cocina el domingo, con invitados, y descubrir que no queda ni un grano.

Esas tres preocupaciones son los tres costos de todo modelo de inventario.

- El **costo de pedir** (*ordering cost*, $S$) se paga una vez por pedido, sin importar cuántas cajas lleguen: el papeleo, el flete mínimo, la recepción y el conteo. En la tienda son 50 USD por pedido.
- El **costo de mantener** (*holding cost*, $H$) se paga por cada caja que está en el estante durante un tiempo: el dinero inmovilizado, el espacio, el seguro y las mermas. En la tienda son 6 USD por caja y por año.
- El **costo de faltante** (*shortage cost*) se paga cuando un cliente llega y no hay: la venta que se pierde y, a veces, el cliente que no vuelve. Es el más difícil de medir, y por eso este capítulo lo trata de dos maneras: con un **nivel de servicio** (*service level*) que se fija (secciones 4 y 6) y con un costo explícito por pieza (sección 5).

*Diagrama: **Una tienda, una caja y tres costos.** El almacén entrega pedidos de $Q$ cajas, que tardan $L$ días; la tienda las vende a 10 cajas por día. Cada costo empuja en una dirección: pedir poco a poco (lotes pequeños) encarece los pedidos, y pedir todo junto (lotes grandes) encarece el estante. El de faltar se controla aparte, con un colchón de seguridad.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-diagrama-1))

El resto del capítulo usa los datos de una sola tienda y un solo producto: demanda $D = 2.400$ cajas al año, que son 10 por día en 240 días hábiles; $S = 50$ USD por pedido; $H = 6$ USD por caja y por año. El precio de compra de la caja no aparece en las comparaciones porque, sin descuentos por cantidad, se paga lo mismo con cualquier tamaño de lote: $2.400$ cajas cuestan lo mismo en un pedido o en doce.

## El lote económico de Harris (1913) y su fórmula de raíz cuadrada

El primer modelo, el más antiguo y todavía el más usado, es el del **lote económico de pedido** (*economic order quantity*, EOQ). Lo publicó Ford W. Harris en 1913, en una revista de administración de fábricas, y lo popularizó R. H. Wilson en 1934, por lo que también se llama fórmula de Wilson. Parte de cuatro supuestos:

1. La demanda es constante y conocida: $D$ cajas al año, a un ritmo uniforme.
2. La entrega es instantánea (o tarda un tiempo conocido, que se trata en la sección siguiente).
3. No se permiten faltantes: cada pedido llega justo cuando el estante se vacía.
4. Los costos $S$ y $H$ son constantes: no dependen del tamaño del lote.

Con estos supuestos el inventario dibuja una **sierra**: sube de golpe a $Q$ cuando llega el pedido, baja en línea recta hasta cero y vuelve a subir. El inventario medio es $Q/2$ (la mitad entre $Q$ y 0), y se hacen $D/Q$ pedidos al año. El costo anual es la suma de los dos que se mueven:

$$
C(Q) = \underbrace{\frac{D}{Q}\,S}_{\text{pedir}} + \underbrace{\frac{Q}{2}\,H}_{\text{mantener}}
$$

Con la Caja Hogar:

| Lote $Q$ | Pedidos al año | Pedir | Mantener | Total |
|---|---|---|---|---|
| 100 | 24 | 1.200 | 300 | 1.500 |
| 150 | 16 | 800 | 450 | 1.250 |
| **200** | **12** | **600** | **600** | **1.200** |
| 300 | 8 | 400 | 900 | 1.300 |
| 400 | 6 | 300 | 1.200 | 1.500 |

El costo de pedir baja al crecer $Q$ (una hipérbola) y el de mantener sube (una recta), de modo que el total tiene un valle, y el mínimo está justo donde las dos curvas se cruzan.

*Diagrama: **Costo anual de la Caja Hogar según el lote.** La curva rosa es pedir, la recta verde es mantener y la gruesa es la suma. Los cinco puntos son los de la tabla. El mínimo, 1.200 USD, está en $Q = 200$, donde las dos curvas valen 600. A los lados el costo sube despacio: el valle es plano.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-diagrama-2))

**Teorema 11.1** (lote económico de Harris). Si $D, S, H > 0$, la función $C(Q) = DS/Q + HQ/2$ tiene un único mínimo en $Q > 0$, que es

$$
Q^* = \sqrt{\frac{2DS}{H}},
$$

y en ese punto el costo de pedir es igual al de mantener, y $C(Q^*) = \sqrt{2DSH}$.

**Demostración · [Teorema 11.1](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#c11-harris).** La derivada es $C'(Q) = -DS/Q^2 + H/2$ y la segunda, $C''(Q) = 2DS/Q^3$, es positiva para todo $Q > 0$: la función es estrictamente convexa, así que su único punto crítico es el mínimo. Igualar $C'(Q) = 0$ da $Q^2 = 2DS/H$, o sea $Q^* = \sqrt{2DS/H}$. En ese punto, $DS/Q^* = HQ^*/2$ (es la misma ecuación reordenada), por lo que $C(Q^*) = 2 \cdot HQ^*/2 = HQ^* = \sqrt{2DSH}$. $\blacksquare$

∎

Con los datos de la tienda:

$$
Q^* = \sqrt{\frac{2 \times 2.400 \times 50}{6}} = \sqrt{40.000} = 200 \text{ cajas}, \qquad C(Q^*) = \sqrt{2 \times 2.400 \times 50 \times 6} = 1.200 \text{ USD al año}.
$$

Son 12 pedidos al año, uno cada 20 días hábiles. La fórmula dice más cosas de las que parece.

- **Es lenta para cambiar.** $Q^*$ crece con la raíz cuadrada de $S$ y $D$. Si el costo de pedir se cuadruplica (de 50 a 200 USD), el lote óptimo apenas se duplica (de 200 a 400), no se cuadruplica.
- **Es tolerante a los errores.** Sustituyendo $Q = \lambda Q^*$ se obtiene $C(Q)/C(Q^*) = \tfrac{1}{2}(\lambda + 1/\lambda)$. Si el lote se equivoca un 25 % hacia abajo ($\lambda = 0{,}75$), el costo sube solo un 4,2 %; un 50 % hacia arriba ($\lambda = 1{,}5$), un 8,3 %; el doble, o la mitad, un 25 %, que es la diferencia entre los 1.500 USD de $Q = 100$ y los 1.200 del óptimo. Por eso no importa que $S$ y $H$ se conozcan mal: la fórmula se usa con cifras redondas y funciona.
- **Está unida a la ley de Little.** El inventario medio de 100 cajas, por la ley de Little del capítulo [10](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) ($L = \lambda W$), es el ritmo de venta (10 cajas por día) por el tiempo medio que una caja pasa en el estante (10 días, la mitad del ciclo de 20). Para guardar menos hay que vender más rápido o pedir más seguido.

El modelo sirve para algo más que para calcular. Dice qué hacer cuando las cifras cambian: si pedir se vuelve más barato (un pedido electrónico en vez de uno en papel), el lote óptimo baja y se piden lotes menores más seguido; ese es el mecanismo detrás de la mercancía «justo a tiempo» (*just-in-time*). Cuando la demanda no es constante, sino conocida mes a mes y variable, el modelo de lote constante ya no sirve y se usa la programación dinámica del plan de producción de la distribuidora (capítulo [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html)). Cuando la demanda es incierta, siguen las secciones 4 y 5.

## Punto de reorden y tiempo de entrega

El lote dice **cuánto** pedir. Falta **cuándo**. Si el pedido llegara en el instante en que se hace, se pediría al llegar a cero. Pero el almacén tarda en entregar: el **tiempo de entrega** (*lead time*) es, en este caso, $L = 5$ días hábiles entre el pedido y la llegada de las cajas. Si la tienda espera a quedarse sin cajas para pedir, estará 5 días sin mercancía en cada ciclo.

La solución es pedir **antes**: cuando el estante tenga justo lo que se va a vender durante la espera. Es el **punto de reorden**, $R$:

$$
R = d \times L = 10 \text{ cajas/día} \times 5 \text{ días} = 50 \text{ cajas}
$$

Con 50 cajas en el estante se hace el pedido; durante los 5 días siguientes se venden 50; el estante llega a cero justo cuando llega el pedido, y el ciclo de 20 días se repite. El lote y el punto de reorden son decisiones separadas: $Q^*$ sale de equilibrar costos y $R$ sale solo de la demanda durante la entrega.

*Diagrama: **La sierra del inventario y el punto de reorden.** Arriba, sin incertidumbre: el estante baja de 200 a 50 cajas en 15 días, se pide (punto rojo), la entrega tarda 5 días y el lote llega (punto verde) con el estante en cero. Abajo, el mismo ciclo con 11 cajas de seguridad, la sección siguiente: se pide con 61 y el estante nunca baja de 11.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-diagrama-3))

Hay una sutileza cuando la entrega es más larga que el ciclo, por ejemplo $L = 25$ días con un ciclo de 20: cuando llega el pedido anterior, ya hay otro en camino. La regla se aplica entonces a la **posición del inventario** (*inventory position*), que es lo que hay en el estante más lo que viene en camino: se pide cuando la posición baja de $R = dL$. Con esa definición, la regla funciona para cualquier tiempo de entrega.

## Demanda incierta: inventario de seguridad y nivel de servicio

La demanda de la tienda no es exactamente 10 cajas por día: es 10 en promedio. Algunos días se venden 7 y otros 14. Con $R = 50$, la mitad de los ciclos la demanda durante la entrega pasa de 50 y el estante se vacía antes de que llegue el pedido. Es un servicio pésimo, de 50 %.

> **Imagínalo así.** Un conductor sabe que el trayecto a la ciudad vecina tarda 50 minutos en promedio. Si sale 50 minutos antes de la cita, llega tarde la mitad de las veces. Sale con **margen**: 10 minutos más, para el tráfico. Cuanto más importante sea la cita, más margen. El margen no acorta el viaje: se paga con tiempo de espera cuando el tráfico fue bueno. El inventario de seguridad es el mismo margen, pagado con cajas guardadas.

El **inventario de seguridad** (*safety stock*) es la cantidad extra que se suma al punto de reorden para cubrir los días en que la demanda de la entrega supera el promedio. Se calcula con la distribución de la demanda durante la entrega. Si la demanda de cada día es independiente, con media $d = 10$ y desviación $\sigma = 3$ cajas, la demanda de $L = 5$ días tiene media $dL = 50$ y desviación

$$
\sigma_L = \sigma\sqrt{L} = 3\sqrt{5} = 6{,}71 \text{ cajas}.
$$

La desviación crece con $\sqrt{L}$ y no con $L$: lo que varía de un día se compensa en parte con lo que varía de los otros días (las varianzas de variables independientes se suman, las desviaciones no). Si además el tiempo de entrega varía, con desviación $\sigma_T$ días, la desviación total es $\sqrt{L\sigma^2 + d^2\sigma_T^2}$.

Se elige entonces un nivel de servicio, la probabilidad de no quedarse sin cajas durante la entrega de un ciclo, $\alpha$, y se pone el punto de reorden en el percentil que le corresponde de esa distribución normal:

$$
R = dL + z_\alpha\,\sigma\sqrt{L}, \qquad \text{existencias de seguridad} = z_\alpha\,\sigma\sqrt{L},
$$

donde $z_\alpha$ es el percentil $\alpha$ de la normal estándar. Con la Caja Hogar:

| Nivel de servicio | $z$ | Seguridad | Punto de reorden | Costo de guardarla al año |
|---|---|---|---|---|
| 50 % | 0 | 0 | 50 | 0 USD |
| 90 % | 1,282 | 8,6 cajas | 58,6 | 52 USD |
| 95 % | 1,645 | 11,0 cajas | 61,0 | 66 USD |
| 99 % | 2,326 | 15,6 cajas | 65,6 | 94 USD |

*Diagrama: **La demanda durante la entrega.** Una campana con media 50 y desviación 6,7. Cada línea vertical es un punto de reorden y el nivel de servicio que le corresponde: el área a su izquierda. La zona sombreada, 5 %, es la probabilidad de agotarse con $R = 61{,}0$. Bajo la figura, la cuenta de la seguridad.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-diagrama-4))

El costo crece despacio y el servicio se vuelve caro al final: subir del 90 al 95 % cuesta 2,4 cajas más; del 95 al 99 %, 4,6 cajas más. En la práctica el servicio al 100 % no existe, porque con una normal siempre queda cola, y el costo de acercarse crece sin límite.

Un detalle importante es que el nivel de servicio por ciclo mide **cuántos ciclos** tienen faltante, no **cuántas cajas** faltan. Con $R = 58{,}6$ (el 90 %), uno de cada diez ciclos tiene algún faltante, pero la cantidad esperada de cajas que faltan en un ciclo es de solo 0,318, de las 200 que se piden: la tienda surte el 99,84 % de lo que le piden sus clientes. Esa otra medida se llama **tasa de surtido** (*fill rate*) y es la que sienten los clientes. Con el 95 %, la tasa de surtido es 99,93 %; con el 99 %, 99,99 %. Las cajas faltantes por ciclo son $\sigma\sqrt{L}\,L(z)$, con la **función de pérdida** (*loss function*) $L(z) = \varphi(z) - z\,(1 - \Phi(z))$, donde $\varphi$ y $\Phi$ son la densidad y la distribución de la normal estándar: con $z = 1{,}282$, $L(z) = 0{,}0473$ y $6{,}708 \times 0{,}0473 \approx 0{,}318$. La misma función aparece en la nota del laboratorio de la sección siguiente, para la utilidad esperada del pan del día.

> **Laboratorio interactivo: El nivel de inventario de una tienda en el tiempo: mueve el lote y el punto de reorden y mira costos y faltantes**
>
> Con los valores por omisión (Q = 200, R = 50, sin variación) la sierra baja justo a cero cuando llega cada pedido y el costo es 1.200 USD: 12 pedidos (600) más 100 cajas en promedio (600). Sube Q a 400 o bájalo a 100 y mira que el costo se mueve hacia 1.500. Con R = 30 el estante se vacía dos días en cada ciclo. Pulsa «Con σ = 3 y 11 cajas de seguridad (R = 61)»: ahora hay demanda variable y la lectura da 648 USD de inventario contra 600 (108,0 cajas en promedio contra 100,0) y 3,1 cajas perdidas en el año. Las 11 cajas de seguridad de la teoría cuestan 66 USD al año; el laboratorio revisa el estante una vez por día y pide un poco después de cruzar R, y es una sola muestra de 240 días, por eso la lectura da menos. Baja R a 50 con σ = 3 y mira aparecer los días sin existencias.
>
> Una tienda vende 10 cajas por día durante 240 días hábiles (2.400 al año), la entrega tarda 5 días, cada pedido cuesta 50 USD y guardar una caja cuesta 6 USD al año. Si se acaba el estante, la venta se pierde y cada caja perdida se valora en 5 USD (cifra del laboratorio, no del capítulo). Se pide cuando lo que hay en el estante más lo que viene en camino baja de R. Con σ > 0 la demanda de cada día es normal, con una muestra fija; «Otra muestra» sortea otra.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-lab-1

### Práctica (en la terminal): Calcula el lote, el punto de reorden y la seguridad, y comprueba el nivel de servicio simulando

Necesitas el entorno virtual de la carpeta `operaciones` (si no lo tienes, créalo como en el capítulo [1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html)) con dos bibliotecas, `scipy` y `numpy`:

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
pip install scipy numpy

# macOS y Linux
cd operaciones
source .venv/bin/activate
pip install scipy numpy
```

Con el entorno activo, guarda este programa como `inventarios.py`. Calcula las cifras de la sección con fórmulas y después las comprueba simulando 200.000 ciclos de reposición. Solo escribe el archivo del programa.

```
import math
import numpy as np
from scipy.stats import norm

# La Caja Hogar de una tienda
D, S, H = 2400, 50, 6            # cajas por año, USD por pedido, USD por caja y año
q_opt = math.sqrt(2 * D * S / H)
print(f"Lote económico: Q* = {q_opt:.0f} cajas, {D / q_opt:.0f} pedidos al año")
for Q in (100, 150, 200, 300, 400):
    pedir, guardar = D / Q * S, Q / 2 * H
    print(f"Q = {Q:3d}: pedir {pedir:5.0f} + guardar {guardar:5.0f} = {pedir + guardar:5.0f} USD al año")

# Punto de reorden y existencias de seguridad
d, L, sigma = D / 240, 5, 3      # cajas por día, días de entrega, desviación diaria
sigma_L = sigma * math.sqrt(L)   # desviación de la demanda durante la entrega
print(f"\nPunto de reorden sin incertidumbre: {d * L:.0f} cajas")

# Comprobación con 200.000 ciclos simulados: cada uno suma cinco días de demanda
rng = np.random.default_rng(11)
demanda_entrega = rng.normal(d, sigma, (200_000, L)).sum(axis=1)
for nivel in (0.90, 0.95, 0.99):
    z = norm.ppf(nivel)
    seguridad = z * sigma_L
    reorden = d * L + seguridad
    sin_faltante = np.mean(demanda_entrega <= reorden)
    print(f"Nivel {nivel:.0%}: z = {z:.3f}, seguridad {seguridad:4.1f}, reorden {reorden:5.1f}, "
          f"ciclos sin faltante simulados {sin_faltante:.1%}, guardarla cuesta {seguridad * H:3.0f} USD al año")
```

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
python inventarios.py

# macOS y Linux
cd operaciones
source .venv/bin/activate
python3 inventarios.py
```

1. Comprueba que los cinco costos de la tabla del lote (1.500, 1.250, 1.200, 1.300 y 1.500) coinciden con los del capítulo.
2. Cambia `H = 6` por `H = 12` (el doble de caro guardar) y mira cuánto baja $Q^*$: debería ser el 71 % de antes ($1/\sqrt{2}$).
3. Cambia `sigma = 3` por `sigma = 6` y compara las existencias de seguridad.

**Qué observar:** que el lote es 200 y cuesta 1.200 USD, que el punto de reorden con servicio del 95 % es 61,0 y que la fracción de ciclos sin faltante que sale de la simulación queda en 90,1 %, 95,1 % y 99,0 %, muy cerca del nivel que se pidió: la fórmula con la campana normal funciona. Al duplicar $\sigma$ se duplica la seguridad (de 11,0 a 22,1), pero el punto de reorden no se duplica, porque la media de 50 cajas no cambia.

## El problema del vendedor de periódicos y la razón crítica

Hasta aquí el inventario se repite cada ciclo y lo que sobra se aprovecha en el siguiente. Hay decisiones de **una sola vez**, en las que lo que sobra se pierde, o casi: el periódico de la mañana, el pan del día, la fruta de temporada, los abrigos de una temporada, los boletos de un concierto. El caso clásico se llama **problema del vendedor de periódicos** (*newsvendor problem*) por el vendedor que compra los periódicos de la mañana y no puede devolver los que no vende. Edgeworth ya planteó el razonamiento en 1888 para los depósitos de un banco; Arrow, Harris y Marschak lo formalizaron en 1951 como un problema de inventarios.

Una tienda clienta tiene uno: **el pan del día**. Cada mañana decide cuántas piezas hornear antes de saber cuántas se van a vender, con estos datos:

- Cada pieza cuesta 0,60 USD, se vende a 1,50 USD y la que sobra se vende al final del día a 0,10 USD (para migas y pan duro).
- La demanda del día es incierta: normal, con media 100 y desviación 20 piezas.

> **Imagínalo así.** Es como planear cuánta comida cocinar para una reunión de la que no sabes cuántos llegarán. Si cocinas poco, algunos invitados se quedan con hambre y la reunión se arruina. Si cocinas de más, sobran platos que se tiran o se comen recalentados. No se trata de acertar el número, que es imposible, sino de decidir de qué lado equivocarte, según qué cuesta más: que falte o que sobre.

La decisión depende de dos costos, uno por cada manera de equivocarse:

- **Costo de faltar** (*underage cost*), $c_u = $ precio $-$ costo $= 1{,}50 - 0{,}60 = 0{,}90$ USD: la utilidad que se deja de ganar por cada pieza que no se tenía y se pudo vender.
- **Costo de sobrar** (*overage cost*), $c_o = $ costo $-$ rescate $= 0{,}60 - 0{,}10 = 0{,}50$ USD: lo que se pierde por cada pieza que no se vendió.

**Teorema 11.2** (razón crítica del vendedor de periódicos). Sea $D$ la demanda, con función de distribución $F$ continua y creciente. El costo esperado por hornear $q$ piezas, $G(q) = c_o\,\mathbb{E}[(q - D)^+] + c_u\,\mathbb{E}[(D - q)^+]$, se minimiza en el único $q^*$ que cumple

$$
F(q^*) = \frac{c_u}{c_u + c_o}.
$$

**Demostración · [Teorema 11.2](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#c11-critica).** Derivando bajo la esperanza, $\frac{d}{dq}\mathbb{E}[(q - D)^+] = F(q)$ (la probabilidad de que sobre) y $\frac{d}{dq}\mathbb{E}[(D - q)^+] = -(1 - F(q))$ (menos la probabilidad de que falte). Entonces $G'(q) = c_o F(q) - c_u(1 - F(q)) = (c_o + c_u)F(q) - c_u$. Es creciente en $q$ porque $F$ lo es, así que $G$ es convexa y el mínimo está donde $G'(q^*) = 0$, es decir, donde $F(q^*) = c_u/(c_u + c_o)$. $\blacksquare$

∎

Hay una lectura sin cálculo, y es la que conviene recordar: se hornea una pieza más **mientras la probabilidad de venderla sea mayor que $c_o/(c_u + c_o)$**. La pieza número $q$ se vende con probabilidad $1 - F(q)$ y entonces gana 0,90; con probabilidad $F(q)$ sobra y pierde 0,50. Conviene hasta que ambos se igualan. El cociente $c_u/(c_u + c_o)$ se llama **razón crítica** (*critical ratio*): es el nivel de servicio óptimo.

Con el pan del día:

$$
\text{razón crítica} = \frac{0{,}90}{0{,}90 + 0{,}50} = 0{,}643, \qquad q^* = 100 + 20 \times z_{0{,}643} = 100 + 20 \times 0{,}366 = 107{,}3 \text{ piezas}.
$$

Se hornean 107,3 piezas (en la práctica, 107): más que la media, porque faltar cuesta más que sobrar. Lo que sorprende es el riesgo: con $q^*$, el pan **se agota el 35,7 % de los días**. Parece mucho, pero es lo óptimo: hornear más para bajar ese porcentaje cuesta más en sobrantes de lo que gana en ventas. La utilidad esperada sale de 79,55 USD al día.

*Diagrama: **El pan del día.** La campana es la demanda del día, con media 100. La línea vertical es $q^* = 107{,}3$: a su izquierda queda el 64,3 % de la probabilidad (los días en que alcanza para todos) y a su derecha el 35,7 % (los días en que se agota). Abajo, los dos costos de equivocarse y la razón crítica que los resume.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-diagrama-5))

Dos cosas más para recordar. Primero, la razón crítica es el único dato que importa de los costos: cambia $q^*$ al mover precio, costo o rescate. Con costo 0,90 la razón baja a 0,429 y $q^* = 96{,}4$ (hornear menos que la media); con costo 0,40 sube a 0,786 y $q^* = 115{,}8$; sin rescate (0,00) es 0,600 y $q^* = 105{,}1$. Segundo, hornear la media (100) parece sensato, pero da 78,83 USD al día contra 79,55 del óptimo: el error es pequeño porque la utilidad esperada es plana alrededor del máximo, igual que el costo del lote económico. Y con demanda **discreta** (piezas enteras), $q^*$ es el menor entero cuya probabilidad acumulada alcanza la razón crítica.

> **Laboratorio interactivo: El vendedor de periódicos: mueve costo y precio y mira cómo cambia la cantidad óptima sobre la distribución de la demanda**
>
> Con los datos del capítulo la razón crítica es 0,643 y q* = 107,3. Sube el costo de la pieza de 0,60 a 0,90 y mira cómo la línea se mueve a la izquierda del 100. Sube el precio a 2,00 y mira que se mueve a la derecha. Fija «lo que tú hornearías» en 100 y compara la utilidad con la del óptimo. Sube σ a 40: la cantidad óptima se aleja más de la media, porque la demanda se dispersa más ($q^* = \mu + z\sigma$).
>
> La demanda del día es normal con media 100. Cada pieza que falta pierde cu = precio − costo; cada pieza que sobra pierde co = costo − rescate. La cantidad óptima deja a su izquierda una probabilidad cu / (cu + co) de la demanda. La utilidad esperada de hornear q es precio · E[ventas] + rescate · E[sobrante] − costo · q, con E[ventas] = 100 − σ · L(z) y L(z) = φ(z) − z · (1 − Φ(z)).
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-lab-2

### Práctica (en la terminal): Encuentra el pan óptimo con una fórmula y con un millón de días simulados

Con el mismo entorno virtual activo, guarda este programa como `vendedor.py`. Calcula $q^*$ con la razón crítica y después simula un millón de días con demanda normal para ver la utilidad media de varias cantidades. Corre en unos segundos y no toca archivos.

```
import numpy as np
from scipy.stats import norm

costo, precio, rescate = 0.60, 1.50, 0.10        # USD por pieza de pan
media, sigma = 100, 20                           # demanda del día: normal

razon = (precio - costo) / (precio - rescate)    # cu / (cu + co)
q_opt = norm.ppf(razon, loc=media, scale=sigma)
print(f"Razón crítica {razon:.3f}: hornear q* = {q_opt:.1f} piezas")

# Un millón de días simulados para comparar cantidades
rng = np.random.default_rng(11)
demanda = np.maximum(rng.normal(media, sigma, 1_000_000), 0)

def utilidad_media(q):
    vendidas = np.minimum(q, demanda)
    return (precio * vendidas + rescate * (q - vendidas) - costo * q).mean()

for q in (90, 100, q_opt, 115, 120, 140):
    agota = np.mean(demanda > q)
    print(f"q = {q:6.1f}: utilidad media {utilidad_media(q):5.2f} USD por día, se agota el {agota:.1%} de los días")
```

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1
python vendedor.py

# macOS y Linux
cd operaciones
source .venv/bin/activate
python3 vendedor.py
```

1. Compara el $q^*$ con el del capítulo y la utilidad máxima con la que se da en «Qué observar».
2. Cambia `costo = 0.60` por `costo = 0.90` y por `costo = 0.40` y mira hacia dónde se mueve $q^*$.
3. Pon `rescate = 0.60` (lo que sobra se recupera entero): ¿qué le pasa a la razón crítica y a $q^*$?

**Qué observar:** que $q^*$ da 107,3 y que la utilidad media máxima simulada, 79,56 USD, está ahí, con muy poca ventaja sobre hornear 100 (78,84) o 115 (78,83): el máximo es plano. Son promedios de un millón de días: la cuenta exacta da 79,55, 78,83 y 78,83, y la diferencia de un centavo es ruido de la simulación. El porcentaje de días en que se agota baja de 69,2 % con 90 piezas a 2,3 % con 140, pero la utilidad cae por encima de 107, que es lo que dice la razón crítica. Con rescate igual al costo (0,60), sobrar no cuesta nada ($c_o = 0$), la razón crítica es 1 y la fórmula pide una cantidad infinita: `norm.ppf(1)` da `inf`. Por eso, con ese cambio, Python escribe un `RuntimeWarning` y la fila de $q^*$ muestra `nan` en la utilidad: la cuenta con una cantidad infinita no tiene sentido, y es lo esperado.

## Políticas de revisión continua y periódica, (s, S) y el efecto látigo

Todo lo anterior supone que se mira el estante y se decide. Una **política de inventario** (*inventory policy*) es la regla que dice cuándo pedir y cuánto. Se distinguen dos grandes familias según cuándo se mira.

**Revisión continua** (*continuous review*): se vigila el inventario todo el tiempo (hoy lo hace el sistema de caja o el código de barras) y se pide en el momento en que la posición baja de un umbral $s$. La política de $(s, Q)$ es la del punto de reorden de la sección 3: al llegar a $s$, se pide siempre $Q$. Una variante es la política $(s, S)$: al llegar a $s$ o menos, se pide **lo que haga falta para subir hasta $S$**. Cuando la demanda baja de a una caja, las dos coinciden con $S = s + Q$. La diferencia aparece cuando la demanda llega en saltos (una tienda que se lleva 20 cajas de una vez): la posición puede quedar muy por debajo de $s$, y $(s, S)$ repone todo el faltante, mientras que $(s, Q)$ pide solo $Q$ y puede quedarse corta. Herbert Scarf demostró en 1960 que, cuando pedir tiene un costo fijo, la mejor política posible es de tipo $(s, S)$, bajo condiciones razonables de costos.

**Revisión periódica** (*periodic review*): se mira el inventario cada $T$ días (cada semana, cuando pasa el camión del almacén) y se pide para subir hasta un nivel $S$. Es la política $(T, S)$. Aquí el pedido de hoy debe cubrir hasta que llegue el siguiente, que es después de $T + L$ días, por lo que $S = d(T + L) + z\,\sigma\sqrt{T + L}$. Con la Caja Hogar al 95 %, revisando cada 5 días y con entrega de 5: $S = 10 \times 10 + 1{,}645 \times 3 \times \sqrt{10} = 115{,}6$ cajas, de las cuales 15,6 son de seguridad. Con revisión continua bastaban 11,0. Y revisando cada 10 días, la seguridad sube a 19,1. Mirar menos seguido sale más barato en trabajo, pero se paga en cajas guardadas.

*Diagrama: **La política $(s, S)$.** En cada revisión se calcula la posición. Si es mayor que $s$, no se hace nada; si es menor o igual, se piden $S$ menos la posición cajas, se espera la entrega y el pedido llega. Abajo, el ejemplo con $s = 61$ y $S = 261$: con posición 58 se piden 203 cajas, y con posición 70, nada.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html#11-diagrama-6))

|  | Revisión continua $(s, Q)$ o $(s, S)$ | Revisión periódica $(T, S)$ |
|---|---|---|
| Cuándo se pide | al cruzar $s$ | cada $T$ días |
| Cuánto se pide | $Q$, o hasta $S$ | hasta $S$ |
| La seguridad cubre | $L$ | $T + L$ |
| Seguridad de la Caja Hogar (95 %) | 11,0 cajas | 15,6 cajas con $T = 5$ |
| Conviene cuando | el artículo es caro y se vigila solo | muchos artículos con el mismo proveedor y el mismo camión |

**El efecto látigo** (*bullwhip effect*). Hay un fenómeno que ningún modelo de un solo estante muestra y que aparece al unir estantes en una cadena: tienda, almacén, fábrica, proveedor de materia prima. Cada eslabón ve la demanda del eslabón de abajo y la usa para pronosticar (*forecast*) y pedir. El resultado es que **los pedidos varían mucho más que las ventas**, y la variación crece a medida que se sube en la cadena, como la punta de un látigo. Lo describió Jay Forrester en 1961, se estudió con el juego de la cerveza (*beer game*) del MIT (*Massachusetts Institute of Technology*) y Lee, Padmanabhan y Whang lo documentaron en 1997 con el caso de los pañales desechables: las ventas en las tiendas eran casi planas y los pedidos a la fábrica oscilaban con fuerza.

Se puede ver con un modelo mínimo. Una tienda pronostica la demanda con el promedio de los últimos $p$ días y cada día pide para subir hasta un nivel que cubre $L + 1$ días de ese pronóstico (la entrega más el día de revisión). Si la demanda diaria es independiente, con varianza $\sigma^2$, el pedido de cada día es lo que se vendió ayer más el cambio del nivel objetivo, y su varianza es

$$
\frac{\operatorname{Var}(\text{pedidos})}{\operatorname{Var}(\text{ventas})} = 1 + \frac{2(L+1)}{p} + \frac{2(L+1)^2}{p^2}.
$$

Con la entrega de 5 días y un pronóstico de $p = 10$ días, la varianza de los pedidos es **2,92 veces** la de las ventas; la desviación, 1,7 veces. Una simulación de 400.000 días da 2,92. Chen, Drezner, Ryan y Simchi-Levi cuantificaron este efecto en 2000 para políticas de este tipo, con pronósticos de varios tipos. Nótese que el efecto crece con la entrega $L$ y baja con el promedio $p$: pronosticar con más datos lo suaviza, pero nunca lo elimina.

Las causas, según Lee y sus coautores, son cuatro: **actualizar el pronóstico** con cada dato (lo que acaba de pasar), **agrupar los pedidos** en lotes (justo lo que hace el lote económico), **fluctuaciones de precio** (promociones que adelantan las compras) y **racionamiento** (cuando algo escasea, los clientes piden de más). Los remedios que se usan son compartir los datos de ventas de la última tienda con toda la cadena, reducir los tiempos de entrega y los lotes, estabilizar los precios y que el proveedor administre el inventario de sus clientes (*vendor-managed inventory*, VMI). El efecto látigo no es un error de nadie: es lo que ocurre cuando cada eslabón decide bien con la información que tiene.

> **Un caso real.** **Una cadena de tiendas.** Un operador de tiendas de barrio de la región notó que sus pedidos al almacén central subían y bajaban mucho más que las ventas de caja. Descubrió que cada tienda pedía en lotes grandes por conveniencia, y que cada promoción del proveedor desataba un pico de pedidos. Pasó a que el almacén viera las ventas de todas las tiendas cada día y repusiera en cajas más chicas y más seguido. Los pedidos al proveedor se aplanaron y bajó el inventario del almacén. Es un caso genérico; no corresponde a ninguna empresa en particular.

> **En la práctica.** **Dónde vive la idea.** Los sistemas de planificación de recursos empresariales (*enterprise resource planning*, ERP), como SAP (un producto comercial), Odoo o ERPNext (de código abierto), traen el punto de reorden, el inventario de seguridad por nivel de servicio y las políticas $(s, S)$ como parámetros de cada artículo, y los sistemas de caja de las tiendas generan los pedidos sugeridos. Las grandes cadenas pronostican la demanda de cada artículo en cada tienda con aprendizaje automático (*machine learning*) y calculan la seguridad con la incertidumbre del pronóstico, no con una $\sigma$ histórica fija. En Python, las bibliotecas de optimización de cadenas de suministro (por ejemplo, la de código abierto `stockpyl`) implementan estos modelos y los de varios escalones; la simulación de eventos discretos (el curso de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html)) sirve para los casos que no tienen fórmula. La optimización de lotes con restricciones (capacidad del camión, presupuesto, espacio) pasa a ser un problema entero, de los capítulos [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) y 14.

## La idea clave

El lote óptimo equilibra dos costos que se mueven en sentido contrario: pedir seguido (cada pedido cuesta $S$) y guardar mucho (cada caja guardada cuesta $H$). Con demanda conocida, $Q^* = \sqrt{2DS/H}$ y el costo es plano alrededor del mínimo, así que la fórmula perdona los errores. El **punto de reorden** $R = d \times L$ dice cuándo pedir, y con demanda incierta se le suma una **seguridad** $z\,\sigma\sqrt{L}$ que se paga en cajas guardadas y compra un nivel de servicio. Cuando la decisión es de una sola vez, la **razón crítica** $c_u/(c_u + c_o)$ da la cantidad óptima y la respuesta es hornear más que la media si faltar cuesta más que sobrar, aun a costa de agotarse un 35,7 % de los días. Y cuando muchos estantes se encadenan, los pedidos varían más que las ventas: es el efecto látigo.

## Pruébate

### Pruébate

- **Una tienda vende 1.800 cajas al año, pedir cuesta 40 USD y guardar una caja, 4 USD al año. ¿Cuál es el lote económico y cuánto cuesta al año?**
  Respuesta: $Q^* = \sqrt{2 \times 1.800 \times 40 / 4} = \sqrt{36.000} \approx 190$ cajas, y el costo es $\sqrt{2 \times 1.800 \times 40 \times 4} \approx 759$ USD al año.
- **Si el costo de pedir se cuadruplica, ¿qué pasa con el lote óptimo y con el número de pedidos al año?**
  Respuesta: El lote óptimo se duplica ($Q^*$ crece con la raíz cuadrada de $S$) y, por tanto, el número de pedidos al año se reduce a la mitad.
- **La demanda es de 10 cajas al día y el almacén tarda 8 días en entregar. ¿Cuál es el punto de reorden sin incertidumbre y qué significa «posición del inventario»?**
  Respuesta: $R = 10 \times 8 = 80$ cajas. La posición es lo que hay en el estante más lo que viene en camino; se pide cuando baja de $R$, lo que sigue valiendo aunque la entrega sea más larga que el ciclo.
- **¿Por qué las existencias de seguridad usan $\sigma\sqrt{L}$ y no $\sigma L$?**
  Respuesta: Porque las demandas de días distintos son independientes y sus varianzas se suman: la varianza de $L$ días es $L\sigma^2$, así que la desviación es $\sigma\sqrt{L}$. Las variaciones de un día se compensan en parte con las de otros.
- **Un vendedor compra a 1,00 USD, vende a 2,00 y no recupera nada de lo que sobra. ¿Cuál es la razón crítica y qué cantidad conviene comprar?**
  Respuesta: $c_u = 1{,}00$ y $c_o = 1{,}00$, así que la razón crítica es 0,5 y se compra la mediana de la demanda; con una normal, su media.
- **Con el pan del día, ¿por qué es óptimo que se agote el 35,7 % de los días?**
  Respuesta: Porque faltar cuesta 0,90 por pieza y sobrar, 0,50: la razón crítica 0,643 deja a la derecha de $q^*$ un 35,7 % de probabilidad. Hornear más para evitar esos días cuesta más en sobrantes de lo que se gana vendiendo.
- **¿En qué se diferencian el nivel de servicio por ciclo y la tasa de surtido?**
  Respuesta: El primero cuenta cuántos ciclos tienen algún faltante; la segunda, qué fracción de las cajas que piden los clientes se surte. Con servicio del 90 %, uno de cada diez ciclos falta, pero la tasa de surtido es de 99,84 %, porque faltan pocas cajas.
- **¿Qué dos efectos hacen que los pedidos de una cadena varíen más que sus ventas?**
  Respuesta: Por ejemplo, actualizar el pronóstico con cada dato y agrupar los pedidos en lotes. También cuentan las promociones y el racionamiento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo cambia el lote económico cuando el proveedor da un precio menor por comprar más (descuentos de todas las unidades o incrementales)?
   Pista: busca «EOQ quantity discount all-units incremental».
2. ¿Por qué no todos los artículos de un inventario merecen el mismo cuidado, y cómo se clasifican por su importancia?
   Pista: busca «inventory classification Pareto principle».
3. ¿Cómo se calcula la política $(Q, r)$ óptima cuando los faltantes se atrasan y se cobran (*backorders*) en vez de fijar un nivel de servicio?
   Pista: busca «(Q,r) inventory model backorders optimal reorder point Hadley Whitin».
4. ¿Cómo se estima la desviación $\sigma$ de la demanda con el error de un pronóstico (suavizamiento exponencial, error cuadrático medio)?
   Pista: busca «safety stock forecast error standard deviation».
5. ¿Qué es el juego de la cerveza del MIT y qué enseña sobre el efecto látigo?
   Pista: busca «MIT beer distribution game Sterman».

## Para saber más

### Para saber más

- [Wikipedia, «Economic order quantity»](https://en.wikipedia.org/wiki/Economic_order_quantity) · la fórmula, su historia y sus extensiones (descuentos, producción), en inglés
- [Wikipedia, «Newsvendor model»](https://en.wikipedia.org/wiki/Newsvendor_model) · la razón crítica y sus variantes, en inglés
- [Wikipedia, «Safety stock»](https://en.wikipedia.org/wiki/Safety_stock) · fórmulas de seguridad con demanda y entrega inciertas, en inglés
- [Wikipedia, «Bullwhip effect»](https://en.wikipedia.org/wiki/Bullwhip_effect) · causas, historia y remedios, en inglés
- [Documentación de SciPy: scipy.stats.norm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.norm.html) · la distribución normal que usan las prácticas, en inglés
