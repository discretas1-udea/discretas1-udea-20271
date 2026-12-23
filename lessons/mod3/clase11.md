---
layout: default
title: Relaciones entre conjuntos y conjunto potencia
parent: Conjuntos y Relaciones
nav_order: 2
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — La migración que no podía perder a nadie
{: .no_toc }
### Igualdad, subconjunto y subconjunto propio; tipos de conjuntos; conjuntos disyuntos; cardinalidad; conjunto potencia
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 10]({{ '/lessons/mod3/clase10/' | relative_url }}) el equipo corrigió su tablero: el registro de inicios de sesión era una lista, y la pregunta era por un conjunto. Aprendimos a escribir conjuntos por extensión y por comprensión, y a declarar siempre el universo $U$. El caso terminó con una pregunta abierta: ¿cómo se **comparan** dos conjuntos, y cómo se **cuenta** lo que hay en ellos?

## El caso — tres verificaciones antes de migrar

El equipo va a migrar la base de datos del sistema de pedidos a un servidor nuevo. Antes de hacerlo, Ana escribe en el pizarrón tres verificaciones que no pueden fallar:

1. *"Todo cliente que tiene pedidos debe estar registrado."* Si aparece un pedido de alguien que no está en la tabla de registrados, la base nueva lo rechazará.
2. *"Ningún administrador puede ser también cliente."* Es una regla de seguridad de la empresa.
3. *"La aplicación tiene tres interruptores de funciones (modo oscuro, pago con QR y envío exprés). Hay que probar la aplicación con cada combinación de interruptores encendidos."* Beto pregunta cuántas combinaciones son, y nadie responde de inmediato.

Cada verificación es una afirmación sobre conjuntos: la primera dice que un conjunto está **dentro** de otro, la segunda que dos conjuntos **no comparten nada**, y la tercera pregunta **cuántos subconjuntos** tiene un conjunto. Al final de la clase el equipo las resuelve.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Conjunto, $\in$, extensión, comprensión, $U$ | Colección no ordenada de objetos distintos; orden y repetición no importan | [Clase 10]({{ '/lessons/mod3/clase10/' | relative_url }}) |
| Conectivos y De Morgan | $\land$ se lee *"y"* y $\lor$ se lee *"o"*; $\neg(p \land q) \equiv \neg p \lor \neg q$ | [Módulo 1]({{ '/lessons/mod1/' | relative_url }}) |
| Condicional y bicondicional | $p \rightarrow q$ (antecedente $p$, consecuente $q$) es falso solo si $p$ es V y $q$ es F; $p \leftrightarrow q$ es V cuando ambos tienen el mismo valor | [Módulo 1]({{ '/lessons/mod1/' | relative_url }}) |
| $\forall$ y $\exists$ | Un $\forall$ se refuta con un contraejemplo; un $\exists$ se confirma con un testigo | [Sobre los cuantificadores]({{ '/lessons/mod2/clase7/' | relative_url }}) |
| Negación de cuantificadores | $\neg\forall x\, P(x) \equiv \exists x\, \neg P(x)$ y $\neg\exists x\, P(x) \equiv \forall x\, \neg P(x)$ | [Clase 7]({{ '/lessons/mod2/clase7/' | relative_url }}) |

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Igualdad y diferencia

> **Igualdad.** Dos conjuntos son iguales si tienen **exactamente los mismos elementos**:
>
> $$A = B \iff \forall x\,(x \in A \leftrightarrow x \in B)$$
{: .important }

El símbolo $\iff$ se lee *"si y solo si"*: une lo que se define, a la izquierda, con la fórmula lógica que lo caracteriza, a la derecha. Dentro de la fórmula, $\leftrightarrow$ es el bicondicional del Módulo 1.

Por la definición, el orden y la repetición no cuentan: $\lbrace 1, 2, 3\rbrace  = \lbrace 3, 2, 1\rbrace $ y $\lbrace 3, 5, 1\rbrace  = \lbrace 1, 5, 5, 5, 3, 3, 1\rbrace $.

**Diferencia.** $A \neq B$ es la negación de la igualdad: hay **al menos un elemento que está en uno de los conjuntos y no en el otro**. En símbolos:

$$A \neq B \iff \exists x\,(x \in A \leftrightarrow x \notin B)$$

La fórmula se lee mejor en palabras: $x \in A \leftrightarrow x \notin B$ es verdadera justo cuando $x$ está en uno y no en el otro. Revise los cuatro casos:

- $x \in A$ y $x \notin B$: queda V $\leftrightarrow$ V, verdadero.
- $x \notin A$ y $x \in B$: queda F $\leftrightarrow$ F, también verdadero.
- $x$ en los dos, o en ninguno: queda V $\leftrightarrow$ F o F $\leftrightarrow$ V, falso.

En la práctica, para mostrar que dos conjuntos son diferentes basta con **señalar ese elemento**, el *testigo*.

**Ejemplo resuelto.** Sean $A = \lbrace 1, 2, 3\rbrace $, $B = \lbrace 1, 2, 2, 3, 4\rbrace $, $C = \lbrace 1, 3\rbrace $ y $D = \lbrace 3, 3, 2, 1\rbrace $. ¿Cuáles son iguales y cuáles diferentes?

1. Se quitan las repeticiones: $B = \lbrace 1, 2, 3, 4\rbrace $ y $D = \lbrace 1, 2, 3\rbrace $.
2. $A$ y $D$ tienen los mismos elementos: **$A = D$**.
3. Todos los demás pares son diferentes, y cada uno tiene su testigo:

| Par | Testigo | Por qué |
|:---:|:---:|:---|
| $A \neq C$ y $D \neq C$ | $2$ | $2$ está en $A$ (y en $D$) pero no en $C$ |
| $B \neq A$ y $B \neq D$ | $4$ | $4$ está en $B$ pero no en $A$ ni en $D$ |
| $B \neq C$ | $2$ (o $4$) | Están en $B$ pero no en $C$ |

---

# Parte II — Subconjunto y superconjunto

> **Subconjunto.** $A$ es subconjunto de $B$ si **todo** elemento de $A$ está también en $B$:
>
> $$A \subseteq B \iff \forall x\,(x \in A \rightarrow x \in B)$$
>
> Decir que $A \subseteq B$ es lo mismo que decir que $B$ es **superconjunto** de $A$: $B \supseteq A$.
{: .important }

**¿Cuándo $A$ *no* es subconjunto de $B$?** Se niega la definición con lo aprendido en la [Clase 7]({{ '/lessons/mod2/clase7/' | relative_url }}):

$$A \nsubseteq B \iff \neg\forall x\,(x \in A \rightarrow x \in B) \iff \exists x\,\neg(x \in A \rightarrow x \in B) \iff \exists x\,(x \in A \land x \notin B)$$

El último paso usa $\neg(p \rightarrow q) \equiv p \land \neg q$. En palabras: **basta con un elemento de $A$ que no esté en $B$**. Ese elemento es el testigo de $A \nsubseteq B$.

**Ejemplo.** Con $F = \lbrace \text{sábado}, \text{domingo}\rbrace $ (fines de semana) y $S$ = los siete días de la semana: $F \subseteq S$, o lo que es igual, $S \supseteq F$. En cambio, $S \nsubseteq F$, con testigo el lunes.

> **Duda frecuente — si $A \subseteq B$, ¿también $B \subseteq A$?** No necesariamente: el orden importa. El ejemplo anterior tiene $F \subseteq S$ pero $S \nsubseteq F$. (Cuando estudie las relaciones, verá que esto se expresa diciendo que $\subseteq$ no es una relación *simétrica*.)
{: .note }

**Ejemplo resuelto — tres escenarios.** Determine la relación entre $A$ y $B$ en cada caso.

<img src="{{ '/assets/images/lessons/mod3/clase11/tres-escenarios-subconjunto.svg' | relative_url }}" alt="Tres diagramas de Venn. Caso 1: dos círculos separados, A con 1, 2 y 3, B con 4, 5 y 6. Caso 2: dos círculos que se cortan; el 1 solo en A, el 2 y el 3 en la zona común, el 4 solo en B. Caso 3: el círculo B, con 2 y 3, completamente dentro del círculo A, que además tiene el 1 y el 4." width="600" style="display: block; margin: 0 auto;">

| Caso | Conjuntos | Relación | Justificación |
|:---:|:---|:---|:---|
| 1 | $A = \lbrace 1, 2, 3\rbrace $, $B = \lbrace 4, 5, 6\rbrace $ | $A \neq B$, $A \nsubseteq B$, $B \nsubseteq A$ | El $1 \in A$ no está en $B$; el $4 \in B$ no está en $A$ |
| 2 | $A = \lbrace 1, 2, 3\rbrace $, $B = \lbrace 2, 3, 4\rbrace $ | $A \neq B$, $A \nsubseteq B$, $B \nsubseteq A$ | El $1 \in A$ no está en $B$; el $4 \in B$ no está en $A$ |
| 3 | $A = \lbrace 1, 2, 3, 4\rbrace $, $B = \lbrace 2, 3\rbrace $ | $A \neq B$, $B \subseteq A$, $A \nsubseteq B$ | Todo elemento de $B$ está en $A$; el $1 \in A$ no está en $B$ |

> **Error común — "los círculos se cortan, entonces uno es subconjunto del otro".** En el caso 2, $A$ y $B$ comparten el 2 y el 3, y es tentador concluir $A \subseteq B$. Pero $A \subseteq B$ exige que **todos** los elementos de $A$ estén en $B$, y el 1 no lo está. En un diagrama de Venn, $A \subseteq B$ solo cuando el círculo de $A$ queda **completo** dentro del de $B$. Antes de escribir $A \subseteq B$, busque un elemento de $A$ que no esté en $B$: si lo encuentra, $A \nsubseteq B$.
{: .warning }

**Verifique usted mismo antes de seguir:** con $A = \lbrace a, b, c\rbrace $ y $B = \lbrace a, c\rbrace $, ¿se cumple $A \subseteq B$? ¿Y $B \subseteq A$? Donde falle, dé el testigo.

<details markdown="1">
<summary>Ver respuesta</summary>

$A \nsubseteq B$, con testigo $b$: está en $A$ y no en $B$. En cambio, $B \subseteq A$: el $a$ y el $c$ están en $A$.

</details>

---

# Parte III — Subconjunto propio

> **Subconjunto propio.** $A$ es subconjunto propio de $B$ si $A \subseteq B$ y además $B$ tiene **al menos un elemento que no está en $A$**:
>
> $$A \subset B \iff \forall x\,(x \in A \rightarrow x \in B) \land \exists x\,(x \in B \land x \notin A)$$
>
> Equivalentemente: $A \subset B \iff (A \subseteq B) \land (A \neq B)$.
{: .important }

**Ejemplo resuelto.** $A = \lbrace 1, 2\rbrace $ y $B = \lbrace 1, 2, 3\rbrace $.

1. $A \subseteq B$: el 1 y el 2 están en $B$.
2. Hay un elemento de $B$ que no está en $A$: el $3$. Es el testigo.
3. Por lo tanto, $A \subset B$. En cambio, $A \not\subset A$: un conjunto nunca es subconjunto propio de sí mismo, porque no hay testigo.

> **Error común — invertir la segunda parte de la definición.** Es fácil escribir $\exists x\,(x \in A \land x \notin B)$ en lugar de $\exists x\,(x \in B \land x \notin A)$. Con esa versión, la fórmula dice a la vez que *todo* elemento de $A$ está en $B$ y que *algún* elemento de $A$ no está en $B$: es una **contradicción**, siempre falsa. Ni siquiera $\lbrace 1, 2\rbrace  \subset \lbrace 1, 2, 3\rbrace $ la cumpliría. La pregunta que hay que hacerse es *"¿tiene $B$ algo que $A$ no tenga?"*: el elemento debe estar en $B$ y no en $A$. Y una prueba sencilla para cualquier definición formal: evalúela en un ejemplo que debería cumplirla; si da falso, la fórmula está mal.
{: .warning }

**Negación.** Se niega la definición en tres pasos:

1. **De Morgan** ($\neg(p \land q) \equiv \neg p \lor \neg q$) sobre las dos partes de la definición:

   $$A \not\subset B \iff \neg\forall x\,(x \in A \rightarrow x \in B) \lor \neg\exists x\,(x \in B \land x \notin A)$$

2. **Primera parte**, igual que en la Parte II: $\neg\forall x\,(x \in A \rightarrow x \in B) \iff \exists x\,(x \in A \land x \notin B)$, es decir, $A \nsubseteq B$.
3. **Segunda parte**, con la negación de $\exists$ ([Clase 7]({{ '/lessons/mod2/clase7/' | relative_url }})) y la equivalencia $\neg(p \land \neg q) \equiv p \rightarrow q$: $\neg\exists x\,(x \in B \land x \notin A) \iff \forall x\,\neg(x \in B \land x \notin A) \iff \forall x\,(x \in B \rightarrow x \in A)$, es decir, $B \subseteq A$.

Juntando las dos partes:

$$A \not\subset B \iff \exists x\,(x \in A \land x \notin B) \lor \forall x\,(x \in B \rightarrow x \in A)$$

Se lee: *$A$ no es subconjunto propio de $B$ cuando $A \nsubseteq B$ o cuando $B \subseteq A$*. Si ya se sabe que $A \subseteq B$, la segunda opción significa que $A = B$.

**Verifique usted mismo antes de seguir:** ¿es $\lbrace a, c\rbrace  \subset \lbrace a, b, c\rbrace $? ¿Y $\lbrace a, b, c\rbrace  \subset \lbrace c, b, a\rbrace $?

<details markdown="1">
<summary>Ver respuesta</summary>

La primera es verdadera: $\lbrace a, c\rbrace  \subseteq \lbrace a, b, c\rbrace $ y el testigo es $b$, que está en el segundo y no en el primero. La segunda es falsa: los dos conjuntos son iguales (el orden no importa), así que no hay testigo.

</details>

> **Notación.** En este curso, como en Rosen, $\subset$ es siempre subconjunto **propio** y $\subseteq$ es subconjunto. Si consulta otra fuente, revise qué símbolo usa para cada uno: no todos los textos siguen la misma convención.
{: .note }

---

# Parte IV — Todo en términos de subconjuntos

Las tres relaciones anteriores se pueden escribir usando solo $\subseteq$:

| Relación | En términos de subconjuntos |
|:---|:---|
| Igualdad | $A = B \iff (A \subseteq B) \land (B \subseteq A)$ |
| Diferencia | $A \neq B \iff (A \nsubseteq B) \lor (B \nsubseteq A)$ |
| Subconjunto propio | $A \subset B \iff (A \subseteq B) \land (B \nsubseteq A)$ |

La primera fila es la forma habitual de **demostrar** que dos conjuntos son iguales: se muestra que cada uno está contenido en el otro. La segunda es la forma más práctica de leer $A \neq B$: *alguno de los dos tiene algo que el otro no tiene*. La tercera dice lo mismo que $(A \subseteq B) \land (A \neq B)$ de la Parte III: si $A \subseteq B$, que $A$ y $B$ sean distintos equivale a que $B \nsubseteq A$.

**Verifique usted mismo antes de seguir:** para demostrar que $A = B$ con la tabla, ¿qué dos cosas hay que mostrar? Y para mostrar que $A \neq B$, ¿qué basta encontrar?

<details markdown="1">
<summary>Ver respuesta</summary>

Para $A = B$: que $A \subseteq B$ y que $B \subseteq A$. Para $A \neq B$ basta **un** testigo: un elemento de uno de los conjuntos que no esté en el otro.

</details>

<details markdown="1">
<summary><b>Opcional (no entra al parcial): las demostraciones de la igualdad y de la diferencia</b></summary>

Estas demostraciones son de un nivel más avanzado; se incluyen para quien quiera ver cómo la lógica cuantificacional del Módulo 2 justifica la tabla.

**Igualdad:** $A = B \iff (A \subseteq B) \land (B \subseteq A)$.

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $A = B$ | Lado izquierdo |
| 2 | $\forall x\,(x \in A \leftrightarrow x \in B)$ | Definición de igualdad en 1 |
| 3 | $\forall x\,\bigl((x \in A \rightarrow x \in B) \land (x \in B \rightarrow x \in A)\bigr)$ | Equivalencia del bicondicional, $p \leftrightarrow q \equiv (p \rightarrow q) \land (q \rightarrow p)$, en 2 |
| 4 | $\forall x\,(x \in A \rightarrow x \in B) \land \forall x\,(x \in B \rightarrow x \in A)$ | Distributividad de $\forall$ sobre $\land$ en 3 |
| 5 | $(A \subseteq B) \land (B \subseteq A)$ | Definición de subconjunto en 4 |

Como cada paso usa una definición o una **equivalencia** (nunca una regla de inferencia de un solo sentido, como el Modus Ponens), la cadena también se lee de abajo hacia arriba: se demostró la equivalencia completa, no solo una implicación.

**Diferencia:** $A \neq B \iff (A \nsubseteq B) \lor (B \nsubseteq A)$.

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $A \neq B$ | Lado izquierdo |
| 2 | $\neg(A = B)$ | Significado de $\neq$ |
| 3 | $\neg\bigl((A \subseteq B) \land (B \subseteq A)\bigr)$ | Demostración anterior, en 2 |
| 4 | $\neg(A \subseteq B) \lor \neg(B \subseteq A)$ | Ley de De Morgan en 3 |
| 5 | $(A \nsubseteq B) \lor (B \nsubseteq A)$ | Notación $\nsubseteq$ en 4 |

</details>

---

# Parte V — Tipos de conjuntos

| Tipo | Qué es | Ejemplos |
|:---|:---|:---|
| **Vacío** $\varnothing$ | El conjunto **sin elementos**: $\varnothing = \lbrace \, \rbrace $ | $\lbrace x \in \mathbb{N} \mid x < 0\rbrace $; los meses del año con 32 días |
| **Unitario** | Tiene **exactamente un** elemento | $\lbrace 7\rbrace $, $\lbrace \text{domingo}\rbrace $, $\lbrace \varnothing\rbrace $ |
| **Finito** | Tiene exactamente $n$ elementos distintos, para algún $n \in \mathbb{N}$ | Los días de la semana (7); $\lbrace 0, 1, \dots, 9\rbrace $ (10) |
| **Infinito** | No es finito | $\mathbb{N}$; los puntos de una recta |
| **Universal** $U$ | Todos los elementos del contexto ([Clase 10]({{ '/lessons/mod3/clase10/' | relative_url }}), Parte V) | Las letras del abecedario; los palos de una baraja |

Algunos tipos se superponen: el vacío (0 elementos) y todo conjunto unitario (1 elemento) también son **finitos**.

Un conjunto definido por una condición **contradictoria** (que ningún objeto puede cumplir, como *"ser color y no ser color"*, $P \land \neg P$) es siempre el vacío. Hay un solo conjunto vacío: todos los ejemplos de la tabla son el mismo $\varnothing$, porque tienen los mismos elementos (ninguno).

También se habla, de manera informal, de conjuntos **homogéneos** (todos sus elementos son del mismo tipo, como $\lbrace \text{pera}, \text{manzana}, \text{uva}\rbrace $) y **heterogéneos** (de tipos distintos, como los personajes de la *Odisea*: $\lbrace \text{Ulises}, \text{Atenea}, \text{Polifemo}, \text{Circe}\rbrace $, entre humanos, dioses y monstruos).

> **Duda frecuente — ¿$\lbrace \varnothing\rbrace $ es un conjunto vacío?** No. $\varnothing = \lbrace \, \rbrace $ no tiene elementos; $\lbrace \varnothing\rbrace $ tiene **uno**: el conjunto vacío. Es como una caja que contiene una caja vacía: la caja de afuera no está vacía.
{: .note }

> **Resultado.** Para todo conjunto $A$:
> 1. $\varnothing \subseteq A$: el vacío es subconjunto de cualquier conjunto.
> 2. $A \subseteq A$: todo conjunto es subconjunto de sí mismo.
{: .important }

*¿Por qué?* (1) $\varnothing \subseteq A$ dice $\forall x\,(x \in \varnothing \rightarrow x \in A)$. El antecedente $x \in \varnothing$ es falso para todo $x$, y un condicional con antecedente falso es verdadero: la afirmación se cumple *por vacuidad*. Dicho de otro modo: para refutarla haría falta un elemento de $\varnothing$ fuera de $A$, y $\varnothing$ no tiene elementos. (2) $x \in A \rightarrow x \in A$ es verdadero para todo $x$.

**$\in$ no es lo mismo que $\subseteq$.** $\in$ relaciona un **elemento** con un conjunto; $\subseteq$ relaciona **dos conjuntos**. Sea $A = \lbrace 1, \lbrace 1\rbrace , \lbrace 2, 3\rbrace , \varnothing\rbrace $, un conjunto con cuatro elementos: el número 1, el conjunto $\lbrace 1\rbrace $, el conjunto $\lbrace 2, 3\rbrace $ y el conjunto vacío.

| Afirmación | ¿V o F? | Por qué |
|:---|:---:|:---|
| $1 \in A$ | V | El 1 es uno de los cuatro elementos |
| $\lbrace 1\rbrace  \in A$ | V | $\lbrace 1\rbrace $ también es uno de los elementos |
| $\lbrace 1\rbrace  \subseteq A$ | V | Su único elemento, el 1, está en $A$ |
| $\lbrace 2, 3\rbrace  \in A$ | V | $\lbrace 2, 3\rbrace $ es uno de los elementos |
| $\lbrace 2, 3\rbrace  \subseteq A$ | F | Testigo: $2 \in \lbrace 2, 3\rbrace $ pero $2 \notin A$ (el 2 está *dentro* de un elemento de $A$, no en la lista de $A$) |
| $\lbrace \lbrace 1\rbrace \rbrace  \subseteq A$ | V | Su único elemento, $\lbrace 1\rbrace $, está en $A$ |
| $\varnothing \in A$ | V | $\varnothing$ es uno de los elementos |
| $\varnothing \subseteq A$ | V | Por el Resultado (vale para todo $A$) |
| $\lbrace 2\rbrace  \subseteq A$ | F | Testigo: $2 \in \lbrace 2\rbrace $ pero $2 \notin A$ |

> **Error común — confundir $\in$ con $\subseteq$.** Decida por el **símbolo del medio**, no por cómo se ve lo de la izquierda. Para $X \in A$: busque en la lista de elementos de $A$ uno que sea **igual** a $X$, con sus llaves si las tiene (el orden y las repeticiones dentro de esas llaves no importan). Para $X \subseteq A$: revise que **cada uno** de los elementos de $X$, lo que hay dentro de sus llaves exteriores, esté en la lista de $A$ (si $X = \varnothing$, se cumple siempre). Un mismo objeto puede cumplir las dos cosas ($\lbrace 1\rbrace $ y $\varnothing$), solo una ($\lbrace 2, 3\rbrace  \in A$ pero $\lbrace 2, 3\rbrace  \nsubseteq A$; $\lbrace \lbrace 1\rbrace \rbrace  \subseteq A$ pero $\lbrace \lbrace 1\rbrace \rbrace  \notin A$) o ninguna ($\lbrace 2\rbrace $).
{: .warning }

---

# Parte VI — Conjuntos disyuntos

> **Disyuntos.** $A$ y $B$ son disyuntos si **no tienen ningún elemento en común**: todo elemento de $A$ está fuera de $B$.
>
> $$\forall x\,(x \in A \rightarrow x \notin B)$$
{: .important }

Se suele escribir $A \cap B = \varnothing$. El símbolo $\cap$ es la **intersección** (los elementos comunes), que se estudia más adelante con las operaciones entre conjuntos; por ahora, lea $A \cap B = \varnothing$ como *"$A$ y $B$ no tienen elementos comunes"*. En un diagrama de Venn, dos conjuntos disyuntos se dibujan como círculos separados, como en el caso 1 de la Parte II.

**Ejemplo resuelto.** Con $A = \lbrace 2, 3, 4\rbrace $, $B = \lbrace 5, 6, 7\rbrace $ y $C = \lbrace 6, 7, 8\rbrace $:

- $A$ y $B$ son disyuntos: ni el 2, ni el 3, ni el 4 están en $B$.
- $A$ y $C$ son disyuntos, por la misma razón.
- $B$ y $C$ **no** son disyuntos: comparten el 6 (y el 7). Un solo elemento común basta para refutarlo.

---

# Parte VII — Cardinalidad

> **Cardinalidad** de un conjunto finito $A$: el número de elementos **distintos** que tiene. Se escribe $\lvert A \rvert$, $n(A)$ o $\text{card}(A)$.
{: .important }

| Conjunto | Por extensión | Cardinalidad |
|:---|:---|:---:|
| Enteros positivos impares menores que 10 | $\lbrace 1, 3, 5, 7, 9\rbrace $ | $5$ |
| Letras del alfabeto español | $\lbrace a, b, \dots, ñ, \dots, z\rbrace $ | $27$ |
| $E = \lbrace 1, 5, 5, 5, 3, 3, 1\rbrace $ | $\lbrace 1, 3, 5\rbrace $ | $3$ |
| El vacío | $\varnothing = \lbrace \, \rbrace $ | $0$ |
| El conjunto que contiene al vacío | $\lbrace \varnothing\rbrace $ | $1$ |
| Los enteros | $\lbrace \dots, -1, 0, 1, \dots\rbrace $ | Infinita |

Para un conjunto escrito con repeticiones, **primero se quitan las repeticiones y después se cuenta**. Para un conjunto infinito, en el curso basta con decir que su cardinalidad es infinita.

---

# Parte VIII — Conjunto potencia

> **Conjunto potencia** de $A$: el conjunto de **todos los subconjuntos** de $A$, incluidos $\varnothing$ y el propio $A$. Se escribe $\mathcal{P}(A)$. Si $A$ es finito:
>
> $$\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$$
{: .important }

Que $\varnothing$ y $A$ siempre estén en $\mathcal{P}(A)$ es justo el Resultado de la Parte V: $\varnothing \subseteq A$ y $A \subseteq A$.

**¿Por qué $2^n$?** Para formar un subconjunto de $A$, cada elemento toma una decisión de sí o no: *entra* o *no entra*. Con $n$ elementos hay $2 \cdot 2 \cdots 2 = 2^n$ maneras de decidir. En computación, cada subconjunto corresponde a una **cadena de $n$ bits** (1 = entra, 0 = no entra): con $A = \lbrace a, b, c\rbrace $, la cadena `101` es el subconjunto $\lbrace a, c\rbrace $, y las 8 cadenas de `000` a `111` dan los 8 subconjuntos.

**Ejemplo resuelto 1.** $A = \lbrace 0, 1\rbrace $. Como $\lvert A \rvert = 2$, $\lvert \mathcal{P}(A) \rvert = 2^2 = 4$:
$$\mathcal{P}(A) = \lbrace \varnothing, \lbrace 0\rbrace , \lbrace 1\rbrace , \lbrace 0, 1\rbrace \rbrace $$

**Ejemplo resuelto 2.** $B = \lbrace 1, 2, 3\rbrace $. Primero se cuenta: $\lvert B \rvert = 3$, así que $\lvert \mathcal{P}(B) \rvert = 2^3 = 8$. Luego se listan los subconjuntos **por tamaño**, para no olvidar ninguno:

| Tamaño | Subconjuntos | Cuántos |
|:---:|:---|:---:|
| 0 | $\varnothing$ | 1 |
| 1 | $\lbrace 1\rbrace $, $\lbrace 2\rbrace $, $\lbrace 3\rbrace $ | 3 |
| 2 | $\lbrace 1, 2\rbrace $, $\lbrace 1, 3\rbrace $, $\lbrace 2, 3\rbrace $ | 3 |
| 3 | $\lbrace 1, 2, 3\rbrace $ | 1 |

$$\mathcal{P}(B) = \lbrace \varnothing, \lbrace 1\rbrace , \lbrace 2\rbrace , \lbrace 3\rbrace , \lbrace 1, 2\rbrace , \lbrace 1, 3\rbrace , \lbrace 2, 3\rbrace , \lbrace 1, 2, 3\rbrace \rbrace $$

La suma $1 + 3 + 3 + 1 = 8$ confirma la fórmula.

**Ejemplo resuelto 3 — el caso límite.** ¿Cuánto es $\mathcal{P}(\varnothing)$?

1. $\lvert \varnothing \rvert = 0$, luego $\lvert \mathcal{P}(\varnothing) \rvert = 2^0 = 1$.
2. El único subconjunto de $\varnothing$ es el propio $\varnothing$. Por lo tanto, $\mathcal{P}(\varnothing) = \lbrace \varnothing\rbrace $: un conjunto **unitario**, que no es vacío.

> **Error común — $\mathcal{P}(\varnothing)$.** Es frecuente escribir $\lvert \mathcal{P}(\varnothing) \rvert = 2^1 = 2$ y $\mathcal{P}(\varnothing) = \lbrace \varnothing, \lbrace \varnothing\rbrace \rbrace $. El vacío tiene **0** elementos, no 1: el exponente es $0$ y el resultado es $\mathcal{P}(\varnothing) = \lbrace \varnothing\rbrace $. Además, $\lbrace \varnothing\rbrace $ no es subconjunto de $\varnothing$: su único elemento, $\varnothing$, no es elemento de $\varnothing$ (que no tiene ninguno). Ese $\varnothing$ es el testigo de $\lbrace \varnothing\rbrace  \nsubseteq \varnothing$.
{: .warning }

> **Error común — confundir $\mathcal{P}(A)$ con $\lvert \mathcal{P}(A) \rvert$.** $\mathcal{P}(A)$ es un **conjunto** (de conjuntos); $\lvert \mathcal{P}(A) \rvert$ es un **número**. Escribir $\lvert \mathcal{P}(B) \rvert = \lbrace \varnothing, \lbrace 1\rbrace , \dots\rbrace $ mezcla las dos cosas: lo correcto es $\lvert \mathcal{P}(B) \rvert = 8$ y $\mathcal{P}(B) = \lbrace \varnothing, \lbrace 1\rbrace , \dots\rbrace $.
{: .warning }

> **Duda frecuente — si el enunciado también da un universo $U$, ¿la fórmula se aplica a $U$?** No: se aplica al conjunto que pide el enunciado. Si piden $\mathcal{P}(A)$, se usa $\lvert A \rvert$, no $\lvert U \rvert$.
{: .note }

---

# 🗂️ Expediente Registro — las tres verificaciones

*Este bloque aplica —no explica— lo visto en la clase.*

**Verificación 1: todo cliente con pedidos está registrado.** Sean $R$ = los registrados y $C$ = los clientes que tienen pedidos. La regla es $C \subseteq R$. El equipo no revisa los cientos de clientes que sí cumplen: busca un **testigo** de $C \nsubseteq R$. Lo encuentra: hay pedidos de *frank*, que no está en $R$. Con ese único elemento, la regla falla y la migración se detiene hasta corregirlo. En las bases de datos relacionales esta regla tiene nombre: **llave foránea** (*foreign key*). Todo cliente que aparece en la tabla de pedidos debe existir en la tabla de registrados. (Con más precisión: los valores no nulos de la columna que hace la referencia deben ser un subconjunto de los valores de la columna clave de la tabla referenciada.)

**Verificación 2: ningún administrador es cliente.** Sean $Ad$ = los administradores y $Cl$ = los clientes. La regla es que $Ad$ y $Cl$ sean **disyuntos**: $\forall x\,(x \in Ad \rightarrow x \notin Cl)$. Se revisan los administradores uno por uno y ninguno aparece entre los clientes: la regla se cumple.

**Verificación 3: ¿cuántas combinaciones de interruptores?** Con $I = \lbrace \text{oscuro}, \text{QR}, \text{exprés}\rbrace $, cada combinación de interruptores encendidos es un subconjunto de $I$ (incluida la de ninguno encendido, $\varnothing$, y la de todos, $I$). Son $\lvert \mathcal{P}(I) \rvert = 2^3 = 8$ combinaciones. Beto respira aliviado, hasta que Ana le recuerda que el próximo año la aplicación tendrá 20 interruptores: $2^{20} = 1\,048\,576$ combinaciones.

> **Conexión con computación — la misma idea en Python.** En Python, `<=` es $\subseteq$, `<` es $\subset$, y `isdisjoint` decide si dos conjuntos son disyuntos:
>
> ```python
> from itertools import combinations
>
> registrados = {"ana", "beto", "carla", "diego", "eva"}
> con_pedidos = {"ana", "carla", "eva", "frank"}
> assert not (con_pedidos <= registrados)                    # C no es subconjunto de R
> testigos = {x for x in con_pedidos if x not in registrados}
> assert testigos == {"frank"}                               # el testigo
>
> administradores = {"diego"}
> clientes = {"ana", "carla", "eva", "frank"}
> assert administradores.isdisjoint(clientes)                # disyuntos
>
> assert {1, 2} < {1, 2, 3}                                  # subconjunto propio
> assert not ({1, 2, 3} < {1, 2, 3})                         # nadie es propio de sí mismo
> assert set() <= {1, 2, 3}                                  # el vacío es subconjunto de todo
> assert type({}) is dict and len(set()) == 0                # cuidado: el vacío se escribe set(), no {}
>
> # frozenset es un conjunto que no se puede modificar: Python solo
> # admite conjuntos de ese tipo como elementos de otro conjunto
> def potencia(A):
>     A = list(A)
>     return {frozenset(c) for k in range(len(A) + 1) for c in combinations(A, k)}
>
> interruptores = {"oscuro", "QR", "expres"}
> assert len(potencia(interruptores)) == 2 ** 3 == 8
> assert potencia(set()) == {frozenset()}                    # P(vacío) = {vacío}
> ```
{: .note }

---

## Ejercicios propuestos

Las respuestas finales están en el **Solucionario**, al final del documento. Para más práctica, resuelva los **Bloques B y C** del [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}) (ejercicios 3 a 8). Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase11_autoevaluacion/' | relative_url }}).

**P1.** Con $A = \lbrace a, b\rbrace $, $B = \lbrace a, b, c\rbrace $ y $C = \lbrace b, c, d\rbrace $, decida si son verdaderas o falsas, y dé un testigo en cada caso falso: (a) $A \subseteq B$; (b) $A \subset B$; (c) $B \subseteq C$; (d) $C \supseteq A$; (e) $B \subset B$.

**P2.** Explique, con $A = \lbrace 5\rbrace $ y $B = \lbrace 5, 6\rbrace $, por qué la fórmula $\forall x\,(x \in A \rightarrow x \in B) \land \exists x\,(x \in A \land x \notin B)$ no sirve como definición de $A \subset B$.

**P3.** Clasifique (vacío, unitario, finito, infinito; puede aplicar más de uno) y dé la cardinalidad cuando sea finita: (a) $\lbrace x \in \mathbb{Z} \mid x^2 = 4\rbrace $; (b) $\lbrace x \in \mathbb{N} \mid x + 1 = 0\rbrace $; (c) $\lbrace \lbrace \varnothing\rbrace \rbrace $; (d) $\lbrace x \in \mathbb{Z} \mid x > 100\rbrace $.

**P4.** ¿Son disyuntos? (a) los pares y los impares de $\mathbb{Z}$; (b) $\lbrace 1, 2, 3\rbrace $ y $\lbrace 3, 4\rbrace $; (c) $\varnothing$ y $\lbrace 1\rbrace $.

**P5.** Sea $B = \lbrace a, \lbrace a\rbrace \rbrace $. ¿Son verdaderas o falsas? (a) $a \in B$; (b) $\lbrace a\rbrace  \in B$; (c) $\lbrace a\rbrace  \subseteq B$; (d) $\lbrace \lbrace a\rbrace \rbrace  \subseteq B$; (e) $\varnothing \in B$.

**P6.** Sea $T = \lbrace x, y, z, w\rbrace $. (a) ¿Cuánto vale $\lvert \mathcal{P}(T) \rvert$? (b) Liste los subconjuntos de $T$ con exactamente dos elementos. (c) ¿Cuánto vale $\lvert \mathcal{P}(\lbrace \varnothing\rbrace ) \rvert$? Liste $\mathcal{P}(\lbrace \varnothing\rbrace )$.

---

## Veredicto — El equipo cierra el caso

Ana resume la jornada en el canal del equipo:

> *"Para afirmar que un conjunto está dentro de otro hay que revisar **todos** sus elementos; para negarlo basta **un** testigo. Por eso la verificación 1 falló con un solo cliente, y por eso la 2 exigió revisar a todos los administradores. Y la 3 nos recordó la lección de los tests: probar casos uno por uno no escala. Con 20 interruptores ya son más de un millón de combinaciones. Hace falta razonar."*

El equipo corrige el registro de *frank* y migra la base. Pero en la base nueva aparecen consultas que **combinan** conjuntos: los clientes que *además* son premium, los registrados que *nunca* han hecho un pedido. Esas son las operaciones entre conjuntos, y vienen a continuación.

---

## Errores frecuentes — repaso rápido

| Error | Por qué está mal | Dónde se explica |
|:---|:---|:---|
| Concluir $A \subseteq B$ porque $A$ y $B$ comparten algunos elementos | $A \subseteq B$ exige que **todo** elemento de $A$ esté en $B$ | Parte II |
| Definir $A \subset B$ con $\exists x\,(x \in A \land x \notin B)$ | Contradice $A \subseteq B$: la fórmula queda siempre falsa | Parte III |
| Creer que $\lbrace \varnothing\rbrace $ es vacío | Tiene un elemento: $\lvert \lbrace \varnothing\rbrace  \rvert = 1$ | Partes V y VII |
| Confundir $\in$ con $\subseteq$ | $\in$ es elemento–conjunto; $\subseteq$ es conjunto–conjunto | Parte V |
| Contar repeticiones al calcular $\lvert A \rvert$ | Primero se quitan las repeticiones | Parte VII |
| Escribir $\mathcal{P}(\varnothing) = \lbrace \varnothing, \lbrace \varnothing\rbrace \rbrace $ | $\lvert \varnothing \rvert = 0$, luego $\mathcal{P}(\varnothing) = \lbrace \varnothing\rbrace $ | Parte VIII |
| Escribir $\lvert \mathcal{P}(A) \rvert = \lbrace \dots\rbrace $ | $\lvert \mathcal{P}(A) \rvert$ es un número, no un conjunto | Parte VIII |

---

## Resultados de aprendizaje

Al finalizar este documento, usted debería ser capaz de:

- **Decidir** si entre dos conjuntos se cumple $=$, $\subseteq$, $\subset$ o si son disyuntos, y **justificarlo** con la definición o con un testigo.
- **Distinguir** $\in$ de $\subseteq$, y $\varnothing$ de $\lbrace \varnothing\rbrace $.
- **Clasificar** un conjunto como vacío, unitario, finito o infinito.
- **Calcular** la cardinalidad de un conjunto finito.
- **Construir** $\mathcal{P}(A)$ para conjuntos pequeños y **calcular** $\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$ sin listarlo.

## Ficha de bolsillo

| Concepto | Definición | Para refutarlo |
|:---|:---|:---|
| $A = B$ | $\forall x\,(x \in A \leftrightarrow x \in B)$ | Un elemento que esté en uno y no en el otro |
| $A \subseteq B$ | $\forall x\,(x \in A \rightarrow x \in B)$ | Un $x \in A$ con $x \notin B$ |
| $A \subset B$ | $A \subseteq B$ y $\exists x\,(x \in B \land x \notin A)$ | Un $x \in A$ con $x \notin B$, o que $B \subseteq A$ |
| Disyuntos | $\forall x\,(x \in A \rightarrow x \notin B)$ | Un elemento común |
| Siempre | $\varnothing \subseteq A$, $A \subseteq A$ | — |
| Cardinalidad | $\lvert A \rvert$ = número de elementos distintos | — |
| Conjunto potencia | $\mathcal{P}(A)$ = todos los subconjuntos; $\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$ | — |

## Referencias y material para profundizar
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 2, sección 2.1: *"Sets"* (subconjuntos, cardinalidad y conjunto potencia).
- **[Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }})**, Bloques B y C.
- **[Autoevaluación de las Clases 10 y 11]({{ '/lessons/mod3/clase11_autoevaluacion/' | relative_url }})**.

> Si el acceso a internet es limitado, no es necesario consultar estas fuentes para completar el curso: el contenido de este documento es suficiente.
{: .note }

## Solucionario — Ejercicios propuestos

<details markdown="1">
<summary><b>Presione aquí para ver las respuestas</b></summary>
<br>

**P1.** (a) V. (b) V: $c \in B$ y $c \notin A$. (c) F: testigo $a$, que está en $B$ y no en $C$. (d) F: testigo $a$, que está en $A$ y no en $C$. (e) F: ningún conjunto es subconjunto propio de sí mismo (no hay testigo en $B$ fuera de $B$).

**P2.** Aquí sí debería cumplirse $A \subset B$, pero la fórmula da falso: su primera parte es verdadera (el 5 está en $B$), y la segunda pide un elemento de $A$ que no esté en $B$, que no existe. En general, las dos partes se contradicen, así que la fórmula es siempre falsa. La definición correcta pide $\exists x\,(x \in B \land x \notin A)$, y aquí el testigo es el 6.

**P3.** (a) $\lbrace -2, 2\rbrace $: finito, cardinalidad 2. (b) Vacío ($x = -1 \notin \mathbb{N}$): finito, cardinalidad 0. (c) Unitario (y finito): su único elemento es $\lbrace \varnothing\rbrace $; cardinalidad 1. (d) Infinito.

**P4.** (a) Sí: ningún entero es par e impar a la vez. (b) No: comparten el 3. (c) Sí: $\varnothing$ no tiene elementos, así que no comparte ninguno.

**P5.** (a) V. (b) V. (c) V: su único elemento, $a$, está en $B$. (d) V: su único elemento, $\lbrace a\rbrace $, está en $B$. (e) F: los elementos de $B$ son $a$ y $\lbrace a\rbrace $; $\varnothing$ no es uno de ellos (aunque sí $\varnothing \subseteq B$).

**P6.** (a) $2^4 = 16$. (b) $\lbrace x, y\rbrace $, $\lbrace x, z\rbrace $, $\lbrace x, w\rbrace $, $\lbrace y, z\rbrace $, $\lbrace y, w\rbrace $, $\lbrace z, w\rbrace $: seis. (c) $\lvert \lbrace \varnothing\rbrace  \rvert = 1$, así que $\lvert \mathcal{P}(\lbrace \varnothing\rbrace ) \rvert = 2^1 = 2$, y $\mathcal{P}(\lbrace \varnothing\rbrace ) = \lbrace \varnothing, \lbrace \varnothing\rbrace \rbrace $.

</details>

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
