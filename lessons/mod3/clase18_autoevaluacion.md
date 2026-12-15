---
layout: default
title: Autoevaluación 17 y 18 - Propiedades de las relaciones
parent: Transitividad y lectura de propiedades en matrices y dígrafos
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clases 17 y 18
{: .no_toc }
### Reflexividad, simetría y transitividad; negar frente a «anti»; matrices y dígrafos
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 17 — Propiedades de las relaciones: reflexividad y simetría]({{ '/lessons/mod3/clase17/' | relative_url }}) y [Clase 18 — Transitividad y lectura de propiedades en matrices y dígrafos]({{ '/lessons/mod3/clase18/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de las Clases 17 y 18. Varios están construidos alrededor de los **errores comunes** de esas clases: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento — negar frente a «anti»

*Objetivo: distinguir la negación de una propiedad de su versión «anti» (Clase 17, Partes II a IV; Clase 18, Partes I y II).*

**Ítem 1**
Sea $A = \lbrace 1, 2, 3\rbrace $. Diga si cada afirmación sobre las relaciones sobre $A$ es verdadera (V) o falsa (F). Si es falsa, dé una relación que lo muestre.

- (a) Si una relación no es reflexiva, entonces es antirreflexiva.
- (b) Toda relación asimétrica es antisimétrica.
- (c) Toda relación antisimétrica es asimétrica.
- (d) Para probar que una relación no es simétrica, basta un par de la relación sin su regreso.
- (e) Una relación sin cadenas no es transitiva.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **F**: $\lbrace (1, 1)\rbrace $ no es reflexiva (le falta $(2, 2)$) y tampoco es antirreflexiva (tiene $(1, 1)$). (b) **V**: si ningún par tiene regreso, en particular ningún par entre elementos distintos lo tiene. (c) **F**: $\lbrace (1, 1)\rbrace $ es antisimétrica, pero no asimétrica, porque tiene un lazo. (d) **V**: la negación de la simetría es un «existe». (e) **F**: sin cadenas, la relación es transitiva por vacuidad. *Si falló (a): Clase 17, Parte II. Si falló (b) o (c): Clase 17, Parte IV. Si falló (d): Clase 17, Parte III. Si falló (e): Clase 18, Parte I.*

</details>

**Ítem 2**
Sea $R = \lbrace (1, 1), (2, 2)\rbrace $.

- (a) ¿Es $R$ reflexiva sobre $\lbrace 1, 2\rbrace $?
- (b) ¿Es $R$ reflexiva sobre $\lbrace 1, 2, 3\rbrace $?
- (c) ¿Es $R$ antirreflexiva sobre $\lbrace 1, 2, 3\rbrace $?
- (d) ¿Es $R$ simétrica? ¿Es antisimétrica?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Sí: tiene los dos lazos, $(1, 1)$ y $(2, 2)$. (b) No: le falta $(3, 3)$. La reflexividad depende del conjunto sobre el que se mira la relación. (c) No: tiene $(1, 1)$. Sobre $\lbrace 1, 2, 3\rbrace $ no es ni reflexiva ni antirreflexiva. (d) Las dos: solo tiene lazos, que son su propio regreso y no son ida y vuelta entre elementos distintos. *Si falló (a), (b) o (c): Clase 17, Parte II. Si falló (d): Clase 17, Parte III.*

</details>

**Ítem 3**
Sea $R$ una relación sobre un conjunto $A$.

- (a) Escriba con cuantificadores la afirmación «$R$ no es antisimétrica».
- (b) Un compañero dice: «si $R$ no es antisimétrica, entonces es simétrica». Muestre con una relación sobre $\lbrace 1, 2, 3\rbrace $ que se equivoca.
- (c) Sobre $A = \lbrace 1, 2, 3\rbrace $, sea $R = \lbrace (1, 1), (2, 3), (3, 2), (3, 1)\rbrace $. ¿Es antisimétrica? Si no lo es, dé el testigo.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\exists x \in A\ \exists y \in A,\ (x, y) \in R \land (y, x) \in R \land x \neq y$: hay ida y vuelta entre dos elementos distintos. (b) La $R$ del literal (c) no es antisimétrica y tampoco es simétrica: $(3, 1)$ no tiene su regreso $(1, 3)$. (El recíproco también es falso: $I_A$ es simétrica y, aun así, antisimétrica.) (c) No es antisimétrica: el testigo es $(2, 3)$ y $(3, 2)$, con $2 \neq 3$. *Si falló (a): Clase 17, Parte III, y la negación de cuantificadores en la Clase 07. Si falló (b) o (c): Clase 17, Parte III.*

</details>

---

## Leer una matriz y un dígrafo

*Objetivo: leer las propiedades en la matriz y en el dígrafo, y pasar entre las tres escrituras (Clase 17, Parte I; Clase 18, Parte III).*

**Ítem 4**
Una relación $R$ sobre $\lbrace 1, 2, 3, 4\rbrace $, con las filas y las columnas en ese orden, tiene la matriz:

$$M_R = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & 1 \end{bmatrix}$$

- (a) Liste los pares de $R$.
- (b) Halle $\operatorname{dom}(R)$.
- (c) ¿Es reflexiva, antirreflexiva o ninguna?
- (d) ¿Es simétrica, antisimétrica, las dos o ninguna?
- (e) ¿Es transitiva? Si no lo es, dé una cadena sin atajo.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $R = \lbrace (1, 1), (1, 3), (3, 1), (3, 4), (4, 3), (4, 4)\rbrace $. (b) $\operatorname{dom}(R) = \lbrace 1, 3, 4\rbrace $: la fila del 2 es toda ceros. La matriz tiene cuatro filas, pero el 2 no está en el dominio. (c) Ninguna: tiene $(1, 1)$ y le falta $(2, 2)$. (d) Simétrica: la matriz es igual a su reflejo respecto a la diagonal. No es antisimétrica: $m_{13} = m_{31} = 1$. (e) No: $(1, 3), (3, 4) \in R$, pero $(1, 4) \notin R$. *Si falló (a) o (b): Clase 17, Parte I. Si falló (c) o (d): Clase 17, Partes II y III, y Clase 18, Parte III. Si falló (e): Clase 18, Partes I y III.*

</details>

**Ítem 5**
Observe el dígrafo de una relación $R$ sobre $\lbrace p, q, r, s\rbrace $.

<img src="{{ '/assets/images/lessons/mod3/clase18/item5-digrafo.svg' | relative_url }}" alt="Dígrafo con los vértices p, q, r y s. Flechas de p a q, de q a r y de p a r. Un lazo en s. No hay más flechas." width="300" style="display: block; margin: 0 auto;">

- (a) Liste los pares de $R$ y escriba su matriz, con las filas y las columnas en el orden $p, q, r, s$.
- (b) ¿Es reflexiva, antirreflexiva o ninguna?
- (c) ¿Es simétrica, antisimétrica o asimétrica?
- (d) ¿Es transitiva? ¿Es antitransitiva?
- (e) Agregue los lazos que falten para que sea reflexiva. ¿Sigue siendo transitiva?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $R = \lbrace (p, q), (q, r), (p, r), (s, s)\rbrace $. Las filas de la matriz son `0 1 1 0`, `0 0 1 0`, `0 0 0 0` y `0 0 0 1`. (b) Ninguna: tiene el lazo en $s$ y le falta en $p$. (c) Antisimétrica, porque ninguna flecha tiene regreso; no simétrica, por $(p, q)$ sin $(q, p)$; no asimétrica, por el lazo en $s$. (d) Transitiva: sus cadenas son $(p, q), (q, r)$, con su atajo $(p, r)$, y $(s, s), (s, s)$, con su atajo $(s, s)$. No es antitransitiva: el lazo lo impide. (e) Hay que agregar $(p, p)$, $(q, q)$ y $(r, r)$. Sigue siendo transitiva: cada cadena nueva usa un lazo, y su atajo es uno de los dos pares de la cadena. *Si falló (a): Clase 17, Parte I. Si falló (b) o (c): Clase 17, Partes II a IV. Si falló (d) o (e): Clase 18, Partes I a III.*

</details>

---

## Contraejemplos que prueban y que no prueban

*Objetivo: justificar cada «no» con un contraejemplo cuyos pares estén en la relación (Clase 18, Parte I; Clase 17, Parte III).*

**Ítem 6**
Sobre $\lbrace 1, 2, 3, 4\rbrace $, sea $R = \lbrace (2, 4), (4, 1), (2, 1), (1, 3)\rbrace $. Cinco estudiantes justifican así. ¿Cuál justificación es válida? Para cada una que no lo sea, diga qué falla.

- (i) «No es transitiva: $(2, 4), (4, 3) \in R$ y $(2, 3) \notin R$».
- (ii) «No es transitiva: $(4, 1), (1, 3) \in R$ y $(4, 3) \notin R$».
- (iii) «No es transitiva: $(2, 4), (1, 3) \in R$ y $(2, 3) \notin R$».
- (iv) «No es transitiva: $(2, 4), (4, 1) \in R$ y $(2, 1) \notin R$».
- (v) «No es antisimétrica: $(2, 4) \in R$ y $(4, 2) \notin R$».

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Solo (ii) es válida. (i) $(4, 3) \notin R$: falla el paso 2. (iii) $(2, 4)$ y $(1, 3)$ no se encadenan: el segundo par no empieza en 4. (iv) $(2, 1) \in R$: esa cadena sí tiene su atajo. (v) Eso prueba que $R$ no es simétrica, no que no sea antisimétrica; de hecho, $R$ es antisimétrica, porque ningún par tiene regreso. Además de (ii), otra cadena sin atajo es $(2, 1), (1, 3)$, sin $(2, 3)$. *Si falló (i) a (iv): Clase 18, Parte I, error común del contraejemplo. Si falló (v): Clase 17, Parte III.*

</details>

---

## Las tres familias a la vez

*Objetivo: distinguir negar de «anti» en las tres familias y reconocer la vacuidad (Clase 17, Partes II a IV; Clase 18, Parte II).*

**Ítem 7**
Sobre $A = \lbrace 1, 2, 3\rbrace $, clasifique cada relación en las tres familias: reflexiva, antirreflexiva o ninguna; simétrica, antisimétrica, asimétrica o ninguna; transitiva, antitransitiva o ninguna.

- (a) $\varnothing$.
- (b) $A \times A$.
- (c) $\lbrace (1, 2), (2, 1), (3, 3), (2, 3), (3, 2)\rbrace $.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Antirreflexiva; simétrica, antisimétrica y asimétrica; transitiva y antitransitiva. Todas, salvo la antirreflexividad, se cumplen por vacuidad: no hay pares. (b) Reflexiva; simétrica y no antisimétrica, por $(1, 2)$ y $(2, 1)$; transitiva, porque todo atajo está, y no antitransitiva. (c) Ninguna en la reflexividad: tiene $(3, 3)$ y le falta $(1, 1)$. Simétrica, y no antisimétrica, por $(1, 2)$ y $(2, 1)$. No transitiva, por $(1, 2), (2, 1)$ sin $(1, 1)$, y no antitransitiva, por el lazo $(3, 3)$. *Si falló (a): Clase 17, Parte IV (duda frecuente sobre la relación vacía), y Clase 18, Partes I y II (vacuidad). Si falló (b) o (c): Clase 17, Partes II y III, y Clase 18, Parte II.*

</details>

**Ítem 8**
Dé una relación sobre $\lbrace 1, 2, 3\rbrace $ que cumpla cada condición. Hay muchas respuestas.

- (a) Simétrica y antisimétrica, pero no reflexiva.
- (b) Ni simétrica ni antisimétrica.
- (c) Transitiva y antitransitiva, con al menos un par.
- (d) Ni reflexiva ni antirreflexiva.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Ejemplos y cómo comprobar el suyo. (a) $\lbrace (1, 1)\rbrace $: compruebe que solo tenga lazos y que le falte alguno. (b) $\lbrace (1, 2), (2, 1), (2, 3)\rbrace $: compruebe que algún par no tenga regreso y que haya ida y vuelta entre dos elementos distintos. (c) $\lbrace (1, 2)\rbrace $: compruebe que no tenga ninguna cadena; con una cadena, la relación no puede ser las dos cosas. (d) $\lbrace (1, 1)\rbrace $: compruebe que tenga algún lazo y que le falte alguno. *Si falló (a) o (b): Clase 17, Parte III. Si falló (c): Clase 18, Parte II. Si falló (d): Clase 17, Parte II.*

</details>

---

## Modelar

*Objetivo: modelar una situación como relación y separar lo que exige la situación de lo que depende de los datos (Clase 18, Parte IV).*

**Ítem 9**
En el conjunto $P = \lbrace \text{Abel}, \text{Bruno}, \text{Ciro}, \text{Dora}\rbrace $, Abel, Bruno y Ciro son hermanos (tienen el mismo padre y la misma madre) y Dora no tiene hermanos en $P$. Sea $H$ la relación «$x$ es hermano de $y$», con $x \neq y$.

- (a) ¿Es $H$ reflexiva, antirreflexiva o ninguna?
- (b) ¿Es simétrica? ¿Es antisimétrica?
- (c) ¿Es transitiva? ¿Es antitransitiva?
- (d) ¿Cuáles de esas respuestas exige la definición de «hermano» y cuáles dependen de quiénes estén en $P$?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Antirreflexiva: nadie es hermano de sí mismo. (b) Simétrica: si $x$ es hermano de $y$, $y$ es hermano de $x$. No es antisimétrica: Abel y Bruno son ida y vuelta entre personas distintas. (c) No transitiva: (Abel, Bruno), (Bruno, Abel) es una cadena cuyo atajo sería (Abel, Abel), que no está. No antitransitiva: (Abel, Bruno), (Bruno, Ciro) tiene su atajo (Abel, Ciro). (d) La antirreflexividad y la simetría las exige la definición. Las otras dependen de los datos: si nadie en $P$ tuviera hermanos, $H$ sería vacía, y por tanto antisimétrica, transitiva y antitransitiva por vacuidad. *Si falló (a) o (b): Clase 17, Partes II y III. Si falló (c): Clase 18, Partes I y II. Si falló (d): Clase 18, Parte IV.*

</details>

**Ítem 10**
En un torneo a una vuelta entre Leones, Pumas, Tigres y Zorros, cada pareja de equipos juega una vez y no hay empates. La relación $G$, «$x$ le ganó a $y$», quedó así:

$$G = \lbrace (\text{Leones}, \text{Pumas}), (\text{Pumas}, \text{Tigres}), (\text{Tigres}, \text{Leones}), (\text{Leones}, \text{Zorros}), (\text{Pumas}, \text{Zorros}), (\text{Zorros}, \text{Tigres})\rbrace $$

- (a) ¿Qué propiedades de $G$ exigen las reglas del torneo, sin mirar los resultados?
- (b) ¿Es $G$ transitiva? Justifique con los pares.
- (c) ¿Es $G$ antitransitiva? Justifique con los pares.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Antirreflexiva, porque ningún equipo juega contra sí mismo, y asimétrica, porque cada partido tiene un solo ganador: si $x$ le ganó a $y$, $y$ no le ganó a $x$. Por ser asimétrica, también es antisimétrica. Las reglas exigen además algo menos visible, que aparece en (c). (b) No: (Leones, Pumas), (Pumas, Tigres) están en $G$, pero (Leones, Tigres) no; fue Tigres quien le ganó a Leones. (c) No: la cadena (Leones, Pumas), (Pumas, Zorros) tiene su atajo, (Leones, Zorros). La respuesta (b) depende de los resultados: con otros resultados, $G$ podría ser transitiva. La (c), en cambio, no depende de ellos, aunque no se vea a simple vista: con cuatro equipos y seis partidos, algún equipo $x$ ganó al menos dos, digamos a $y$ y a $z$. Si $y$ le ganó a $z$, la cadena $(x, y), (y, z)$ tiene su atajo $(x, z)$; si $z$ le ganó a $y$, la cadena $(x, z), (z, y)$ tiene su atajo $(x, y)$. Así que ningún torneo de cuatro equipos es antitransitivo. *Si falló (a): Clase 17, Parte IV, y Clase 18, Parte IV. Si falló (b) o (c): Clase 18, Partes I y II.*

</details>

---

## Autodiagnóstico

| Objetivo | Ítems |
|:---|:---|
| Decidir cada propiedad y justificar cada «no» con un contraejemplo válido | 4, 5, 6, 7 |
| Distinguir negar de «anti»; vacuidad | 1, 2, 3, 7, 8 |
| Leer las propiedades en la matriz y en el dígrafo | 4, 5 |
| Modelar y separar lo que exige la situación de lo que depende de los datos | 9, 10 |

Si falló dos o más ítems de un mismo objetivo, repase la parte indicada antes de seguir con la próxima clase.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini). La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las claves se verificaron con scripts de Python.*
