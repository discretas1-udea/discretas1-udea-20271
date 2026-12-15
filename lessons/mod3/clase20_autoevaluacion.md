---
layout: default
title: Autoevaluación 19 y 20 - Relaciones de orden y diagramas de Hasse
parent: Diagramas de Hasse
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Clases 19 y 20
{: .no_toc }
### Orden parcial y total; construir y leer el diagrama de Hasse
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [Clase 19 — Relaciones de orden parcial y total]({{ '/lessons/mod3/clase19/' | relative_url }}) y [Clase 20 — Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de las Clases 19 y 20. Varios están construidos alrededor de los **errores comunes** de esas clases: si cae en uno, vuelva a la parte indicada en la respuesta.

Cada ítem sigue el mismo formato: intente resolverlo a mano por completo, escriba aquí solo su resultado final, declare qué tan seguro está, y solo entonces revele la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Primera parte — ¿Orden parcial, total o ninguno?

*Objetivo: decidir el tipo de relación y justificar cada «no» con un testigo (Clase 19), y modelar una situación con un orden. Los incisos 4(d), 4(f) y 5(c) usan el Hasse de la Clase 20.*

**Ítem 1**
Sobre $\lbrace p, q, r\rbrace $, diga si cada relación es orden parcial, orden total o ninguno, y dé el testigo de cada «no». «Los lazos» son $(p, p)$, $(q, q)$ y $(r, r)$.

- (a) Los lazos, $(p, q)$ y $(q, r)$.
- (b) Los lazos, $(p, q)$ y $(q, p)$.
- (c) Los lazos, $(r, p)$ y $(r, q)$.
- (d) $\lbrace (p, q), (q, r), (p, r)\rbrace $.
- (e) Los lazos, $(q, r)$, $(q, p)$ y $(r, p)$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Ninguno**: no es transitiva, porque la cadena $(p, q), (q, r)$ no tiene su atajo $(p, r)$. (b) **Ninguno**: no es antisimétrica, por $(p, q)$ y $(q, p)$ con $p \neq q$. (c) **Orden parcial, no total**: $p$ y $q$ son incomparables, porque ni $(p, q)$ ni $(q, p)$ están. (d) **Ninguno**: no es reflexiva, porque le falta $(p, p)$; sin lazos no hay orden. (e) **Orden total**: es orden parcial, porque su única cadena entre distintos, $(q, r), (r, p)$, tiene su atajo $(q, p)$, y los tres pares de distintos son comparables. El orden es $q \prec r \prec p$, que no es el alfabético. *Si falló (a): Clase 18, Parte I. Si falló (b) o (d): Clase 19, Parte I. Si falló (c) o (e): Clase 19, Parte III.*

</details>

**Ítem 2**
Una relación sobre $\lbrace 1, 2, 3, 4\rbrace $ tiene esta matriz, con filas y columnas en el orden 1, 2, 3, 4:

$$M = \begin{bmatrix} 1 & 1 & 1 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

- (a) ¿Es un orden parcial?
- (b) ¿Es un orden total?
- (c) ¿Qué par habría que agregar para que fuera un orden total? ¿Hay una sola respuesta?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Sí**. La diagonal es toda 1. Ningún 1 fuera de la diagonal tiene un 1 en su espejo. Las cadenas entre distintos son $(1, 2), (2, 4)$ y $(1, 3), (3, 4)$, y las dos tienen su atajo, $(1, 4)$. (b) **No**: 2 y 3 son incomparables, porque las casillas de la fila 2, columna 3, y de la fila 3, columna 2, valen 0. (c) Hay dos respuestas. Con $(2, 3)$ se obtiene el orden total $1 \prec 2 \prec 3 \prec 4$: las cadenas nuevas $(1, 2), (2, 3)$ y $(2, 3), (3, 4)$ tienen sus atajos $(1, 3)$ y $(2, 4)$. Con $(3, 2)$ se obtiene $1 \prec 3 \prec 2 \prec 4$, por la misma razón. *Si falló (a): Clase 19, Partes I y II. Si falló (b) o (c): Clase 19, Parte III.*

</details>

**Ítem 3**
Sobre $\lbrace 1, 2, 3\rbrace $, sea $R = \lbrace (1, 1), (2, 2), (3, 3), (1, 2), (2, 1), (1, 3), (2, 3)\rbrace $. Un compañero dice: «Es un orden total, porque cualquier par de elementos es comparable».

- (a) ¿Es cierto que en $R$, para cada par $x, y$, está $(x, y)$ o $(y, x)$?
- (b) ¿Tiene razón el compañero?
- (c) ¿Qué par habría que quitar para que $R$ fuera un orden total?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Sí**: están los tres lazos, $(1, 2)$, $(1, 3)$ y $(2, 3)$. (b) **No**: $R$ no es antisimétrica, por $(1, 2)$ y $(2, 1)$ con $1 \neq 2$. Así que no es orden parcial, y un orden total tiene que ser primero un orden parcial. (c) Hay dos respuestas. Quitando $(2, 1)$ queda $1 \prec 2 \prec 3$. Quitando $(1, 2)$ queda $2 \prec 1 \prec 3$: su única cadena entre distintos, $(2, 1), (1, 3)$, tiene su atajo $(2, 3)$. *Si falló (b): Clase 19, Parte III, el error común de declarar total sin revisar que sea un orden. Si falló (c): Clase 19, Partes I y III.*

</details>

**Ítem 4**
Diga si cada afirmación es verdadera (V) o falsa (F). Si es falsa, dé un ejemplo que lo muestre.

- (a) Toda relación reflexiva y transitiva es un orden parcial.
- (b) Todo orden total es un orden parcial.
- (c) Si $x$ y $y$ son incomparables en un poset, entonces $x \neq y$.
- (d) En un diagrama de Hasse, si $x$ está dibujado más arriba que $y$, entonces $y \preceq x$.
- (e) En cualquier grupo de estudiantes, «$x$ sacó la misma nota que $y$ o menos» es un orden parcial.
- (f) Si un poset tiene dos elementos incomparables, su diagrama de Hasse tiene ramas.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **F**: la relación del ítem 1(b) es reflexiva y transitiva, y no es antisimétrica. (b) **V**: un orden total es, por definición, un orden parcial en el que todo par es comparable. (c) **V**: si $x = y$, la reflexividad da $x \preceq x$, así que $x$ y $y$ serían comparables. (d) **F**: sobre $\lbrace 1, 2, 3\rbrace $, el orden con los tres lazos y $(1, 2)$ tiene como Hasse la línea 1–2 y el 3 suelto, que se puede dibujar más arriba que el 2. Aun así, 2 y 3 son incomparables. (e) **F**: si dos estudiantes distintos sacaron la misma nota, cada uno está relacionado con el otro, y no es antisimétrica. Si no hay dos notas iguales, sí es un orden, y además total: depende de los datos. (f) **F**: sobre $\lbrace 7, 8, 9\rbrace $, el orden con los tres lazos y $(7, 8)$ tiene como Hasse la línea 7–8 y el 9 suelto. El 9 es incomparable con 7 y con 8, y no hay ninguna rama. *Si falló (a): Clase 19, Parte I. Si falló (b) o (c): Clase 19, Parte III. Si falló (d) o (f): Clase 20, Partes II y III. Si falló (e): Clase 19, Parte IV.*

</details>

**Ítem 5**
Sobre las palabras $\lbrace \text{pa}, \text{pan}, \text{pana}, \text{panel}, \text{par}\rbrace $, sea «$x$ es prefijo de $y$»: $y$ empieza con las letras de $x$. Toda palabra es prefijo de sí misma.

- (a) ¿Es un orden parcial? ¿Lo exige la definición de prefijo o depende de las palabras?
- (b) ¿Es un orden total?
- (c) Describa su Hasse y haga la cuenta de control.
- (d) ¿Es un orden «$x$ tiene a lo sumo tantas letras como $y$» sobre las mismas palabras?
- (e) ¿La respuesta de (b) depende de las palabras?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Sí, y lo exige la definición**: toda palabra es prefijo de sí misma; si $x$ es prefijo de $y$ y $y$ de $x$, tienen el mismo largo y son iguales; y un prefijo de un prefijo de $y$ es prefijo de $y$. (b) **No**: pan y par son incomparables (también pana y panel). (c) pa abajo; de pa suben líneas a pan y a par; de pan suben líneas a pana y a panel. Son 4 líneas y 2 atajos, $(\text{pa}, \text{pana})$ y $(\text{pa}, \text{panel})$: $5 + 4 + 2 = 11$ pares. (d) **No**: pan y par tienen 3 letras cada una, así que cada una está relacionada con la otra, y no es antisimétrica. (e) **Sí**: sobre $\lbrace \text{p}, \text{pa}, \text{pan}\rbrace $, «es prefijo de» es un orden total. *Si falló (a), (d) o (e): Clase 19, Parte IV. Si falló (b): Clase 19, Parte III. Si falló (c): Clase 20, Partes II y IV.*

</details>

---

## Segunda parte — Construir el diagrama de Hasse

*Objetivo: construir el Hasse de un orden parcial finito y reconocer cuándo un dibujo no lo es (Clase 20, Partes I, II y IV).*

**Ítem 6**
Sea el poset $(\lbrace 2, 3, 6, 9, 18, 36\rbrace , \mid)$.

- (a) Liste sus atajos y, para cada uno, un $z$ que lo muestre.
- (b) Describa su Hasse, línea por línea.
- (c) Haga la cuenta de control.
- (d) Un compañero dejó la línea 2–36 «porque en mi dibujo ya no hay un camino de dos líneas de 2 a 36». ¿Tiene razón?
- (e) ¿Es un orden total?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Son 6: $(2, 18)$ y $(2, 36)$, con $z = 6$; $(3, 18)$, con $z = 6$ o $z = 9$; $(3, 36)$, con $z = 6$, 9 o 18; $(6, 36)$ y $(9, 36)$, con $z = 18$. (b) Abajo, 2 y 3. Líneas 2–6, 3–6, 3–9, 6–18, 9–18 y 18–36, siempre con el mayor más arriba. (c) Hay 6 lazos, 6 líneas y 6 atajos: $6 + 6 + 6 = 18$ pares. (d) **No**: el $z$ se busca en la relación, no en el dibujo a medio borrar, y $2 \mid 6$ y $6 \mid 36$ (también $2 \mid 18$ y $18 \mid 36$). (e) **No**: $2 \nmid 3$ y $3 \nmid 2$; también 6 y 9 son incomparables. *Si falló (a), (b) o (d): Clase 20, Partes I y II. Si falló (c): Clase 20, Parte II. Si falló (e): Clase 19, Parte III, y Clase 20, Parte III.*

</details>

**Ítem 7**
¿Cuáles de estos cuatro dibujos sobre $\lbrace u, v, w\rbrace $ son diagramas de Hasse? Para los que lo sean, liste los pares del orden.

<img src="{{ '/assets/images/lessons/mod3/clase20/item5-paneles.svg' | relative_url }}" alt="Cuatro dibujos sobre u, v y w. (i): u abajo, v a media altura a la derecha y w arriba; líneas de u a v, de v a w y de u a w. (ii): u abajo, con líneas que suben a v y a w, que están a la misma altura. (iii): u abajo, con una línea que sube a v, y una línea horizontal entre v y w, que están a la misma altura. (iv): una línea vertical con w abajo, u en medio y v arriba." width="620" style="display: block; margin: 0 auto;">

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(i) **No**: la línea u–w es un atajo, porque $u \prec v \prec w$, y un Hasse no dibuja atajos. (ii) **Sí**: los tres lazos, $(u, v)$ y $(u, w)$. (iii) **No**: la línea v–w es horizontal y no dice cuál de los dos precede al otro. (iv) **Sí**: los tres lazos, $(w, u)$, $(u, v)$ y el atajo $(w, v)$; es el orden total $w \prec u \prec v$. *Si falló (i) o (iii): Clase 20, Partes I y II. Si falló (ii) o (iv): Clase 20, Parte IV.*

</details>

**Ítem 8**
Sobre $\lbrace 5, 8, 11\rbrace $, sea $R = \lbrace (5, 5), (8, 8), (11, 11), (5, 8), (8, 11)\rbrace $. Alguien dibujó su «Hasse» como una línea vertical con 5 abajo, 8 en medio y 11 arriba.

- (a) ¿Qué pares se leen de ese dibujo?
- (b) ¿Cuál de ellos no está en $R$? ¿Qué propiedad le falta a $R$?
- (c) ¿Qué se obtiene si se agrega a $R$ ese par?
- (d) Con $Q = \lbrace (5, 5), (8, 8), (11, 11), (5, 8), (8, 5)\rbrace $, ¿se puede dibujar un Hasse?
- (e) Con $Y = \lbrace (5, 8), (8, 11), (5, 11)\rbrace $, sin lazos, ¿es la línea vertical 5–8–11 su Hasse?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Los tres lazos, $(5, 8)$, $(8, 11)$ y el atajo $(5, 11)$: 6 pares. (b) $(5, 11)$. A $R$ le falta la transitividad: la cadena $(5, 8), (8, 11)$ no tiene su atajo. No es orden, así que no tiene Hasse; el dibujo dice más que la relación. (c) El orden total $5 \prec 8 \prec 11$, y entonces el dibujo sí es su Hasse. (d) **No**: $Q$ no es antisimétrica, por $(5, 8)$ y $(8, 5)$; habría que dibujar el 5 debajo del 8 y el 8 debajo del 5. (e) **No**: al leer esa línea se agregan los tres lazos, y $Y$ no los tiene. $Y$ no es reflexiva, así que no es orden y no tiene Hasse. *Si falló cualquier literal: Clase 20, Parte IV.*

</details>

---

## Tercera parte — Leer el Hasse y volver a los pares

*Objetivo: recuperar los pares desde el Hasse y leer en él la comparabilidad (Clase 20, Partes III y IV).*

**Ítem 9**
Este es el Hasse de un orden parcial sobre $\lbrace m, n, p, q, r, s\rbrace $:

<img src="{{ '/assets/images/lessons/mod3/clase20/item4-hasse.svg' | relative_url }}" alt="Diagrama de Hasse sobre m, n, p, q, r y s. Abajo, m y n. Líneas de m a p y de n a p; otra línea de n a q, con q a la derecha, a la altura de p. De p sube una línea a r, y de r, una a s, arriba." width="260" style="display: block; margin: 0 auto;">

- (a) Liste todos los pares y haga la cuenta de control.
- (b) ¿Es cierto que $m \preceq q$?
- (c) ¿Es cierto que $n \preceq s$?
- (d) Un compañero obtuvo 14 pares agregando solo los atajos de dos líneas. ¿Cuáles le faltan?
- (e) ¿Es un orden total?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Los 6 lazos; las 5 líneas, $(m, p)$, $(n, p)$, $(n, q)$, $(p, r)$ y $(r, s)$; y los 5 atajos, $(m, r)$, $(n, r)$, $(p, s)$, $(m, s)$ y $(n, s)$: $6 + 5 + 5 = 16$ pares. (b) **No**: el camino m–p–n–q baja de p a n, y no hay otro. (c) **Sí**: el camino n–p–r–s siempre sube, aunque no haya línea directa. (d) $(m, s)$ y $(n, s)$, que recorren tres líneas. (e) **No**: el Hasse tiene ramas; por ejemplo, $m$ y $n$ son incomparables. *Si falló (a) o (d): Clase 20, Parte IV. Si falló (b), (c) o (e): Clase 20, Parte III.*

</details>

**Ítem 10**
Sobre $\lbrace f, g, h, k\rbrace $, sea $R$ la relación con los cuatro lazos y los pares $(f, g)$, $(f, h)$, $(f, k)$ y $(g, k)$. Seis compañeros justificaron así. ¿Cuáles justificaciones son válidas?

- (i) «$h \preceq k$, porque en mi Hasse $k$ quedó más arriba que $h$».
- (ii) «No es total, porque en el Hasse no hay línea entre $f$ y $k$».
- (iii) «No es total, porque ni $(h, k)$ ni $(k, h)$ están en $R$».
- (iv) «Es orden parcial, porque es reflexiva y transitiva».
- (v) «En el Hasse se quita $(f, k)$, por $(f, g)$ y $(g, k)$».
- (vi) «En el Hasse se quita $(f, g)$, por $(f, f)$ y $(f, g)$».

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Solo **(iii) y (v)** son válidas. (i) Estar más arriba no basta: $h$ y $k$ son incomparables, porque el único camino entre ellos, h–f–g–k, baja y luego sube. (ii) No hay línea porque $(f, k)$ es un atajo, y $f \preceq k$: son comparables. (iii) Es el testigo correcto. (iv) Falta revisar la antisimetría; $R$ sí es antisimétrica, y por eso es orden parcial, pero la justificación dada no lo muestra. (v) $f \prec g \prec k$, con $g$ distinto de $f$ y de $k$. (vi) El $z$ de un atajo debe ser distinto de $x$ y de $y$; aquí $z = f$, y $(f, g)$ es una línea del Hasse. *Si falló (i) o (ii): Clase 20, Parte III. Si falló (iii) o (iv): Clase 19, Partes I y III. Si falló (v) o (vi): Clase 20, Partes I y II.*

</details>

---

## Autodiagnóstico

| Objetivo | Ítems |
|:---|:---|
| Decidir si una relación es orden parcial, total o ninguno, con su testigo | 1, 2, 3, 4, 10 |
| Construir el Hasse quitando todos los atajos | 5(c), 6, 7, 8 |
| Volver del Hasse a los pares y leer la comparabilidad | 4(d), 4(f), 7, 9, 10 |
| Modelar y separar lo que exige la situación de lo que depende de los datos | 4(e), 5 |

Si falló dos o más ítems de un mismo objetivo, repase la parte indicada antes de seguir.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini). La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las claves se verificaron con scripts de Python.*
