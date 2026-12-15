---
layout: default
title: Autoevaluación 10 y 11 - Conjuntos
parent: Relaciones entre conjuntos y conjunto potencia
nav_order: 1
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clases 10 y 11
{: .no_toc }
### Conjuntos: representación, relaciones, cardinalidad y conjunto potencia
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 10 — Conjuntos: noción y representación]({{ '/lessons/mod3/clase10/' | relative_url }}) y [Clase 11 — Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de las Clases 10 y 11, salvo el ítem 8, que vuelve a propósito sobre $\mathcal{P}(\varnothing)$ y sobre $\mathcal{P}(A)$ frente a $\lvert \mathcal{P}(A) \rvert$, por ser los errores más frecuentes del tema. Varios ítems están construidos alrededor de los **errores frecuentes** de esas clases: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento — representar conjuntos

*Objetivo: representar un conjunto por extensión y por comprensión, con el dominio y la condición completos (Clase 10).*

**Ítem 1**
Considere $M = \lbrace x \in \mathbb{Z} \mid x \text{ es múltiplo de } 3 \land -4 < x < 10\rbrace $.
(a) Escriba $M$ por extensión.
(b) Si el dominio cambia de $\mathbb{Z}$ a $\mathbb{N}$ con la misma condición, ¿cuál es el nuevo conjunto $M'$?
(c) ¿Son verdaderas o falsas $0 \in M$ y $0 \in \mathbb{Z}^+$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $M = \lbrace -3, 0, 3, 6, 9\rbrace $. (b) $M' = \lbrace 0, 3, 6, 9\rbrace $: el $-3$ sale porque $-3 \notin \mathbb{N}$, y el 0 se queda porque $0 \in \mathbb{N}$. (c) $0 \in M$ es **verdadera** ($0 = 3 \cdot 0$ y $-4 < 0 < 10$); $0 \in \mathbb{Z}^+$ es **falsa**: el 0 no es positivo. *Si falló (b) o (c): Clase 10, Parte IV.*

</details>

**Ítem 2**
(a) Para *"los enteros positivos pares menores o iguales que 8"* alguien propone $K = \lbrace x \in \mathbb{Z} \mid x \text{ es par} \land x \le 8\rbrace $. ¿Describe $K$ el conjunto pedido? Si no, dé dos elementos que estén en $K$ y no deberían, y corrija la comprensión.
(b) ¿Cuál de estas escrituras por extensión es aceptable, y por qué la otra no: $\lbrace 10, 20, 30, \dots, 100\rbrace $ o $\lbrace 4, 7, 8, \dots, 15\rbrace $?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **No.** El conjunto pedido es $\lbrace 2, 4, 6, 8\rbrace $, pero $K$ también contiene el 0 y todos los pares negativos: por ejemplo, $0 \in K$ y $-2 \in K$. Corrección: $\lbrace x \in \mathbb{Z} \mid x \text{ es par} \land x > 0 \land x \le 8\rbrace $, o bien $\lbrace x \in \mathbb{Z}^+ \mid x \text{ es par} \land x \le 8\rbrace $. (b) La primera es aceptable: el patrón (de 10 en 10) es inequívoco. La segunda no: los saltos de 4 a 7 y de 7 a 8 no siguen ninguna regla, y no se puede saber qué hay entre 8 y 15. *Si falló: Clase 10, Parte III.*

</details>

## Serie 1 — Comparar conjuntos

*Objetivo: decidir $=$, $\subseteq$, $\subset$ o disyuntos, y justificarlo con la definición o con un testigo; distinguir $\in$ de $\subseteq$ (Clase 11).*

**Ítem 3**
Sean $A = \lbrace 2, 4, 6\rbrace $, $B = \lbrace 4, 6, 8\rbrace $, $C = \lbrace 6, 2, 4, 2\rbrace $ y $D = \lbrace 2, 4, 6, 8\rbrace $. Diga si cada afirmación es verdadera o falsa; en cada caso falso, dé un testigo o la razón exacta.
(a) $A = C$ · (b) $A \subseteq B$ · (c) $A \subset C$ · (d) $B \subset D$ · (e) $D \supseteq A$

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **V**: mismos elementos; ni el orden ni la repetición cambian el conjunto. (b) **F**: testigo $2$, que está en $A$ y no en $B$. Que $A$ y $B$ compartan el 4 y el 6 no basta. (c) **F**: como $A = C$, no hay ningún elemento de $C$ fuera de $A$. (d) **V**: todo elemento de $B$ está en $D$, y el $2 \in D$ no está en $B$. (e) **V**: equivale a $A \subseteq D$, y el 2, el 4 y el 6 están en $D$. *Si falló (b): Clase 11, Parte II. Si falló (c): Parte III.*

</details>

**Ítem 4**
¿Cuál de estas fórmulas define correctamente $A \subset B$? Descarte las otras tres con un ejemplo concreto en el que fallen.
1. $\forall x\,(x \in A \rightarrow x \in B) \land \exists x\,(x \in A \land x \notin B)$
2. $\forall x\,(x \in A \rightarrow x \in B) \land \exists x\,(x \in B \land x \notin A)$
3. $\exists x\,(x \in A \land x \in B) \land \exists x\,(x \in B \land x \notin A)$
4. $\forall x\,(x \in A \leftrightarrow x \in B)$

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

**La opción 2.** La **1** es siempre falsa (sus dos partes se contradicen): con $A = \lbrace 10\rbrace $ y $B = \lbrace 10, 20\rbrace $ se cumple $A \subset B$, pero no hay ningún elemento de $A$ fuera de $B$. La **3** se cumple con $A = \lbrace 10, 30\rbrace $ y $B = \lbrace 10, 20\rbrace $, aunque $A \nsubseteq B$ (testigo 30). La **4** define la igualdad $A = B$, y da falso con $A = \lbrace 10\rbrace $, $B = \lbrace 10, 20\rbrace $. *Si eligió la 1: Clase 11, Parte III, «Error común».*

</details>

**Ítem 5**
Con $U = \lbrace 1, 2, 3, 4, 5, 6\rbrace $, sean $E = \lbrace x \in U \mid x \text{ es par}\rbrace $, $F = \lbrace x \in U \mid x > 4 \land x \text{ es impar}\rbrace $ y $G = \lbrace x \in U \mid x > 6\rbrace $.
(a) Escriba $E$, $F$ y $G$ por extensión.
(b) Clasifique cada uno: vacío, unitario, finito o infinito (puede aplicar más de uno).
(c) ¿Son $E$ y $F$ disyuntos? Justifique con $\forall x\,(x \in E \rightarrow x \notin F)$.
(d) En un diagrama de Venn de $E$ y $F$, ¿qué elementos de $U$ quedan fuera de los dos círculos? Ahora deje fijos $E = \lbrace 2, 4, 6\rbrace $ y $F = \lbrace 5\rbrace $ y cambie el rectángulo por $U = \lbrace 1, 2, \dots, 10\rbrace $: ¿qué queda fuera?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $E = \lbrace 2, 4, 6\rbrace $, $F = \lbrace 5\rbrace $, $G = \varnothing$. (b) $E$: finito. $F$: unitario (y finito). $G$: vacío (y finito). (c) **Sí**: cada elemento de $E$ (el 2, el 4 y el 6) está fuera de $F$. (d) Con $U = \lbrace 1, \dots, 6\rbrace $ quedan fuera $1$ y $3$. Con los mismos $E$ y $F$ dentro de $U = \lbrace 1, \dots, 10\rbrace $ quedan fuera $1, 3, 7, 8, 9$ y $10$. Los círculos no cambiaron, pero lo que queda fuera sí: depende de $U$, y sin declararlo la pregunta no tiene respuesta. *Si falló (d): Clase 10, Parte V.*

</details>

**Ítem 6**
Sea $C = \lbrace 0, \lbrace 0\rbrace , \lbrace 1, 2\rbrace \rbrace $. Diga si cada afirmación es verdadera o falsa:
(a) $\lbrace 0\rbrace  \in C$ · (b) $\lbrace 0\rbrace  \subseteq C$ · (c) $\lbrace 1, 2\rbrace  \subseteq C$ · (d) $\lbrace 1, 2\rbrace  \in C$ · (e) $\varnothing \in C$ · (f) $\varnothing \subseteq C$

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

$C$ tiene tres elementos: $0$, $\lbrace 0\rbrace $ y $\lbrace 1, 2\rbrace $. (a) **V**: $\lbrace 0\rbrace $ es uno de ellos. (b) **V**: su único elemento, el 0, está en $C$. (c) **F**: el 1 no es elemento de $C$ (lo es el conjunto $\lbrace 1, 2\rbrace $, no el número 1). (d) **V**. (e) **F**: $\varnothing$ no está en la lista de elementos de $C$. (f) **V**: el vacío es subconjunto de todo conjunto. *Si falló (c), (e) o (f): Clase 11, Parte V.*

</details>

## Serie 2 — Contar

*Objetivo: calcular la cardinalidad (incluidos $\varnothing$ y $\lbrace \varnothing\rbrace $) y construir $\mathcal{P}(A)$ con $\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$ (Clase 11).*

**Ítem 7**
Sean $X = \varnothing$, $Y = \lbrace \varnothing\rbrace $ y $Z = \lbrace \varnothing, \lbrace \varnothing\rbrace , \varnothing\rbrace $.
(a) Calcule $\lvert X \rvert$, $\lvert Y \rvert$ y $\lvert Z \rvert$.
(b) Diga si son verdaderas o falsas: $\varnothing \in Y$; $\varnothing \subseteq Y$; $\lvert X \rvert = \lvert Y \rvert$; $\lbrace \varnothing\rbrace  \in Z$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\lvert X \rvert = 0$, $\lvert Y \rvert = 1$, $\lvert Z \rvert = 2$: sin repeticiones, $Z = \lbrace \varnothing, \lbrace \varnothing\rbrace \rbrace $, y $\varnothing \neq \lbrace \varnothing\rbrace $. (b) $\varnothing \in Y$: **V** (es su único elemento). $\varnothing \subseteq Y$: **V** (vale para todo conjunto). $\lvert X \rvert = \lvert Y \rvert$: **F** ($0 \neq 1$). $\lbrace \varnothing\rbrace  \in Z$: **V**. *Si dijo que $\lvert Y \rvert = 0$: Clase 11, Parte V, «Duda frecuente».*

</details>

**Ítem 8**
(a) Para $W = \lbrace a, b\rbrace $, calcule $\lvert \mathcal{P}(W) \rvert$ y escriba $\mathcal{P}(W)$ por extensión.
(b) Sin listar, calcule $\lvert \mathcal{P}(T) \rvert$ para $T = \lbrace 1, 2, 2, 3, 4, 5, 5\rbrace $.
(c) Determine $\mathcal{P}(\varnothing)$ y $\lvert \mathcal{P}(\varnothing) \rvert$. Explique en una frase por qué $\mathcal{P}(\varnothing) \neq \varnothing$.
(d) Un compañero escribe $\lvert \mathcal{P}(W) \rvert = \lbrace \varnothing, \lbrace a\rbrace , \lbrace b\rbrace , \lbrace a, b\rbrace \rbrace $. ¿Qué está mal?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\lvert \mathcal{P}(W) \rvert = 2^2 = 4$ y $\mathcal{P}(W) = \lbrace \varnothing, \lbrace a\rbrace , \lbrace b\rbrace , \lbrace a, b\rbrace \rbrace $. (b) Sin repeticiones, $T = \lbrace 1, 2, 3, 4, 5\rbrace $, así que $\lvert T \rvert = 5$ y $\lvert \mathcal{P}(T) \rvert = 2^5 = 32$ (el error típico es contar 7 elementos y responder $2^7 = 128$). (c) $\lvert \varnothing \rvert = 0$, luego $\lvert \mathcal{P}(\varnothing) \rvert = 2^0 = 1$ y $\mathcal{P}(\varnothing) = \lbrace \varnothing\rbrace $. No es igual a $\varnothing$ porque tiene un elemento y $\varnothing$ no tiene ninguno. (d) A la izquierda hay un **número** ($\lvert \mathcal{P}(W) \rvert = 4$) y a la derecha un **conjunto**: lo correcto es $\mathcal{P}(W) = \lbrace \varnothing, \lbrace a\rbrace , \lbrace b\rbrace , \lbrace a, b\rbrace \rbrace $. *Si falló (c) o (d): Clase 11, Parte VIII.*

</details>

## Serie 3 — Modelar una situación nueva

*Objetivo: traducir reglas de un contexto que no aparece en las clases a relaciones entre conjuntos, y verificarlas con los datos (Clases 10 y 11).*

**Ítem 9**
Una biblioteca digital guarda estos datos:
- $L$ = libros del catálogo $= \lbrace \text{álgebra}, \text{cálculo}, \text{física}, \text{lógica}, \text{química}\rbrace $
- $P$ = libros prestados hoy $= \lbrace \text{cálculo}, \text{lógica}, \text{redes}\rbrace $
- $R$ = libros retirados por daño $= \lbrace \text{historia}, \text{redes}\rbrace $
- $F$ = filtros de búsqueda $= \lbrace \text{autor}, \text{año}, \text{idioma}, \text{tema}\rbrace $

Para cada regla: diga qué la traduce ($\subseteq$, $\subset$, disyuntos o conjunto potencia), escríbala en símbolos y decida con los datos si se cumple. Si no se cumple, dé un testigo.
(a) *"Todo libro prestado debe estar en el catálogo."*
(b) *"Ningún libro retirado puede estar en el catálogo."*
(c) *"Después de anular el préstamo que viola la regla (a), el catálogo debe tener todos los libros prestados y al menos uno sin prestar."* Llame $P'$ al conjunto de prestados corregido.
(d) *"Un usuario puede activar cualquier combinación de filtros, incluso ninguno."* ¿Cuántas combinaciones hay?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $P \subseteq L$. **No se cumple**: testigo *redes*, que está prestado y no está en el catálogo. (b) $L$ y $R$ disyuntos: $\forall x\,(x \in R \rightarrow x \notin L)$. **Se cumple**: ni *historia* ni *redes* están en $L$. Note que *redes* es justo el libro de (a): se prestó un libro retirado. (c) $P' = \lbrace \text{cálculo}, \text{lógica}\rbrace $ y la regla es $P' \subset L$. **Se cumple**: los dos están en $L$, y *álgebra* (o *física*, o *química*) está en $L$ y no en $P'$. (d) Cada combinación es un subconjunto de $F$, y todas juntas forman $\mathcal{P}(F)$: son $\lvert \mathcal{P}(F) \rvert = 2^4 = 16$, incluidas la de ningún filtro ($\varnothing$) y la de todos ($F$). También valen escrituras equivalentes: en (b), $\forall x\,(x \in L \rightarrow x \notin R)$; en (c), $L \supset P'$. *Si falló (a): Clase 11, Parte II. (b): Parte VI. (c): Parte III. (d): Parte VIII.*

</details>

## Serie 4 — Leer un diagrama de Venn

*Objetivo: leer conjuntos y relaciones entre conjuntos en un diagrama de Venn (Clases 10 y 11).*

**Ítem 10**
En el diagrama, $U = \lbrace 1, 2, \dots, 10\rbrace $ y cada número está en la zona que le corresponde.

<img src="{{ '/assets/images/lessons/mod3/clase11/item10-tres-conjuntos.svg' | relative_url }}" alt="Diagrama de Venn de tres conjuntos dentro del rectángulo U, con los números del 1 al 10. El círculo A contiene por completo al círculo B. El círculo C corta al círculo A. Dentro de B, y por tanto dentro de A, están el 4 y el 8. En A, fuera de B y fuera de C, están el 1 y el 6. En la zona común de A y C está el 5. Solo en C están el 2 y el 9. Fuera de los tres círculos están el 3, el 7 y el 10." width="440">

- (a) Escriba $A$, $B$ y $C$ por extensión.
- (b) Diga si son verdaderas o falsas, y dé un testigo cuando sean falsas: $B \subseteq A$; $B \subset A$; $A \subseteq B$; $C \subseteq A$.
- (c) ¿Son disyuntos $A$ y $C$? ¿Y $B$ y $C$?
- (d) Diga si son verdaderas o falsas: $5 \in C$; $\lbrace 5\rbrace  \in C$; $\lbrace 5\rbrace  \subseteq C$.
- (e) Calcule $\lvert \mathcal{P}(B) \rvert$ y escriba $\mathcal{P}(B)$ por extensión.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $A = \lbrace 1, 4, 5, 6, 8\rbrace $, $B = \lbrace 4, 8\rbrace $ y $C = \lbrace 2, 5, 9\rbrace $. Como el círculo $B$ está dentro de $A$, el 4 y el 8 también son elementos de $A$; el 5 es de $A$ y de $C$ a la vez.

(b) $B \subseteq A$: **V** (el 4 y el 8 están en $A$). $B \subset A$: **V** (además, el 1 está en $A$ y no en $B$; también sirven el 5 o el 6). $A \subseteq B$: **F**, testigo 1: está en $A$ y no en $B$ (también sirven el 5 o el 6). $C \subseteq A$: **F**, testigo 2: está en $C$ y no en $A$ (también sirve el 9). Que los círculos $A$ y $C$ se corten no hace a $C$ subconjunto de $A$: haría falta que todo $C$ estuviera dentro de $A$.

(c) $A$ y $C$ **no** son disyuntos: comparten el 5. $B$ y $C$ **sí** son disyuntos: no tienen ningún elemento en común.

(d) $5 \in C$: **V**. $\lbrace 5\rbrace  \in C$: **F**, porque los elementos de $C$ son números, no conjuntos. $\lbrace 5\rbrace  \subseteq C$: **V**, porque su único elemento, el 5, está en $C$.

(e) $\lvert \mathcal{P}(B) \rvert = 2^{\lvert B \rvert} = 2^2 = 4$ y $\mathcal{P}(B) = \lbrace \varnothing, \lbrace 4\rbrace , \lbrace 8\rbrace , \lbrace 4, 8\rbrace \rbrace $. Ojo: con 2 elementos, $2 \cdot 2$ y $2^2$ coinciden; la fórmula es $2^{\lvert B \rvert}$, que con 3 elementos da 8, no 6.

*Si falló (a): Clase 10, Parte V, y Clase 11, Parte II (caso 3, un círculo dentro de otro). Si falló (b): Clase 11, Partes II y III (error común de los círculos que se cortan). Si falló (c): Clase 11, Parte VI. Si falló (d): Clase 11, Parte V (error común de $\in$ y $\subseteq$). Si falló (e): Clase 11, Parte VIII.*

</details>

---

## Cierre — Autodiagnóstico

Antes de continuar con el curso, complete esta tabla con honestidad: le sirve a usted, no al profesor.

| Bloque | Ítems totales | Con confianza Alta | Con confianza Media | Con confianza Baja | ¿Repasar antes de seguir? |
|:---|:---:|:---:|:---:|:---:|:---:|
| Calentamiento | 2 | | | | |
| Serie 1 | 4 | | | | |
| Serie 2 | 2 | | | | |
| Serie 3 | 1 | | | | |
| Serie 4 | 1 | | | | |

> Si en alguna fila 2 o más ítems quedaron en confianza **Baja**, vuelva a la parte indicada en la respuesta antes de seguir. Un acierto con confianza Baja también es una señal de alerta: llegó a la respuesta correcta sin estar seguro del procedimiento, y vale la pena repasar igual.
{: .tip }

Para repasar las definiciones, use las **Fichas de bolsillo** de la [Clase 10]({{ '/lessons/mod3/clase10/' | relative_url }}) y de la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}). Para más práctica: [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}), Bloques A a C.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las respuestas se verificaron con scripts de Python.*
