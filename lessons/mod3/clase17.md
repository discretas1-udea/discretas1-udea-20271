---
layout: default
title: "Propiedades de las relaciones: reflexividad y simetría"
parent: Conjuntos y Relaciones
nav_order: 8
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Quién sigue a quién
{: .no_toc }
### Relaciones sobre un conjunto en tres escrituras; reflexividad; simetría, antisimetría y asimetría
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}) el equipo respondió los pedidos sobre el historial de compras con el dominio, el rango y la inversa, y comprobó que el plan de suscripción es una función y el historial no. Quedó pendiente una relación más: quién sigue a quién en la tienda.

## El caso — tres preguntas sobre los seguidores

En la tienda, un usuario puede seguir a otro para ver lo que compra. Con $U = \lbrace \text{ana}, \text{beto}, \text{carla}, \text{diego}, \text{eva}, \text{frank}\rbrace $, la relación «$x$ sigue a $y$» es una relación sobre $U$:

$$S = \lbrace (\text{ana}, \text{beto}), (\text{beto}, \text{ana}), (\text{beto}, \text{carla}), (\text{carla}, \text{eva}), (\text{eva}, \text{carla}), (\text{frank}, \text{ana}), (\text{frank}, \text{beto})\rbrace $$

El equipo de producto pregunta:

1. ¿Alguien se sigue a sí mismo?
2. Si un usuario sigue a otro, ¿el otro lo sigue a él?
3. Si ana sigue a beto y beto sigue a carla, ¿ana sigue a carla?

Esta clase responde las dos primeras; la tercera es tema de la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}).

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Relación sobre $A$ | Un subconjunto de $A \times A$ | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III |
| Matriz de una relación | Filas: elementos de $A$; columnas: elementos de $B$; 1 si el par está | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte II |
| Dominio de una relación | Las primeras componentes; en la matriz, las filas con algún 1 | [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}), Parte I |
| Inversa e identidad | $R^{-1}$ invierte cada par; $I_A = \lbrace (x, x) \mid x \in A\rbrace $ | [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}), Parte II |
| Testigo | Para negar «todo elemento de $A$ está en $B$» basta un elemento de $A$ que no esté en $B$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte II |
| Negar un condicional | $\neg(p \rightarrow q) \equiv p \land \neg q$ | [Clase 04]({{ '/lessons/mod1/clase4/' | relative_url }}), Ejercicios resueltos |
| Negar un cuantificador | $\neg \forall x\, P(x) \equiv \exists x\, \neg P(x)$ | [Clase 07]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV |
| Dos cuantificadores seguidos | $\forall x\, \forall y\, P(x, y)$: para cada par de valores | [Clase 08]({{ '/lessons/mod2/clase8/' | relative_url }}), Parte II |
| Vacuidad | Un condicional con antecedente falso es verdadero; por eso $\varnothing \subseteq A$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte V |

**Al terminar esta clase, usted podrá:**

- **Pasar** una relación sobre un conjunto entre la lista de pares, la matriz y el dígrafo.
- **Decidir** si una relación es reflexiva, antirreflexiva, simétrica, antisimétrica o asimétrica, y **justificar** cada «no» con un contraejemplo cuyos pares estén en la relación.
- **Distinguir** la negación de una propiedad («no simétrica») de su versión «anti» («antisimétrica»), y **dar** relaciones que tengan una, las dos o ninguna.

Las diapositivas de esta clase son las de [Relaciones (parte 2): propiedades y representaciones]({{ '/assets/slides/clase16.pdf' | relative_url }}) (PDF), hasta el resumen de las tres familias. En las diapositivas, las relaciones $R_1, \dots, R_6$ de esta lección se llaman $R, S, T, U, V$ y $W$.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Una relación sobre un conjunto, tres escrituras

En la Clase 15 una relación se escribió como lista de pares, como diagrama de flechas entre dos conjuntos y como matriz. Cuando la relación es **sobre** un solo conjunto $A$, el diagrama de flechas se dibuja con una sola copia de $A$.

> **Dígrafo.** El **dígrafo** (grafo dirigido) de una relación $R$ sobre $A$ tiene un punto, o vértice, por cada elemento de $A$, y una flecha de $x$ a $y$ por cada par $(x, y) \in R$. Un par $(x, x)$ se dibuja como una flecha que sale de $x$ y vuelve a $x$: un **lazo**.
{: .important }

**Ejemplo resuelto.** Sean $A = \lbrace 1, 2, 3, 4\rbrace $ y

$$R_1 = \lbrace (1, 1), (1, 2), (2, 1), (2, 2), (3, 4), (4, 1), (4, 4)\rbrace $$

Con las filas y las columnas en el orden $1, 2, 3, 4$, la fila del $x$ tiene un 1 en la columna del $y$ cuando $(x, y) \in R_1$:

$$M_{R_1} = \begin{bmatrix} 1 & 1 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \end{bmatrix}$$

<img src="{{ '/assets/images/lessons/mod3/clase17/digrafo-r1.svg' | relative_url }}" alt="Dígrafo de R1 sobre los vértices 1, 2, 3 y 4. Lazos en 1, 2 y 4; el 3 no tiene lazo. Flechas en los dos sentidos entre 1 y 2. Flecha de 3 a 4 y flecha de 4 a 1." width="300" style="display: block; margin: 0 auto;">

1. Los tres lazos, en 1, 2 y 4, son los pares $(1, 1)$, $(2, 2)$ y $(4, 4)$: en la matriz, los unos de la diagonal, la que va de arriba a la izquierda hacia abajo a la derecha.
2. El par $(1, 2)$ y el par $(2, 1)$ son dos flechas, una en cada sentido.
3. El 3 no tiene lazo: la casilla $(3, 3)$ de la diagonal es 0.

> **Duda frecuente — ¿las filas de la matriz son el dominio?** No. Las filas son **todos** los elementos del conjunto de partida, también los que no se relacionan con nadie. El dominio son solo las filas con algún 1 ([Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}), Parte I). Si $R_1$ no tuviera el par $(3, 4)$, la fila del 3 sería toda ceros y el 3 saldría del dominio, pero seguiría siendo una fila de la matriz.
{: .note }

En esta clase y en la siguiente se usan seis relaciones sobre $A = \lbrace 1, 2, 3, 4\rbrace $. Son las de Rosen, sección 9.1, ejemplo 7:

| Relación | Pares |
|:---|:---|
| $R_1$ | $\lbrace (1, 1), (1, 2), (2, 1), (2, 2), (3, 4), (4, 1), (4, 4)\rbrace $ |
| $R_2$ | $\lbrace (1, 1), (1, 2), (2, 1)\rbrace $ |
| $R_3$ | $\lbrace (1, 1), (1, 2), (1, 4), (2, 1), (2, 2), (3, 3), (4, 1), (4, 4)\rbrace $ |
| $R_4$ | $\lbrace (2, 1), (3, 1), (3, 2), (4, 1), (4, 2), (4, 3)\rbrace $: es «$x > y$» |
| $R_5$ | $\lbrace (1, 1), (1, 2), (1, 3), (1, 4), (2, 2), (2, 3), (2, 4), (3, 3), (3, 4), (4, 4)\rbrace $: es «$x \leq y$» |
| $R_6$ | $\lbrace (3, 4)\rbrace $ |

---

# Parte II — Reflexividad

> **Reflexiva.** Una relación $R$ sobre $A$ es **reflexiva** si todo elemento de $A$ se relaciona consigo mismo:
>
> $$\forall x \in A,\ (x, x) \in R$$
>
> Es decir, $I_A \subseteq R$. En la matriz, toda la diagonal es 1; en el dígrafo, todos los vértices tienen lazo.
{: .important }

Para negarla se aplica la regla de la Clase 07: el $\forall$ pasa a $\exists$ y se niega lo de adentro.

> **No reflexiva.** $R$ es **no reflexiva** si no es reflexiva, es decir, si algún elemento de $A$ no se relaciona consigo mismo:
>
> $$\exists x \in A,\ (x, x) \notin R$$
>
> Basta un testigo: un $x$ al que le falte el lazo.
{: .important }

> **Antirreflexiva.** $R$ es **antirreflexiva** (también se dice *irreflexiva*) si ningún elemento de $A$ se relaciona consigo mismo:
>
> $$\forall x \in A,\ (x, x) \notin R$$
>
> Es decir, $R \cap I_A = \varnothing$. En la matriz, toda la diagonal es 0; en el dígrafo, no hay lazos.
{: .important }

**Ejemplo resuelto.** Se miran los cuatro pares $(1, 1), (2, 2), (3, 3), (4, 4)$ en cada relación de la tabla:

| Relación | Lazos que tiene | Reflexividad |
|:---|:---|:---|
| $R_1$ | 1, 2 y 4 | No reflexiva (falta $(3, 3)$) y no antirreflexiva (tiene $(1, 1)$): **ninguna** |
| $R_2$ | 1 | No reflexiva (falta $(2, 2)$) y no antirreflexiva (tiene $(1, 1)$): **ninguna** |
| $R_3$ | 1, 2, 3 y 4 | Reflexiva |
| $R_4$ | ninguno | Antirreflexiva |
| $R_5$ | 1, 2, 3 y 4 | Reflexiva |
| $R_6$ | ninguno | Antirreflexiva |

> **Error común — creer que «no reflexiva» y «antirreflexiva» son lo mismo.** Para ser no reflexiva basta que falte **un** lazo; para ser antirreflexiva tienen que faltar **todos**. $R_2$ es no reflexiva, porque le falta $(2, 2)$, pero no es antirreflexiva, porque tiene $(1, 1)$. Una relación puede no ser ni reflexiva ni antirreflexiva.
{: .warning }

> **Duda frecuente — ¿la reflexividad depende del conjunto?** Sí. La definición dice «todo elemento **de $A$**». La relación $\lbrace (1, 1), (2, 2), (3, 3), (4, 4)\rbrace $ es reflexiva sobre $\lbrace 1, 2, 3, 4\rbrace $, pero sobre $\lbrace 1, 2, 3, 4, 5\rbrace $ no lo es: le falta $(5, 5)$. Por eso siempre se escribe $\forall x \in A$ y no solo $\forall x$.
{: .note }

**Verifique usted mismo antes de seguir:** sobre $A = \lbrace a, b, c\rbrace $, ¿es reflexiva, antirreflexiva o ninguna cada relación? (a) $\lbrace (a, a), (b, b), (c, c), (a, c)\rbrace $; (b) $\lbrace (a, b), (b, c)\rbrace $; (c) $\lbrace (b, b)\rbrace $.

<details markdown="1">
<summary>Ver respuesta</summary>

(a) Reflexiva: tiene los tres lazos; que tenga además $(a, c)$ no importa. (b) Antirreflexiva: no tiene ningún lazo. (c) Ninguna: le faltan $(a, a)$ y $(c, c)$, así que no es reflexiva, y tiene $(b, b)$, así que no es antirreflexiva.

</details>

---

# Parte III — Simetría y antisimetría

> **Simétrica.** Una relación $R$ sobre $A$ es **simétrica** si cada par tiene su par de regreso:
>
> $$\forall x \in A\ \forall y \in A,\ (x, y) \in R \rightarrow (y, x) \in R$$
>
> Es decir, $R = R^{-1}$. En la matriz, la casilla $(i, j)$ y la casilla $(j, i)$ valen lo mismo: la matriz es su propio reflejo respecto a la diagonal (igual a su traspuesta). En el dígrafo, toda flecha entre dos vértices distintos tiene su flecha de regreso.
{: .important }

Al negar, el $\forall$ pasa a $\exists$ y $\neg(p \rightarrow q) \equiv p \land \neg q$:

> **No simétrica.** $R$ es **no simétrica** si algún par no tiene su regreso:
>
> $$\exists x \in A\ \exists y \in A,\ (x, y) \in R \land (y, x) \notin R$$
>
{: .important }

**Ejemplo resuelto.** En cada relación se busca, para cada par $(x, y)$, su regreso $(y, x)$:

- $R_2$ es simétrica: sus dos pares entre elementos distintos, $(1, 2)$ y $(2, 1)$, son cada uno el regreso del otro.
- $R_3$ es simétrica: $(1, 2)$ y $(2, 1)$, y $(1, 4)$ y $(4, 1)$.
- $R_1$ es no simétrica, con testigo $(3, 4) \in R_1$ y $(4, 3) \notin R_1$.
- $R_4$, $R_5$ y $R_6$ son no simétricas. Testigos: $(2, 1)$ sin $(1, 2)$ en $R_4$; $(1, 2)$ sin $(2, 1)$ en $R_5$; $(3, 4)$ sin $(4, 3)$ en $R_6$.

> **Duda frecuente — ¿un par como $(1, 1)$ rompe la simetría?** No. Su regreso es él mismo, así que siempre «tiene su regreso». Los lazos nunca rompen la simetría.
{: .note }

La relación $\subseteq$ entre conjuntos, que la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) anunció, no es simétrica: $\lbrace 1\rbrace \subseteq \lbrace 1, 2\rbrace $, pero $\lbrace 1, 2\rbrace \nsubseteq \lbrace 1\rbrace $.

> **Antisimétrica.** $R$ es **antisimétrica** si entre elementos **distintos** nunca hay ida y vuelta:
>
> $$\forall x \in A\ \forall y \in A,\ \bigl((x, y) \in R \land (y, x) \in R\bigr) \rightarrow x = y$$
>
> Los lazos están permitidos. En la matriz, fuera de la diagonal, las casillas $(i, j)$ y $(j, i)$ nunca valen 1 las dos. En el dígrafo, entre dos vértices distintos hay a lo sumo una flecha.
{: .important }

Para negarla, el $\forall$ pasa a $\exists$ y el condicional se niega con $\neg(p \rightarrow q) \equiv p \land \neg q$. Que $R$ no sea antisimétrica significa que hay ida y vuelta entre dos elementos distintos:

$$\exists x \in A\ \exists y \in A,\ (x, y) \in R \land (y, x) \in R \land x \neq y$$

**Ejemplo resuelto.**

- $R_4$, $R_5$ y $R_6$ son antisimétricas: ningún par entre elementos distintos tiene su regreso. A $R_5$ no la afectan sus lazos.
- $R_1$, $R_2$ y $R_3$ no son antisimétricas: tienen $(1, 2)$ y $(2, 1)$, con $1 \neq 2$.

> **Duda frecuente — en la matriz, ¿dos ceros en casillas simétricas sirven para la antisimetría?** Sí. Fuera de la diagonal, la antisimetría solo prohíbe que las dos casillas $(i, j)$ y $(j, i)$ valgan 1. Las combinaciones 1–0, 0–1 y 0–0 están permitidas.
{: .note }

**La simetría y la antisimetría no son opuestas.** Una relación puede tener las dos, una sola o ninguna:

| | Antisimétrica | No antisimétrica |
|:---|:---|:---|
| **Simétrica** | $I_A$: solo tiene lazos | $R_2$, $R_3$ |
| **No simétrica** | $R_4$, $R_5$, $R_6$ | $R_1$: tiene $(3, 4)$ sin regreso, y $(1, 2)$ y $(2, 1)$ |

Las relaciones simétricas y antisimétricas a la vez son exactamente las que solo tienen lazos, es decir, los subconjuntos de $I_A$, incluido $\varnothing$.

> **Error común — creer que «no simétrica» es lo mismo que «antisimétrica».** «No simétrica» dice que **algún** par no tiene regreso. «Antisimétrica» dice que **ningún** par entre elementos distintos lo tiene. $R_1$ es no simétrica y tampoco es antisimétrica; $I_A$ es antisimétrica y también simétrica.
{: .warning }

**Verifique usted mismo antes de seguir:** sobre $\lbrace a, b, c\rbrace $, ¿es simétrica, antisimétrica, las dos o ninguna? (a) $\lbrace (a, b), (b, a), (c, c)\rbrace $; (b) $\lbrace (a, b), (b, c)\rbrace $; (c) $\lbrace (a, b), (b, a), (b, c)\rbrace $.

<details markdown="1">
<summary>Ver respuesta</summary>

(a) Simétrica, y no antisimétrica, por $(a, b)$ y $(b, a)$. (b) Antisimétrica, y no simétrica, por $(a, b)$ sin $(b, a)$. (c) Ninguna: $(b, c)$ no tiene regreso, y $(a, b)$ y $(b, a)$ son ida y vuelta entre elementos distintos.

</details>

---

# Parte IV — Asimetría, y negar frente a «anti»

> **Asimétrica.** $R$ es **asimétrica** si ningún par tiene regreso:
>
> $$\forall x \in A\ \forall y \in A,\ (x, y) \in R \rightarrow (y, x) \notin R$$
>
> Con $x = y$, la condición exige $(x, x) \notin R$: una relación asimétrica no tiene lazos.
{: .important }

Además, si ningún par tiene regreso, en particular ningún par entre elementos distintos lo tiene: una relación asimétrica es antisimétrica. Al revés, si $R$ es antisimétrica y antirreflexiva, entre elementos distintos no hay ida y vuelta por la antisimetría, y no hay lazos por la antirreflexividad, así que ningún par tiene regreso. Por eso, **asimétrica** es lo mismo que **antisimétrica y antirreflexiva** a la vez.

- $R_4$, «$x > y$», es asimétrica: ningún par tiene regreso y no hay lazos. $R_6$ también.
- $R_5$, «$x \leq y$», es antisimétrica pero no asimétrica: tiene lazos, como $(1, 1)$.

> **Duda frecuente — ¿y la relación vacía?** $\varnothing$ no tiene pares, así que en la simetría, la antisimetría y la asimetría el antecedente de cada condicional pide que $(x, y) \in R$, y eso nunca pasa: las tres se cumplen por vacuidad, como $\varnothing \subseteq A$ en la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}). Es el único caso en que una relación es simétrica y asimétrica a la vez: si tuviera un par, la simetría exigiría su regreso y la asimetría lo prohibiría. Además, $\varnothing$ es antirreflexiva, porque no tiene lazos, y no es reflexiva si $A$ tiene algún elemento.
{: .note }

**El patrón de las dos familias.** En cada familia hay tres afirmaciones distintas: la que se cumple, su negación (**negar**: existe uno que falla) y su versión «anti» (ninguno cumple):

| Familia | Afirmación | Fórmula o regla |
|:---|:---|:---|
| Reflexividad | Se cumple: reflexiva | $\forall x \in A,\ (x, x) \in R$ |
| | **Negar**: no reflexiva | $\exists x \in A,\ (x, x) \notin R$ |
| | **«Anti»**: antirreflexiva | $\forall x \in A,\ (x, x) \notin R$ |
| Simetría | Se cumple: simétrica | $\forall x, y \in A,\ (x, y) \in R \rightarrow (y, x) \in R$ |
| | **Negar**: no simétrica | $\exists x, y \in A,\ (x, y) \in R \land (y, x) \notin R$ |
| | **«Anti»**: asimétrica | $\forall x, y \in A,\ (x, y) \in R \rightarrow (y, x) \notin R$ |

Las versiones «anti» conservan el $\forall$ y niegan solo la conclusión; la negación cambia el $\forall$ por $\exists$. La antisimétrica es la versión «anti» con permiso para los lazos. En la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}) se agrega la tercera familia, la transitividad, con el mismo patrón.

> **Error común — negar a medias.** Al negar «$R$ es simétrica» no basta con negar la conclusión y dejar el $\forall$, porque eso da «asimétrica», que no es la negación: exige que **ningún** par tenga regreso, no que falte uno. La negación correcta cambia el $\forall$ por $\exists$ y pide un solo par sin regreso. Es el mismo cuidado de la [Clase 07]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV.
{: .warning }

---

# 🗂️ Expediente Registro — quién sigue a quién

*Este bloque aplica —no explica— lo visto en la clase.*

Con las filas y las columnas en el orden ana, beto, carla, diego, eva y frank:

$$M_S = \begin{bmatrix} 0 & 1 & 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 \end{bmatrix}$$

<img src="{{ '/assets/images/lessons/mod3/clase17/seguidores.svg' | relative_url }}" alt="Dígrafo de S con seis vértices: ana, beto, carla, diego, eva y frank. Flechas en los dos sentidos entre ana y beto y entre carla y eva. Flecha de beto a carla. Flechas de frank a ana y de frank a beto. Diego no tiene flechas. Ningún vértice tiene lazo." width="340" style="display: block; margin: 0 auto;">

**Pregunta 1: ¿alguien se sigue a sí mismo?** No: la tienda no lo permite. La diagonal de $M_S$ es toda ceros y el dígrafo no tiene lazos, así que $S$ es antirreflexiva. Lo es por una regla de la tienda, no por casualidad de los datos.

**Pregunta 2: si un usuario sigue a otro, ¿el otro lo sigue a él?** A veces. Ana y beto se siguen mutuamente, pero $(\text{beto}, \text{carla}) \in S$ y $(\text{carla}, \text{beto}) \notin S$: $S$ es no simétrica. Tampoco es antisimétrica, porque $(\text{ana}, \text{beto})$ y $(\text{beto}, \text{ana})$ son ida y vuelta entre usuarios distintos. En la simetría, $S$ no es ninguna de las dos, como $R_1$.

La fila y la columna de diego son toda ceros: diego no sigue a nadie y nadie lo sigue. Sigue siendo una fila de la matriz, pero no está en $\operatorname{dom}(S) = \lbrace \text{ana}, \text{beto}, \text{carla}, \text{eva}, \text{frank}\rbrace $.

La pregunta 3 necesita la transitividad: queda para la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}).

---

## Resumen de bolsillo

| Propiedad | Definición sobre $A$ | En la matriz | En el dígrafo |
|:---|:---|:---|:---|
| Reflexiva | $\forall x \in A,\ (x, x) \in R$ | Diagonal toda en 1 | Lazo en todos los vértices |
| Antirreflexiva | $\forall x \in A,\ (x, x) \notin R$ | Diagonal toda en 0 | Ningún lazo |
| Simétrica | $\forall x, y \in A,\ (x, y) \in R \rightarrow (y, x) \in R$ | Igual a su reflejo respecto a la diagonal | Toda flecha tiene regreso |
| Antisimétrica | $\forall x, y \in A,\ (x, y) \in R \land (y, x) \in R \rightarrow x = y$ | Fuera de la diagonal, nunca 1 en $(i, j)$ y en $(j, i)$ | Nunca ida y vuelta entre vértices distintos |
| Asimétrica | $\forall x, y \in A,\ (x, y) \in R \rightarrow (y, x) \notin R$ | Antisimétrica y diagonal en 0 | Antisimétrica y sin lazos |
| «No …» | Existe un testigo que falla | Una casilla que lo muestra | Un lazo o una flecha que lo muestra |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo.

**P1.** Sobre $A = \lbrace 1, 2, 3\rbrace $, diga para cada relación si es reflexiva, antirreflexiva o ninguna, y si es simétrica, antisimétrica, asimétrica o ninguna. (a) $\lbrace (1, 1), (2, 2), (3, 3), (1, 3)\rbrace $; (b) $\lbrace (1, 2), (2, 1), (2, 3), (3, 2)\rbrace $; (c) $\lbrace (2, 2)\rbrace $.

**P2.** Una relación sobre $\lbrace 1, 2, 3\rbrace $ tiene la matriz de filas `0 1 1`, `0 0 1` y `0 0 0`. Liste sus pares, diga qué relación conocida es y clasifíquela como en P1.

**P3.** Dé una relación sobre $\lbrace 1, 2, 3\rbrace $ que sea simétrica y que no sea ni reflexiva ni antirreflexiva.

**P4.** La relación $\subseteq$ sobre $\mathcal{P}(\lbrace 1, 2\rbrace )$, el conjunto de los subconjuntos de $\lbrace 1, 2\rbrace $: ¿es reflexiva?, ¿simétrica?, ¿antisimétrica?

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** (a) Reflexiva; antisimétrica, pero no asimétrica porque tiene lazos; no simétrica, por $(1, 3)$ sin $(3, 1)$. (b) Antirreflexiva; simétrica; no antisimétrica, por $(1, 2)$ y $(2, 1)$. (c) Ninguna en la reflexividad: tiene $(2, 2)$ y le faltan $(1, 1)$ y $(3, 3)$. Es simétrica y antisimétrica a la vez, porque solo tiene un lazo; no es asimétrica.

**P2.** $\lbrace (1, 2), (1, 3), (2, 3)\rbrace $: es «$x < y$». Antirreflexiva; asimétrica, y por tanto antisimétrica; no simétrica, por $(1, 2)$ sin $(2, 1)$.

**P3.** Por ejemplo, $\lbrace (1, 1), (1, 2), (2, 1)\rbrace $: tiene el lazo $(1, 1)$, así que no es antirreflexiva; le falta $(2, 2)$, así que no es reflexiva; y su único par entre elementos distintos tiene regreso. Hay muchas respuestas: compruebe que tenga algún lazo, que le falte alguno y que cada flecha tenga su regreso.

**P4.** Reflexiva: todo conjunto es subconjunto de sí mismo. No simétrica: $\lbrace 1\rbrace \subseteq \lbrace 1, 2\rbrace $, pero $\lbrace 1, 2\rbrace \nsubseteq \lbrace 1\rbrace $. Antisimétrica: si $X \subseteq Y$ y $Y \subseteq X$, entonces $X = Y$ ([Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }})).

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 9, sección 9.1: *"Relations and Their Properties"* (definiciones 3 y 4: *reflexive*, *symmetric*, *antisymmetric*; ejemplo 7, las relaciones $R_1$ a $R_6$ de esta lección; ejercicios 11 y 18: *irreflexive* y *asymmetric*); sección 9.3: *"Representing Relations"* (matrices y dígrafos).
- **Lehman, E., Leighton, F. T. y Meyer, A. R.** *Mathematics for Computer Science*. MIT, 2018. Sección 10.6 (*irreflexive* y *asymmetric*).
- Las [diapositivas de la clase]({{ '/assets/slides/clase16.pdf' | relative_url }}) (Relaciones, parte 2).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
