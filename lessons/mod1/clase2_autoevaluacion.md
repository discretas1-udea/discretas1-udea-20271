---
layout: default
title: Autoevaluación 02 - 1.2 Tablas de verdad y clasificación de proposiciones
parent: 1.2 Tablas de verdad y clasificación de proposiciones
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Tablas de verdad
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional
{: .no_toc }

*Complemento de práctica de: [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }})*

Todas las tablas van en la convención del curso: 1 para Verdadero, 0 para Falso, y las filas en orden binario ascendente (00, 01, 10, 11). Intente cada ítem a mano por completo, escriba su resultado y qué tan seguro está, y solo entonces abra la respuesta.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) ¿Cuántas filas requiere la tabla de verdad de una expresión con 5 variables distintas?
- (b) En una tabla de verdad de 4 variables (16 filas), siguiendo el patrón de las entradas, ¿cada cuántas filas cambia la **tercera** variable?
- (c) Escriba la fila $p = F$, $q = V$, $r = F$ en la convención del curso.
- (d) Según la definición de tabla de verdad, ¿qué representa la **columna final**?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $n = 5$, así que $N = 2^5 = 32$ filas.

(b) La variable en la posición $i$ (de $n$), contando desde la izquierda, cambia cada $2^{n-i}$ filas. Para la tercera de 4: $2^{4-3} = 2^1 = 2$ filas.

(c) $p = F$ da 0, $q = V$ da 1 y $r = F$ da 0: la fila es 0, 1, 0.

(d) La columna final registra, fila por fila, el valor de verdad de la expresión completa para esa combinación de valores de las variables.

*Si falló (a), (c) o (d): 1.2, Parte I. Si falló (b): 1.2, Partes I y III.*

</details>

---

## Serie 1 — Repeticiones básicas

*Construcción de tablas de verdad completas (Protocolo de 6 pasos), 2 variables.*

**Ítem 2**

Construya la tabla de verdad de:

- (a) $p \rightarrow \neg q$;
- (b) $p \lor (\neg p \land q)$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Filas en el orden $p, q = 00, 01, 10, 11$.

(a) $\neg q$: 1, 0, 1, 0. Final, $p \rightarrow \neg q$: **1, 1, 1, 0**. Solo la última fila tiene antecedente 1 y consecuente 0.

(b) $\neg p$: 1, 1, 0, 0. $\neg p \land q$: 0, 1, 0, 0. Final, $p \lor (\neg p \land q)$: **0, 1, 1, 1**.

*Si falló (a) o (b): 1.2, Partes I y II.*

</details>

**Ítem 3**

Construya la tabla de verdad de:

- (a) $\neg(p \leftrightarrow q)$;
- (b) $(p \oplus q) \land p$;
- (c) $\neg p \lor (p \land q)$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Filas en el orden $p, q = 00, 01, 10, 11$.

(a) $p \leftrightarrow q$: 1, 0, 0, 1; al negar: **0, 1, 1, 0**.

(b) $p \oplus q$: 0, 1, 1, 0. Final, $(p \oplus q) \land p$: **0, 0, 1, 0**.

(c) $\neg p$: 1, 1, 0, 0. $p \land q$: 0, 0, 0, 1. Final, $\neg p \lor (p \land q)$: **1, 1, 0, 1**.

*Si falló (a), (b) o (c): 1.2, Parte II, y el repaso de los operadores de la Parte I.*

</details>

---

## Serie 2 — Aplicación combinada

*Tablas de 3 variables, clasificación de proposiciones y detección de errores típicos.*

**Ítem 4**

Construya la tabla de verdad de:

- (a) $(P \lor Q) \rightarrow R$;
- (b) $\neg(P \land Q) \lor R$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Filas en el orden de $P$, $Q$, $R$: 000, 001, 010, 011, 100, 101, 110, 111.

(a) $P \lor Q$: 0, 0, 1, 1, 1, 1, 1, 1. Final, $(P \lor Q) \rightarrow R$: **1, 1, 0, 1, 0, 1, 0, 1**. Vale 0 cuando $P \lor Q = 1$ y $R = 0$.

(b) $P \land Q$: 0, 0, 0, 0, 0, 0, 1, 1; su negación: 1, 1, 1, 1, 1, 1, 0, 0. Final, $\neg(P \land Q) \lor R$: **1, 1, 1, 1, 1, 1, 0, 1**.

*Si falló (a) o (b): 1.2, Parte III. Si las entradas no le dieron 8 combinaciones distintas: 1.2, Parte III, la Figura 3.*

</details>

**Ítem 5**

Clasifique cada proposición como tautología, contradicción o contingencia, y justifique con su tabla; si descarta «tautología» o «contradicción», dé una fila testigo para cada una.

- (a) $(p \rightarrow q) \lor (q \rightarrow p)$
- (b) $(p \land q) \rightarrow r$

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Tautología.** $p \rightarrow q$: 1, 1, 0, 1; $q \rightarrow p$: 1, 0, 1, 1. La disyunción: 1, 1, 1, 1. En cada fila al menos uno de los dos condicionales vale 1, porque cada uno vale 0 solo con antecedente 1 y consecuente 0, y eso pediría a la vez $p = 1, q = 0$ y $q = 1, p = 0$. No es contingencia porque ninguna de las cuatro filas vale 0. Cualquier fila es testigo de que no es contradicción; por ejemplo, con $p = q = 0$ vale 1.

(b) **Contingencia.** Final, en el orden $p, q, r = 000$ a $111$: 1, 1, 1, 1, 1, 1, 0, 1. Vale 0 solo en la fila $p = 1$, $q = 1$, $r = 0$ (testigo de que no es tautología) y vale 1, por ejemplo, en $p = q = r = 0$ (testigo de que no es contradicción).

*Si falló (a): 1.2, Partes II y IV. Si falló (b): 1.2, Partes III y IV. Si clasificó con una sola fila: 1.2, Parte IV, el error común «clasificar con un solo caso».*

</details>

**Ítem 6**

- (a) Un estudiante afirma que la tabla de verdad de $\neg(p \land q)$ es idéntica a la de $\neg p \land q$, y por eso construyó una sola tabla para las dos. Construya ambas y diga si tiene razón.
- (b) Otro estudiante construyó esta tabla de $(p \lor q) \land \neg q$, con ① $= p \lor q$. Tiene un error en una sola celda. ¿En qué fila está, cuál es el valor correcto y qué operador de la fórmula se aplicó mal?

| $p$ | $q$ | ① | $\neg q$ | Final |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **No tiene razón.** $\neg(p \land q)$ da 1, 1, 1, 0, y $\neg p \land q$ da 0, 1, 0, 0: son columnas distintas. Basta una fila para verlo: con $p = 0$, $q = 0$, la primera vale 1 y la segunda 0. Es el error común de los paréntesis.

(b) El error está en la última fila, $p = 1$, $q = 1$: ① $= 1$ y $\neg q = 0$, así que la final es $1 \land 0 = 0$, no 1. Se aplicó mal la tabla de $\land$: el 1 es lo que darían $\lor$ o $\oplus$ con 1 y 0. La revisión del paso 6 («¿cada columna usa la tabla de su operador?») lo habría atrapado.

*Si falló (a): 1.2, Parte II, el error común de los paréntesis. Si falló (b): 1.2, Parte I, el paso 6 del protocolo.*

</details>

Antes de resolver el siguiente ítem: en el Ejemplo 1 de la lección se vio que $P \land \neg P$ es siempre falsa. El siguiente ítem le pide usar ese hecho, **sin construir la tabla completa**.

**Ítem 7**

Sin construir la tabla completa, explique por qué $q \land (t \land \neg t)$ tiene que ser una contradicción, sin importar el valor de $q$.

> ✍️ *Antes de ver la respuesta: escriba aquí su explicación, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

$t \land \neg t$ es siempre 0: es la misma estructura que $P \land \neg P$ del Ejemplo 1. Una conjunción vale 1 solo cuando las dos partes valen 1, así que $q \land 0$ vale 0 para cualquier $q$. La columna final es toda 0: es una contradicción.

*Si falló: 1.2, Parte IV, y el Ejemplo 1 de la Parte I.*

</details>

---

## Serie 3 — Entrenamiento cruzado

*Mezcla con [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}) (traducción de lenguaje natural a fórmula). Cada ítem retoma ese proceso de traducción y lo extiende con la herramienta nueva de esta lección: en vez de evaluar un solo caso, se construye la tabla de verdad completa.*

**Ítem 8**

- (a) «El motor se apaga si la temperatura supera el límite y el sistema no está en mantenimiento.» Formalice la condición ($t$: la temperatura supera el límite; $m$: el sistema está en mantenimiento) y construya su tabla.
- (b) «No es cierto que el escudo esté desactivado o la energía esté baja.» Formalice ($d$: el escudo está desactivado; $e$: la energía está baja) y construya su tabla.
- (c) «El acceso se concede si y solo si el usuario está autorizado y no hay alerta activa.» Con $u$: «el usuario está autorizado» y $a$: «hay alerta activa», ¿en cuántas de las 4 combinaciones se concede el acceso?
- (d) Un compañero formalizó la regla del backup de la lección («El backup automático se ejecuta si y solo si es medianoche y no hay una copia ya en curso», con $m$: «es medianoche» y $c$: «hay una copia ya en curso») como $m \leftrightarrow \neg c$. Dé la fila en que su fórmula y $m \land \neg c$ difieren, y diga cuál de las dos describe la regla.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) «Se apaga» depende de «la temperatura supera el límite» ($t$) y de «no está en mantenimiento» ($\neg m$), unidos por «y»: $t \land \neg m$. En el orden $t, m = 00, 01, 10, 11$: $\neg m$ es 1, 0, 1, 0, y la final, **0, 0, 1, 0**.

(b) «No es cierto que… o…» niega toda la disyunción: $\neg(d \lor e)$. $d \lor e$: 0, 1, 1, 1; al negar: **1, 0, 0, 0**.

(c) La condición es $u \land \neg a$: el «si y solo si» une la acción con su condición completa. Final: 0, 0, 1, 0. Se concede en **1 de las 4** combinaciones: $u = 1$, $a = 0$.

(d) $m \leftrightarrow \neg c$ da 0, 1, 1, 0, y $m \land \neg c$ da 0, 0, 1, 0. Difieren en la fila $m = 0$, $c = 1$: la fórmula del compañero diría que el backup se ejecuta fuera de la medianoche. La regla es $m \land \neg c$.

*Si falló (a) o (b): la traducción de la lección 1.1 y 1.2, Parte II. Si falló (c) o (d): 1.2, Parte II, el ejemplo del backup y su error común.*

</details>

---

## Reto Final — Expediente Stark: Protocolo de Despliegue

*Caso aplicado: la narrativa (J.A.R.V.I.S.) es un envoltorio nuevo del enunciado; la resolución es puramente formal, con las mismas herramientas del resto del bloque.*

**Ítem 9**

J.A.R.V.I.S. debe decidir si activa el protocolo de despliegue automático de la armadura Mark. El protocolo se activa si **se detecta una amenaza confirmada y no hay anulación manual del piloto**, o si **el nivel de energía del reactor arc cae por debajo del mínimo crítico**.

Variables: $a$ = se detecta una amenaza confirmada; $m$ = hay anulación manual del piloto; $e$ = la energía cae por debajo del mínimo crítico.

Resuelva, en orden:

1. **Formalice** la condición de activación del protocolo.
2. **Construya la tabla de verdad completa** y clasifique el resultado (tautología, contradicción o contingencia).
3. Un compañero de equipo asegura que esta condición es una **tautología**, porque «siempre hay alguna forma de que se cumpla: o hay amenaza sin anulación, o se acaba la energía, así que en algún momento siempre se activa». Usando una **fila específica** de la tabla que usted construyó en el paso 2, muestre por qué esa afirmación es incorrecta.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano (los tres pasos) y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

**Paso 1 — Formalizar.** «Se activa si $a$ y no $m$, o si $e$»: $(a \land \neg m) \lor e$.

**Paso 2 — Tabla completa.** ① $= a \land \neg m$; la final es ① $\lor e$.

| $a$ | $m$ | $e$ | $\neg m$ | ① | Final |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 | **0** |
| 0 | 0 | 1 | 1 | 0 | **1** |
| 0 | 1 | 0 | 0 | 0 | **0** |
| 0 | 1 | 1 | 0 | 0 | **1** |
| 1 | 0 | 0 | 1 | 1 | **1** |
| 1 | 0 | 1 | 1 | 1 | **1** |
| 1 | 1 | 0 | 0 | 0 | **0** |
| 1 | 1 | 1 | 0 | 0 | **1** |
{: .tabla-verdad }

La columna final combina 1 y 0 (cinco unos y tres ceros): es una **contingencia**.

**Paso 3 — Refutar la tautología.** La fila $a = 0$, $m = 0$, $e = 0$ da **0**: sin amenaza confirmada y sin que la energía caiga por debajo del mínimo crítico, el protocolo no se activa. Esa fila por sí sola refuta que la expresión sea siempre verdadera. (Las filas $a = 0$, $m = 1$, $e = 0$ y $a = 1$, $m = 1$, $e = 0$ también sirven.)

*Si falló el paso 1: la traducción de la lección 1.1. Si falló el paso 2: 1.2, Parte III (la tabla) y Parte IV (la clasificación). Si falló el paso 3: 1.2, Parte IV.*

</details>

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (construir tablas) | 1 | |
| Serie 1 (construir tablas) | 2, 3 | |
| Serie 2 (construir, clasificar y justificar) | 4, 5, 6, 7 | |
| Serie 3 (formalizar y decidir) | 8 | |
| Reto Final (formalizar, clasificar y justificar) | 9 | |

> **Cómo leer esta tabla.** El dato más importante no es el conteo de aciertos, sino el cruce entre confianza declarada y resultado real. Preste especial atención a:
>
> - **Confianza alta + respuesta incorrecta**: es la señal más importante de esta autoevaluación. Indica un vacío conceptual que usted no percibía como tal. Repase la parte indicada en la respuesta antes de seguir.
> - **Confianza baja + respuesta correcta**: indica que domina el contenido más de lo que cree; con práctica, debería ganar seguridad ahí.
> - Si varios ítems de confianza alta e incorrectos se concentraron en una sola serie, priorice repasar esa serie antes del parcial.

---

## Hoja de fórmulas y conceptos clave

**Protocolo de 6 pasos**: identificar variables → calcular filas ($2^n$) → construir las entradas → agregar columnas auxiliares → evaluar respetando la jerarquía → revisar y validar.

**Convención binaria**: 1 para Verdadero y 0 para Falso; filas en orden binario ascendente.

**Errores típicos**: un número de filas distinto de $2^n$; un patrón de entradas mal repartido; confundir $\neg(p \land q)$ con $\neg p \land q$; confundir $\lor$ con $\oplus$; poner el «si y solo si» entre las condiciones; clasificar con un solo caso.

**Clasificación**: columna final toda 1, tautología; toda 0, contradicción; con 1 y 0, contingencia. Para negar que sea tautología basta una fila con 0; para negar que sea contradicción, una fila con 1.

**Complemento — de la lección 1.1 (para la Serie 3):**

| Operador | Regla de oro | Símbolo |
|:---|:---|:---|
| Negación | Invierte el valor. | $\neg p$ |
| Conjunción | Vale 1 exactamente cuando las dos valen 1. | $p \land q$ |
| Disyunción | Vale 0 exactamente cuando las dos valen 0. | $p \lor q$ |
| Disyunción exclusiva | Vale 1 exactamente cuando los valores difieren. | $p \oplus q$ |
| Condicional | Vale 0 exactamente cuando el antecedente es 1 y el consecuente 0. | $p \rightarrow q$ |
| Bicondicional | Vale 1 exactamente cuando los valores son iguales. | $p \leftrightarrow q$ |

**Jerarquía** (de mayor a menor prioridad, convención del curso): $\neg \;>\; \land \;>\; \lor \;>\; \oplus \;>\; \rightarrow \;>\; \leftrightarrow$

**Proceso de traducción, 3 pasos**: identificar conectores → definir variables → ensamblar fórmula.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
