---
layout: default
title: Autoevaluación 15 y 16 - Relaciones y funciones
parent: Dominio, rango, inversa y funciones
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clases 15 y 16
{: .no_toc }
### Relaciones, sus escrituras y su conteo; dominio, rango, inversa y funciones
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 15 — Relaciones: definición, representaciones y conteo]({{ '/lessons/mod3/clase15/' | relative_url }}) y [Clase 16 — Dominio, rango, inversa y funciones]({{ '/lessons/mod3/clase16/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de las Clases 15 y 16. Varios están construidos alrededor de los **errores comunes** de esas clases: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento — qué es una relación y cómo se lee

*Objetivo: reconocer una relación y pasarla entre sus escrituras (Clase 15, Partes I, II y IV; los incisos 2(c) a 2(e) anticipan la Clase 16).*

**Ítem 1**
Sean $A = \lbrace 1, 2, 3, 4\rbrace $ y $B = \lbrace x, y\rbrace $. Diga si cada afirmación es verdadera (V) o falsa (F). Si es falsa, explique por qué.

- (a) $\varnothing$ es una relación de $A$ en $B$.
- (b) $A \times B$ es una relación de $A$ en $B$.
- (c) $\lbrace (y, 3)\rbrace $ es una relación de $A$ en $B$.
- (d) $\lbrace (1, x), (3, x)\rbrace $ no es una relación, porque no hay ninguna regla que diga por qué se eligieron esos pares.
- (e) $\lbrace (2, y)\rbrace = \lbrace (y, 2)\rbrace $.
- (f) Si $R$ es una relación de $A$ en $B$ y $(3, x) \in R$, se puede escribir $3 \mathrel{R} x$.
- (g) $\lvert A \rvert = \lbrace 1, 2, 3, 4\rbrace $.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **V**: $\varnothing \subseteq A \times B$. (b) **V**: todo conjunto es subconjunto de sí mismo. (c) **F**: $(y, 3) \notin A \times B$, porque su primera componente no está en $A$; es una relación de $B$ en $A$. (d) **F**: cualquier subconjunto de $A \times B$ es una relación, tenga o no una regla. (e) **F**: $(2, y) \neq (y, 2)$, porque en un par el orden importa. (f) **V**: $3 \mathrel{R} x$ es otra forma de escribir $(3, x) \in R$. (g) **F**: $A$ es el conjunto $\lbrace 1, 2, 3, 4\rbrace $ y su cardinalidad es el número $\lvert A \rvert = 4$; un número no es igual a un conjunto. *Si falló (a), (c), (d) o (f): Clase 15, Parte I. Si falló (e): Clase 14, Parte I. Si falló (g): Clase 15, Parte IV.*

</details>

**Ítem 2**
Observe el diagrama de flechas de una relación $R$ de $A = \lbrace k, l, m, n\rbrace $ en $B = \lbrace 1, 2\rbrace $.

<img src="{{ '/assets/images/lessons/mod3/clase16/item2-flechas.svg' | relative_url }}" alt="Conjunto A con k, l, m y n a la izquierda; conjunto B con 1 y 2 a la derecha. Flechas: k a 1, k a 2, m a 2 y n a 1. De l no sale ninguna flecha." width="260" style="display: block; margin: 0 auto;">

- (a) Escriba $R$ como conjunto de pares.
- (b) Escriba $M_R$, con las filas $k, l, m, n$ y las columnas $1, 2$.
- (c) Un compañero entrega una matriz de 2 filas y 4 columnas para esta relación. ¿Qué hizo? ¿Qué relación describe su matriz?
- (d) Halle $\operatorname{dom}(R)$ y $\operatorname{ran}(R)$.
- (e) ¿Es $R$ una función de $A$ en $B$? Justifique con un testigo: un elemento concreto de $A$ en el que falle la condición.
- (f) ¿Cuántas relaciones distintas hay de $A$ en $B$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $R = \lbrace (k, 1), (k, 2), (m, 2), (n, 1)\rbrace $. (b) Las filas de $M_R$ son `1 1`, `0 0`, `0 1` y `1 0`. (c) Puso los elementos de $B$ como filas: es la matriz traspuesta, que describe la inversa $R^{-1}$, de $B$ en $A$. (d) $\operatorname{dom}(R) = \lbrace k, m, n\rbrace $ (de $l$ no sale ninguna flecha) y $\operatorname{ran}(R) = \lbrace 1, 2\rbrace $. (e) No: falla la unicidad, porque $k$ tiene dos imágenes, y falla la existencia, porque $l$ no tiene ninguna. (f) $A \times B$ tiene $4 \cdot 2 = 8$ pares, así que hay $2^8 = 256$ relaciones. *Si falló (a), (b) o (c): Clase 15, Parte II, y la inversa en la Clase 16, Parte II. Si falló (d): Clase 16, Parte I. Si falló (e): Clase 16, Parte III. Si falló (f): Clase 15, Parte IV.*

</details>

---

## Relaciones dadas por una propiedad y conteo

*Objetivo: construir una relación a partir de una propiedad y contar relaciones (Clase 15, Partes III y IV; los incisos 3(c) y 3(e) anticipan la Clase 16).*

**Ítem 3**
Sea $A = \lbrace 1, 2, 3, 4, 5, 6\rbrace $ y sea $R$ la relación sobre $A$ dada por $(x, y) \in R$ si y solo si $y = 2x$.

- (a) Liste $R$.
- (b) ¿Está $(4, 2)$ en $R$? ¿Es cierto que $2 \mathrel{R} 4$?
- (c) Describa $R^{-1}$ con palabras.
- (d) Sea $D$ la relación sobre el mismo $A$ dada por: $(a, b) \in D$ si y solo si $a$ divide a $b$. Decida si $(2, 6)$ y $(6, 2)$ están en $D$, mostrando qué residuo calcula en cada caso.
- (e) ¿Es $R$ una función de $A$ en $A$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $R = \lbrace (1, 2), (2, 4), (3, 6)\rbrace $: para $x = 4, 5, 6$ el doble no está en $A$. (b) $(4, 2) \notin R$, porque $2 \neq 2 \cdot 4$. Sí es cierto que $2 \mathrel{R} 4$, porque $4 = 2 \cdot 2$. (c) $R^{-1} = \lbrace (2, 1), (4, 2), (6, 3)\rbrace $: un par está en $R^{-1}$ si y solo si su primera componente es el doble de la segunda. (d) $(2, 6) \in D$: se divide $6$ entre $2$ (`6 % 2`) y el residuo es $0$. $(6, 2) \notin D$: se divide $2$ entre $6$ (`2 % 6`) y el residuo es $2$. El divisor es la primera componente. (e) No: falla la existencia, porque 4, 5 y 6 no tienen imagen. *Si falló (a), (b) o (d): Clase 15, Parte III. Si falló (c): Clase 16, Parte II. Si falló (e): Clase 16, Parte III.*

</details>

**Ítem 4**

- (a) Si $\lvert A \rvert = 2$ y $\lvert B \rvert = 5$, ¿cuántos pares tiene $A \times B$ y cuántas relaciones hay de $A$ en $B$?
- (b) ¿Cuántas relaciones hay sobre un conjunto de 5 elementos? (Puede dejar el resultado como potencia de 2.)
- (c) Hay exactamente $2^{21}$ relaciones de $A$ en $B$ y $\lvert A \rvert = 3$. ¿Cuánto vale $\lvert B \rvert$?
- (d) Un compañero escribe: «con $\lvert A \rvert = 2$ y $\lvert B \rvert = 5$ hay $\lvert A \times B \rvert = 10$ relaciones». Otro escribe «$2^{2 + 5} = 128$ relaciones». Corrija a los dos.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $2 \cdot 5 = 10$ pares y $2^{10} = 1\,024$ relaciones. (b) $5^2 = 25$ pares y $2^{25} = 33\,554\,432$ relaciones. (c) $3 \cdot \lvert B \rvert = 21$, así que $\lvert B \rvert = 7$. (d) El primero contó pares, no relaciones: cada relación es un subconjunto de $A \times B$, y hay $2^{10}$. El segundo sumó en el exponente: el exponente es el número de pares, $2 \cdot 5 = 10$, no $2 + 5$. *Si falló: Clase 15, Parte IV.*

</details>

---

## Dominio, rango e inversa

*Objetivo: calcular el dominio, el rango y la inversa de una relación (Clase 16, Partes I y II).*

**Ítem 5**
Sean $A = \lbrace 1, 2, 3, 4, 5\rbrace $, $B = \lbrace p, q, r, s\rbrace $ y $R = \lbrace (1, q), (3, p), (3, s), (5, q)\rbrace $.

- (a) Halle $\operatorname{dom}(R)$ y $\operatorname{ran}(R)$.
- (b) Escriba $R^{-1}$ y halle su dominio sin volver a mirar sus pares.
- (c) Halle $A - \operatorname{dom}(R)$ y $B - \operatorname{ran}(R)$. ¿Qué significan en el diagrama de flechas?
- (d) Con el mismo $A$, ¿cuántos pares tienen $I_A$ y $A \times A - I_A$? ¿Es $I_A^{-1} = I_A$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\operatorname{dom}(R) = \lbrace 1, 3, 5\rbrace $ y $\operatorname{ran}(R) = \lbrace p, q, s\rbrace $. (b) $R^{-1} = \lbrace (q, 1), (p, 3), (s, 3), (q, 5)\rbrace $; su dominio es el rango de $R$, $\lbrace p, q, s\rbrace $. (c) $A - \operatorname{dom}(R) = \lbrace 2, 4\rbrace $: de ellos no sale ninguna flecha. $B - \operatorname{ran}(R) = \lbrace r\rbrace $: a él no llega ninguna. Si respondió $\operatorname{dom}(R) = A$, revise el error común de la Clase 16, Parte I. (d) $I_A = \lbrace (1, 1), (2, 2), (3, 3), (4, 4), (5, 5)\rbrace $ tiene 5 pares, y $A \times A - I_A$, $25 - 5 = 20$. Sí, $I_A^{-1} = I_A$: al invertir $(x, x)$ queda el mismo par. *Si falló (a) o (c): Clase 16, Parte I. Si falló (b) o (d): Clase 16, Parte II.*

</details>

---

## Funciones

*Objetivo: decidir si una relación es una función y distinguir el codominio del rango (Clase 16, Partes III y IV).*

**Ítem 6**
Sean $A = \lbrace 1, 2, 3\rbrace $ y $B = \lbrace u, v, w\rbrace $. Para cada relación, diga si es una función de $A$ en $B$. Si lo es, dé su rango; si no, diga si falla la existencia, la unicidad o las dos, con un testigo.

- (a) $S_1 = \lbrace (1, u), (2, u), (3, u)\rbrace $
- (b) $S_2 = \lbrace (1, u), (2, v)\rbrace $
- (c) $S_3 = \lbrace (1, u), (1, v), (2, w), (3, u)\rbrace $
- (d) $S_4 = \lbrace (1, v), (1, w), (2, u)\rbrace $
- (e) La relación guardada en el diccionario de Python `{1: "w", 2: "u", 3: "v"}`. Cada entrada `clave: valor` guarda el par $(\text{clave}, \text{valor})$; por ejemplo, `1: "w"` guarda el par $(1, w)$.
- (f) $S_1^{-1}$, como relación de $B$ en $A$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Sí**, con rango $\lbrace u\rbrace $, más pequeño que el codominio $B$. (b) **No**: falla la existencia, el 3 no tiene imagen. (c) **No**: falla la unicidad, el 1 tiene dos imágenes, $u$ y $v$. (d) **No**: fallan las dos, el 1 tiene dos imágenes y el 3 ninguna. (e) **Sí**: es $\lbrace (1, w), (2, u), (3, v)\rbrace $, con rango $\lbrace u, v, w\rbrace = B$. (f) **No**: $S_1^{-1} = \lbrace (u, 1), (u, 2), (u, 3)\rbrace $; $u$ tiene tres imágenes, y $v$ y $w$ no tienen ninguna. *Si falló (a) a (e): Clase 16, Parte III; el diccionario, en el Expediente de la Clase 16. Si falló (f) o el rango de (a): Clase 16, Parte IV.*

</details>

**Ítem 7**
Sean $A = \lbrace s, t, w\rbrace $ y $B = \lbrace 0, 1\rbrace $. Un compañero, o un chat de IA, hace estas cinco afirmaciones. Cada una tiene un error: encuéntrelo.

- (i) «$g = \lbrace (s, 0), (t, 1)\rbrace $ es una función de $A$ en $B$, porque ningún elemento tiene dos imágenes.»
- (ii) «$h = \lbrace (s, 0), (t, 0), (w, 1)\rbrace $ no es una función, porque $s$ y $t$ tienen la misma imagen.»
- (iii) «La función que manda todo elemento de $A$ al 0 tiene rango $B$.»
- (iv) «Como $h$ es una función, su inversa $h^{-1}$ también lo es.»
- (v) «Si una relación de $A$ en $B$ tiene tantos pares como elementos tiene $A$, es una función.»

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(i) Solo revisó la unicidad: falta la existencia, y $w$ no tiene imagen. $g$ no es una función de $A$ en $B$. (ii) Que dos elementos tengan la misma imagen está permitido: $h$ sí es una función. (iii) El rango es $\lbrace 0\rbrace $; $B$ es el codominio. (iv) $h^{-1} = \lbrace (0, s), (0, t), (1, w)\rbrace $ no es una función: el 0 tiene dos imágenes. (v) Contar pares no basta: $\lbrace (s, 0), (s, 1), (t, 0)\rbrace $ tiene 3 pares y no es una función (el $s$ tiene dos imágenes y $w$ ninguna). *Si falló (i), (ii) o (v): Clase 16, Parte III. Si falló (iii) o (iv): Clase 16, Parte IV.*

</details>

---

## Modelado

*Objetivo: modelar una situación nueva con una relación y analizarla (Clases 15 y 16).*

**Ítem 8**
Una facultad asigna salones a cinco cursos. Discretas, Física y Lógica van al salón 205; Cálculo e Inglés, al 101. El salón 102 también está disponible, pero nadie lo usa. Sea $C$ el conjunto de los cinco cursos, $S = \lbrace 101, 102, 205\rbrace $ y $R$ la relación «el curso $x$ se dicta en el salón $y$».

- (a) Escriba $R$ como conjunto de pares y su matriz, con los cursos en el orden Discretas, Cálculo, Física, Inglés, Lógica y los salones en el orden 101, 102, 205.
- (b) ¿Es $R$ una función de $C$ en $S$? ¿Cuál es su rango? ¿Qué salones quedan libres?
- (c) ¿Es $R^{-1}$ una función de $S$ en $C$? Justifique.
- (d) ¿Qué condición dejaría de cumplirse si un curso se partiera en dos salones? ¿Y si llegara un sexto curso sin salón asignado?
- (e) Un estudiante programa la prueba «es función» como `len({x for x, y in R}) == len(R)`. El conjunto `{x for x, y in R}` reúne las primeras componentes de los pares de $R$, es decir, $\operatorname{dom}(R)$, y `len` cuenta elementos: la expresión pregunta si $\lvert \operatorname{dom}(R) \rvert = \lvert R \rvert$. Con $A = \lbrace 1, 2, 3\rbrace $ y $B = \lbrace 0, 1\rbrace $, dé una relación para la que esa expresión da `True` sin que la relación sea una función de $A$ en $B$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $R = \lbrace (\text{Discretas}, 205), (\text{Cálculo}, 101), (\text{Física}, 205), (\text{Inglés}, 101), (\text{Lógica}, 205)\rbrace $. Las filas de la matriz son `0 0 1`, `1 0 0`, `0 0 1`, `1 0 0` y `0 0 1`: cada fila tiene exactamente un 1. (b) Sí: cada curso tiene exactamente un salón. Su rango es $\lbrace 101, 205\rbrace $, más pequeño que el codominio $S$, y el salón libre es $S - \operatorname{ran}(R) = \lbrace 102\rbrace $. (c) No: falla la unicidad, porque el 205 tiene tres cursos, y falla la existencia, porque el 102 no tiene ninguno. (d) Un curso en dos salones rompe la unicidad; un curso sin salón rompe la existencia. (e) Por ejemplo, $\lbrace (1, 0), (2, 1)\rbrace $: hay 2 primeras componentes distintas y 2 pares, así que da `True`, pero el 3 no tiene imagen. La expresión solo revisa la unicidad; falta comprobar que las primeras componentes sean **todo** $A$ (la existencia). *Si falló (a): Clase 15, Partes I y II. Si falló (b), (d) o (e): Clase 16, Parte III. Si falló (c) o el rango de (b): Clase 16, Parte IV.*

</details>

---

## Autodiagnóstico

| Objetivo | Ítems |
|:---|:---|
| Reconocer y construir una relación; relación sobre un conjunto | 1, 3, 8 |
| Pasar entre pares, flechas y matriz | 2, 8(a) |
| Contar relaciones | 1(g), 2(f), 4 |
| Dominio, rango, inversa e identidad | 2(c), 2(d), 3(c), 5, 8(b) |
| Decidir si una relación es una función; codominio y rango | 2(e), 3(e), 6, 7, 8 |

Si falló dos o más ítems de un mismo objetivo, repase la parte indicada antes de seguir con la próxima clase.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini). La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las claves se verificaron con scripts de Python.*
