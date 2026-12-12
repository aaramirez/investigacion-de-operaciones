---
titulo: "Teoría de colas: esperas, servidores y turnos"
curso: "Investigación de operaciones"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Teoría de colas: esperas, servidores y turnos

*Un muelle con una sola cuadrilla, que carga 5 camiones por hora, recibe 4 por hora. Parece que sobra capacidad. Y sin embargo cada camión espera en promedio 48 minutos; con 4,9 llegadas por hora, 588 minutos. La teoría de colas explica por qué una fila se vuelve enorme mucho antes de que el servidor se llene, calcula la espera con fórmulas cerradas y dimensiona los turnos del día: 27 cuadrilla-horas, 675 USD, para que la espera media no pase de 10 minutos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Llegadas de Poisson y tiempos exponenciales

Cada camión de reparto de la distribuidora termina su ruta y vuelve al almacén de Puerto a cargar. Allí espera su turno en la **fila** (*queue*) del **muelle de carga** (*loading dock*), atendido por **cuadrillas** (*crews*) que cargan un camión cada una; en el modelo, cada cuadrilla es un **servidor** (*server*). Nadie coordina cuándo llega cada camión: a veces llegan tres seguidos y a veces pasan veinte minutos sin ninguno. A ese desorden se le puede poner un modelo, el de la **teoría de colas** (*queueing theory*), y hasta ahora el curso dio decisiones casi todas sin azar (capítulos [2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) a [9](https://aaramirez.github.io/investigacion-de-operaciones/09-programacion-dinamica.html)); aquí el azar es el protagonista. El primer modelo sirve para las **llegadas**.

> **Imagínalo así.** Piensa en la lluvia sobre un techo. Las gotas caen sin ponerse de acuerdo: ninguna «sabe» cuándo cayó la anterior, y en una hora cualquiera caen más o menos las mismas en promedio, aunque a veces caigan cinco en un segundo y a veces ninguna en un minuto. Los camiones que vuelven al muelle de sus rutas se parecen más a la lluvia que a un horario de tren.

Un **proceso de Poisson** (*Poisson process*) de tasa $\lambda$ (la **tasa de llegadas**, *arrival rate*) describe llegadas así: en intervalos que no se solapan, el número de llegadas es independiente, y en un intervalo de largo $t$ es una variable de Poisson de media $\lambda t$:

$$
P(\text{llegan } k \text{ camiones en una hora}) = \frac{e^{-\lambda}\,\lambda^k}{k!}
$$

Con $\lambda = 4$ camiones por hora, la probabilidad de que en una hora lleguen 4 es 0,195; la de que lleguen 0 es 0,018; la de que lleguen 9 o más, 0,021. Aunque el promedio sea 4, las horas se parecen poco entre sí.

*Diagrama: **Llegadas de Poisson con $\lambda = 4$ por hora.** A la izquierda, tres horas simuladas del mismo muelle: las llegadas se marcan sobre una línea de tiempo y cambian de una hora a otra. A la derecha, la distribución de Poisson de media 4: los valores 3 y 4 son los más probables (0,195 cada uno), pero 0 o 8 llegadas en una hora no son raros.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-1))

Hay una forma equivalente de mirar lo mismo: no contar camiones en una hora sino medir **el tiempo entre llegadas**. En un proceso de Poisson de tasa $\lambda$, esos tiempos son independientes y siguen una distribución **exponencial** (*exponential*) de media $1/\lambda$: con $\lambda = 4$ por hora, un camión cada 15 minutos en promedio, y $P(T > t) = e^{-\lambda t}$. La probabilidad de pasar 15 minutos sin llegadas es $e^{-1} = 0{,}368$ y la de pasar 30 es $e^{-2} = 0{,}135$. Lo mismo se supone del **tiempo de servicio** (*service time*): cargar un camión toma en promedio $1/\mu$; con $\mu = 5$ por hora, 12 minutos, con mucha dispersión alrededor.

La propiedad que hace tan manejable a la exponencial es que **no tiene memoria** (*memoryless*).

**Teorema 10.1** (falta de memoria de la exponencial). Si $T$ es exponencial de tasa $\lambda$, entonces para todo $s, t \ge 0$

$$
P(T > s + t \mid T > s) = P(T > t).
$$

**Demostración · [Teorema 10.1](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#c10-memoria).** Por definición de probabilidad condicional, y porque $T > s + t$ implica $T > s$,

$$
P(T > s + t \mid T > s) = \frac{P(T > s + t)}{P(T > s)} = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(T > t). \qquad \blacksquare
$$

∎

En el muelle quiere decir que si un camión lleva 10 minutos cargando, lo que le falta sigue teniendo la misma distribución que cuando empezó. Parece absurdo (nadie carga así), pero convierte la cola en un proceso donde el pasado no importa y el estado es solo cuántos camiones hay: lo que permite las fórmulas de las secciones siguientes. Cuando los datos del muelle muestran servicios más regulares o llegadas por cita previa (más parejas que la lluvia), el modelo de Poisson se aparta de la realidad, y eso se ve en la última sección. De dónde salen los procesos de Poisson, y cómo se generan con números aleatorios, está en [Probabilidad y estadística](https://aaramirez.github.io/mate-probabilidad/temario.html) y en [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

## La notación de Kendall y los procesos de nacimiento y muerte

Hay muchos tipos de cola, y David Kendall (1953) inventó una abreviatura para describirlos: **A/S/c/K/N/D**. Las tres primeras posiciones son las obligatorias y las otras, opcionales:

| Posición | Qué dice | Valores usuales |
|---|---|---|
| A | cómo llegan los clientes | M (Poisson, tiempos exponenciales; la M es de *Markov*), D (a intervalos fijos), G (general) |
| S | cómo es el tiempo de servicio | M (exponencial), D (fijo), G (cualquiera) |
| c | cuántos servidores | 1, 2, 3, … |
| K | capacidad total del sistema, con fila incluida | infinita si no se escribe |
| N | tamaño de la población que llega | infinita si no se escribe |
| D | disciplina de atención | FIFO (*first in, first out*: primero en llegar, primero en ser atendido; si no se escribe), con prioridades, etc. |

El muelle de la distribuidora, con una cuadrilla, es una **M/M/1**; con dos o tres, una **M/M/2** o **M/M/3**; si el patio solo tuviera lugar para 3 camiones en total (los que esperan y el que carga) sería una M/M/1/3, y camiones que no cupieran darían la vuelta. Un muelle con carga de duración fija sería **M/D/1**, y uno con tiempos de carga de cualquier forma, **M/G/1**.

Las colas con llegadas y servicios exponenciales comparten una estructura: el **proceso de nacimiento y muerte** (*birth-death process*). El estado es el número de camiones en el sistema, $n = 0, 1, 2, \dots$. Un «nacimiento» es una llegada, que sube el estado a $n + 1$ con tasa $\lambda_n$, y una «muerte» es una salida, que lo baja a $n - 1$ con tasa $\mu_n$. En una cola de una cuadrilla, $\lambda_n = \lambda$ y $\mu_n = \mu$; con $c$ cuadrillas, $\mu_n = \min(n, c)\,\mu$, porque con $n$ camiones solo pueden estar atendiéndose $\min(n, c)$.

*Diagrama: **Nacimiento y muerte.** Cada círculo es un estado (número de camiones en el sistema); la flecha verde es una llegada, a tasa $\lambda$, y la rosa una salida. En M/M/1 la tasa de salida es siempre $\mu$; en M/M/2 es $\mu$ con un camión y $2\mu$ desde dos, porque ya trabajan las dos cuadrillas. Abajo, las probabilidades de cada estado en M/M/1 con $\rho = 0{,}8$: la cola vacía es el estado más probable, pero las probabilidades bajan despacio.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-2))

La pregunta es qué fracción del tiempo pasa el sistema en cada estado, en régimen estable (*steady state*), $\pi_n$. La respuesta sale de una idea de contabilidad: en el largo plazo, las veces que se cruza de $n$ a $n + 1$ y las veces que se cruza de vuelta deben igualarse.

**Teorema 10.2** (distribución estacionaria de un proceso de nacimiento y muerte). Si $\sum_{n \ge 0} \prod_{i=1}^{n} \frac{\lambda_{i-1}}{\mu_i} < \infty$, el proceso tiene distribución estacionaria

$$
\pi_n = \pi_0 \prod_{i=1}^{n} \frac{\lambda_{i-1}}{\mu_i}, \qquad \pi_0 = \Big(\sum_{n \ge 0} \prod_{i=1}^{n} \frac{\lambda_{i-1}}{\mu_i}\Big)^{-1}.
$$

En particular, en una cola M/M/1 con $\rho = \lambda / \mu < 1$, $\pi_n = (1 - \rho)\,\rho^{\,n}$.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#c10-nm).** En régimen estable, el flujo de probabilidad que cruza hacia arriba la frontera entre los estados $n - 1$ y $n$ debe igualar el que cruza hacia abajo (si no, el sistema derivaría hacia un lado y no sería estable). Hacia arriba la tasa es $\pi_{n-1}\lambda_{n-1}$ (estar en $n-1$ y que llegue alguien) y hacia abajo, $\pi_n \mu_n$. Entonces $\pi_n \mu_n = \pi_{n-1} \lambda_{n-1}$, es decir, $\pi_n = \pi_{n-1}\,\lambda_{n-1}/\mu_n$, y encadenando desde $\pi_0$ resulta el producto. Las probabilidades deben sumar 1, lo que fija $\pi_0$ y exige que la suma converja. En M/M/1 el producto vale $\rho^n$, la suma es la serie geométrica $1/(1 - \rho)$, que converge si y solo si $\rho < 1$, y $\pi_0 = 1 - \rho$. $\blacksquare$

∎

El resultado tiene una condición que cambia todo: si $\rho \ge 1$ la serie no converge y **no existe régimen estable**: la fila crece sin fin. Con $\lambda = 4$ y $\mu = 5$, $\rho = 0{,}8$ y $\pi_n = 0{,}2 \cdot 0{,}8^n$: el muelle está vacío el 20 % del tiempo y hay 5 o más camiones el $0{,}8^5 = 32{,}8$ % del tiempo. Un servidor al 80 %, que parece sobrado, pasa un tercio del tiempo con cinco camiones o más en el sistema.

## La ley de Little: L = λW (con demostración intuitiva)

Tres promedios describen cualquier cola: $L$, el número medio de camiones en el sistema; $W$, el tiempo medio que un camión pasa en él, y $\lambda$, la tasa de llegadas. La **ley de Little** (*Little's law*), demostrada por John Little en 1961, los une en una sola igualdad:

$$
L = \lambda\, W
$$

Y lo asombroso es lo poco que supone: no importa cómo lleguen los camiones ni cómo se sirvan, cuántos servidores haya ni en qué orden se atienda. Vale para el sistema completo, para solo la fila (con $L_q = \lambda\,W_q$) y para solo el servicio.

> **Imagínalo así.** Un restaurante tiene en promedio 30 comensales sentados y recibe 15 por hora. Cada uno se queda entonces, en promedio, 2 horas: $30 = 15 \times 2$. No hace falta saber nada más del restaurante. Si la gerencia quiere que se queden una hora y mantiene las llegadas, el salón debe tener 15 comensales en promedio. La ley relaciona lo que se cuenta con una foto (cuántos hay) y lo que se mide con un cronómetro (cuánto se quedan).

**Teorema 10.3** (ley de Little). En un sistema que llega a régimen estable, con $\lambda$ llegadas por unidad de tiempo en promedio, $W$ el tiempo medio de permanencia de un cliente y $L$ el número medio de clientes presentes, se cumple $L = \lambda\,W$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#c10-little).** Demostración intuitiva (la rigurosa pide cuidar los límites). Mira el sistema durante un tiempo largo $T$ y sea $A(t)$ las llegadas acumuladas y $D(t)$ las salidas acumuladas hasta $t$. El número de clientes presentes en $t$ es $A(t) - D(t)$, la distancia vertical entre las dos escaleras. Calcula el **área** entre ellas de dos maneras. Cortada **en columnas** (un instante a la vez), es la suma de los clientes presentes en cada instante: $\int_0^T (A - D)\,dt = L \cdot T$, por definición de promedio en el tiempo. Cortada **en filas** (un cliente a la vez), cada cliente aporta una franja horizontal de largo igual al tiempo que estuvo: el área es la suma de las permanencias, $N \cdot W$, con $N$ los clientes que llegaron y $W$ su permanencia media. Entonces $L \cdot T = N \cdot W$, y con $\lambda = N/T$ queda $L = \lambda W$. Si el sistema empieza y termina vacío, la igualdad es exacta; en régimen estable y con $T$ grande, los clientes que quedan a medias en los bordes pesan cada vez menos. $\blacksquare$

∎

*Diagrama: **La ley de Little con seis camiones.** Las escaleras son las llegadas acumuladas $A$ (verde) y las salidas acumuladas $D$ (rosa) durante 65 minutos. Cada franja azul es un camión, con el tiempo que pasó en el sistema; su suma es el área entre las escaleras: 84 camión-minutos. Entre 65 minutos da $L = 1{,}29$ camiones; entre 6 camiones da $W = 14$ minutos; y $6/65 \times 14 = 1{,}29$.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-3))

En el muelle con una cuadrilla, $\lambda = 4$ por hora y $W = 1$ hora (60 minutos): $L = 4 \times 1 = 4$ camiones en el sistema. Los que esperan en la fila son $L_q = \lambda W_q = 4 \times 0{,}8 = 3{,}2$ (la espera media es de 48 minutos, 0,8 horas). La diferencia $L - L_q = 0{,}8 = \rho$ es el número medio de cuadrillas ocupadas: el 80 % del tiempo hay un camión cargando. La misma ley, con otros nombres, sirve para el tiempo de entrega de una línea de producción (el inventario en proceso es la tasa de producción por el tiempo en la planta), para los pedidos pendientes de una cola de trabajos en un sistema y, en computación, para los accesos a memoria en vuelo: en [La jerarquía de memoria](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html), de Computación paralela, se usa para decir cuántos pedidos hay que tener a la vez para llenar el ancho de banda.

## M/M/1 y M/M/c: utilización, espera media y probabilidad de esperar

Las fórmulas de las colas más simples salen del teorema de nacimiento y muerte. Para **M/M/1**, con $\rho = \lambda/\mu < 1$ (la **utilización**, *utilization*: la fracción del tiempo que la cuadrilla está ocupada):

$$
L = \frac{\rho}{1 - \rho}, \qquad L_q = \frac{\rho^2}{1 - \rho}, \qquad W = \frac{1}{\mu - \lambda}, \qquad W_q = \frac{\rho}{\mu - \lambda}, \qquad P(\text{esperar}) = \rho
$$

Con $\lambda = 4$ y $\mu = 5$: $\rho = 0{,}8$, $L = 4$, $L_q = 3{,}2$, $W = 1$ hora = **60 minutos** y $W_q = 0{,}8$ horas = **48 minutos**. El 80 % de los camiones espera algo.

Lo que importa de las fórmulas es la forma: el denominador $1 - \rho$ **se acerca a cero** cuando $\rho$ se acerca a 1, y la espera no crece en proporción sino de forma explosiva:

| Utilización ρ | λ (camiones/h) | Espera en fila Wq | Permanencia W | En el sistema L |
|---|---|---|---|---|
| 0,5 | 2,5 | 12 min | 24 min | 1,0 |
| 0,7 | 3,5 | 28 min | 40 min | 2,3 |
| 0,8 | 4,0 | 48 min | 60 min | 4,0 |
| 0,9 | 4,5 | 108 min | 120 min | 9,0 |
| 0,95 | 4,75 | 228 min | 240 min | 19,0 |
| 0,98 | 4,9 | 588 min | 600 min | 49,0 |
| 0,99 | 4,95 | 1.188 min | 1.200 min | 99,0 |

Pasar de 4 a 4,5 llegadas por hora (un 12,5 % más de camiones) más que duplica la espera: de 48 a 108 minutos. Y de 4,5 a 4,9 (un 9 % más) la multiplica por más de cinco. Es una **curva en forma de palo de hockey**: tranquila hasta cerca de 0,7 y casi vertical después. La razón es intuitiva: cuando el servidor casi nunca descansa, una racha de llegadas seguidas no se puede absorber con los ratos libres posteriores, porque casi no hay.

*Diagrama: **La espera se dispara cerca del 100 %.** Espera media en la fila contra utilización, con $\mu = 5$ por hora por cuadrilla, para una, dos y tres cuadrillas. Con una cuadrilla: 12 minutos con $\rho = 0{,}5$, 48 con 0,8, 108 con 0,9 y 588 con 0,98. Con más cuadrillas, la curva se desplaza hacia abajo, pero igual se dispara cerca de 1.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-4))

> **Laboratorio interactivo: Acerca la utilización a 1 y mira cómo la espera media se dispara**
>
> Con una cuadrilla, pulsa ρ = 0,8, 0,9 y 0,98: la espera es 48, 108 y 588 minutos. Cambia a dos y tres cuadrillas con el mismo ρ y mira la espera. Después arrastra el deslizador de 0,5 a 0,99 con un solo servidor y busca el «codo» de la curva.
>
> Con μ = 5 por hora por cuadrilla, λ = ρ · c · 5. Para una cuadrilla (M/M/1), Wq = ρ / (μ (1 − ρ)); para c cuadrillas, Wq = P(esperar) / (c μ − λ) con la fórmula C de Erlang. El eje vertical llega a 600 minutos; las curvas que pasan de ahí se cortan.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-lab-2

Con varias cuadrillas, el modelo es **M/M/c** y las fórmulas se apoyan en $a = \lambda/\mu$, la **carga ofrecida** (*offered load*): cuántas cuadrillas haría falta tener ocupadas todo el tiempo. Para que haya régimen estable se necesita $a < c$, y la utilización es $\rho = a / c$. La probabilidad de que un camión que llega **tenga que esperar** (porque las $c$ cuadrillas están ocupadas) es la **fórmula C de Erlang** (*Erlang C*, que se ve más abajo):

$$
P(\text{esperar}) = \frac{\dfrac{a^c}{c!\,(1 - \rho)}}{\displaystyle\sum_{k=0}^{c-1} \frac{a^k}{k!} + \frac{a^c}{c!\,(1 - \rho)}}, \qquad L_q = P(\text{esperar})\,\frac{\rho}{1 - \rho}, \qquad W_q = \frac{L_q}{\lambda}
$$

Con $\lambda = 8$ camiones por hora (el pico de las 9:00), $\mu = 5$:

| Cuadrillas c | Utilización ρ | P(esperar) | Wq | W | L |
|---|---|---|---|---|---|
| 1 | 1,6 | — | no hay régimen estable |  |  |
| 2 | 0,80 | 0,711 | 21,3 min | 33,3 min | 4,44 |
| 3 | 0,53 | 0,274 | 2,3 min | 14,3 min | 1,91 |
| 4 | 0,40 | 0,091 | 0,5 min | 12,5 min | 1,66 |

Pasar de dos a tres cuadrillas baja la espera de 21,3 a 2,3 minutos: casi diez veces menos con un 50 % más de personal. Y de tres a cuatro ahorra solo 1,8 minutos. Los dos extremos tienen sentido: con pocas cuadrillas, cada una agregada rescata mucha espera; con muchas, se compra tiempo libre.

Un efecto que sorprende es la **economía de escala**. Si el muelle se dividiera en dos filas separadas, una por cuadrilla, cada una con $\lambda = 4$, cada camión esperaría 48 minutos (dos M/M/1). Con una sola fila y las dos cuadrillas atendiendo al primero que se libere, con $\lambda = 8$, la espera es de 21,3 minutos: la misma utilización (0,8) con menos de la mitad de espera. Una cuadrilla que queda libre ya no se desperdicia mientras en la otra fila hay camiones. Por eso los bancos, los aeropuertos y los centros de atención usan una sola fila para varios servidores.

### Práctica (en la terminal): Calcula con Python la espera del muelle para una, dos y tres cuadrillas y los turnos del día

Vas a escribir las fórmulas de M/M/c con la biblioteca estándar de Python y a reproducir las cifras de la sección: la espera con una cuadrilla (48, 108 y 588 minutos), con dos y con tres, y el número de cuadrillas por hora que cumple una espera media de 10 minutos (los turnos del día, que se explican en la sección siguiente). No instala ninguna biblioteca, pero sí crea una carpeta `operaciones`, un entorno virtual y el archivo `muelle.py`.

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

Guarda esto como `muelle.py` dentro de `operaciones`:

```
import math

MU = 5            # camiones que una cuadrilla atiende por hora
META = 10         # espera media máxima, en minutos
COSTO_HORA = 25   # USD por cuadrilla-hora
LLEGADAS = [2, 4, 6, 8, 9, 7, 5, 6, 8, 7, 4, 2]   # camiones por hora, de 6:00 a 18:00

def erlang_c(lam, mu, c):
    """Cola M/M/c: devuelve (probabilidad de esperar, espera media en minutos) o None si no es estable."""
    a = lam / mu                      # carga ofrecida, en cuadrillas
    if a >= c:
        return None
    suma = sum(a**k / math.factorial(k) for k in range(c))
    ultimo = a**c / math.factorial(c) * c / (c - a)
    p_esperar = ultimo / (suma + ultimo)
    espera_h = p_esperar / (c * mu - lam)
    return p_esperar, espera_h * 60

print("Una cuadrilla, mu = 5 por hora")
for lam in (4, 4.5, 4.9):
    p, wq = erlang_c(lam, MU, 1)
    print(f"  lambda = {lam}: utilización {lam / MU:.2f}, espera media {wq:.1f} min")
for c in (2, 3):
    p, wq = erlang_c(8, MU, c)
    print(f"Con lambda = 8 y {c} cuadrillas: P(esperar) = {p:.3f}, espera media {wq:.1f} min")

print("\nTurnos del día")
total = 0
for hora, lam in enumerate(LLEGADAS, start=6):
    c = 1
    while (r := erlang_c(lam, MU, c)) is None or r[1] > META:
        c += 1
    total += c
    print(f"  {hora}:00  llegan {lam} por hora -> {c} cuadrilla(s), espera {r[1]:.1f} min")
print(f"{total} cuadrilla-horas = {total * COSTO_HORA} USD por día")
```

```
python muelle.py
```

1. Compara las tres primeras líneas con la tabla del capítulo: 48, 108 y 588 minutos.
2. Cambia `META` a 5 y a 20 y mira cómo cambian las cuadrillas por hora y el costo del día.
3. Cambia `MU` a 6 (una cuadrilla más rápida) y mira cuántas cuadrilla-horas se ahorran.

**Qué observar:** con `META = 10` el programa da 1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2 y 1 cuadrillas, que suman 27 cuadrilla-horas y 675 USD al día. Con una meta de 5 minutos son 31 cuadrilla-horas (775 USD) y con 20 minutos, 25 (625 USD). Con `MU = 6` bajan a 23 (575 USD): una cuadrilla un 20 % más rápida ahorra 4 cuadrilla-horas, porque la espera es muy sensible a la utilización.

### Práctica (en la terminal): Simula el muelle y compara la espera medida con la fórmula

Una **simulación de eventos discretos** (*discrete-event simulation*) sirve para comprobar una fórmula, y la fórmula para comprobar la simulación. Vas a generar llegadas de Poisson y cargas exponenciales con la biblioteca estándar y medir la espera media de 200.000 camiones para cada caso.

```
# Windows (PowerShell)
cd operaciones
.venv\Scripts\Activate.ps1

# macOS y Linux
cd operaciones
source .venv/bin/activate
```

Guarda esto como `simular_muelle.py`:

```
import heapq
import random

def simular(lam, mu, c, camiones, semilla):
    """Espera media (min) y fracción que espera, con c cuadrillas, llegadas de Poisson y servicio exponencial."""
    azar = random.Random(semilla)
    libres = [0.0] * c                 # cuándo se libera cada cuadrilla
    t, esperas = 0.0, []
    for _ in range(camiones):
        t += azar.expovariate(lam)     # llega el siguiente camión
        libre = heapq.heappop(libres)  # la cuadrilla que se libera primero
        inicio = max(t, libre)
        esperas.append(inicio - t)
        heapq.heappush(libres, inicio + azar.expovariate(mu))
    return 60 * sum(esperas) / camiones, sum(e > 0 for e in esperas) / camiones

print("lambda  cuadrillas  semilla  espera media (min)  fracción que espera")
for lam, c in ((4, 1), (8, 2), (8, 3), (4.5, 1), (4.9, 1)):
    for semilla in (1, 2, 3):
        wq, pw = simular(lam, 5, c, 200_000, semilla)
        print(f"{lam:6}  {c:10}  {semilla:7}  {wq:18.1f}  {pw:19.3f}")
```

```
python simular_muelle.py
```

1. Compara cada grupo de tres semillas con la fórmula: 48,0 minutos (y 0,800) para $\lambda = 4$; 21,3 (0,711) para dos cuadrillas; 2,3 (0,274) para tres; 108 para 4,5 y 588 para 4,9.
2. Fíjate en cuánto se parecen entre sí las tres semillas de cada grupo.
3. Cambia `200_000` a `2_000` y vuelve a correr.

**Qué observar:** con $\rho$ moderada, las tres semillas dan valores cercanos a la fórmula (por ejemplo, entre 47 y 49 minutos para $\lambda = 4$). Con $\rho = 0{,}98$ las tres semillas se separan mucho (entre unos 500 y 680 minutos en una corrida típica) y con muy pocos camiones es peor: cerca de 1 la cola tarda tanto en llegar al régimen estable que una simulación corta engaña. La fórmula da lo que se espera a largo plazo; la simulación da lo que pasa en un día.

> **Laboratorio interactivo: El muelle de carga animado: mueve la tasa de llegada y el número de servidores y mira crecer o vaciarse la cola**
>
> Con λ = 4 y una cuadrilla, la teoría da 48 minutos de espera media: deja correr la animación y compara con lo medido. Sube λ a 5 o más: la fila crece sin parar. Agrega una cuadrilla y mira cómo se vacía. Prueba λ = 8 con dos y tres cuadrillas (21,3 y 2,3 minutos).
>
> Las llegadas son de Poisson y cada carga dura un tiempo exponencial de media 12 minutos (μ = 5 por hora por cuadrilla). La teoría da la espera media en el régimen estable cuando λ < c·μ; la simulación empieza con el muelle vacío y con una semilla fija, así que su promedio fluctúa y tarda en acercarse, sobre todo cuando ρ es cercana a 1. Con ρ ≥ 1 no hay régimen estable: la fila no deja de crecer.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-lab-1

## Erlang C y el dimensionamiento de turnos

La fórmula del recuadro anterior lleva el nombre de **Agner Krarup Erlang**, el ingeniero danés que a principios del siglo XX estudió, para la compañía telefónica de Copenhague, cuántas líneas hacían falta para que una llamada no esperara demasiado; sus trabajos, de 1909 a 1917, dieron las dos fórmulas que llevan su nombre. **Erlang B** es la probabilidad de que una llamada se pierda si no hay cola (M/M/c/c); **Erlang C**, la de que tenga que esperar si hay cola ilimitada (M/M/c). La unidad de carga, el **erlang**, es la $a = \lambda/\mu$ de arriba: cuántos servidores están ocupados en promedio. Los centros de atención telefónica siguen usando Erlang C para armar sus turnos, y es el mismo problema del muelle.

El problema del **dimensionamiento** es: dada la tasa de llegada de cada hora, la tasa de servicio y una meta de espera, ¿cuántos servidores hacen falta en cada hora? Como la espera siempre baja al agregar un servidor, se busca el menor número que la cumpla. Para el muelle de la distribuidora, que atiende de 6:00 a 18:00 con llegadas de 2, 4, 6, 8, 9, 7, 5, 6, 8, 7, 4 y 2 camiones por hora, cuadrillas de $\mu = 5$ y una meta de espera media de 10 minutos como máximo:

*Diagrama: **Cómo se dimensiona una hora.** Se parte de $\lambda$, $\mu$ y la meta; se empieza con el menor $c$ que da utilización menor que 1; se calcula la espera con Erlang C; si supera la meta se agrega una cuadrilla y se repite. A la derecha, el ejemplo de las 9:00: con 2 cuadrillas la espera es de 21,3 minutos y no cumple; con 3, de 2,3 minutos, sí.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-5))

| Hora | λ | c mínimo | ρ | P(esperar) | Espera media |
|---|---|---|---|---|---|
| 6:00 | 2 | 1 | 0,40 | 0,400 | 8,0 min |
| 7:00 | 4 | 2 | 0,40 | 0,229 | 2,3 min |
| 8:00 | 6 | 2 | 0,60 | 0,450 | 6,7 min |
| 9:00 | 8 | 3 | 0,53 | 0,274 | 2,3 min |
| 10:00 | 9 | 3 | 0,60 | 0,355 | 3,5 min |
| 11:00 | 7 | 3 | 0,47 | 0,202 | 1,5 min |
| 12:00 | 5 | 2 | 0,50 | 0,333 | 4,0 min |
| 13:00 | 6 | 2 | 0,60 | 0,450 | 6,7 min |
| 14:00 | 8 | 3 | 0,53 | 0,274 | 2,3 min |
| 15:00 | 7 | 3 | 0,47 | 0,202 | 1,5 min |
| 16:00 | 4 | 2 | 0,40 | 0,229 | 2,3 min |
| 17:00 | 2 | 1 | 0,40 | 0,400 | 8,0 min |

La respuesta es 1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2 y 1 cuadrillas por hora: **27 cuadrilla-horas, que a 25 USD cada una cuestan 675 USD al día**. Si en cambio se dejaran tres cuadrillas fijas todo el día para cubrir el pico, serían 36 cuadrilla-horas y 900 USD: la misma meta cuesta 225 USD más, un tercio más que el plan que sigue a la demanda. Obsérvese cuán distinta es esta decisión de las anteriores del curso: no es lineal ni entera en el sentido de un modelo, es un **cálculo de la teoría de colas** que alimenta un modelo: en el capítulo [14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) esas cuadrillas por hora se vuelven la demanda de un problema de turnos con restricciones (bloques de varias horas, descansos), que sí lo resuelve un solucionador de enteros.

*Diagrama: **Los turnos del día.** Las barras azules son las llegadas por hora, de 6:00 a 18:00; los círculos rosa, las cuadrillas que cumplen la meta de 10 minutos. El total es de 27 cuadrilla-horas y 675 USD. La capacidad sigue a la demanda en vez de fijarse en el pico.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-6))

Dos advertencias. Primera: **una espera media de 10 minutos no es una garantía de 10 minutos**. La espera tiene cola larga; en una M/M/c la probabilidad de esperar más de $t$ es $P(\text{esperar})\,e^{-(c\mu - \lambda)\,t}$. Con $\lambda = 8$ y tres cuadrillas, el 27,4 % de los camiones espera algo y el 8,5 % espera más de 10 minutos; para que el 95 % espere menos de 10 minutos hay que subir a cuatro cuadrillas (con tres, el **percentil** (*percentile*) 95 de la espera es de unos 14,6 minutos). Si lo que le importa a la gerencia es un percentil y no el promedio, el número de cuadrillas cambia. Segunda: cada hora se calculó **como si fuera un régimen estable por sí sola**, con su propio $\lambda$. Es una aproximación razonable cuando las horas son largas frente al tiempo de servicio de 12 minutos, pero no lo es al pasar de una hora tranquila a una de pico: la fila que queda a las 9:00 sigue ahí a las 10:00. Eso lo ve una simulación.

> **Laboratorio interactivo: Dimensiona los turnos del día: elige servidores por hora para cumplir una espera máxima con el menor costo**
>
> Parte del mínimo (27 cuadrilla-horas, 675 USD) y quita una cuadrilla en una hora de pico: esa hora se pone rosa. Prueba con tres cuadrillas todo el día y compara el costo (900 USD). Mueve la meta de 10 minutos a 5 y a 20 y pulsa «Poner el mínimo»: el costo pasa a 775 y a 625 USD.
>
> Cada hora se trata como un muelle M/M/c en régimen estable con sus propias llegadas (2, 4, 6, 8, 9, 7, 5, 6, 8, 7, 4 y 2 camiones por hora) y μ = 5 por cuadrilla; la cuadrilla-hora cuesta 25 USD. La espera de una hora con ρ ≥ 1 es infinita. Es una aproximación: al cambiar de hora la cola que quedó pasa a la siguiente, y eso solo lo ve una simulación.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-lab-3

## Redes de colas y cuándo hace falta simular (la simulación está en Simulación)

Un camión no solo espera a la cuadrilla: después pasa por la báscula, quizá por una revisión, y recién entonces sale. Cada paso es una cola, y la salida de una es la llegada de la siguiente: una **red de colas** (*queueing network*). En 1957 Jackson mostró algo que simplifica todo: si las llegadas externas son de Poisson, los servicios son exponenciales y los clientes se reparten entre nodos con probabilidades fijas, la red se comporta **como si cada nodo fuera una cola M/M/c independiente**, con su propia tasa de llegada (el **teorema de Jackson**, *Jackson's theorem*). Se apoya en un resultado de Burke (1956): la salida de una cola M/M/c en régimen estable es un proceso de Poisson con la misma tasa de las llegadas.

Un ejemplo en serie, con $\lambda = 8$: el muelle con dos cuadrillas (M/M/2 con $\mu = 5$, permanencia de 33,3 minutos) seguido de una báscula con un solo operador que atiende 12 camiones por hora (M/M/1 con $\mu = 12$, $\rho = 0{,}67$, permanencia de $1/(12 - 8) = 15$ minutos). Cada camión pasa en total $33{,}3 + 15 = 48{,}3$ minutos, y hay $4{,}44 + 2{,}00 = 6{,}44$ camiones en el sistema; y se cumple Little: $8 \times (48{,}3/60) = 6{,}44$. La báscula, con su tasa de 12 camiones por hora, es un dato inventado para este ejemplo.

*Diagrama: **Una red de colas en serie.** Los camiones llegan a 8 por hora al muelle (M/M/2) y de ahí pasan a una báscula (M/M/1). Por el teorema de Jackson cada nodo se analiza por separado con la misma tasa de llegada, y las permanencias se suman: 48,3 minutos y 6,44 camiones en total.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html#10-diagrama-7))

Las fórmulas cerradas existen mientras el modelo sea de esa familia. Se acaban cuando:

- **El servicio no es exponencial.** Para una cola M/G/1 la fórmula de **Pollaczek y Khinchine** da $W_q = \lambda\,E[S^2] / (2(1 - \rho))$, donde $S$ es el tiempo de servicio. Con $\lambda = 4$ y servicio de 12 minutos *exactos* (M/D/1), la espera es de 24 minutos, la mitad de la de M/M/1. La variabilidad cuesta: a igual promedio, un servicio más parejo espera menos.
- **Las llegadas cambian con la hora**, como en el muelle: un régimen estable hora por hora ignora la fila que se arrastra.
- **Hay capacidad finita** (un patio con 3 lugares), **prioridades** (camiones refrigerados primero), **abandonos** (camiones que se van de la fila), **fallas** de las cuadrillas, o **redes con muchos nodos y rutas que se bifurcan**.
- **Los datos reales no son Poisson**: las citas previas hacen llegadas más regulares y las rachas de tráfico, más agrupadas.

Entonces se **simula**: se hace avanzar un modelo del muelle evento por evento (llegada, inicio de carga, fin de carga), con tiempos tomados de los datos reales, durante miles de días virtuales, y se mide la espera. La segunda práctica de la sección de M/M/1 y M/M/c, la del muelle simulado, es una simulación de ese tipo en veinte líneas; cómo se programa en serio (generadores de números aleatorios, líneas de espera, reducción de la varianza, intervalos de confianza) es el tema del curso de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html). Un buen uso de ambas herramientas es complementario: la fórmula da el orden de magnitud al instante y dice qué variables importan; la simulación comprueba los supuestos y cuantifica lo que la fórmula no alcanza.

> **Un caso real.** Los centros de atención telefónica de empresas de todo el mundo usan Erlang C desde hace décadas para decidir cuántos agentes poner en cada franja horaria, con la misma lógica del muelle: llegadas por hora, tiempo medio de atención y una meta de espera. Sus planificadores comparan la fórmula con simulaciones, y la corrigen con un modelo que incluye abandonos (la fórmula de Erlang A), porque en una llamada, a diferencia de un camión, el cliente se cansa de esperar y cuelga. También se aplica a servidores de internet y colas de mensajes.

> **En la práctica.** **Dónde vive la idea.** La ley de Little y las fórmulas M/M/c están en cada hoja de dimensionamiento de personal, y la espera explosiva cerca del 100 % es el motivo por el que los equipos de operaciones de sistemas no dejan servidores, enlaces o bases de datos al 90 %. Los productos de planificación de centros de atención usan Erlang C y sus variantes. Los marcos de trabajo como Kanban se apoyan en Little: tiempo de entrega = trabajo en proceso / tasa de entrega. Para simulación de eventos discretos (el curso de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html)) hay bibliotecas como SimPy en Python, y los análisis más grandes se hacen con sus equivalentes comerciales.

## La idea clave

**Cerca del 100 % de utilización la espera crece sin control: siempre hace falta holgura.** Las llegadas de Poisson y los servicios exponenciales dan un proceso de nacimiento y muerte cuya distribución estacionaria es $\pi_n = (1 - \rho)\rho^n$ y existe solo si $\rho < 1$. La **ley de Little**, $L = \lambda W$, vale para cualquier cola. En M/M/1, $W_q = \rho / (\mu(1 - \rho))$: con $\mu = 5$, la espera es de 48 minutos con $\lambda = 4$, 108 con 4,5 y 588 con 4,9. Con varias cuadrillas, la fórmula C de Erlang da la probabilidad de esperar y la espera media; agrupar servidores en una fila baja la espera (de 48 a 21,3 minutos con el mismo $\rho$). Hora por hora, la meta de 10 minutos pide 1, 2, 2, 3, 3, 3, 2, 2, 3, 3, 2 y 1 cuadrillas: 27 cuadrilla-horas, 675 USD. Fuera de la familia exponencial, se simula.

## Pruébate

### Pruébate

- **Si llegan 3 camiones por hora y una cuadrilla carga 5 por hora, ¿cuánto espera en promedio un camión en la fila?**
  Respuesta: $\rho = 0{,}6$; $W_q = \rho / (\mu - \lambda) = 0{,}6 / 2 = 0{,}3$ horas, es decir, 18 minutos.
- **Un muelle tiene en promedio 4 camiones en el sistema y llegan 8 por hora. ¿Cuánto tiempo pasa cada uno?**
  Respuesta: Por Little, $W = L / \lambda = 4 / 8 = 0{,}5$ horas, 30 minutos.
- **A las 10:00 llegan 9 camiones por hora. ¿Cuántas cuadrillas hacen falta para esperar 10 minutos o menos y qué pasa con dos?**
  Respuesta: Tres: la espera es de 3,5 minutos. Con dos, $\rho = 0{,}9$ y la espera es de 51,2 minutos.
- **¿Por qué una fila con dos cuadrillas espera menos que dos filas con una cuadrilla cada una, con la misma utilización?**
  Respuesta: Porque en la fila única ninguna cuadrilla queda libre mientras hay camiones esperando. Con $\lambda = 8$ y $\mu = 5$, la espera es de 21,3 minutos; con dos filas de $\lambda = 4$, de 48.
- **Un equipo de software tiene en promedio 12 tareas en proceso (WIP, *work in progress*) y termina 3 por semana. ¿Cuánto tarda cada una?**
  Respuesta: Por Little, $W = L/\lambda = 12/3 = 4$ semanas.
- **¿Por qué calcular cada hora del muelle como si estuviera en régimen estable es solo una aproximación?**
  Respuesta: Porque la fila que queda al final de una hora pasa a la siguiente: la espera de las 10:00 arrastra la cola de las 9:00, y el cálculo por hora la ignora. Una simulación sí la ve.
- **¿Qué dice la propiedad de falta de memoria de la exponencial, y por qué hace que el estado de la cola sea solo «cuántos camiones hay»?**
  Respuesta: Que si un servicio lleva ya un rato en curso, lo que le falta tiene la misma distribución que al empezar. Por eso no hace falta saber cuánto lleva cada camión cargando para predecir la cola, solo cuántos hay.
- **¿Por qué el plan de 27 cuadrilla-horas no garantiza que ningún camión espere más de 10 minutos?**
  Respuesta: Porque la meta es sobre la espera media: la distribución de la espera tiene cola larga. Con $\lambda = 8$ y tres cuadrillas, el 8,5 % de los camiones espera más de 10 minutos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la fórmula de Kingman y cómo aproxima la espera de una cola G/G/1 con la variabilidad de las llegadas y de los servicios?
   Pista: busca «Kingman formula G/G/1 approximation waiting time variability».
2. ¿Qué es la fórmula de Erlang A y cómo cambia el dimensionamiento cuando los clientes abandonan la cola?
   Pista: busca «Erlang A model abandonment call center staffing».
3. ¿Cómo se simulan llegadas con una tasa que cambia durante el día, y qué es el adelgazamiento de un proceso de Poisson?
   Pista: busca «non-homogeneous Poisson process thinning Lewis Shedler».
4. ¿Qué cambia en una cola con prioridades, y por qué la espera de la clase de baja prioridad puede dispararse?
   Pista: busca «priority queue M/M/1 preemptive non-preemptive waiting time».
5. ¿Qué son las redes cerradas de Gordon y Newell, con un número fijo de clientes que circulan, y cómo se calculan con el análisis de valores medios?
   Pista: busca «Gordon Newell closed queueing network mean value analysis».
6. ¿Qué es una cola de procesador compartido (M/G/1 con *processor sharing*) y por qué su tiempo medio de respuesta casi no depende de la forma del servicio?
   Pista: busca «M/G/1 processor sharing queue insensitivity».

## Para saber más

### Para saber más

- [Wikipedia, «Queueing theory»](https://en.wikipedia.org/wiki/Queueing_theory) · panorama del área, sus modelos y su historia, en inglés
- [Wikipedia, «Little's law»](https://en.wikipedia.org/wiki/Little%27s_law) · el enunciado, las condiciones y los usos, en inglés
- [Wikipedia, «M/M/c queue»](https://en.wikipedia.org/wiki/M/M/c_queue) · las fórmulas de varias cuadrillas y la fórmula C de Erlang, en inglés
- [Wikipedia, «Kendall's notation»](https://en.wikipedia.org/wiki/Kendall%27s_notation) · la notación A/S/c/K/N/D completa, en inglés
- [Wikipedia, «Jackson network»](https://en.wikipedia.org/wiki/Jackson_network) · las redes de colas con forma de producto, en inglés
