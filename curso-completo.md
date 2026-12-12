# Investigación de operaciones

> Cómo se convierten las decisiones de una empresa en modelos que se resuelven: programación lineal y el símplex, dualidad, programación entera, redes, programación dinámica, colas, inventarios, decisiones bajo incertidumbre, metaheurísticas y solucionadores.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/investigacion-de-operaciones/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Programación lineal

Escribir una decisión como un modelo lineal y resolverla con el método que inauguró la disciplina.

### 01. Modelar decisiones: variables, objetivo y restricciones

Cómo se pasa de un problema de negocio a un modelo matemático, y la distribuidora que acompaña todo el curso.

- Qué es la investigación de operaciones: de la logística de la Segunda Guerra Mundial a las aerolíneas y las cadenas de suministro
- Las tres piezas de un modelo: variables de decisión, función objetivo y restricciones
- La distribuidora: almacenes, camiones, tiendas y un muelle de carga
- Modelos clásicos: mezcla de productos, dieta, planificación de producción y asignación de personal
- Supuestos de la linealidad: proporcionalidad, aditividad, divisibilidad y certeza
- Modelos deterministas y estocásticos, exactos y heurísticos: un mapa del curso
- Los errores típicos al modelar: unidades, restricciones que sobran y objetivos que no miden lo que importa

**Laboratorios**

- Arma el modelo de producción de la distribuidora: elige variables, escribe restricciones y mira si el plan que propones es factible
- Cambia la función objetivo (ganancia, costo, tiempo) y mira cómo cambia la decisión recomendada

**La idea clave:** Antes de resolver hay que modelar: variables, objetivo y restricciones escritos con unidades claras.

### 02. Programación lineal: la geometría de la región factible

Por qué el óptimo de un problema lineal está siempre en un vértice del poliedro.

- Forma general, forma canónica y forma estándar; variables de holgura y de exceso
- La región factible como poliedro convexo
- Solución gráfica en dos variables: curvas de nivel del objetivo
- Teorema fundamental: si hay óptimo, hay un vértice óptimo (con demostración)
- Soluciones básicas factibles y vértices: la misma cosa vista desde el álgebra
- Casos especiales: infactible, no acotado, óptimos múltiples y degenerado

**Laboratorios**

- Arrastra las restricciones de un problema de dos variables y mira cómo cambia el polígono factible y el vértice óptimo
- Gira la recta del objetivo y mira en qué momento el óptimo salta a otro vértice o se vuelve un segmento entero
- Un poliedro en 3D: recorre sus vértices y compara cada uno con su solución básica en la tabla

**La idea clave:** En programación lineal basta mirar los vértices: el óptimo, si existe, está en uno de ellos.

### 03. El método símplex

El algoritmo de Dantzig (1947): saltar de vértice en vértice mejorando el objetivo en cada paso.

- La idea: caminar por las aristas del poliedro hacia arriba
- La tabla símplex: variables básicas, costos reducidos y la prueba de optimalidad
- El pivoteo: quién entra, quién sale y la prueba del cociente mínimo
- Encontrar un primer vértice: el método de dos fases y el de la M grande
- Degeneración, ciclos y la regla de Bland
- Cuánto tarda: el cubo de Klee-Minty y por qué en la práctica es rápido
- Más allá del símplex: el elipsoide de Khachiyan y los puntos interiores de Karmarkar

**Laboratorios**

- El símplex paso a paso: la tabla y el poliedro lado a lado, con el vértice actual resaltado en cada pivote
- Elige tú la variable que entra y compara cuántos pivotes necesitas frente a la regla de Dantzig y la de Bland
- El cubo de Klee-Minty en 3D: el símplex visita los ocho vértices

**Prácticas**

- Resuelve el modelo de producción de la distribuidora con `scipy.optimize.linprog` (método HiGHS) en Python y compara con tu tabla final. Qué observar: los valores de las variables, el objetivo y las holguras de cada restricción coinciden con los de tu último pivote.

**La idea clave:** Pivotear: cambiar una variable de la base por otra para pasar a un vértice vecino mejor.

### 04. Dualidad y análisis de sensibilidad

Cada problema lineal tiene un gemelo que pone precio a los recursos, y ese precio dice qué pasa si cambian los datos.

- El problema dual: cómo se construye y qué significa económicamente
- Dualidad débil y dualidad fuerte (con demostración)
- Holgura complementaria: leer la solución del dual en la del primal
- Precios sombra: cuánto vale una hora más de muelle o un camión más
- Rangos de optimalidad y de factibilidad: hasta dónde puede cambiar un dato sin cambiar la base
- El símplex dual y agregar una restricción después de resolver
- El lema de Farkas y la conexión con los juegos de suma cero

**Laboratorios**

- Mueve la capacidad de un almacén y mira el precio sombra: constante dentro del rango, salto al salir de él
- Primal y dual lado a lado: sigue cómo se acercan sus objetivos en cada pivote hasta encontrarse

**La idea clave:** Todo problema lineal tiene un dual, y sus variables son el precio de cada recurso escaso.

## Parte 2 · Enteros y redes

Cuando las decisiones son de sí o no, o cuando el problema es un mapa de rutas, aparecen estructuras y algoritmos propios.

### 05. Programación entera: modelar con variables binarias

Abrir o no un almacén, comprar o no un camión: decisiones indivisibles y los trucos para modelarlas.

- Por qué redondear la solución lineal no funciona
- Variables binarias: decisiones de sí o no
- Costos fijos, restricciones lógicas (o, si entonces) y la técnica de la M grande
- Modelos clásicos: mochila, localización de instalaciones, cobertura de conjuntos y turnos
- La relajación lineal y por qué una formulación es mejor que otra
- Por qué es difícil: NP-completitud (la teoría está en Teoría de la computación)

**Laboratorios**

- Redondea la solución lineal de un problema entero y mira cómo queda infactible o lejos del óptimo, sobre la cuadrícula de puntos enteros
- Decide qué almacenes abrir: activa y desactiva costos fijos y mira cómo cambia la red de distribución

**Prácticas**

- Modela la apertura de almacenes con PuLP y el solucionador gratuito HiGHS en Python. Qué observar: el tiempo de solución y el número de nodos que reporta HiGHS crecen cuando agregas almacenes candidatos.

**La idea clave:** Una variable binaria convierte una decisión lógica en una restricción lineal.

### 06. Ramificación y acotamiento y planos de corte

Cómo se resuelve de verdad un problema entero: dividir, acotar y podar.

- Ramificar: dividir el problema en dos con una variable fraccionaria
- Acotar con la relajación lineal y podar por cota, por infactibilidad y por integralidad
- Estrategias de búsqueda: primero en profundidad, mejor cota y la brecha de optimalidad
- Planos de corte de Gomory: recortar el poliedro sin perder puntos enteros
- Ramificación y corte: lo que hacen los solucionadores modernos
- Heurísticas primales y por qué un buen primer plan acelera todo

**Laboratorios**

- El árbol de ramificación y acotamiento que crece nodo a nodo, con la cota y la mejor solución entera en cada momento
- Agrega un corte de Gomory y mira cómo el polígono se recorta hasta que el vértice óptimo es entero

**La idea clave:** Dividir, acotar y podar: explorar un espacio enorme sin visitarlo entero.

### 07. Problemas en redes: transporte, transbordo y asignación

Llevar mercancía de los almacenes a las tiendas al menor costo, y asignar choferes a rutas.

- El problema de transporte: oferta, demanda y costos por ruta
- Soluciones iniciales: esquina noroeste, costo mínimo y Vogel
- El método de transporte como símplex especializado
- Transbordo: pasar por centros intermedios
- El problema de asignación y el método húngaro (Kuhn, 1955)
- Unimodularidad total: por qué estos problemas dan soluciones enteras gratis

**Laboratorios**

- Mueve ofertas, demandas y costos en la red almacenes-tiendas y mira las rutas usadas y el costo total
- El método húngaro paso a paso sobre la matriz de choferes y rutas, con las líneas que cubren los ceros

**La idea clave:** Si la matriz es totalmente unimodular, la relajación lineal ya da la solución entera.

### 08. Flujo máximo, ruta más corta y costo mínimo

Los problemas de redes como modelos lineales: cuánto cabe por la red, cuál es el camino más barato y cómo combinar los dos.

- La red como modelo: nodos, arcos, capacidades y conservación del flujo
- Ruta más corta como programa lineal; Dijkstra y Bellman-Ford están en Algoritmos
- Flujo máximo y el teorema de flujo máximo y corte mínimo (con demostración)
- Ford-Fulkerson y caminos de aumento; las variantes eficientes están en Algoritmos avanzados
- Flujo de costo mínimo: el modelo que contiene a todos los demás
- Árbol de expansión mínima y el problema del agente viajero como puente a la parte 4

**Laboratorios**

- Flujo máximo en la red de carreteras de la distribuidora: mira los caminos de aumento y el corte mínimo que aparece al final
- Cierra una carretera o cambia una capacidad y mira cómo se reorganiza el flujo de costo mínimo

**La idea clave:** Flujo máximo es igual a corte mínimo: el cuello de botella de una red es lo que limita todo lo que pasa por ella.

## Parte 3 · Tiempo e incertidumbre

Decisiones que se encadenan en el tiempo y datos que no se conocen de antemano: etapas, colas, inventarios y riesgo.

### 09. Programación dinámica: decidir por etapas

El principio de optimalidad de Bellman aplicado a decisiones que se toman una tras otra.

- Etapas, estados, decisiones y la función de valor
- El principio de optimalidad de Bellman (1957)
- Recursión hacia atrás y hacia adelante
- Casos: mochila, reemplazo de equipo y planificación de producción por meses
- Programación dinámica estocástica; los procesos de decisión de Markov a fondo están en Aprendizaje por refuerzo
- La maldición de la dimensionalidad

**Laboratorios**

- Reemplazo de un camión: la tabla de valores se llena etapa por etapa y aparece la política óptima
- Plan de producción por meses: cambia la demanda de un mes y mira cómo se recalcula todo hacia atrás

**La idea clave:** Una política óptima está hecha de subpolíticas óptimas: se resuelve desde el final hacia el principio.

### 10. Teoría de colas: esperas, servidores y turnos

Cuánto esperan los camiones en el muelle y cuántas personas hacen falta para que la cola no crezca sin fin.

- Llegadas de Poisson y tiempos exponenciales
- La notación de Kendall y los procesos de nacimiento y muerte
- La ley de Little: L = λW (con demostración intuitiva)
- M/M/1 y M/M/c: utilización, espera media y probabilidad de esperar
- Erlang C y el dimensionamiento de turnos
- Redes de colas y cuándo hace falta simular (la simulación está en Simulación)

**Laboratorios**

- El muelle de carga animado: mueve la tasa de llegada y el número de servidores y mira crecer o vaciarse la cola
- Acerca la utilización a 1 y mira cómo la espera media se dispara
- Dimensiona los turnos del día: elige servidores por hora para cumplir una espera máxima con el menor costo

**La idea clave:** Cerca del 100 % de utilización la espera crece sin control: siempre hace falta holgura.

### 11. Modelos de inventario

Cuánto pedir y cuándo pedir, con demanda conocida y con demanda incierta.

- Costos de pedir, de mantener y de quedarse sin existencias
- El lote económico de Harris (1913) y su fórmula de raíz cuadrada
- Punto de reorden y tiempo de entrega
- Demanda incierta: inventario de seguridad y nivel de servicio
- El problema del vendedor de periódicos y la razón crítica
- Políticas de revisión continua y periódica, (s, S) y el efecto látigo

**Laboratorios**

- El nivel de inventario de una tienda en el tiempo: mueve el lote y el punto de reorden y mira costos y faltantes
- El vendedor de periódicos: mueve costo y precio y mira cómo cambia la cantidad óptima sobre la distribución de la demanda

**La idea clave:** El lote óptimo equilibra dos costos que se mueven en sentido contrario: pedir seguido y guardar mucho.

### 12. Decisiones bajo incertidumbre y teoría de juegos

Elegir cuando el resultado depende del azar o de lo que haga otro.

- Criterios sin probabilidades: maximin, minimax de arrepentimiento y Hurwicz
- Árboles de decisión y valor esperado
- El valor de la información perfecta y de la muestra
- Utilidad y aversión al riesgo
- Programación estocástica de dos etapas
- Juegos de suma cero: el teorema minimax de von Neumann resuelto con programación lineal
- Juegos no cooperativos y el equilibrio de Nash

**Laboratorios**

- Un árbol de decisión para abrir una ruta nueva: cambia las probabilidades y mira qué rama gana
- Cuánto pagarías por un estudio de mercado: el valor de la información en vivo
- Un juego de suma cero de 2×2: mueve los pagos y mira la estrategia mixta óptima de cada jugador

**La idea clave:** Decidir con incertidumbre es comparar distribuciones de resultados, no un solo número.

## Parte 4 · Problemas grandes y solucionadores

Cuando el óptimo exacto no llega a tiempo, se busca una buena solución; y en la práctica, se modela y se deja trabajar a un solucionador.

### 13. Heurísticas y metaheurísticas

Rutas de reparto con cientos de tiendas: búsqueda local, recocido simulado, búsqueda tabú y algoritmos genéticos.

- El agente viajero y el ruteo de vehículos (VRP): por qué no se resuelven por fuerza bruta
- Heurísticas constructivas: vecino más cercano, inserción y ahorros de Clarke y Wright
- Búsqueda local: vecindarios, 2-opt y óptimos locales
- Recocido simulado: aceptar empeorar a veces
- Búsqueda tabú y búsqueda en vecindarios variables
- Algoritmos genéticos y colonias de hormigas
- Las garantías de aproximación están en Algoritmos avanzados

**Laboratorios**

- Rutas de reparto en un mapa: construye una ruta con vecino más cercano y mejórala con 2-opt, cruce por cruce
- Recocido simulado: mueve la temperatura inicial y el enfriamiento y mira cómo escapa o se atasca en óptimos locales
- Un algoritmo genético para el VRP: la mejor ruta de cada generación y la curva de costo

**La idea clave:** Una buena solución a tiempo vale más que la óptima demasiado tarde.

### 14. Solucionadores en la práctica y el plan completo de la distribuidora

Lenguajes de modelado, solucionadores libres y comerciales, programación con restricciones y el proyecto final.

- Lenguajes de modelado: PuLP, Pyomo, JuMP y OR-Tools
- Solucionadores: HiGHS, CBC y SCIP libres; Gurobi y CPLEX como ejemplos comerciales
- Leer el registro del solucionador: cotas, brecha, nodos y tiempo
- Programación con restricciones y CP-SAT para turnos y horarios
- Modelos que no escalan: reformular, descomponer y la generación de columnas
- Comunicar la solución: escenarios, sensibilidad y lo que el modelo no sabe
- Proyecto: el plan de la distribuidora, con almacenes, rutas, turnos e inventario

**Laboratorios**

- Un editor de modelos en la página: escribe el modelo en formato LP, resuélvelo con HiGHS compilado a WebAssembly y mira la solución
- Cambia el límite de tiempo y la brecha permitida y mira la calidad de la solución que devuelve el solucionador

**Prácticas**

- Instala OR-Tools en Python y arma con CP-SAT los turnos de una semana del muelle de carga. Qué observar: cuántas soluciones factibles encuentra antes de probar la óptima y cuánto cambia el tiempo al agregar una restricción de descanso.
- Exporta el modelo de la distribuidora a formato MPS con PuLP y resuélvelo con HiGHS desde la terminal. Qué observar: las líneas del registro donde la cota y la mejor solución se acercan hasta cerrar la brecha.

**La idea clave:** Modela con cuidado y deja el algoritmo al solucionador: el trabajo humano está en el modelo y en leer la respuesta.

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

---

# Ramificación y acotamiento y planos de corte

*Para elegir 5 camiones grandes y ningún pequeño bastaron siete problemas lineales, no los 25 planes enteros que caben en el presupuesto. Ese es el truco de ramificar y acotar: partir el problema en dos con una variable fraccionaria, resolver cada mitad como un problema lineal, y descartar ramas enteras cuando su cota ya no puede mejorar el mejor plan conocido. Este capítulo dibuja el árbol nodo a nodo, compara las estrategias para recorrerlo, deduce un corte de Gomory que deja la región factible exactamente en los enteros, y muestra qué hace un solucionador moderno que mezcla las dos ideas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Ramificar: dividir el problema en dos con una variable fraccionaria

El capítulo anterior terminó con una pregunta pendiente: si un problema entero con $n$ decisiones de sí o no tiene $2^n$ combinaciones, ¿cómo lo resuelve un solucionador sin revisarlas todas? La respuesta tiene dos ideas que se usan juntas. La primera es **ramificar** (*branching*): dividir el problema en subproblemas más chicos. La segunda, acotar, viene en la sección siguiente.

> **Imagínalo así.** Un jefe de bodega busca en qué parte de un almacén de cuatro pisos está una caja. No abre todas las puertas en orden. Pregunta: «¿está en los pisos de arriba o en los de abajo?». Con la respuesta tacha la mitad del edificio y vuelve a preguntar dentro de lo que queda. Y si alguien le asegura que en los pisos de arriba no puede estar la caja (porque ahí solo hay mercadería de otra familia), no sube. Ramificar es hacer esa pregunta; acotar es el aviso que ahorra subir.

Se parte del problema de la compra de camiones del [capítulo 5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html): $\max\ 8G + 5P$ con $9G + 5P \le 45$, $G + P \le 6$, $G$ y $P$ enteros. Su **relajación lineal** (*linear relaxation*), el mismo problema sin la exigencia de enteros, tiene como óptimo $(G, P) = (3{,}75;\ 2{,}25)$ con 41,25. Es el **nodo raíz** (*root node*) de un árbol. Como $G = 3{,}75$ no es entero, se elige esa variable y se mira lo que dice un entero sobre ella: $G$ puede ser $3$ o menos, o $4$ o más, y no puede estar entre medio. Se crean dos subproblemas, cada uno con una restricción nueva:

- el **hijo izquierdo**, con $G \le 3$;
- el **hijo derecho**, con $G \ge 4$.

Cada hijo es de nuevo un problema entero con la misma forma que el original, y se resuelve igual: con su relajación lineal.

**Teorema 6.1** (ramificar no pierde ningún entero). Sea $v$ el valor no entero de una variable entera $x_j$ en la solución de la relajación de un problema. Los dos subproblemas, con $x_j \le \lfloor v \rfloor$ y con $x_j \ge \lceil v \rceil$, contienen juntos todas las soluciones enteras factibles del problema original, y ninguno contiene la solución fraccionaria actual.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#c6-ramificar).** Como $v$ no es entero, $\lceil v \rceil = \lfloor v \rfloor + 1$. Una solución entera factible tiene $x_j$ entero: o es a lo sumo $\lfloor v \rfloor$ o es al menos $\lfloor v \rfloor + 1 = \lceil v \rceil$, porque no hay enteros entre los dos. Está, entonces, en uno de los dos subproblemas. Y la solución fraccionaria actual tiene $x_j = v$, con $\lfloor v \rfloor < v < \lceil v \rceil$: no cumple ninguna de las dos desigualdades nuevas. $\blacksquare$

∎

La segunda mitad del teorema es la que hace avanzar el método: cada ramificación **elimina** el punto fraccionario que la causó, de modo que la relajación de los hijos da otro vértice. En el árbol de la compra de camiones, la región de los enteros se parte así: la rama $G \le 3$ queda con el vértice $(3, 3)$ y la rama $G \ge 4$, con $(4;\ 1{,}8)$. La franja $3 < G < 4$ desaparece, y con ella el punto $(3{,}75;\ 2{,}25)$; pero nadie perdió un solo punto entero, porque en esa franja no había ninguno.

*Diagrama: **Ramificar parte la región.** La región factible de la compra de camiones con las ramas dibujadas como rectas. La franja $3 < G < 4$ (en rosa) se descarta porque no contiene enteros; dentro de $G \ge 4$, la rama $P \le 1$ conserva el óptimo $(5, 0)$ y la rama $P \ge 2$ queda vacía por el presupuesto. A la derecha, qué hace cada ramificación.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-3))

¿Qué variable se elige cuando hay varias fraccionarias? Con una regla simple, la primera. Los solucionadores usan reglas más finas: la **más fraccionaria** (la más cercana a $0{,}5$), los **pseudocostos** (*pseudocosts*: cuánto empeoró la cota las veces que se ramificó esa variable) o la **ramificación fuerte** (*strong branching*: probar la ramificación en varias candidatas y quedarse con la que más baje la cota). Elegir bien la variable puede cambiar el tamaño del árbol por un factor de cien.

## Acotar con la relajación lineal y podar por cota, por infactibilidad y por integralidad

Resolver la relajación de cada nodo hace dos cosas. Da una **cota** (*bound*): en un problema de maximizar, ninguna solución entera del subárbol puede valer más que la relajación de su nodo. Y puede dar, con suerte, una solución entera, que es un plan de verdad. La mejor solución entera encontrada hasta el momento se llama **incumbente** (*incumbent*) y es una cota en sentido contrario: el óptimo vale al menos eso. Si la cota de un subárbol no supera a la incumbente, el subárbol entero se puede **podar** (*prune*) sin visitarlo.

Hay tres razones para podar un nodo:

1. **Por infactibilidad** (*by infeasibility*): la relajación no tiene solución. Si ni siquiera con enteros relajados hay un plan, con enteros tampoco.
2. **Por cota** (*by bound*): el valor de la relajación no supera a la incumbente. Ningún entero del subárbol puede ganarle.
3. **Por integralidad** (*by integrality*): la relajación ya es entera. Es la mejor solución de ese subárbol; si supera a la incumbente, pasa a serlo, y el nodo termina.

**Teorema 6.2** (podar por cota es seguro). Sea $\bar z$ el valor de la incumbente (un plan entero factible) y sea $z_N$ el valor óptimo de la relajación de un nodo $N$, de un problema de maximización. Si $z_N \le \bar z$, ningún plan entero del subárbol de $N$ vale más que $\bar z$, y se puede descartar sin perder el óptimo.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#c6-poda).** Todo plan entero del subárbol de $N$ es factible para la relajación de $N$ (sección 5 del capítulo 5), así que vale a lo sumo $z_N$. Como $z_N \le \bar z$, vale a lo sumo $\bar z$, que ya se tiene. Descartar el subárbol deja intacto el máximo entre los planes conocidos y los que quedan por explorar. $\blacksquare$

∎

Todo junto es el algoritmo, que se repite en cada nodo:

*Diagrama: **Ramificar y acotar.** Se resuelve la relajación de la raíz. Mientras haya nodos abiertos, se elige uno, se resuelve su relajación y se decide: infactible, se poda; si no supera a la incumbente, se poda por cota; si es entera, es la nueva incumbente; si no, se ramifica en una variable fraccionaria y los dos hijos se agregan a la lista. Cuando la lista queda vacía, la incumbente es el óptimo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-1))

Aplicado a la compra de camiones, con la regla de visitar primero la rama $\le$ y seguir en profundidad, el método recorre siete nodos:

| Nodo | Subproblema | Relajación | $z$ | Qué pasa |
|---|---|---|---|---|
| 1 | raíz | $(3{,}75;\ 2{,}25)$ | 41,25 | fraccionaria: ramifica en $G$ |
| 2 | $G \le 3$ | $(3, 3)$ | 39 | entera: **incumbente 39** |
| 3 | $G \ge 4$ | $(4;\ 1{,}8)$ | 41 | fraccionaria: ramifica en $P$ |
| 4 | $G \ge 4,\ P \le 1$ | $(4{,}44;\ 1)$ | 40,56 | fraccionaria: ramifica en $G$ |
| 5 | $\ldots,\ G \le 4$ | $(4, 1)$ | 37 | **poda por cota** (37 ≤ 39) |
| 6 | $\ldots,\ G \ge 5$ | $(5, 0)$ | 40 | entera: **incumbente 40** |
| 7 | $G \ge 4,\ P \ge 2$ | — | — | **poda por infactibilidad** (cuesta 46 mil) |

Al terminar la lista de nodos abiertos, la incumbente es el óptimo: 5 camiones grandes y ningún pequeño, con 40 palés por viaje. El método resolvió siete problemas lineales; la enumeración habría mirado los 25 planes enteros factibles. En un problema con 5 binarias el ahorro es poco; con 50, el árbol suele tener miles de nodos y no $2^{50}$.

*Diagrama: **El árbol de siete nodos.** Cada nodo muestra su orden de visita, la relajación y su valor $z$. En azul, los que se ramifican; en verde, los de solución entera; en blanco, el podado por cota; en rosa, el infactible. Los rótulos de las aristas son las restricciones nuevas. La incumbente pasa de 39 (nodo 2) a 40 (nodo 6), y el nodo 5 se poda porque 37 no supera a 39.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-2))

> **Laboratorio interactivo: El árbol de ramificación y acotamiento que crece nodo a nodo**
>
> Pulsa «Siguiente nodo» siete veces con los valores por omisión y mira cómo la cota superior baja de 41,25 a 40 y la mejor entera sube de 39 a 40 hasta que se encuentran. Luego cambia la estrategia y reinicia: con 26 mil y 6 plazas, «rama ≥ primero» visita 13 nodos y «mejor cota», 5.
>
> El problema es el de la compra de camiones: max 8 G + 5 P con 9 G + 5 P ≤ presupuesto y G + P ≤ plazas. Cada nodo resuelve la relajación lineal con las cotas de sus ramas; el número del nodo es su orden de visita. Con los valores por omisión, cualquier estrategia visita 7 nodos; prueba 26 mil y 6 plazas con «rama ≥ primero» y con «mejor cota»: 13 contra 5.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-lab-1

## Estrategias de búsqueda: primero en profundidad, mejor cota y la brecha de optimalidad

Una vez que hay una lista de nodos abiertos, ¿cuál se visita primero? Es la **estrategia de búsqueda** (*node selection*), y hay dos clásicas.

**Primero en profundidad** (*depth-first*): se sigue por uno de los hijos recién creados hasta llegar a una hoja y luego se vuelve hacia atrás. Es el orden de la tabla anterior. Gasta poca memoria (solo guarda el camino y los hermanos pendientes) y encuentra planes enteros pronto, porque baja hasta una hoja; pero puede perderse un buen rato en una rama mala. Y el orden de los hijos importa: con la rama $\ge$ primero, la compra de camiones llega a la incumbente 40 en el nodo 5 en vez del 6, pero el nodo $G \le 3$ queda para el final, y es el que se poda.

**Mejor cota primero** (*best-bound* o *best-first*): se toma el nodo abierto cuya cota es la mejor, el más prometedor. Tiene una virtud teórica: solo expande nodos cuya cota es mejor que el óptimo (y los empates), y ningún otro orden con las mismas reglas de ramificación y poda expande menos. Su costo es la memoria: guarda todos los nodos abiertos, y puede tardar en encontrar el primer plan entero porque trabaja en lo más alto del árbol.

*Diagrama: **Tres estrategias, el mismo problema.** El árbol de la compra de camiones con el orden de visita de cada nodo según la estrategia. Con los datos de siempre las tres visitan 7 nodos; con 26 mil USD de presupuesto y 6 plazas, «rama $\ge$ primero» visita 13 y las otras dos, 5. El óptimo, 25 palés por viaje, es el mismo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-4))

En el problema de 45 mil, las tres estrategias visitan siete nodos; el problema es demasiado pequeño para que la diferencia importe. Con 26 mil de presupuesto, el óptimo es 5 camiones pequeños (25 palés por viaje), y la profundidad con la rama $\le$ primero visita 5 nodos, la de rama $\ge$ primero 13 y la de mejor cota 5. En un modelo grande, las diferencias son de órdenes de magnitud. Los solucionadores combinan las dos: **se sumergen** (*dive*) en profundidad hasta una hoja para obtener pronto una incumbente, y vuelven al mejor nodo abierto para subir la cota.

**La brecha.** Con una incumbente $\bar z$ y la mejor cota que sigue abierta $\bar b$ (el mayor valor de relajación entre los nodos abiertos, que es una cota para el óptimo), la **brecha de optimalidad** (*optimality gap*) es

$$
\text{brecha} = \frac{\bar b - \bar z}{|\bar z|}.
$$

Dice cuán lejos puede estar la incumbente del óptimo: si la brecha es 2 %, el plan en mano no es más que 2 % peor que el mejor posible, aunque no se sepa cuál es. En la compra de camiones, con la profundidad primero, después del nodo 2 la incumbente es 39 y la cota, 41,25: brecha del 5,8 %. Tras el nodo 6 la incumbente es 40 y queda abierto el nodo $P \ge 2$ con cota 41: brecha de 2,5 %. Al visitar el nodo 7 no queda ningún nodo abierto, la cota baja a 40 y la brecha es cero. Con la mejor cota primero, la cota cae más rápido: después del paso 5 ya es 40,56 (brecha de 4,0 %) mientras la profundidad sigue en 41.

La brecha es lo que un solucionador muestra mientras trabaja, y permite **detenerlo** a tiempo. Un problema grande puede tardar horas en cerrar la última fracción, y a la gerencia le sirve un plan garantizado a menos del 1 % del óptimo en diez minutos. HiGHS se detiene por omisión cuando la brecha baja de 0,01 % (lo dice en su informe: `Gap 0% (tolerance: 0.01%)`), y se le puede pedir otro límite de brecha o de tiempo. Es la base del laboratorio del [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html).

### Práctica (en la terminal): Escribe el método a mano en Python y compáralo con HiGHS

Vas a guardar un programa corto que ejecuta ramificar y acotar sobre la compra de camiones, con las tres estrategias, y lo compara con la respuesta del solucionador. Necesita SciPy y NumPy en el entorno virtual de la carpeta `operaciones`. No toca archivos.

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

Guarda el programa como `camiones.py`. Cada nodo resuelve su relajación con `linprog` y las cotas de sus ramas; `milp` es la versión entera de SciPy, que por dentro usa HiGHS.

```
"""Ramificación y acotamiento a mano para la compra de camiones, y la respuesta de HiGHS.

Uso: python camiones.py [profundidad|mayor|mejor] [PRESUPUESTO] [PLAZAS]
  profundidad  profundidad primero, rama "<=" primero (la del capítulo)
  mayor        profundidad primero, rama ">=" primero
  mejor        mejor cota primero
"""
import math
import sys

import numpy as np
from scipy.optimize import Bounds, LinearConstraint, linprog, milp

estrategia = sys.argv[1] if len(sys.argv) > 1 else "profundidad"
presupuesto = float(sys.argv[2]) if len(sys.argv) > 2 else 45
plazas = float(sys.argv[3]) if len(sys.argv) > 3 else 6

c = [-8, -5]                       # linprog minimiza: se cambia el signo de 8 G + 5 P
A = [[9, 5], [1, 1]]
b = [presupuesto, plazas]

incumbente, mejor = -math.inf, None
abiertos = [([(0, None), (0, None)], "raíz", math.inf)]   # (cotas de G y P, nombre, cota del padre)
visitados = 0
while abiertos:
    if estrategia == "mejor":
        abiertos.sort(key=lambda n: -n[2])               # el orden es estable: a igual cota, el más antiguo
        cotas, nombre, _ = abiertos.pop(0)
    else:
        cotas, nombre, _ = abiertos.pop()
    visitados += 1
    r = linprog(c, A_ub=A, b_ub=b, bounds=cotas, method="highs")
    if r.status != 0:
        print(f"nodo {visitados} ({nombre}): infactible -> podar")
        continue
    z, x = -r.fun, r.x
    if z <= incumbente + 1e-9:
        print(f"nodo {visitados} ({nombre}): z = {z:.2f} <= incumbente {incumbente:.0f} -> podar por cota")
        continue
    fraccionarias = [i for i in range(2) if abs(x[i] - round(x[i])) > 1e-6]
    if not fraccionarias:
        incumbente, mejor = z, np.round(x)
        print(f"nodo {visitados} ({nombre}): (G, P) = {tuple(int(v) for v in mejor)}, z = {z:.0f}, entera -> nueva incumbente")
        continue
    i = fraccionarias[0]
    v, var = x[i], "GP"[i]
    print(f"nodo {visitados} ({nombre}): (G, P) = ({x[0]:.2f}, {x[1]:.2f}), z = {z:.2f} -> ramificar en {var} = {v:.2f}")
    abajo, arriba = list(cotas), list(cotas)
    abajo[i] = (cotas[i][0], math.floor(v))
    arriba[i] = (math.ceil(v), cotas[i][1])
    hijos = [(abajo, f"{var} <= {math.floor(v)}", z), (arriba, f"{var} >= {math.ceil(v)}", z)]
    abiertos.extend(reversed(hijos) if estrategia == "profundidad" else hijos)

print(f"{visitados} nodos; óptimo z = {incumbente:.0f} con (G, P) = {tuple(int(v) for v in mejor)}")

# Lo mismo con el solucionador: programación lineal entera mixta de SciPy (HiGHS por dentro)
r = milp(c, constraints=LinearConstraint(A, ub=b), integrality=[1, 1], bounds=Bounds(0, np.inf))
print(f"milp: (G, P) = {tuple(int(round(v)) for v in r.x)}, z = {-r.fun:.0f}, nodos = {r.mip_node_count}, brecha = {r.mip_gap:.0%}")
```

```
# Windows (PowerShell)
python camiones.py
python camiones.py mayor
python camiones.py mejor
python camiones.py profundidad 26 6
python camiones.py mayor 26 6
python camiones.py mejor 26 6

# macOS y Linux
python3 camiones.py
python3 camiones.py mayor
python3 camiones.py mejor
python3 camiones.py profundidad 26 6
python3 camiones.py mayor 26 6
python3 camiones.py mejor 26 6
```

1. Corre sin argumentos y compara las siete líneas con la tabla de arriba.
2. Prueba `mayor` y `mejor` y mira el orden en que aparecen los nodos y cuándo se poda el de $G \le 3$.
3. Repite las tres estrategias con 26 mil de presupuesto y 6 plazas.

**Qué observar:** con los datos por omisión la salida tiene siete nodos, con la incumbente 39 en el nodo 2 y 40 en el nodo 6, la poda por cota del nodo 5 (37 ≤ 39) y la infactibilidad del nodo 7, y termina en «óptimo z = 40 con (G, P) = (5, 0)». `mayor` y `mejor` también visitan siete nodos, en otro orden. Con 26 mil y 6 plazas, `profundidad` y `mejor` visitan 5 nodos y `mayor`, 13, y las tres llegan a z = 25 con (G, P) = (0, 5). La última línea, la de `milp`, da el mismo óptimo con solo 1 nodo y brecha 0 %: el solucionador no hizo el árbol de la tabla porque encontró el 40 con una heurística (sección 6) y probó la cota con otras técnicas (sección 5).

## Planos de corte de Gomory: recortar el poliedro sin perder puntos enteros

Ramificar es una forma de acercarse a los enteros: parte la región. Otra es **cortar** (*cutting*): agregar una desigualdad que deje fuera el vértice fraccionario sin quitar ningún punto entero factible. Esa desigualdad se llama **plano de corte** (*cutting plane*) o simplemente **corte** (*cut*). Ralph Gomory lo propuso en 1958 y fue el primer método general con garantía de terminar en un número finito de pasos.

> **Imagínalo así.** Un carpintero tiene un tablero de forma irregular y sabe que solo le interesan las posiciones marcadas con clavos, que están todas dentro. Pule los bordes que sobran, siguiendo con una regla de punta a punta entre dos clavos vecinos, y el tablero queda más chico, pero sigue incluyendo todos los clavos. Si pule hasta que cada esquina del tablero es un clavo, trabajar sobre las esquinas es trabajar sobre los clavos. El corte es esa regla, y el pulido ideal deja la **envolvente convexa** de los puntos enteros.

**Cómo se deduce un corte.** Se parte de la tabla óptima de la relajación (capítulo 3). En la compra de camiones, con las holguras $s_1 = 45 - 9G - 5P$ y $s_2 = 6 - G - P$, la base óptima es $\{G, P\}$ y las dos filas de la tabla dicen

$$
G + \tfrac14 s_1 - \tfrac54 s_2 = \tfrac{15}{4}, \qquad P - \tfrac14 s_1 + \tfrac94 s_2 = \tfrac94.
$$

Las dos son fraccionarias. Se toma la de $G$. La idea es la **parte fraccionaria** (*fractional part*) $\{a\} = a - \lfloor a \rfloor$: la de $\tfrac14$ es $\tfrac14$; la de $-\tfrac54$ es $\tfrac34$ (porque $-\tfrac54 = -2 + \tfrac34$); y la de $\tfrac{15}{4}$ es $\tfrac34$. El **corte de Gomory** dice que la suma de las holguras ponderadas por las partes fraccionarias de sus coeficientes debe ser al menos la parte fraccionaria del lado derecho:

$$
\tfrac14 s_1 + \tfrac34 s_2 \ge \tfrac34 \quad\Longleftrightarrow\quad s_1 + 3s_2 \ge 3.
$$

Sustituyendo las holguras, $(45 - 9G - 5P) + 3(6 - G - P) \ge 3$, es decir $63 - 12G - 8P \ge 3$, y de ahí:

$$
3G + 2P \le 15.
$$

Este corte deja fuera el vértice $(3{,}75;\ 2{,}25)$, porque $3 \cdot 3{,}75 + 2 \cdot 2{,}25 = 15{,}75 > 15$. Y deja dentro todos los puntos enteros factibles: el $(5, 0)$ da 15, el $(3, 3)$ da 15, y el resto da menos. La región se recorta al cuadrilátero con vértices $(0, 0)$, $(5, 0)$, $(3, 3)$ y $(0, 6)$, que es exactamente la envolvente convexa de los 25 puntos enteros. Con el corte, el vértice óptimo es $(5, 0)$ con 40, y es entero: **un solo corte resolvió el problema**.

*Diagrama: **Un corte de Gomory.** La región factible de la compra de camiones recortada por $3G + 2P \le 15$. La recta pasa por los puntos enteros $(5, 0)$ y $(3, 3)$ y deja fuera el triángulo rosa con la solución fraccionaria $(3{,}75;\ 2{,}25)$. A la derecha, el cálculo del corte desde la fila de $G$ de la tabla óptima.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-5))

**Teorema 6.3** (el corte de Gomory es válido y corta). Sea una fila de la tabla óptima de un problema entero, $x_B + \sum_{j \in N} a_j x_j = b$, con todas las variables enteras no negativas (las holguras incluidas, lo que ocurre cuando los coeficientes y los lados derechos de las restricciones son enteros), $b$ fraccionario y $N$ las variables no básicas. Entonces $\sum_{j \in N} \{a_j\}\, x_j \ge \{b\}$ lo cumple todo punto entero factible, y no lo cumple la solución básica actual.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#c6-gomory).** Se separa cada coeficiente en parte entera y fraccionaria, $a_j = \lfloor a_j \rfloor + \{a_j\}$, y lo mismo con $b$. La fila queda $x_B + \sum_j \lfloor a_j \rfloor x_j - \lfloor b \rfloor = \{b\} - \sum_j \{a_j\}\, x_j$. Para un punto entero, el lado izquierdo es un entero, así que $\{b\} - \sum_j \{a_j\}\, x_j$ es entero. Además es menor o igual que $\{b\} < 1$, porque $\sum_j \{a_j\}\, x_j \ge 0$ (partes fraccionarias y variables no negativas); un entero menor que 1 es a lo sumo 0, y de ahí $\sum_j \{a_j\}\, x_j \ge \{b\}$. La solución básica actual tiene todas las no básicas en 0: la suma vale 0, que es menor que $\{b\} > 0$, y la incumple. $\blacksquare$

∎

Un corte no siempre resuelve el problema, y depende de la fila elegida. Con la fila de $P$ en vez de la de $G$ se obtiene $7G + 4P \le 35$, que también recorta el vértice pero deja un nuevo vértice fraccionario, $(11/3;\ 7/3)$ con 41; hacen falta tres cortes ($7G + 4P \le 35$, $5G + 3P \le 25$ y $3G + 2P \le 15$) para llegar al mismo $(5, 0)$. Con 35 mil de presupuesto bastan 1 corte desde la fila de $P$ y 2 desde la de $G$; con 26 mil, 2 y 3. Gomory demostró que, repitiendo la idea con reglas de elección cuidadosas, el método termina en un número finito de cortes para problemas enteros puros; en la práctica sufre de errores numéricos, porque los coeficientes se llenan de fracciones, y por sí solo es demasiado lento. Pero como **complemento** de ramificar es muy útil, y es lo que hacen los solucionadores.

> **Laboratorio interactivo: Agrega un corte de Gomory y mira cómo el polígono se recorta hasta que el vértice óptimo es entero**
>
> Pulsa «Agregar un corte de Gomory» con los datos por omisión: un solo corte lleva el vértice a $(5, 0)$ con 40. Reinicia, elige la fila de $P$ y compara: tres cortes. Cambia el presupuesto a 26 mil y mira cuántos hacen falta. Con 55 mil, el vértice de la relajación ya es entero.
>
> El corte sale de la fila de la tabla óptima del símplex cuyo valor es fraccionario: se toman las partes fraccionarias de los coeficientes (x − ⌊x⌋) y se exige que la suma ponderada de las holguras sea al menos la parte fraccionaria del lado derecho. Cada corte se escribe con coeficientes enteros, así que las holguras siguientes también son enteras y el método se puede repetir. Con 45 mil y 6 plazas basta un corte desde la fila de G y hacen falta tres desde la de P; con 35 mil son 2 y 1, con 26 mil, 3 y 2, y con 55 mil el vértice de la relajación ya es entero.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-lab-2

## Ramificación y corte: lo que hacen los solucionadores modernos

Ramificar y cortar se complementan. Cortar mejora la cota de cada nodo; ramificar divide. En 1987, Manfred Padberg y Giovanni Rinaldi resolvieron un agente viajero de 532 ciudades combinando las dos ideas, y la técnica se llamó **ramificación y corte** (*branch and cut*). Hoy es el núcleo de los solucionadores de enteros (HiGHS, SCIP, *Solving Constraint Integer Programs*, Gurobi y CPLEX, de IBM). Un solucionador de enteros moderno hace, en orden:

1. **Preprocesar** (*presolve*): quita variables y filas que sobran, aprieta las cotas y ajusta los valores de $M$ del capítulo 5 con lo que descubre. Un modelo bien preprocesado puede ser mucho más chico.
2. **Resolver la raíz con rondas de cortes**: resuelve la relajación, agrega cortes (de Gomory, de cobertura para mochilas, de redondeo MIR, *mixed-integer rounding*, y de flujos), vuelve a resolver, y repite mientras la cota mejore.
3. **Buscar soluciones con heurísticas primales** desde el principio (sección 6), para tener una incumbente cuanto antes.
4. **Ramificar y acotar** con la regla de ramificación y la estrategia de búsqueda de las secciones anteriores, con cortes en los nodos y heurísticas cada cierto número de nodos.

*Diagrama: **Cuatro etapas de un solucionador moderno.** Preprocesar, resolver la raíz con cortes, buscar con heurísticas y ramificar. Debajo, cuatro líneas del registro de HiGHS 1.16 con 35 almacenes candidatos (el modelo del capítulo 5): una heurística da la primera solución, la raíz da la cota 1.649,7 (brecha de 36,4 %), 237 cortes y una sub-búsqueda la suben a 2.030, y la brecha se cierra en el único nodo.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html#06-diagrama-6))

Se ve en el registro de la práctica del capítulo 5. Estas son sus líneas con 35 candidatos (`python almacenes.py 30`):

```
 J       0       0         0   0.00%   -inf            2594               Large        0      0      0         0     0.0s
         0       0         0   0.00%   1649.714286     2594              36.40%        0      0      0        43     0.0s
 L       0       0         0   0.00%   2030            2030               0.00%      237     34      0        92     0.1s
         1       0         1 100.00%   2030            2030               0.00%      237     34      0       243     0.1s
```

La primera línea, marcada con `J` (*feasibility jump*, un salto de factibilidad), es una heurística que encuentra la incumbente 2.594 antes de resolver nada. La segunda es la relajación de la raíz: cota 1.649,7, brecha de 36,4 %. La tercera, marcada con `L` (una sub-búsqueda), llega después de que 237 cortes subieron la cota hasta 2.030, igual a la incumbente: brecha 0 %. Toda la optimalidad quedó demostrada en la raíz, con un nodo. Es una instancia fácil, pero ya muestra el reparto del trabajo: **la mayor parte de lo que se gana viene de la cota de la raíz**, y el árbol solo hace falta cuando la brecha sigue abierta. Con 65 candidatos el mismo solucionador visita unos 29 nodos y con 125, unos 51: la brecha de la raíz ya no se cierra sola.

Dos detalles que ahorran nodos. Si todos los coeficientes del objetivo son enteros y las variables enteras, el valor de cualquier plan entero es un entero, así que la cota de un nodo se puede **redondear hacia abajo**: 41,25 pasa a 41 y 40,56 pasa a 40. HiGHS lo anuncia en su registro (`Objective function is integral with scale 1`). Y los solucionadores guardan **conflictos** (*conflict analysis*): cuando un nodo es infactible, anotan qué combinación de decisiones lo causó, para no repetirla en otras ramas.

## Heurísticas primales y por qué un buen primer plan acelera todo

Una **heurística primal** (*primal heuristic*) es un procedimiento que busca soluciones factibles sin garantía de optimalidad. Sirven por una razón de cota: la poda por cota necesita una incumbente, y cuanto mejor es la incumbente, más ramas caen. En el árbol de siete nodos, la incumbente 39 llegó recién en el nodo 2 y la de 40 en el 6. Si de antemano se tuviera la de 40 y se redondeara la cota hacia abajo, el árbol se encoge: la raíz (41), la rama $G \le 3$ (39 ≤ 40: poda), la rama $G \ge 4$ (41), su hijo $P \le 1$ (40,56 redondeado a 40: poda) y $P \ge 2$ (infactible). Son 5 nodos en vez de 7, y el 40 lo ofrece sin ramificar casi cualquier heurística.

Las más usadas son:

- **Redondeo** (*rounding*): redondear la solución de la relajación con cuidado, de modo que siga siendo factible. En la compra de camiones, bajar $G$ a 3 y subir $P$ a 3 da el $(3, 3)$ del nodo 2.
- **Inmersión** (*diving*): fijar una variable casi entera, resolver de nuevo, y repetir hasta que todas sean enteras, sin volver atrás.
- **Bomba de factibilidad** (*feasibility pump*): alternar entre redondear y proyectar de nuevo al poliedro hasta que coincidan.
- **Búsqueda en vecindarios** con un submodelo (*sub-MIP*, un subproblema entero mixto, *mixed-integer program*, más pequeño; de la que *RINS*, *relaxation induced neighborhood search*, es un ejemplo): fijar las variables en que la incumbente y la relajación coinciden y resolver el resto con el mismo solucionador. En el registro de HiGHS, las letras de la columna `Src` marcan cuál heurística encontró cada solución.

Un buen primer plan puede venir también de fuera. Un jefe de reparto que tiene la solución de la semana pasada puede dársela al solucionador como **solución inicial** (*warm start*, *MIP start*), y las heurísticas del [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) (vecino más cercano, 2-opt, recocido) producen planes buenos sin un solucionador. Con una incumbente a 1 % del óptimo desde el segundo cero, el árbol solo tiene que probar que no hay nada mejor. Y para los problemas donde la mejor respuesta es imposible de calcular, esa solución inicial puede ser la respuesta.

Para seguir con la teoría detrás de estos árboles, por qué los enteros son difíciles está en [P y NP](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html), y la ramificación y poda aplicada al recorrido de la ciudad, en [Problemas difíciles](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html), en el curso de Algoritmos.

> **En la práctica.** **Dónde vive la idea.** Todo solucionador de enteros (HiGHS, SCIP, CBC, *COIN-OR Branch and Cut*, Gurobi, CPLEX) es un ramificar y cortar. Los modelos de PuLP, Pyomo, JuMP u OR-Tools se pasan al solucionador (a veces por un archivo de texto en formato LP, *linear programming*, o MPS, *Mathematical Programming System*) y este hace el resto: preprocesa, corta, busca con heurísticas y ramifica. Lo que el modelador controla es la **formulación** (capítulo 5), el **límite de tiempo** y la **brecha tolerada**, y a veces una solución inicial. El registro muestra los nodos explorados, la mejor cota, la incumbente y la brecha, tal como se vio en este capítulo; leerlo es el tema de la sección 3 del [capítulo 14](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html). Casi todo plan de rutas, de turnos o de ubicación de almacenes que una empresa resuelve «de verdad» pasa por uno.

## La idea clave

Dividir, acotar y podar: explorar un espacio enorme sin visitarlo entero. **Ramificar** parte el problema en dos con una variable fraccionaria ($x \le \lfloor v \rfloor$ o $x \ge \lceil v \rceil$) sin perder ningún entero; **acotar** resuelve la relajación lineal de cada nodo, que da una cota; y se **poda** el nodo si es infactible, si su cota no supera a la **incumbente** o si ya es entero. La compra de camiones se resuelve con 7 nodos: la incumbente sube de 39 a 40 y la cota baja de 41,25 a 40. La estrategia (profundidad o mejor cota) cambia cuántos nodos se visitan, y la **brecha** $(\text{cota} - \text{incumbente})/|\text{incumbente}|$ dice cuándo detenerse. Un **corte de Gomory**, $3G + 2P \le 15$, recorta la región a la envolvente convexa de los enteros y deja el vértice óptimo $(5, 0)$ entero. Los solucionadores modernos mezclan las dos ideas (**ramificación y corte**) con heurísticas que dan un buen primer plan.

## Pruébate

### Pruébate

- **En el nodo raíz de la compra de camiones la solución es $(3{,}75;\ 2{,}25)$. ¿Qué dos restricciones se agregan si se ramifica en $P$ en vez de en $G$?**
  Respuesta: $P \le 2$ y $P \ge 3$, porque $\lfloor 2{,}25 \rfloor = 2$ y $\lceil 2{,}25 \rceil = 3$.
- **El nodo $G \le 4$, $P \le 1$ tiene relajación $(4, 1)$ con 37, y la incumbente es 39. ¿Qué se hace con él y por qué es seguro?**
  Respuesta: Se poda por cota: 37 no supera a 39, y ningún plan entero de ese subárbol puede valer más que su relajación (teorema de la poda).
- **¿Cuántos nodos tendría el árbol si la relajación de la raíz ya fuera entera?**
  Respuesta: Uno solo: es el óptimo y no hay nada que ramificar. Es lo que pasa con 55 mil de presupuesto, donde el óptimo lineal es $(6, 0)$ con 48.
- **Con incumbente 40 y la mejor cota abierta en 41, ¿cuál es la brecha y qué dice?**
  Respuesta: $(41 - 40)/40 = 2{,}5\ \%$: el plan en mano está a lo sumo 2,5 % por debajo del mejor posible.
- **¿Por qué «mejor cota primero» gasta más memoria que «profundidad primero»?**
  Respuesta: Porque debe guardar todos los nodos abiertos de todo el árbol, que pueden ser millones, mientras que la profundidad solo guarda el camino actual y los hermanos pendientes.
- **En un corte de Gomory, ¿por qué hace falta que las holguras sean enteras?**
  Respuesta: La demostración usa que $x_B + \sum \lfloor a_j \rfloor x_j$ es entero; si una holgura puede ser fraccionaria, esa suma no es entera y el razonamiento falla. Con coeficientes y lados derechos enteros, las holguras son enteras.
- **Con la fila de $P$ se obtiene el corte $7G + 4P \le 35$. Comprueba que deja fuera a $(3{,}75;\ 2{,}25)$ pero no a $(5, 0)$.**
  Respuesta: $7 \cdot 3{,}75 + 4 \cdot 2{,}25 = 35{,}25 > 35$, así que queda fuera; $7 \cdot 5 + 4 \cdot 0 = 35 \le 35$, así que $(5, 0)$ se conserva.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La ramificación por confiabilidad (*reliability branching*) usa ramificación fuerte en los primeros nodos y pseudocostos después. ¿Cuándo decide que un pseudocosto ya es confiable, y cuánto tiempo por nodo ahorra con números reales?
   Pista: busca «reliability branching Achterberg Koch Martin».
2. ¿Por qué la bomba de factibilidad (*feasibility pump*) encuentra soluciones enteras donde el redondeo simple falla?
   Pista: busca «feasibility pump Fischetti Glover Lodi».
3. ¿Qué es una desigualdad de cobertura (*cover inequality*) para una mochila y cómo se separa de la solución fraccionaria?
   Pista: busca «knapsack cover inequality separation lifting».
4. ¿Qué es el rango de Chvátal-Gomory de una desigualdad válida y qué dice del número de rondas de cortes que hacen falta?
   Pista: busca «Chvátal-Gomory closure rank cutting plane».
5. ¿Cómo se paraleliza un árbol de ramificar y acotar entre varios hilos sin que los resultados dependan del orden en que terminan?
   Pista: busca «parallel branch and bound deterministic MIP solver».

## Para saber más

### Para saber más

- [Wikipedia, «Branch and bound»](https://en.wikipedia.org/wiki/Branch_and_bound) · el algoritmo y su historia, desde Land y Doig (1960), en inglés
- [Wikipedia, «Cutting-plane method»](https://en.wikipedia.org/wiki/Cutting-plane_method) · los cortes de Gomory y sus variantes, en inglés
- [Wikipedia, «Branch and cut»](https://en.wikipedia.org/wiki/Branch_and_cut) · cómo se combinan los dos métodos, en inglés
- [Documentación de HiGHS](https://ergo-code.github.io/HiGHS/) · el solucionador de enteros libre de las prácticas, en inglés
- [Documentación de SciPy: la función milp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html) · la función de SciPy que llama a HiGHS, en inglés

---

# Problemas en redes: transporte, transbordo y asignación

*La distribuidora manda cada día 150 palés desde tres almacenes hasta ocho barrios, y cada envío tiene su precio. Hay 24 rutas posibles y un número inmenso de planes; el mejor cuesta 674 USD por día, y una regla ingenua cuesta 734. Este capítulo muestra dos problemas que parecen distintos, repartir mercancía y asignar cuatro choferes a cuatro rutas, y que son el mismo tipo de programa lineal: uno cuya solución sale entera sin pedirlo. Se resuelven con métodos mucho más baratos que el símplex general, y se explica por qué.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema de transporte: oferta, demanda y costos por ruta

> **Imagínalo así.** Piensa en un cuaderno con tres filas, una por almacén, y ocho columnas, una por barrio. En el margen derecho escribes cuánto puede despachar cada almacén; en el inferior, cuánto pide cada barrio. En cada casilla anotas cuánto cuesta mandar un palé por esa ruta. Tu trabajo es llenar las casillas con cantidades de modo que cada fila gaste lo que tiene, cada columna reciba lo que pide y la suma de cantidad por precio sea la menor posible.

El **problema de transporte** (*transportation problem*) tiene $m$ orígenes, cada uno con una **oferta** (*supply*) $a_i$, y $n$ destinos, cada uno con una **demanda** (*demand*) $b_j$. Mandar una unidad del origen $i$ al destino $j$ cuesta $c_{ij}$. La variable de decisión es $x_{ij}$, las unidades que viajan por esa ruta, y el modelo es:

$$
\min \sum_{i=1}^{m}\sum_{j=1}^{n} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} = a_i,\quad \sum_{i} x_{ij} = b_j,\quad x_{ij} \ge 0.
$$

Se llama **balanceado** (*balanced*) cuando $\sum a_i = \sum b_j$. Si sobra oferta, se agrega un destino ficticio que «recibe» lo que no se envía, con costo 0; si falta, un origen ficticio. Así todo problema se reduce al balanceado.

La distribuidora es un caso así. Sus orígenes son los tres almacenes (Puerto 60 palés por día, La Vega 50 y Bellavista 40) y sus destinos, los ocho barrios con su demanda: Centro 30, Puerto 14, Mirador 21, La Vega 14, El Prado 21, San Rafael 14, Los Cedros 18 y Bellavista 18. Suman 150 de cada lado. El costo de cada ruta es 2 USD por palé y por kilómetro de la ruta más corta por las avenidas (el mapa de [Ciudad Ejemplo](https://aaramirez.github.io/matematicas-discretas/08-grafos.html)), así que, por ejemplo, de Puerto a Los Cedros por Centro y El Prado son 11 km y 22 USD por palé:

| Almacén \ barrio | Centro | Puerto | Mirador | La Vega | El Prado | San Rafael | Los Cedros | Bellavista |
|---|---|---|---|---|---|---|---|---|
| Puerto | 6 | 0 | 8 | 14 | 16 | 16 | 22 | 12 |
| La Vega | 8 | 14 | 6 | 0 | 4 | 8 | 10 | 12 |
| Bellavista | 18 | 12 | 18 | 12 | 16 | 4 | 12 | 0 |

Son $3 \times 8 = 24$ variables y $3 + 8 = 11$ restricciones. Como las ofertas y las demandas suman lo mismo, una restricción sobra: la suma de las tres de oferta es igual a la suma de las ocho de demanda. El modelo tiene entonces 10 restricciones independientes, y eso fija el tamaño de todo lo que sigue.

*Diagrama: **El problema de transporte de la distribuidora, resuelto.** Una fila por almacén y una columna por barrio. En la esquina de cada casilla está el costo del palé en USD; el número grande es lo que manda el plan óptimo por esa ruta (casillas azules). El plan usa 10 de las 24 rutas y cuesta 674 USD por día: Puerto manda 30 a Centro, 14 a su propio barrio y 16 a Mirador; La Vega, 5 a Mirador, 14 a su barrio, 21 a El Prado y 10 a Los Cedros; Bellavista, 14 a San Rafael, 8 a Los Cedros y 18 a su barrio.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-1))

Es un programa lineal como los del [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html), y el [símplex](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) lo resuelve. Pero su estructura es tan regular que admite algoritmos más baratos y una propiedad que casi ningún programa lineal tiene: con ofertas y demandas enteras, hay un plan óptimo entero. La última sección demuestra por qué.

## Soluciones iniciales: esquina noroeste, costo mínimo y Vogel

Antes de optimizar hace falta un plan factible cualquiera. Hay tres recetas clásicas para armarlo, de menos a más cuidadosa. Ninguna garantiza el óptimo, y todas ocupan a lo sumo $m + n - 1 = 10$ casillas, que es lo que necesita el método de la sección siguiente.

> **Imagínalo así.** Es como repartir las mesas de un banquete entre los meseros. La esquina noroeste los reparte por orden de lista. El costo mínimo da primero a cada mesero la mesa más cercana de todo el salón, sin pensar en lo que deja a los demás. Vogel atiende primero a quien más pierde si no recibe su mejor opción.

**Esquina noroeste** (*northwest corner rule*). Se empieza arriba a la izquierda y se manda lo máximo posible: el menor entre la oferta que queda de la fila y la demanda que falta de la columna. Si se agota la fila se baja; si se agota la columna se avanza. No mira ningún costo. Con los barrios en el orden de la tabla:

1. Puerto manda 30 a Centro (la demanda de Centro queda cubierta) y 14 al barrio Puerto: le quedan 16.
2. Puerto manda 16 a Mirador y agota sus 60. Mirador aún pide 5.
3. La Vega manda 5 a Mirador, 14 a su barrio, 21 a El Prado y 10 a San Rafael: agota sus 50.
4. Bellavista manda 4 a San Rafael, 18 a Los Cedros y 18 a su barrio.

Cuesta $30 \cdot 6 + 14 \cdot 0 + 16 \cdot 8 + 5 \cdot 6 + 14 \cdot 0 + 21 \cdot 4 + 10 \cdot 8 + 4 \cdot 4 + 18 \cdot 12 + 18 \cdot 0 = 734$ USD por día.

**Costo mínimo** (*least-cost method*). Se ordenan las 24 casillas de la más barata a la más cara y se llena cada una con lo máximo posible, en ese orden. Primero caen las tres de costo 0 (cada almacén abastece su propio barrio: 14, 14 y 18), después las de costo 4 (La Vega a El Prado, 21; Bellavista a San Rafael, 14), después las de 6 (Puerto a Centro, 30; La Vega a Mirador, los 15 que le quedan), y por último, a la fuerza, Puerto a Mirador (6), Bellavista a Los Cedros (8) y Puerto a Los Cedros (10, a 22 USD cada uno). Cuesta **774**: peor que la esquina noroeste, a pesar de mirar los costos. La Vega gastó sus últimos 15 palés en Mirador a 6 y dejó a Los Cedros sin su mejor opción; el costo se lo cobró Puerto, que tuvo que llegar hasta allá por 22 el palé, y no La Vega, que habría llegado por 10. La regla es codiciosa: decide cada paso mirando solo el costo de esa casilla, no lo que cuesta no usar las demás.

**Aproximación de Vogel** (*Vogel's approximation method*, Reinfeld y Vogel, 1958). Corrige ese defecto con una idea de arrepentimiento: para cada fila y cada columna se calcula su **penalización**, la diferencia entre sus dos costos más bajos. Una fila con penalización 12 pierde 12 USD por palé si no puede usar su casilla más barata y tiene que usar la segunda. Se elige la fila o columna de mayor penalización, se llena su casilla más barata y se repiten los cálculos con lo que queda. En la distribuidora, las penalizaciones iniciales son 6, 4 y 4 para las filas y 2, 12, 2, 12, 12, 4, 2 y 12 para las columnas. Gana la columna del barrio Puerto (12; empates, por orden de lista), y su casilla más barata es Puerto a Puerto, 14 palés a costo 0. Siguen La Vega a su barrio (14), La Vega a El Prado (21), Bellavista a su barrio (18), Bellavista a San Rafael (14), Bellavista a Los Cedros (8), La Vega a Los Cedros (10), Puerto a Centro (30), Puerto a Mirador (16) y La Vega a Mirador (5). Cuesta **674**, y es el óptimo.

*Diagrama: **Tres formas de empezar.** Cada tabla es una solución inicial. El número pequeño en cada casilla es el orden en que se llenó, y el grande, los palés. La esquina noroeste (naranja) cuesta 734 USD por día; el costo mínimo (violeta), 774; Vogel (verde), 674, el óptimo de este problema. Los tres usan 10 casillas.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-2))

Que Vogel dé el óptimo aquí no es una garantía: suele quedar cerca, pero no siempre acierta. Es un punto de partida, no una respuesta. El simulador mueve ofertas, demandas y costos para ver cuánto se equivoca cada receta.

> **Laboratorio interactivo: Transporte en la red de la distribuidora: mueve ofertas, demandas y costos y mira las rutas y el costo total**
>
> Con los datos del curso, elige «Esquina noroeste» (734 USD por día), «Costo mínimo» (774), «Vogel» (674) y «Óptimo» (674). Sube la oferta de Puerto a 70: sobran 10 palés y el modelo los deja sin enviar. Baja a 20: faltan 40 y aparecen barrios sin atender. Prohíbe Puerto → Centro y mira cuánto sube el óptimo y que la esquina noroeste ni se entera. Sube la tarifa a 3 USD por palé y km y comprueba que el plan óptimo no cambia, solo su costo.
>
> Con los datos del curso: esquina noroeste 734, costo mínimo 774, Vogel 674 y el óptimo 674 USD por día. Las líneas finas son las rutas posibles; las gruesas, las que usa el plan. Un plan básico usa a lo sumo m + n − 1 = 10 rutas. Si la oferta total no es igual a la demanda, el modelo agrega un destino o un origen ficticio de costo 0: lo que queda «sin enviar» o «sin atender» se muestra en el nodo.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-lab-1

### Práctica (en la terminal): Resuelve el transporte de la distribuidora con PuLP y el solucionador HiGHS

Vas a crear una carpeta con un entorno virtual de Python, instalar las bibliotecas del curso y resolver el problema de la tabla. Solo calcula y escribe en pantalla.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pulp highspy scipy networkx numpy

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pulp highspy scipy networkx numpy
```

Guarda este programa como `transporte.py` dentro de la carpeta. Con PuLP 4 las variables se crean con `add_variable` y el solucionador por omisión es HiGHS:

```
import pulp

oferta = {"Puerto": 60, "La Vega": 50, "Bellavista": 40}
barrios = ["Centro", "Puerto", "Mirador", "La Vega", "El Prado", "San Rafael", "Los Cedros", "Bellavista"]
demanda = dict(zip(barrios, [30, 14, 21, 14, 21, 14, 18, 18]))
km = {"Puerto": [3, 0, 4, 7, 8, 8, 11, 6],
      "La Vega": [4, 7, 3, 0, 2, 4, 5, 6],
      "Bellavista": [9, 6, 9, 6, 8, 2, 6, 0]}
costo = {(a, b): 2 * km[a][j] for a in oferta for j, b in enumerate(barrios)}

prob = pulp.LpProblem("transporte", pulp.LpMinimize)
x = {(a, b): prob.add_variable(f"x{i}_{j}", lowBound=0)
     for i, a in enumerate(oferta) for j, b in enumerate(barrios)}
prob += pulp.lpSum(costo[k] * x[k] for k in costo)
for i, (a, cap) in enumerate(oferta.items()):
    prob += pulp.lpSum(x[a, b] for b in barrios) <= cap, f"oferta{i}"
for j, (b, dem) in enumerate(demanda.items()):
    prob += pulp.lpSum(x[a, b] for a in oferta) == dem, f"demanda{j}"

res = prob.solve(pulp.HiGHS(msg=False))
print("estado:", res.status.name, "| costo óptimo:", pulp.value(prob.objective), "USD/día")
for (a, b), v in x.items():
    if v.value() > 1e-9:
        print(f"  {a:10s} -> {b:10s} {v.value():5.1f} palés  (costo {costo[a, b]})")
print("¿todas las cantidades son enteras?", all(abs(v.value() - round(v.value())) < 1e-9 for v in x.values()))

# esquina noroeste: recorre la tabla sin mirar costos
quedan, faltan = dict(oferta), dict(demanda)
filas, cols = list(oferta), barrios
i = j = 0
total = 0
while i < len(filas) and j < len(cols):
    q = min(quedan[filas[i]], faltan[cols[j]])
    total += q * costo[filas[i], cols[j]]
    quedan[filas[i]] -= q
    faltan[cols[j]] -= q
    if quedan[filas[i]] == 0:
        i += 1
    else:
        j += 1
print("esquina noroeste:", total, "USD/día")
```

```
# Windows, macOS y Linux
python transporte.py
```

1. Compara las diez líneas del plan con la figura 1 de la sección 1.
2. Cambia `lowBound=0` por `lowBound=0, cat="Integer"` en `add_variable`: pide enteros de forma explícita y mira si el resultado cambia.
3. Sube la oferta de Puerto a 70 y mira qué pasa con la restricción de demanda; después sube la demanda de Centro a 45 y mira el estado que devuelve el solucionador.

**Qué observar:** que el óptimo es 674 y la esquina noroeste da 734; que el plan tiene diez rutas, el máximo de un plan básico; y que todas las cantidades salen enteras sin pedirlo, la propiedad de la última sección. Con la oferta de 70 hay solución (las ofertas son restricciones de $\le$); con la demanda de 45 la oferta no alcanza y el estado es `Infeasible`.

## El método de transporte como símplex especializado

El [símplex](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html) salta de vértice en vértice, y cada vértice corresponde a una **base**: las variables que pueden ser positivas, con el resto en cero. En el transporte cada columna de la matriz tiene exactamente dos unos, y eso da a las bases una forma visual.

La base de un problema de transporte tiene $m + n - 1$ variables, una menos que restricciones porque una de ellas sobra, y las casillas básicas, vistas como arcos entre almacenes y barrios, forman siempre un **árbol** (*spanning tree*): conectan los $m + n$ nodos sin cerrar ningún circuito. Cada casilla básica se calcula sumando y restando, así que con ofertas y demandas enteras las cantidades también lo son.

Las variables duales del [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) toman aquí un papel simple. El dual del transporte tiene una variable $u_i$ por cada almacén y una $v_j$ por cada barrio, con la restricción $u_i + v_j \le c_{ij}$ en cada ruta. Para una base, se fijan las variables duales con $u_i + v_j = c_{ij}$ en las diez casillas básicas (diez ecuaciones, once incógnitas: se fija $u_{\text{Puerto}} = 0$ y el resto se despeja de casilla en casilla). Este cálculo es el **método de los multiplicadores** $u$-$v$ (MODI, *modified distribution method*). Para cada casilla no básica se define su **costo reducido** (*reduced cost*):

$$
\bar{c}_{ij} = c_{ij} - u_i - v_j.
$$

Es lo que costaría, por palé, abrir esa ruta, frente a lo que ya se paga por el sistema de precios de la base. Si todos los $\bar{c}_{ij}$ son no negativos, la base es óptima: es la prueba de optimalidad del símplex de siempre. Si alguno es negativo, esa ruta conviene, y el método de transporte la hace entrar:

1. Se agrega la casilla que entra (la de costo reducido más negativo) a las básicas. Aparece un único **ciclo** (*cycle*) que usa esa casilla y casillas básicas, alternando horizontal y vertical.
2. En el ciclo se marcan signos alternados, $+$ en la casilla que entra, $-$ en la siguiente, $+$ en la otra: mandar más por la nueva ruta obliga a mandar menos por una y más por otra para que las filas y las columnas sigan cuadrando.
3. Se mueve $\theta$ palés, el menor valor de las casillas con $-$. La casilla que llega a cero sale de la base.

Es el pivoteo del símplex, solo que sin tabla: sale el cociente mínimo y entra la variable con mejor costo reducido. Aplicado al plan de la esquina noroeste, 734 USD por día:

- Con $u = (0, -2, -6)$ para Puerto, La Vega y Bellavista y $v = (6, 0, 8, 2, 6, 10, 18, 6)$ para los ocho barrios en orden, el único costo reducido negativo es el de La Vega a Los Cedros: $10 - (-2) - 18 = -6$.
- El ciclo es La Vega–Los Cedros $(+)$, Bellavista–Los Cedros $(-)$, Bellavista–San Rafael $(+)$ y La Vega–San Rafael $(-)$. Las casillas con $-$ llevan 18 y 10: $\theta = 10$, y sale La Vega–San Rafael.
- Cada palé que se mueve ahorra 6 USD: $734 - 10 \cdot 6 = 674$. Con el plan nuevo ($u = (0, -2, 0)$, $v = (6, 0, 8, 2, 6, 4, 12, 0)$) ningún costo reducido es negativo, y el menor es 4. Se acabó: 674 es el óptimo, **y es el único**, porque ninguna casilla fuera de la base tiene costo reducido cero.

*Diagrama: **Un pivote del método de transporte.** Arriba, el plan de la esquina noroeste con sus multiplicadores $u$ y $v$; la casilla La Vega–Los Cedros (rosa) tiene costo reducido $-6$, y el cuadro punteado es su ciclo, con $+10$ y $-10$ en las cuatro esquinas. Abajo, el plan después de mover 10 palés: 674 USD por día, con las tres casillas que cambiaron en verde.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-3))

Los multiplicadores se leen como precios. Como el objetivo del dual es $\sum_i a_i u_i + \sum_j b_j v_j$, cambiar la demanda de un barrio en un palé, manteniendo las mismas rutas, cambia el costo en lo que vale su $v_j$; pasar un palé de demanda de Centro ($v = 6$) a Los Cedros ($v = 12$) sube el plan 6 USD por día. Es la misma lectura de los precios sombra del capítulo 4, y vale mientras la base no cambie.

A veces dos sumas parciales coinciden y una casilla básica queda con cantidad cero: el plan es **degenerado** (*degenerate*, como en el [capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html)) y el método sigue igual. Esta versión del símplex solo suma y resta enteros: no hay inversas de matrices ni redondeos. Es el caso más simple del **símplex de redes** (*network simplex*), que el [capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html) extiende a redes con capacidades y que usa NetworkX en `network_simplex`.

## Transbordo: pasar por centros intermedios

Hasta ahora cada palé viaja de un almacén a un barrio y el costo ya incluye el camino. Pero los palés pasan por barrios intermedios: de Puerto a Los Cedros no hay avenida, se va por Centro y El Prado. El **problema de transbordo** (*transshipment problem*) modela la red tal como es: los nodos son los ocho barrios, los arcos son las catorce avenidas (en los dos sentidos) y un palé puede pasar por cualquier nodo.

La formulación cambia poco. En cada nodo $k$ se define la oferta neta $b_k$: lo que el nodo produce menos lo que consume (por ejemplo, Puerto ofrece 60 y su propio barrio pide 14, así que $b_{\text{Puerto}} = +46$; Centro, que solo pide, tiene $b = -30$). La variable $x_{uv}$ es lo que viaja por el arco $(u, v)$, y la regla es la **conservación del flujo** (*flow conservation*):

$$
\sum_{v} x_{kv} - \sum_{u} x_{uk} = b_k \quad \text{para cada nodo } k, \qquad x \ge 0.
$$

Los nodos de paso, sin oferta ni demanda, tienen $b = 0$: lo que entra es lo que sale. Es el mismo programa del transporte, con una restricción por nodo.

Con costo de 2 USD por kilómetro en cada arco y sin límites de capacidad, el óptimo del transbordo es **674 USD por día**, igual que el del transporte. No es una coincidencia: la tabla de costos del transporte se calculó con las rutas más cortas, y cada palé de un problema de transbordo sin capacidades puede ir por su ruta más corta sin estorbar a los demás. Por eso, en este problema, el transbordo no ahorra nada. El plan pasa, eso sí, por nodos de paso: La Vega manda 31 palés a El Prado, de los cuales 10 siguen a Los Cedros.

*Diagrama: **Transbordo en Ciudad Ejemplo.** Los barrios son nodos y las avenidas, arcos; los números azules son los palés por día que el plan óptimo manda por cada una (674 USD por día). La Vega manda 31 a El Prado y 10 de ellos siguen a Los Cedros: El Prado es un nodo de paso. Las avenidas punteadas no se usan. Cada barrio indica lo que ofrece y lo que pide.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-4))

El transbordo cobra valor cuando la red restringe: nodos de paso que no se pueden usar, costos que no son proporcionales a la distancia (tarifas, peajes) o, sobre todo, arcos con **capacidad**. Con las avenidas limitadas el costo sube a 722 USD por día y el modelo ya no es una tabla de costos, sino una red: el flujo de costo mínimo del [capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html). Un truco clásico lo reduce al transporte: se da a cada nodo de paso una oferta y una demanda iguales a la oferta total (150 aquí).

## El problema de asignación y el método húngaro (Kuhn, 1955)

> **Imagínalo así.** Cuatro choferes y cuatro rutas, cada chofer con las horas que tarda en cada una. La gerencia quiere una ruta distinta por chofer y la menor suma de horas. Probar todas las combinaciones son $4! = 24$; con 20 choferes serían $20! \approx 2{,}4 \cdot 10^{18}$. Hace falta un método que no pruebe.

El **problema de asignación** (*assignment problem*) es el transporte más pequeño posible: $n$ orígenes y $n$ destinos, todas las ofertas y todas las demandas iguales a 1. El costo $c_{ij}$ es lo que cuesta que $i$ haga $j$ (aquí, horas), y la variable $x_{ij}$ vale 1 si $i$ hace $j$ y 0 si no:

$$
\min \sum_{i,j} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} = 1\ \ \forall i,\quad \sum_{i} x_{ij} = 1\ \ \forall j,\quad x_{ij} \in \{0, 1\}.
$$

Las horas de los cuatro choferes en las cuatro rutas son:

|  | Ruta Norte | Ruta Sur | Ruta Este | Ruta Oeste |
|---|---|---|---|---|
| Chofer 1 | 9 | 11 | 14 | 11 |
| Chofer 2 | 6 | 15 | 13 | 13 |
| Chofer 3 | 12 | 13 | 6 | 8 |
| Chofer 4 | 11 | 9 | 10 | 12 |

Se podría llamar a la [programación entera](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) con $x_{ij} \in \{0,1\}$; no hace falta, porque basta $x_{ij} \ge 0$, como se verá. Hay además un método propio, el **método húngaro** (*Hungarian method*), publicado por Harold Kuhn en 1955 y refinado por James Munkres en 1957. Se llama así porque Kuhn lo construyó sobre los trabajos de los húngaros Dénes Kőnig y Jenő Egerváry. Se apoya en dos observaciones.

**Teorema 7.1** (restar una constante a una fila no cambia el óptimo). Si a todos los costos de una fila, o de una columna, se les resta una misma constante $k$, las asignaciones óptimas son las mismas, y el costo de cada asignación baja exactamente $k$.

**Demostración · [Teorema 7.1](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-restar).** Toda asignación completa usa exactamente una casilla de cada fila y una de cada columna. Si se resta $k$ a la fila $i$, el costo de cada asignación baja $k$, porque contiene una sola casilla de esa fila. Todas bajan lo mismo, y el orden entre ellas no cambia. Con una columna, el argumento es igual. $\blacksquare$

∎

La segunda es que, si en una matriz con costos no negativos se puede elegir una casilla de cero por fila y por columna, esa asignación cuesta 0 en la matriz reducida y, como nada puede costar menos que 0, es óptima. El método busca producir esos ceros restando constantes. Los pasos, con el ejemplo:

1. **Restar el mínimo de cada fila.** Los mínimos son 9, 6, 6 y 9: cada fila queda con un cero.
2. **Restar el mínimo de cada columna.** Los mínimos de lo que quedó son 0, 0, 0 y 2: cada columna tiene un cero.
3. **Cubrir todos los ceros con el menor número de líneas** (filas o columnas). Si hacen falta $n$ líneas, hay $n$ ceros en filas y columnas distintas (ver abajo): se asigna entre ellos y se termina. Si hacen falta menos, hay que crear ceros nuevos.
4. **Ajustar.** Se toma $\delta$, el menor número que ninguna línea cubre; se resta de todo lo no cubierto y se suma a lo cubierto por dos líneas a la vez. Aparecen ceros sin perder los que ya servían. Se vuelve al paso 3.

*Diagrama: **El método húngaro.** Dos reducciones, una cobertura de los ceros y una decisión: si las líneas son $n$, se asigna; si son menos, se ajusta con $\delta$ y se vuelve a cubrir. Cada ajuste mejora el valor del dual, así que termina.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-5))

Con la matriz de los choferes, las dos reducciones ya dejan cuatro ceros en filas y columnas distintas. Se cubren con cuatro líneas y la asignación es Chofer 1 a la Ruta Oeste (11 horas), Chofer 2 al Norte (6), Chofer 3 al Este (6) y Chofer 4 al Sur (9): **32 horas**, la mejor de las 24. Para ver un ajuste hace falta una matriz más tramposa: si el Chofer 3 tarda 30 horas en la Ruta Este (un puente cerrado), los ceros se cubren con solo tres líneas, $\delta = 2$ y la asignación cuesta 35 horas.

*Diagrama: **El método húngaro sobre la matriz de los choferes.** Arriba, la matriz del curso: tras las dos reducciones ya hay cuatro ceros independientes y la asignación cuesta 32 horas. Abajo, con el Chofer 3 a 30 horas en la Ruta Este: tras las reducciones, tres líneas (rojo) no alcanzan, se ajusta con $\delta = 2$ y la asignación de 35 horas aparece.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-diagrama-6))

Dos puntos de rigor. El primero es qué significa «cubrir con el menor número de líneas», y por qué $n$ líneas bastan para asignar.

**Teorema 7.2** (Kőnig y Egerváry (1931)). En una matriz de ceros y unos, el mayor número de ceros que no comparten fila ni columna es igual al menor número de líneas (filas o columnas) que cubren todos los ceros.

Es el teorema de Kőnig sobre grafos bipartitos (emparejamiento máximo igual a cobertura mínima), que se demuestra con caminos alternantes y usa el grafo bipartito, que se define en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html) (capítulo 8). Con $n$ líneas hay $n$ ceros independientes. El segundo punto es que el método termina con el óptimo.

**Teorema 7.3** (el método húngaro es correcto y termina). Con costos enteros, el método húngaro termina en a lo sumo $n \cdot \max c_{ij}$ ajustes y entrega una asignación de costo mínimo.

**Demostración · [Teorema 7.3](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-hungaro).** Cada resta de una fila $i$ o de una columna $j$ equivale a fijar una variable dual: $u_i$ en la fila, $v_j$ en la columna, con la matriz reducida igual a $c_{ij} - u_i - v_j \ge 0$. Mientras las entradas no sean negativas, $(u, v)$ es factible para el dual, y el valor $\sum u_i + \sum v_j$ es una cota inferior del costo de cualquier asignación. Un ajuste con $\delta$ sube $u_i$ en $\delta$ en las filas no cubiertas y baja $v_j$ en $\delta$ en las columnas cubiertas, que es exactamente restar $\delta$ a lo no cubierto y sumarlo a lo cubierto dos veces; las entradas siguen siendo no negativas por la elección de $\delta$. Si $r$ filas y $s$ columnas están cubiertas, con $r + s = k < n$, el dual cambia en $\delta\,[(n - r) - s] = \delta\,(n - k) > 0$. Como el dual está acotado por el costo de una asignación cualquiera, y con costos enteros $\delta \ge 1$, el número de ajustes es finito. Al terminar hay una asignación entre ceros de la matriz reducida: su costo es $\sum u_i + \sum v_j$, igual a la cota inferior, así que es óptima. $\blacksquare$

∎

Una implementación ingenua es $O(n^4)$; con las mejoras de Tomizawa (1971) y de Edmonds y Karp (1972) se llega a $O(n^3)$, que es lo que usan las bibliotecas.

> **Laboratorio interactivo: El método húngaro paso a paso sobre la matriz de choferes y rutas, con las líneas que cubren los ceros**
>
> Recorre los cinco pasos de la matriz del curso: dos reducciones, cuatro líneas y la asignación de 32 horas. Cambia a la matriz con el puente cerrado (Chofer 3 en la Ruta Este, 30 horas) y mira el ajuste con $\delta = 2$. Después edita las casillas con tus propias horas: el método siempre da el mismo total que probar las 24 asignaciones.
>
> Con la matriz del curso, restar el mínimo de cada fila y de cada columna ya deja cuatro ceros independientes: Chofer 1 Oeste, Chofer 2 Norte, Chofer 3 Este y Chofer 4 Sur, 32 horas. Con el puente cerrado hace falta un ajuste (δ = 2) y el total sube a 35. Las líneas rojas cubren todos los ceros con el menor número posible de líneas (por el teorema de Kőnig es igual al mayor número de ceros independientes). Edita cualquier casilla para probar tu propia matriz.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#07-lab-2

## Unimodularidad total: por qué estos problemas dan soluciones enteras gratis

El plan de transporte dio palés enteros y la asignación dio ceros y unos, sin declarar ninguna variable entera. Casi cualquier programa lineal se negaría: la compra de camiones del [capítulo 5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) daba $G = 3{,}75$. ¿Qué tienen de especial estos?

Un vértice de $\{x : Ax = b,\ x \ge 0\}$ es una solución básica: $x_B = B^{-1}b$, con $B$ una submatriz cuadrada no singular de $A$. Si $B$ tiene determinante $\pm 1$, la fórmula de la inversa por cofactores, $B^{-1} = \operatorname{adj}(B)/\det B$, solo tiene enteros, y con $b$ entero, $x_B$ es entero. De ahí la definición que importa.

**Definición 7.4** (matriz totalmente unimodular). Una matriz $A$ es **totalmente unimodular** (*totally unimodular*, TU) si todo determinante de una submatriz cuadrada de $A$ vale $0$, $1$ o $-1$.

**Teorema 7.5** (Hoffman y Kruskal (1956)). Si $A$ es totalmente unimodular y $b$ es un vector entero, todos los vértices de $\{x : Ax = b,\ x \ge 0\}$ son enteros. Por tanto, si el programa lineal $\min c^{\top}x$ sobre ese conjunto tiene óptimo, tiene un óptimo entero.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-vertices-enteros).** Un vértice es una solución básica $x_B = B^{-1}b$, $x_N = 0$, con $B$ una submatriz cuadrada no singular de $A$ (un conjunto de columnas linealmente independientes que completan una base; si $A$ tiene filas redundantes, se quita una antes). Su determinante es $\pm 1$ porque es no nulo y $A$ es TU. Por la fórmula de cofactores, $B^{-1} = \operatorname{adj}(B)/\det B$ tiene entradas enteras, y $x_B = B^{-1}b$ es entero porque $b$ lo es. El teorema fundamental del [capítulo 2](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) asegura que, si hay óptimo, hay uno en un vértice. $\blacksquare$

∎

Falta ver que las matrices del transporte y de la asignación son TU. Y es un caso de un resultado más general, el de las redes.

**Teorema 7.6** (la matriz de incidencia de una red es TU). Sea $A$ la matriz de incidencia nodo-arco de un grafo dirigido: una fila por nodo, una columna por arco, con $+1$ en el nodo de donde sale el arco, $-1$ en el nodo a donde llega y $0$ en los demás. Entonces $A$ es totalmente unimodular.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html#c7-incidencia).** Por inducción sobre el tamaño $k$ de una submatriz cuadrada $C$. Para $k = 1$ la entrada es $0$ o $\pm 1$. Sea $k > 1$. Cada columna de $A$ tiene a lo sumo un $+1$ y un $-1$, y lo mismo vale para $C$. Hay tres casos. Si alguna columna de $C$ es todo ceros, $\det C = 0$. Si alguna columna de $C$ tiene exactamente un elemento no nulo, se desarrolla el determinante por esa columna: $\det C = \pm\det C'$, con $C'$ de tamaño $k - 1$, que por hipótesis vale $0$ o $\pm 1$. Si toda columna de $C$ tiene dos elementos no nulos, uno es $+1$ y el otro $-1$: la suma de todas las filas de $C$ es el vector cero, las filas son linealmente dependientes y $\det C = 0$. En los tres casos, $\det C \in \{0, \pm 1\}$. $\blacksquare$

∎

El transporte es una red: el grafo bipartito de almacenes a barrios, con un arco por ruta. Sus restricciones son la matriz de incidencia con las filas de los barrios cambiadas de signo (la demanda entra, no sale), y multiplicar una fila por $-1$ no cambia que los determinantes valgan $0$ o $\pm 1$. La asignación es el caso con todas las ofertas y demandas iguales a 1. Por los dos teoremas, **si las ofertas y las demandas son enteras, el programa lineal del transporte tiene un óptimo entero**, y la relajación lineal de la asignación tiene una solución con ceros y unos. El mismo argumento cubre todos los problemas de redes del [capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html): flujo máximo, ruta más corta y flujo de costo mínimo con capacidades enteras. Para la asignación hay incluso una descripción exacta, el **teorema de Birkhoff y von Neumann** (1946): los vértices del conjunto de matrices con filas y columnas que suman 1 son justo las matrices de permutación.

Lo que viene en el [capítulo 5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) es lo opuesto: qué pasa cuando la matriz no es TU. Un ejemplo mínimo, un triángulo, sin dirección. Su matriz de incidencia, $\begin{pmatrix}1&1&0\\0&1&1\\1&0&1\end{pmatrix}$, tiene determinante $2$, y la relajación lineal de «elegir aristas, a lo sumo una por nodo» tiene el vértice fraccionario $(\tfrac12, \tfrac12, \tfrac12)$, aunque el emparejamiento entero máximo sea de una sola arista. Los grafos **bipartitos** (sin ciclos de largo impar) son exactamente donde eso no pasa, y por eso el transporte y la asignación son «fáciles»: la asignación se resuelve en $O(n^3)$, mientras que su versión tridimensional (asignar choferes a rutas y a horarios a la vez) es [NP-completa](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) (*NP-complete*).

La propiedad se pierde con casi cualquier restricción extra: «Chofer 1 y Chofer 2 no pueden salir juntos» agrega una fila que rompe la estructura de red, y la relajación puede volver a ser fraccionaria. Y se conserva en modelos que no parecen redes: el turno del muelle del [capítulo 1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html) (el de $x_A$, $x_B$ y $x_C$, con solución 4, 3 y 6) tiene en cada columna unos seguidos, una **matriz de intervalos**, que también es TU, y por eso salió entero «por casualidad».

### Práctica (en la terminal): Asignación como programa lineal: mira ceros y unos sin pedirlos

Vas a resolver la asignación de los choferes con tres métodos distintos y a comparar. Usa el entorno virtual de la práctica anterior (si abres una terminal nueva, vuelve a activarlo con el mismo comando de esa práctica). Solo calcula.

Guarda el programa como `choferes.py`:

```
import itertools
import numpy as np
from scipy.optimize import linear_sum_assignment, linprog

choferes = ["Chofer 1", "Chofer 2", "Chofer 3", "Chofer 4"]
rutas = ["Norte", "Sur", "Este", "Oeste"]
horas = np.array([[9, 11, 14, 11],
                  [6, 15, 13, 13],
                  [12, 13, 6, 8],
                  [11, 9, 10, 12]])

# 1. el algoritmo de asignación de SciPy (de la familia del método húngaro)
filas, cols = linear_sum_assignment(horas)
print("asignación:", [(choferes[i], rutas[j], int(horas[i, j])) for i, j in zip(filas, cols)])
print("total:", int(horas[filas, cols].sum()), "horas")

# 2. el mismo problema como programa lineal, SIN pedir que las variables sean enteras
n = 4
A_eq = []
for i in range(n):                      # cada chofer hace exactamente una ruta
    fila = np.zeros((n, n)); fila[i, :] = 1; A_eq.append(fila.ravel())
for j in range(n):                      # cada ruta la hace exactamente un chofer
    col = np.zeros((n, n)); col[:, j] = 1; A_eq.append(col.ravel())
res = linprog(horas.ravel(), A_eq=np.array(A_eq), b_eq=np.ones(2 * n), bounds=(0, None), method="highs")
print("programa lineal:", res.fun, "horas")
print(np.round(res.x.reshape(n, n), 6) + 0.0)

# 3. fuerza bruta: las 4! = 24 asignaciones
todas = sorted((int(sum(horas[i, p[i]] for i in range(n))), p) for p in itertools.permutations(range(n)))
print("fuerza bruta, las tres mejores:", todas[:3])
```

```
# Windows, macOS y Linux
python choferes.py
```

1. Compara el total de los tres métodos y la matriz de `res.x`.
2. Cambia `horas[2][2]` de 6 a 30 y vuelve a correr: el total debe ser 35, como en el simulador.
3. Pon `horas[3][1] = 999` para que el Chofer 4 no pueda hacer la Ruta Sur, y mira cómo se reasignan los demás y cuánto sube el total.

**Qué observar:** los tres dan 32 horas, y la matriz del programa lineal tiene solo ceros y unos aunque nunca se pidió que fueran enteros: es la unimodularidad total en acción. La fuerza bruta también halla 32, y la siguiente mejor asignación cuesta 35. Con la Ruta Sur prohibida para el Chofer 4, el total sube de 32 a 35 horas y cambian dos asignaciones (Chofer 1 pasa al Sur y Chofer 4 al Oeste). Con 100 choferes la fuerza bruta es imposible (100! asignaciones), pero `linear_sum_assignment` resuelve la matriz en una fracción de milisegundo y `linprog`, en una décima de segundo.

> **En la práctica.** **Dónde vive la idea.** El reparto de mercancía se modela como transporte o flujo de costo mínimo en los módulos de planificación de los sistemas de gestión de transporte (TMS, *transportation management systems*). En Python, `scipy.optimize.linear_sum_assignment` resuelve asignaciones; OR-Tools tiene `LinearSumAssignment` y `SimpleMinCostFlow`; NetworkX trae `network_simplex`. La asignación aparece lejos de la logística: los rastreadores de objetos en video emparejan, cuadro tras cuadro, detecciones y trayectorias con el algoritmo húngaro, como el rastreador SORT (*Simple Online and Realtime Tracking*, 2016).

## La idea clave

El transporte, el transbordo y la asignación son programas lineales sobre una **red**: cada restricción es el balance de un nodo. Se arrancan con una solución inicial (esquina noroeste, 734; costo mínimo, 774; Vogel, 674) y el **método de transporte** la mejora con un símplex sin tabla: multiplicadores $u$ y $v$, costos reducidos $c_{ij} - u_i - v_j$ y un ciclo de $\theta$ palés. En la distribuidora basta un pivote para pasar de 734 a 674 USD por día. La asignación tiene su método, el húngaro, que resta mínimos y cubre ceros: 32 horas para cuatro choferes. Todos dan soluciones enteras gratis porque la matriz de incidencia de una red es **totalmente unimodular**. Si la matriz es totalmente unimodular, la relajación lineal ya da la solución entera.

## Pruébate

### Pruébate

- **Un problema de transporte tiene 4 almacenes y 6 destinos. ¿Cuántas variables tiene, cuántas restricciones independientes y cuántas casillas ocupa un plan básico?**
  Respuesta: $4 \times 6 = 24$ variables; $4 + 6 = 10$ restricciones, de las cuales una sobra, así que 9 independientes; y un plan básico ocupa $m + n - 1 = 9$ casillas.
- **Dos almacenes con 40 y 30 palés atienden dos barrios que piden 35 y 45. ¿Qué hay que agregar para balancear, y de qué tamaño?**
  Respuesta: Un origen ficticio con 10 palés ($80 - 70$), con costo 0: lo que reciba de él un barrio es lo que queda sin atender.
- **¿Por qué el método del costo mínimo puede perder frente a la esquina noroeste, como pasa en la distribuidora (774 contra 734)?**
  Respuesta: Porque es codicioso: llena la casilla más barata sin considerar lo que le cuesta a las demás. En la distribuidora, La Vega gastó sus últimos 15 palés en Mirador y Puerto tuvo que llevar 10 a Los Cedros a 22 USD cada uno, en vez de los 10 de La Vega.
- **Con $u = (0, -2, -6)$ y $v_{\text{Los Cedros}} = 18$, ¿cuál es el costo reducido de La Vega a Los Cedros si su costo es 10, y qué significa?**
  Respuesta: $10 - (-2) - 18 = -6$: cada palé que se mande por esa ruta (reacomodando el ciclo) ahorra 6 USD, así que el plan no es óptimo.
- **Si se resta 5 a toda la fila 2 de una matriz de asignación, ¿cambia la asignación óptima y su costo?**
  Respuesta: La asignación es la misma y su costo baja exactamente 5: toda asignación usa una casilla de esa fila.
- **¿Por qué la matriz de un triángulo sin dirección no es totalmente unimodular y por qué importa?**
  Respuesta: Su determinante es 2, no 0 ni $\pm 1$. Importa porque con una matriz así la relajación lineal puede tener un vértice fraccionario, $(\tfrac12, \tfrac12, \tfrac12)$, y ya no se puede garantizar una solución entera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la aproximación de Vogel se conoce también como el método de las diferencias, y qué variantes de la penalización existen?
   Pista: busca «Vogel's approximation method regret penalty transportation problem».
2. ¿En qué se diferencia el método de la piedra al andar (*stepping stone*), que evalúa un ciclo por casilla, de calcular los multiplicadores $u$ y $v$ de una vez?
   Pista: busca «MODI method u-v transportation stepping-stone».
3. ¿Qué es el algoritmo de Jonker y Volgenant para asignación y por qué SciPy lo usa en lugar del húngaro clásico?
   Pista: busca «Jonker Volgenant linear assignment algorithm».
4. Según Birkhoff (1946) y von Neumann (1953), ¿cómo se descompone una matriz doblemente estocástica de $3 \times 3$ en permutaciones?
   Pista: busca «Birkhoff polytope doubly stochastic permutation matrices».
5. ¿Qué son las matrices de intervalos y las de unos consecutivos, y qué otros modelos de turnos son totalmente unimodulares?
   Pista: busca «consecutive ones property totally unimodular».

## Para saber más

### Para saber más

- [Wikipedia, «Hungarian algorithm»](https://en.wikipedia.org/wiki/Hungarian_algorithm) · el método de Kuhn y Munkres, con la historia y las mejoras a O(n³), en inglés
- [Wikipedia, «Transportation theory»](https://en.wikipedia.org/wiki/Transportation_theory_%28mathematics%29) · el problema de transporte y su historia, en inglés
- [Wikipedia, «Unimodular matrix»](https://en.wikipedia.org/wiki/Unimodular_matrix) · matrices unimodulares y totalmente unimodulares, y el teorema de Hoffman y Kruskal, en inglés
- [SciPy, linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html) · la función de asignación que se usa en la práctica, en inglés
- [Google OR-Tools, asignación lineal](https://developers.google.com/optimization/assignment/assignment_example) · asignación y flujo de costo mínimo en Python, con ejemplos, en inglés

---

# Flujo máximo, ruta más corta y costo mínimo

*Cuántos camiones por hora pueden llegar a Los Cedros, por qué camino conviene ir y cuánto cuesta mover los palés cuando las avenidas tienen un límite: tres preguntas sobre la misma red. En la ciudad de la distribuidora, la respuesta a la primera es 21 camiones por hora, y está escrita en tres avenidas, las que llegan a ese barrio: ahí está el cuello de botella. Este capítulo muestra que las tres preguntas son programas lineales sobre una red, demuestra que el flujo máximo es igual al corte mínimo y termina con el flujo de costo mínimo, el modelo que contiene a todos los demás: 722 USD por día.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html.

El material de Computación está en proceso de curado: puede tener errores.

## La red como modelo: nodos, arcos, capacidades y conservación del flujo

> **Imagínalo así.** Una red de carreteras es un sistema de tuberías. Los barrios son las uniones, las avenidas son los tubos, y cada tubo deja pasar a lo sumo cierta cantidad por hora. Si abres una llave en un extremo y un desagüe en el otro, lo que entra en cada unión tiene que salir: nada se acumula. Y el caudal total nunca puede superar al tubo más angosto del camino... ni, en general, al conjunto de tubos más angosto que separe la llave del desagüe.

Una **red** (*network*) es un grafo dirigido con números en sus arcos. Sus piezas son:

- **Nodos** (*nodes*): los puntos. Aquí, los ocho barrios de Ciudad Ejemplo.
- **Arcos** (*arcs*): las conexiones con dirección. Cada avenida son dos arcos, uno por sentido.
- **Capacidad** $k_{ij}$ de un arco: lo máximo que puede pasar por él. Aquí, camiones por hora (o palés por día).
- **Costo** $c_{ij}$ de un arco: lo que cuesta cada unidad que pasa. Aquí, 2 USD por palé y por kilómetro.
- **Oferta neta** (*net supply*) $b_i$ de un nodo: lo que el nodo aporta menos lo que consume. Positiva si es origen, negativa si es destino, cero si es de paso.

La variable es el **flujo** (*flow*) $x_{ij}$, lo que pasa por cada arco, y siempre se piden dos cosas. Los límites, $0 \le x_{ij} \le k_{ij}$, y la **conservación del flujo** (*flow conservation*) en cada nodo, lo que sale menos lo que entra es la oferta neta:

$$
\sum_{j} x_{ij} - \sum_{j} x_{ji} = b_i \quad \text{para cada nodo } i.
$$

Es la misma ecuación del transbordo del [capítulo 7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html). La matriz de esas ecuaciones es la de incidencia nodo-arco, que ese capítulo demostró totalmente unimodular: con capacidades y ofertas enteras, los vértices del poliedro tienen flujos enteros. Esa es la razón de fondo de que todo lo que sigue dé camiones y palés completos.

El mapa de la ciudad (el de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html)) es la red del capítulo. Las capacidades, en camiones por hora y en cada sentido, son:

| Avenida | Cap. | Avenida | Cap. | Avenida | Cap. |
|---|---|---|---|---|---|
| Centro–Puerto | 12 | Puerto–Bellavista | 6 | El Prado–Los Cedros | 10 |
| Centro–Mirador | 8 | Mirador–La Vega | 6 | San Rafael–Los Cedros | 7 |
| Centro–La Vega | 10 | La Vega–El Prado | 8 | San Rafael–Bellavista | 8 |
| Centro–El Prado | 9 | La Vega–San Rafael | 5 | Los Cedros–Bellavista | 4 |
| Puerto–Mirador | 7 | Mirador–San Rafael | 3 |  |  |

*Diagrama: **La red de flujo de la distribuidora.** Ocho barrios, catorce avenidas y su capacidad en camiones por hora en cada sentido; el grosor de la línea es proporcional a ella. Puerto es la fuente (*source*, de donde sale el flujo; verde) y Los Cedros, el sumidero (*sink*, donde llega; rosa). Los tres problemas del capítulo viven sobre este mapa.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-1))

## Ruta más corta como programa lineal; Dijkstra y Bellman-Ford están en Algoritmos

La pregunta más simple sobre la red es por dónde ir. Con un solo camión que sale de Puerto y llega a Los Cedros, la oferta neta es $b_{\text{Puerto}} = +1$, $b_{\text{Los Cedros}} = -1$ y cero en los demás nodos, sin capacidades. Minimizar el costo de ese camión es el **problema de la ruta más corta** (*shortest path problem*):

$$
\min \sum_{(i,j)} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} - \sum_{j} x_{ji} = b_i,\quad x \ge 0.
$$

Por la unimodularidad total, el óptimo es un vértice entero, es decir, ceros y unos, y un vértice así es un camino: los arcos que llevan flujo 1. Con las avenidas en kilómetros, el óptimo es de **11 km**: Puerto–Centro–El Prado–Los Cedros ($3 + 5 + 3$), que es el recorrido que sale en el mapa. El dual del capítulo 4 da una lectura de oro. Tiene una variable $\pi_i$ por nodo, un **potencial** (*potential*):

$$
\max\ \pi_{\text{Los Cedros}} - \pi_{\text{Puerto}} \quad \text{s.a.} \quad \pi_j - \pi_i \le c_{ij}\ \text{ para cada arco } (i,j).
$$

Con $\pi_{\text{Puerto}} = 0$, $\pi_i$ es la distancia más corta de Puerto a $i$: la restricción es la **desigualdad triangular** (llegar a $j$ por $i$ no puede ser más corto que la distancia a $j$), y los arcos del camino óptimo cumplen la igualdad, por holgura complementaria. Lo que hacen los algoritmos de caminos mínimos es construir ese vector $\pi$.

*Diagrama: **La ruta más corta de Puerto a Los Cedros.** Cada avenida con sus kilómetros; en rosa, Puerto–Centro–El Prado–Los Cedros, 11 km. Junto a cada barrio, $\pi$: su distancia más corta desde Puerto (Centro 3, Mirador 4, Bellavista 6, La Vega 7, El Prado 8, San Rafael 8, Los Cedros 11). Son las variables del programa dual.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-2))

¿Para qué plantear como programa lineal lo que Dijkstra resuelve en un instante? **[Dijkstra](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html)** (1959) y **Bellman-Ford** (que también se explica en ese capítulo de Algoritmos, y que acepta arcos negativos) son más rápidos que cualquier solucionador general y son lo que se usa cuando solo se necesita la ruta. El valor del modelo lineal está en lo que se le puede agregar: si el camión tiene que pasar por un barrio, si el viaje no puede superar un tiempo, o si se reparten muchos camiones a la vez y las avenidas tienen capacidad, el modelo crece con filas nuevas y Dijkstra ya no sirve. La ruta más corta es el caso simple del que parten los demás.

### Práctica (en la terminal): La ruta más corta como programa lineal, con PuLP y HiGHS, y sus precios duales

Vas a resolver la ruta de Puerto a Los Cedros con un programa lineal y a compararla con Dijkstra. Solo calcula. Si no hiciste el capítulo 7, crea la carpeta de trabajo; si ya la tienes, entra y activa el entorno.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pulp highspy scipy networkx numpy

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pulp highspy scipy networkx numpy
```

Guarda este programa como `ruta_corta.py`:

```
import networkx as nx
import pulp

km = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6,
      ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2,
      ("E", "B"): 6, ("M", "R"): 7}
arcos = {}
for (a, b), k in km.items():            # cada avenida son dos arcos, uno por sentido
    arcos[a, b] = k
    arcos[b, a] = k

# programa lineal: mandar UN camión de Puerto (P) a Los Cedros (E)
prob = pulp.LpProblem("ruta_mas_corta", pulp.LpMinimize)
x = {k: prob.add_variable(f"x_{k[0]}_{k[1]}", lowBound=0) for k in arcos}
prob += pulp.lpSum(arcos[k] * x[k] for k in arcos)
for n in "CPMVDREB":
    b = 1 if n == "P" else (-1 if n == "E" else 0)          # sale - entra = b
    prob += (pulp.lpSum(x[k] for k in x if k[0] == n) - pulp.lpSum(x[k] for k in x if k[1] == n) == b), f"balance_{n}"

res = prob.solve(pulp.HiGHS(msg=False))
print(res.status.name, "| km:", pulp.value(prob.objective))
print("arcos con flujo:", {k: v.value() for k, v in x.items() if v.value() > 1e-9})
print("precios duales de los nodos de la ruta:", {n: prob.get_constraint_by_name(f"balance_{n}").pi for n in "PCDE"})

# la misma pregunta con Dijkstra (que está en el curso de Algoritmos)
g = nx.Graph()
g.add_weighted_edges_from((a, b, k) for (a, b), k in km.items())
print("Dijkstra:", nx.dijkstra_path(g, "P", "E"), nx.dijkstra_path_length(g, "P", "E"), "km")
```

```
# Windows, macOS y Linux
python ruta_corta.py
```

1. Compara los tres arcos con flujo 1 y los kilómetros con los de la figura 2.
2. Resta las diferencias entre los precios duales de los nodos consecutivos de la ruta.
3. Cambia el costo de la avenida El Prado–Los Cedros de 3 a 6 en `km` y vuelve a correr: ¿qué ruta aparece y cuántos kilómetros mide?

**Qué observar:** el programa lineal da 11 km, con flujo 1 exactamente en los tres arcos de la ruta, y coincide con Dijkstra, sin haber declarado ninguna variable entera. Las diferencias entre los precios de nodos consecutivos son 3, 5 y 3, los kilómetros de cada avenida: los potenciales miden distancias, como dice el dual. Con El Prado–Los Cedros a 6 km, la ruta pasa a ser Puerto–Bellavista–Los Cedros, de 12 km (6 + 6), y es la única más corta: tanto el programa lineal como Dijkstra la devuelven. Los precios de los nodos fuera de la ruta no son únicos y pueden variar entre versiones.

## Flujo máximo y el teorema de flujo máximo y corte mínimo (con demostración)

Ahora la pregunta es de capacidad: ¿cuántos camiones por hora pueden ir de Puerto a Los Cedros si cada avenida solo deja pasar su capacidad? Un **flujo factible** (*feasible flow*) de la **fuente** $s$ (Puerto) al **sumidero** $t$ (Los Cedros) cumple $0 \le x_{ij} \le k_{ij}$ y la conservación en todos los nodos menos $s$ y $t$. Su **valor** $|x|$ es lo que sale neto de $s$:

$$
|x| = \sum_j x_{sj} - \sum_j x_{js}.
$$

El **problema de flujo máximo** (*maximum flow problem*) es el programa lineal $\max |x|$ sobre esos flujos. Para acotar el valor de cualquier flujo, se mira un conjunto de avenidas que separe la fuente del sumidero. Un **corte** (*cut*) es una partición de los nodos en dos conjuntos, $S$ con la fuente y $T$ con el sumidero. Su **capacidad** es la suma de las capacidades de los arcos que van de $S$ a $T$:

$$
k(S, T) = \sum_{i \in S,\ j \in T} k_{ij}.
$$

Si se cierran esos arcos, no se puede ir de $s$ a $t$: es un cuello de botella, como la sección más angosta de una carretera de varios tramos.

**Teorema 8.1** (un flujo nunca supera a un corte). Para cualquier flujo factible $x$ y cualquier corte $(S, T)$, $|x| \le k(S, T)$.

**Demostración · [Teorema 8.1](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#c8-debil).** Se suman las ecuaciones de conservación de todos los nodos de $S$: solo la fuente tiene oferta neta, así que la suma da $|x|$. En la suma, el flujo de un arco con ambos extremos en $S$ aparece una vez sumando y una restando, y se cancela. Queda $|x| = \sum_{i \in S, j \in T} x_{ij} - \sum_{j \in T, i \in S} x_{ji}$. El primer término es a lo sumo $k(S,T)$, porque $x_{ij} \le k_{ij}$; el segundo no es negativo. Entonces $|x| \le k(S,T)$. $\blacksquare$

∎

Dos cosas siguen de aquí. Un solo corte de capacidad pequeña basta para dar una cota de cualquier flujo. Y si algún día un flujo y un corte coinciden, el flujo es máximo y el corte es mínimo, sin más trámite. El teorema central dice que siempre coinciden. Hace falta una pieza más: la **red residual** (*residual network*), que dice qué se puede todavía hacer con un flujo dado. Por cada arco $(i,j)$ con flujo $x_{ij}$, la red residual tiene un arco **hacia delante** $i \to j$ con capacidad residual $k_{ij} - x_{ij}$ (lo que todavía cabe) y un arco **hacia atrás** $j \to i$ con capacidad residual $x_{ij}$ (lo que se puede deshacer). Un **camino de aumento** (*augmenting path*) es un camino de $s$ a $t$ por arcos de capacidad residual positiva.

*Diagrama: **La red residual de un arco.** Un arco de capacidad 12 con flujo 9 (izquierda) se vuelve, en la red residual (derecha), un arco hacia delante de capacidad 3 y uno hacia atrás de capacidad 9. Mandar flujo por el de atrás es cancelar flujo que ya se mandó.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-3))

**Teorema 8.2** (flujo máximo y corte mínimo (Ford y Fulkerson, 1956)). En toda red con capacidades, el valor del flujo máximo es igual a la capacidad del corte mínimo:

$$
\max_x |x| = \min_{(S,T)} k(S,T).
$$

Además, si las capacidades son enteras, hay un flujo máximo de flujos enteros.

El resultado se publicó en 1956 y lo demostraron, casi a la vez, Lester Ford y Delbert Fulkerson y, por su cuenta, Peter Elias, Amiel Feinstein y Claude Shannon. El problema nació de un estudio de RAND (*Research and Development*, una organización de investigación de Estados Unidos) de 1955 sobre la capacidad de la red ferroviaria de la Unión Soviética y Europa del Este.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#c8-maxflow-mincut).** **El flujo máximo existe.** El flujo cero es factible y el valor está acotado por la capacidad de cualquier corte, así que el programa lineal tiene óptimo. Sea $x$ un flujo máximo.

**Un camino de aumento contradice el máximo.** Si hubiera un camino de aumento en la red residual de $x$, con cuello de botella $\delta > 0$, se sumaría $\delta$ en los arcos hacia delante del camino y se restaría en los arcos de vuelta. La conservación se mantiene en cada nodo intermedio (lo que entra aumenta lo mismo que lo que sale), se respetan $0 \le x \le k$ por la definición de capacidad residual y el valor sube $\delta$: $x$ no sería máximo. Luego en la red residual de $x$ no hay camino de $s$ a $t$.

**El corte.** Sea $S$ el conjunto de nodos que se alcanzan desde $s$ por arcos residuales y $T$ el resto. Contiene a $s$, y no a $t$ por el párrafo anterior. Para un arco $(i,j)$ con $i \in S$ y $j \in T$: si $x_{ij} < k_{ij}$, habría un arco residual hacia delante de $i$ a $j$ y $j$ estaría en $S$; luego $x_{ij} = k_{ij}$. Para un arco $(j,i)$ con $j \in T$ e $i \in S$: si $x_{ji} > 0$, habría un arco residual hacia atrás de $i$ a $j$, y de nuevo $j \in S$; luego $x_{ji} = 0$. Con la identidad de la demostración anterior,

$$
|x| = \sum_{i \in S,\, j \in T} x_{ij} - \sum_{j \in T,\, i \in S} x_{ji} = \sum_{i \in S,\, j \in T} k_{ij} - 0 = k(S, T).
$$

Un flujo y un corte de igual valor: por el teorema anterior, el corte es mínimo y la igualdad queda demostrada.

**Enteros.** Con capacidades enteras, la red residual tiene capacidades enteras, y cada aumento suma un entero; la matriz de incidencia es totalmente unimodular ([capítulo 7](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html)), y por eso hay un óptimo entero. $\blacksquare$

∎

Dicho de otro modo, el corte mínimo es el dual del flujo máximo: la **dualidad fuerte** del [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html), vista en una red. El flujo máximo es el primal; los cortes, el dual; y no hay brecha entre ellos.

En la ciudad: el flujo máximo de Puerto a Los Cedros es **21 camiones por hora**, y el corte mínimo es el conjunto de las tres avenidas que llegan a Los Cedros: El Prado–Los Cedros (10), San Rafael–Los Cedros (7) y Los Cedros–Bellavista (4), de capacidad $10 + 7 + 4 = 21$. Todo lo que quiera llegar a ese barrio tiene que pasar por ellas. Los otros cortes cuestan más: aislar a Puerto cuesta $12 + 7 + 6 = 25$, y el corte que deja a {Puerto, Centro, Mirador, La Vega, El Prado} de un lado cuesta 24. Un cuello de botella no tiene por qué ser un arco: puede ser un conjunto, y el teorema dice cuál.

*Diagrama: **Flujo máximo = corte mínimo = 21 camiones por hora.** El flujo de cada avenida sobre su capacidad. En rosa, las avenidas llenas; las tres que entran a Los Cedros forman el corte mínimo, marcado con el círculo punteado: $10 + 7 + 4 = 21$. Puerto–Mirador lleva 3 de 7 y Centro–Mirador no se usa.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-4))

## Ford-Fulkerson y caminos de aumento; las variantes eficientes están en Algoritmos avanzados

La demostración del teorema es también un algoritmo. El **método de Ford y Fulkerson** (*Ford-Fulkerson method*) dice: parte del flujo cero; mientras haya un camino de aumento en la red residual, manda por él su cuello de botella; cuando no haya, el flujo es máximo, y los nodos que todavía se alcanzan desde $s$ son el lado $S$ del corte mínimo. Con capacidades enteras cada aumento suma al menos 1, así que termina en a lo sumo $|x^{*}|$ pasos, el valor del flujo máximo. Elegir caminos al azar puede ser lento, y con capacidades irracionales el método puede ni terminar.

La elección clásica es la de **Edmonds y Karp** (1972): usar siempre el camino de aumento con menos arcos, que se encuentra con una búsqueda en anchura (*breadth-first search*: explorar primero los vecinos, luego los vecinos de estos). Así los aumentos son a lo sumo $O(|N|\,|A|)$ y el método es $O(|N|\,|A|^2)$ en total, sin importar las capacidades. Así queda en la ciudad, con los vecinos en el orden Centro, Puerto, Mirador, La Vega, El Prado, San Rafael, Los Cedros y Bellavista: seis caminos de aumento.

| Paso | Camino de aumento | Cuello de botella | Flujo acumulado |
|---|---|---|---|
| 1 | Puerto–Bellavista–Los Cedros | 4 | 4 |
| 2 | Puerto–Centro–El Prado–Los Cedros | 9 | 13 |
| 3 | Puerto–Mirador–San Rafael–Los Cedros | 3 | 16 |
| 4 | Puerto–Bellavista–San Rafael–Los Cedros | 2 | 18 |
| 5 | Puerto–Centro–La Vega–El Prado–Los Cedros | 1 | 19 |
| 6 | Puerto–Centro–La Vega–San Rafael–Los Cedros | 2 | 21 |

Después del sexto camino, desde Puerto solo se alcanza a {Puerto, Centro, Mirador, La Vega, El Prado, San Rafael, Bellavista}. Los Cedros queda fuera: ese es el corte. Los flujos de las avenidas no son únicos (otro orden de caminos da otro reparto) pero el valor, 21, y el corte mínimo sí lo son.

*Diagrama: **Ford-Fulkerson con caminos más cortos.** Cada fila es un camino de aumento con su cuello de botella y la barra del flujo acumulado, hasta 21. Después del sexto, no queda camino en la red residual.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-5))

En esta ciudad el método nunca necesita cancelar flujo: todos los caminos usan solo arcos hacia delante. El arco hacia atrás se vuelve imprescindible en redes donde un camino codicioso bloquea a otro. El ejemplo mínimo: cuatro nodos $s, a, b, t$ con arcos $s \to a$, $s \to b$, $a \to b$, $a \to t$ y $b \to t$, todos de capacidad 1. Si el primer camino es $s \to a \to b \to t$, el flujo vale 1 y todo parece lleno, pero el máximo es 2: el segundo camino de aumento es $s \to b \to a \to t$, que recorre $b \to a$, el arco hacia atrás de $a \to b$, y lo cancela.

Las variantes eficientes (Dinic, 1970; empuje y reetiquetado, de Goldberg y Tarjan, 1988; los métodos con escalamiento de capacidades) y los flujos con garantías mejores son tema de [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html). Los solucionadores lineales no las usan: para ellos el flujo máximo es un programa lineal más, y por eso las bibliotecas de grafos suelen ser más rápidas.

> **Laboratorio interactivo: Flujo máximo en la red de carreteras de la distribuidora: mira los caminos de aumento y el corte mínimo que aparece al final**
>
> Avanza camino por camino: el primero es Puerto–Bellavista–Los Cedros con 4, y a los seis pasos el flujo es 21 y el corte son las tres avenidas que llegan a Los Cedros. Cambia la capacidad de El Prado–Los Cedros: de 10 a 14 el flujo sube de 21 a 25, y con 14 hay dos cortes empatados de 25: Los Cedros (4 + 14 + 7) y Puerto (12 + 7 + 6), el que dibuja el laboratorio. Desde 15 el cuello de botella es solo Puerto y subir más la capacidad ya no ayuda. Prueba también bajar Puerto–Bellavista a 2 y mira qué cambia.
>
> Puerto es la fuente y Los Cedros el sumidero. Cada avenida son dos arcos con la misma capacidad. Cada paso busca por anchura el camino de aumento con menos avenidas (Edmonds-Karp) y manda por él el cuello de botella. Con los datos del curso son seis caminos y 21 camiones por hora; al final, los nodos que todavía se alcanzan desde Puerto (azules) quedan de un lado del corte, y las avenidas marcadas en naranja cruzan el corte y están llenas. Cambia la capacidad de una avenida para ver cuándo el cuello de botella se mueve.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-lab-1

### Práctica (en la terminal): Flujo máximo y corte mínimo con NetworkX y con un programa lineal

Vas a calcular el flujo máximo de la ciudad de dos maneras y a leer el corte. Usa el entorno virtual de la práctica anterior (activado con el mismo comando). Solo calcula.

Guarda este programa como `flujo_maximo.py`:

```
import networkx as nx
import pulp

# capacidad en camiones por hora, igual en cada sentido
cap = {("C", "P"): 12, ("C", "M"): 8, ("C", "V"): 10, ("C", "D"): 9, ("P", "M"): 7, ("P", "B"): 6,
       ("M", "V"): 6, ("V", "D"): 8, ("V", "R"): 5, ("D", "E"): 10, ("R", "E"): 7, ("R", "B"): 8,
       ("E", "B"): 4, ("M", "R"): 3}
arcos = {}
for (a, b), k in cap.items():
    arcos[a, b] = k
    arcos[b, a] = k

origen, destino = "P", "E"              # Puerto y Los Cedros

# 1. networkx: flujo máximo y corte mínimo del origen al destino
red = nx.DiGraph()
for (a, b), k in arcos.items():
    red.add_edge(a, b, capacity=k)
valor, flujo = nx.maximum_flow(red, origen, destino)
corte, (lado_s, lado_t) = nx.minimum_cut(red, origen, destino)
print("networkx: flujo máximo =", valor, "| corte mínimo =", corte)
print("lado del origen:", sorted(lado_s), "| lado del destino:", sorted(lado_t))
print("arcos del corte:", sorted((u, v, arcos[u, v]) for (u, v) in arcos if u in lado_s and v in lado_t))

# 2. el mismo problema como programa lineal con PuLP 4 y HiGHS
prob = pulp.LpProblem("flujo_maximo", pulp.LpMaximize)
f = {k: prob.add_variable(f"f_{k[0]}_{k[1]}", lowBound=0, upBound=cap_k) for k, cap_k in arcos.items()}
prob += pulp.lpSum(f[origen, v] for (u, v) in arcos if u == origen) - pulp.lpSum(f[v, origen] for (v, u) in arcos if u == origen)
for n in "CPMVDREB":                    # conservación en todos los nodos menos origen y destino
    if n in (origen, destino):
        continue
    prob += (pulp.lpSum(f[u, v] for (u, v) in arcos if v == n) ==
             pulp.lpSum(f[u, v] for (u, v) in arcos if u == n)), f"conservacion_{n}"
res = prob.solve(pulp.HiGHS(msg=False))
print("PuLP + HiGHS:", res.status.name, "| flujo máximo =", pulp.value(prob.objective))
print("flujo que llega al destino por cada avenida:", {u: f[u, destino].value() for (u, v) in arcos if v == destino})
```

```
# Windows, macOS y Linux
python flujo_maximo.py
```

1. Compara el valor y el corte con la figura 4.
2. Cambia la capacidad `("D", "E"): 10` por 14 y vuelve a correr: mira el valor y el corte. Luego prueba con 15.
3. Deja `("D", "E")` en 10 y cambia el destino: `origen, destino = "P", "B"` (de Puerto a Bellavista). Mira el valor y el corte.

**Qué observar:** los dos métodos dan 21 y el corte mínimo, `['B', 'C', 'D', 'M', 'P', 'R', 'V']` contra `['E']`, tiene exactamente las tres avenidas D–E 10, R–E 7 y B–E 4. En el programa lineal, los tres arcos hacia Los Cedros llevan 10, 7 y 4: están llenos, que es lo que dice la holgura complementaria. Con D–E en 14, el flujo sube a 25 y hay dos cortes de 25, el de Los Cedros (4 + 14 + 7) y el de Puerto (12 + 7 + 6): NetworkX devuelve el de Los Cedros, lado `['E']`. Con 15 el corte de Los Cedros cuesta 26 y el único mínimo es el de Puerto (lado `['P']`): el cuello de botella se trasladó. Con destino `"B"` el flujo máximo es 18 y el corte, `['B']` contra el resto, son las tres avenidas que llegan a Bellavista (4, 6 y 8): lo que se cambia al mover el destino es dónde está el cuello de botella.

## Flujo de costo mínimo: el modelo que contiene a todos los demás

Hay una pregunta que junta las dos anteriores: ¿cuál es la forma más barata de mover una cantidad dada por una red con capacidades? Es el **problema de flujo de costo mínimo** (*minimum-cost flow problem*), el programa lineal que se anunció al inicio del capítulo:

$$
\min \sum_{(i,j)} c_{ij}\,x_{ij} \quad \text{s.a.} \quad \sum_{j} x_{ij} - \sum_{j} x_{ji} = b_i,\quad 0 \le x_{ij} \le k_{ij}.
$$

Tiene costos, capacidades y ofertas netas, y cada problema de redes anterior es un caso particular.

| Problema | Cómo se escribe como flujo de costo mínimo |
|---|---|
| Ruta más corta | $b_s = +1$, $b_t = -1$, sin capacidades |
| Flujo máximo | costo 0 en las avenidas y un arco extra $t \to s$ de costo $-1$ y sin tope: el flujo que circula por él es el valor |
| Transporte | nodos de oferta y de demanda, un arco por ruta, sin capacidades |
| Asignación | transporte con todas las ofertas y demandas iguales a 1 |
| Transbordo | la red completa, con nodos de paso de $b = 0$ |

*Diagrama: **Un solo modelo.** El flujo de costo mínimo, con capacidades, costos y ofertas netas, contiene a la ruta más corta, el flujo máximo, el transporte, la asignación y el transbordo. En la ciudad: 11 km, 21 camiones por hora, 674 USD por día, 32 horas, 674 y, con capacidades, 722.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-6))

Por eso un solucionador de flujo de costo mínimo (el **símplex de redes**, *network simplex*, que mencionó el capítulo 7) resuelve todos con el mismo código. Y por la unimodularidad total, con capacidades y ofertas enteras el óptimo es entero.

Falta lo que ningún caso anterior capturaba: las avenidas **limitadas** y el transporte juntos. En la distribuidora, la capacidad de cada avenida en palés por día es tres veces la de camiones por hora de la tabla de arriba (el plan de camiones del [capítulo 1](https://aaramirez.github.io/investigacion-de-operaciones/01-modelar-decisiones.html) supone unos pocos viajes de unos pocos palés), y cada palé cuesta 2 USD por kilómetro de avenida que recorre. Las ofertas netas son: Puerto $+46$ (ofrece 60 y su barrio pide 14), La Vega $+36$ y Bellavista $+22$; los demás nodos piden Centro 30, Mirador 21, El Prado 21, San Rafael 14 y Los Cedros 18. Suman cero. El óptimo es **722 USD por día**, 48 más que los 674 del transporte sin capacidades:

- Puerto manda 30 a Centro y 16 a Mirador.
- La Vega manda 5 a Mirador, 24 a El Prado (la avenida llena) y 7 a San Rafael.
- Bellavista manda 10 a San Rafael y 12 a Los Cedros (la avenida llena).
- El Prado y San Rafael completan Los Cedros con 3 cada uno.

El plan sin capacidades mandaba 31 palés por La Vega–El Prado y 8 de Bellavista a Los Cedros. Con las capacidades, ni cabe lo uno ni lo otro: las avenidas llenas desvían carga por rutas más largas, y esos 48 USD por día son lo que cuesta el límite. Además, tienen precio: la holgura complementaria dice que solo las avenidas llenas lo tienen. Un palé por día más de capacidad en La Vega–El Prado ahorra 8 USD por día; en Los Cedros–Bellavista, 2; en las demás, nada. Es el **precio sombra** del [capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html), ahora de una avenida, y vale hasta que otra avenida se llene.

*Diagrama: **El flujo de costo mínimo de la distribuidora.** Palés por día sobre capacidad en cada avenida. En rosa las dos avenidas llenas, La Vega–El Prado (24 de 24) y Los Cedros–Bellavista (12 de 12); en azul, las que llevan flujo; punteadas, las que no se usan. Cuesta 722 USD por día, contra 674 sin capacidades.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-diagrama-7))

Cerrar una avenida es quitar su arco, y el modelo responde cuánto cuesta. Algunas no importan, otras duelen mucho, y una hace el problema imposible:

| Avenida cerrada | Costo (USD por día) | Diferencia |
|---|---|---|
| ninguna | 722 | 0 |
| Centro–Mirador, Centro–La Vega, Centro–El Prado, Puerto–Bellavista, Mirador–San Rafael | 722 | 0 |
| Los Cedros–San Rafael | 728 | +6 |
| Mirador–La Vega | 742 | +20 |
| La Vega–San Rafael, El Prado–Los Cedros, Los Cedros–Bellavista | 746 | +24 |
| Puerto–Mirador | 818 | +96 |
| San Rafael–Bellavista | 928 | +206 |
| La Vega–El Prado | 1.016 | +294 |
| Centro–Puerto | infactible |  |

Cerrar Centro–Puerto es imposible por un argumento de corte: Puerto tiene que sacar 46 palés netos, y por sus otras dos avenidas, Puerto–Mirador (21) y Puerto–Bellavista (18), solo caben 39. Es el teorema del flujo máximo de la sección anterior, ahora con costos: un corte con menos capacidad que la oferta deja el problema sin solución.

> **Laboratorio interactivo: Cierra una carretera o cambia una capacidad y mira cómo se reorganiza el flujo de costo mínimo**
>
> Con los datos del curso el costo es 722 USD por día. Cierra La Vega–El Prado y sube a 1.016; cierra San Rafael–Bellavista y sube a 928; cierra Centro–Puerto y el modelo dice que es infactible. Mueve la capacidad de 3 a 4 palés por camión-hora y mira cómo el costo baja a 674, el del transporte sin límites, cuando ninguna avenida se llena.
>
> Con los datos del curso el plan cuesta 722 USD por día (674 si las avenidas no tuvieran límite). Cierra La Vega–El Prado y sube a 1.016; cierra San Rafael–Bellavista, 928; Puerto–Mirador, 818; Centro–Puerto deja a Puerto sin salida suficiente y el problema es infactible. Las demás avenidas casi no importan: hay rutas alternas. Cada avenida son dos arcos, uno por sentido, con la misma capacidad. Rojo: avenida llena (flujo = capacidad). Azul: con flujo. Gris: sin uso.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html#08-lab-2

### Práctica (en la terminal): El flujo de costo mínimo de la distribuidora y el cierre de cada avenida

Vas a resolver el flujo de costo mínimo con PuLP y HiGHS, y a repetirlo cerrando cada avenida con NetworkX. Usa el entorno virtual de las prácticas anteriores. Solo calcula.

Guarda este programa como `costo_minimo.py`:

```
import networkx as nx
import pulp

km = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6,
      ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2,
      ("E", "B"): 6, ("M", "R"): 7}
camiones = {("C", "P"): 12, ("C", "M"): 8, ("C", "V"): 10, ("C", "D"): 9, ("P", "M"): 7, ("P", "B"): 6,
            ("M", "V"): 6, ("V", "D"): 8, ("V", "R"): 5, ("D", "E"): 10, ("R", "E"): 7, ("R", "B"): 8,
            ("E", "B"): 4, ("M", "R"): 3}
oferta = {"P": 60, "V": 50, "B": 40}
demanda = {"C": 30, "P": 14, "M": 21, "V": 14, "D": 21, "R": 14, "E": 18, "B": 18}
neto = {n: oferta.get(n, 0) - demanda[n] for n in demanda}          # > 0: sobra; < 0: falta

def arcos(cerrada=None):
    """Cada avenida son dos arcos; capacidad = 3 palés/día por camión/hora; costo = 2 USD por km."""
    return {(u, v): (3 * camiones[a, b], 2 * km[a, b])
            for (a, b) in km if (a, b) != cerrada for (u, v) in ((a, b), (b, a))}

# 1. PuLP 4 con HiGHS: sale - entra = oferta neta, 0 <= x <= capacidad
prob = pulp.LpProblem("costo_minimo", pulp.LpMinimize)
x = {k: prob.add_variable(f"x_{k[0]}_{k[1]}", lowBound=0, upBound=c) for k, (c, _) in arcos().items()}
prob += pulp.lpSum(costo * x[k] for k, (_, costo) in arcos().items())
for n in demanda:
    prob += (pulp.lpSum(x[k] for k in x if k[0] == n) - pulp.lpSum(x[k] for k in x if k[1] == n)
             == neto[n]), f"balance_{n}"
res = prob.solve(pulp.HiGHS(msg=False))
print("PuLP + HiGHS:", res.status.name, "| costo mínimo =", pulp.value(prob.objective), "USD/día")
print({k: v.value() for k, v in x.items() if v.value() > 1e-9})

# 2. cerrar cada avenida, una por una, con networkx
def costo_con(cerrada):
    g = nx.DiGraph()
    for (u, v), (c, costo) in arcos(cerrada).items():
        g.add_edge(u, v, capacity=c, weight=costo)
    for n, b in neto.items():
        g.nodes[n]["demand"] = -b                                   # networkx: demand > 0 es lo que falta
    return nx.network_simplex(g)[0]

for a in km:
    try:
        print(f"cerrada {a[0]}-{a[1]}: {costo_con(a)} USD/día")
    except nx.NetworkXUnfeasible:
        print(f"cerrada {a[0]}-{a[1]}: infactible")
```

```
# Windows, macOS y Linux
python costo_minimo.py
```

1. Compara el costo y los nueve arcos con flujo con la figura 7 de esta sección.
2. Cambia `3 * camiones[a, b]` por `4 * camiones[a, b]` en `arcos` y mira cuánto baja el costo.
3. En la parte 1, sube la capacidad de `("V", "D")` en uno (`3 * camiones[a, b] + 1` solo para esa avenida) y compara el costo: ¿cuánto vale ese palé más?

**Qué observar:** el costo mínimo es 722 USD por día, con nueve avenidas en uso y dos llenas (La Vega–El Prado, 24, y Bellavista–Los Cedros, 12). La lista de cierres tiene los mismos valores de la tabla: 1.016 para La Vega–El Prado, 928 para San Rafael–Bellavista, 818 para Puerto–Mirador e infactible para Centro–Puerto. Con capacidad 4 en lugar de 3, el costo baja a 674: sin avenidas llenas, el modelo es el del transporte. Con un palé más en La Vega–El Prado, el costo baja 8.

## Árbol de expansión mínima y el problema del agente viajero como puente a la parte 4

Otras dos preguntas sobre la misma red cierran el capítulo. No son flujos, y por eso son un puente. La primera: ¿cuánta fibra, o cuántas avenidas de lanzadera, hacen falta como mínimo para que todos los barrios queden conectados? El **árbol de expansión mínima** (*minimum spanning tree*) conecta los $n$ nodos con $n - 1$ arcos de menor largo total, y en Ciudad Ejemplo son 7 avenidas y **19 km**: Centro–Mirador (2), La Vega–El Prado (2), San Rafael–Bellavista (2), Centro–Puerto (3), Mirador–La Vega (3), El Prado–Los Cedros (3) y La Vega–San Rafael (4). Los algoritmos de **Kruskal** y **Prim**, voraces y rápidos, están en [Árboles generadores](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html) de Algoritmos. Aquí solo sirve como contraste: es un problema de redes que se resuelve con un algoritmo voraz y no con un programa lineal, y de los pocos de esta parte que no son un flujo.

La segunda es el **problema del agente viajero** (*traveling salesman problem*, TSP): visitar cada barrio una sola vez, volviendo al inicio, con el menor recorrido. En la ciudad, el mejor circuito tiene 26 km: Centro–Puerto–Bellavista–San Rafael–Los Cedros–El Prado–La Vega–Mirador–Centro. Se parece mucho a la asignación: en lugar de «a cada chofer una ruta», «a cada barrio un siguiente», con exactamente un siguiente y un anterior por barrio. Si se resuelve esa asignación con las distancias entre barrios (con la diagonal prohibida), el método húngaro da una cota inferior de **22 km**, y la solución no es un circuito sino cuatro vueltas de ida y vuelta: Centro–Puerto, Mirador–La Vega, El Prado–Los Cedros y San Rafael–Bellavista. Para convertirla en un recorrido hay que agregar restricciones que prohíban los subciclos, y con ellas la matriz deja de ser totalmente unimodular: hay que volver a la programación entera de los capítulos [5](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html) y [6](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html).

Las cotas se ordenan: el árbol de 19 km no supera al circuito, porque un circuito sin uno de sus arcos es un árbol; la asignación de 22 km tampoco, porque relaja el problema; y el óptimo es 26. Con ocho barrios hay $7!/2 = 2.520$ circuitos y se prueban todos en un instante; con las 20 tiendas de la distribuidora son $20!/2 \approx 1{,}2 \cdot 10^{18}$, y ahí se acaba la fuerza bruta: el agente viajero es NP-difícil (*NP-hard*: al menos tan difícil como los problemas NP-completos; ver [NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html)). La [ramificación y poda sobre la ciudad](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html) y las heurísticas del [capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) son los caminos que siguen.

## La idea clave

Un problema de redes se escribe con nodos, arcos, capacidades y la conservación del flujo en cada nodo, y todos son programas lineales de matriz totalmente unimodular: los flujos salen enteros. La **ruta más corta** (11 km de Puerto a Los Cedros) es un flujo de una unidad cuyo dual son las distancias. El **flujo máximo** (21 camiones por hora) es igual al **corte mínimo**: las tres avenidas que llegan a Los Cedros. El **flujo de costo mínimo** (722 USD por día con capacidades, contra 674 sin ellas) contiene a los anteriores y al transporte y la asignación. El cuello de botella de una red es lo que limita todo lo que pasa por ella, y el modelo lo muestra: flujo máximo es igual a corte mínimo.

## Pruébate

### Pruébate

- **¿Qué dice la ecuación de conservación en un nodo de paso, y qué en la fuente de una red de flujo máximo?**
  Respuesta: En un nodo de paso lo que entra es lo que sale. En la fuente sale más de lo que entra, y la diferencia es el valor del flujo.
- **Una red tiene un corte de capacidad 15 y un flujo de valor 12. ¿Se puede asegurar que el flujo es máximo? ¿Y si el flujo vale 15?**
  Respuesta: Con 12, no: solo se sabe que el máximo es a lo sumo 15. Con 15, sí: ningún flujo supera a ningún corte, así que ese flujo es máximo y ese corte, mínimo.
- **En la ciudad, ¿cuál es la capacidad del corte que aísla Puerto de todo lo demás y por qué no es el mínimo?**
  Respuesta: $12 + 7 + 6 = 25$ (Centro, Mirador y Bellavista). No es el mínimo porque el corte que aísla Los Cedros cuesta 21.
- **¿Qué es un arco hacia atrás de la red residual y para qué sirve?**
  Respuesta: Es el arco inverso de uno que lleva flujo, con capacidad igual a ese flujo. Mandar flujo por él cancela flujo mandado antes; permite corregir un camino codicioso.
- **¿Por qué la ruta más corta de Puerto a Los Cedros, formulada como programa lineal, no necesita variables enteras?**
  Respuesta: Porque la matriz de incidencia es totalmente unimodular y la oferta es entera: el vértice óptimo es entero, y es un camino de arcos con flujo 1.
- **Al cerrar la avenida Centro–Puerto, el flujo de costo mínimo es infactible. ¿Cómo se puede saber sin resolver nada?**
  Respuesta: Puerto tiene que sacar 46 palés netos y sus otras avenidas, Puerto–Mirador (21) y Puerto–Bellavista (18), solo dejan salir 39: hay un corte con menos capacidad que la oferta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Una circulación es un flujo con oferta neta cero en todos los nodos. Si cada arco tiene también una cota inferior de flujo, ¿qué dice la condición de Hoffman sobre cuándo existe una circulación factible?
   Pista: busca «Hoffman circulation theorem feasible circulation lower bounds».
2. ¿Cómo se usa el flujo máximo para resolver el emparejamiento máximo en grafos bipartitos y el problema de selección de proyectos?
   Pista: busca «bipartite matching max flow reduction» y «project selection problem min cut».
3. ¿Qué es el algoritmo de Dinic y por qué su complejidad es mejor que la de Edmonds y Karp?
   Pista: busca «Dinic's algorithm level graph blocking flow».
4. ¿Qué es el teorema de Menger y cómo se relaciona con el corte mínimo?
   Pista: busca «Menger's theorem edge-disjoint paths max flow».
5. En el símplex de redes, ¿cómo decide qué arco sale del árbol y cómo actualiza los potenciales sin recalcularlos todos?
   Pista: busca «network simplex tree update potentials strongly feasible basis».

## Para saber más

### Para saber más

- [Wikipedia, «Max-flow min-cut theorem»](https://en.wikipedia.org/wiki/Max-flow_min-cut_theorem) · el teorema, su historia y sus aplicaciones, en inglés
- [Wikipedia, «Minimum-cost flow problem»](https://en.wikipedia.org/wiki/Minimum-cost_flow_problem) · el modelo general y los algoritmos que lo resuelven, en inglés
- [Wikipedia, «Edmonds–Karp algorithm»](https://en.wikipedia.org/wiki/Edmonds%E2%80%93Karp_algorithm) · la elección del camino de aumento más corto y su análisis, en inglés
- [NetworkX, flujos de red](https://networkx.org/documentation/stable/reference/algorithms/flow.html) · las funciones de flujo máximo, corte mínimo y flujo de costo mínimo que usa la práctica, en inglés
- [Google OR-Tools, flujo máximo y de costo mínimo](https://developers.google.com/optimization/flow/maxflow) · ejemplos en Python con solucionadores de flujo, en inglés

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

---

# Heurísticas y metaheurísticas

*Con 20 tiendas hay más de un trillón de formas de ordenar el reparto, y revisarlas una por una tomaría décadas. Pero una regla de sentido común (ir siempre a la tienda más cercana) arma en un instante una ruta de 44,34 km, y mejorarla cruce por cruce la deja en 40,71 km, que resulta ser el óptimo. Este capítulo enseña a construir una buena ruta rápido y a mejorarla: heurísticas constructivas, búsqueda local con 2-opt, recocido simulado, búsqueda tabú y algoritmos genéticos, y cuándo conviene conformarse con una muy buena solución en vez de esperar la perfecta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html.

El material de Computación está en proceso de curado: puede tener errores.

## El agente viajero y el ruteo de vehículos (VRP): por qué no se resuelven por fuerza bruta

> **Imagínalo así.** Un repartidor sale del almacén con 20 paquetes y quiere el recorrido más corto. Puede mirar el mapa y decidir «voy a la más cercana, luego a la más cercana de esa, y así». No garantiza lo mejor, pero a las diez de la mañana ya salió. Una **heurística** (*heuristic*) es esa regla práctica: da una buena respuesta rápido, sin prometer que sea la mejor.

La distribuidora reparte a **20 tiendas** repartidas por los ocho barrios de Ciudad Ejemplo, siempre desde el Almacén Puerto. Cada tienda tiene sus coordenadas en kilómetros (están en la figura), y la distancia entre dos puntos es la línea recta. La pregunta de cada mañana: ¿en qué orden se visitan las tiendas para recorrer lo menos posible? Es el **agente viajero** (*traveling salesman problem*, TSP) del [capítulo 14 de Algoritmos](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html), que allí se resolvió en los ocho barrios con fuerza bruta, ramificación y poda y vecino más cercano. Aquí el problema crece a 20 paradas y esos métodos dejan de servir.

*Diagrama: **Las 20 tiendas y el almacén.** El mapa de Ciudad Ejemplo en kilómetros con las avenidas principales en gris, el Almacén Puerto en $(1{,}8;\ 1{,}4)$ y las tiendas agrupadas por barrio: Centro tiene 4, Mirador 3, El Prado 3 y los demás barrios 2. Abajo, el tamaño del problema: $20!/2$ recorridos distintos, es decir, $1.216.451.004.088.320.000$.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-1))

Con $n$ tiendas hay $n!$ órdenes de visita. Como el recorrido es un ciclo, y recorrerlo al revés da lo mismo, los recorridos distintos son $n!/2$. Para $n = 20$:

$$
\frac{20!}{2} = 1.216.451.004.088.320.000 \approx 1{,}2 \times 10^{18}.
$$

Un computador que revise mil millones de recorridos por segundo tardaría unos **38 años**. Con 21 tiendas serían 21 veces más. Ese crecimiento factorial no se arregla con un computador mejor; se arregla con otra idea. En el [capítulo 6, «Ramificación y acotamiento y planos de corte»](https://aaramirez.github.io/investigacion-de-operaciones/06-ramificacion-y-acotamiento.html) vimos cómo podar el árbol: sí funciona, pero con 20 puntos todavía es trabajo de solucionador (en el capítulo 14 se ve cuánto tarda). Y el problema real es más grande que el agente viajero.

El **ruteo de vehículos** (*vehicle routing problem*, VRP) agrega lo que tiene de verdad el reparto: varios camiones, cada uno con capacidad limitada, que salen del almacén y vuelven a él, y entre todos deben atender a cada tienda exactamente una vez. El agente viajero es el caso de un solo camión con capacidad infinita. Al agregar la capacidad, el problema es **NP-difícil** (*NP-hard*), igual que el agente viajero: no se conoce un algoritmo que lo resuelva siempre en tiempo polinomial, tema que se trata en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html), con la clase P y NP en el [capítulo 11](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html). Las empresas de reparto resuelven ese problema todos los días con cientos de paradas, y no esperan décadas ni la solución óptima: usan heurísticas.

Hay dos familias. Las **constructivas** (*construction heuristics*) arman una solución desde cero con una regla. Las de **mejora** (*improvement heuristics*) toman una solución y la modifican mientras así se vuelva mejor. Una **metaheurística** (*metaheuristic*) es un esquema general, no atado a un problema, que dirige a una heurística de mejora para que no se quede atascada. Este capítulo recorre las tres, en ese orden.

## Heurísticas constructivas: vecino más cercano, inserción y ahorros de Clarke y Wright

El **vecino más cercano** (*nearest neighbor*) sale del almacén y, desde donde está, va siempre a la tienda sin visitar que quede más cerca. Es la regla del repartidor de la analogía. En las 20 tiendas arma una ruta de **44,34 km**: empieza bien (Puerto, Mirador, San Rafael, Bellavista, Los Cedros, La Vega, Centro) y termina mal, porque la última tienda que queda es El Prado y el regreso al almacén es un tramo largo de 6,48 km.

La **inserción más barata** (*cheapest insertion*) arma el ciclo de otra manera: parte de un ciclo corto y, a cada paso, toma la tienda que menos alarga el ciclo y la mete entre las dos paradas donde cabe mejor. Da **42,32 km** en las mismas 20 tiendas: dos kilómetros mejor que el vecino más cercano, a cambio de revisar más posiciones.

*Diagrama: **La misma flota, dos rutas.** A la izquierda, la ruta del vecino más cercano: 44,34 km, con un regreso largo desde El Prado y varios cruces. A la derecha, esa misma ruta después de cinco inversiones de tramo (2-opt): 40,71 km, sin cruces. Los tramos nuevos van en verde. Una ruta óptima de puntos en el plano nunca se cruza a sí misma.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-2))

Ninguna de las dos reglas conoce el problema completo, y por eso se equivocan. Para el VRP, con camiones de capacidad limitada, la constructiva clásica es la de **ahorros de Clarke y Wright** (*Clarke-Wright savings*, 1964). Se parte del peor plan posible: un camión por tienda, de ida y vuelta al almacén. Después se pregunta qué pasa si dos tiendas $i$ y $j$ comparten camión, en vez de ir cada una por separado. Se ahorra un viaje de ida y uno de vuelta, y se agrega el tramo entre ambas:

$$
s_{ij} = d(0, i) + d(0, j) - d(i, j),
$$

con $0$ el almacén. Se ordenan todos los ahorros de mayor a menor y, en ese orden, se unen las rutas siempre que el camión resultante no pase de su capacidad.

*Diagrama: **Ahorros de Clarke y Wright.** A la izquierda, dos tiendas de Bellavista, B1 y B2, atendidas con dos viajes de ida y vuelta (dos veces 9,91 y dos veces 11,00 km) o con un viaje que pasa por las dos: el ahorro es $19{,}81$ km. A la derecha, los seis mayores ahorros de las 20 tiendas, que son los primeros pares que el método intenta unir.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-7))

Los mayores ahorros son de tiendas que están **lejos del almacén pero cerca entre sí**: B1 con B2 (19,81 km), E1 con E2 (19,04), R2 con B2 (15,62). Eso es lo que pide el sentido común: lo que se agrupa primero es lo que está en el mismo barrio lejano. Supongamos que cada tienda hace un pedido urgente de 2 palés (un supuesto de este capítulo, para tener una demanda concreta). Con camiones de **8 palés**, o sea 4 tiendas por ruta, el método arma el reparto en 5 rutas y 79,70 km. El óptimo exacto, calculado con un solucionador, es 79,56 km: el método de ahorros queda a **0,2 %** del óptimo. Con camiones de 5 palés (2 tiendas por ruta) da 131,23 km frente a 129,11 óptimos: 1,6 % de más.

*Diagrama: **Los ahorros de Clarke y Wright, paso a paso.** A la izquierda, el ciclo: partir de un camión por tienda, calcular y ordenar los ahorros, y para cada par comprobar si sus dos tiendas son extremos de rutas distintas y si la carga cabe en el camión; si es así se unen las rutas, y si no se salta el par. A la derecha, los siete primeros pares con camiones de 8 palés: cuatro uniones, tres saltos, y una ruta de cuatro tiendas que queda llena.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-9))

> **En la práctica.** **Dónde vive la idea.** Los solucionadores de ruteo de las empresas de reparto no esperan la solución óptima: parten de una solución constructiva y la mejoran con búsqueda local. El módulo de ruteo de OR-Tools (*Operations Research Tools*) de Google ofrece, entre otras estrategias de primera solución, la de ahorros (`SAVINGS`), y después aplica metaheurísticas como la búsqueda local guiada (*guided local search*, `GUIDED_LOCAL_SEARCH`), que castiga los tramos que aparecen en muchas soluciones para forzar rutas distintas. Se verá corriendo en la práctica que sigue.

### Práctica (en la terminal): Prepara el entorno y corre un reparto con camiones de capacidad limitada con OR-Tools

Vas a probar el módulo de ruteo de OR-Tools: arma una primera solución con los ahorros de Clarke y Wright y después la mejora con la búsqueda local guiada (*guided local search*), una metaheurística que se verá más abajo en el capítulo. Usa la carpeta `operaciones` del capítulo 5; si no la tienes, los comandos la crean. El programa solo calcula e imprime en pantalla.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force operaciones
cd operaciones
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install pulp highspy ortools

# macOS y Linux
mkdir -p operaciones
cd operaciones
python3 -m venv .venv
source .venv/bin/activate
pip install pulp highspy ortools
```

Guarda el programa como `vrp_ortools.py`. Las tiendas llevan el nombre de su barrio y un número (C por Centro, P por Puerto, M por Mirador, V por La Vega, D por El Prado, R por San Rafael, E por Los Cedros y B por Bellavista). Cada tienda recibe un pedido de 2 palés y los camiones tienen la capacidad que le pases.

```
"""Reparto con camiones de capacidad limitada (VRP) con el módulo de ruteo de OR-Tools.

Uso: python vrp_ortools.py [CAPACIDAD] [SEGUNDOS]     (por omisión, 8 palés y 5 segundos)
Cada tienda recibe un pedido urgente de 2 palés; los camiones salen y vuelven al Almacén Puerto.
"""
import math
import sys

from ortools.constraint_solver import pywrapcp, routing_enums_pb2

PUNTOS = [("Almacén", 1.8, 1.4),
          ("C1", 2.1, 4.2), ("C2", 3.2, 4.3), ("C3", 2.3, 5.2), ("C4", 3.1, 5.1), ("P1", 1.3, 1.0), ("P2", 2.4, 1.1),
          ("M1", 5.3, 2.2), ("M2", 6.4, 2.3), ("M3", 5.5, 3.2), ("V1", 5.3, 5.4), ("V2", 6.4, 5.5), ("D1", 2.9, 7.4),
          ("D2", 4.0, 7.5), ("D3", 3.1, 8.4), ("R1", 8.9, 3.8), ("R2", 10.0, 3.9), ("E1", 9.3, 7.4), ("E2", 10.4, 7.5),
          ("B1", 11.7, 1.0), ("B2", 12.8, 1.1)]
capacidad = int(sys.argv[1]) if len(sys.argv) > 1 else 8
segundos = int(sys.argv[2]) if len(sys.argv) > 2 else 5
PEDIDO = 2
camiones = len(PUNTOS) - 1                                   # de sobra: el modelo usa los que hagan falta
metros = [[round(1000 * math.dist(a[1:], b[1:])) for b in PUNTOS] for a in PUNTOS]   # enteros: milésimas de km

gestor = pywrapcp.RoutingIndexManager(len(PUNTOS), camiones, 0)
ruteo = pywrapcp.RoutingModel(gestor)
distancia = ruteo.RegisterTransitCallback(lambda i, j: metros[gestor.IndexToNode(i)][gestor.IndexToNode(j)])
ruteo.SetArcCostEvaluatorOfAllVehicles(distancia)
carga = ruteo.RegisterUnaryTransitCallback(lambda i: 0 if gestor.IndexToNode(i) == 0 else PEDIDO)
ruteo.AddDimensionWithVehicleCapacity(carga, 0, [capacidad] * camiones, True, "Carga")

parametros = pywrapcp.DefaultRoutingSearchParameters()
parametros.first_solution_strategy = routing_enums_pb2.FirstSolutionStrategy.SAVINGS          # ahorros de Clarke y Wright
inicial = ruteo.SolveWithParameters(parametros)
print(f"Ahorros (Clarke y Wright): {inicial.ObjectiveValue() / 1000:.2f} km")

parametros.local_search_metaheuristic = routing_enums_pb2.LocalSearchMetaheuristic.GUIDED_LOCAL_SEARCH
parametros.time_limit.seconds = segundos
solucion = ruteo.SolveWithParameters(parametros)
print(f"Con búsqueda local guiada, {segundos} s: {solucion.ObjectiveValue() / 1000:.2f} km")
for v in range(camiones):
    i = ruteo.Start(v)
    if ruteo.IsEnd(solucion.Value(ruteo.NextVar(i))):
        continue
    ruta = []
    while not ruteo.IsEnd(i):
        ruta.append(PUNTOS[gestor.IndexToNode(i)][0])
        i = solucion.Value(ruteo.NextVar(i))
    print(f"  Camión {v + 1}: " + " → ".join(ruta) + " → Almacén")
```

```
# Windows (PowerShell)
python vrp_ortools.py
python vrp_ortools.py 5 3
python vrp_ortools.py 10 3
python vrp_ortools.py 40 3

# macOS y Linux
python3 vrp_ortools.py
python3 vrp_ortools.py 5 3
python3 vrp_ortools.py 10 3
python3 vrp_ortools.py 40 3
```

1. Corre `vrp_ortools.py` con capacidades de 8, 5, 10 y 40 palés y anota cuántos camiones salen y cuánto cambian los kilómetros.
2. Cambia `SAVINGS` por `PATH_CHEAPEST_ARC` (cada camión va siempre al arco más barato, como el vecino más cercano) y compara el costo de la primera solución.

**Qué observar:** con 8 palés los ahorros de Clarke y Wright de OR-Tools dan 82,11 km (usa una variante, y no los 79,70 km del texto) y la búsqueda local guiada, 79,56 km con 5 camiones, el óptimo exacto; con 5 palés quedan 129,59 y con 40 palés, 40,72 km, la ruta del agente viajero (con milésimas de kilómetro redondeadas a enteros por dentro, por eso 0,01 km de diferencia). Con `PATH_CHEAPEST_ARC` la primera solución sale en 80,38 km, mejor que la de ahorros en este reparto: una constructiva clásica no siempre gana. Los números cambian apenas entre versiones de OR-Tools.

## Búsqueda local: vecindarios, 2-opt y óptimos locales

Una ruta construida se puede mejorar con pequeños cambios. La **búsqueda local** (*local search*) hace lo siguiente: dada una solución, mira sus **vecinos** (*neighbors*), las soluciones que se obtienen con un cambio chico y bien definido, y se mueve a uno que sea mejor; repite hasta que ningún vecino mejora. El conjunto de los vecinos es el **vecindario** (*neighborhood*).

El vecindario más usado para rutas es el **2-opt** (también llamado *2-exchange*, «intercambio de dos aristas»). Un movimiento 2-opt quita dos aristas de la ruta y reconecta los dos pedazos de la única otra forma posible, lo que equivale a **invertir** el tramo que quedó en medio. Si la ruta pasa por $a \to b$ y por $c \to d$, el cambio de largo es

$$
\Delta = d(a, c) + d(b, d) - d(a, b) - d(c, d),
$$

y el movimiento mejora la ruta si $\Delta < 0$.

*Diagrama: **El primer movimiento 2-opt de la ruta del vecino más cercano.** Antes: la ruta llega a V1, entra a C4, recorre C4, C2, C1, C3, D1, D3 y D2 y vuelve al almacén. Se quitan las dos aristas V1–C4 (2,22 km) y D2–almacén (6,48 km), se da vuelta al tramo del medio y se ponen V1–D2 (2,47 km) y C4–almacén (3,92 km). El cambio es $2{,}47 + 3{,}92 - 2{,}22 - 6{,}48 = -2{,}313$ km.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-3))

Aplicado a la ruta de 44,34 km, el 2-opt hace 5 mejoras seguidas que ahorran 2,313; 0,061; 0,613; 0,151 y 0,495 km, y se detiene en **40,71 km**, sin ningún cruce. Aquí coincide con el **óptimo**, confirmado con un solucionador, pero no es una garantía: más abajo se ve que desde otras rutas de partida el 2-opt se detiene antes. Que la ruta final no tenga cruces sí tiene explicación: un recorrido de puntos en el plano que se cruza a sí mismo siempre se puede acortar con un 2-opt, así que cualquier ruta óptima es una ruta sin cruces. Pero la lógica no se invierte: no cruzarse es necesario para ser óptima, no suficiente.

> **Laboratorio interactivo: Rutas de reparto en un mapa: construye una ruta y mejórala con 2-opt, cruce por cruce**
>
> Elige cómo se construye la ruta de partida (vecino más cercano, inserción más barata, el orden de la lista o una ruta al azar) y pulsa «Una mejora de 2-opt» para que quite un cruce a la vez, o «Hasta el óptimo local» para correr todas. Compara cuántas mejoras necesita cada partida y a cuántos kilómetros llega. Parte del vecino más cercano: ¿llega a los 40,71 km? Parte de la inserción más barata: ¿se queda corto?
>
> 2-opt quita dos tramos de la ruta y los reemplaza invirtiendo el pedazo de en medio (como en la figura del capítulo). Solo acepta el cambio si la ruta queda más corta. Cuando ya ningún par de tramos mejora, la ruta es un **óptimo local**: no hay un movimiento 2-opt que la acorte, aunque quizá exista otra ruta mejor. Las distancias son en línea recta entre las coordenadas del mapa de la ciudad.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-lab-1

No hay garantía de que la búsqueda local llegue al óptimo. Se detiene en un **óptimo local** (*local optimum*): una solución sin vecinos mejores, pero que puede estar lejos del mejor global. La imagen es la de un excursionista que sube siempre por la pendiente más empinada y se detiene en la primera cima, sin saber que hay un pico más alto en otro valle. En las 20 tiendas, la ruta de inserción más barata (42,32 km) mejora a 40,95 km con 2 movimientos y se queda ahí: es un óptimo local, 0,24 km por encima del óptimo. Y desde 10 rutas al azar (con el simulador de los laboratorios, semillas 1 a 10), el 2-opt puro termina en promedio en 42,00 km, y solo 2 de las 10 llegan a 40,71.

Dos reglas para elegir el movimiento son la de **primera mejora** (*first improvement*), que toma el primer vecino que mejora, y la de **mejor mejora** (*best improvement*), que revisa todo el vecindario y toma el mejor. La primera es más rápida por paso; la segunda, más cuidadosa. Con $n$ tiendas el vecindario 2-opt tiene del orden de $n^2/2$ vecinos: 190 con $n = 20$, unas 5.000 con $n = 100$.

## Recocido simulado: aceptar empeorar a veces

Para salir de una cima local hay que aceptar, a veces, bajar. El **recocido simulado** (*simulated annealing*), propuesto por Scott Kirkpatrick y colaboradores en 1983, copia el enfriamiento lento de un metal: caliente, los átomos se mueven mucho y se acomodan; frío, se quedan quietos en una estructura estable. En el algoritmo, la «temperatura» $T$ controla cuánto se acepta empeorar.

En cada paso se elige un vecino al azar (con 2-opt, dos posiciones al azar y se invierte el tramo) y se calcula el cambio de costo $\Delta$. Si el vecino mejora ($\Delta \le 0$), se acepta. Si empeora, se acepta de todos modos **con probabilidad**

$$
P = e^{-\Delta / T}.
$$

Con $T$ grande casi todo se acepta y la búsqueda explora; con $T$ pequeña solo se acepta lo que mejora y la búsqueda se comporta como la local. Cada cierto número de pasos la temperatura se multiplica por un factor de enfriamiento $\alpha < 1$ y el proceso termina cuando $T$ baja de un mínimo.

*Diagrama: **El recocido simulado.** A la izquierda, el ciclo: partir de una ruta y una temperatura $T_0$, elegir un vecino al azar, calcular $\Delta$, aceptar si $\Delta \le 0$ o con probabilidad $e^{-\Delta/T}$ si no, enfriar ($T \leftarrow \alpha T$) tras varios pasos y terminar cuando $T$ baja del mínimo. A la derecha, la probabilidad de aceptar un empeoramiento de 1 km: 13,5 % con $T = 0{,}5$, 60,7 % con $T = 2$ y 95,1 % con $T = 20$.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-4))

Dos números mandan: la temperatura inicial $T_0$ y el factor $\alpha$. En las 20 tiendas, con 100 pasos por temperatura y partiendo de la misma ruta al azar de 118,9 km (la **semilla** (*seed*) 1: el número que fija la secuencia de azar, para poder repetir la corrida), tres ajustes dan tres historias distintas. La búsqueda local pura, desde esa misma ruta, se detiene en 43,34 km:

*Diagrama: **Tres corridas del recocido, misma ruta de partida.** Con $T_0 = 0{,}05$ y $\alpha = 0{,}8$ se enfría casi de inmediato: acepta solo 2 empeoramientos y se queda en 41,36 km, un óptimo local (con $\alpha = 0{,}9$ esa misma semilla tuvo suerte y llegó a 40,71, por eso conviene mirar varias semillas). Con $T_0 = 2$ y $\alpha = 0{,}95$ acepta 218 empeoramientos, baja despacio y llega a 40,71 km, el óptimo, en 9.901 pasos. Con $T_0 = 20$ y $\alpha = 0{,}8$ se mueve mucho al principio, enfría rápido y termina en 41,01 km en 3.322 pasos.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-5))

Y no es un golpe de suerte de una semilla. En 10 corridas con semillas distintas (el programa de la práctica), el ajuste del medio ($T_0 = 2$, $\alpha = 0{,}95$) da en promedio 40,74 km y nunca pasa de 40,95; el que enfría de inmediato promedia 41,93 y llega a 44,14; el que se mueve mucho y enfría rápido promedia 41,34. Eso muestra la regla práctica: la temperatura inicial debe permitir aceptar empeoramientos del tamaño de los saltos típicos de la ruta (aquí, del orden de 1 a 5 km), y el enfriamiento debe ser lo bastante lento para que la búsqueda se asiente.

> **Laboratorio interactivo: Recocido simulado: mueve la temperatura inicial y el enfriamiento y mira cómo escapa o se atasca**
>
> Parte del ajuste del medio con la semilla 1: la curva del costo baja desde 118,9 km, sube y baja y se asienta en 40,71 km, mientras la búsqueda local pura desde la misma ruta se queda en 43,34. Baja $T_0$ a 0,05 y $\alpha$ a 0,8 y mira cómo se queda en 41,36 km; con $\alpha = 0{,}95$ esa semilla igual llega al óptimo, así que cambia la semilla para ver que el resultado depende del azar. Sube $\alpha$ a 0,995 y mira cuántos pasos más hace.
>
> En cada paso se elige al azar un tramo de la ruta y se invierte (un movimiento 2-opt aleatorio). Si acorta la ruta, se acepta. Si la alarga Δ km, se acepta con probabilidad e^−Δ/T. Después de 100 pasos con la misma temperatura, T se multiplica por α, hasta llegar a 0,01 km. Con la misma semilla el resultado es siempre el mismo; cámbiala para ver otra corrida. «Búsqueda local» es 2-opt puro desde la misma ruta: solo baja, nunca sube.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-lab-2

El recocido no garantiza el óptimo, pero tiene un resultado teórico bonito: si el enfriamiento es lo bastante lento (logarítmico), converge al óptimo global con probabilidad 1. En la práctica nadie enfría tan despacio; se prueba con unos pocos valores y se toma el que funciona.

### Práctica (en la terminal): Corre el vecino más cercano, el 2-opt y el recocido simulado en las 20 tiendas

Vas a escribir el programa que construye la ruta del vecino más cercano, la mejora con 2-opt y la compara con el recocido simulado en 10 corridas. Usa la carpeta `operaciones` y el entorno virtual de la práctica de ruteo de arriba (la opción `--exacto` usa PuLP y HiGHS, que ya se instalaron allí). El programa solo calcula e imprime en pantalla.

Guarda el programa como `rutas.py`. Las tiendas llevan el nombre de su barrio y un número, como en la práctica anterior.

```
"""Rutas de reparto de la distribuidora: vecino más cercano, 2-opt y recocido simulado sobre las 20 tiendas.

Uso: python rutas.py             las tres heurísticas
     python rutas.py --exacto    además, el óptimo con HiGHS (tarda unos 30 segundos)
"""
import math
import random
import statistics
import sys
import time

# Almacén Puerto y las 20 tiendas, en km sobre el mapa de Ciudad Ejemplo
PUNTOS = [("Almacén", 1.8, 1.4),
          ("C1", 2.1, 4.2), ("C2", 3.2, 4.3), ("C3", 2.3, 5.2), ("C4", 3.1, 5.1), ("P1", 1.3, 1.0), ("P2", 2.4, 1.1),
          ("M1", 5.3, 2.2), ("M2", 6.4, 2.3), ("M3", 5.5, 3.2), ("V1", 5.3, 5.4), ("V2", 6.4, 5.5), ("D1", 2.9, 7.4),
          ("D2", 4.0, 7.5), ("D3", 3.1, 8.4), ("R1", 8.9, 3.8), ("R2", 10.0, 3.9), ("E1", 9.3, 7.4), ("E2", 10.4, 7.5),
          ("B1", 11.7, 1.0), ("B2", 12.8, 1.1)]
N = len(PUNTOS)
D = [[math.dist(a[1:], b[1:]) for b in PUNTOS] for a in PUNTOS]

def largo(ruta):
    return sum(D[ruta[i]][ruta[(i + 1) % N]] for i in range(N))

def vecino_mas_cercano():
    ruta, resto = [0], set(range(1, N))
    while resto:
        j = min(resto, key=lambda j: D[ruta[-1]][j])
        ruta.append(j)
        resto.remove(j)
    return ruta

def cambio_2opt(ruta, i, k):
    """Cuánto cambia el largo si se invierte el tramo ruta[i..k] (negativo = mejora)."""
    a, b, c, d = ruta[i - 1], ruta[i], ruta[k], ruta[(k + 1) % N]
    return D[a][c] + D[b][d] - D[a][b] - D[c][d]

def dos_opt(ruta):
    ruta, mejoras, hay = ruta[:], 0, True
    while hay:
        hay = False
        for i in range(1, N - 1):
            for k in range(i + 1, N):
                if cambio_2opt(ruta, i, k) < -1e-9:
                    ruta[i:k + 1] = reversed(ruta[i:k + 1])
                    mejoras += 1
                    hay = True
    return ruta, mejoras

def recocido(inicial, t0, alfa, semilla, pasos_por_t=100, t_min=0.01):
    azar = random.Random(semilla)
    ruta, costo = inicial[:], largo(inicial)
    mejor, costo_mejor, t = ruta[:], costo, t0
    while t > t_min:
        for _ in range(pasos_por_t):
            i, k = sorted(azar.sample(range(1, N), 2))
            d = cambio_2opt(ruta, i, k)
            if d <= 0 or azar.random() < math.exp(-d / t):
                ruta[i:k + 1] = reversed(ruta[i:k + 1])
                costo += d
                if costo < costo_mejor - 1e-12:
                    mejor, costo_mejor = ruta[:], costo
        t *= alfa
    return mejor, costo_mejor

def nombres(ruta):
    return " → ".join(PUNTOS[i][0] for i in ruta) + " → Almacén"

vecino = vecino_mas_cercano()
print(f"Vecino más cercano: {largo(vecino):.2f} km")
mejorada, mejoras = dos_opt(vecino)
print(f"Después de 2-opt:   {largo(mejorada):.2f} km con {mejoras} mejoras")
print(nombres(mejorada))

print("\nRecocido simulado desde 10 rutas al azar (semillas 1 a 10):")
for t0, alfa in ((0.05, 0.9), (2, 0.95), (20, 0.8)):
    finales = []
    t_ini = time.time()
    for semilla in range(1, 11):
        inicial = list(range(1, N))
        random.Random(100 + semilla).shuffle(inicial)
        finales.append(recocido([0] + inicial, t0, alfa, semilla)[1])
    print(f"  T0 = {t0:<4} alfa = {alfa:<4} media {statistics.mean(finales):.2f} km, "
          f"mínimo {min(finales):.2f}, máximo {max(finales):.2f}  ({time.time() - t_ini:.1f} s)")

if "--exacto" in sys.argv:
    import pulp  # PuLP 4: pip install pulp highspy
    p = pulp.LpProblem("ruta", pulp.LpMinimize)
    x = {(i, j): p.add_variable(f"e_{i}_{j}", cat="Binary") for i in range(N) for j in range(N) if i != j}
    u = {i: p.add_variable(f"u_{i}", 1, N - 1) for i in range(1, N)}
    p += pulp.lpSum(D[i][j] * x[i, j] for i, j in x)
    for i in range(N):
        p += pulp.lpSum(x[i, j] for j in range(N) if j != i) == 1       # sale una vez de cada punto
        p += pulp.lpSum(x[j, i] for j in range(N) if j != i) == 1       # llega una vez a cada punto
    for i in range(1, N):
        for j in range(1, N):
            if i != j:
                p += u[i] - u[j] + (N - 1) * x[i, j] <= N - 2           # Miller, Tucker y Zemlin: sin subciclos
    inicio = time.time()
    p.solve(pulp.HiGHS(msg=False, timeLimit=300))
    print(f"\nÓptimo con HiGHS: {pulp.value(p.objective):.2f} km en {time.time() - inicio:.0f} s")
```

```
# Windows (PowerShell)
python rutas.py
python rutas.py --exacto

# macOS y Linux
python3 rutas.py
python3 rutas.py --exacto
```

1. Corre `rutas.py` y compara el vecino más cercano con la ruta después de 2-opt.
2. Mira la tabla del recocido: media, mínimo y máximo de 10 corridas por cada ajuste. Cambia en el código el `0.05` por `5` y vuelve a correr.
3. Corre `rutas.py --exacto` (tarda de medio minuto a un par de minutos, según el computador) y compara con el óptimo de HiGHS.

**Qué observar:** Python escribe el punto decimal donde el texto lleva coma. El vecino más cercano da 44,34 km y el 2-opt lo deja en 40,71 km con 5 mejoras. En el recocido, el ajuste del medio ($T_0 = 2$, $\alpha = 0{,}95$) da media 40,74 y máximo 40,95; el que enfría de inmediato ($T_0 = 0{,}05$, $\alpha = 0{,}9$) llega a 44,14 en el peor caso. Con `--exacto`, HiGHS termina en 40,71 km: las heurísticas encontraron el óptimo sin saber que lo era.

## Búsqueda tabú y búsqueda en vecindarios variables

El recocido sale de las cimas con el azar. La **búsqueda tabú** (*tabu search*), de Fred Glover (1986), lo hace con memoria. En cada paso toma el mejor vecino, **aunque empeore la solución**, y recuerda lo que acaba de hacer para no deshacerlo: guarda en una **lista tabú** (*tabu list*) las últimas $k$ aristas que quitó y no permite volver a ponerlas durante esos $k$ pasos. Sin esa lista, el algoritmo bajaría un escalón y volvería a subirlo en el siguiente paso, y se quedaría dando vueltas; con ella, está obligado a explorar otro lado. A $k$ se le llama la **memoria** (*tabu tenure*). Una regla de **aspiración** (*aspiration criterion*) permite romper el tabú si el movimiento llevaría a una solución mejor que cualquiera vista.

En las 20 tiendas, partiendo de 10 rutas al azar y con 60 iteraciones (con el simulador de los laboratorios, semillas 1 a 10), la búsqueda tabú con memoria 10 llega al óptimo de 40,71 km en **9 de las 10** partidas; con memoria 5, en 8; con memoria 0 (sin lista tabú), en 3. Recordar lo que se acaba de hacer pesa más que cualquier otra cosa. Pero la memoria demasiado larga también es mala: bloquea tantos movimientos que la búsqueda se asfixia.

*Diagrama: **La búsqueda tabú, paso a paso.** A la izquierda, el ciclo: mirar los 190 vecinos 2-opt, descartar los que ponen una arista de la lista tabú (salvo que superen a la mejor ruta vista), elegir el mejor de los permitidos aunque empeore, aplicarlo y anotar en la lista las aristas que quitó durante $k$ pasos. A la derecha, de 10 rutas al azar, cuántas llegan al óptimo según la memoria $k$: 9 con 10, 8 con 5 y 3 sin lista.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-8))

La **búsqueda en vecindarios variables** (*variable neighborhood search*, VNS) usa otra idea: no hay un único vecindario, hay varios, y un óptimo local de uno puede no serlo del otro. Se hace búsqueda local con el 2-opt; cuando se atasca, se **sacude** la solución con un cambio más grande (por ejemplo, mover varias tiendas de lugar a la vez) y se vuelve a mejorar con 2-opt. Si la solución nueva es mejor, se queda con ella; si no, se prueba una sacudida de otro tamaño. Es la idea del excursionista que, tras llegar a una cima, baja unos cientos de metros por otro camino antes de volver a subir.

## Algoritmos genéticos y colonias de hormigas

Un **algoritmo genético** (*genetic algorithm*, GA), de John Holland (años 70), copia la evolución. En vez de una sola solución, mantiene una **población** (*population*) de soluciones y en cada **generación** (*generation*) hace cuatro cosas:

1. **Evalúa** cada individuo: su costo es su **aptitud** (*fitness*).
2. **Selecciona** padres, favoreciendo a los mejores (por ejemplo, con un **torneo**, *tournament*: se eligen dos al azar y gana el mejor).
3. **Cruza** (*crossover*) a los padres para formar hijos que combinan lo bueno de cada uno.
4. **Muta** (*mutation*) a algunos hijos con un cambio pequeño al azar, para que entre variedad nueva. El mejor de la generación pasa intacto a la siguiente (**elitismo**, *elitism*).

Para el VRP hay un truco elegante, de Christian Prins (2004): el individuo no es el conjunto de rutas, sino un solo orden de visita de todas las tiendas, como si hubiera un camión gigante. Para evaluarlo, un pequeño programa dinámico lo **parte** en el mejor número de rutas respetando la capacidad (en cada punto decide si el camión actual sigue o vuelve al almacén). Así el cruce solo tiene que combinar órdenes, y la capacidad la cuida la partición. El cruce más usado para órdenes es el **cruce de orden** (*order crossover*, OX): se copia un bloque del padre A y el resto de las tiendas se completan en el orden en que aparecen en el padre B.

*Diagrama: **El algoritmo genético para las rutas.** Arriba, el ciclo: evaluar cada ruta con la partición óptima en camiones, elegir padres por torneo, cruzarlos con OX, mutar invirtiendo un tramo y formar la generación siguiente conservando al mejor. Abajo, un cruce OX con 8 tiendas: el padre A aporta el bloque 3 4 5 y el padre B completa el resto en su orden (8, 2, 7, 1, 6); el hijo es 1 6 3 4 5 8 2 7.* ([ver el diagrama](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-diagrama-6))

Con camiones de 8 palés (el supuesto de pedidos de 2 palés por tienda), población de 60, 200 generaciones y 20 % de mutación, el algoritmo genético (con el simulador de los laboratorios, semilla 1) encuentra el reparto de **79,56 km**, el óptimo exacto, y lo hace con una generación 0 que midió 109,23 km. En 10 corridas, con las semillas 1 a 10, promedia 79,81 km. Con una población diminuta (20 individuos y 30 generaciones) promedia 91,62: **el tamaño de la población y el número de generaciones son el presupuesto de cómputo**, y sin él el método no llega.

> **Laboratorio interactivo: Un algoritmo genético para el VRP: la mejor ruta de cada generación y la curva de costo**
>
> Elige la capacidad de los camiones (5, 8, 10 o 40 palés; con 40 es el agente viajero). Desliza la generación para ver cómo la mejor ruta de cada generación se acorta y cómo la curva de costo baja rápido al principio y luego se aplana. Baja la población a 10 y mira cuánto se queda lejos del óptimo; sube la mutación y mira si ayuda o estorba.
>
> Cada pedido urgente es de 2 palés por tienda (40 palés en total; dato del laboratorio, no de la distribuidora). Un individuo es un orden de visita de las 20 tiendas; para saber cuántos camiones salen se corta ese orden en tramos que respeten la capacidad con programación dinámica y se suma el recorrido de cada tramo desde el almacén y de vuelta. Los óptimos exactos salen de un modelo de partición de conjuntos resuelto con HiGHS: 129,11 km (5 palés), 79,56 (8), 71,74 (10) y 40,71 (40). El algoritmo genético corre completo al cambiar cualquier control; el control «generación» solo mueve lo que se muestra.
>
> Se usa en la página: https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html#13-lab-3

Las **colonias de hormigas** (*ant colony optimization*, ACO), de Marco Dorigo (1992), copian a las hormigas que encuentran el camino más corto a la comida. Cada hormiga arma una ruta por probabilidad, y cada tramo tiene una cantidad de **feromona** (*pheromone*): las hormigas eligen con más probabilidad los tramos con más feromona y más cortos. Después de cada ronda, la feromona se evapora un poco y se refuerza en los tramos de las mejores rutas. Con el tiempo, los tramos que forman buenas rutas se llenan de feromona y los demás se olvidan. Funciona bien en rutas, pero igual que el recocido, el tabú y el genético, es solo un esquema: el modelo calcula el costo de las soluciones, y el esquema decide cómo buscar. Lo que orienta la búsqueda cambia de uno a otro: en las hormigas es la feromona (la memoria colectiva de los tramos que formaron buenas rutas), en el recocido la regla de aceptación, en el tabú la lista tabú y en el genético la selección y el cruce.

Todas estas metaheurísticas comparten una receta: una forma de **explorar** (amplia, sin miedo a empeorar) y una de **explotar** (afinar lo bueno que se encontró). El recocido regula eso con la temperatura, el tabú con la memoria, el genético con la población y la mutación.

## Las garantías de aproximación están en Algoritmos avanzados

Las heurísticas de este capítulo no prometen nada: el recocido, el tabú y el genético pueden dar 40,71 km un día y 44 el siguiente. Existe otra familia de métodos que **sí** garantiza qué tan lejos del óptimo puede quedar la respuesta, los **algoritmos de aproximación** (*approximation algorithms*). Para el agente viajero con distancias que cumplen la **desigualdad triangular** (*triangle inequality*: ir directo de A a C nunca es más largo que pasar por B), el algoritmo de Christofides (1976) siempre da una ruta de a lo sumo 1,5 veces el óptimo. Esas garantías se demuestran en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html), y aquí no se repiten.

Entonces, ¿por qué se usan heurísticas sin garantía? Porque la garantía del peor caso suele ser mucho más pesimista que lo que pasa en la práctica: Christofides promete 50 % de más y el 2-opt, en las 20 tiendas, encontró el óptimo. Cuando hace falta una cota, la da el solucionador: el [capítulo 14, «Solucionadores en la práctica y el plan completo de la distribuidora»](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html) resuelve las mismas 20 tiendas con HiGHS, mide cuánto tarda en **demostrar** el óptimo que el 2-opt halló en milisegundos, y muestra cuándo la mejor opción es combinar ambos.

> **Un caso real.** **Rutas de reparto para cientos de paradas.** Un operador de reparto de una región parte cada mañana de un depósito con cientos de pedidos y una flota de camiones. Esperar la ruta óptima no es opción: los pedidos entran hasta la hora de salida. Su sistema arma una solución con una heurística constructiva y, durante los minutos que quedan, la mejora con búsqueda local y un recocido o un tabú, y sale con lo mejor que haya hasta entonces. Un buen plan a las siete de la mañana vale más que el óptimo a las diez.

## La idea clave

El agente viajero con 20 tiendas tiene $20!/2 \approx 1{,}2 \times 10^{18}$ recorridos y el ruteo con camiones de capacidad limitada es igual de difícil, así que se usan **heurísticas**: una constructiva arma una ruta (vecino más cercano 44,34 km; inserción 42,32 km; ahorros de Clarke y Wright para varios camiones), la **búsqueda local** la mejora con el 2-opt hasta un óptimo local (40,71 km, que aquí es el óptimo), y las **metaheurísticas** escapan de los óptimos locales: el recocido aceptando empeorar con probabilidad $e^{-\Delta/T}$, el tabú con memoria de lo que acaba de hacer y el genético con una población que se cruza y muta. Ninguna garantiza el óptimo, y los parámetros (temperatura, memoria, población) son un presupuesto de cómputo. Una buena solución a tiempo vale más que la óptima demasiado tarde.

## Pruébate

### Pruébate

- **¿Por qué 20 tiendas ya son demasiadas para revisar todos los recorridos?**
  Respuesta: Hay $20!/2 \approx 1{,}2 \times 10^{18}$ recorridos; a mil millones por segundo se tardarían unos 38 años.
- **La ruta del vecino más cercano mide 44,34 km y la del 2-opt, 40,71. ¿Cuánto mejoró en porcentaje y por qué sigue siendo una heurística?**
  Respuesta: Mejoró $(44{,}34 - 40{,}71)/44{,}34 \approx 8{,}2\ \%$. Sigue siendo una heurística porque no garantiza el óptimo: aquí lo alcanzó, pero desde la inserción más barata se queda en 40,95 km.
- **Una ruta pasa por $a \to b$ y por $c \to d$, con $d(a, b) = 2$, $d(c, d) = 6$, $d(a, c) = 2{,}5$ y $d(b, d) = 4$. ¿Conviene el movimiento 2-opt?**
  Respuesta: $\Delta = 2{,}5 + 4 - 2 - 6 = -1{,}5 < 0$: sí, ahorra 1,5 km.
- **Si dos tiendas están a 10 km del almacén y a 1 km entre sí, ¿cuánto ahorra Clarke y Wright por compartir camión?**
  Respuesta: $s = 10 + 10 - 1 = 19$ km.
- **En el recocido, ¿qué probabilidad hay de aceptar un empeoramiento de 2 km con $T = 2$, y por qué importa?**
  Respuesta: $e^{-2/2} = e^{-1} \approx 36{,}8\ \%$. Con $T$ pequeña esa probabilidad se acerca a cero y el recocido se vuelve una búsqueda local que se atasca en el primer óptimo local.
- **¿Qué problema resuelve la lista tabú y qué pasa si es demasiado larga?**
  Respuesta: Evita deshacer el último movimiento y dar vueltas en el mismo valle. Si es demasiado larga bloquea tantos movimientos que la búsqueda no encuentra ninguno permitido y se asfixia.
- **En un algoritmo genético para el VRP, ¿qué hace la partición dinámica?**
  Respuesta: Convierte un solo orden de visita en las rutas de camiones de mínimo costo que respetan la capacidad, así el cruce no tiene que cuidar la capacidad.
- **Una heurística da 41 km y el solucionador, tras 5 minutos, informa una cota inferior de 40 km. ¿Qué se sabe del óptimo?**
  Respuesta: Está entre 40 y 41 km: la heurística está a lo sumo a 2,5 % del óptimo ($1/40$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el 3-opt y la heurística de Lin y Kernighan, y por qué los solucionadores de ruteo de verdad usan movimientos más grandes que el 2-opt?
   Pista: busca «Lin–Kernighan heuristic TSP».
2. ¿Qué enfriamientos usan los recocidos de la práctica (geométrico, logarítmico, adaptativo) y en qué se diferencian?
   Pista: busca «simulated annealing cooling schedule».
3. ¿Qué es la búsqueda local guiada que usa OR-Tools y en qué se diferencia del tabú?
   Pista: busca «guided local search penalizes features».
4. ¿Qué problemas de ruteo agregan ventanas de tiempo (*time windows*) y por qué son más difíciles que el VRP con capacidades?
   Pista: busca «vehicle routing time windows heuristics».
5. ¿Qué dice el teorema «no free lunch» sobre comparar metaheurísticas entre sí?
   Pista: busca «no free lunch theorem optimization Wolpert Macready».

## Para saber más

### Para saber más

- [Wikipedia, «Travelling salesman problem»](https://en.wikipedia.org/wiki/Travelling_salesman_problem) · historia, heurísticas y cotas del agente viajero, en inglés
- [Wikipedia, «Vehicle routing problem»](https://en.wikipedia.org/wiki/Vehicle_routing_problem) · variantes del ruteo de vehículos, en inglés
- [Wikipedia, «Simulated annealing»](https://en.wikipedia.org/wiki/Simulated_annealing) · el algoritmo y su analogía física, en inglés
- [Wikipedia, «Tabu search»](https://en.wikipedia.org/wiki/Tabu_search) · la búsqueda con memoria, en inglés
- [Wikipedia, «2-opt»](https://en.wikipedia.org/wiki/2-opt) · el movimiento de las rutas sin cruces, en inglés
- [Guía de ruteo de OR-Tools](https://developers.google.com/optimization/routing) · el módulo de ruteo de vehículos de la práctica, en inglés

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
