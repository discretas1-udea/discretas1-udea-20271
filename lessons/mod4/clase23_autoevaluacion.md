---
layout: default
title: Autoevaluación 23 - 4.2 Circuitos lógicos
parent: 4.2 Circuitos lógicos
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Circuitos lógicos
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 4: Álgebra de Boole
{: .no_toc }

*Complemento de práctica de: [4.2 Circuitos lógicos]({{ '/lessons/mod4/clase23/' | relative_url }})*

Salvo el Calentamiento, que repasa las tablas de las siete compuertas de las Partes III y IV, ningún ítem repite los ejemplos de la lección: los circuitos se describen con palabras y son distintos, aunque ejerciten los mismos procedimientos. Dibuje cada circuito antes de leerlo, nombre la salida de cada compuerta y compruebe cada expresión con una fila, como en la lección. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

Escriba la salida de cada compuerta con las entradas indicadas.

- (a) La NOT, con $A = 1$.
- (b) La AND y la OR, con $A = 1$ y $B = 0$.
- (c) La NAND, con $A = 1$ y $B = 0$, y la NOR, con $A = 0$ y $B = 1$.
- (d) La XOR y la XNOR, con $A = 1$ y $B = 1$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $A' = 0$.

(b) AND: $1 \cdot 0 = 0$. OR: $1 + 0 = 1$.

(c) NAND: $(1 \cdot 0)' = 0' = 1$. NOR: $(0 + 1)' = 1' = 0$.

(d) XOR: 0, porque las entradas son iguales (la OR daría 1). XNOR: 1, por la misma razón.

*Si falló: 4.2, Parte III (las tablas de NOT, AND y OR) y Parte IV (la tabla de las cuatro compuertas).*

</details>

---

## Serie 1 — Interruptores y notaciones

**Ítem 2**

Dos interruptores, $P$ y $Q$, están en serie entre sí, y ese par está en paralelo con un tercero, $R$. Un foco $L$ se enciende cuando la corriente pasa.

- (a) Escriba la expresión de $L$ en lógica proposicional y en notación de Boole.
- (b) ¿Se enciende el foco con $P = 1$, $Q = 0$ y $R = 0$?
- (c) ¿Con cuántas de las ocho combinaciones se enciende?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) La corriente pasa por $P$ y $Q$, uno después del otro, o por $R$: $L = (P \land Q) \lor R$, o $L = PQ + R$.

(b) No: $PQ = 1 \cdot 0 = 0$ y $R = 0$, así que $L = 0 + 0 = 0$. La corriente se detiene en $Q$ y el camino de $R$ está abierto.

(c) Con cinco: las cuatro que tienen $R = 1$, y además $1\ 1\ 0$.

*Si falló: 4.2, Parte I (en serie y en paralelo) y Parte III (la notación de Boole).*

</details>

**Ítem 3**

- (a) Escriba $\neg P \lor (Q \land \neg R)$ en notación de Boole.
- (b) Escriba $(P \oplus Q)'$ en lógica proposicional, con un solo conectivo.
- (c) En notación de Boole, calcule $1 + 1 \cdot 0$ y $(1 + 1)'$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $P' + QR'$.

(b) $(P \oplus Q)'$ es la XNOR, que vale 1 cuando $P$ y $Q$ son iguales: $P \leftrightarrow Q$.

(c) $1 + 1 \cdot 0 = 1 + 0 = 1$. Y $(1 + 1)' = 1' = 0$, porque en la notación de Boole $1 + 1 = 1$: el $+$ es la disyunción, no la suma de números.

*Si falló (a) o (c): 4.2, Parte III (la tabla de las dos notaciones y el Error común). Si falló (b): 4.2, Parte IV.*

</details>

---

## Serie 2 — Leer un circuito

**Ítem 4**

$P$ y $Q$ entran a una NAND; la salida de la NAND y $R$ entran a una XOR, cuya salida es $S$.

- (a) Escriba la expresión de $S$.
- (b) Escriba la tabla de entrada y salida de $S$, en orden ascendente.
- (c) ¿Cuánto vale $S$ con $P = 1$, $Q = 1$ y $R = 0$? Compruébelo sobre el circuito.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $O_1 = (PQ)'$ y $S = (PQ)' \oplus R$.

(b)

| $P$ | $Q$ | $R$ | $(PQ)'$ | $S$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

(c) La NAND recibe $1$ y $1$ y da $0$; la XOR recibe $0$ y $R = 0$, que son iguales, y da $0$. $S = 0$, como en la fila $1\ 1\ 0$ de la tabla.

*Si falló: 4.2, Parte V (la Estrategia) y Parte IV (la NAND y la XOR).*

</details>

**Ítem 5**

La señal $P$ se bifurca en una soldadura: llega a una NOT y a una AND. La salida de la NOT entra a una OR junto con $Q$; la salida de la OR entra a la misma AND. La salida de la AND es $T$.

- (a) Nombre la salida de cada compuerta y escriba la expresión de $T$.
- (b) Escriba la tabla de $T$.
- (c) ¿Qué compuerta sola tiene la misma tabla?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $O_1 = P'$, $O_2 = O_1 + Q = P' + Q$ y $T = P \cdot O_2 = P(P' + Q)$.

(b)

| $P$ | $Q$ | $P'$ | $P' + Q$ | $T$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 |
{: .tabla-verdad }

(c) $T$ vale 1 solo con $P = 1$ y $Q = 1$: es la tabla de la AND de $P$ y $Q$. El circuito de tres compuertas hace lo mismo que una sola AND.

*Si falló: 4.2, Parte VI (la soldadura y la Estrategia del circuito a la expresión).*

</details>

---

## Serie 3 — Construir un circuito

**Ítem 6**

- (a) Describa el circuito de $F = (P + Q')' + PR$: qué compuertas necesita y cómo se conectan. ¿Alguna entrada necesita una soldadura?
- (b) Calcule $F$ con $P = 0$, $Q = 1$ y $R = 1$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) De los paréntesis hacia afuera: una NOT da $Q'$; una OR une $P$ con $Q'$; una segunda NOT niega esa salida, $(P + Q')'$. Una AND da $PR$. Una OR final une $(P + Q')'$ con $PR$. La entrada $P$ llega a la primera OR y a la AND, así que se bifurca en una soldadura. Una NOR hace lo mismo que la OR seguida de la NOT: también vale una sola NOR para $(P + Q')'$.

(b) $Q' = 0$, $P + Q' = 0 + 0 = 0$ y $(P + Q')' = 1$; $PR = 0 \cdot 1 = 0$. Entonces $F = 1 + 0 = 1$.

*Si falló: 4.2, Parte VII (del circuito de una expresión, Ejemplos 4a y 4b) y Parte VI (la soldadura).*

</details>

**Ítem 7**

Una caja negra con entradas $P$, $Q$ y $R$ da $S = 1$ exactamente en las filas $0\ 0\ 1$, $0\ 1\ 0$ y $1\ 1\ 1$, y $S = 0$ en las demás.

- (a) Escriba la suma de mintérminos de $S$.
- (b) Diga qué compuertas necesita su circuito.
- (c) Compruebe la expresión en la fila $0\ 1\ 1$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Cada variable que vale 0 en la fila va negada: $0\ 0\ 1 \to P'Q'R$, $0\ 1\ 0 \to P'QR'$ y $1\ 1\ 1 \to PQR$. Entonces $S = P'Q'R + P'QR' + PQR$.

(b) Una NOT para cada variable, porque $P$, $Q$ y $R$ aparecen negadas en algún mintérmino (tres NOT); tres AND de tres entradas, una por mintérmino; y una OR de tres entradas.

(c) Con $P = 0$, $Q = 1$ y $R = 1$: $P'Q'R = 1 \cdot 0 \cdot 1 = 0$, $P'QR' = 1 \cdot 1 \cdot 0 = 0$ y $PQR = 0 \cdot 1 \cdot 1 = 0$. $S = 0$, como dice la tabla.

*Si falló: 4.2, Parte VII (la definición de mintérmino y la Estrategia de la tabla al circuito).*

</details>

---

## Serie 4 — Encontrar y reparar

**Ítem 8**

Cada estudiante cometió un error. Encuéntrelo, corríjalo y dé una fila en la que su respuesta y la correcta den valores distintos.

- (a) En el circuito «$P$ y $Q$ entran a una AND; su salida pasa por una NOT; la salida de la NOT y $R$ entran a una OR», un estudiante escribe $P'Q + R$.
- (b) Otro escribe el mintérmino de la fila $1\ 0\ 1$ como $P'QR'$.
- (c) Un tercero dice que una XOR con $A = 1$ y $B = 1$ da 1, «porque basta que una entrada valga 1».
- (d) En el circuito «$P$ y $Q$ entran a una OR; su salida y $R$ entran a una AND», un cuarto escribe $PQR$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Negó solo la primera variable. La NOT recibe la salida de la AND y niega todo: $(PQ)' + R$. Con $P = 0$, $Q = 0$ y $R = 0$: $(PQ)' + R = 1 + 0 = 1$, mientras que $P'Q + R = 1 \cdot 0 + 0 = 0$.

(b) Invirtió las negaciones: en la fila $1\ 0\ 1$, $P$ y $R$ valen 1 y van sin negar, y $Q$ vale 0 y va negada: $PQ'R$. En esa misma fila, $PQ'R = 1$ y $P'QR' = 0 \cdot 0 \cdot 0 = 0$.

(c) Esa es la regla de la OR. La XOR vale 1 cuando exactamente una entrada vale 1: con $A = 1$ y $B = 1$ da 0. La fila que los separa es la misma, $1\ 1$, donde la OR da 1.

(d) Leyó la OR como una AND. La OR da $P + Q$, y la AND, $(P + Q)R$. Con $P = 1$, $Q = 0$ y $R = 1$: $(P + Q)R = 1 \cdot 1 = 1$, mientras que $PQR = 1 \cdot 0 \cdot 1 = 0$.

*Si falló (a): 4.2, Parte V (el Error común). Si falló (b): 4.2, Parte VII (la definición de mintérmino). Si falló (c): 4.2, Parte IV (el Error común). Si falló (d): 4.2, Parte VI (el Error común).*

</details>

---

## Serie 5 — Modelar

**Ítem 9**

La planta del Expediente pide una alarma nueva con tres sensores: $x$ (temperatura alta), $y$ (presión alta) y $z$ (puerta abierta). La alarma $a$ debe sonar cuando la temperatura y la presión están altas a la vez, o cuando la puerta está abierta y la temperatura no está alta.

- (a) Escriba la expresión de $a$ en notación de Boole.
- (b) Escriba su tabla de entrada y salida.
- (c) Diga qué compuertas necesita el circuito y qué entrada se bifurca.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) «La temperatura y la presión altas» es $xy$; «la puerta abierta y la temperatura no alta» es $x'z$; «o» une las dos: $a = xy + x'z$.

(b)

| $x$ | $y$ | $z$ | $a$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |
{: .tabla-verdad }

(c) Una NOT para $x$, una AND para $xy$, otra AND para $x'z$ y una OR que las une. La entrada $x$ llega a la primera AND y a la NOT, así que se bifurca en una soldadura.

*Si falló (a): 4.2, Parte III (la notación de Boole). Si falló (b): 4.2, Partes III y V. Si falló (c): 4.2, Partes VI y VII.*

</details>

---

## Reto Final — Todo con NAND

**Ítem 10**

La Duda frecuente de la Parte IV dice que la NAND sola alcanza para construir las demás compuertas.

- (a) Las dos entradas de una NAND se unen con una soldadura, y las dos reciben la misma señal, $A$. ¿Qué compuerta es? Justifique con su tabla.
- (b) Con dos NAND, construya una AND de $A$ y $B$. Justifique con la tabla.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Las dos entradas valen $A$, así que la salida es $(A \cdot A)'$. Con $A = 0$: $(0 \cdot 0)' = 0' = 1$. Con $A = 1$: $(1 \cdot 1)' = 1' = 0$. La salida es $A'$: es una NOT.

(b) La primera NAND recibe $A$ y $B$ y da $(AB)'$. La segunda NAND tiene sus dos entradas unidas, como en (a), y recibe $(AB)'$: es una NOT, así que da $\big((AB)'\big)' = AB$.

| $A$ | $B$ | $(AB)'$ | Salida |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
{: .tabla-verdad }

La última columna es la de la AND.

*Si falló: 4.2, Parte IV (la NAND y la Duda frecuente) y Parte VI (la soldadura).*

</details>

---

## Cierre — Autodiagnóstico

Compare cada respuesta escrita con la revelada y anote cuántos ítems de cada serie resolvió bien. Marque también si falló alguno en el que había declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---|:---:|
| Calentamiento (las tablas de las siete compuertas) | 1: ___ de 1 | |
| Serie 1 (relacionar interruptores, compuertas y las dos notaciones) | 2, 3: ___ de 2 | |
| Serie 2 (obtener la tabla y la expresión de un circuito) | 4, 5: ___ de 2 | |
| Serie 3 (construir el circuito de una expresión y de una tabla) | 6, 7: ___ de 2 | |
| Serie 4 (encontrar y reparar el alcance de la NOT, un mintérmino, la XOR y la OR) | 8: ___ de 1 | |
| Serie 5 (modelar una alarma) | 9: ___ de 1 | |
| Reto Final (todo con NAND) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en el alcance de una NOT o en la forma de una compuerta.

---

## Hoja de fórmulas y conceptos clave

*Referencia compacta. Extiende el Resumen de bolsillo de la 4.2 con lo que usan los ítems.*

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Interruptores | En serie, $\land$; en paralelo, $\lor$ | Cerrado = 1, abierto = 0 |
| NOT, AND, OR | $A'$, $AB$, $A + B$ | En la notación de Boole, $1 + 1 = 1$ |
| NAND, NOR | $(AB)'$, $(A + B)'$ | La NAND vale 0 exactamente en $1\ 1$; la NOR vale 1 exactamente en $0\ 0$ |
| XOR, XNOR | $A \oplus B$, $(A \oplus B)'$ | La XOR da 0 en $1\ 1$; la OR da 1 |
| Evaluar un circuito | De izquierda a derecha, con la tabla de cada compuerta | Una NOT niega todo lo que le entra |
| Soldadura | Un punto une los cables | Un cruce sin punto no conecta |
| Del circuito a la expresión | Nombrar $O_1, O_2, \dots$ y sustituir hacia atrás | Comprobar con una fila evaluada sobre el circuito |
| Mintérmino | El producto de todas las variables de una fila | La variable que vale 0 va negada; la que vale 1, sin negar |
| Suma de mintérminos | Sumar los mintérminos de las filas con salida 1 | Una AND por fila y una OR que las une |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
