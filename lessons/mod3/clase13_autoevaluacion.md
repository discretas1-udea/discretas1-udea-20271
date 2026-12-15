---
layout: default
title: Autoevaluación 12 y 13 - Operaciones entre conjuntos
parent: Cardinalidad y problemas con diagramas de Venn
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clases 12 y 13
{: .no_toc }
### Operaciones entre conjuntos, identidades y cardinalidad
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 12 — Operaciones entre conjuntos e identidades]({{ '/lessons/mod3/clase12/' | relative_url }}) y [Clase 13 — Cardinalidad y problemas con diagramas de Venn]({{ '/lessons/mod3/clase13/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de las Clases 12 y 13. Varios están construidos alrededor de los **errores comunes** de esas clases: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento — operar con conjuntos

*Objetivo: calcular las cinco operaciones y expresiones que las combinan (Clase 12).*

**Ítem 1**
Sean $U = \lbrace x \in \mathbb{Z} \mid 1 \le x \le 10\rbrace $, $A = \lbrace x \in U \mid x \text{ es múltiplo de } 3\rbrace $ y $B = \lbrace x \in U \mid x \le 5\rbrace $.

- (a) Calcule $A \cup B$, $A \cap B$, $A - B$, $B - A$, $A \oplus B$ y $A'$.
- (b) Si el universo cambia a $\lbrace 1, 2, \dots, 12\rbrace $ y $A$ y $B$ siguen siendo $\lbrace 3, 6, 9\rbrace $ y $\lbrace 1, 2, 3, 4, 5\rbrace $, ¿cuál de los seis resultados de (a) cambia, y por qué?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

$A = \lbrace 3, 6, 9\rbrace $ y $B = \lbrace 1, 2, 3, 4, 5\rbrace $. (a) $A \cup B = \lbrace 1, 2, 3, 4, 5, 6, 9\rbrace $; $A \cap B = \lbrace 3\rbrace $; $A - B = \lbrace 6, 9\rbrace $; $B - A = \lbrace 1, 2, 4, 5\rbrace $; $A \oplus B = \lbrace 1, 2, 4, 5, 6, 9\rbrace $; $A' = \lbrace 1, 2, 4, 5, 7, 8, 10\rbrace $. (b) Solo cambia $A'$, que pasa a ser $\lbrace 1, 2, 4, 5, 7, 8, 10, 11, 12\rbrace $: el complemento depende de $U$, y las otras cinco operaciones solo dependen de $A$ y de $B$. *Si confundió $A - B$ con $B - A$, o $A \oplus B$ con $A \cup B$: Clase 12, Partes II y III.*

</details>

**Ítem 2**
Sean $U = \lbrace p, q, r, s, t, u\rbrace $, $A = \lbrace p, q, r\rbrace $, $B = \lbrace q, s, t\rbrace $ y $C = \lbrace r, s, u\rbrace $.

- (a) Calcule $A \cdot C + B$.
- (b) Calcule $A \cdot (C + B)$ y compárelo con (a).
- (c) Calcule $A' \cdot C$.
- (d) Un compañero escribe $A' = U - \lbrace A\rbrace $. Explique en una frase qué está mal.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Primero la intersección: $A \cdot C = \lbrace r\rbrace $; luego la unión: $\lbrace r\rbrace + \lbrace q, s, t\rbrace = \lbrace q, r, s, t\rbrace $. (b) $C + B = \lbrace q, r, s, t, u\rbrace $ y $A \cdot (C + B) = \lbrace q, r\rbrace $: es distinto de (a), porque los paréntesis cambian el orden de las operaciones. (c) $A' = \lbrace s, t, u\rbrace $ y $A' \cdot C = \lbrace s, u\rbrace $ (es lo mismo que $C - A$). (d) $U - \lbrace A\rbrace $ quita de $U$ un *elemento* llamado $A$, no los elementos de $A$; lo correcto es $U - A$. *Si falló (a) o (b): Clase 12, Parte IV (orden de las operaciones). Si falló (d): Clase 12, Parte II.*

</details>

## Serie 1 — Álgebra de conjuntos

*Objetivo: demostrar y simplificar con las identidades, nombrando la ley de cada paso (Clase 12).*

**Ítem 3**
Para demostrar que $(A \cdot B)' + A = 1$, alguien escribe:

| # | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(A \cdot B)' + A$ | Lado izquierdo |
| 2 | $A' \cdot B' + A$ | De Morgan en (1) |
| 3 | $(A' + A) \cdot (B' + A)$ | Distributiva en (2) |
| 4 | $1 \cdot (B' + A)$ | Complemento en (3) |
| 5 | $B' + A$ | Identidad en (4) |

y concluye que la igualdad es falsa, porque $B' + A$ no siempre es $1$.

- (a) ¿En qué paso está el error y qué falló?
- (b) Escriba la demostración correcta, con la ley de cada paso.
- (c) Con $U = \lbrace a, b, c\rbrace $, $A = \lbrace a, b\rbrace $ y $B = \lbrace b, c\rbrace $, compruebe que las expresiones de los pasos 1 y 2 dan conjuntos distintos.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) En el **paso 2**. Al aplicar De Morgan a $(A \cdot B)'$, la intersección debe cambiar a unión: $(A \cdot B)' = A' + B'$, no $A' \cdot B'$. Los pasos 3 a 5 están bien hechos, pero parten de una expresión equivocada.

(b) (1) $(A \cdot B)' + A$, lado izquierdo. (2) $(A' + B') + A$, De Morgan. (3) $(A' + A) + B'$, conmutativa y asociativa. (4) $1 + B'$, complemento. (5) $B' + 1$, conmutativa. (6) $1$, dominación ∎.

(c) Paso 1: $A \cdot B = \lbrace b\rbrace $, luego $(A \cdot B)' = \lbrace a, c\rbrace $ y $(A \cdot B)' + A = \lbrace a, b, c\rbrace $. Paso 2: $A' = \lbrace c\rbrace $, $B' = \lbrace a\rbrace $, $A' \cdot B' = \varnothing$ y $A' \cdot B' + A = \lbrace a, b\rbrace $. Son distintos, así que el paso 2 no es una igualdad válida. *Si no encontró el error: Clase 12, Parte IV (error común de De Morgan).*

</details>

**Ítem 4**
Simplifique cada expresión hasta un solo conjunto o una expresión más corta, con la ley de cada paso:

- (a) $A \cdot B + A \cdot B'$
- (b) $(A' + B)' + B$

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $A \cdot B + A \cdot B' = A \cdot (B + B')$ (distributiva, factor común) $= A \cdot 1$ (complemento) $= A$ (identidad).

(b) (1) $(A' + B)' + B$, expresión inicial. (2) $A'' \cdot B' + B$, De Morgan. (3) $A \cdot B' + B$, doble complemento. (4) $B + A \cdot B'$, conmutativa. (5) $(B + A) \cdot (B + B')$, distributiva de $+$ sobre $\cdot$. (6) $(B + A) \cdot 1$, complemento. (7) $B + A$, identidad. (8) $A + B$, conmutativa. Resultado: $A + B$. *Si en (2) escribió $A'' + B'$, revise De Morgan; si se detuvo en (3), revise la distributiva de $+$ sobre $\cdot$: Clase 12, Partes IV y V.*

</details>

## Serie 2 — Leer diagramas de Venn

*Objetivo: pasar de un diagrama a una expresión, y de un diagrama de cantidades a cardinalidades (Clases 12 y 13).*

**Ítem 5**
En el diagrama, las ocho zonas están numeradas y las zonas **2, 4 y 5** están rayadas. La tabla dice en qué conjuntos está cada zona.

<img src="{{ '/assets/images/lessons/mod3/clase13/item5-tres-conjuntos.svg' | relative_url }}" alt="Diagrama de Venn de tres círculos A, B y C dentro del rectángulo U. Las ocho zonas están numeradas del 1 al 8 como en la tabla de abajo. Las zonas 2, 4 y 5 están rayadas." width="380" style="display: block; margin: 0 auto;">

| Zona | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| ¿En $A$? | Sí | Sí | No | Sí | Sí | No | No | No |
| ¿En $B$? | No | Sí | Sí | No | Sí | Sí | No | No |
| ¿En $C$? | No | No | No | Sí | Sí | Sí | Sí | No |

- (a) ¿Qué expresión describe exactamente la parte rayada? (i) $(A \cap B) \cup C$; (ii) $A \cap (B \cup C)$; (iii) $(A \cup B) \cap C$; (iv) $A - (B \cap C)$.
- (b) Escriba la respuesta de (a) en la notación del curso y aplíquele la distributiva.
- (c) ¿Qué zona es $C - (A \cup B)$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **(ii)** $A \cap (B \cup C)$: las zonas de $A$ que además están en $B$ o en $C$ son la 2, la 4 y la 5. Las otras no: (i) da las zonas 2, 4, 5, 6 y 7; (iii) da la 4, la 5 y la 6; (iv) da la 1, la 2 y la 4. (b) $A \cdot (B + C) = A \cdot B + A \cdot C$: la parte rayada es también *"lo común de $A$ y $B$, junto con lo común de $A$ y $C$"*. (c) La zona **7**: está en $C$ y no está en $A$ ni en $B$. *Si eligió (i), revise qué agrupan los paréntesis: en $A \cap (B \cup C)$, todo lo rayado tiene que estar dentro de $A$. Clase 12, Parte IV.*

</details>

**Ítem 6**
En el diagrama, **cada número es la cantidad de elementos** de esa zona.

<img src="{{ '/assets/images/lessons/mod3/clase13/item6-cardinalidad.svg' | relative_url }}" alt="Diagrama de Venn de cantidades: rectángulo U con dos círculos P y Q que se cortan. Solo en P hay 11 elementos; en P y en Q, 6; solo en Q, 9; fuera de los dos círculos, 4." width="440" style="display: block; margin: 0 auto;">

- (a) Calcule $\lvert P \rvert$, $\lvert Q \rvert$, $\lvert P \cap Q \rvert$ y $\lvert U \rvert$.
- (b) Calcule $\lvert P \cup Q \rvert$ con la inclusión–exclusión y compruébelo sumando zonas.
- (c) Calcule $\lvert P \cap Q' \rvert$ y $\lvert (P \cup Q)' \rvert$.
- (d) Un compañero afirma que $\lvert P \rvert = 11$ y que $\lvert P \cup Q \rvert = 11 + 9 = 20$. Explique sus dos errores.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\lvert P \rvert = 11 + 6 = 17$; $\lvert Q \rvert = 9 + 6 = 15$; $\lvert P \cap Q \rvert = 6$; $\lvert U \rvert = 11 + 6 + 9 + 4 = 30$. (b) $\lvert P \cup Q \rvert = 17 + 15 - 6 = 26$; por zonas, $11 + 6 + 9 = 26$. (c) $\lvert P \cap Q' \rvert = \lvert P - Q \rvert = 17 - 6 = 11$, la zona *"solo en $P$"*; $\lvert (P \cup Q)' \rvert = 30 - 26 = 4$, la zona exterior. (d) Primero, tomó la zona *"solo en $P$"* (11) como si fuera todo el círculo $P$ (17). Segundo, al sumar $11 + 9$ dejó por fuera los 6 de la zona común: 20 es $\lvert P \oplus Q \rvert$, no $\lvert P \cup Q \rvert$. *Si falló: Clase 13, Parte II.*

</details>

## Serie 3 — Contar y modelar

*Objetivo: calcular cardinalidades con las identidades y resolver problemas con varios conjuntos (Clase 13). El ítem 7(b) usa también el conjunto potencia de la Clase 11, Parte VIII.*

**Ítem 7**

- (a) En un universo de 50 elementos, $\lvert A \rvert = 24$, $\lvert B \rvert = 18$ y $\lvert A \cap B \rvert = 7$. Sin conocer los elementos, calcule $\lvert A \cup B \rvert$, $\lvert A - B \rvert$, $\lvert B - A \rvert$, $\lvert A \oplus B \rvert$ y $\lvert (A \cup B)' \rvert$.
- (b) Con $X = \lbrace 2, 4, 6\rbrace $ e $Y = \lbrace 4, 6, 8, 10\rbrace $, calcule $\lvert \mathcal{P}(X \cup Y) \rvert$ y $\lvert \mathcal{P}(X \cap Y) \rvert$. ¿Por qué $\lvert \mathcal{P}(X \cup Y) \rvert \neq \lvert \mathcal{P}(X) \rvert + \lvert \mathcal{P}(Y) \rvert$?
- (c) Una encuesta a 40 estudiantes dice que 26 usan Linux ($L$), 22 usan macOS ($M$) y 5 usan los dos. Calcule $\lvert L \cup M \rvert$ con esos datos y demuestre que son imposibles. Un compañero dice: *"basta ver que $26 + 22 = 48 > 40$"*. ¿Ese argumento sirve? Por último, diga cuál es el menor número de estudiantes que deberían usar los dos para que los datos sean posibles.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\lvert A \cup B \rvert = 24 + 18 - 7 = 35$; $\lvert A - B \rvert = 24 - 7 = 17$; $\lvert B - A \rvert = 18 - 7 = 11$; $\lvert A \oplus B \rvert = 17 + 11 = 28$; $\lvert (A \cup B)' \rvert = 50 - 35 = 15$.

(b) $X \cup Y = \lbrace 2, 4, 6, 8, 10\rbrace $ tiene 5 elementos, así que $\lvert \mathcal{P}(X \cup Y) \rvert = 2^5 = 32$. $X \cap Y = \lbrace 4, 6\rbrace $, así que $\lvert \mathcal{P}(X \cap Y) \rvert = 2^2 = 4$. En cambio, $\lvert \mathcal{P}(X) \rvert + \lvert \mathcal{P}(Y) \rvert = 8 + 16 = 24$. La suma falla por dos razones: cuenta dos veces los 4 subconjuntos de $X \cap Y$ (por ejemplo, $\varnothing$ y $\lbrace 4\rbrace $), y no cuenta los 12 subconjuntos que mezclan elementos que solo están en $X$ con elementos que solo están en $Y$ (por ejemplo, $\lbrace 2, 8\rbrace $). Así, $24 - 4 + 12 = 32$.

(c) Por inclusión–exclusión, $\lvert L \cup M \rvert = 26 + 22 - 5 = 43$, pero $L \cup M$ está dentro de un universo de 40 estudiantes, así que no puede tener más de 40: los datos son imposibles. El argumento del compañero **no sirve**: olvida restar a los que usan los dos. Con 10 en los dos, $26 + 22 = 48 > 40$ sigue siendo cierto, pero $\lvert L \cup M \rvert = 38$ y los datos serían posibles. Para que $26 + 22 - \lvert L \cap M \rvert \le 40$, hace falta $\lvert L \cap M \rvert \ge 8$: **al menos 8**. *Si falló (a) o (c): Clase 13, Parte I. Si falló (b): Clase 11, Parte VIII (conjunto potencia).*

</details>

**Ítem 8**
Un laboratorio de fabricación tiene 80 estudiantes inscritos. Cada uno puede estar certificado en tres máquinas: $I$ (impresora 3D), $L$ (cortadora láser) y $C$ (fresadora). Las ocho zonas del diagrama tienen estas cantidades:

| Zona | Estudiantes |
|:---|:---:|
| Solo $I$ | 18 |
| Solo $L$ | 12 |
| Solo $C$ | 7 |
| $I$ y $L$, sin $C$ | 9 |
| $I$ y $C$, sin $L$ | 5 |
| $L$ y $C$, sin $I$ | 3 |
| Las tres máquinas | 6 |
| Ninguna máquina | 20 |

Para cada pregunta, escriba primero la expresión con operaciones entre conjuntos y luego calcule:

- (a) ¿Cuántos están certificados en la impresora 3D? ¿Cuántos **solo** en la impresora 3D?
- (b) ¿Cuántos pueden usar la impresora 3D o la cortadora láser, pero **no** la fresadora?
- (c) Un taller de inducción convoca a los que **no** tienen certificación en la impresora 3D. ¿Cuántos son? Calcúlelo por dos caminos.
- (d) ¿Cuántos están certificados en **exactamente dos** máquinas?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Comprobación: $18 + 12 + 7 + 9 + 5 + 3 + 6 + 20 = 80$.

(a) $\lvert I \rvert = 18 + 9 + 5 + 6 = 38$. Solo en la impresora: $\lvert I - (L \cup C) \rvert = 18$. Los otros $38 - 18 = 20$ usan la impresora y al menos otra máquina (que también sean 20 los que no usan ninguna es coincidencia).

(b) $\lvert (I \cup L) - C \rvert = 18 + 9 + 12 = 39$: solo $I$, $I$ y $L$ sin $C$, y solo $L$.

(c) $\lvert I' \rvert = 80 - 38 = 42$. Sumando las zonas fuera de $I$: $12 + 7 + 3 + 20 = 42$.

(d) Son las tres zonas de *"dos sin la tercera"*: $(I \cap L \cap C') \cup (I \cap C \cap L') \cup (L \cap C \cap I')$. Como son disyuntas, se suman: $9 + 5 + 3 = 17$. Los 6 de las tres máquinas no entran: tienen tres, no dos. *Si falló (a) o (c), revise la diferencia entre una zona y un círculo completo: Clase 13, Partes II y III.*

</details>

---

## Cierre — Autodiagnóstico

Antes de continuar con el curso, complete esta tabla con honestidad: le sirve a usted, no al profesor.

| Objetivo | Ítems | Con confianza Alta | Con confianza Media | Con confianza Baja | Dónde repasar |
|:---|:---:|:---:|:---:|:---:|:---|
| Operar con conjuntos y leer diagramas | 1, 2, 5 | | | | Clase 12, Partes I a IV; para el ítem 5, también la Clase 13, Parte III |
| Demostrar y simplificar con identidades | 3, 4 | | | | Clase 12, Partes IV y V |
| Contar con las identidades de cardinalidad | 6, 7, 8 | | | | Clase 13 |

> Si en alguna fila 2 o más ítems quedaron en confianza **Baja**, vuelva a la parte indicada antes de seguir. Un acierto con confianza Baja también es una señal de alerta: llegó a la respuesta correcta sin estar seguro del procedimiento, y vale la pena repasar igual.
{: .tip }

Para repasar, use los **Resúmenes de bolsillo** de la [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) y de la [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}). Para más práctica: [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}), Bloques E a G.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las respuestas se verificaron con scripts de Python.*
