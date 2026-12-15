---
layout: default
title: Operaciones entre conjuntos e identidades
parent: Conjuntos y Relaciones
nav_order: 3
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Las consultas de la base nueva
{: .no_toc }
### Unión, intersección, diferencia, complemento y diferencia simétrica; álgebra de conjuntos e identidades
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) el equipo **comparó** conjuntos: encontró un testigo de $C \nsubseteq R$ (el cliente *frank*, que no estaba registrado), comprobó que administradores y clientes son disyuntos y contó las combinaciones de interruptores con $\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$. Después corrigió el registro de *frank* y migró la base.

## El caso — cinco consultas sobre la base nueva

El universo es el registro de usuarios tal como estaba en la base vieja (el pedido 5 revisa si la migración lo copió bien), $R = \lbrace \text{ana}, \text{beto}, \text{carla}, \text{diego}, \text{eva}, \text{frank}\rbrace $. Dentro de él hay dos grupos: $C$, los que tienen pedidos, y $P$, los que tienen plan premium. El equipo recibe cinco pedidos de otras áreas:

1. *"¿Qué clientes con pedidos **además** son premium?"*
2. *"¿Qué registrados **nunca** han hecho un pedido?"*
3. *"Hay que avisar del mantenimiento a todos los que tengan pedidos **o** plan premium."*
4. *"¿Qué usuarios premium **todavía no** han comprado?"*
5. *"¿La base nueva tiene **exactamente** los mismos usuarios que la vieja?"*

Ninguna de estas preguntas es sobre un conjunto solo: cada una **combina** conjuntos para formar uno nuevo. Esas combinaciones son las **operaciones entre conjuntos**. Al final de la clase el equipo responde las cinco.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Conjunto, $\in$, universo $U$, diagrama de Venn | Colección de objetos distintos; $U$ contiene todo lo que se está considerando | [Clase 10]({{ '/lessons/mod3/clase10/' | relative_url }}) |
| $\subseteq$, disyuntos, $\lvert A \rvert$, $\mathcal{P}(A)$ | Estar dentro de; no compartir nada; cuántos elementos; todos los subconjuntos | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) |
| Conectivos $\land$, $\lor$, $\neg$ y o exclusivo $\oplus$ | $p \lor q$ es V si al menos una es V; $p \oplus q$ es V si **exactamente** una es V | [Módulo 1]({{ '/lessons/mod1/' | relative_url }}) |
| Leyes de equivalencia (De Morgan, distributiva…) y demostraciones con «Afirmación / Razón» | $\neg(p \land q) \equiv \neg p \lor \neg q$; cada paso se justifica con una ley | [Módulo 1]({{ '/lessons/mod1/' | relative_url }}) |

**Al terminar esta clase, usted podrá:**

- **Calcular** $A \cup B$, $A \cap B$, $A - B$, $A'$ y $A \oplus B$, y expresiones que las combinan, a partir de conjuntos dados por extensión o de un diagrama de Venn.
- **Traducir** frases como *"además"*, *"nunca"*, *"o"* y *"exactamente uno de los dos"* a operaciones entre conjuntos.
- **Demostrar** igualdades y **simplificar** expresiones con las identidades del álgebra de conjuntos, nombrando la ley de cada paso.

Las diapositivas de esta clase son las de [Operaciones entre conjuntos e identidades]({{ '/assets/slides/clase13.pdf' | relative_url }}) (PDF).

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Unión e intersección

Las cinco operaciones de esta clase se ven así en un diagrama de Venn. En cada uno, **la parte rayada es el resultado**:

<img src="{{ '/assets/images/lessons/mod3/clase12/cinco-operaciones.svg' | relative_url }}" alt="Cinco diagramas de Venn con dos círculos A y B dentro del rectángulo U. La parte rayada es: en la unión, los dos círculos completos; en la intersección, solo la zona común; en la diferencia A − B, la parte de A que queda fuera de B; en el complemento A prima, todo el rectángulo menos el círculo A; en la diferencia simétrica, los dos círculos sin la zona común." width="700" style="display: block; margin: 0 auto;">

**Ejemplo guía de la clase.** Sea $A$ el conjunto de las letras de la palabra *"cálculo"* y $B$ el de las letras de *"matemáticas discretas"*. El universo $U$ son las 27 letras minúsculas del abecedario español (con la ñ).

- **Convención:** las tildes no cuentan como letras distintas (la *á* es la *a*), y cada letra se escribe una sola vez, porque en un conjunto no hay repeticiones.
- Por extensión: $A = \lbrace c, a, l, u, o\rbrace $ y $B = \lbrace m, a, t, e, i, c, s, d, r\rbrace $.
- Por comprensión: $A = \lbrace x \in U \mid x \text{ es una letra de "cálculo"}\rbrace $, y lo mismo para $B$.

<img src="{{ '/assets/images/lessons/mod3/clase12/venn-letras.svg' | relative_url }}" alt="Diagrama de Venn de las letras. Círculo A: l, u y o solo en A; a y c en la zona común. Círculo B: m, t, e, i, s, d y r solo en B. Fuera de los dos círculos, dentro de U: b, f, g, h, j, k, n, ñ, p, q, v, w, x, y, z." width="520" style="display: block; margin: 0 auto;">

> **Unión.** La unión de $A$ y $B$ es el conjunto de los elementos que están en $A$, en $B$ **o en ambos**:
>
> $$A \cup B = \lbrace x \mid x \in A \lor x \in B\rbrace $$
{: .important }

> **Intersección.** La intersección de $A$ y $B$ es el conjunto de los elementos que están **a la vez** en $A$ y en $B$:
>
> $$A \cap B = \lbrace x \mid x \in A \land x \in B\rbrace $$
{: .important }

Observe que cada operación se define con un conectivo del Módulo 1: la unión con $\lor$ y la intersección con $\land$. Por eso, el *"o"* de la unión es **inclusivo**: un elemento que está en los dos conjuntos también está en la unión.

**Ejemplo resuelto.** ¿Qué letras aparecen en alguno de los dos textos? ¿Cuáles aparecen en las dos?

1. **En alguna** (en $A$, en $B$ o en ambas) es la unión. Se juntan las letras de los dos conjuntos y las comunes se escriben una sola vez: $A \cup B = \lbrace a, c, l, u, o, m, t, e, i, s, d, r\rbrace $, con 12 letras.
2. **En las dos** es la intersección: solo la zona común del diagrama, $A \cap B = \lbrace a, c\rbrace $.

> **Duda frecuente — ¿cómo reconozco una intersección en un enunciado?** Busque palabras como *"y"*, *"a la vez"*, *"también"* o *"además"*. Por ejemplo, *"los cuadrados que también son círculos"* es la intersección de los cuadrados ($Q$) y los círculos ($K$). Como ninguna figura es las dos cosas, esa intersección es vacía: $Q \cap K = \varnothing$. Dos conjuntos con intersección vacía son **disyuntos** ([Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }})).
{: .note }

**Verifique usted mismo antes de seguir:** con $X = \lbrace 1, 2, 3, 4\rbrace $ y $Y = \lbrace 3, 4, 5\rbrace $, calcule $X \cup Y$ y $X \cap Y$.

<details markdown="1">
<summary>Ver respuesta</summary>

$X \cup Y = \lbrace 1, 2, 3, 4, 5\rbrace $ (el 3 y el 4 se escriben una sola vez) y $X \cap Y = \lbrace 3, 4\rbrace $.

</details>

---

# Parte II — Diferencia y complemento

> **Diferencia.** La diferencia $A - B$ es el conjunto de los elementos que están en $A$ **pero no** en $B$:
>
> $$A - B = \lbrace x \mid x \in A \land x \notin B\rbrace $$
>
> También se escribe $A \setminus B$ y se llama *complemento relativo* de $B$ en $A$.
{: .important }

**Ejemplo resuelto.** ¿Qué letras están solo en *"cálculo"*? ¿Y solo en *"matemáticas discretas"*?

1. Una forma práctica de calcular $A - B$ es quitarle a $A$ lo que comparte con $B$, es decir, $A \cap B = \lbrace a, c\rbrace $.
2. $A - B = \lbrace c, a, l, u, o\rbrace - \lbrace a, c\rbrace = \lbrace l, u, o\rbrace $.
3. $B - A = \lbrace m, a, t, e, i, c, s, d, r\rbrace - \lbrace a, c\rbrace = \lbrace m, t, e, i, s, d, r\rbrace $.

> **Error común — "$A - B$ y $B - A$ son lo mismo".** No lo son: el orden importa. En el ejemplo, $A - B$ tiene 3 letras y $B - A$ tiene 7. $A - B$ es *"lo de $A$ que no está en $B$"*: se parte de $A$.
{: .warning }

> **Complemento.** Dado un universo $U$, el complemento de $A$ es el conjunto de los elementos de $U$ que **no** están en $A$:
>
> $$A' = U - A = \lbrace x \in U \mid x \notin A\rbrace $$
>
> En este curso se escribe con la comilla, $A'$. En otros textos aparece como $A^c$ o $\overline{A}$: las tres notaciones significan lo mismo.
{: .important }

**El complemento depende del universo.** Sin $U$ no se puede calcular: no hay forma de saber qué *"no está en $A$"* si no se sabe de qué se está hablando.

**Ejemplo resuelto.** ¿Qué letras del abecedario no están en *"cálculo"*? ¿Cuáles no están en *"matemáticas discretas"*?

1. $A' = U - A$: se quitan del abecedario la c, la a, la l, la u y la o. Quedan 22 letras: $A' = \lbrace b, d, e, f, g, h, i, j, k, m, n, ñ, p, q, r, s, t, v, w, x, y, z\rbrace $.
2. $B' = U - B$: se quitan las 9 letras de $B$. Quedan 18: $B' = \lbrace b, f, g, h, j, k, l, n, ñ, o, p, q, u, v, w, x, y, z\rbrace $.
3. Se comprueba contando: $27 - 5 = 22$ y $27 - 9 = 18$. (Esta cuenta es una identidad de cardinalidad que se estudia en la [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}).)

> **Duda frecuente — ¿qué significa la "comillita" junto a la letra?** Es el complemento: $A'$ se lee *"A prima"* o *"complemento de A"*, y es lo mismo que $A^c$ y que $\overline{A}$.
{: .note }

> **Error común — escribir $U - \lbrace A\rbrace $ en lugar de $U - A$.** Las llaves cambian el significado. $U - A$ quita de $U$ **los elementos de $A$**. En cambio, $U - \lbrace A\rbrace $ quita de $U$ un **elemento llamado $A$** (el conjunto $A$ como un solo objeto), que normalmente ni siquiera está en $U$; por eso $U - \lbrace A\rbrace $ suele ser el mismo $U$. Es la diferencia entre $\in$ y $\subseteq$ de la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}).
{: .warning }

Con el complemento, la diferencia se puede escribir de otra manera. Este resultado se usará en la Clase 13:

> **Resultado — la diferencia es una intersección con el complemento.**
>
> $$A - B = A \cap B'$$
>
> **Por qué:** $x \in A - B$ significa $x \in A \land x \notin B$, y $x \notin B$ es lo mismo que $x \in B'$. En el ejemplo: $A \cap B' = \lbrace l, u, o\rbrace = A - B$.
{: .important }

**Verifique usted mismo antes de seguir:** con $U = \lbrace 1, 2, \dots, 8\rbrace $, $X = \lbrace 2, 4, 6, 8\rbrace $ e $Y = \lbrace 1, 2, 3, 4\rbrace $, calcule $X - Y$, $Y - X$, $X'$ y $X \cap Y'$.

<details markdown="1">
<summary>Ver respuesta</summary>

$X - Y = \lbrace 6, 8\rbrace $, $Y - X = \lbrace 1, 3\rbrace $, $X' = \lbrace 1, 3, 5, 7\rbrace $ y $X \cap Y' = \lbrace 6, 8\rbrace $, que es igual a $X - Y$, como dice el resultado.

</details>

---

# Parte III — Diferencia simétrica y resumen

> **Diferencia simétrica.** La diferencia simétrica de $A$ y $B$ es el conjunto de los elementos que están en $A$ o en $B$, **pero no en ambos**. Tiene tres escrituras equivalentes:
>
> $$A \oplus B = (A \cup B) - (A \cap B) = (A - B) \cup (B - A)$$
>
> $$A \oplus B = \lbrace x \mid (x \in A \land x \notin B) \lor (x \in B \land x \notin A)\rbrace $$
>
> También se escribe $A \mathbin{\triangle} B$.
{: .important }

Es el **o exclusivo** ($\oplus$) del Módulo 1: un elemento queda en $A \oplus B$ si está en **exactamente uno** de los dos conjuntos.

**Ejemplo resuelto.** ¿Qué letras están en uno solo de los dos textos? Por los dos caminos:

1. **Unión menos intersección:** $(A \cup B) - (A \cap B)$. De las 12 letras de la unión se quitan la a y la c.
2. **Las dos diferencias juntas:** $(A - B) \cup (B - A) = \lbrace l, u, o\rbrace \cup \lbrace m, t, e, i, s, d, r\rbrace $.
3. Los dos caminos dan lo mismo: $A \oplus B = \lbrace l, u, o, m, t, e, i, s, d, r\rbrace $, con 10 letras.

> **Error común — confundir $A \oplus B$ con $A \cup B$.** La unión usa el *"o"* inclusivo: incluye la zona común. La diferencia simétrica usa el *"o"* exclusivo: la deja por fuera. En el ejemplo, la a y la c están en $A \cup B$ pero no en $A \oplus B$.
{: .warning }

**Resumen de las cinco operaciones.** En la última columna, $U = \lbrace 1, 2, 3, 4\rbrace $, $A = \lbrace 1, 2\rbrace $ y $B = \lbrace 2, 3\rbrace $:

| Operación | Definición | Conectivo del Módulo 1 | En el diagrama | Ejemplo |
|:---|:---|:---|:---|:---|
| Unión $A \cup B$ | $x \in A \lor x \in B$ | $\lor$ | Los dos círculos completos | $\lbrace 1, 2, 3\rbrace $ |
| Intersección $A \cap B$ | $x \in A \land x \in B$ | $\land$ | Solo la zona común | $\lbrace 2\rbrace $ |
| Diferencia $A - B$ | $x \in A \land x \notin B$ | $p \land \neg q$ | $A$ sin la zona común | $\lbrace 1\rbrace $ |
| Complemento $A'$ | $x \in U \land x \notin A$ | $\neg$ | Todo $U$ menos el círculo $A$ | $\lbrace 3, 4\rbrace $ |
| Diferencia simétrica $A \oplus B$ | Exactamente uno de los dos | $\oplus$ (o exclusivo) | Los dos círculos sin la zona común | $\lbrace 1, 3\rbrace $ |

---

# Parte IV — Álgebra de conjuntos: notación e identidades

La tabla anterior muestra que cada operación es un conectivo lógico disfrazado. Por eso, **las leyes de equivalencia del Módulo 1 valen también para los conjuntos**. Para usarlas con comodidad, el curso escribe las operaciones como en un álgebra:

| Lógica | Conjuntos | Notación del curso | Se lee |
|:---:|:---:|:---:|:---|
| $\lor$ | $A \cup B$ | $A + B$ | unión |
| $\land$ | $A \cap B$ | $A \cdot B$, o simplemente $AB$ | intersección |
| $\neg$ | $A'$ | $A'$ | complemento |
| V (verdadero) | $U$ | $1$ | universo |
| F (falso) | $\varnothing$ | $0$ | vacío |

**Orden de las operaciones.** Como en el álgebra de números, primero el complemento ($'$), después la intersección ($\cdot$) y al final la unión ($+$). Así, $A \cdot C + B$ significa $(A \cdot C) + B$; si se quiere otra cosa, se usan paréntesis: $A \cdot (C + B)$. Escribir dos conjuntos seguidos, sin símbolo, es intersección: $ABC = A \cdot B \cdot C$.

> **Cuidado: $+$, $\cdot$, $1$ y $0$ no son números aquí.** $A + B$ es la unión, no una suma, y $1$ es el universo, no el número uno. Por eso, $A + 1 = 1$ es **verdadero** (unir $A$ con todo da todo). Y la cardinalidad de una unión **en general no** es la suma de las cardinalidades, como se verá en la [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}). Cuando el universo contiene los números 0 y 1 (por ejemplo, $U = \lbrace 0, 1, \dots, 9\rbrace $), se escribe $\varnothing$ y $U$ en lugar de $0$ y $1$, y $\cup$ y $\cap$ en lugar de $+$ y $\cdot$, para no confundir.
{: .warning }

**Identidades básicas del álgebra de conjuntos.** Cada una es una ley de equivalencia del Módulo 1 traducida: por ejemplo, De Morgan $(A \cdot B)' = A' + B'$ es $\neg(p \land q) \equiv \neg p \lor \neg q$. Valen para **cualquier** par o terna de conjuntos de un mismo universo.

| Ley | Forma con $\cdot$ (intersección) | Forma con $+$ (unión) |
|:---|:---|:---|
| Idempotencia | $A \cdot A = A$ | $A + A = A$ |
| Identidad | $A \cdot 1 = A$ | $A + 0 = A$ |
| Dominación | $A \cdot 0 = 0$ | $A + 1 = 1$ |
| Conmutativa | $A \cdot B = B \cdot A$ | $A + B = B + A$ |
| Asociativa | $A \cdot (B \cdot C) = (A \cdot B) \cdot C$ | $A + (B + C) = (A + B) + C$ |
| Distributiva | $A \cdot (B + C) = A \cdot B + A \cdot C$ | $A + B \cdot C = (A + B) \cdot (A + C)$ |
| Complemento | $A \cdot A' = 0$ | $A + A' = 1$ |
| Doble complemento | $A'' = A$ | — |
| Absorción | $A \cdot (A + B) = A$ | $A + A \cdot B = A$ |
| De Morgan | $(A \cdot B)' = A' + B'$ | $(A + B)' = A' \cdot B'$ |

En las diapositivas, la ley $A'' = A$ se llama *doble negación*, como en lógica; en Rosen, *ley de complementación*. Escrita con la notación de conjuntos, la tabla dice, por ejemplo, $A \cap U = A$ (identidad), $A \cup A' = U$ (complemento) y $(A \cap B)' = A' \cup B'$ (De Morgan).

**Dos usos que aparecerán enseguida:**

- La distributiva leída **de derecha a izquierda** es *"sacar factor común"*, como en el álgebra: $A \cdot B + A \cdot C = A \cdot (B + C)$.
- La distributiva de $+$ sobre $\cdot$ **no tiene equivalente en los números** ($a + bc \neq (a + b)(a + c)$ en general), pero en conjuntos sí vale.

> **Error común — aplicar De Morgan sin cambiar la operación.** $(A \cdot B)' = A' \cdot B'$ es **falso**: al complementar, la intersección se vuelve unión (y al revés). Contraejemplo: con $U = \lbrace a, b\rbrace $, $A = \lbrace a\rbrace $ y $B = \lbrace b\rbrace $, se tiene $A \cdot B = \varnothing$, luego $(A \cdot B)' = U$, mientras que $A' \cdot B' = \lbrace b\rbrace \cdot \lbrace a\rbrace = \varnothing$.
{: .warning }

---

# Parte V — Demostrar y simplificar con identidades

Las identidades sirven para **demostrar** que dos expresiones son iguales para cualquier conjunto, y para **simplificar** una expresión larga. Se usa el mismo formato del Módulo 1: cada paso en una fila, con la ley que lo justifica.

> **Dos acuerdos para escribir los pasos.**
> - La tabla trae cada ley en una sola forma; por ejemplo, $X \cdot 1 = X$. Si en su expresión los factores o los términos están en otro orden ($1 \cdot X$, $Y \cdot Z + X$), puede escribir la conmutativa como un paso aparte o usarla sin escribirla: las dos maneras son correctas. Las demás leyes siempre se escriben.
> - Si la misma ley se aplica a varios términos a la vez, basta una fila.
{: .note }

**Ejemplo resuelto — demostración.** Demuestre que $(A + B \cdot C)' = (C' + B') \cdot A'$. Se parte del lado izquierdo y se llega al derecho:

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(A + B \cdot C)'$ | Lado izquierdo |
| 2 | $A' \cdot (B \cdot C)'$ | De Morgan en (1), con $X = A$ e $Y = B \cdot C$ en $(X + Y)' = X' \cdot Y'$ |
| 3 | $A' \cdot (B' + C')$ | De Morgan en (2), ahora sobre $(B \cdot C)'$ |
| 4 | $(B' + C') \cdot A'$ | Conmutativa de $\cdot$ en (3) |
| 5 | $(C' + B') \cdot A'$ | Conmutativa de $+$ en (4). Es el lado derecho ∎ |

**Ejemplo resuelto — la distributiva de $+$ sobre $\cdot$.** Simplifique $A \cdot B + A'$.

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $A \cdot B + A'$ | Expresión inicial |
| 2 | $(A + A') \cdot (B + A')$ | Distributiva de $+$ sobre $\cdot$ en (1) |
| 3 | $1 \cdot (B + A')$ | Complemento en (2) |
| 4 | $B + A'$ | Identidad en (3) |

Lo nuevo es el paso 2, que no tiene equivalente en los números: $ab + c$ no es, en general, $(a + c)(b + c)$. En conjuntos sí vale, y sirve para deshacer un $\cdot$ que estorba.

**Ejemplo resuelto — simplificación.** Simplifique $ABC + ABC' + AB'C + AB'C' + A'BC + A'BC' + A'B'C + A'B'C'$.

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $ABC + ABC' + AB'C + AB'C' + A'BC + A'BC' + A'B'C + A'B'C'$ | Expresión inicial |
| 2 | $(ABC + ABC') + (AB'C + AB'C') + (A'BC + A'BC') + (A'B'C + A'B'C')$ | Asociativa en (1) |
| 3 | $AB(C + C') + AB'(C + C') + A'B(C + C') + A'B'(C + C')$ | Distributiva en (2), de derecha a izquierda (factor común) |
| 4 | $AB \cdot 1 + AB' \cdot 1 + A'B \cdot 1 + A'B' \cdot 1$ | Complemento en (3) |
| 5 | $AB + AB' + A'B + A'B'$ | Identidad en (4) |
| 6 | $(AB + AB') + (A'B + A'B')$ | Asociativa en (5) |
| 7 | $A(B + B') + A'(B + B')$ | Distributiva en (6), factor común |
| 8 | $A \cdot 1 + A' \cdot 1$ | Complemento en (7) |
| 9 | $A + A'$ | Identidad en (8) |
| 10 | $1$ | Complemento en (9) |

La expresión completa es el universo. El resultado tiene sentido: cada uno de los ocho términos describe una de las ocho zonas de un diagrama de tres círculos (estar o no estar en $A$, en $B$ y en $C$: $2 \times 2 \times 2 = 8$ combinaciones; el diagrama de tres círculos se dibuja en la Clase 13), y entre todas cubren $U$. Esta idea reaparece en el Módulo 4, con el álgebra de Boole.

**Ejemplo resuelto — calcular con atajos.** Sean $U = \lbrace \text{rojo}, \text{naranja}, \text{amarillo}, \text{verde}, \text{azul}, \text{índigo}, \text{violeta}\rbrace $, $A = \lbrace \text{rojo}, \text{amarillo}, \text{azul}\rbrace $, $B = \lbrace \text{naranja}, \text{verde}, \text{violeta}\rbrace $ y $C = \lbrace \text{rojo}, \text{verde}, \text{índigo}\rbrace $.

| Operación | Desarrollo | Resultado |
|:---|:---|:---|
| $A + B + C$ | Se juntan los tres conjuntos | Los siete colores: $U$ |
| $A \cdot C + B$ | Primero $A \cdot C = \lbrace \text{rojo}\rbrace $, después la unión con $B$ | $\lbrace \text{rojo}, \text{naranja}, \text{verde}, \text{violeta}\rbrace $ |
| $U \cdot (B + C)$ | $U$ es el $1$ de la notación del curso, así que por identidad $U \cdot X = X$: basta calcular $B + C$ | $\lbrace \text{naranja}, \text{verde}, \text{violeta}, \text{rojo}, \text{índigo}\rbrace $ |
| $B \cdot A \cdot U$ | Identidad ($U$ es el $1$): queda $B \cdot A$, y $A$ y $B$ no comparten colores | $\varnothing$ |
| $A \cdot (B \cdot C)'$ | Como $A \cdot X' = A - X$ (Parte II), a $A$ se le quita $B \cdot C = \lbrace \text{verde}\rbrace $, que no está en $A$: no le quita nada | $\lbrace \text{rojo}, \text{amarillo}, \text{azul}\rbrace = A$ |
| $A' \cdot (B + C)$ | $A' = \lbrace \text{naranja}, \text{verde}, \text{índigo}, \text{violeta}\rbrace $, y todos esos colores están en $B + C$ | $\lbrace \text{naranja}, \text{verde}, \text{índigo}, \text{violeta}\rbrace = A'$ |

En la segunda fila, el orden de las operaciones importa: $A \cdot (C + B)$ daría solo $\lbrace \text{rojo}\rbrace $. En la última, el resultado es el mismo $A'$ porque $A + B + C = U$: todo lo que no está en $A$ está en $B$ o en $C$.

> **Duda frecuente — si olvido una identidad, ¿puedo hacer la cuenta completa?** Sí. Listar los elementos y operar directamente es un camino válido: las identidades garantizan que se llega al mismo resultado, y solo ahorran trabajo. Lo que no vale es un paso sin justificación.
{: .note }

**Verifique usted mismo antes de seguir:** demuestre que $A + A' \cdot B = A + B$, con la ley de cada paso.

<details markdown="1">
<summary>Ver respuesta</summary>

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $A + A' \cdot B$ | Lado izquierdo |
| 2 | $(A + A') \cdot (A + B)$ | Distributiva de $+$ sobre $\cdot$ en (1) |
| 3 | $1 \cdot (A + B)$ | Complemento en (2) |
| 4 | $(A + B) \cdot 1$ | Conmutativa en (3) |
| 5 | $A + B$ | Identidad en (4) ∎ |

El paso 4 es la conmutativa escrita como paso aparte. Según el primer acuerdo del comienzo de esta parte, también se puede pasar de (3) a (5) en un solo paso, por identidad.

</details>

---

# 🗂️ Expediente Registro — las cinco consultas

*Este bloque aplica —no explica— lo visto en la clase.*

Con $U = R$, $C = \lbrace \text{ana}, \text{carla}, \text{eva}, \text{frank}\rbrace $ (con pedidos) y $P = \lbrace \text{ana}, \text{beto}, \text{eva}\rbrace $ (premium), cada pedido es una operación:

| Pedido | Operación | Resultado |
|:---|:---|:---|
| 1. Con pedidos que **además** son premium | $C \cap P$ | $\lbrace \text{ana}, \text{eva}\rbrace $ |
| 2. Registrados que **nunca** han hecho un pedido | $C' = R - C$ | $\lbrace \text{beto}, \text{diego}\rbrace $ |
| 3. Con pedidos **o** premium (aviso de mantenimiento) | $C \cup P$ | $\lbrace \text{ana}, \text{beto}, \text{carla}, \text{eva}, \text{frank}\rbrace $ |
| 4. Premium que **todavía no** han comprado | $P - C$ | $\lbrace \text{beto}\rbrace $ |

**Pedido 5: la auditoría.** La base vieja $V$ y la nueva $N$ tienen los mismos usuarios si $V \oplus N = \varnothing$: nadie está en una sola de las dos. El equipo lo calcula y obtiene $V \oplus N = \lbrace \text{carla}, \text{Carla}\rbrace $. La migración escribió *Carla* con mayúscula; para la computadora son dos textos distintos, así que *carla* quedó en $V - N$ (perdida) y *Carla* en $N - V$ (sobrante). Corregido el nombre, $V \oplus N = \varnothing$, es decir, $V = N$.

Para terminar, Beto necesita los registrados que **ni** tienen pedidos **ni** son premium, y lo escribe como $(C \cup P)'$. Ana lo escribe como $C' \cap P'$. Los dos obtienen $\lbrace \text{diego}\rbrace $, y no es casualidad: por De Morgan, las dos expresiones son iguales **para cualquier** base de datos.

> **Conexión con computación — la misma idea en Python y en SQL.** En Python, los conjuntos tienen un operador para cada operación, salvo el complemento, que se calcula como una diferencia con el universo. El $+$ del curso es solo notación: en Python, sumar dos conjuntos da error.
>
> ```python
> R = {"ana", "beto", "carla", "diego", "eva", "frank"}  # universo
> C = {"ana", "carla", "eva", "frank"}                  # con pedidos
> P = {"ana", "beto", "eva"}                            # premium
>
> assert C & P == {"ana", "eva"}                        # intersección
> assert R - C == {"beto", "diego"}                     # complemento
> assert C | P == {"ana", "beto", "carla", "eva", "frank"}  # unión
> assert P - C == {"beto"}                              # diferencia
> assert R - (C | P) == (R - C) & (R - P) == {"diego"}  # De Morgan
>
> V = set(R)                                            # base vieja
> N = {"ana", "beto", "Carla", "diego", "eva", "frank"} # base nueva
> assert V ^ N == {"carla", "Carla"}                    # diferencia simétrica
> ```
>
> En SQL, las mismas operaciones entre los resultados de dos consultas se llaman `UNION`, `INTERSECT` y `EXCEPT` (la diferencia).
{: .note }

Queda un último pedido, de mercadeo: *"¿cuántos correos enviaremos si escribimos a todos los que tienen pedidos o plan premium?"*. Beto suma los clientes con pedidos y los premium… y le salen correos de más. Contar bien es el tema de la [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Unión $A \cup B = A + B$ | $x \in A \lor x \in B$ | El *"o"* es inclusivo: incluye la zona común |
| Intersección $A \cap B = A \cdot B$ | $x \in A \land x \in B$ | *"Además"*, *"también"* y *"a la vez"* indican intersección |
| Diferencia $A - B$ | $x \in A \land x \notin B$; además, $A - B = A \cap B'$ | $A - B \neq B - A$ |
| Complemento $A' = U - A$ | $x \in U \land x \notin A$ | Necesita $U$; no escriba $U - \lbrace A\rbrace $ |
| Diferencia simétrica $A \oplus B$ | $(A - B) \cup (B - A)$ | No es la unión: deja fuera la zona común |
| Notación del curso | $\cup \to +$, $\cap \to \cdot$, $U \to 1$, $\varnothing \to 0$ | Orden: $'$, luego $\cdot$, luego $+$. No son números |
| De Morgan | $(A \cdot B)' = A' + B'$ y $(A + B)' = A' \cdot B'$ | La operación cambia al complementar |
| Demostrar o simplificar | Una fila por paso, con la ley que lo justifica | No saltarse pasos sin ley |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Para más práctica, resuelva los **Bloques E y F** del [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}) (ejercicios 13 a 20).

**P1.** Con $U = \lbrace 1, 2, \dots, 10\rbrace $, $A = \lbrace 1, 2, 3, 4, 5\rbrace $ y $B = \lbrace 4, 5, 6, 7\rbrace $, calcule $A \cup B$, $A \cap B$, $A - B$, $B - A$, $A \oplus B$, $A'$ y $(A \cup B)'$.

**P2.** Sean $D$ los estudiantes que cursan Discretas y $L$ los que cursan Lógica. Escriba con operaciones: (a) cursan las dos; (b) cursan Discretas pero no Lógica; (c) cursan exactamente una de las dos; (d) no cursan ninguna. En (d), dé dos escrituras.

**P3.** Con $A = \lbrace 1, 2\rbrace $ y $B = \lbrace 2, 3, 4\rbrace $, ¿cuántos subconjuntos tiene $A \cup B$?

**P4.** Demuestre que $(A + B) \cdot (A + B') = A$, con la ley de cada paso.

**P5.** Simplifique $(A + B)' + A' \cdot B$ hasta un solo conjunto, con la ley de cada paso.

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** $A \cup B = \lbrace 1, 2, 3, 4, 5, 6, 7\rbrace $; $A \cap B = \lbrace 4, 5\rbrace $; $A - B = \lbrace 1, 2, 3\rbrace $; $B - A = \lbrace 6, 7\rbrace $; $A \oplus B = \lbrace 1, 2, 3, 6, 7\rbrace $; $A' = \lbrace 6, 7, 8, 9, 10\rbrace $; $(A \cup B)' = \lbrace 8, 9, 10\rbrace $.

**P2.** (a) $D \cap L$. (b) $D - L$, o $D \cap L'$. (c) $D \oplus L$. (d) $(D \cup L)'$, o por De Morgan, $D' \cap L'$.

**P3.** Primero la unión: $A \cup B = \lbrace 1, 2, 3, 4\rbrace $, con 4 elementos. Después, $\lvert \mathcal{P}(A \cup B) \rvert = 2^4 = 16$. La fórmula se aplica al conjunto que pide el enunciado, no a $A$ y a $B$ por separado.

**P4.** (1) $(A + B) \cdot (A + B')$, lado izquierdo. (2) $A + B \cdot B'$, distributiva de $+$ sobre $\cdot$, de derecha a izquierda. (3) $A + 0$, complemento. (4) $A$, identidad ∎.

**P5.** (1) $(A + B)' + A' \cdot B$, expresión inicial. (2) $A' \cdot B' + A' \cdot B$, De Morgan. (3) $A' \cdot (B' + B)$, distributiva (factor común). (4) $A' \cdot (B + B')$, conmutativa. (5) $A' \cdot 1$, complemento. (6) $A'$, identidad.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 2, sección 2.2: *"Set Operations"* (operaciones e identidades de conjuntos).
- **[Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }})**, Bloques E y F. La autoevaluación de este tema está al final de la [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
