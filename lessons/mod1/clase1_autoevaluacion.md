---
layout: default
title: Autoevaluación 01 - 1.1 Proposiciones, lenguaje formal y jerarquía de operadores
parent: 1.1 Proposiciones, lenguaje formal y jerarquía de operadores
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Proposiciones, lenguaje formal y jerarquía
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional
{: .no_toc }

*Complemento de práctica de: [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }})*

Intente cada ítem a mano por completo, escriba su resultado y qué tan seguro está, y solo entonces abra la respuesta. La respuesta muestra el resultado y la razón principal; el procedimiento completo está en los ejemplos resueltos de la lección.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

Diga si cada enunciado es una proposición y justifique en una línea:

- (a) «¿Cuánto es 2 + 2?»
- (b) «2 + 2 = 4.»
- (c) «$x - 3 = 0$.»
- (d) «Esta oración es falsa.»

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) No: es una pregunta, no afirma nada. (b) Sí, verdadera: es declarativa y tiene un único valor. (c) No: es un enunciado abierto; su valor depende de $x$. (d) No: es una paradoja; suponerla V lleva a que es F, y suponerla F lleva a que es V.

*Si falló alguno: 1.1, Parte I.*

</details>

---

## Serie 1 — Repeticiones básicas

*Clasificar enunciados y evaluar un operador a la vez, con su axioma de verdad.*

**Ítem 2**

Evalúe:

- (a) $\neg p$, con $p = F$;
- (b) $p \land q$, con $p = F$, $q = F$;
- (c) $p \lor q$, con $p = F$, $q = V$;
- (d) $p \oplus q$, con $p = V$, $q = V$;
- (e) $p \rightarrow q$, con $p = F$, $q = V$;
- (f) $p \leftrightarrow q$, con $p = V$, $q = F$.

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) V. (b) F. (c) V. (d) F: los valores son iguales. (e) V: el antecedente es falso. (f) F: los valores difieren.

*Si falló (a) a (d): 1.1, Parte II. Si falló (e) o (f): 1.1, Parte III.*

</details>

**Ítem 3**

- (a) ¿Es simple o compuesta «El servidor está encendido, pero la red está caída»?
- (b) ¿Es simple o compuesta «Jacob y Esaú son hermanos»?
- (c) Escriba los símbolos de la negación, la conjunción y la disyunción exclusiva.
- (d) Escriba la negación de «El semáforo está en verde». ¿Sirve «El semáforo está en rojo»?

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Compuesta: «pero» une dos proposiciones, como $\land$. (b) Simple: «hermanos» es una relación entre los dos y la «y» no se reparte. (c) $\neg$, $\land$, $\oplus$. (d) «El semáforo no está en verde». «Está en rojo» no sirve: con el semáforo en amarillo, «está en verde» y «está en rojo» son falsas las dos, y la negación de una falsa tiene que ser verdadera.

*Si falló (a) o (b): 1.1, Parte I. Si falló (c) o (d): 1.1, Parte II.*

</details>

---

## Serie 2 — Aplicación combinada

*Traducción, evaluación con jerarquía y deducción.*

**Ítem 4**

Defina variables y formalice:

- (a) «El estudiante repite el curso si reprueba el examen final o no entrega el trabajo.»
- (b) «No es cierto que el usuario esté autenticado y la sesión haya expirado.»
- (c) «El sistema arranca solo si la batería está cargada.»
- (d) «Como el sensor falló, se activó la alarma.»

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con $f$: «reprueba el examen final», $e$: «entrega el trabajo» y $r$: «repite el curso»: $(f \lor \neg e) \rightarrow r$. (b) Con $a$: «el usuario está autenticado» y $s$: «la sesión ha expirado»: $\neg(a \land s)$. (c) Con $s$: «el sistema arranca» y $b$: «la batería está cargada»: $s \rightarrow b$; «solo si» presenta el consecuente, no $b \rightarrow s$. (d) Con $f$: «el sensor falló» y $a$: «se activó la alarma»: $f \land a$; «como» afirma las dos cosas.

*Si falló (a) o (b): 1.1, Parte I. Si falló (c) o (d): 1.1, Partes I y III (los Errores comunes del condicional y de «como»).*

</details>

**Ítem 5**

Ponga los paréntesis que dicta la jerarquía y evalúe:

- (a) $p \land q \rightarrow \neg r$, con $p = F$, $q = V$, $r = V$;
- (b) $\neg p \lor q \land r$, con $p = F$, $q = F$, $r = F$;
- (c) $A \rightarrow B \leftrightarrow C$, con $A = F$, $B = V$, $C = F$;
- (d) $p \rightarrow q \rightarrow r$, con $p = F$, $q = V$, $r = F$;
- (e) $p \lor q \oplus r$, con $p = V$, $q = V$, $r = V$.

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $(p \land q) \rightarrow \neg r = F \rightarrow F = V$. (b) $(\neg p) \lor (q \land r) = V \lor F = V$. (c) $(A \rightarrow B) \leftrightarrow C = V \leftrightarrow F = F$. (d) $p \rightarrow (q \rightarrow r) = F \rightarrow F = V$: el antecedente es falso. (e) $(p \lor q) \oplus r = V \oplus V = F$: $\lor$ va antes que $\oplus$.

*Si falló alguno: 1.1, Parte IV (la tabla de jerarquía y el primer Error común).*

</details>

**Ítem 6**

- (a) Se sabe que $P \lor Q$ y $R \land P$ son falsas. ¿Qué valores tienen $P$, $Q$ y $R$? Si alguno queda indeterminado, dé dos testigos.
- (b) Se sabe que $p \rightarrow q$ es falsa. ¿Qué valores tienen $p$ y $q$?

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Una disyunción falsa tiene sus dos partes F: $P = F$ y $Q = F$. Entonces $R \land P = R \land F = F$ con cualquier $R$: **$R$ queda indeterminado**. Testigos: $(P, Q, R) = (F, F, V)$ y $(F, F, F)$. (b) Por la regla de oro, $p = V$ y $q = F$: es la única combinación que hace falso un condicional.

*Si falló (a): 1.1, Parte IV (la Estrategia de deducir y el Error común «deducir de más»). Si falló (b): 1.1, Parte III.*

</details>

**Ítem 7**

Un asistente de IA da dos justificaciones. Diga si cada una es correcta y, si no, dé un caso que la refute.

- (a) «Como $p \rightarrow q$ es verdadera y $q$ es verdadera, $p$ tiene que ser verdadera.»
- (b) «$p \land q \rightarrow r$ se agrupa como $p \land (q \rightarrow r)$, porque $\rightarrow$ se agrupa de derecha a izquierda.»

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Incorrecta: lee el condicional al revés. Con $p = F$ y $q = V$, $p \rightarrow q = F \rightarrow V = V$ y $p$ es falsa. (b) Incorrecta: la asociatividad solo decide entre operadores iguales; aquí $\land$ va antes que $\rightarrow$ por prioridad, y la fórmula es $(p \land q) \rightarrow r$. Las dos lecturas difieren: con $p = F$, $q = V$, $r = V$, $(p \land q) \rightarrow r = F \rightarrow V = V$, pero $p \land (q \rightarrow r) = F \land V = F$.

*Si falló (a): 1.1, Parte III. Si falló (b): 1.1, Parte IV.*

</details>

---

## Serie 3 — Entrenamiento cruzado (con Lógica y Representación I)

*Cada ítem cruza la fórmula lógica con su escritura en Python, como en la Conexión con computación del Expediente.*

**Ítem 8**

- (a) «El acceso se otorga si el usuario tiene una clave activa y no está bloqueado.» Formalice la regla completa, con una variable para «el acceso se otorga».
- (b) Escriba en Python la condición de la regla y la regla completa.
- (c) Evalúe $p \lor (q \land r)$ con $p = V$, $q = F$, $r = V$, y diga qué devuelve `p or (q and r)` con `p=True, q=False, r=True`.
- (d) Con `p, q, r = True, True, True`, ¿qué devuelve `p or q ^ r`? ¿Y qué valor tiene $p \lor q \oplus r$ con la convención del curso?

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con $a$: «tiene una clave activa», $b$: «está bloqueado» y $o$: «el acceso se otorga»: $(a \land \neg b) \rightarrow o$. (b) La condición: `a and not b`; la regla completa: `(not (a and not b)) or o`. (c) V en lógica y `True` en Python. (d) `True`: Python aplica `^` antes que `or`, así que calcula `p or (q ^ r)`. Con la convención del curso, $(p \lor q) \oplus r = V \oplus V = F$. Con `^`, escriba los paréntesis.

*Si falló (a): 1.1, Partes I y III. Si falló (b): 1.1, Parte III y la Conexión con computación del Expediente. Si falló (c) o (d): 1.1, Parte IV y la Conexión con computación del Expediente.*

</details>

---

## Reto Final

*Continúa el caso Discovery One: un nuevo reporte, distinto al de la Fase 1 que resolvió el Expediente de la lección.*

Mientras se prepara el análisis exhaustivo de la lección [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), Poole encuentra en el registro de HAL una entrada nueva: *«Advertencia: $S \land \neg M \rightarrow R$ se evalúa como verdadera este ciclo.»* Los datos del ciclo son: el sensor de temperatura sí reporta un valor anómalo ($S=V$), el mantenimiento preventivo **no** se realizó en las últimas 48 horas ($M=F$) y la anomalía **no** persiste tras el reinicio del sensor ($R=F$).

**Ítem 9**

- (a) Ponga los paréntesis que dicta la jerarquía y evalúe $S \land \neg M \rightarrow R$ con estos datos. ¿Es correcta la afirmación de HAL?
- (b) En la Fase 1, la regla $C \rightarrow N$ se cumplía sin importar $N$. ¿Por qué aquí la afirmación de HAL sí depende de $R$?
- (c) Si el mantenimiento sí se hubiera realizado ($M = V$), ¿la afirmación de HAL sería correcta sin conocer $R$?

> ✍️ *Su respuesta:*
>
> _______________________

> 🎯 *Confianza*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Por la jerarquía, $(S \land \neg M) \rightarrow R = (V \land V) \rightarrow F = V \rightarrow F = F$. La expresión vale F: la afirmación de HAL es **incorrecta**.

(b) Allá el antecedente $C$ era F, y un condicional con antecedente falso es V con cualquier consecuente. Aquí $S \land \neg M = V \land V = V$, así que el condicional vale lo mismo que $R$: con $R = F$ es F, y HAL se equivoca.

(c) Sí. Con $M = V$, $S \land \neg M = V \land F = F$, y $F \rightarrow R$ es verdadera con $R = V$ y con $R = F$.

*Si falló (a): 1.1, Parte IV. Si falló (b) o (c): 1.1, Parte III (la Regla de oro) y la Pieza 3 del Expediente.*

</details>

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (clasificar) | 1 | |
| Serie 1 (clasificar y evaluar) | 2, 3 | |
| Serie 2 (traducir, evaluar y deducir) | 4, 5, 6, 7 | |
| Serie 3 (traducir y evaluar) | 8 | |
| Reto Final (evaluar y deducir) | 9 | |

**Contraste confianza vs. acierto**: revise sus niveles de confianza declarados en cada ítem contra si acertó o no al revelar la respuesta. Si marcó **Alto** en un ítem que falló, o **Bajo** en uno que acertó, esa es la señal más útil de todo este documento: indica un punto donde su percepción de dominio no coincide con su desempeño real, y merece repaso antes que cualquier ítem que ya sabía que le costaba. Repase la Parte que indica la respuesta de ese ítem.

---

## Hoja de fórmulas y conceptos clave

| Operador | Regla de oro | Símbolo |
|:---|:---|:---|
| Negación | Es V exactamente cuando $p$ es F. | $\neg p$ |
| Conjunción | Es V exactamente cuando las dos son V. | $p \land q$ |
| Disyunción | Es F exactamente cuando las dos son F. | $p \lor q$ |
| Disyunción exclusiva | Es V exactamente cuando los valores difieren. | $p \oplus q$ |
| Condicional | Es F exactamente cuando $p = V$ y $q = F$. | $p \rightarrow q$ |
| Bicondicional | Es V exactamente cuando los valores son iguales. | $p \leftrightarrow q$ |

**Jerarquía** (de mayor a menor prioridad, convención del curso): $\neg \;>\; \land \;>\; \lor \;>\; \oplus \;>\; \rightarrow \;>\; \leftrightarrow$. $\land$, $\lor$ y $\oplus$ se agrupan de izquierda a derecha; $\rightarrow$ y $\leftrightarrow$, de derecha a izquierda.

**Proceso de traducción, 3 pasos**: identificar conectores, definir variables y ensamblar la fórmula.

**Correspondencia con Python** (Lógica y Representación I):

| Lógica | Python |
|:---|:---|
| $\neg p$, $p \land q$, $p \lor q$ | `not p`, `p and q`, `p or q` |
| $p \oplus q$ | `p != q` con dos booleanos (o `p ^ q`, con paréntesis) |
| $p \rightarrow q$ | `(not p) or q` |
| $p \leftrightarrow q$ | `p == q` con dos booleanos; `p == q == r` no es una cadena de $\leftrightarrow$ |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
