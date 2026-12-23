---
layout: default
title: "Relaciones: definición, representaciones y conteo"
parent: Conjuntos y Relaciones
nav_order: 6
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Quién compró qué
{: .no_toc }
### Relación binaria; relación sobre un conjunto; pares, flechas y matriz; cuántas relaciones hay
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 14]({{ '/lessons/mod3/clase14/' | relative_url }}) el equipo armó la tabla de recomendaciones: los 24 pares de $U \times K$, cada usuario frente a cada producto. Pero solo algunos de esos pares son compras reales: $(\text{ana}, \text{termo})$ sí, $(\text{beto}, \text{termo})$ no.

## El caso — el historial de compras

Los usuarios siguen siendo $U = \lbrace \text{ana}, \text{beto}, \text{carla}, \text{diego}, \text{eva}, \text{frank}\rbrace $ y el catálogo piloto, $K = \lbrace \text{cuaderno}, \text{lápiz}, \text{mochila}, \text{termo}\rbrace $. Hasta hoy se registraron cinco compras: ana compró un termo y un cuaderno, carla un lápiz, eva un termo y frank un cuaderno. Mercadeo pide:

1. Guardar el historial sin guardar los 24 pares del catálogo cruzado.
2. Un tablero que muestre de un vistazo quién compró qué, con una fila por usuario y una columna por producto.
3. Beto quiere saber cuántos historiales distintos podrían haberse registrado con estos 6 usuarios y 4 productos.

El historial no es $U \times K$ completo: es una **parte** de él. Esta clase le da nombre a esa parte.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Subconjunto | $A \subseteq B$ si todo elemento de $A$ está en $B$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte II |
| Conjunto potencia | $\mathcal{P}(A)$ reúne todos los subconjuntos de $A$; si $\lvert A \rvert = n$, tiene $2^n$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VIII |
| Par ordenado | $(a, b) = (c, d)$ si y solo si $a = c$ y $b = d$; por eso $(1, 2) \neq (2, 1)$ | [Clase 14]({{ '/lessons/mod3/clase14/' | relative_url }}), Parte I |
| Producto cartesiano | $A \times B$: todos los pares $(a, b)$ con $a \in A$ y $b \in B$; $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ | [Clase 14]({{ '/lessons/mod3/clase14/' | relative_url }}), Partes III y V |
| Tabla de doble entrada | Una fila por cada elemento de $A$, una columna por cada elemento de $B$ | [Clase 14]({{ '/lessons/mod3/clase14/' | relative_url }}), Parte III |
| Predicado de dos variables | $P(x, y)$ se vuelve verdadero o falso cuando se fijan $x$ y $y$ | [2.1 Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }}), Partes II y IV |

**Al terminar esta clase, usted podrá:**

- **Reconocer** una relación de $A$ en $B$ como cualquier subconjunto de $A \times B$, **construirla** a partir de una propiedad o de una lista de pares, y **distinguir** una relación de $A$ en $B$ de una relación sobre un conjunto.
- **Pasar** una relación finita entre sus escrituras: pares, diagrama de flechas y matriz.
- **Contar** cuántas relaciones hay de $A$ en $B$ y sobre un conjunto, sin confundir ese número con el número de pares.

Las diapositivas de esta clase son las de [Relaciones (parte 1)]({{ '/assets/slides/clase15.pdf' | relative_url }}) (PDF), hasta el conteo de relaciones. El dominio, el rango, la inversa y las funciones se estudian en la [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}).

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — De todas las flechas a algunas

Si se dibuja una flecha por cada par de $A \times B$, el producto cartesiano son **todas** las flechas posibles. Una relación es quedarse con **algunas**.

> **Relación binaria.** Sean $A$ y $B$ conjuntos. Una **relación** de $A$ en $B$ es cualquier subconjunto del producto cartesiano:
>
> $$R \subseteq A \times B$$
>
> Si $(x, y) \in R$, se escribe $x \mathrel{R} y$ y se lee «$x$ está relacionado con $y$». Si $(x, y) \notin R$, se escribe $\neg(x \mathrel{R} y)$, o se tacha la $R$. Se llama **binaria** porque relaciona elementos de a pares.
{: .important }

**Ejemplo resuelto — una lista de pares.** Sean $A = \lbrace 0, 1, 2\rbrace $ y $B = \lbrace a, b\rbrace $. El producto $A \times B$ tiene $3 \cdot 2 = 6$ pares. Se elige

$$R = \lbrace (0, a), (0, b), (1, a), (2, b)\rbrace $$

<img src="{{ '/assets/images/lessons/mod3/clase15/todas-y-algunas.svg' | relative_url }}" alt="Conjunto A con 0, 1 y 2 a la izquierda; conjunto B con a y b a la derecha. Las 6 flechas de A × B están dibujadas: cuatro en azul continuo, 0 a a, 0 a b, 1 a a y 2 a b, que son los pares de R; dos en gris discontinuo, 1 a b y 2 a a, que no están en R." width="260" style="display: block; margin: 0 auto;">

1. Cada par de $R$ está en $A \times B$, así que $R$ es una relación de $A$ en $B$.
2. $0 \mathrel{R} a$, porque $(0, a) \in R$. En cambio, $\neg(1 \mathrel{R} b)$: el par $(1, b)$ está en $A \times B$, pero no se eligió.
3. Para dar esta relación no hizo falta ninguna regla: basta la lista de pares.

Los dos casos extremos también son relaciones: $\varnothing$, que no tiene ningún par, y $A \times B$ completo, que los tiene todos. Los dos son subconjuntos de $A \times B$.

**Ejemplo resuelto — una relación dada por una propiedad.** Muchas veces los pares se eligen con un predicado $P(x, y)$:

$$R = \lbrace (x, y) \in A \times B \mid P(x, y)\rbrace $$

En el modelo de **pigmentos** (el de la pintura, no el de la luz de una pantalla de la Clase 14), los colores primarios son $A = \lbrace \text{azul}, \text{rojo}, \text{amarillo}\rbrace $ y los secundarios, $B = \lbrace \text{verde}, \text{morado}, \text{naranja}\rbrace $. Con $P(x, y)$: «$x$ es un componente de $y$», y sabiendo que verde = azul + amarillo, morado = azul + rojo y naranja = amarillo + rojo:

1. **Producto:** $A \times B$ tiene $3 \cdot 3 = 9$ pares.
2. **Propiedad:** se revisa cada par. $(\text{azul}, \text{verde})$ la cumple; $(\text{azul}, \text{naranja})$ no.
3. **Selección:** quedan los 6 pares que la cumplen:

$$R = \lbrace (\text{azul}, \text{verde}), (\text{azul}, \text{morado}), (\text{rojo}, \text{morado}), (\text{rojo}, \text{naranja}), (\text{amarillo}, \text{verde}), (\text{amarillo}, \text{naranja})\rbrace $$

> **Duda frecuente — ¿el procedimiento es siempre producto, propiedad y selección?** Sí, cuando la relación viene dada por una propiedad: se forma $A \times B$, se revisa la propiedad en cada par y se anotan los que la cumplen. Cuando la relación viene dada como lista, ya está seleccionada.
{: .note }

> **Error común — creer que una relación necesita una regla.** Cualquier subconjunto de $A \times B$ es una relación, aunque nadie sepa escribir una propiedad para él. La $R$ del primer ejemplo es una lista de cuatro pares y es una relación de pleno derecho.
{: .warning }

> **Duda frecuente — ¿no se habló ya de «relaciones» en la Clase 11?** En la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) se compararon **conjuntos**: si uno es subconjunto de otro, si son iguales. Aquí «relación» es un término técnico: un **conjunto de pares**. La comparación $\subseteq$ entre conjuntos es un ejemplo de relación en este sentido, pero la palabra ahora significa algo preciso.
{: .note }

**Verifique usted mismo antes de seguir:** con $A = \lbrace 1, 2\rbrace $ y $B = \lbrace x, y, z\rbrace $, ¿es $\lbrace (1, x), (2, x)\rbrace $ una relación de $A$ en $B$? ¿Y $\lbrace (x, 1)\rbrace $?

<details markdown="1">
<summary>Ver respuesta</summary>

$\lbrace (1, x), (2, x)\rbrace $ sí: sus dos pares están en $A \times B$. $\lbrace (x, 1)\rbrace $ no es una relación de $A$ en $B$, porque $(x, 1) \notin A \times B$ (su primera componente no está en $A$). Sí es una relación de $B$ en $A$.

</details>

---

# Parte II — Una relación, varias escrituras

Una misma relación finita se puede escribir de varias maneras. Todas dicen lo mismo; cada una sirve para algo distinto.

**Ejemplo resuelto — la relación $a + b = 4$.** Sean $A = \lbrace 0, 1, 2, 3, 4\rbrace $ y $B = \lbrace 0, 1, 2, 3\rbrace $, con $\lvert A \times B \rvert = 5 \cdot 4 = 20$, y sea $R$ la relación de $A$ en $B$ dada por $(a, b) \in R$ si y solo si $a + b = 4$.

1. **Pares ordenados.** Para cada $a \in A$ se busca el $b \in B$ con $a + b = 4$. Para $a = 0$ haría falta $b = 4$, que no está en $B$:

   $$R = \lbrace (1, 3), (2, 2), (3, 1), (4, 0)\rbrace $$

2. **Tabla.** Una columna para la primera componente y otra para la segunda: una fila por par, como en una tabla de una base de datos.

   | $a$ | $b$ |
   |:---:|:---:|
   | 1 | 3 |
   | 2 | 2 |
   | 3 | 1 |
   | 4 | 0 |

3. **Diagrama de flechas.** Los elementos de $A$ a la izquierda, los de $B$ a la derecha y una flecha por cada par:

   <img src="{{ '/assets/images/lessons/mod3/clase15/suma-cuatro.svg' | relative_url }}" alt="Conjunto A con 0, 1, 2, 3 y 4 a la izquierda; conjunto B con 0, 1, 2 y 3 a la derecha. Cuatro flechas: 1 a 3, 2 a 2, 3 a 1 y 4 a 0. Del 0 de A no sale ninguna flecha." width="260" style="display: block; margin: 0 auto;">

4. **Matriz de la relación.** Es la tabla de doble entrada de la Clase 14, con una marca en cada casilla cuyo par está en $R$. Con una X en lugar del 1 se llama a veces *tabla matricial*.

> **Matriz de una relación.** Si $A = \lbrace a_1, \dots, a_m\rbrace $ y $B = \lbrace b_1, \dots, b_n\rbrace $, la **matriz** $M_R$ de una relación $R \subseteq A \times B$ tiene $m$ filas (una por cada elemento de $A$, en ese orden) y $n$ columnas (una por cada elemento de $B$). La casilla de la fila $i$ y la columna $j$ vale 1 si $(a_i, b_j) \in R$, y 0 si no.
{: .important }

Con las filas $a = 0, 1, 2, 3, 4$ y las columnas $b = 0, 1, 2, 3$:

$$M_R = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{bmatrix}$$

La fila del 0 es toda ceros: del 0 no sale ninguna flecha. La fila del 1 tiene su 1 en la última columna, la de $b = 3$: es el par $(1, 3)$.

**Ejemplo resuelto — la relación $a = b$.** Con los mismos $A$ y $B$, $R = \lbrace (0, 0), (1, 1), (2, 2), (3, 3)\rbrace $. El 4 no tiene pareja, porque $4 \notin B$:

$$M_R = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

> **Error común — poner el 1 en la casilla equivocada o intercambiar filas y columnas.** En el ejemplo $a = b$, en la fila del 3, el 1 va en la columna $b = 3$ (la cuarta): `0 0 0 1`, no `0 0 1 0`. La fila `0 0 1 0` diría que el par es $(3, 2)$. Y si se ponen los elementos de $B$ como filas, sale la matriz traspuesta, de 4 filas y 5 columnas, que describe otra relación (la inversa, que se verá en la Clase 16). Por eso siempre se declara qué va en las filas y qué en las columnas.
{: .warning }

**Verifique usted mismo antes de seguir:** escriba la matriz $M_R$ de la relación $R = \lbrace (0, a), (0, b), (1, a), (2, b)\rbrace $ de la Parte I, con las filas $0, 1, 2$ y las columnas $a, b$. ¿Cuántos unos tiene?

<details markdown="1">
<summary>Ver respuesta</summary>

$$M_R = \begin{bmatrix} 1 & 1 \\ 1 & 0 \\ 0 & 1 \end{bmatrix}$$

Tiene 4 unos, uno por cada par de $R$. La fila del 0 tiene dos unos porque del 0 salen dos flechas.

</details>

---

# Parte III — Relaciones sobre un conjunto

Muchas veces los dos elementos del par vienen del mismo conjunto: personas que conocen a personas, paradas de bus unidas por un tramo directo, números que dividen a números.

> **Relación sobre un conjunto.** Una **relación sobre** $A$ es una relación de $A$ en $A$, es decir, un subconjunto de $A \times A$.
{: .important }

**Ejemplo resuelto — la divisibilidad.** Sea $A = \lbrace 1, 2, 3, 4\rbrace $ y sea $R$ la relación sobre $A$ dada por: $(a, b) \in R$ si y solo si $a$ divide a $b$. «$a$ divide a $b$» (con $a \neq 0$) significa que $b$ es múltiplo de $a$: el residuo de dividir $b$ entre $a$ es 0. En Python, `b % a == 0`.

1. **Producto:** $A \times A$ tiene $4 \cdot 4 = 16$ pares.
2. **Propiedad, par por par:** $(2, 4) \in R$, porque $4$ entre $2$ deja residuo $0$; $(2, 3) \notin R$, porque $3$ entre $2$ deja residuo $1$; $(3, 1) \notin R$, porque $1$ entre $3$ da cociente $0$ y residuo $1$.
3. **Selección:**

$$R = \lbrace (1, 1), (1, 2), (1, 3), (1, 4), (2, 2), (2, 4), (3, 3), (4, 4)\rbrace $$

> **Duda frecuente — ¿se calcula `b % a` o `a % b`?** En «$a$ divide a $b$», $a$ es el divisor. Se divide $b$ entre $a$, es decir, `b % a`, y si el residuo es 0 el par $(a, b)$ está en la relación. Con `a % b` se estaría preguntando si $b$ divide a $a$, que es otra relación: daría $(2, 1)$ en lugar de $(1, 2)$.
{: .note }

**Ejemplo resuelto — las horas del reloj.** Sea $A = \lbrace 1, 2, \dots, 12\rbrace $, las horas de un reloj de manecillas, y sea $R$ la relación sobre $A$ dada por: $(x, y) \in R$ si y solo si $y$ es la hora siguiente a $x$. Con el residuo se escribe $y = (x \bmod 12) + 1$, donde $x \bmod 12$ es el residuo de dividir $x$ entre 12 (en Python, `x % 12`):

- $x = 2$: $(2 \bmod 12) + 1 = 2 + 1 = 3$, luego $(2, 3) \in R$.
- $x = 12$: $(12 \bmod 12) + 1 = 0 + 1 = 1$, luego $(12, 1) \in R$. Después de las 12 viene la 1.
- $x = 6$: $(6 \bmod 12) + 1 = 7$, luego $(6, 7) \in R$. Como el 6 tiene una sola hora siguiente, $(6, 6) \notin R$.

$$R = \lbrace (1, 2), (2, 3), (3, 4), (4, 5), (5, 6), (6, 7), (7, 8), (8, 9), (9, 10), (10, 11), (11, 12), (12, 1)\rbrace $$

De los $12 \cdot 12 = 144$ pares de $A \times A$, la relación tiene 12.

> **Duda frecuente — ¿no deberían ser 24 horas?** El ejemplo usa un reloj de manecillas, de 12 horas, así que $A$ tiene 12 elementos y la fórmula cierra el ciclo después de las 12. Con 24 horas, el conjunto sería otro y la fórmula, $y = (x \bmod 24) + 1$ sobre $\lbrace 1, \dots, 24\rbrace $.
{: .note }

Una red de amigos (personas que conocen a personas) y un mapa de rutas de bus (paradas unidas por un tramo directo) también son relaciones sobre un conjunto. Más adelante en el módulo se dibujan con flechas entre los elementos de un solo conjunto.

---

# Parte IV — ¿Cuántas relaciones hay?

Para armar una relación de $A$ en $B$ se decide, par por par, si el par **entra o no entra**. Si $\lvert A \rvert = m$ y $\lvert B \rvert = n$, hay $m \cdot n$ pares y dos opciones para cada uno.

> **Número de relaciones.** Si $A$ y $B$ son finitos, con $\lvert A \rvert = m$ y $\lvert B \rvert = n$, el número de relaciones de $A$ en $B$ es el número de subconjuntos de $A \times B$:
>
> $$\lvert \mathcal{P}(A \times B) \rvert = 2^{\lvert A \times B \rvert} = 2^{m n}$$
>
> Sobre un conjunto $A$ con $\lvert A \rvert = n$ hay $2^{n^2}$ relaciones.
{: .important }

**Ejemplo resuelto — todas las relaciones de un caso pequeño.** Sean $A = \lbrace 0, 1\rbrace $ y $B = \lbrace a\rbrace $, con $A \times B = \lbrace (0, a), (1, a)\rbrace $. Hay $2^{2 \cdot 1} = 4$ relaciones. En la tabla, 1 significa que el par está en la relación y 0 que no está:

| $(0, a)$ | $(1, a)$ | Relación |
|:---:|:---:|:---|
| 0 | 0 | $R_1 = \varnothing$ |
| 1 | 0 | $R_2 = \lbrace (0, a)\rbrace $ |
| 0 | 1 | $R_3 = \lbrace (1, a)\rbrace $ |
| 1 | 1 | $R_4 = \lbrace (0, a), (1, a)\rbrace $ |

Cada fila es una cadena de bits, como las de los subconjuntos de la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) (Parte VIII): contar relaciones es contar subconjuntos de $A \times B$.

**Ejemplos de esta clase, contados sin listar:**

| Relación | Conjuntos | Pares | Relaciones posibles |
|:---|:---|:---:|:---|
| Componentes de colores (Parte I) | $\lvert A \rvert = 3$, $\lvert B \rvert = 3$ | 9 | $2^{9} = 512$ |
| La lista de pares de la Parte I | $\lvert A \rvert = 3$, $\lvert B \rvert = 2$ | 6 | $2^{6} = 64$ |
| Divisibilidad (Parte III) | $A = \lbrace 1, 2, 3, 4\rbrace $, $\lvert A \rvert = 4$ | 16 | $2^{16} = 65\,536$ |
| Horas del reloj (Parte III) | $A = \lbrace 1, \dots, 12\rbrace $, $\lvert A \rvert = 12$ | 144 | $2^{144}$, un número de 44 cifras |

> **Duda frecuente — ¿por qué el conjunto potencia cuenta las relaciones, y en qué se diferencia del producto cartesiano?** $A \times B$ es **un** conjunto: el de todos los pares que se pueden formar. Cada relación es **uno** de sus subconjuntos, y $\mathcal{P}(A \times B)$ los reúne a todos. Por eso $\lvert A \times B \rvert$ cuenta pares y $\lvert \mathcal{P}(A \times B) \rvert$ cuenta relaciones.
{: .note }

> **Error común — confundir el número de pares con el número de relaciones.** Con $\lvert A \rvert = 3$ y $\lvert B \rvert = 2$ hay $3 \cdot 2 = 6$ pares, pero $2^6 = 64$ relaciones. Tampoco son $2^{3 + 2} = 32$: el exponente es el número de pares, $m n$, no $m + n$.
{: .warning }

> **Error común — igualar un conjunto con un número.** $\lvert A \rvert = \lbrace 1, 2, 3, 4\rbrace $ mezcla dos cosas: $A$ es el conjunto $\lbrace 1, 2, 3, 4\rbrace $ y su cardinalidad es el número $\lvert A \rvert = 4$.
{: .warning }

**Verifique usted mismo antes de seguir:** con $\lvert A \rvert = 2$ y $\lvert B \rvert = 3$, ¿cuántos pares tiene $A \times B$ y cuántas relaciones hay de $A$ en $B$? ¿Cuántas relaciones hay sobre un conjunto de 3 elementos?

<details markdown="1">
<summary>Ver respuesta</summary>

$A \times B$ tiene $2 \cdot 3 = 6$ pares y hay $2^6 = 64$ relaciones de $A$ en $B$. Sobre un conjunto de 3 elementos hay $3^2 = 9$ pares y $2^9 = 512$ relaciones.

</details>

---

# 🗂️ Expediente Registro — quién compró qué

*Este bloque aplica —no explica— lo visto en la clase.*

**Pedido 1: guardar el historial.** Las compras son pares (usuario, producto), y no todos los pares de $U \times K$ son compras. El historial es una relación de $U$ en $K$:

$$C = \lbrace (\text{ana}, \text{termo}), (\text{ana}, \text{cuaderno}), (\text{carla}, \text{lápiz}), (\text{eva}, \text{termo}), (\text{frank}, \text{cuaderno})\rbrace \subseteq U \times K$$

Se guardan 5 pares, no 24. Que beto no compró un termo se lee en lo que **no** está: $\neg(\text{beto} \mathrel{C} \text{termo})$.

**Pedido 2: el tablero.** Es la matriz $M_C$, con las filas ana, beto, carla, diego, eva, frank y las columnas cuaderno, lápiz, mochila, termo:

$$M_C = \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \end{bmatrix}$$

Las filas de beto y diego son toda ceros, y la columna de la mochila también. Es la tabla de recomendaciones de la Clase 14 con un 1 donde hubo compra.

**Pedido 3: la pregunta de Beto.** Cada uno de los 24 pares de $U \times K$ entra o no entra en el historial, así que hay $2^{24} = 16\,777\,216$ historiales posibles: el registro de compras es uno de ellos.

> **Conexión con computación — relaciones en Python.** Una relación finita se guarda como un conjunto de tuplas. La comprensión de conjuntos sigue el procedimiento producto, propiedad y selección.
>
> ```python
> from itertools import product
>
> U = ["ana", "beto", "carla",
>      "diego", "eva", "frank"]
> K = ["cuaderno", "lapiz", "mochila", "termo"]
> C = {("ana", "termo"), ("ana", "cuaderno"),
>      ("carla", "lapiz"), ("eva", "termo"),
>      ("frank", "cuaderno")}
>
> assert C <= set(product(U, K))   # C es relación de U en K
> assert ("beto", "termo") not in C
>
> M_C = [[1 if (u, k) in C else 0 for k in K] for u in U]
> assert M_C[0] == [1, 0, 0, 1]    # la fila de ana
>
> A = [1, 2, 3, 4]                 # divisibilidad
> R = {(a, b) for a in A for b in A if b % a == 0}
> assert len(R) == 8 and (1, 2) in R and (2, 1) not in R
>
> pares = list(product([0, 1], ["a"]))
> todas = [{p for p, bit in zip(pares, bits) if bit}
>          for bits in product([0, 1], repeat=len(pares))]
> assert len(todas) == 2 ** (2 * 1) == 4
> ```
>
> En una base de datos, el historial es una tabla de dos columnas, `(usuario, producto)`, con una fila por compra: la escritura en tabla de la Parte II.
{: .note }

El tablero responde «quién compró qué», pero mercadeo ya pregunta otras cosas: quiénes no han comprado nada, qué producto no se ha vendido y quién compró el termo. Eso es el dominio, el rango y la inversa de una relación, el tema de la [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Relación de $A$ en $B$ | Cualquier $R \subseteq A \times B$; $x \mathrel{R} y$ significa $(x, y) \in R$ | No necesita una regla; $\varnothing$ y $A \times B$ también son relaciones |
| Por una propiedad | $R = \lbrace (x, y) \in A \times B \mid P(x, y)\rbrace $: producto, propiedad, selección | Revisar todos los pares del producto |
| Matriz $M_R$ | Filas: elementos de $A$; columnas: elementos de $B$; 1 si el par está | Declarar el orden de filas y columnas |
| Relación sobre $A$ | $R \subseteq A \times A$ | En «$a$ divide a $b$», se calcula `b % a` |
| Número de relaciones | $2^{m n}$ de $A$ en $B$; $2^{n^2}$ sobre $A$ | Pares: $m n$; relaciones: $2^{m n}$ |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Los ejercicios P1 y P2 son el resto del **ejercicio 1** del [Taller 7 — Relaciones]({{ '/resources/talleres/taller7/' | relative_url }}); los literales (a) y (b) son los ejemplos resueltos de la Parte II. La autoevaluación de esta clase y de la siguiente está al final de la [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}).

**P1.** Con $A = \lbrace 0, 1, 2, 3, 4\rbrace $ y $B = \lbrace 0, 1, 2, 3\rbrace $, liste los pares de la relación $R$ de $A$ en $B$ dada por $(a, b) \in R$ si y solo si $a > b$, y escriba su matriz. ¿Cuántos pares tiene?

**P2.** Con los mismos $A$ y $B$, liste los pares de la relación dada por: $(a, b) \in R$ si y solo si $a \neq 0$ y $a$ divide a $b$. ¿Por qué está $(3, 0)$ y no está $(0, 3)$?

**P3.** Una tienda tiene 4 cajeros y 3 turnos. ¿Cuántas asignaciones distintas de cajeros a turnos hay, si cada asignación es una relación de cajeros en turnos? ¿Cuántos pares tiene el producto?

**P4.** Sea $A = \lbrace 1, 2, 3, 4, 5\rbrace $ y sea $R$ la relación sobre $A$ dada por: $(x, y) \in R$ si y solo si $y = x + 2$. Liste $R$. ¿Está $(5, 7)$ en $R$?

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** $R = \lbrace (1, 0), (2, 0), (2, 1), (3, 0), (3, 1), (3, 2), (4, 0), (4, 1), (4, 2), (4, 3)\rbrace $, con 10 pares. Con las filas $a = 0, \dots, 4$ y las columnas $b = 0, \dots, 3$:

$$M_R = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 1 & 1 & 1 & 0 \\ 1 & 1 & 1 & 1 \end{bmatrix}$$

**P2.** $R = \lbrace (1, 0), (1, 1), (1, 2), (1, 3), (2, 0), (2, 2), (3, 0), (3, 3), (4, 0)\rbrace $. $(3, 0) \in R$ porque $0$ entre $3$ deja residuo $0$: el 0 es múltiplo de cualquier número. $(0, 3) \notin R$ porque la condición exige $a \neq 0$ (no se puede dividir entre 0; en Python, `3 % 0` da error).

**P3.** El producto tiene $4 \cdot 3 = 12$ pares y hay $2^{12} = 4\,096$ relaciones posibles.

**P4.** $R = \lbrace (1, 3), (2, 4), (3, 5)\rbrace $. $(5, 7) \notin R$: $7 \notin A$, así que el par ni siquiera está en $A \times A$.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 9, sección 9.1: *"Relations and Their Properties"* (definiciones 1 y 2; ejemplos 3 y 4, que son la lista de pares de la Parte I y la divisibilidad de la Parte III; ejemplo 6, el número de relaciones sobre un conjunto); sección 9.3: *"Representing Relations"* (la matriz de una relación).
- **[Taller 7 — Relaciones]({{ '/resources/talleres/taller7/' | relative_url }})**, ejercicio 1. El resto del taller corresponde a las clases siguientes.
- Las [diapositivas de la clase]({{ '/assets/slides/clase15.pdf' | relative_url }}).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
