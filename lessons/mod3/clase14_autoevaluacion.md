---
layout: default
title: Autoevaluación 14 - N-tuplas y producto cartesiano
parent: N-tuplas y producto cartesiano
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clase 14
{: .no_toc }
### N-tuplas, producto cartesiano y su cardinalidad
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 14 — N-tuplas y producto cartesiano]({{ '/lessons/mod3/clase14/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de la Clase 14. Varios están construidos alrededor de los **errores comunes** de esa clase: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento — tuplas y productos

*Objetivo: distinguir una tupla de un conjunto y construir productos pequeños (Clase 14, Partes I y III).*

**Ítem 1**
Diga si cada afirmación es verdadera (V) o falsa (F). Si es falsa, explique por qué.

- (a) $\lbrace 4, 9, 9\rbrace = \lbrace 4, 9\rbrace $
- (b) $(4, 9, 9) = (4, 9)$
- (c) Para cualesquiera $a$ y $b$, $(a, b) = (b, a)$.
- (d) $(3, 3)$ es un par ordenado válido.
- (e) Si $(x + 1, 4) = (4, y - 1)$, entonces $x = 3$ y $y = 5$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **V**: en un conjunto las repeticiones no cuentan. (b) **F**: $(4, 9, 9)$ es una terna y $(4, 9)$ es un par; tuplas de distinta longitud nunca son iguales. (c) **F**: el orden importa; por ejemplo, $(1, 2) \neq (2, 1)$. Solo son iguales cuando $a = b$. (d) **V**: en una tupla se permiten repeticiones. (e) **V**: dos pares son iguales si coinciden componente a componente, así que $x + 1 = 4$ y $4 = y - 1$, es decir, $x = 3$ y $y = 5$. (Si se leyera como igualdad de conjuntos, $\lbrace x + 1, 4\rbrace = \lbrace 4, y - 1\rbrace $ tendría muchas otras soluciones, como $x = 0$ y $y = 2$.) *Si falló (b), (c) o (e): Clase 14, Parte I.*

</details>

**Ítem 2**
Sean $A = \lbrace 1, 2\rbrace $ y $B = \lbrace 2, 3, 4\rbrace $.

- (a) Escriba por extensión $A \times B$ y $B \times A$.
- (b) Calcule $(A \times B) \cap (B \times A)$. ¿Por qué ese par está en los dos productos?
- (c) ¿Son iguales $A \times B$ y $B \times A$? Dé un testigo. ¿En qué casos sí son iguales dos productos $A \times B$ y $B \times A$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $A \times B = \lbrace (1, 2), (1, 3), (1, 4), (2, 2), (2, 3), (2, 4)\rbrace $ y $B \times A = \lbrace (2, 1), (2, 2), (3, 1), (3, 2), (4, 1), (4, 2)\rbrace $. (b) $(A \times B) \cap (B \times A) = \lbrace (2, 2)\rbrace $: el 2 está en $A$ y en $B$, y un par con las dos componentes iguales no cambia al invertir el orden. (c) No son iguales, aunque los dos tengan 6 pares: $(1, 2) \in A \times B$, pero $(1, 2) \notin B \times A$, porque $1 \notin B$. Dos productos $A \times B$ y $B \times A$ son iguales solo cuando $A = B$ o cuando alguno de los dos conjuntos es vacío. *Si creyó que eran iguales: Clase 14, Parte III.*

</details>

## Serie 1 — Leer y auditar

*Objetivo: decidir si una tupla pertenece a un producto, leerla de una figura y encontrar errores (Clase 14, Partes II, III y V).*

**Ítem 3**
Con $A = \lbrace 0, 1\rbrace $, $B = \lbrace 1, 2, 3\rbrace $ y $C = \varnothing$, un compañero entrega estas cuatro respuestas. Cada una tiene un error, en el resultado o en la justificación. Encuentre cada error y escriba la respuesta correcta.

- (i) «$A \times B = 6$».
- (ii) «$(1, 0) \in A \times B$, porque $0 \in A$ y $1 \in B$».
- (iii) «$A \times C = A$, porque $C$ no aporta nada».
- (iv) «$(2, 1) \notin A \times B$, porque $2 \notin A$ **y** $1 \notin B$».

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(i) Iguala un conjunto con un número: lo correcto es $\lvert A \times B \rvert = 2 \cdot 3 = 6$. (ii) Leyó el par al revés: en $(1, 0)$ la primera componente es $1$ y la segunda es $0$, y $0 \notin B$, así que $(1, 0) \notin A \times B$. El par que justifica con $0 \in A$ y $1 \in B$ es $(0, 1)$, que sí está. (iii) Como $C$ no tiene elementos, no hay segunda componente posible: $A \times \varnothing = \varnothing$, con 0 pares. (iv) La conclusión es correcta, pero la razón no: $1 \in B$ sí se cumple. Para quedar fuera basta que falle una componente: $(a, b) \notin A \times B \iff a \notin A \lor b \notin B$, y aquí falla $2 \notin A$. *Si no encontró alguno: Clase 14, Partes III y V.*

</details>

**Ítem 4**
En la figura, los seis círculos azules forman un conjunto $S$ de pares $(x, y)$, con $x$ en el eje horizontal y $y$ en el vertical. La cruz es el punto $p$ y el triángulo, el punto $q$.

<img src="{{ '/assets/images/lessons/mod3/clase14/item4-cuadricula.svg' | relative_url }}" alt="Cuadrícula con el eje horizontal X marcado 1, 2, 3 y 4, y el eje vertical Y marcado a, b y c de abajo hacia arriba. Seis círculos azules, el conjunto S, en (1, a), (1, c), (3, a), (3, c), (4, a) y (4, c). Una cruz roja, el punto p, en (2, b). Un triángulo verde, el punto q, en (3, b)." width="520" style="display: block; margin: 0 auto;">

- (a) Lea en los ejes los seis pares de $S$.
- (b) Escriba $S$ como un producto cartesiano $X_1 \times Y_1$: diga quiénes son $X_1$ y $Y_1$.
- (c) Si se agrega $q$ a $S$, ¿el nuevo conjunto de 7 puntos se puede escribir como un producto cartesiano? Justifique.
- (d) Use la regla de la no pertenencia para explicar por qué ni $p$ ni $q$ están en $S$, y diga en qué se diferencian los dos casos.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $S = \lbrace (1, a), (1, c), (3, a), (3, c), (4, a), (4, c)\rbrace $. (b) $S = \lbrace 1, 3, 4\rbrace \times \lbrace a, c\rbrace $, con $3 \cdot 2 = 6$ pares. (c) **No.** $q = (3, b)$. Un producto que contenga los 7 puntos debe tener $1$, $3$ y $4$ entre las primeras componentes y $a$, $b$ y $c$ entre las segundas, así que debería contener también $(1, b)$ y $(4, b)$, que no están: tendría al menos $3 \cdot 3 = 9$ pares. (d) $p = (2, b)$ falla en las dos componentes: $2 \notin \lbrace 1, 3, 4\rbrace $ y $b \notin \lbrace a, c\rbrace $. En $q = (3, b)$ la primera componente sí está, pero falla la segunda, $b \notin \lbrace a, c\rbrace $, y con una que falle basta. *Si falló (c) o (d): Clase 14, Partes III y IV.*

</details>

**Ítem 5**
La figura es una imagen binaria: blanco es 1 y negro es 0. Las filas y las columnas se numeran desde 0, con el origen arriba a la izquierda, y cada píxel se describe como **(fila, columna, tono)**.

<img src="{{ '/assets/images/lessons/mod3/clase14/item5-imagen-binaria.svg' | relative_url }}" alt="Imagen binaria de 3 filas y 4 columnas. Fila 0: blanco, negro, blanco, blanco. Fila 1: negro, blanco, negro, blanco. Fila 2: negro, blanco, negro, negro. Tres píxeles marcados con borde rojo: u en la fila 0, columna 2; v en la fila 1, columna 2; w en la fila 2, columna 3." width="360" style="display: block; margin: 0 auto;">

- (a) Escriba las ternas $u$, $v$ y $w$ de los tres píxeles marcados.
- (b) Un compañero escribió $v$ como $(2, 1, 0)$. ¿Qué hizo mal? ¿Es $(2, 1, 0)$ una terna de esta imagen?
- (c) Si el mismo compañero describe $w$ con su misma convención, ¿qué terna escribe? ¿Existe ese píxel?
- (d) ¿Cuántas imágenes binarias distintas de 3 filas y 4 columnas existen?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $u = (0, 2, 1)$, $v = (1, 2, 0)$ y $w = (2, 3, 0)$. (b) Escribió (columna, fila) en lugar de (fila, columna). $(2, 1, 0)$ no es una terna de esta imagen: el píxel de la fila 2, columna 1 es blanco, así que su terna es $(2, 1, 1)$. (c) Escribiría $(3, 2, 0)$, que pide una fila 3; la imagen solo tiene las filas 0, 1 y 2, así que ese píxel no existe. (d) Cada uno de los 12 píxeles es 0 o 1, así que una imagen, leyendo los píxeles fila por fila, es un elemento de $\lbrace 0, 1\rbrace ^{12}$: hay $2^{12} = 4\,096$ imágenes. *Si falló (b) o (c): Clase 14, Parte II. Si falló (d): Parte V.*

</details>

## Serie 2 — Contar sin listar

*Objetivo: calcular la cardinalidad de productos y potencias, también al revés (Clase 14, Partes IV y V).*

**Ítem 6**
Sean $A$ y $B$ conjuntos finitos.

- (a) Si $\lvert A \times B \rvert = 18$ y $\lvert A \rvert = 3$, ¿cuánto valen $\lvert B \rvert$ y $\lvert B^2 \rvert$?
- (b) Si $\lvert A \times B \rvert = 0$ y $\lvert A \rvert = 5$, ¿qué conjunto es $B$?
- (c) Si $\lvert A^3 \rvert = 27$, ¿cuánto valen $\lvert A \rvert$, $\lvert A^2 \rvert$ y $\lvert \mathcal{P}(A) \rvert$? ¿Por qué $\lvert A^2 \rvert$ y $\lvert \mathcal{P}(A) \rvert$ no son iguales?
- (d) Reconstruya $A$ y $B$ si $A \times B = \lbrace (1, x), (1, y), (2, x), (2, y), (3, x), (3, y)\rbrace $.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $3 \cdot \lvert B \rvert = 18$, así que $\lvert B \rvert = 6$ y $\lvert B^2 \rvert = 6^2 = 36$. (b) $5 \cdot \lvert B \rvert = 0$ obliga a $\lvert B \rvert = 0$: $B = \varnothing$. (c) $\lvert A \rvert^3 = 27$, así que $\lvert A \rvert = 3$; $\lvert A^2 \rvert = 3^2 = 9$ y $\lvert \mathcal{P}(A) \rvert = 2^3 = 8$. No son iguales porque cuentan cosas distintas: $A^2$ son pares de elementos de $A$ ($3$ opciones para cada posición), y $\mathcal{P}(A)$ son subconjuntos (2 opciones, entra o no entra, para cada elemento). (d) $A = \lbrace 1, 2, 3\rbrace $, las primeras componentes, y $B = \lbrace x, y\rbrace $, las segundas; comprobación: $3 \cdot 2 = 6$ pares. *Si falló (a), (b) o (c): Clase 14, Parte V. Si falló (d): Partes III y IV.*

</details>

**Ítem 7**
Sean $X = \lbrace 0, 1\rbrace $ e $Y = \lbrace a, b\rbrace $.

- (a) Liste $Y^3$ y $X \times Y \times X$. ¿Son el mismo conjunto?
- (b) Calcule $\lvert X^5 \rvert$ y, con $W = \lbrace a, b, c\rbrace $, $\lvert (X \cup W)^3 \rvert$.
- (c) Con $A = \lbrace 1, 2, 3\rbrace $, $B = \lbrace 3, 4\rbrace $ y $C = \lbrace p, q, r\rbrace $, calcule $\lvert (A \cup B) \times C \rvert$. Explique por qué responder $(3 + 2) \cdot 3 = 15$ es un error.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $Y^3 = \lbrace (a,a,a), (a,a,b), (a,b,a), (a,b,b), (b,a,a), (b,a,b), (b,b,a), (b,b,b)\rbrace $ y $X \times Y \times X = \lbrace (0,a,0), (0,a,1), (0,b,0), (0,b,1), (1,a,0), (1,a,1), (1,b,0), (1,b,1)\rbrace $. Los dos tienen 8 ternas, pero no son el mismo conjunto: no comparten ninguna, porque la primera componente de las ternas de $Y^3$ es una letra y la de las de $X \times Y \times X$, un número. (b) $\lvert X^5 \rvert = 2^5 = 32$ (no $5^2$). Como $X$ y $W$ son disyuntos, $\lvert X \cup W \rvert = 2 + 3 = 5$ y $\lvert (X \cup W)^3 \rvert = 5^3 = 125$. (c) $A \cup B = \lbrace 1, 2, 3, 4\rbrace $ tiene $3 + 2 - 1 = 4$ elementos (el 3 está en los dos), así que $\lvert (A \cup B) \times C \rvert = 4 \cdot 3 = 12$. Responder 15 cuenta dos veces los 3 pares que empiezan por 3. *Si falló (a) o (b): Clase 14, Partes IV y V. Si falló (c): Clase 13, Parte I (inclusión–exclusión).*

</details>

## Serie 3 — Modelar

*Objetivo: modelar un conteo en un contexto nuevo como un producto cartesiano (Clase 14, Partes II a V).*

**Ítem 8**
Un edificio universitario identifica cada sensor con una terna (piso, zona, tipo), donde los pisos son $P = \lbrace 1, 2, 3\rbrace $, las zonas son $Z = \lbrace N, S, E, C\rbrace $ (norte, sur, este y centro) y los tipos son $T = \lbrace \text{temp}, \text{hum}\rbrace $. La zona sur está en mantenimiento: $M = \lbrace S\rbrace $.

- (a) Escriba como un producto cartesiano el conjunto de todas las etiquetas posibles y calcule cuántas son, sin listarlas.
- (b) Un técnico escribe $(P \times Z \times T) - M$ para quitar los sensores de la zona sur. Explique por qué esa operación no quita ninguna etiqueta, escriba la expresión correcta y calcule cuántas etiquetas quedan.
- (c) Se quiere dar a cada etiqueta de (a) un código distinto de $\lbrace 0, 1\rbrace ^4$. ¿Alcanzan? Si no, ¿cuál es la menor longitud $n$ de $\lbrace 0, 1\rbrace ^n$ que alcanza, y cuántos códigos de esa longitud quedan sin usar?
- (d) Construya un conjunto de exactamente 4 etiquetas que **sí** se pueda escribir como un producto $P_1 \times Z_1 \times T_1$, y otro de 4 etiquetas que **no**. Justifique el segundo.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $P \times Z \times T$, con $3 \cdot 4 \cdot 2 = 24$ etiquetas. (b) Los elementos de $P \times Z \times T$ son ternas, como $(1, S, \text{temp})$, y $M$ contiene una letra sola. Como la letra $S$ no es una terna, no está en el producto y la resta no quita nada: quedan las 24. Lo correcto es cambiar el conjunto de zonas: $P \times (Z - M) \times T$, con $Z - M = \lbrace N, E, C\rbrace $ y $3 \cdot 3 \cdot 2 = 18$ etiquetas. También es correcto quitar las ternas de la zona sur, $(P \times Z \times T) - (P \times M \times T)$: da el mismo conjunto. (c) No alcanzan: $\lvert \lbrace 0, 1\rbrace ^4 \rvert = 2^4 = 16 < 24$. La menor longitud es $n = 5$, porque $2^5 = 32 \ge 24$, y quedan $32 - 24 = 8$ códigos sin usar. (d) Hay muchas respuestas. Una que **sí**: $\lbrace 1, 2\rbrace \times \lbrace N, S\rbrace \times \lbrace \text{temp}\rbrace $, con sus 4 ternas. Una que **no**: $\lbrace (1, N, \text{temp}), (1, S, \text{temp}), (2, N, \text{temp}), (3, E, \text{hum})\rbrace $. Si fuera un producto, tendría que incluir todas las combinaciones de sus primeras componentes $\lbrace 1, 2, 3\rbrace $, sus segundas $\lbrace N, S, E\rbrace $ y sus terceras $\lbrace \text{temp}, \text{hum}\rbrace $: $3 \cdot 3 \cdot 2 = 18$ ternas, no 4. Para justificarlo también basta señalar una combinación de esas componentes que falte, como $(1, E, \text{temp})$. *Si falló (b): Clase 14, Parte III (los elementos del producto son tuplas). Si falló (c): Parte V. Si falló (d): Parte IV (el tablero de ajedrez y el criterio que le sigue).*

</details>

---

## Cierre — Autodiagnóstico

Antes de continuar con el curso, complete esta tabla con honestidad: le sirve a usted, no al profesor.

| Objetivo | Ítems | Con confianza Alta | Con confianza Media | Con confianza Baja | Dónde repasar |
|:---|:---:|:---:|:---:|:---:|:---|
| Distinguir tuplas de conjuntos y representar datos | 1, 5, 8 | | | | Clase 14, Partes I y II |
| Construir productos y decidir la pertenencia | 2, 3, 4, 7 | | | | Clase 14, Partes III y IV |
| Contar productos sin listarlos | 5, 6, 7, 8 | | | | Clase 14, Parte V |

> Si en alguna fila 2 o más ítems quedaron en confianza **Baja**, vuelva a la parte indicada antes de seguir. Un acierto con confianza Baja también es una señal de alerta: llegó a la respuesta correcta sin estar seguro del procedimiento, y vale la pena repasar igual.
{: .tip }

Para repasar, use el **Resumen de bolsillo** de la [Clase 14]({{ '/lessons/mod3/clase14/' | relative_url }}). Para más práctica: [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}), Bloque D.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las respuestas se verificaron con scripts de Python.*
