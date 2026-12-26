---
layout: default
title: 4.3 Álgebra booleana
parent: Álgebra de Boole
nav_order: 3
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 4.3 Álgebra booleana
{: .no_toc }
### Funciones booleanas y sus representaciones, cuántas hay, las identidades y la dualidad, y cómo se demuestra y se simplifica con ellas
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 4: Álgebra de Boole*

---

## Cerrando el caso anterior

La [4.2 Circuitos lógicos]({{ '/lessons/mod4/clase23/' | relative_url }}) cerró con el panel viejo de la alarma: el equipo obtuvo su tabla (la luz se enciende en cinco de las ocho combinaciones) y mostró que el técnico había leído una OR como un producto. La planta respondió con otra pregunta: el panel usa siete compuertas, ¿hay un circuito más barato que dé la misma tabla?

## El caso — el panel de menos compuertas

Un proveedor ofrece reemplazar el panel por uno de cuatro compuertas, con la expresión $f = y + x'z'$, y asegura que hace exactamente lo mismo. Armar el circuito para probarlo cuesta tiempo y dinero.

¿Cómo se comprueba, sin armarlo, que el panel nuevo da la misma tabla? ¿Se puede hacer todavía más barato? Al final de la lección, en el Expediente Sensores, el equipo responde las dos preguntas.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Notación de Boole | La prima es NOT, el punto (o nada) es AND y el $+$ es OR; primero la prima, después el producto y al final la suma; $1 + 1 = 1$ | [4.2]({{ '/lessons/mod4/clase23/' | relative_url }}), Parte III |
| Suma de mintérminos | Un producto por cada fila con salida 1 (1 sin negar, 0 negada), y se suman | [4.2]({{ '/lessons/mod4/clase23/' | relative_url }}), Parte VII |
| Equivalencia lógica | Dos proposiciones son equivalentes si tienen la misma tabla de verdad | [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte I |
| Leyes y demostración afirmación–razón | Cada línea sale de la anterior por una ley, que se cita | [1.4 Enfoque axiomático]({{ '/lessons/mod1/clase4/' | relative_url }}), Partes II y III |
| N-tuplas y funciones | Una $n$-tupla es una lista ordenada de $n$ elementos; una función asigna a cada elemento del dominio un único elemento del codominio | [N-tuplas y producto cartesiano]({{ '/lessons/mod3/clase14/' | relative_url }}) y [Dominio, rango, inversa y funciones]({{ '/lessons/mod3/clase16/' | relative_url }}) |

**Al terminar esta lección, usted podrá:**

- **Traducir** igualdades entre la lógica y el álgebra booleana, y **representar** una función booleana con su tabla con índice, un diagrama de flechas, una expresión, un circuito y un cubo.
- **Decidir** con la tabla si dos expresiones representan la misma función, **operar** funciones y **contar** las filas y las funciones de grado $n$.
- **Obtener** el dual de una expresión, **demostrar** y **simplificar** en afirmación–razón con las identidades, **verificar** con la tabla y **medir** el ahorro en compuertas.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 20 minutos): el caso anterior y el caso; en la Parte I, la definición y el primer ejemplo; en la Parte II, la definición, la tabla del Ejemplo 1 y su literal (f); en la Parte III, la tabla del Ejemplo 2 y el párrafo de $H$; en la Parte IV, la definición y el Error común; en la Parte V, el teorema y el Error común; en la Parte VI, la tabla de los símbolos, la definición del dual y el Error común; en la Parte VII, la Estrategia y el Ejemplo 7; en la Parte VIII, la definición de costo, la Estrategia, el enunciado del Ejemplo 8 y el cuadro del ahorro; en el Expediente, los pasos 1 a 5; el Veredicto y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — De la lógica al álgebra booleana

*Lectura: unos 4 minutos.*

En la 4.2 la notación de Boole sirvió para escribir lo que hace un circuito. Aquí se usa para calcular y, sobre todo, para escribir **igualdades**: afirmaciones de que dos expresiones valen lo mismo.

> **Conjunto booleano y álgebra booleana.** El **conjunto booleano** es $B = \lbrace 0, 1\rbrace$. El **álgebra booleana** sobre $B$ calcula con sus dos elementos y tres operaciones: el complemento ($'$), el producto ($\cdot$) y la suma ($+$), con las tablas de NOT, AND y OR. Lo que afirma se escribe con el signo $=$.
{: .important }

**Ejemplo resuelto (cálculo) — un cálculo en las dos notaciones.** Calcule $1 \cdot 0 + (0 + 1)'$ y escriba el mismo cálculo en lógica proposicional.

Con el orden de la 4.2 (primero el paréntesis, después la prima, el producto y al final la suma):

$$1 \cdot 0 + (0 + 1)' = 0 + 1' = 0 + 0 = 0$$

En lógica, el 1 es $V$, el 0 es $F$, el producto es $\land$, la suma es $\lor$ y la prima es $\neg$:

$$(V \land F) \lor \neg(F \lor V) \equiv F \lor \neg V \equiv F \lor F \equiv F$$

Los dos cálculos dan lo mismo: 0 en una notación y $F$ en la otra.

**Qué conviene observar.** En la lógica, dos proposiciones con el mismo valor se unen con $\equiv$; en el álgebra booleana se escribe $=$. Cada signo va con su notación: no se mezclan en la misma línea.

**Ejemplo resuelto (justificación) — de una equivalencia a una igualdad.** Traduzca la equivalencia $(V \land V) \lor \neg F \equiv V$ a una igualdad del álgebra booleana y compruébela.

$V$ se traduce por 1, $F$ por 0, $\land$ por el producto, $\lor$ por la suma y $\neg$ por la prima, y el $\equiv$ por $=$:

$$(1 \cdot 1) + 0' = 1$$

Comprobación, paso a paso en las dos notaciones: $(V \land V) \lor \neg F \equiv V \lor V \equiv V$, y $(1 \cdot 1) + 0' = 1 + 1 = 1$. Las dos llegan al mismo valor.

En algunos libros y en Logisim, el complemento se escribe con una barra encima, $\bar{x}$, en lugar de la prima, $x'$. Las dos notaciones dicen lo mismo; en este curso se usa la prima.

**Su turno.** Traduzca $(V \lor F) \land \neg F \equiv V$ a una igualdad del álgebra booleana y compruébela.

<details markdown="1">
<summary>Ver la respuesta</summary>

La igualdad es $(1 + 0) \cdot 0' = 1$. Comprobación: $(1 + 0) \cdot 0' = 1 \cdot 1 = 1$.

</details>

**Para fijar:** el álgebra booleana calcula en $B = \lbrace 0, 1\rbrace$ con $'$, $\cdot$ y $+$, y escribe sus afirmaciones con $=$; la lógica las escribe con $\equiv$.

---

# Parte II — Funciones booleanas

*Lectura: unos 7 minutos.*

En la Parte I se calculó con 0 y 1 sueltos. Ahora las letras toman esos valores: una expresión como $x + yz'$ da una salida para cada combinación de valores de sus letras.

**Ejemplo resuelto (cálculo) — evaluar una expresión.** Evalúe $x + yz'$ con $x = 0$, $y = 1$ y $z = 0$.

Primero se complementa $z$, luego se hace el producto con $y$ y al final la suma con $x$:

$$x + yz' = 0 + 1 \cdot 0' = 0 + 1 \cdot 1 = 0 + 1 = 1$$

Evaluar la expresión en $(0, 1, 0)$ es calcular el valor de una función en esa terna: si $F(x, y, z) = x + yz'$, se calculó $F(0, 1, 0) = 1$. Las ternas de ceros y unos son las entradas de la función, y su valor, la salida.

> **Función booleana de grado $n$.** $B^n$ es el conjunto de las $n$-tuplas de ceros y unos: $B^n = \lbrace (x_1, x_2, \ldots, x_n) \mid x_i \in B \rbrace$. Tiene $2^n$ elementos; cada uno es una fila de la tabla. Una **función booleana de grado $n$** es una función $F\colon B^n \to B$: a **cada** $n$-tupla de $B^n$ le asigna **exactamente una** salida, que es 0 o 1.
{: .important }

Por ejemplo, $B^2$ tiene $2^2 = 4$ elementos, las cuatro parejas de ceros y unos; es el producto cartesiano $B \times B$ del módulo 3:

$$B^2 = \lbrace (0,0), (0,1), (1,0), (1,1) \rbrace$$

**Ejemplo resuelto (cálculo) — Ejemplo 1, literales (a) y (b).** Para $F(x, y) = xy'$: (a) identifique el dominio y el codominio; (b) construya su tabla con las columnas intermedias.

(a) Hay dos entradas, $x$ e $y$: el dominio es $B^2$ y el codominio es $B$. Es decir, $F\colon B^2 \to B$.

(b) La tabla lleva una columna más, a la izquierda: el **índice** $i$ de cada fila, que es la fila leída como un número binario, como en la [4.1]({{ '/lessons/mod4/clase22/' | relative_url }}). La fila $1\ 0$ tiene índice $10 _{2} = 2$.

| *i* | *x* | *y* | *y'* | *F* |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 1 | **1** |
| 3 | 1 | 1 | 0 | 0 |
{: .tabla-verdad }

$F$ vale 1 solo en la fila de índice 2: $F(x, y) = 1$ exactamente cuando $x = 1$ e $y = 0$.

**Ejemplo resuelto (modelado) — Ejemplo 1, literales (c) y (d).** Represente $F$ con un diagrama de flechas y con un circuito.

En el diagrama de flechas, como en las relaciones del módulo 3, cada pareja del dominio apunta a su salida (Figura 1). De cada pareja sale una sola flecha: eso dice que $F$ es una función.

![Diagrama de flechas de F = x y prima. A la izquierda, el conjunto B al cuadrado con las cuatro parejas 0 0, 0 1, 1 0 y 1 1; a la derecha, el conjunto B con 0 y 1. Las parejas 0 0, 0 1 y 1 1 apuntan a 0, y la pareja 1 0 apunta a 1.]({{ '/assets/images/lessons/mod4/clase24/f1-flechas.svg' | relative_url }})

*Figura 1. El diagrama de flechas de $F = xy'$.*

En el circuito, $y$ pasa por una NOT, que da $y'$, y una AND combina $x$ con $y'$ (Figura 2).

![Un circuito con entradas x e y y salida F. La entrada y pasa por una NOT; x y la salida de la NOT entran a una AND, cuya salida es F.]({{ '/assets/images/lessons/mod4/clase24/c01-ej1.svg' | relative_url }})

*Figura 2. El circuito de $F = xy'$.*

**Ejemplo resuelto (justificación) — Ejemplo 1, literales (e) y (f).** (e) ¿Es $F$ una función booleana? (f) ¿Lo es $G(x, y) = x - y$, con la resta de números?

(e) Sí. A cada pareja de $B^2$ le asigna exactamente una salida, y todas están en $B$: $F\colon B^2 \to B$.

(f) No. En la fila $(0, 1)$, $G(0, 1) = 0 - 1 = -1$, que no está en $B$. Basta una fila con la salida fuera de $B$ para que la regla no sea una función de $B^2$ en $B$.

> **Duda frecuente — ¿cómo se construye el circuito de $xy'$?** Como en la 4.2, Parte VII: primero se identifican las entradas, $x$ e $y$; luego una NOT da $y'$; por último, una AND recibe $x$ y $y'$, y su salida es $F$.
{: .note }

> **Duda frecuente — ¿cómo se justifica que una función es booleana?** Se revisan dos cosas. Que a **cada** $n$-tupla de $B^n$ le corresponda **una sola** salida: una regla que da dos salidas distintas para la misma fila no es función. Y que todas las salidas estén en $\lbrace 0, 1\rbrace$. Que las salidas sean 0 o 1 no basta por sí solo. Por otro lado, una regla escrita con las operaciones de los números sí puede ser booleana: $S(x) = x^2$ da $0^2 = 0$ y $1^2 = 1$, una sola salida en $B$ para cada entrada.
{: .note }

Además de las variables, 0 y 1 también son expresiones booleanas: $x \cdot 1$ y $y + 0$ lo son.

<details markdown="1">
<summary>La definición de expresión booleana, paso a paso</summary>

Las expresiones booleanas en las variables $x_1, x_2, \ldots, x_n$ se construyen así:

1. **Las piezas básicas.** $0$, $1$ y cada variable $x_1, x_2, \ldots, x_n$ son expresiones booleanas.
2. **Las reglas de construcción.** Si $E_1$ y $E_2$ son expresiones booleanas, también lo son $(E_1)'$, $(E_1 \cdot E_2)$ y $(E_1 + E_2)$.
3. **Nada más.** Solo son expresiones booleanas las que se obtienen con 1 y 2.

Los paréntesis que la jerarquía hace innecesarios se quitan: se escribe $x + y \cdot z'$ en lugar de $(x + (y \cdot (z)'))$. Por ejemplo, $x + y \cdot z'$ se construye así: $z'$ es el complemento de $z$; $y \cdot z'$ es el producto de $y$ con $z'$; y $x + y \cdot z'$ es la suma de $x$ con $y \cdot z'$. Cada una de las tres construcciones del punto 2 corresponde a una compuerta: $(E_1)'$ a una NOT, $(E_1 \cdot E_2)$ a una AND y $(E_1 + E_2)$ a una OR.

</details>

**Su turno.** Para $G(x, y) = x + y'$: diga su dominio y su codominio, construya su tabla con índice y diga si es booleana.

<details markdown="1">
<summary>Ver la respuesta</summary>

$G\colon B^2 \to B$. Con la columna intermedia $y'$:

| *i* | *x* | *y* | *y'* | *G* |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 1 | 1 |
| 3 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

Sí es booleana: a cada pareja le asigna una sola salida, y las cuatro están en $B$.

</details>

**Para fijar:** una función booleana de grado $n$ asigna a cada fila de $B^n$ una sola salida en $B$; el índice de una fila es la fila leída en binario.

---

# Parte III — Una función, varias representaciones

*Lectura: unos 6 minutos.*

Una función booleana se puede dar con su tabla, con una expresión, con un circuito y, si tiene tres variables, con un dibujo en el espacio. Esta Parte las recorre con una sola función.

**Ejemplo resuelto (cálculo) — Ejemplo 2, la tabla con índice.** Para $F(x, y, z) = xy + z'$, construya su tabla con el índice y las columnas intermedias.

Hay tres entradas: $F\colon B^3 \to B$, con $2^3 = 8$ filas, de índice 0 a 7.

| *i* | *x* | *y* | *z* | *z'* | *xy* | *F* |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 | 0 | **1** |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 2 | 0 | 1 | 0 | 1 | 0 | **1** |
| 3 | 0 | 1 | 1 | 0 | 0 | 0 |
| 4 | 1 | 0 | 0 | 1 | 0 | **1** |
| 5 | 1 | 0 | 1 | 0 | 0 | 0 |
| 6 | 1 | 1 | 0 | 1 | 1 | **1** |
| 7 | 1 | 1 | 1 | 0 | 1 | **1** |
{: .tabla-verdad }

$F$ vale 1 en las filas de índice 0, 2, 4, 6 y 7.

**Ejemplo resuelto (modelado) — Ejemplo 2, dos expresiones y dos circuitos.** Escriba la suma de mintérminos de la tabla y compare su circuito con el de $xy + z'$.

Con la suma de mintérminos de la 4.2, Parte VII, un producto por cada fila con salida 1:

$$H(x, y, z) = x'y'z' + x'yz' + xy'z' + xyz' + xyz$$

$H$ vale 1 exactamente en las filas 0, 2, 4, 6 y 7, como $F$: tiene la misma tabla, así que $H$ y $F$ son la misma función, escrita de dos maneras. En lógica proposicional, la misma $F$ se escribe $(x \land y) \lor \neg z$.

Los dos circuitos calculan lo mismo, pero no cuestan lo mismo:

| Expresión | Compuertas |
|:---|:---|
| $H$, suma de mintérminos | 3 NOT (una por $x'$, otra por $y'$ y otra por $z'$), 5 AND de tres entradas y 1 OR de cinco entradas: 9 compuertas |
| $F = xy + z'$ | 1 AND, 1 NOT y 1 OR: 3 compuertas (Figura 3) |

![Un circuito con entradas x, y y z y salida F. x e y entran a una AND; z pasa por una NOT; la salida de la AND y la de la NOT entran a una OR, cuya salida es F.]({{ '/assets/images/lessons/mod4/clase24/c02-ej2.svg' | relative_url }})

*Figura 3. El circuito de $F = xy + z'$, con tres compuertas.*

Pasar de $H$ a $F$ sin la tabla es simplificar, el tema de la Parte VIII.

El **cubo** de una función de tres variables tiene un vértice por cada fila: el vértice $xyz$. Dos vértices están unidos por una arista exactamente cuando difieren en un solo bit; por eso el cubo tiene 12 aristas.

**Ejemplo resuelto (cálculo) — Ejemplo 2, el cubo.** Represente $F$ en un cubo.

Se marcan los vértices donde la función vale 1: aquí, 000, 010, 100, 110 y 111 (Figura 4).

![Un cubo con sus ocho vértices rotulados con su terna x y z. Los vértices 000, 010, 100, 110 y 111 son círculos rellenos con un 1; los vértices 001, 011 y 101 son círculos blancos con un 0. Abajo, una nota dice que x crece hacia la derecha, y hacia arriba y z hacia atrás, y una leyenda: vértice relleno con 1, F = 1; vértice blanco con 0, F = 0.]({{ '/assets/images/lessons/mod4/clase24/f2-cubo.svg' | relative_url }})

*Figura 4. El cubo de $F = xy + z'$: los vértices rellenos son las filas donde $F = 1$.*

**Qué conviene observar.** Cuatro de los cinco vértices marcados, los que tienen $z = 0$ (000, 010, 100 y 110), forman una cara del cubo: esa cara es el término $z'$. El quinto, 111, y el 110 son los dos extremos de una arista: esa arista es el término $xy$.

**Su turno.** Construya la tabla con índice de $F(x, y, z) = x'y + z$ y diga qué vértices del cubo se marcan.

<details markdown="1">
<summary>Ver la respuesta</summary>

| *i* | *x* | *y* | *z* | *x'y* | *F* |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 2 | 0 | 1 | 0 | 1 | 1 |
| 3 | 0 | 1 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | 0 | 1 |
| 6 | 1 | 1 | 0 | 0 | 0 |
| 7 | 1 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

$F = 1$ en las filas 1, 2, 3, 5 y 7: se marcan los vértices 001, 010, 011, 101 y 111.

</details>

**Para fijar:** una misma función tiene una tabla, muchas expresiones, muchos circuitos y, si tiene tres variables, un cubo; las expresiones con la misma tabla dan la misma función.

---

# Parte IV — Igualdad y operaciones

*Lectura: unos 6 minutos.*

En la Parte III, $H$ y $xy + z'$ dieron la misma tabla. Esta Parte precisa qué quiere decir eso y cómo se combinan dos funciones.

> **Funciones iguales, expresiones equivalentes e identidades.** Dos funciones de grado $n$, $F$ y $G$, son **iguales** ($F = G$) si $F(x_1, \ldots, x_n) = G(x_1, \ldots, x_n)$ en **todas** las filas de $B^n$. Dos expresiones distintas que dan la misma función son **expresiones equivalentes**, como las proposiciones equivalentes de la 1.3. Una igualdad entre dos expresiones que vale para todos los valores de sus variables en $B$ es una **identidad**.
>
> Las funciones se operan fila por fila: el **complemento** $F'$ vale, en cada fila, el complemento del valor de $F$; la **suma** $F + G$, el valor de $F$ más el de $G$, y el **producto** $F \cdot G$, el valor de $F$ por el de $G$. En un circuito son una NOT, una OR y una AND a la salida de $F$ y de $G$.
{: .important }

**Ejemplo resuelto (cálculo) — un par de expresiones equivalentes.** ¿Son equivalentes $F = x'y + xy' + xy$ y $G = x + y$?

| $x$ | $y$ | $x'y$ | $xy'$ | $xy$ | $F$ | $G$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 1 | 1 |
{: .tabla-verdad }

Las columnas de $F$ y $G$ coinciden en las cuatro filas: $F = G$, y las expresiones son equivalentes.

**Ejemplo resuelto (justificación) — un par que no lo es.** ¿Son equivalentes $F = x + y'$ y $G = (x + y)'$?

No. En la fila $x = 1$, $y = 0$: $F = 1 + 0' = 1 + 1 = 1$, mientras que $G = (1 + 0)' = 1' = 0$. Para que dos funciones sean distintas basta una fila en la que difieran; no hace falta construir la tabla entera.

**Ejemplo resuelto (modelado) — tres operaciones.** En la planta, $x$ vale 1 cuando la bomba está encendida e $y$ vale 1 cuando el tanque está lleno. Un circuito da $F(x, y) = xy'$, que avisa cuando la bomba está encendida y el tanque no está lleno, y otro da $G(x, y) = x'y$, que avisa cuando la bomba está apagada y el tanque está lleno. Se conectan tres salidas nuevas: una NOT a la salida de $F$, una OR entre las dos salidas y una AND entre las dos. Obtenga la tabla de $O_1 = F'$, $O_2 = F + G$ y $O_3 = F \cdot G$.

| $x$ | $y$ | $F$ | $G$ | $O_1$ | $O_2$ | $O_3$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 |
{: .tabla-verdad }

$O_2 = xy' + x'y$ vale 1 cuando $x$ e $y$ son distintos: es la XOR de la 4.2, una sola luz que avisa en cualquiera de los dos casos. $O_3$ vale 0 en todas las filas, porque $F$ y $G$ nunca valen 1 en la misma fila: esa luz no se enciende nunca, y la AND sobra.

> **Error común — comprobar la igualdad con algunas filas.** Si dos expresiones coinciden en las filas que se revisaron, todavía pueden diferir en otra. $x + y$ y $xy' + x'y$ coinciden en las filas $0\ 0$, $0\ 1$ y $1\ 0$, pero no son iguales: en la fila $1\ 1$, la primera da 1 y la segunda da 0. Para afirmar que son iguales hay que revisar **todas** las filas; para afirmar que son distintas, basta **una**.
{: .warning }

**Su turno.** (a) ¿Es $x'y' + xy' = y'$? (b) Con $F = xy'$ y $G = x'y$ de arriba, ¿qué da $F' \cdot G$?

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Sí. En las filas $0\ 0$ y $1\ 0$, $y' = 1$ y uno de los dos productos vale 1; en las filas $0\ 1$ y $1\ 1$, $y' = 0$ y los dos productos valen 0. Coinciden en las cuatro filas.

(b) $F'$ vale 1, 1, 0, 1 y $G$ vale 0, 1, 0, 0 en las filas $0\ 0$, $0\ 1$, $1\ 0$, $1\ 1$; su producto vale 0, 1, 0, 0: es $G$ otra vez.

</details>

**Para fijar:** iguales exige todas las filas; distintas, una sola; y las funciones se suman, se multiplican y se complementan fila por fila.

---

# Parte V — ¿Cuántas funciones hay?

*Lectura: unos 6 minutos.*

Una función queda determinada por su tabla. Contar las tablas posibles es contar las funciones.

> **Teorema (conteo de filas y de funciones).** Una función booleana de grado $n$ tiene una tabla de $2^n$ filas, y hay $2^{2^n}$ funciones booleanas de grado $n$ distintas.
{: .important }

**Por qué.** Cada una de las $n$ variables toma 2 valores, así que hay $2 \cdot 2 \cdots 2 = 2^n$ filas. Una función queda determinada por su columna de salida; cada una de las $2^n$ casillas de esa columna puede ser 0 o 1, así que hay $2 \cdot 2 \cdots 2 = 2^{2^n}$ columnas posibles, es decir, $2^{2^n}$ funciones.

**Ejemplo resuelto (cálculo) — Ejemplo 3.** ¿Cuántas filas tiene la tabla de una función de 3 variables, como la $F = xy + z'$ de la Parte III? ¿Cuántas funciones de grado 3 hay?

Con $n = 3$: $2^3 = 8$ filas y $2^{2^3} = 2^8 = 256$ funciones.

| Grado $n$ | Filas $2^n$ | Funciones $2^{2^n}$ |
|:---:|:---:|:---:|
| 1 | 2 | 4 |
| 2 | 4 | 16 |
| 3 | 8 | 256 |
| 4 | 16 | 65 536 |

Con $n = 5$ hay $2^{32} = 4\,294\,967\,296$ funciones, y con $n = 6$, $2^{64}$, cerca de $1{,}8 \times 10^{19}$.

**Ejemplo resuelto (justificación) — Ejemplo 4, las 16 funciones de grado 2.** Escriba las 16 funciones de grado 2 y ubique en ellas las compuertas de la 4.2.

Se numeran de $F_{1}$ a $F_{16}$: si la columna de salidas se lee como un número binario, con la fila $1\ 1$ como la cifra de más peso, $F_k$ es el número $16 - k$. Por ejemplo, las salidas de $F_{2}$, 0 1 1 1, leídas desde la fila $1\ 1$ forman $1110 _{2} = 14 = 16 - 2$.

| Función | Salidas en 00, 01, 10, 11 | Expresión y nombre |
|:---|:---:|:---|
| $F_{1}$ | 1 1 1 1 | $1$, la constante 1 |
| $F_{2}$ | 0 1 1 1 | $x + y$, OR |
| $F_{3}$ | 1 0 1 1 | $x + y'$ |
| $F_{4}$ | 0 0 1 1 | $x$ |
| $F_{5}$ | 1 1 0 1 | $x' + y$ |
| $F_{6}$ | 0 1 0 1 | $y$ |
| $F_{7}$ | 1 0 0 1 | $xy + x'y'$, XNOR |
| $F_{8}$ | 0 0 0 1 | $xy$, AND |
| $F_{9}$ | 1 1 1 0 | $(xy)'$, NAND |
| $F_{10}$ | 0 1 1 0 | $xy' + x'y$, XOR |
| $F_{11}$ | 1 0 1 0 | $y'$, NOT de $y$ |
| $F_{12}$ | 0 0 1 0 | $xy'$ |
| $F_{13}$ | 1 1 0 0 | $x'$, NOT de $x$ |
| $F_{14}$ | 0 1 0 0 | $x'y$ |
| $F_{15}$ | 1 0 0 0 | $x'y'$, NOR |
| $F_{16}$ | 0 0 0 0 | $0$, la constante 0 |

Las siete compuertas de la 4.2 están en la lista: OR, AND, NAND, NOR, XOR, XNOR y las dos NOT. También las funciones de esta lección: la $F = xy'$ del Ejemplo 1 es $F_{12}$, la $G = x + y'$ del Su turno de la Parte II es $F_{3}$, y en la Parte IV, $O_2$ es $F_{10}$ y $O_3$ es $F_{16}$.

**Ejemplo resuelto (modelado) — cajas negras.** ¿Cuántas cajas negras distintas hay, con 2 entradas y 1 salida? ¿Y con 3 entradas?

Una caja negra se describe por su tabla de entrada y salida (4.2, Parte II), así que hay tantas como funciones: 16 con 2 entradas y 256 con 3.

> **Error común — contar $4^n$ o $2^{2n}$ funciones.** Con $n = 1$, $4^1 = 2^{2} = 2^{2^1} = 4$, y con $n = 2$, $4^2 = 2^{4} = 2^{2^2} = 16$: coinciden por casualidad. Con $n = 3$ ya no: $4^3 = 2^6 = 64$, pero hay $2^{2^3} = 256$ funciones. El exponente de la cuenta es el número de filas, $2^n$, no el de variables.
{: .warning }

**Su turno.** ¿Cuántas funciones booleanas de grado 1 hay? Escríbalas.

<details markdown="1">
<summary>Ver la respuesta</summary>

$2^{2^1} = 2^2 = 4$. Con salidas en las filas 0 y 1: $0\ 0$ es la constante 0; $1\ 1$ es la constante 1; $0\ 1$ es $x$; y $1\ 0$ es $x'$.

</details>

**Para fijar:** $2^n$ filas y $2^{2^n}$ funciones; las 16 de grado 2 incluyen todas las compuertas de dos entradas.

---

# Parte VI — Identidades y dualidad

*Lectura: unos 8 minutos.*

Las leyes del álgebra booleana no son nuevas. Son las de la lógica de la [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte II, y las de [Operaciones entre conjuntos e identidades]({{ '/lessons/mod3/clase12/' | relative_url }}), escritas con otros símbolos:

| Idea | En lógica, en conjuntos y en el álgebra booleana |
|:---|:---|
| y | $p \land q$, $A \cap B$, $x \cdot y$ |
| o | $p \lor q$, $A \cup B$, $x + y$ |
| no | $\neg p$, $A'$, $x'$ |
| verdadero, todo | $V$, $U$, $1$ |
| falso, nada | $F$, $\varnothing$, $0$ |
| igual valor | $\equiv$, $=$, $=$ |

Con esa traducción, la tabla de identidades del álgebra booleana es la de la 1.4. Se cumple para todos los valores de $x$, $y$ y $z$ en $B$; la tabla es de consulta.

| Nombre | Producto ($\cdot$) | Suma ($+$) |
|:---|:---|:---|
| Conmutatividad | $x \cdot y = y \cdot x$ | $x + y = y + x$ |
| Asociatividad | $x \cdot (y \cdot z) = (x \cdot y) \cdot z$ | $x + (y + z) = (x + y) + z$ |
| Distributividad | $x \cdot (y + z) = x \cdot y + x \cdot z$ | $x + y \cdot z = (x + y) \cdot (x + z)$ |
| Idempotencia | $x \cdot x = x$ | $x + x = x$ |
| Leyes de De Morgan | $(x \cdot y)' = x' + y'$ | $(x + y)' = x' \cdot y'$ |
| Identidad | $x \cdot 1 = x$ | $x + 0 = x$ |
| Dominación | $x \cdot 0 = 0$ | $x + 1 = 1$ |
| Absorción | $x \cdot (x + y) = x$ | $x + x \cdot y = x$ |
| Complemento | $x \cdot x' = 0$ | $x + x' = 1$ |
{: .tabla-leyes-boole }

La Doble negación tiene una sola forma: $x'' = x$.

**Ejemplo resuelto (cálculo) — una ley en las tres notaciones.** Escriba la Absorción para la suma, $x + x \cdot y = x$, en lógica y en conjuntos.

Con la tabla de los símbolos, el producto es $\land$ o $\cap$, la suma es $\lor$ o $\cup$, y el $=$ de la lógica es $\equiv$:

$$p \lor (p \land q) \equiv p \qquad\qquad A \cup (A \cap B) = A$$

Es la Absorción de la 1.4 y la de los conjuntos: la misma ley con otros símbolos.

**Qué conviene observar.** La Distributividad para la suma no vale con los números: con $x = y = z = 1$, $1 + 1 \cdot 1 = 2$, pero $(1 + 1) \cdot (1 + 1) = 4$. En el álgebra booleana sí vale, porque $1 + 1 = 1$. Una ley se cita con su nombre y su columna: «Identidad para la suma» es $x + 0 = x$.

Cada fila de la tabla tiene dos formas, y cada una se obtiene de la otra con el mismo cambio de símbolos.

> **Dual y principio de dualidad.** El **dual** de una expresión booleana se obtiene intercambiando $+$ con $\cdot$ y $0$ con $1$, sin tocar las variables ni sus primas y conservando la agrupación: se agregan paréntesis donde el cambio de operación cambiaría el orden de las cuentas. El **principio de dualidad** dice que si una igualdad es una identidad, su dual también lo es. Una expresión y su dual, en cambio, no son iguales en general: $x + 1$ vale 1 y su dual, $x \cdot 0$, vale 0.
{: .important }

> **Estrategia — obtener el dual.**
>
> 1. Escriba los paréntesis que la jerarquía deja implícitos: $xy + z$ es $(x \cdot y) + z$.
> 2. Cambie cada $+$ por $\cdot$, cada $\cdot$ por $+$, cada 0 por 1 y cada 1 por 0.
> 3. Deje las variables y las primas como estaban.
> 4. Quite solo los paréntesis que la jerarquía hace innecesarios.
{: .tip }

**Ejemplo resuelto (justificación) — tres duales.** Obtenga el dual de $x + 0 = x$, de $x \cdot (y + z) = x \cdot y + x \cdot z$ y de $xyz' + w$.

| Expresión | Dual |
|:---|:---|
| $x + 0 = x$ | $x \cdot 1 = x$ |
| $x \cdot (y + z) = x \cdot y + x \cdot z$ | $x + (y \cdot z) = (x + y) \cdot (x + z)$ |
| $xyz' + w$ | $(x + y + z') \cdot w$ |

En el tercero, $xyz'$ era un producto que se sumaba a $w$; su dual, $x + y + z'$, va entre paréntesis y se multiplica por $w$. La $z'$ sigue con su prima. Los dos primeros son filas de la tabla de identidades: el dual de una identidad es otra identidad.

> **Error común — el dual sin paréntesis, o con las variables complementadas.** El dual de $xyz' + w$ no es $x + y + z'w$: con $x = 1$ y $w = 0$, $(x + y + z') \cdot w = 0$, mientras que $x + y + z'w = 1$. Tampoco se cambian las variables por sus complementos: el dual de $x + 0$ es $x \cdot 1$, no $x' \cdot 1$.
{: .warning }

<details markdown="1">
<summary>La definición formal de álgebra booleana</summary>

Un álgebra booleana es un conjunto $B$ (no necesariamente $\lbrace 0, 1\rbrace$) con dos operaciones binarias, $+$ y $\cdot$, una operación unaria, $'$, y dos elementos distinguidos, $0$ y $1$, en el que se cumplen, para todo $x$, $y$, $z$ de $B$, cinco pares de leyes: la Conmutatividad, la Asociatividad, la Distributividad, la Identidad y el Complemento. Estas leyes son los axiomas. Las demás de la tabla (Idempotencia, Dominación, Absorción, De Morgan, Doble negación) son teoremas: se demuestran a partir de ellas, como el Ejemplo 5 de la Parte VII demuestra la Idempotencia.

El álgebra de esta lección, con $B = \lbrace 0, 1\rbrace$, es un álgebra booleana. También lo son la lógica proposicional, con $\lor$, $\land$, $\neg$, $F$ y $V$, y los subconjuntos de un universo $U$, con $\cup$, $\cap$, el complemento, $\varnothing$ y $U$: las identidades de la tabla se traducen de una a otra con la tabla de los símbolos.

</details>

**Su turno.** Obtenga el dual de $x(y + 0) = xy$ y el de $x' + yz$.

<details markdown="1">
<summary>Ver la respuesta</summary>

El dual de $x(y + 0) = xy$ es $x + y \cdot 1 = x + y$: el producto de afuera pasa a suma, la suma de adentro a producto y el 0 a 1. El dual de $x' + yz$ es $x' \cdot (y + z)$, con paréntesis, porque $yz$ era un producto que se sumaba a $x'$.

</details>

**Para fijar:** las leyes son las de la 1.4 con otros símbolos, y vienen en pares duales; el dual intercambia $+$ con $\cdot$ y $0$ con $1$, conserva la agrupación y no toca las variables ni sus primas.

---

# Parte VII — Demostrar identidades

*Lectura: unos 7 minutos.*

Una identidad se puede comprobar con la tabla, fila por fila, o demostrar con las leyes, como en la [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte III.

> **Estrategia — demostrar una identidad con las leyes.**
>
> 1. Escriba en la primera línea uno de los dos lados.
> 2. En cada línea nueva, aplique una sola ley a la línea anterior y cite su nombre, su columna (para la suma o para el producto) y el número de esa línea. Una suma o un producto de tres términos sin paréntesis se lee de izquierda a derecha: los dos primeros ya están juntos, y para juntar los dos últimos la Asociatividad va en una línea propia.
> 3. Termine cuando la línea sea el otro lado.
> 4. Si quiere, compruebe con la tabla: la primera columna y la última deben coincidir.
{: .tip }

**Ejemplo resuelto (justificación) — Ejemplo 7.** Demuestre $x + x'y = x + y$ con las leyes y con la tabla.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x + x' \cdot y$ | Lado izquierdo |
| 2 | $(x + x') \cdot (x + y)$ | Distributividad para la suma en (1) |
| 3 | $1 \cdot (x + y)$ | Complemento para la suma en (2) |
| 4 | $(x + y) \cdot 1$ | Conmutatividad para el producto en (3) |
| 5 | $x + y$ | Identidad para el producto en (4) |
{: .tabla-razon }

El paso 4 solo cambia el orden del producto, para que la línea quede con la forma de la Identidad, $x \cdot 1 = x$. **Desde aquí, la Conmutatividad no se escribe** en seis casos: $x' + x = 1$, $x' \cdot x = 0$, $1 \cdot x = x$, $0 + x = x$, $0 \cdot x = 0$ y $1 + x = 1$. En los demás casos sí se escribe.

Con la tabla:

| $x$ | $y$ | $x'y$ | $x + x'y$ | $x + y$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
{: .tabla-verdad }

Las dos últimas columnas coinciden. La línea 1 de la demostración es la columna $x + x'y$, y la línea 5 es la columna $x + y$: los dos métodos prueban lo mismo.

**Qué conviene observar.** Se puede empezar por cualquiera de los dos lados. Cada línea es igual a la anterior, así que la primera es igual a la última, en el orden que sea.

**Ejemplo resuelto (justificación) — Ejemplo 5.** Demuestre la Idempotencia para la suma, $x + x = x$, empezando por el lado derecho.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x$ | Lado derecho |
| 2 | $x + 0$ | Identidad para la suma en (1) |
| 3 | $x + x \cdot x'$ | Complemento para el producto en (2) |
| 4 | $(x + x) \cdot (x + x')$ | Distributividad para la suma en (3) |
| 5 | $(x + x) \cdot 1$ | Complemento para la suma en (4) |
| 6 | $x + x$ | Identidad para el producto en (5) |
{: .tabla-razon }

En los pasos 2 y 3 las leyes se leen de derecha a izquierda: $x = x + 0$ y $0 = x \cdot x'$. La demostración usa solo Identidad, Complemento y Distributividad.

<details markdown="1">
<summary>El dual del Ejemplo 5: $x \cdot x = x$</summary>

Cada paso es el dual del mismo paso del Ejemplo 5:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x$ | Lado derecho |
| 2 | $x \cdot 1$ | Identidad para el producto en (1) |
| 3 | $x \cdot (x + x')$ | Complemento para la suma en (2) |
| 4 | $x \cdot x + x \cdot x'$ | Distributividad para el producto en (3) |
| 5 | $x \cdot x + 0$ | Complemento para el producto en (4) |
| 6 | $x \cdot x$ | Identidad para la suma en (5) |
{: .tabla-razon }

</details>

<details markdown="1">
<summary>Ejemplo 6: la Absorción, $x \cdot (x + y) = x$</summary>

Es la misma ley que la 1.4 demuestra para la lógica en su Parte III, por otro camino:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x \cdot (x + y)$ | Lado izquierdo |
| 2 | $(x + 0) \cdot (x + y)$ | Identidad para la suma en (1) |
| 3 | $(x + 0) \cdot x + (x + 0) \cdot y$ | Distributividad para el producto en (2) |
| 4 | $x \cdot x + (x + 0) \cdot y$ | Identidad para la suma en (3) |
| 5 | $x + (x + 0) \cdot y$ | Idempotencia para el producto en (4) |
| 6 | $x + x \cdot y$ | Identidad para la suma en (5) |
| 7 | $x \cdot 1 + x \cdot y$ | Identidad para el producto en (6) |
| 8 | $x \cdot (1 + y)$ | Distributividad para el producto en (7) |
| 9 | $x \cdot 1$ | Dominación para la suma en (8) |
| 10 | $x$ | Identidad para el producto en (9) |
{: .tabla-razon }

El paso 7 escribe $x$ como $x \cdot 1$ para que $x$ quede como factor común de los dos términos; el paso 8 lo saca (Distributividad leída de derecha a izquierda).

</details>

> **Error común — citar una línea o una ley que no corresponde.** Cada paso cita la línea anterior, no la suya ni una lejana: un paso 5 que diga «en (5)» o «en (1)» no justifica nada. Y la ley citada debe ser la que transforma esa línea en la siguiente: si de $x + x \cdot y$ se pasa a $x$, la ley es la Absorción para la suma, no la Distributividad.
{: .warning }

**Su turno.** Demuestre con las leyes que $(x + y) \cdot (x + y') = x$.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(x + y) \cdot (x + y')$ | Lado izquierdo |
| 2 | $x + y \cdot y'$ | Distributividad para la suma en (1) |
| 3 | $x + 0$ | Complemento para el producto en (2) |
| 4 | $x$ | Identidad para la suma en (3) |
{: .tabla-razon }

En el paso 2, la Distributividad para la suma se lee de derecha a izquierda.

</details>

**Para fijar:** cada línea sale de la anterior por una ley, citada con su columna y su línea; la tabla verifica el resultado.

---

# Parte VIII — Simplificar y verificar

*Lectura: unos 7 minutos.*

Simplificar es demostrar una identidad cuyo lado derecho todavía no se conoce: se parte de la expresión y se aplican leyes hasta llegar a una más corta. El **costo** de un circuito, en esta lección, es el número de compuertas que tiene como se dibuja, contando las NOT. Se cuenta una NOT por cada variable que lleva prima, una sola aunque aparezca en varios términos (su salida se reparte con soldaduras, como en la 4.2), y una por cada paréntesis complementado; y una AND por cada producto y una OR por cada suma, con tantas entradas como factores o términos tengan. Una expresión más corta da un circuito de menor costo.

> **Estrategia — simplificar una expresión.**
>
> 1. Agrupe los términos que comparten un factor (Asociatividad) y sáquelo (Distributividad para el producto).
> 2. Busque $x + x'$ y $x \cdot x'$ (Complemento) y quite los 1 y los 0 que quedan (Identidad y Dominación).
> 3. Si queda la forma $x + x'y$, use el camino del Ejemplo 7: termina en $x + y$.
> 4. Verifique con la tabla y cuente las compuertas antes y después.
{: .tip }

**Ejemplo resuelto (cálculo) — Ejemplo 8.** Simplifique la expresión de abajo y verifique el resultado con la tabla.

$$G(x, y, z) = x'yz + xy'z' + xy'z + xyz' + xyz$$

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x'yz + xy'z' + xy'z + xyz' + xyz$ | Expresión original |
| 2 | $x'yz + ((xy'z' + xy'z) + (xyz' + xyz))$ | Asociatividad para la suma en (1) |
| 3 | $x'yz + (xy'(z' + z) + xy(z' + z))$ | Distributividad para el producto en (2) |
| 4 | $x'yz + (xy' \cdot 1 + xy \cdot 1)$ | Complemento para la suma en (3) |
| 5 | $x'yz + (xy' + xy)$ | Identidad para el producto en (4) |
| 6 | $x'yz + x(y' + y)$ | Distributividad para el producto en (5) |
| 7 | $x'yz + x \cdot 1$ | Complemento para la suma en (6) |
| 8 | $x'yz + x$ | Identidad para el producto en (7) |
| 9 | $x + x'yz$ | Conmutatividad para la suma en (8) |
| 10 | $x + x'(yz)$ | Asociatividad para el producto en (9) |
| 11 | $(x + x') \cdot (x + yz)$ | Distributividad para la suma en (10) |
| 12 | $1 \cdot (x + yz)$ | Complemento para la suma en (11) |
| 13 | $x + yz$ | Identidad para el producto en (12) |
{: .tabla-razon }

Los pasos 9 a 13 son el camino del Ejemplo 7, con $yz$ en el lugar de $y$.

**Verificación.** $G$ es una suma de mintérminos: $x'yz$ es la fila 011, de índice 3, y los otros cuatro son las filas 4, 5, 6 y 7. Así que $G = 1$ exactamente en las filas 3 a 7. Y $x + yz$ vale 1 cuando $x = 1$ (filas 4 a 7) o cuando $y = z = 1$ (filas 3 y 7): en las mismas filas.

| *i* | *x* | *y* | *z* | *G* | *x + yz* |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 2 | 0 | 1 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 1 |
| 6 | 1 | 1 | 0 | 1 | 1 |
| 7 | 1 | 1 | 1 | 1 | 1 |
{: .tabla-verdad }

**Ejemplo resuelto (modelado) — el ahorro.** ¿Cuánto cuesta cada circuito?

| Expresión | Compuertas | Costo |
|:---|:---|:---:|
| $G$, como está escrita | 3 NOT, 5 AND de tres entradas y 1 OR de cinco entradas | 9 |
| $x + yz$ | 1 AND de dos entradas y 1 OR de dos entradas | 2 |

La misma tabla, con 7 compuertas menos.

**Qué conviene observar.** Una cadena larga se equivoca con facilidad. La tabla, o un programa que la recorra, confirma que la expresión simplificada es igual a la original.

**Su turno.** Demuestre con las leyes la identidad de la Parte IV: $x'y + xy' + xy = x + y$.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x'y + xy' + xy$ | Lado izquierdo |
| 2 | $x'y + (xy' + xy)$ | Asociatividad para la suma en (1) |
| 3 | $x'y + x(y' + y)$ | Distributividad para el producto en (2) |
| 4 | $x'y + x \cdot 1$ | Complemento para la suma en (3) |
| 5 | $x'y + x$ | Identidad para el producto en (4) |
| 6 | $x + x'y$ | Conmutatividad para la suma en (5) |
| 7 | $(x + x') \cdot (x + y)$ | Distributividad para la suma en (6) |
| 8 | $1 \cdot (x + y)$ | Complemento para la suma en (7) |
| 9 | $x + y$ | Identidad para el producto en (8) |
{: .tabla-razon }

</details>

**Para fijar:** simplificar es encadenar leyes hasta una expresión más corta; la tabla lo verifica y el conteo de compuertas mide el ahorro.

---

## Para profundizar

*Este bloque no se evalúa.*

**Simplificar con método.** Las leyes simplifican, pero no dicen qué ley conviene aplicar en cada paso. En 1953, Maurice Karnaugh publicó un método gráfico, los mapas de Karnaugh, que ordena la tabla de modo que los términos que se pueden juntar quedan uno al lado del otro, como los vértices vecinos del cubo de la Parte III.

**Otras álgebras booleanas.** La definición formal plegada en la Parte VI admite otros conjuntos. Rosen la presenta en §12.1, con los subconjuntos de un universo como ejemplo, y los mapas de Karnaugh en §12.4.

---

# 🗂️ Expediente Sensores — El panel de menos compuertas

*Este bloque aplica —no explica— los conceptos ya vistos.*

Volvamos al equipo. El panel de la 4.2 tiene la expresión

$$f = y + \big((x + y')' + (x + z)\big)'$$

y el proveedor ofrece $y + x'z'$.

**Paso 1, la pregunta.** ¿Son iguales las dos funciones? Con las leyes se puede responder sin armar el circuito.

**Paso 2, la cadena.** Con la Estrategia de la Parte VIII:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $y + ((x + y')' + (x + z))'$ | Expresión del panel |
| 2 | $y + (x + y')'' \cdot (x + z)'$ | De Morgan para la suma en (1) |
| 3 | $y + (x + y') \cdot (x + z)'$ | Doble negación en (2) |
| 4 | $y + (x + y') \cdot (x' \cdot z')$ | De Morgan para la suma en (3) |
| 5 | $(y + (x + y')) \cdot (y + x'z')$ | Distributividad para la suma en (4) |
| 6 | $(y + (y' + x)) \cdot (y + x'z')$ | Conmutatividad para la suma en (5) |
| 7 | $((y + y') + x) \cdot (y + x'z')$ | Asociatividad para la suma en (6) |
| 8 | $(1 + x) \cdot (y + x'z')$ | Complemento para la suma en (7) |
| 9 | $1 \cdot (y + x'z')$ | Dominación para la suma en (8) |
| 10 | $y + x'z'$ | Identidad para el producto en (9) |
{: .tabla-razon }

La expresión del proveedor es igual a la del panel: los dos circuitos dan la misma tabla.

**Paso 3, la verificación.** Con $y + x'z'$: si $y = 1$, vale 1 (filas 2, 3, 6 y 7); si $y = 0$, vale 1 solo con $x = z = 0$ (fila 0). Son las filas 0, 2, 3, 6 y 7, las cinco en las que se enciende la luz del panel según la tabla de la 4.2.

**Paso 4, un paso más.** De Morgan para la suma, leída de derecha a izquierda, cambia $x'z'$ por $(x + z)'$:

$$y + x'z' = y + (x + z)'$$

El circuito de $y + (x + z)'$ tiene una OR para $x + z$, una NOT y una OR final (Figura 5).

![Un circuito con entradas x, y y z y salida f. x y z entran a una OR; su salida pasa por una NOT; la salida de la NOT e y entran a una segunda OR, cuya salida es f.]({{ '/assets/images/lessons/mod4/clase24/c03-panel-simplificado.svg' | relative_url }})

*Figura 5. El panel nuevo: $f = y + (x + z)'$, con tres compuertas.*

**Paso 5, el ahorro.**

| Circuito | Compuertas | Costo |
|:---|:---|:---:|
| El panel de la 4.2 | 3 NOT y 4 OR | 7 |
| La oferta, $y + x'z'$ | 2 NOT, 1 AND y 1 OR | 4 |
| $y + (x + z)'$ | 2 OR y 1 NOT | 3 |

Con compuertas NOT, AND y OR de dos entradas, 3 es lo menos posible. La función depende de $x$, de $y$ y de $z$, y vale 1 en la fila $0\ 0\ 0$. Un circuito de una o dos compuertas que tenga alguna NOT recibe a lo sumo dos de las tres entradas (si son dos compuertas, una entra en la otra); y uno hecho solo de AND y OR da 0 cuando todas sus entradas valen 0. Si la planta acepta la NOR de la 4.2, la OR y la NOT del medio son una sola NOR, y el panel queda con 2 compuertas.

> **Conexión con computación — el panel y sus versiones en Python.** La función `panel` sigue la expresión de la 4.2; `oferta` y `nuevo` son las dos simplificaciones. Python recorre las ocho filas y compara.
>
> ```python
> from itertools import product
>
> def panel(x, y, z):
>     """f = y + ((x + y')' + (x + z))', el panel de la 4.2."""
>     return int(y or not ((not (x or not y)) or (x or z)))
>
> def oferta(x, y, z):
>     """f = y + x'z', la oferta del proveedor."""
>     return int(y or ((not x) and (not z)))
>
> def nuevo(x, y, z):
>     """f = y + (x + z)', el circuito de tres compuertas."""
>     return int(y or not (x or z))
>
> filas = list(product([0, 1], repeat=3))
> assert [panel(x, y, z) for x, y, z in filas] == [1, 0, 1, 1, 0, 0, 1, 1]
> assert all(panel(x, y, z) == oferta(x, y, z) == nuevo(x, y, z) for x, y, z in filas)
> print("todo PASA")
> ```
>
> El programa revisa las ocho combinaciones, todas las que hay: aquí la comparación por fuerza bruta sí es una prueba completa.
{: .tip }

## Veredicto — El equipo cierra el caso

El equipo escribe en el canal de la planta:

> *"La oferta del proveedor es correcta: y + x'z' da la misma tabla que el panel, y lo probamos con las leyes del álgebra booleana y con la tabla. Pero se puede más barato: y + (x + z)' usa tres compuertas en lugar de siete, y dos si aceptan una NOR."*

La planta responde con un pedido nuevo: una alarma para otra sala, descrita solo en palabras, sin circuito ni tabla. Para pasar de una descripción a la tabla, y de la tabla a una expresión escrita con un método fijo, hace falta la 4.4 Formas canónicas y diseño.

---

## Errores frecuentes — repaso rápido

| Error | Dónde se explica | Por qué está mal |
|:---|:---|:---|
| Comprobar la igualdad con algunas filas | Parte IV | Iguales exige todas las filas; distintas, una sola |
| Contar $4^n$ o $2^{2n}$ funciones | Parte V | Hay $2^{2^n}$: el exponente es el número de filas |
| El dual sin paréntesis o con las variables complementadas | Parte VI | El dual conserva la agrupación y no toca las variables ni sus primas |
| Citar una línea o una ley que no corresponde | Parte VII | Cada paso aplica una ley a la línea anterior |

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Conjunto booleano | Los valores del álgebra | $B = \lbrace 0, 1\rbrace$, con $1 + 1 = 1$ |
| Función booleana de grado $n$ | Una salida para cada fila | $F\colon B^n \to B$, con $2^n$ filas |
| Índice de una fila | Nombrar las filas | La fila leída en binario: $1\ 0\ 1$ es la 5 |
| Cubo | Ver las filas de 3 variables | Vértices unidos por una arista exactamente cuando difieren en un bit |
| Funciones iguales | Comparar dos expresiones | Coinciden en todas las filas |
| Conteo | Cuántas funciones hay | $2^{2^n}$ funciones de grado $n$; 16 de grado 2 |
| Dual | Pasar de una ley a su pareja | $+$ con $\cdot$ y $0$ con $1$, intercambiados; la agrupación se conserva y las variables y sus primas no se tocan |
| Demostrar y simplificar | Probar una identidad o abaratar un circuito | Una ley por línea, citada; verificar con la tabla |

## Ejercicios propuestos

Van por Partes. La autoevaluación de esta lección está en [Autoevaluación 24 - 4.3 Álgebra booleana]({{ '/lessons/mod4/clase24_autoevaluacion/' | relative_url }}), y el taller, en [Taller 11 - Álgebra booleana]({{ '/resources/talleres/taller11/' | relative_url }}).

**Parte I — De la lógica al álgebra booleana**

**P1.** *(cálculo)* Traduzca $(F \lor \neg F) \land V \equiv V$ a una igualdad del álgebra booleana y compruébela.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** $(0 + 0') \cdot 1 = 1$. Comprobación: $(0 + 0') \cdot 1 = (0 + 1) \cdot 1 = 1 \cdot 1 = 1$.

</details>

**Parte II — Funciones booleanas**

**P2.** *(cálculo)* Construya la tabla con índice de $F(x, y) = x' + y$ y diga en qué filas vale 0.

**P3.** *(justificación)* ¿Es booleana la regla $S(x, y) = x + y$, con la suma de números? ¿Y $M(x, y) = $ el mayor de $x$ e $y$?

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P2.**

| *i* | *x* | *y* | *x'* | *F* |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 2 | 1 | 0 | 0 | 0 |
| 3 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

$F$ vale 0 solo en la fila de índice 2.

**P3.** $S$ no lo es: $S(1, 1) = 2$, que no está en $B$. $M$ sí: da 0, 1, 1, 1 en las filas 0 a 3, una sola salida en $B$ por fila; es la OR, $x + y$.

</details>

**Parte III — Una función, varias representaciones**

**P4.** *(cálculo)* Construya la tabla con índice de $F(x, y, z) = xz' + y$ y diga qué vértices del cubo se marcan.

**P5.** *(modelado)* ¿Cuántas compuertas tiene el circuito de la suma de mintérminos de la $F$ de P4, y cuántas el de $xz' + y$?

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P4.**

| *i* | *x* | *y* | *z* | *xz'* | *F* |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 2 | 0 | 1 | 0 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 | 1 |
| 4 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 0 | 0 |
| 6 | 1 | 1 | 0 | 1 | 1 |
| 7 | 1 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

Se marcan los vértices 010, 011, 100, 110 y 111.

**P5.** La suma de mintérminos tiene cinco productos, $x'yz' + x'yz + xy'z' + xyz' + xyz$, en los que aparecen $x'$, $y'$ y $z'$: 3 NOT, 5 AND de tres entradas y 1 OR de cinco entradas, 9 compuertas. $xz' + y$ necesita 1 NOT, 1 AND y 1 OR: 3 compuertas.

</details>

**Parte IV — Igualdad y operaciones**

**P6.** *(cálculo)* ¿Son equivalentes $xy + x'y'$ y $(x + y') \cdot (x' + y)$?

**P7.** *(cálculo)* Con $F = x + y$ y $G = xy$, obtenga las tablas de $F'$, $F + G$ y $F \cdot G$, y diga a qué expresión más corta es igual cada una.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P6.** Sí. En las filas $0\ 0$, $0\ 1$, $1\ 0$, $1\ 1$, $xy + x'y'$ vale 1, 0, 0, 1, y $(x + y') \cdot (x' + y)$ vale $1 \cdot 1 = 1$, $0 \cdot 1 = 0$, $1 \cdot 0 = 0$ y $1 \cdot 1 = 1$. Coinciden en las cuatro filas: las dos son la XNOR.

**P7.** $F$ vale 0, 1, 1, 1 y $G$ vale 0, 0, 0, 1. $F'$ vale 1, 0, 0, 0: es $x'y'$, la NOR. $F + G$ vale 0, 1, 1, 1: es $x + y$. $F \cdot G$ vale 0, 0, 0, 1: es $xy$.

</details>

**Parte V — ¿Cuántas funciones hay?**

**P8.** *(cálculo)* ¿Cuántas filas y cuántas funciones hay con 5 variables?

**P9.** *(justificación)* ¿Cuántas de las 16 funciones de grado 2 valen 1 en la fila $1\ 1$? ¿Cuáles son?

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P8.** $2^5 = 32$ filas y $2^{32} = 4\,294\,967\,296$ funciones.

**P9.** Ocho: la salida de la fila $1\ 1$ está fija en 1 y las otras tres salidas son libres, $2^3 = 8$. Son $F_{1}$ a $F_{8}$.

</details>

**Parte VI — Identidades y dualidad**

**P10.** *(cálculo)* Obtenga el dual de $(x + y) \cdot (x' + 1)$.

**P11.** *(justificación)* Escriba el dual de la Absorción para la suma, $x + x \cdot y = x$, y diga por qué también es una identidad.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P10.** $xy + x' \cdot 0$: cada suma pasa a producto, el producto de afuera a suma y el 1 a 0; la jerarquía hace innecesarios los paréntesis.

**P11.** $x \cdot (x + y) = x$, la Absorción para el producto. Es una identidad por el principio de dualidad: es el dual de una identidad.

</details>

**Parte VII — Demostrar identidades**

**P12.** *(justificación)* Demuestre con las leyes que $x' \cdot (x + y) = x'y$.

**P13.** *(justificación)* Demuestre con las leyes que $(x + y') \cdot y = xy$.

<details markdown="1">
<summary>Solucionario de la Parte VII</summary>

**P12.**

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x' \cdot (x + y)$ | Lado izquierdo |
| 2 | $x' \cdot x + x' \cdot y$ | Distributividad para el producto en (1) |
| 3 | $0 + x' \cdot y$ | Complemento para el producto en (2) |
| 4 | $x' \cdot y$ | Identidad para la suma en (3) |
{: .tabla-razon }

**P13.**

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(x + y') \cdot y$ | Lado izquierdo |
| 2 | $y \cdot (x + y')$ | Conmutatividad para el producto en (1) |
| 3 | $y \cdot x + y \cdot y'$ | Distributividad para el producto en (2) |
| 4 | $y \cdot x + 0$ | Complemento para el producto en (3) |
| 5 | $y \cdot x$ | Identidad para la suma en (4) |
| 6 | $x \cdot y$ | Conmutatividad para el producto en (5) |
{: .tabla-razon }

</details>

**Parte VIII — Simplificar y verificar**

**P14.** *(modelado)* Simplifique $xy + xy' + x'y'$, verifique con la tabla y compare el costo de los dos circuitos.

<details markdown="1">
<summary>Solucionario de la Parte VIII</summary>

**P14.**

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $xy + xy' + x'y'$ | Expresión original |
| 2 | $x(y + y') + x'y'$ | Distributividad para el producto en (1) |
| 3 | $x \cdot 1 + x'y'$ | Complemento para la suma en (2) |
| 4 | $x + x'y'$ | Identidad para el producto en (3) |
| 5 | $(x + x') \cdot (x + y')$ | Distributividad para la suma en (4) |
| 6 | $1 \cdot (x + y')$ | Complemento para la suma en (5) |
| 7 | $x + y'$ | Identidad para el producto en (6) |
{: .tabla-razon }

En las filas $0\ 0$, $0\ 1$, $1\ 0$, $1\ 1$, la expresión original vale 1, 0, 1, 1 y $x + y'$ también. La original necesita 2 NOT, 3 AND y 1 OR de tres entradas, 6 compuertas; $x + y'$, 1 NOT y 1 OR, 2 compuertas.

</details>

**Anote su duda para la clase:** ¿qué le costó más: decidir qué ley aplicar en un paso, o escribir el dual con sus paréntesis?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §12.1, «Boolean Functions»: las expresiones y funciones booleanas, su conteo, las identidades, la dualidad y la definición formal de álgebra booleana; §12.4, «Minimization of Circuits»: los mapas de Karnaugh.
- Boole, G. (1854). *An Investigation of the Laws of Thought*. Walton and Maberly. En inglés. La obra en la que Boole escribió la lógica con símbolos algebraicos.
- Karnaugh, M. (1953). *The Map Method for Synthesis of Combinational Logic Circuits*. *Transactions of the American Institute of Electrical Engineers, Part I*, 72. En inglés. El método de Para profundizar.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
