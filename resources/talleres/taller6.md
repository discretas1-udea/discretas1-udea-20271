---
layout: default
title: Taller 6 - Conjuntos
parent: Talleres de Repaso
nav_order: 6
math: mathjax
---

# Taller 6 – Matemáticas Discretas
{: .no_toc }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivo de aprendizaje

Al finalizar este taller, usted podrá describir conjuntos por extensión y por comprensión, determinar relaciones de subconjunto e igualdad, calcular cardinalidad y conjunto potencia, construir productos cartesianos, realizar operaciones entre conjuntos (unión, intersección, diferencia, complemento, diferencia simétrica) y representarlas mediante diagramas de Venn.

## Referencia rápida

### Notación de conjuntos
{: .no_toc }

| Notación | Nombre | Significado |
|---|---|---|
| $a \in A$ | Pertenencia | $a$ es un elemento del conjunto $A$ |
| $a \notin A$ | No pertenencia | $a$ no es un elemento del conjunto $A$ |
| $\lbrace 1, 2, 3\rbrace $ | Notación por extensión | Se listan explícitamente los elementos |
| $\lbrace x \mid P(x)\rbrace $ | Notación por comprensión | Conjunto de todos los $x$ que cumplen la propiedad $P(x)$ |
| $\emptyset$ | Conjunto vacío | Conjunto sin elementos |

### Relaciones entre conjuntos (definición formal)
{: .no_toc }

| Relación | Notación | Definición formal |
|---|---|---|
| Igualdad | $A = B$ | $A = B \Leftrightarrow \forall x\,(x \in A \leftrightarrow x \in B)$ |
| Desigualdad | $A \ne B$ | $A \ne B \Leftrightarrow \exists x\,(x \in A \leftrightarrow x \notin B)$ |
| Subconjunto | $A \subseteq B$ | $A \subseteq B \Leftrightarrow \forall x\,(x \in A \to x \in B)$ |
| No subconjunto | $A \nsubseteq B$ | $A \nsubseteq B \Leftrightarrow \exists x\,(x \in A \land x \notin B)$ |
| Subconjunto propio | $A \subset B$ | $A \subset B \Leftrightarrow \forall x\,(x \in A \to x \in B) \land \exists x\,(x \in B \land x \notin A)$ |

> Estas mismas relaciones también se pueden expresar en términos de subconjuntos: $A = B \Leftrightarrow (A \subseteq B) \land (B \subseteq A)$, y $A \subset B \Leftrightarrow (A \subseteq B) \land (A \ne B)$. Es la forma más práctica de demostrar igualdad entre dos conjuntos: probando la doble contenencia.
{: .tip }

### Cardinalidad y conjunto potencia
{: .no_toc }

| Notación | Nombre | Significado |
|---|---|---|
| $\lvert A \rvert$ | Cardinalidad | Número de elementos de $A$ |
| $\mathcal{P}(A)$ | Conjunto potencia | Conjunto de todos los subconjuntos de $A$; $\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$ |

### Producto cartesiano
{: .no_toc }

| Notación | Nombre | Significado |
|---|---|---|
| $A \times B$ | Producto cartesiano | $\lbrace (a,b) \mid a \in A \land b \in B\rbrace $ |
| $A^n$ | Potencia cartesiana | Producto cartesiano de $A$ consigo mismo $n$ veces: $A \times A \times \cdots \times A$ |
| $\lvert A \times B \rvert$ | Cardinalidad del producto cartesiano | $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ |

### Operaciones entre conjuntos
{: .no_toc }

| Operación | Símbolo | Notación algebraica alterna | Definición |
|---|---|---|---|
| Unión | $A \cup B$ | $A + B$ | $\lbrace x \mid x \in A \lor x \in B\rbrace $ |
| Intersección | $A \cap B$ | $A \cdot B$ | $\lbrace x \mid x \in A \land x \in B\rbrace $ |
| Diferencia | $A - B$ | — | $\lbrace x \mid x \in A \land x \notin B\rbrace $ |
| Complemento | $\overline{A}$ | $A'$ | $\lbrace x \mid x \notin A\rbrace $, respecto a un universo $U$; también $A' = U - A$ |
| Diferencia simétrica | $A \oplus B$ | — | $(A - B) \cup (B - A)$ |

> La notación algebraica ($A+B$, $A \cdot B$, $A'$) es la que verá en la tabla de identidades a continuación — es la misma operación, solo otra forma de escribirla.
{: .tip }

> Los diagramas de Venn no tienen una "fórmula" — son representaciones gráficas. Para dibujarlos a mano (Bloque F), empiece por sombrear cada operación por separado (p. ej. $A \cap B$, luego $A \cap C$) y combine las regiones al final.
{: .tip }

### Identidades básicas con conjuntos
{: .no_toc }

| Nombre | Forma con $\cdot$ (intersección) | Forma con $+$ (unión) |
| :--- | :--- | :--- |
| **Idempotencia** | $A \cdot A = A$ | $A + A = A$ |
| **Identidad** | $A \cdot U = A$ | $A + \emptyset = A$ |
| **Dominación** | $A \cdot \emptyset = \emptyset$ | $A + U = U$ |
| **Conmutativa** | $A \cdot B = B \cdot A$ | $A + B = B + A$ |
| **Asociativa** | $A \cdot (B \cdot C) = (A \cdot B) \cdot C$ | $A + (B + C) = (A + B) + C$ |
| **Distributiva** | $A \cdot (B + C) = A \cdot B + A \cdot C$ | $A + (B \cdot C) = (A + B) \cdot (A + C)$ |
| **Complemento** | $A \cdot A' = \emptyset$ | $A + A' = U$ |
| **Absorción** | $A \cdot (A + B) = A$ | $A + A \cdot B = A$ |
| **De Morgan** | $(A \cdot B)' = A' + B'$ | $(A + B)' = A' \cdot B'$ |
| **Doble Negación** | $A'' = A$ | — |

> Estas identidades tienen la misma estructura que las equivalencias lógicas de los talleres de lógica proposicional ($\land \leftrightarrow \cdot$, $\lor \leftrightarrow +$, $\neg \leftrightarrow {}'$) — si ya domina esas, estas se aprenden por analogía.
{: .tip }

### Identidades básicas con cardinalidad
{: .no_toc }

- $\lvert \emptyset \rvert = 0$
- Si $A \cdot B = \emptyset$ (conjuntos disjuntos), entonces $\lvert A + B \rvert = \lvert A \rvert + \lvert B \rvert$
- $\lvert A + B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cdot B \rvert$
- $\lvert A - B \rvert = \lvert A \rvert - \lvert A \cdot B \rvert$
- $\lvert A \cdot B \rvert \le \lvert A \rvert$
- $\lvert A \rvert \le \lvert A + B \rvert$
- $\lvert A' \rvert = \lvert U \rvert - \lvert A \rvert$
- $a \le \lvert A \rvert \le b \leftrightarrow \lvert U \rvert - b \le \lvert A' \rvert \le \lvert U \rvert - a$
- $\max(\lvert A \rvert, \lvert B \rvert) \le \lvert A + B \rvert \le \min(\lvert A \rvert + \lvert B \rvert, \lvert U \rvert)$
- $\max(0, \lvert A \rvert + \lvert B \rvert - \lvert U \rvert) \le \lvert A \cdot B \rvert \le \min(\lvert A \rvert, \lvert B \rvert)$

> La tercera identidad ($\lvert A + B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cdot B \rvert$) es el principio de inclusión-exclusión para dos conjuntos — es la herramienta clave para el ejercicio 24.
{: .tip }

## Enunciados

### Bloque A — Notación de conjuntos (1-2)
{: .no_toc }

**1.** Liste los miembros de estos conjuntos:

- a. $\lbrace x \mid x \text{ es un número real tal que } x^2 = 1\rbrace $
- b. $\lbrace x \mid x \text{ es un entero positivo menor que } 12\rbrace $
- c. $\lbrace x \mid x \text{ es el cuadrado de un entero y } x < 100\rbrace $
- d. $\lbrace x \mid x \text{ es entero tal que } x^2 = 2\rbrace $

**2.** Use la notación por comprensión para dar una descripción de cada uno de los siguientes conjuntos:

- a. $\lbrace 0, 3, 6, 9, 12\rbrace $
- b. $\lbrace -3, -2, -1, 0, 1, 2, 3\rbrace $
- c. $\lbrace m, n, o, p\rbrace $

### Bloque B — Subconjuntos e igualdad de conjuntos (3-4)
{: .no_toc }

**3.** Para cada uno de estos pares de conjuntos, determine si el primero es un subconjunto del segundo, el segundo es un subconjunto del primero, o ninguno es un subconjunto del otro.

- a. El conjunto de vuelos de aerolíneas de Nueva York a Nueva Delhi, el conjunto de vuelos de aerolíneas sin escalas de Nueva York a Nueva Delhi.
- b. El conjunto de personas que hablan inglés, el conjunto de personas que hablan chino.
- c. El conjunto de ardillas voladoras, el conjunto de criaturas vivas que pueden volar.

**4.** Determine si cada uno de estos pares de conjuntos son iguales.

- a. $\lbrace 1, 3, 3, 3, 5, 5, 5, 5, 5\rbrace $, $\lbrace 5, 3, 1\rbrace $
- b. $\lbrace \lbrace 1\rbrace \rbrace $, $\lbrace 1, \lbrace 1\rbrace \rbrace $
- c. $\emptyset$, $\lbrace \emptyset\rbrace $

### Bloque C — Cardinalidad, conjunto potencia y diagramas de Venn básicos (5-8)
{: .no_toc }

**5.** Utilice un diagrama de Venn para mostrar las relaciones $A \subset B$ y $A \subset C$.

**6.** ¿Cuál es la cardinalidad de cada uno de estos conjuntos?

- a. $\lbrace a\rbrace $
- b. $\lbrace \lbrace a\rbrace \rbrace $
- c. $\lbrace a, \lbrace a\rbrace \rbrace $
- d. $\lbrace a, \lbrace a\rbrace , \lbrace a, \lbrace a\rbrace \rbrace \rbrace $
- e. $\emptyset$
- f. $\lbrace \emptyset\rbrace $
- g. $\lbrace \emptyset, \lbrace \emptyset\rbrace \rbrace $
- h. $\lbrace \emptyset, \lbrace \emptyset\rbrace , \lbrace \emptyset, \lbrace \emptyset\rbrace \rbrace \rbrace $

**7.** ¿Cuántos elementos tiene cada uno de estos conjuntos donde $a$ y $b$ son elementos distintos?

- a. $\mathcal{P}(\lbrace a, b, \lbrace a, b\rbrace \rbrace )$
- b. $\mathcal{P}(\lbrace \emptyset, a, \lbrace a\rbrace , \lbrace \lbrace a\rbrace \rbrace \rbrace )$
- c. $\mathcal{P}(\mathcal{P}(\emptyset))$

**8.** Determine si cada uno de estos conjuntos es el conjunto potencia de un conjunto, donde $a$ y $b$ son elementos distintos.

- a. $\emptyset$
- b. $\lbrace \emptyset, \lbrace a\rbrace \rbrace $
- c. $\lbrace \emptyset, \lbrace a\rbrace , \lbrace \emptyset, \lbrace a\rbrace \rbrace \rbrace $
- d. $\lbrace \emptyset, \lbrace a\rbrace , \lbrace b\rbrace , \lbrace a, b\rbrace \rbrace $

### Bloque D — Producto cartesiano (9-12)
{: .no_toc }

**9.** Sea $A = \lbrace a, b, c, d\rbrace $ y $B = \lbrace y, z\rbrace $. Encuentre:

- a. $A \times B$
- b. $B \times A$

**10.** Sea $A = \lbrace a, b, c\rbrace $, $B = \lbrace x, y\rbrace $ y $C = \lbrace 0, 1\rbrace $. Encuentre:

- a. $A \times B \times C$
- b. $C \times B \times A$
- c. $C \times A \times B$
- d. $B \times B \times B$

**11.** Encuentre $A^2$ si:

- a. $A = \lbrace 0, 1, 3\rbrace $
- b. $A = \lbrace 1, 2, a, b\rbrace $

**12.** Encuentre $A^3$ si:

- a. $A = \lbrace a\rbrace $
- b. $A = \lbrace 0, a\rbrace $

### Bloque E — Operaciones entre conjuntos (13-17)
{: .no_toc }

**13.** Sea $A$ el conjunto de estudiantes que viven a menos de una milla de la escuela y sea $B$ el conjunto de estudiantes que van caminando a clases. Describa a los estudiantes en cada uno de estos conjuntos:

- a. $A \cap B$
- b. $A \cup B$
- c. $A - B$
- d. $B - A$

**14.** Sea $A = \lbrace 1, 2, 3, 4, 5\rbrace $ y $B = \lbrace 0, 3, 6\rbrace $. Obtenga:

- a. $A \cup B$
- b. $A \cap B$
- c. $A - B$
- d. $B - A$

**15.** Sea $A = \lbrace a, b, c, d, e\rbrace $ y $B = \lbrace a, b, c, d, e, f, g, h\rbrace $. Obtenga:

- a. $A \cup B$
- b. $A \cap B$
- c. $A - B$
- d. $B - A$

**16.** Sea $A$ y $B$ tales que $A - B = \lbrace 1, 5, 7, 8\rbrace $, $B - A = \lbrace 2, 10\rbrace $ y $A \cap B = \lbrace 3, 6, 9\rbrace $.

> El enunciado original no especifica explícitamente qué se pide calcular a partir de estos datos (posible truncamiento en el PDF fuente). Se transcribe tal como aparece.
{: .note }

**17.** Sea $A = \lbrace 0, 2, 4, 6, 8, 10\rbrace $, $B = \lbrace 0, 1, 2, 3, 4, 5, 6\rbrace $ y $C = \lbrace 4, 5, 6, 7, 8, 9, 10\rbrace $. Encuentre:

- a. $A \cap B \cap C$
- b. $A \cup B \cup C$
- c. $(A \cup B) \cap C$
- d. $(A \cap B) \cup C$

### Bloque F — Diagramas de Venn combinados (18-20)
{: .no_toc }

**18.** Dibuje los diagramas de Venn para cada una de las siguientes combinaciones para los conjuntos $A$, $B$ y $C$:

- a. $A \cap (B \cup C)$
- b. $\overline{A} \cap \overline{B} \cap \overline{C}$
- c. $(A - B) \cup (A - C) \cup (B - C)$

**19.** Dibuje los diagramas de Venn para cada una de las siguientes combinaciones para los conjuntos $A$, $B$ y $C$:

- a. $A \cap (B - C)$
- b. $(A \cap B) \cup (A \cap C)$
- c. $(A \cap \overline{B}) \cup (A \cap \overline{C})$

**20.** Dibuje los diagramas de Venn para cada una de las siguientes combinaciones para los conjuntos $A$, $B$, $C$ y $D$:

- a. $(A \cap B) \cup (C \cap D)$
- b. $\overline{A} \cup \overline{B} \cup \overline{C} \cup \overline{D}$
- c. $A - (B \cap C \cap D)$

### Bloque G — Propiedades, diferencia simétrica y aplicaciones (21-24)
{: .no_toc }

**21.** ¿Qué puede usted decir sobre los conjuntos $A$ y $B$ si se conoce que:

- a. $A \cup B = A$
- b. $A \cap B = A$
- c. $A - B = A$
- d. $A \cap B = B \cap A$
- e. $A - B = B - A$

**22.** Encuentre la diferencia simétrica de $\lbrace 1, 3, 5\rbrace $ y $\lbrace 1, 2, 3\rbrace $.

**23.** La similitud de Jaccard $J(A,B)$ de los conjuntos finitos $A$ y $B$ es $J(A,B) = \dfrac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert}$, con $J(\emptyset, \emptyset) = 1$. La distancia de Jaccard $d_J(A,B)$ entre $A$ y $B$ es igual a $d_J(A,B) = 1 - J(A,B)$. Encuentre $J(A,B)$ y $d_J(A,B)$ para los siguientes pares de conjuntos:

- a. $A = \lbrace 1, 3, 5\rbrace $, $B = \lbrace 2, 4, 6\rbrace $
- b. $A = \lbrace 1, 2, 3, 4\rbrace $, $B = \lbrace 3, 4, 5, 6\rbrace $
- c. $A = \lbrace 1, 2, 3, 4, 5, 6\rbrace $, $B = \lbrace 1, 2, 3, 4, 5, 6\rbrace $
- d. $A = \lbrace 1\rbrace $, $B = \lbrace 1, 2, 3, 4, 5, 6\rbrace $

**24.** En una batalla muy reñida, por lo menos el 70 % de los combatientes perdieron un ojo; por lo menos el 75 % una oreja; por lo menos el 80 % un brazo y por lo menos el 85 % una pierna. ¿Cuál es el mínimo de combatientes que perdieron los 4 miembros?

## ¿Cómo verificar sus propias respuestas?

> Antes de dar por terminado un ejercicio, revise:
> 1. Al listar los elementos de un conjunto, ¿eliminó los duplicados? (Un conjunto no repite elementos, aunque la notación por comprensión los genere repetidos — ver ejercicio 4a).
> 2. Al calcular un conjunto potencia, ¿el número de elementos que obtuvo es $2^n$, donde $n$ es la cardinalidad del conjunto original? (Incluyendo siempre $\emptyset$ y el conjunto mismo).
> 3. En un producto cartesiano $A \times B \times C$, ¿respetó el orden? $A \times B \times C$ no es lo mismo que $C \times B \times A$ — los elementos son tuplas ordenadas.
> 4. En un diagrama de Venn con una operación combinada, ¿sombreó cada sub-operación por separado antes de combinar las regiones?
{: .tip }
