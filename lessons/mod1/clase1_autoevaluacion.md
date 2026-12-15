---
layout: default
title: Autoevaluación 01 - 1.1 Proposiciones, lenguaje formal y jerarquía de operadores
parent: 1.1 Proposiciones, lenguaje formal y jerarquía de operadores
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Autoevaluación — Lección 1.1
{: .no_toc }
### Proposiciones, traducción, axiomas de verdad, jerarquía y deducción
{: .no_toc }
*Matemáticas Discretas 1 · Universidad de Antioquia · Ingeniería de Sistemas*

⬅️ Basado en [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }})

---

Este bloque es práctica nueva: los ítems no repiten los ejemplos resueltos ni los ejercicios propuestos de la lección. Varios están construidos alrededor de sus **errores comunes**: si cae en uno, vuelva a la parte indicada en la respuesta.

Intente cada ítem a mano por completo, anote su resultado y qué tan seguro está (alto, medio o bajo), y solo entonces abra la respuesta. Al final, la tabla de autodiagnóstico le pide los ítems que falló con confianza alta: son los que más conviene repasar.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Primera parte — Proposiciones, traducción y los primeros cuatro operadores

*Objetivo: decidir si un enunciado es proposición y de qué tipo, traducir y evaluar con los primeros cuatro operadores (lección 1.1, Partes I y II).*

**Ítem 1**
Diga si cada enunciado es una proposición simple, una proposición compuesta o no es proposición, y justifique en una línea.

- (a) «¿Ya se cerró el pedido 4512?»
- (b) «$2x + 1 = 9$.»
- (c) «El pedido 4512 no está pagado.»
- (d) «Ana y Beto se casaron entre sí.»
- (e) «Ana y Beto son administradores.»
- (f) «Revise el pedido.»

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) No es proposición: es una pregunta. (b) No es proposición: es un enunciado abierto; su valor depende de $x$. (c) Compuesta: se forma con «el pedido 4512 está pagado» y el «no». (d) Simple: casarse entre sí es una relación entre los dos; «Ana se casó entre sí» no tiene sentido, así que la «y» no se reparte. (e) Compuesta: «Ana es administradora» y «Beto es administrador»; la «y» se reparte. (f) No es proposición: es una orden. *Si falló (a), (b) o (f): lección 1.1, Parte I, la definición de proposición y la Duda frecuente. Si falló (c): lección 1.1, Parte I, la definición de proposición compuesta. Si falló (d) o (e): lección 1.1, Parte I, el Error común de las «y».*

</details>

**Ítem 2**
Sean $p$: «el pago fue aprobado» y $q$: «el pedido está en bodega». Traduzca:

- (a) «El pago fue aprobado, pero el pedido no está en bodega.»
- (b) «Ni el pago fue aprobado ni el pedido está en bodega.»
- (c) «El pago fue aprobado o el pedido está en bodega.»
- (d) «El pago fue aprobado o el pedido está en bodega, pero no ambas cosas.»

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $p \land \neg q$. (b) $\neg p \land \neg q$; también es correcta $\neg (p \lor q)$, que da el mismo valor en las cuatro combinaciones. $\neg (p \land q)$ es incorrecta: con $p = V$, $q = F$ es verdadera, y la frase es falsa porque el pago sí fue aprobado. (c) $p \lor q$. (d) $p \oplus q$; también es correcta $(p \lor q) \land \neg (p \land q)$. *Si falló (a) o (b): lección 1.1, Parte I, el ejemplo de «pero» y «ni… ni». Si falló (c) o (d): lección 1.1, Parte II, el ejemplo de «o» frente a «o…, pero no ambos».*

</details>

**Ítem 3**
Con $p = V$, $q = F$ y $r = V$, halle el valor de (a) $\neg p \lor q$; (b) $q \oplus \neg r$; (c) $p \land \neg q$. (d) Escriba en español la negación de «El pedido es urgente».

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\neg p \lor q = F \lor F = F$. (b) $q \oplus \neg r = F \oplus F = F$: las dos partes tienen el mismo valor. (c) $p \land \neg q = V \land V = V$. (d) «El pedido no es urgente»; también «No es cierto que el pedido es urgente». *Si falló (a), (b) o (c): lección 1.1, Parte II, los axiomas de verdad y la regla de la negación, que se aplica solo a lo que tiene a su derecha. Si falló (d): lección 1.1, Parte II, el Error común de negar con un contrario.*

</details>

---

## Segunda parte — Condicional y bicondicional

*Objetivo: traducir y evaluar con $\to$ y $\leftrightarrow$, y deducir qué afirma una regla con «si» y con «si y solo si» (lección 1.1, Partes I a III).*

**Ítem 4**
Sean $r$: «el pedido se envía», $p$: «el pago fue aprobado» y $q$: «el pedido está en bodega». Traduzca:

- (a) «El pedido se envía solo si el pago fue aprobado.»
- (b) «El pedido se envía si tanto el pago fue aprobado como el pedido está en bodega.»
- (c) «El pedido se envía si y solo si el pago fue aprobado.»
- (d) «Como el pago fue rechazado, el pedido se canceló.» Diga si es simple o compuesta, tradúzcala con $x$: «el pago fue rechazado» y $c$: «el pedido se canceló», y halle su valor si las dos partes son falsas. ¿Qué valor daría $x \to c$?

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $r \to p$: «solo si» presenta el consecuente, lo necesario para enviar. (b) $(p \land q) \to r$. (c) $r \leftrightarrow p$. (d) Compuesta: $x \land c$, porque «como» afirma las dos partes. Con $x = F$ y $c = F$, $x \land c = F$; en cambio, $x \to c = F \to F = V$. Las dos traducciones dan valores distintos, y la correcta es la conjunción. *Si falló (a): lección 1.1, Parte III, el Error común de leer el condicional al revés. Si falló (b): lección 1.1, Parte III, el ejemplo de «si» frente a «si y solo si». Si falló (c): lección 1.1, Parte III, la definición de bicondicional. Si falló (d): lección 1.1, Parte III, el Error común de traducir «como» por $\to$.*

</details>

**Ítem 5**
La tienda tiene esta regla: «Se aplica un descuento si el cliente es frecuente y el pedido supera el mínimo». Sean $c$: «el cliente es frecuente», $m$: «el pedido supera el mínimo» y $d$: «se aplica un descuento».

- (a) Formalice la regla.
- (b) La regla se cumple; el cliente es frecuente y su pedido no supera el mínimo. ¿Se aplicó el descuento?
- (c) La regla se cumple; el cliente es frecuente y su pedido supera el mínimo. ¿Se aplicó el descuento?
- (d) Si la regla dijera «si y solo si», ¿qué respondería en (b)?

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $(c \land m) \to d$. (b) *No se puede saber.* La condición vale $V \land F = F$, y $F \to d$ es verdadera con $d = V$ y con $d = F$. (c) Sí: la condición vale $V \land V = V$, y $V \to d$ solo es verdadera con $d = V$. (d) No se aplicó: $d \leftrightarrow F$ solo se cumple con $d = F$. *Si falló (b): lección 1.1, Parte III, el ejemplo de «si» frente a «si y solo si», y la Duda frecuente del antecedente falso. Si falló (c) o (d): lección 1.1, Parte III, la definición de condicional y bicondicional.*

</details>

**Ítem 6**
Con $p = F$, $q = V$ y $r = F$, halle el valor de (a) $p \to r$; (b) $q \to p$; (c) $p \leftrightarrow r$; (d) $q \leftrightarrow r$.

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $F \to F = V$: el antecedente es falso. (b) $V \to F = F$: es el único caso en que el condicional es falso. (c) $F \leftrightarrow F = V$: mismo valor. (d) $V \leftrightarrow F = F$. *Si falló alguno: lección 1.1, Parte III, las tablas de $\to$ y $\leftrightarrow$.*

</details>

**Ítem 7**
Diga si cada afirmación es correcta según la notación del curso, y corrija las que no lo sean.

- (a) «Como $p \land q$ es verdadera con $p = V$ y $q = V$, se escribe $p \land q \equiv V$.»
- (b) «$p \leftrightarrow q$ es una proposición compuesta que puede ser verdadera o falsa, según los valores de $p$ y $q$.»
- (c) «Como $p \leftrightarrow q$ es verdadera con $p = F$ y $q = F$, entonces $p \equiv q$.»

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Incorrecta. $\equiv$ dice que dos fórmulas tienen el mismo valor en todas las combinaciones, y con $p = F$ la conjunción es falsa. Se escribe «$p \land q$ es verdadera con esos valores» o $V \land V = V$. (b) Correcta. (c) Incorrecta. Que $p \leftrightarrow q$ sea verdadera con unos valores no dice nada de los demás: con $p = V$ y $q = F$ es falsa, así que $p$ y $q$ no tienen el mismo valor en todas las combinaciones. *Si falló alguno: lección 1.1, Parte III, la Duda frecuente sobre $\leftrightarrow$ y $\equiv$.*

</details>

---

## Tercera parte — Jerarquía, evaluación y deducción

*Objetivo: agrupar y evaluar con la convención del curso, deducir lo determinado y lo indeterminado, y juzgar justificaciones (lección 1.1, Partes I a IV).*

**Ítem 8**
Ponga todos los paréntesis que dicta la jerarquía del curso en $p \lor q \oplus r \to s \to t$, y halle su valor con $p = V$, $q = V$, $r = V$, $s = V$ y $t = F$.

<details markdown="1">
<summary>Ver respuesta final</summary>

$((p \lor q) \oplus r) \to (s \to t)$. Primero $\lor$, luego $\oplus$, y los dos $\to$ se agrupan de derecha a izquierda. Valor: $(V \lor V) \oplus V = V \oplus V = F$, y $s \to t = V \to F = F$; el total es $F \to F = V$. Dos errores dan F: agrupar los $\to$ de izquierda a derecha, $(F \to V) \to F = V \to F = F$, y poner $\oplus$ antes que $\lor$, como hace Python, $(V \lor (V \oplus V)) \to F = V \to F = F$. *Si falló: lección 1.1, Parte IV, la tabla de prioridad y el Error común de agrupar el condicional de izquierda a derecha.*

</details>

**Ítem 9**
Se sabe que $\neg p \lor q$ es falsa y que $r \to p$ es verdadera.

- (a) Halle $p$, $q$ y $r$; si alguno queda indeterminado, dé dos testigos.
- (b) ¿Qué valor tiene $q \to r$?
- (c) ¿Qué valor tiene $r \lor q$?
- (d) ¿Qué valor tiene $r \land q$?

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\neg p \lor q = F$ obliga a $\neg p = F$ y $q = F$: $p = V$ y $q = F$. Entonces $r \to p = r \to V$, que es verdadera con $r = V$ y con $r = F$: $r$ *queda indeterminado*. Testigos: $(p, q, r) = (V, F, V)$ y $(V, F, F)$ cumplen los dos datos. (b) $q \to r = F \to r = V$, con cualquier $r$: está determinado aunque $r$ no lo esté. (c) $r \lor q = r \lor F$, que vale lo mismo que $r$: *no se puede saber*. (d) $r \land q = r \land F = F$, con cualquier $r$. *Si falló (a) o (c): lección 1.1, Parte IV, el Error común de deducir de más. Si falló (b) o (d): lección 1.1, Parte IV, el ejemplo de deducir con un valor indeterminado.*

</details>

**Ítem 10**
Cuatro compañeros justificaron así. ¿Cuáles justificaciones son válidas?

- (a) «$p \to q$ es verdadera; por lo tanto, $p$ es verdadera.»
- (b) «$p \land q$ es falsa y $p$ es verdadera; por lo tanto, $q$ es falsa.»
- (c) «En la plataforma cada pedido tiene una de tres prioridades: alta, media o baja. Por eso, "el pedido tiene prioridad baja" es la negación de "el pedido tiene prioridad alta".»
- (d) «Una IA agrupó $p \lor q \oplus r$ como $p \lor (q \oplus r)$, porque en Python `^` va antes que `or`. Por eso, en el curso también se agrupa así.»

<details markdown="1">
<summary>Ver respuesta final</summary>

Solo **(b)** es válida. (a) Falla con $p = F$: $F \to q$ es verdadera con $q = V$ y con $q = F$, así que de tres combinaciones que hacen verdadera a $p \to q$, dos tienen $p = F$. (b) Si $q$ fuera verdadera, $p \land q = V \land V = V$, contra el dato. (c) Falla con un pedido de prioridad media: «baja» y «alta» son falsas las dos, y la negación de una proposición falsa tiene que ser verdadera. La negación es «el pedido no tiene prioridad alta». (d) Lo que dice de Python es cierto, pero no basta: el curso pone $\lor$ antes que $\oplus$, y $p \lor q \oplus r$ es $(p \lor q) \oplus r$. Las dos agrupaciones son fórmulas distintas: difieren con $(p, q, r) = (V, F, V)$ y con $(V, V, V)$. *Si falló (a): lección 1.1, Parte III. Si falló (b): lección 1.1, Parte II. Si falló (c): lección 1.1, Parte II, el Error común de negar con un contrario. Si falló (d): lección 1.1, Parte IV, la tabla de prioridad y la oración sobre Python del párrafo que la sigue.*

</details>

---

## Autodiagnóstico

| Objetivo | Ítems | ¿Falló con confianza alta? |
|:---|:---|:---|
| Decidir si un enunciado es proposición, simple o compuesta | 1, 4(d) | Vuelva a la Parte I antes de seguir, y a la III para «como» |
| Traducir con diccionario, conector principal y paréntesis | 2, 3(d), 4 | Vuelva a las Partes I, II y III |
| Evaluar con los axiomas, la jerarquía y la asociatividad | 3(a) a 3(c), 6, 7, 8 | Vuelva a las Partes II, III y IV |
| Deducir valores y juzgar justificaciones | 5, 9, 10 | Vuelva a las Partes II, III y IV y al Error común de deducir de más |

Si falló dos o más ítems de un mismo objetivo, repase la parte indicada antes de seguir. Si falló un ítem con confianza alta, repáselo aunque sea el único: es un error que usted no ve.

---

*Declaración de uso de IA: esta autoevaluación se elaboró con asistencia de modelos de IA (Claude y Gemini). La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Las claves se verificaron con scripts de Python.*
