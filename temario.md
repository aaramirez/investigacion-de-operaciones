---
titulo: "Tabla de contenido"
curso: "Investigación de operaciones"
url: https://aaramirez.github.io/investigacion-de-operaciones/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
