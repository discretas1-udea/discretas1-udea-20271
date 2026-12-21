---
layout: default
title: Autoevaluación 04 - 1.4 Enfoque axiomático
parent: 1.4 Enfoque axiomático
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Enfoque axiomático
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional
{: .no_toc }

*Complemento de práctica de: [1.4 Enfoque axiomático]({{ '/lessons/mod1/clase4/' | relative_url }})*

Las leyes son las de la tabla de identidades (Parte II) y las demostraciones van en el formato afirmación–razón (Parte III). Las tablas de verdad usan 1 y 0, con las filas en orden binario ascendente. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) Una fórmula tiene 6 variables. ¿Cuántas filas tendría su tabla de verdad, y por qué eso hace útil el enfoque axiomático?
- (b) Nombre la ley y, si tiene dos formas, la columna ($\land$ o $\lor$) que justifican cada equivalencia: $(a \land a) \land b \equiv a \land b$; $\neg(\neg(c \lor d)) \equiv c \lor d$; $(e \lor f) \lor V \equiv V$; $(m \land n) \land V \equiv m \land n$.
- (c) Un compañero razona: «$\lor$ es una suma, así que $V \lor V$ da 2». ¿Cuánto vale $V \lor V$ y qué ley lo justifica?
- (d) Factorice $(p \land q) \lor (p \land r)$ y diga qué ley usó y en qué sentido.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $2^6 = 64$ filas. Una cadena de leyes no depende del número de filas.

(b) Idempotencia para el $\land$ (con $P = a$); Doble negación (con $P = c \lor d$); Dominación para el $\lor$ (con $P = e \lor f$); Identidad para el $\land$ (con $P = m \land n$). La tercera no es Idempotencia: el bloque no se repite, se junta con $V$.

(c) $V \lor V \equiv V$. Vale la Idempotencia para el $\lor$ con $P = V$, y también la Dominación para el $\lor$ con $P = V$. La analogía con la suma se rompe justo ahí: $1 + 1 = 2$.

(d) $p \land (q \lor r)$, por la Distributividad para el $\land$ leída de derecha a izquierda (D→I): es factorizar.

*Si falló (a): 1.4, Parte I. Si falló (b) o (d): 1.4, Parte II. Si falló (c): 1.4, Parte III (Duda frecuente) y Parte II.*

</details>

---

## Serie 1 — Repeticiones básicas

**Ítem 2**

Reescriba cada expresión aplicando **una sola ley** de la tabla y nombre la ley (en (b), una ley más).

- (a) $x \rightarrow y$, sin la flecha.
- (b) El contrarrecíproco de $u \rightarrow \neg v$; después, quite la doble negación.
- (c) $g \leftrightarrow h$, con dos condicionales.
- (d) $k \land (k \lor p)$, lo más corta posible.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\neg x \lor y$, por la Implicación.

(b) Contrarrecíproco con $P = u$ y $Q = \neg v$: $\neg(\neg v) \rightarrow \neg u$; por la Doble negación, $v \rightarrow \neg u$.

(c) $(g \rightarrow h) \land (h \rightarrow g)$, por la Equivalencia.

(d) $k$, por la Absorción para el $\land$ con $P = k$ y $Q = p$: el bloque de fuera, $k$, aparece idéntico dentro del paréntesis.

*Si falló: 1.4, Parte II.*

</details>

**Ítem 3**

Simplifique cada expresión con el formato afirmación–razón.

- (a) $\neg r \lor (r \land s)$
- (b) $\neg(e \lor f) \lor e$

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\neg r \lor s$ (que equivale a $r \rightarrow s$). Ruta: Distributividad para el $\lor$, $(\neg r \lor r) \land (\neg r \lor s)$; Complemento para el $\lor$, $V \land (\neg r \lor s)$; Identidad para el $\land$. No es Absorción: el bloque de fuera, $\neg r$, no aparece idéntico dentro.

(b) $e \lor \neg f$. Ruta: De Morgan para el $\lor$, $(\neg e \land \neg f) \lor e$; Distributividad para el $\lor$ (con el $e$ adelante), $(e \lor \neg e) \land (e \lor \neg f)$; Complemento para el $\lor$, $V \land (e \lor \neg f)$; Identidad para el $\land$.

*Si falló: 1.4, Parte IV; el formato, Parte III.*

</details>

---

## Serie 2 — Aplicación combinada

**Ítem 4**

Demuestre con el formato afirmación–razón que $(g \land \neg h) \rightarrow h \;\equiv\; g \rightarrow h$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(g \land \neg h) \rightarrow h$ | Lado izquierdo |
| 2 | $\neg(g \land \neg h) \lor h$ | Implicación en (1) |
| 3 | $(\neg g \lor \neg(\neg h)) \lor h$ | De Morgan para el $\land$ en (2) |
| 4 | $(\neg g \lor h) \lor h$ | Doble negación en (3) |
| 5 | $\neg g \lor (h \lor h)$ | Asociatividad para el $\lor$ (D→I) en (4) |
| 6 | $\neg g \lor h$ | Idempotencia para el $\lor$ en (5) |
| 7 | $g \rightarrow h$ | Implicación (D→I) en (6) |
{: .tabla-razon }

$\therefore\; (g \land \neg h) \rightarrow h \equiv g \rightarrow h$.

Si en el paso 3 escribió $\neg g \lor \neg h$, perdió una negación al sustituir.

*Si falló: 1.4, Parte IV.*

</details>

**Ítem 5**

- (a) Demuestre con el formato afirmación–razón que $(i \land j) \rightarrow i$ es una tautología.
- (b) Clasifique $\neg(p \rightarrow q) \land q$ (tautología, contradicción o contingencia) con una cadena de leyes.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) La cadena termina en $V$: es una **tautología**. Ruta: Implicación, $\neg(i \land j) \lor i$; De Morgan para el $\land$, $(\neg i \lor \neg j) \lor i$; Conmutatividad y Asociatividad para el $\lor$, $\neg j \lor (\neg i \lor i)$; Complemento para el $\lor$, $\neg j \lor V$; Dominación para el $\lor$, $V$.

(b) La cadena termina en $F$: es una **contradicción**. Ruta: Implicación, $\neg(\neg p \lor q) \land q$; De Morgan para el $\lor$ y Doble negación, $(p \land \neg q) \land q$; Asociatividad para el $\land$ (D→I), $p \land (\neg q \land q)$; Complemento para el $\land$, $p \land F$; Dominación para el $\land$, $F$.

*Si falló (a): 1.4, Parte V. Si falló (b): 1.4, Parte VI.*

</details>

**Ítem 6**

- (a) Un compañero escribe $\neg(a \rightarrow b) \equiv \neg b \rightarrow \neg a$. Refútelo con una fila testigo y escriba la negación correcta, sin flechas.
- (b) ¿Es $(q \land (p \rightarrow q)) \rightarrow p$ una tautología? Simplifíquela y justifique su clasificación.
- (c) Otro compañero simplifica una fórmula hasta $p \lor \neg q$ y escribe: «No llegué a $V$; entonces es una contradicción». ¿Qué está mal, y qué hace falta para clasificarla?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con $a = 0$, $b = 0$: $\neg(a \rightarrow b) = 0$ y $\neg b \rightarrow \neg a = 1$. Esa fila basta para refutarla (difieren en las cuatro: $\neg b \rightarrow \neg a$ equivale a $a \rightarrow b$). La negación correcta es $a \land \neg b$: Implicación, De Morgan para el $\lor$ y Doble negación.

(b) No. Con la Implicación dentro del paréntesis queda $(q \land (\neg p \lor q)) \rightarrow p$, y la Absorción para el $\land$ reduce $q \land (\neg p \lor q)$ a $q$: la fórmula equivale a $q \rightarrow p$, es decir, $\neg q \lor p$. Es una **contingencia**, con dos testigos: $p = 0$, $q = 1$ da 0, y $p = 1$, $q = 1$ da 1.

(c) No llegar a $V$ solo dice que no se demostró una tautología. Demostrar una contradicción con leyes exige llegar a $F$. Como $p \lor \neg q$ ya no se reduce, se clasifica con dos testigos: $p = 0$, $q = 1$ da 0 y $p = 1$, $q = 0$ da 1. Es una **contingencia**.

*Si falló: 1.4, Parte VI.*

</details>

---

## Serie 3 — Entrenamiento cruzado

**Ítem 7**

Sea $p$: «el sensor detecta movimiento» y $q$: «se activa la luz exterior». Se sabe que $p$ es condición suficiente para $q$.

- (a) Escriba el condicional que expresa esa información.
- (b) Escriba su contrarrecíproco, en símbolos y en palabras.
- (c) ¿Es el inverso, $\neg p \rightarrow \neg q$, equivalente al condicional de (a)? Si no lo es, dé una fila testigo.
- (d) Demuestre con **una sola** ley de la tabla, diciendo qué sustitución usa, que el inverso $\neg p \rightarrow \neg q$ equivale al recíproco $q \rightarrow p$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $p \rightarrow q$.

(b) $\neg q \rightarrow \neg p$: «Si la luz exterior no se activa, entonces el sensor no detecta movimiento».

(c) No. Con $p = 0$, $q = 1$: $p \rightarrow q = 1$ y $\neg p \rightarrow \neg q = 0$.

(d) El Contrarrecíproco con $P = q$ y $Q = p$ dice $q \rightarrow p \equiv \neg p \rightarrow \neg q$. Leído de derecha a izquierda (D→I), da $\neg p \rightarrow \neg q \equiv q \rightarrow p$, en un solo paso.

*Si falló (a): 1.3, Parte IV. Si falló (b) o (c): 1.3, Parte III. Si falló (d): 1.4, Parte II (la sustitución).*

</details>

**Ítem 8**

«El robot no avanza si la batería está baja o el sensor de obstáculos detecta algo.» Use $w$: «la batería está baja», $x$: «el sensor de obstáculos detecta algo» y $t$: «el robot avanza».

- (a) Traduzca la frase a una fórmula.
- (b) Exprésela sin $\rightarrow$ y con las negaciones solo sobre letras.
- (c) Escriba su contrarrecíproco y reescríbalo con las leyes hasta que las negaciones queden solo sobre letras. ¿Qué dice, en palabras?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $(w \lor x) \rightarrow \neg t$: «$q$ si $p$» es $p \rightarrow q$, y aquí lo que sigue al «si» es $w \lor x$.

(b) $(\neg w \land \neg x) \lor \neg t$: Implicación, $\neg(w \lor x) \lor \neg t$, y De Morgan para el $\lor$.

(c) Contrarrecíproco: $\neg(\neg t) \rightarrow \neg(w \lor x)$; Doble negación, $t \rightarrow \neg(w \lor x)$; De Morgan para el $\lor$, $t \rightarrow (\neg w \land \neg x)$. En palabras: «Si el robot avanza, la batería no está baja y el sensor no detecta nada». Son dos condiciones necesarias para que avance, reunidas en un solo condicional.

*Si falló (a): 1.1, Parte I. Si falló (b): 1.4, Parte IV. Si falló (c): 1.3, Parte III, y 1.4, Parte IV.*

</details>

---

## Reto Final — La Isla de los Caballeros y los Bribones

**La isla.** En una isla viven dos tipos de habitantes: los **caballeros**, que siempre dicen la verdad, y los **bribones**, que siempre mienten. Es un escenario de lógica recreativa, aparte del Broche de Zafiro, que popularizó el lógico Raymond Smullyan (ver las Referencias de la lección). Cada declaración se resuelve con las leyes de la tabla de identidades, sin tabla de verdad. Si $x$ es «X es caballero» y $S$ es lo que X declaró, la condición es $x \leftrightarrow S$: lo que X dice es verdad exactamente cuando X es caballero.

**Ítem 9**

- (a) En un cruce de caminos se encuentran dos habitantes, A y B. A declara: «B es un bribón, o yo soy un bribón». Con $a$: «A es caballero» y $b$: «B es caballero», plantee la condición $a \leftrightarrow S$ y simplifíquela con las leyes hasta saber quién es caballero y quién es bribón.
- (b) Un tercer habitante, C, declara: «Yo soy un bribón». Plantee la condición $c \leftrightarrow S$ y simplifíquela. ¿Qué revela el resultado?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) La condición $a \leftrightarrow (\neg b \lor \neg a)$ se simplifica a $a \land \neg b$: **A es caballero y B es bribón.** Ruta: la Equivalencia da dos condicionales; $a \rightarrow (\neg b \lor \neg a)$ queda $\neg a \lor \neg b$ (Implicación, Asociatividad, Idempotencia) y $(\neg b \lor \neg a) \rightarrow a$ queda $a$ (Implicación, De Morgan, Doble negación, Absorción). Luego $(\neg a \lor \neg b) \land a$ se expande (Distributividad), $a \land \neg a$ da $F$ (Complemento) y la Identidad deja $a \land \neg b$.

(b) La condición $c \leftrightarrow \neg c$ se simplifica a $F$: es una **contradicción**. Con la Equivalencia y la Implicación queda $(\neg c \lor \neg c) \land (\neg(\neg c) \lor c)$, que la Idempotencia y la Doble negación reducen a $\neg c \land c$, y el Complemento, a $F$. Ningún habitante, caballero o bribón, puede hacer esa declaración.

*Si falló: 1.4, Parte II (la Equivalencia), Parte IV (simplificar) y Parte VI.*

</details>

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (nombrar leyes y columnas) | 1: ___ de 1 | |
| Serie 1 (reescribir y simplificar) | 2, 3: ___ de 2 | |
| Serie 2 (demostrar, clasificar y refutar) | 4, 5, 6: ___ de 3 | |
| Serie 3 (combinar con las lecciones 1.1 y 1.3) | 7, 8: ___ de 2 | |
| Reto Final (modelar y simplificar) | 9: ___ de 1 | |

> **Cómo leer esta tabla.** El dato más importante no es el conteo de aciertos, sino el cruce entre confianza declarada y resultado real. Preste especial atención a:
>
> - **Confianza alta + respuesta incorrecta**: es la señal más importante de esta autoevaluación. Indica un vacío conceptual que usted no percibía como tal. Repase la parte indicada en la respuesta antes de seguir.
> - **Confianza baja + respuesta correcta**: indica que acertó sin estar seguro de por qué; con práctica, debería ganar seguridad ahí.
> - Si varios ítems de confianza alta e incorrectos se concentraron en una sola serie, priorice repasar esa serie antes del parcial.

---

## Hoja de fórmulas y conceptos clave

**Leyes con dos formas**: las nueve de la tabla de la Parte II, con su columna $\land$ y su columna $\lor$. Las más usadas para cerrar: Identidad ($P \land V \equiv P$, $P \lor F \equiv P$), Dominación ($P \land F \equiv F$, $P \lor V \equiv V$) y Complemento ($P \land \neg P \equiv F$, $P \lor \neg P \equiv V$).

**Leyes con una forma**: Doble negación, $\neg(\neg P) \equiv P$; Implicación, $P \rightarrow Q \equiv \neg P \lor Q$; Contrarrecíproco, $P \rightarrow Q \equiv \neg Q \rightarrow \neg P$; Equivalencia, $P \leftrightarrow Q \equiv (P \rightarrow Q) \land (Q \rightarrow P)$.

**Formato afirmación–razón**: una ley por fila; la razón dice la ley, su columna y el paso, y «(D→I)» si se lee de derecha a izquierda. La Conmutatividad y la Asociatividad del $\land$ y del $\lor$ pueden quedar implícitas; sobre $\rightarrow$, nunca.

**Clasificar**: si la cadena llega a $V$, tautología; si llega a $F$, contradicción; si no llega a ninguna de las dos, la cadena no decide: es contingencia exactamente cuando hay dos filas testigo (una da 1 y otra da 0). Una sola fila testigo refuta una equivalencia. La negación de un condicional: $\neg(P \rightarrow Q) \equiv P \land \neg Q$.

**Complemento — de las lecciones 1.1 y 1.3 (para la Serie 3):** «$q$ si $p$» y «$p$ es suficiente para $q$» se escriben $p \rightarrow q$. Original $p \rightarrow q$ $\equiv$ contrarrecíproco $\neg q \rightarrow \neg p$; recíproco $q \rightarrow p$ $\equiv$ inverso $\neg p \rightarrow \neg q$.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
