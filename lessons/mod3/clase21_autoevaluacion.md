---
layout: default
title: Autoevaluación 21 - Elementos extremos y cotas
parent: Elementos extremos y cotas
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clase 21
{: .no_toc }
### Maximales, máximo, cotas, supremo e ínfimo
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 21 — Elementos extremos y cotas]({{ '/lessons/mod3/clase21/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de la Clase 21. Varios están construidos alrededor de los **errores comunes** de esa clase: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Primera parte — Maximales, minimales, máximo y mínimo

*Objetivo: identificar los extremos de un orden parcial finito, por su Hasse o por una regla, y justificar cada «no existe» con un testigo (Clase 21, Partes I y II).*

**Ítem 1**
Este es el Hasse de un orden parcial sobre $\lbrace r, t, u, v, w, z\rbrace $:

<img src="{{ '/assets/images/lessons/mod3/clase21/item1-hasse.svg' | relative_url }}" alt="Diagrama de Hasse sobre r, t, u, v, w y z. A la izquierda, una línea vertical con r abajo y, subiendo, t, u y v. De r sube otra línea a w, a la derecha, a la altura de t. De z, a la derecha y a la altura de u, sube una línea a v." width="320" style="display: block; margin: 0 auto;">

- (a) Halle los maximales, los minimales, el máximo y el mínimo.
- (b) ¿Por qué $w$ es o no es maximal, si está dibujado más abajo que $u$? ¿Por qué $z$ es o no es minimal, si está más arriba que $t$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Los maximales son $v$ y $w$, y los minimales, $r$ y $z$. **No hay máximo**: $v$ y $w$ son dos maximales distintos; por ejemplo, $w \not\preceq v$. **No hay mínimo**: $r$ y $z$ son dos minimales distintos. (b) $w$ **es** maximal: su única línea baja a $r$, y ninguna sube desde $w$. $z$ **es** minimal: su única línea sube a $v$, y ninguna le llega desde abajo. Que $w$ esté más abajo que $u$ no le impide ser maximal, y que $z$ esté más arriba que $t$ no le impide ser minimal: deciden las líneas. *Si falló (a) o (b): Clase 21, Parte I, el error común de la altura, y Parte II.*

</details>

**Ítem 2**
Sea el poset $(\lbrace 2, 3, 8, 12, 18\rbrace , \mid)$.

- (a) Halle sus maximales y sus minimales.
- (b) ¿Tiene máximo? ¿Tiene mínimo?
- (c) ¿Qué entero positivo, agregado al conjunto, haría que hubiera máximo? ¿Hay uno solo?
- (d) ¿Qué entero positivo, agregado al conjunto, haría que hubiera mínimo? ¿Hay uno solo?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Maximales 8, 12 y 18: ninguno tiene un múltiplo en el conjunto. Minimales 2 y 3: ningún otro elemento los divide. (b) **No** tiene máximo: hay tres maximales. **No** tiene mínimo: hay dos minimales. (c) Cualquier múltiplo positivo de 72, como 72 o 144: no hay uno solo. El máximo tendría que ser múltiplo de 8, de 12 y de 18, y ninguno de los cinco elementos lo es, así que solo puede serlo el número agregado. El menor es 72; el 36 no sirve, porque $8 \nmid 36$. (d) Solo el 1: el mínimo tendría que dividir a 2 y a 3. *Si falló (a): Clase 21, Parte I, el ejemplo por una regla. Si falló (b), (c) o (d): Clase 21, Parte II.*

</details>

**Ítem 3**
Diga si cada afirmación sobre un orden parcial finito es verdadera (V) o falsa (F). Si es falsa, dé un ejemplo o una razón que lo muestre.

- (a) Todo máximo es maximal.
- (b) Todo maximal es máximo.
- (c) Un poset puede tener dos máximos.
- (d) Un elemento sin ninguna línea en el Hasse no es maximal ni minimal.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **V**: si $m$ es el máximo y $m \prec x$, también $x \preceq m$, y la antisimetría daría $x = m$. (b) **F**: en el ítem 1, $w$ es maximal y no es máximo. (c) **F**: si $a$ y $a'$ son máximos, $a \preceq a'$ y $a' \preceq a$, y por la antisimetría $a = a'$. (d) **F**: es maximal y minimal a la vez, porque no sube ni baja ninguna línea. *Si falló (a), (b) o (c): Clase 21, Parte II. Si falló (d): Clase 21, Parte I.*

</details>

---

## Segunda parte — Cotas, supremo e ínfimo

*Objetivo: hallar las cotas de un subconjunto, su supremo y su ínfimo, y separar «no hay cotas» de «hay cotas, pero ninguna precede a todas» o, en el ínfimo, «ninguna sigue a todas» (Clase 21, Partes III y IV).*

**Ítem 4**
Este es el Hasse de un orden parcial sobre $\lbrace k, m, n, p, q, s\rbrace $:

<img src="{{ '/assets/images/lessons/mod3/clase21/item4-hasse.svg' | relative_url }}" alt="Diagrama de Hasse sobre k, m, n, p, q y s. Abajo, k y m, a la misma altura. Líneas de k a n, de m a n y de m a p; n y p están a la misma altura. De n y de p suben líneas a q y a s, que están arriba, a la misma altura." width="280" style="display: block; margin: 0 auto;">

- (a) Halle los maximales, los minimales, el máximo y el mínimo.
- (b) Para $B_1 = \lbrace k, m\rbrace $, halle las cotas superiores e inferiores, el supremo y el ínfimo.
- (c) Lo mismo para $B_2 = \lbrace n, p\rbrace $.
- (d) Lo mismo para $B_3 = \lbrace m, n\rbrace $.

En cada supremo o ínfimo que no exista, diga cuál de las dos razones es.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Maximales $q$ y $s$; minimales $k$ y $m$. **No hay máximo** ni **mínimo**: hay dos maximales y dos minimales. (b) Cotas superiores $n$, $q$ y $s$, todas fuera de $B_1$. Como $n \preceq q$ y $n \preceq s$, $\sup B_1 = n$, que no está en $B_1$. No hay cotas inferiores: nada precede a la vez a $k$ y a $m$. El ínfimo **no existe, porque no hay cotas**. (c) Cotas superiores $q$ y $s$; el supremo **no existe, porque hay cotas pero ninguna precede a la otra**: $q$ y $s$ son incomparables. La única cota inferior es $m$, porque $k \not\preceq p$; $\inf B_2 = m$. (d) $m \preceq n$, así que $\sup B_3 = n$ e $\inf B_3 = m$, los dos en $B_3$: $B_3$ tiene máximo y mínimo. Las cotas superiores son $n$, $q$ y $s$, y la inferior, $m$. *Si falló (a): Clase 21, Partes I y II. Si buscó las cotas solo en $B$: Clase 21, Parte III. Si falló un supremo o un ínfimo: Clase 21, Parte IV.*

</details>

**Ítem 5**
Sea $\mathcal{F} = \lbrace \varnothing, \lbrace 1\rbrace , \lbrace 2\rbrace , \lbrace 1, 3\rbrace , \lbrace 2, 3\rbrace \rbrace $, ordenado por $\subseteq$. Alguien respondió: «Mínimo: $\varnothing$. Máximo: $\varnothing$».

- (a) ¿Cuál de las dos respuestas es correcta? Dé los maximales, los minimales, el máximo y el mínimo.
- (b) Para $B = \lbrace \lbrace 1, 3\rbrace , \lbrace 2, 3\rbrace \rbrace $, halle las cotas superiores e inferiores, el supremo y el ínfimo. ¿Dónde va $\varnothing$ y dónde «no existe»?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) «Mínimo: $\varnothing$» es **correcta**: $\varnothing$ es un elemento de $\mathcal{F}$ y está contenido en todos. «Máximo: $\varnothing$» es **falsa**: dice que el máximo es el conjunto vacío, y $\lbrace 1, 3\rbrace \not\subseteq \varnothing$. Lo correcto es «no existe». Los maximales son $\lbrace 1, 3\rbrace $ y $\lbrace 2, 3\rbrace $, y el único minimal es $\varnothing$, que es el mínimo. (b) Una cota superior tendría que contener a $\lbrace 1, 3\rbrace $ y a $\lbrace 2, 3\rbrace $, y ningún conjunto de $\mathcal{F}$ lo hace: el **conjunto** de cotas superiores es $\varnothing$, y el supremo **no existe**. Las cotas inferiores son los conjuntos de $\mathcal{F}$ contenidos en los dos: solo $\varnothing$, porque $\lbrace 3\rbrace $ no está en $\mathcal{F}$. El ínfimo **existe y es** $\varnothing$. *Si falló (a): Clase 21, Parte II, el error común de $\varnothing$. Si falló (b): Clase 21, Partes III y IV.*

</details>

**Ítem 6**
Sea el poset $(\lbrace 2, 3, 4, 6, 12, 18\rbrace , \mid)$.

- (a) Halle el supremo y el ínfimo de $\lbrace 4, 6\rbrace $.
- (b) Halle las cotas superiores e inferiores, el supremo y el ínfimo de $\lbrace 12, 18\rbrace $.
- (c) Halle el supremo de $\lbrace 2, 3\rbrace $.
- (d) Quite el 6 del conjunto. En $(\lbrace 2, 3, 4, 12, 18\rbrace , \mid)$, ¿tiene supremo $\lbrace 2, 3\rbrace $? ¿Tiene ínfimo $\lbrace 12, 18\rbrace $?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) La única cota superior es 12, múltiplo de 4 y de 6, y la única cota inferior es 2: $\sup = 12$ e $\inf = 2$. (b) No hay cotas superiores: ningún elemento es múltiplo de 12 y de 18. El supremo **no existe, porque no hay cotas**. Las cotas inferiores son 2, 3 y 6, y las tres dividen a 6: $\inf = 6$. (c) Las cotas superiores son 6, 12 y 18, y 6 divide a las tres: $\sup = 6$. (d) **No** y **no**. Sin el 6, las cotas superiores de $\lbrace 2, 3\rbrace $ son 12 y 18, y ninguna divide a la otra; las cotas inferiores de $\lbrace 12, 18\rbrace $ son 2 y 3, y tampoco. En el primer caso hay cotas, pero ninguna precede a todas; en el segundo hay cotas, pero ninguna sigue a todas. El supremo depende del conjunto $A$, no solo de $B$. *Si falló cualquier literal: Clase 21, Partes III y IV.*

</details>

---

## Tercera parte — Distinguir y juzgar

*Objetivo: distinguir maximal de máximo, cota de supremo y «está en $B$» de «está en $A$»; juzgar justificaciones y modelar con un orden (Clase 21, todas las partes).*

**Ítem 7**
Siete compañeros justificaron así. Las cinco primeras son sobre el Hasse del ítem 4; las dos últimas son generales. ¿Cuáles justificaciones son válidas?

- (i) «$q$ es el máximo, porque ningún elemento está dibujado más arriba que $q$».
- (ii) «No hay máximo, porque $q$ y $s$ son dos maximales distintos».
- (iii) «$m$ es cota inferior de $\lbrace n, p\rbrace $, porque de $m$ sube una línea a $n$ y otra a $p$».
- (iv) «$k$ es cota inferior de $\lbrace n, p\rbrace $, porque está dibujado más abajo que los dos».
- (v) «$\lbrace n, p\rbrace $ no tiene supremo, porque no tiene cotas superiores».
- (vi) «Si ninguna cota superior de $B$ está en $B$, entonces $B$ no tiene supremo».
- (vii) «En el Hasse de un poset finito, el elemento dibujado más arriba que todos los demás es el máximo».

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Solo **(ii) y (iii)** son válidas. (i) La conclusión es falsa: $s \not\preceq q$, así que $q$ no es el máximo; estar arriba no basta. (ii) Si hubiera máximo, sería el único maximal: dos maximales distintos lo impiden en cualquier poset. (iii) Las dos líneas dicen $m \prec n$ y $m \prec p$. (iv) La conclusión es falsa: $k \not\preceq p$, porque ningún camino que siempre sube va de $k$ a $p$. (v) La conclusión es cierta, pero la razón es falsa: $\lbrace n, p\rbrace $ tiene las cotas superiores $q$ y $s$; no tiene supremo porque son incomparables. (vi) Falla con $B_1 = \lbrace k, m\rbrace $ del ítem 4: ninguna de sus cotas superiores, $n$, $q$ y $s$, está en $B_1$, y $\sup B_1 = n$. (vii) Falla con el ítem 1: $v$ está dibujado más arriba que todos, y no es el máximo, porque $w \not\preceq v$. *Si falló (i) o (vii): Clase 21, Parte I, el error común de la altura, y Parte II, el error común de tomar un maximal por el máximo. Si falló (ii): Clase 21, Parte II. Si falló (iii): Clase 21, Parte III. Si falló (iv): Clase 21, Parte III, y Parte I, el error común de la altura. Si falló (v) o (vi): Clase 21, Parte IV.*

</details>

**Ítem 8**
Un bloque de seis asignaturas, lógica, cálculo, discretas, estructuras, algoritmos y bases, se ordena por «$x = y$, o $x$ debe aprobarse antes de cursar $y$». Los prerrequisitos directos son estos: discretas requiere lógica; estructuras requiere discretas; algoritmos requiere cálculo y estructuras; bases requiere estructuras.

- (a) Halle los maximales, los minimales, el máximo y el mínimo, y diga qué significan en el plan de estudios.
- (b) Para $B = \lbrace \text{algoritmos}, \text{bases}\rbrace $, halle las cotas superiores e inferiores, el supremo y el ínfimo.
- (c) Sin agregar asignaturas, ¿qué prerrequisito directo nuevo, uno solo, haría que el bloque tuviera máximo, sin que deje de ser un orden? ¿Hay una sola opción?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Los maximales son algoritmos y bases: ninguna asignatura del bloque las requiere. Los minimales son lógica y cálculo: no requieren ninguna. **No hay máximo** ni **mínimo**: hay dos de cada uno. (b) Las cotas inferiores son lógica, discretas y estructuras, que se aprueban antes de las dos; cálculo no, porque bases no la requiere. El ínfimo es estructuras, el último requisito común. No hay cotas superiores: el supremo **no existe, porque no hay cotas**. (c) **Hay tres opciones**:

- bases requiere algoritmos: el máximo es bases;
- algoritmos requiere bases: el máximo es algoritmos;
- cálculo requiere bases: entonces bases precede a cálculo, que precede a algoritmos, y el máximo es algoritmos.

Cualquier otro prerrequisito nuevo, o crea una vuelta (un camino que regresa a la asignatura de la que salió: por la transitividad, dos asignaturas distintas se precederían mutuamente, y la antisimetría lo prohíbe), y el bloque deja de ser un orden, o deja dos maximales. *Si falló (a): Clase 21, Partes I y II. Si falló (b): Clase 21, Partes III y IV. Si encontró menos de tres opciones en (c): Clase 21, Parte II; un solo maximal en un poset finito es el máximo.*

</details>

**Ítem 9**
¿Existe un poset finito con cada propiedad? Si existe, dé un ejemplo; si no, diga por qué.

- (a) Dos maximales y un máximo.
- (b) Un solo maximal y ningún máximo.
- (c) Un subconjunto $B$ con dos cotas superiores y sin supremo.
- (d) Un elemento que sea maximal y minimal a la vez.
- (e) Un subconjunto $B$ cuyo supremo no está en $B$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **No**: si hay máximo, es el único maximal. (b) **No**: en un poset finito, un solo maximal es el máximo. (c) **Sí**: $\lbrace n, p\rbrace $ en el ítem 4, con las cotas $q$ y $s$. (d) **Sí**: cualquier elemento suelto; por ejemplo, en $\lbrace 1, 2\rbrace $ con solo los dos lazos, el 1 y el 2 son maximales y minimales. (e) **Sí**: $\lbrace k, m\rbrace $ en el ítem 4, con supremo $n$. *Si falló (a) o (b): Clase 21, Parte II. Si falló (d): Clase 21, Parte I. Si falló (c) o (e): Clase 21, Parte IV.*

</details>

---

## Autodiagnóstico

| Objetivo | Ítems |
|:---|:---|
| Identificar los extremos por el Hasse o por una regla, con su testigo | 1, 2, 4(a), 5(a), 8(a) |
| Hallar cotas, supremo e ínfimo, y separar los dos «no existe» | 4(b)–(d), 5(b), 6, 8(b) |
| Distinguir y juzgar justificaciones | 3, 5, 7, 8(c), 9 |

Si falló dos o más ítems de un mismo objetivo, repase la parte indicada antes de seguir.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini). La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las claves se verificaron con scripts de Python.*
