---
layout: default
title: 1.4 Enfoque axiomático
parent: Lógica Proposicional
nav_order: 4
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 1.4 Enfoque axiomático
{: .no_toc }
### Tabla de identidades, demostración afirmación–razón, simplificación, tautologías y refutación con un testigo
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional*

---

## Cerrando el caso anterior

La lección [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}) cerró tres fases del caso del Broche de Zafiro: las declaraciones del Coronel Whitmore y de la Srta. Hart son negaciones exactas la una de la otra; Lady Constance queda descartada por su coartada, y tener acceso a una llave o haber salido del salón son condiciones necesarias del robo, pero ninguna, por separado, suficiente. Esta lección sigue en el mismo caso, con un cambio de letra: «Finch salió del salón», que en la 1.3 se llamó $F$, aquí se llama $D$ («dejó el salón»), porque en esta lección $F$ es la constante falso.

## El caso — La ecuación de Holmes

Holmes repasa su libreta. Sea $R$: «robó el broche», $L$: «tuvo acceso a una llave del estudio» y $D$: «dejó el salón durante el intervalo». La cerradura no fue forzada, así que sin llave no se entraba al estudio: $L$ es necesaria para $R$. Para llegar al estudio había que salir del salón: $D$ también es necesaria para $R$. Ninguna de las dos, por separado, basta para acusar a nadie.

*«Tengo las piezas»*, dice Holmes, *«pero todavía no la ecuación que las una.»* Las cinco variables del caso ([lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }})) ya piden una tabla de 32 filas. ¿Se pueden escribir las dos condiciones necesarias como una sola fórmula, y transformarla en otra más útil, sin construir esa tabla? Ese es el problema de esta lección.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Tabla de verdad y clasificación | Una fila por cada combinación de valores, en 1 y 0; tautología, si la columna final es toda 1; contradicción, si es toda 0; contingencia, si tiene 1 y 0 | [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), Partes I y IV |
| Equivalencia y testigo | $p \equiv q$ cuando $p \leftrightarrow q$ es tautología; una fila en que difieren refuta la equivalencia | [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte I |
| De Morgan, doble negación y condicional | $\neg(p \land q) \equiv \neg p \lor \neg q$, $\neg(\neg p) \equiv p$ y $p \rightarrow q \equiv \neg p \lor q$ | [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Partes I y II |
| Variantes del condicional | El contrarrecíproco $\neg q \rightarrow \neg p$ equivale a $p \rightarrow q$; el recíproco y el inverso, en general, no | [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte III |

**Al terminar esta lección, usted podrá:**

- **Demostrar** una equivalencia, una tautología o una contradicción con una cadena afirmación–razón, citando en cada paso la ley, su columna ($\land$ o $\lor$) y el paso.
- **Simplificar** una expresión con la tabla de identidades hasta una forma sin flechas a la que ya no se le pueda aplicar ninguna ley que la reduzca.
- **Refutar** una equivalencia o una «ley» falsa con una fila testigo, incluida la negación de un condicional tomada por su contrarrecíproco.
- **Modelar** varias condiciones necesarias como un solo condicional y reescribirlo con las leyes.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 19 minutos): el caso; en la Parte I, la definición y la Figura 1; en la Parte II, la tabla de identidades, la doble vía y la sustitución; en la Parte III, el formato afirmación–razón y el ejemplo modelo por leyes; en la Parte IV, la Estrategia, la Figura 3 y el Ejemplo 1; en la Parte V, los tres tramos del Ejemplo 4 y su Error común; en la Parte VI, el Ejemplo 6, y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Del álgebra escolar al enfoque axiomático

*Lectura: unos 4 minutos.*

Hasta ahora, para saber si dos fórmulas dicen lo mismo, se construía su tabla. Esta Parte presenta otra manera de trabajar, que usted ya conoce del colegio aunque no le haya puesto nombre.

**Ejemplo resuelto (cálculo) — simplificar una fracción.** Seguramente, en el colegio resolvió ejercicios como este: simplifique $\dfrac{x^2 - x - 6}{x^2 - 9}$.

Para resolverlo, usted no probó valores de $x$ al azar. Aplicó reglas que ya sabía válidas:

$$
\begin{aligned}
\frac{x^2 - x - 6}{x^2 - 9} &= \frac{(x - 3)(x + 2)}{(x - 3)(x + 3)}\\
&= \frac{x + 2}{x + 3}
\end{aligned}
$$

El primer paso es la factorización de los dos polinomios; el segundo, la cancelación del factor común $x - 3$, válida para $x \neq 3$.

La condición importa: en $x = 3$ la fracción original no está definida y la simplificada vale $5/6$; en $x = -3$ ninguna de las dos lo está. Con esa salvedad, usted transformó una expresión en otra **equivalente y más simple** sin evaluar $x$ ni una sola vez.

En lógica proposicional se hace exactamente lo mismo. Cambian las fichas —variables proposicionales ($p$, $q$, $r$) en vez de numéricas, y $\land$, $\lor$, $\neg$, $\rightarrow$ en vez de $+$, $-$, $\times$, $\div$—, pero el juego es idéntico: aplicar reglas ya demostradas para transformar una expresión en otra equivalente, sin evaluar cada combinación de valores.

**¿Por qué hace falta?** Lo que se ha hecho hasta ahora, decidir con la tabla de verdad, es el **enfoque basado en modelos**: se revisan todas las combinaciones de valores (los *modelos*). Es infalible, pero impráctico: como vio la lección 1.3 al cerrar su Expediente, cada variable nueva duplica las filas (32 con cinco variables; 1.024 con diez).

> **Definición — enfoque axiomático.** En el **enfoque axiomático** se parte de unas pocas afirmaciones que se aceptan sin repetir su prueba, los **axiomas**, y de ellas se deducen, paso a paso y con reglas fijas, afirmaciones nuevas, los **teoremas**. Cada teorema se apoya en axiomas o en teoremas ya demostrados; ninguno se construye desde cero.
{: .important }

La idea es antigua. Euclides, en sus *Elementos*, organizó la geometría griega a partir de unos pocos postulados aceptados sin demostración, y dedujo de ellos cientos de proposiciones, cada una apoyada en las anteriores. Un sistema así se parece a un edificio:

![Edificio de tres pisos. En la base, los axiomas, con la nota «se aceptan sin demostración». Flechas de deducción suben a dos teoremas del primer piso, y de ellos sube otra flecha al teorema del piso superior, el que se quiere demostrar, con la nota «requiere demostración».]({{ '/assets/images/lessons/mod1/clase4/f1-edificio.svg' | relative_url }})

*Figura 1. Un sistema axiomático como un edificio: los axiomas son los cimientos; cada piso se apoya en los de abajo.*

Como muestra la Figura 1, nada se pone en el aire: cada teorema descansa en piezas ya aceptadas o ya demostradas. En este curso, las trece equivalencias de la Parte II hacen de **axiomas de trabajo**: se usan sin repetir su prueba. No son verdades indemostrables: cada una se comprueba con su tabla de verdad (la 1.3 lo hizo con De Morgan, la doble negación y el contrarrecíproco, y la Parte III lo hace con la Absorción). Lo que cambia es que, una vez comprobadas, se usan como ladrillos.

**Su turno.** Simplifique $\dfrac{x^2 - 4}{x^2 + x - 2}$ diciendo, en cada paso, qué regla aplica y para qué valores de $x$ vale el resultado.

<details markdown="1">
<summary>Ver la respuesta</summary>

Factorización de los dos polinomios: $\dfrac{(x - 2)(x + 2)}{(x + 2)(x - 1)}$. Cancelación del factor común $x + 2$: $\dfrac{x - 2}{x - 1}$, para $x \neq -2$. En $x = 1$ ninguna de las dos está definida. Cada paso cita una regla ya aceptada y su condición: es la misma disciplina que se pide con las leyes de la lógica.

</details>

**Para fijar:** en el enfoque axiomático, cada paso se justifica con una regla ya aceptada; nada se acepta por intuición.

---

# Parte II — La tabla de identidades

*Lectura: unos 6 minutos.*

Los ladrillos del edificio, en lógica proposicional, son trece equivalencias. Juntas forman la tabla con la que se justifica cada paso de una demostración.

> **Definición — tabla de identidades.** La **tabla de identidades** (también llamada tabla de equivalencias lógicas) reúne las trece equivalencias que en este curso hacen de axiomas de trabajo. Es la **fuente de verdad** del curso para justificar cada paso de una demostración en talleres y exámenes.
{: .important }

Nueve leyes tienen dos formas, una para el «y» ($\land$) y otra para el «o» ($\lor$):

| Nombre | y ($\land$) | o ($\lor$) |
|:---|:---|:---|
| Conmutatividad | $P \land Q \equiv Q \land P$ | $P \lor Q \equiv Q \lor P$ |
| Asociatividad | $P \land (Q \land R) \equiv (P \land Q) \land R$ | $P \lor (Q \lor R) \equiv (P \lor Q) \lor R$ |
| Distributividad | $P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R)$ | $P \lor (Q \land R) \equiv (P \lor Q) \land (P \lor R)$ |
| Idempotencia | $P \land P \equiv P$ | $P \lor P \equiv P$ |
| Leyes de De Morgan | $\neg(P \land Q) \equiv \neg P \lor \neg Q$ | $\neg(P \lor Q) \equiv \neg P \land \neg Q$ |
| Identidad | $P \land V \equiv P$ | $P \lor F \equiv P$ |
| Dominación | $P \land F \equiv F$ | $P \lor V \equiv V$ |
| Absorción | $P \land (P \lor Q) \equiv P$ | $P \lor (P \land Q) \equiv P$ |
| Complemento | $P \land \neg P \equiv F$ | $P \lor \neg P \equiv V$ |
{: .tabla-leyes }

Cuatro tienen una sola forma:

| Nombre | Equivalencia |
|:---|:---|
| Doble negación | $\neg(\neg P) \equiv P$ |
| Implicación | $P \rightarrow Q \equiv \neg P \lor Q$ |
| Contrarrecíproco | $P \rightarrow Q \equiv \neg Q \rightarrow \neg P$ |
| Equivalencia | $P \leftrightarrow Q \equiv (P \rightarrow Q) \land (Q \rightarrow P)$ |

Tres convenciones para leer la tabla:

- $P$, $Q$ y $R$ representan **cualquier fórmula**; por eso van en mayúscula. En $P \land Q \equiv Q \land P$, $P$ puede ser $p$, $\neg r$ o $(p \lor q)$. Son las mismas leyes que la 1.3 escribió con $p$ y $q$.
- $V$ y $F$ son las constantes verdadero y falso (en las tablas de verdad, 1 y 0).
- La columna da el nombre de la razón: «Idempotencia para el $\land$» es $P \land P \equiv P$, y «De Morgan para el $\land$» es la que niega una conjunción. En la Distributividad y la Absorción, que mezclan los dos, la columna es el conectivo de afuera del lado izquierdo de la ley, tal como está en la tabla (en un paso (D→I), ese lado es el que se obtiene): «Absorción para el $\lor$» es $P \lor (P \land Q) \equiv P$.

> **Todas las leyes son de doble vía.** Cada $\equiv$ se puede leer de izquierda a derecha o de derecha a izquierda. En la Distributividad, de izquierda a derecha se **expande** (un paréntesis se abre en dos términos) y de derecha a izquierda se **factoriza** (dos términos con un factor común se juntan), como en el álgebra escolar. Cuando una ley se usa de derecha a izquierda, la razón lo dice con «(D→I)».
{: .important }

Que $P$ represente cualquier fórmula es lo que hace útil la tabla: una sola ley sirve para infinitas expresiones. Esa operación tiene nombre. La **sustitución** consiste en reemplazar cada letra mayúscula de una ley por una fórmula, la misma en todos los lugares donde aparece la letra; la ley sigue valiendo. Al revés, un bloque que se repite sin cambiar puede tratarse como una sola letra.

**Ejemplo resuelto (cálculo) — sustituir en una ley.** Demuestre que $\neg(p \land q) \lor r \equiv (p \land q) \rightarrow r$.

La Implicación dice $P \rightarrow Q \equiv \neg P \lor Q$. Con $P = p \land q$ y $Q = r$, su lado derecho es $\neg(p \land q) \lor r$ y su lado izquierdo, $(p \land q) \rightarrow r$. Leída de derecha a izquierda, la ley da la equivalencia en un solo paso: «Implicación (D→I)». El paréntesis de $p \land q$ va completo en los dos lados: sustituir es reemplazar el bloque entero.

**Ejemplo resuelto (modelado) — factorizar una condición en Python.** Un programa decide si muestra el panel de control con `if (es_admin and sesion_activa) or (es_admin and token_valido):`. Escriba una condición equivalente más corta.

Con $a$: «es administrador», $s$: «la sesión está activa» y $t$: «el token es válido», la condición es $(a \land s) \lor (a \land t)$. Es el lado derecho de la Distributividad para el $\land$ con $P = a$, $Q = s$, $R = t$; leída de derecha a izquierda (factorizar), da $a \land (s \lor t)$, es decir, `if es_admin and (sesion_activa or token_valido):`. La pregunta por el administrador se hace una vez. Python lo confirma en las ocho combinaciones:

```python
from itertools import product

for a, s, t in product([False, True], repeat=3):
    assert ((a and s) or (a and t)) == (a and (s or t))
```

> **Error común — Distributividad no es Absorción.** Las dos tienen un paréntesis y una letra que se repite, pero hacen cosas distintas. La Distributividad **expande**: $P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R)$. La Absorción **reduce** todo el paréntesis: $P \land (P \lor Q) \equiv P$, y con $\land$ y $\lor$ intercambiados, $P \lor (P \land Q) \equiv P$. La Absorción es el atajo cuando lo de fuera aparece, idéntico, dentro del paréntesis; la Distributividad vale siempre (la Parte III la usa con $P \land (P \lor Q)$). Antes de escribir «Absorción», compruebe que el bloque de fuera se repite dentro.
{: .warning }

**Su turno.** Simplifique $\neg p \lor (\neg p \land q)$ usando una sola ley, y diga cuál y en qué columna.

<details markdown="1">
<summary>Ver la respuesta</summary>

Absorción para el $\lor$, con $P = \neg p$ y $Q = q$ en $P \lor (P \land Q) \equiv P$: $\neg p \lor (\neg p \land q) \equiv \neg p$.

</details>

**Para fijar:** cada paso de una demostración cita una fila de la tabla, en una de sus columnas, leída en uno de sus dos sentidos.

---

# Parte III — Cómo se escribe una demostración

*Lectura: unos 6 minutos.*

Con la tabla en la mano, falta la forma de escribir una demostración para que otra persona pueda revisarla paso a paso.

![Mapa de las demostraciones de esta parte del curso. Una demostración puede ser de equivalencia o de validez. Las dos se pueden hacer con el enfoque basado en modelos, con tablas de verdad, o con el enfoque axiomático, con la tabla de identidades. Esta lección trata la equivalencia con el enfoque axiomático; la validez es de la lección 1.5.]({{ '/assets/images/lessons/mod1/clase4/f2-mapa.svg' | relative_url }})

*Figura 2. Dos enfoques para dos tipos de demostración; esta lección trata la equivalencia con el enfoque axiomático (las cajas en verde).*

Como muestra la Figura 2, la equivalencia ya se demostró con tablas en la 1.3; aquí se demuestra con leyes. Se parte de un lado, $A$, y se transforma paso a paso, cada vez con una ley de la tabla, hasta llegar al otro, $B$:

$$
\begin{array}{rl}
A & \equiv A_1 \\
  & \equiv A_2 \\
  & \quad\vdots \\
  & \equiv B \\
\hline
A & \equiv B
\end{array}
$$

Cuando se llega al otro lado, el proceso termina. Hay dos formas de escribir la cadena: **en prosa**, en un párrafo que encadena cada transformación (la forma de los libros universitarios), o en **afirmación–razón**, una tabla en la que cada fila tiene un número de paso, la expresión obtenida (la afirmación) y la ley que la justifica (la razón). Esta segunda forma hace verificable cada paso, y es la del curso.

> **El formato afirmación–razón del curso:**
>
> - Columnas Paso, Afirmación y Razón. En la fila 1, «Lado izquierdo» si se demuestra una equivalencia, una tautología o una contradicción, y «Expresión original» si se simplifica.
> - Una ley por fila. Si la misma ley se aplica en varios lugares de la expresión, cabe en una fila: «(×2)».
> - La razón es «Ley para el $\land$ (o el $\lor$) en (n)», donde $\land$ o $\lor$ es la columna de la tabla y (n) el paso de donde sale; las leyes de una sola forma no llevan columna. «(D→I)» si la ley se lee de derecha a izquierda.
> - Conmutatividad y Asociatividad, solo de $\land$ y de $\lor$, pueden quedar implícitas: reordenar o reagrupar $\land$ y $\lor$ no necesita una fila propia. **Nunca sobre $\rightarrow$**: $P \rightarrow Q$ no es $Q \rightarrow P$.
> - La cadena termina con $\therefore$ y la equivalencia demostrada; para una tautología, $\equiv V$, y para una contradicción, $\equiv F$.
{: .important }

**Ejemplo resuelto (justificación) — la Absorción, por modelos y por leyes.** Demuestre que $P \land (P \lor Q) \equiv P$ de las dos formas.

*Por el enfoque basado en modelos:* dos variables, cuatro filas.

| $P$ | $Q$ | $P \lor Q$ | $P \land (P \lor Q)$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | **0** |
| 0 | 1 | 1 | **0** |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 1 | **1** |
{: .tabla-verdad }

La última columna coincide con la de $P$ en las cuatro filas: $P \land (P \lor Q) \equiv P$.

*Por el enfoque axiomático,* usando otras leyes de la tabla, nunca la propia Absorción, para no caer en un razonamiento circular:

**Paso 1 — Romper el paréntesis.** $P \land (P \lor Q)$ tiene la forma del lado izquierdo de la Distributividad para el $\land$: se expande.

**Paso 2 — Reducir lo repetido.** El primer término, $P \land P$, se reduce por Idempotencia.

**Paso 3 — Preparar la factorización.** Se escribe $P$ como $P \land V$ (Identidad leída al revés) para que $P$ quede como factor común de los dos términos.

**Paso 4 — Factorizar y cerrar.** Se factoriza (Distributividad, D→I), $V \lor Q$ colapsa a $V$ (Dominación) y la Identidad deja $P$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $P \land (P \lor Q)$ | Lado izquierdo |
| 2 | $(P \land P) \lor (P \land Q)$ | Distributividad para el $\land$ en (1) |
| 3 | $P \lor (P \land Q)$ | Idempotencia para el $\land$ en (2) |
| 4 | $(P \land V) \lor (P \land Q)$ | Identidad para el $\land$ (D→I) en (3) |
| 5 | $P \land (V \lor Q)$ | Distributividad para el $\land$ (D→I) en (4) |
| 6 | $P \land V$ | Dominación para el $\lor$ en (5) |
| 7 | $P$ | Identidad para el $\land$ en (6) |
{: .tabla-razon }

$$\therefore\; P \land (P \lor Q) \equiv P$$

En el paso 6, la tabla dice $P \lor V \equiv V$ y la expresión tiene $V \lor Q$: la Conmutatividad del $\lor$ queda implícita, como permite el formato.

> **Duda frecuente — ¿por qué la Absorción está en la tabla si se demuestra con otras leyes?** Por comodidad: es un atajo que ahorra cinco pasos cada vez que aparece. Un sistema de axiomas de trabajo puede incluir leyes que se deducen de otras; el Contrarrecíproco, por ejemplo, también sale de la Implicación, la Conmutatividad y la Doble negación.
{: .note }

> **Duda frecuente — ¿$\land$ es como la multiplicación y $\lor$ como la suma?** Solo en parte. Con $V = 1$ y $F = 0$, la Identidad y la Dominación del $\land$ se leen como $x \cdot 1 = x$ y $x \cdot 0 = 0$, y la Identidad del $\lor$ como $x + 0 = x$. La analogía se rompe en el $\lor$: $V \lor V \equiv V$, pero $1 + 1 = 2$. Tampoco valen así la Idempotencia y la Distributividad del $\lor$, ni las leyes de De Morgan, entre otras. Sirve para recordar; no para justificar un paso.
{: .note }

**Su turno.** Demuestre con el formato afirmación–razón la otra forma de la Absorción, $P \lor (P \land Q) \equiv P$, sin usar la Absorción.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $P \lor (P \land Q)$ | Lado izquierdo |
| 2 | $(P \lor P) \land (P \lor Q)$ | Distributividad para el $\lor$ en (1) |
| 3 | $P \land (P \lor Q)$ | Idempotencia para el $\lor$ en (2) |
| 4 | $(P \lor F) \land (P \lor Q)$ | Identidad para el $\lor$ (D→I) en (3) |
| 5 | $P \lor (F \land Q)$ | Distributividad para el $\lor$ (D→I) en (4) |
| 6 | $P \lor F$ | Dominación para el $\land$ en (5) |
| 7 | $P$ | Identidad para el $\lor$ en (6) |
{: .tabla-razon }

$\therefore\; P \lor (P \land Q) \equiv P$. Es la cadena del ejemplo con $\land$ y $\lor$ intercambiados, y $V$ y $F$ también.

</details>

**Para fijar:** una demostración axiomática es una tabla en la que cada fila sale de la anterior por una sola ley, nombrada con su columna y su paso.

---

# Parte IV — Demostrar y simplificar

*Lectura: unos 7 minutos.*

Ya se sabe escribir una demostración. Falta saber por dónde empezar: con trece leyes, casi siempre hay varias que se pueden aplicar, y no todas acercan a la meta. Esta Parte da un procedimiento y lo aplica a los primeros ejemplos.

**Simplificar** una expresión es transformarla, con las leyes, en una equivalente sin $\rightarrow$ ni $\leftrightarrow$ y, cuando se puede, con menos conectivos, hasta que ya no se le pueda aplicar ninguna ley que la reduzca.

> **Estrategia — Demostrar o simplificar con la tabla de identidades.**
>
> 1. Fije la meta: llegar al otro lado (equivalencia), a $V$ (tautología), a $F$ (contradicción) o a una forma más simple.
> 2. Escriba en la fila 1 el lado más complejo («Lado izquierdo») o la expresión dada («Expresión original»).
> 3. **Regla de oro:** fuera de la Implicación, el Contrarrecíproco y la Equivalencia, ninguna ley de la tabla tiene $\rightarrow$ o $\leftrightarrow$ en su forma. Quite las flechas primero (Implicación, Equivalencia).
> 4. Lleve las negaciones hacia adentro (De Morgan, Doble negación).
> 5. Busque $X$ junto a $\neg X$ (Complemento), una repetición (Idempotencia, Absorción) o una constante (Identidad, Dominación). Si no aparece nada, distribuya o factorice (Distributividad), reordenando $\land$ y $\lor$ si hace falta (Conmutatividad, Asociatividad).
> 6. Si un bloque se repite sin cambiar, trátelo como una sola letra (sustitución).
> 7. Una ley por fila; copie igual todo lo que la ley no toca.
> 8. Si llega a la meta, cierre con $\therefore$. Si no llega, no concluya nada: busque filas testigo con la tabla de verdad (Parte VI).
{: .tip }

![Diagrama de flujo de la Estrategia. Se fija la meta. ¿Hay flechas? Se aplica Implicación o Equivalencia. ¿Hay negaciones sobre un paréntesis? De Morgan y Doble negación. ¿Aparece X con no X, una repetición o una constante? Se aplica la ley que reduce; si no, se distribuye o se factoriza. ¿Se llegó a la meta? Si sí, termina. Si no y ya no quedan leyes que reduzcan, se buscan filas testigo.]({{ '/assets/images/lessons/mod1/clase4/f3-estrategia.svg' | relative_url }})

*Figura 3. La Estrategia como diagrama de flujo: primero las flechas, luego las negaciones, luego lo que reduce.*

Como muestra la Figura 3, los pasos 3 a 5 agrupan las trece leyes en cuatro familias: las que tratan las flechas (Implicación, Contrarrecíproco, Equivalencia), las de la negación (Doble negación, De Morgan, Complemento), las que reducen (Idempotencia, Absorción, Identidad, Dominación) y las que reordenan o reparten (Conmutatividad, Asociatividad, Distributividad).

**Ejemplo resuelto (cálculo) — Ejemplo 1: una negación de una disyunción.** Demuestre que $\neg((\neg p \lor \neg q) \lor \neg q) \equiv p \land q$.

No hay flechas. Antes de abrir la negación de fuera conviene juntar los dos $\neg q$: la Asociatividad (leída al revés) los pone en el mismo paréntesis y la Idempotencia los reduce. Luego De Morgan y la Doble negación.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg((\neg p \lor \neg q) \lor \neg q)$ | Lado izquierdo |
| 2 | $\neg(\neg p \lor (\neg q \lor \neg q))$ | Asociatividad para el $\lor$ (D→I) en (1) |
| 3 | $\neg(\neg p \lor \neg q)$ | Idempotencia para el $\lor$ en (2) |
| 4 | $\neg(\neg p) \land \neg(\neg q)$ | De Morgan para el $\lor$ en (3) |
| 5 | $p \land q$ | Doble negación en (4) (×2) |
{: .tabla-razon }

$$\therefore\; \neg((\neg p \lor \neg q) \lor \neg q) \equiv p \land q$$

**Ejemplo resuelto (cálculo) — Ejemplo 2: simplificar factorizando.** Simplifique $(p \lor \neg q) \land (\neg p \lor \neg q)$.

Los dos paréntesis comparten $\neg q$: es el lado derecho de la Distributividad para el $\lor$, y leída al revés lo saca como factor común. Aparece $p \land \neg p$, un Complemento.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(p \lor \neg q) \land (\neg p \lor \neg q)$ | Expresión original |
| 2 | $\neg q \lor (p \land \neg p)$ | Distributividad para el $\lor$ (D→I) en (1) |
| 3 | $\neg q \lor F$ | Complemento para el $\land$ en (2) |
| 4 | $\neg q$ | Identidad para el $\lor$ en (3) |
{: .tabla-razon }

La expresión se simplifica a $\neg q$: de seis conectivos se pasa a uno, y a $\neg q$ ya no se le puede aplicar ninguna ley que la reduzca.

**Ejemplo resuelto (cálculo) — Ejemplo 3: dos condicionales anidados.** Demuestre que $p \rightarrow (q \rightarrow r) \equiv (p \land q) \rightarrow r$.

Regla de oro: dos flechas, dos Implicaciones. Luego se agrupa $\neg p \lor \neg q$, De Morgan (al revés) lo convierte en $\neg(p \land q)$, y la Implicación (al revés) devuelve una sola flecha: es la sustitución de la Parte II.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $p \rightarrow (q \rightarrow r)$ | Lado izquierdo |
| 2 | $\neg p \lor (q \rightarrow r)$ | Implicación en (1) |
| 3 | $\neg p \lor (\neg q \lor r)$ | Implicación en (2) |
| 4 | $(\neg p \lor \neg q) \lor r$ | Asociatividad para el $\lor$ en (3) |
| 5 | $\neg(p \land q) \lor r$ | De Morgan para el $\land$ (D→I) en (4) |
| 6 | $(p \land q) \rightarrow r$ | Implicación (D→I) en (5) |
{: .tabla-razon }

$$\therefore\; p \rightarrow (q \rightarrow r) \equiv (p \land q) \rightarrow r$$

Antes de continuar, pregúntese: ¿por qué casi siempre conviene aplicar la Implicación como primer paso?

<details markdown="1">
<summary>Ver la respuesta</summary>

Porque, fuera de la Implicación, el Contrarrecíproco y la Equivalencia, ninguna ley de la tabla tiene $\rightarrow$ o $\leftrightarrow$ en su forma: mientras la flecha siga, casi ninguna ley se puede aplicar a ese bloque. La flecha no congela toda la expresión: una ley puede aplicarse a otra parte, y el Ejemplo 4 de la Parte V trabaja once filas seguidas (de la 3 a la 13) con $\neg(p \rightarrow q)$ intacto.

</details>

**Ejemplo resuelto (modelado) — Expediente, Fase 4: La ecuación.** *Se retoman $R$, $L$ y $D$ de «El caso — La ecuación de Holmes».*

Holmes escribe sus dos condiciones necesarias: $R \rightarrow L$ (sin llave no hay robo) y $R \rightarrow D$ (sin dejar el salón no hay robo). Sabe las dos a la vez, así que su conjunción es verdadera. Con las leyes, la transforma:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(R \rightarrow L) \land (R \rightarrow D)$ | Lado izquierdo |
| 2 | $(\neg R \lor L) \land (\neg R \lor D)$ | Implicación en (1) (×2) |
| 3 | $\neg R \lor (L \land D)$ | Distributividad para el $\lor$ (D→I) en (2) |
| 4 | $R \rightarrow (L \land D)$ | Implicación (D→I) en (3) |
| 5 | $\neg(L \land D) \rightarrow \neg R$ | Contrarrecíproco en (4) |
| 6 | $(\neg L \lor \neg D) \rightarrow \neg R$ | De Morgan para el $\land$ en (5) |
{: .tabla-razon }

$$\therefore\; (R \rightarrow L) \land (R \rightarrow D) \equiv (\neg L \lor \neg D) \rightarrow \neg R$$

El paso 4 dice que el ladrón tuvo que cumplir las dos condiciones a la vez; el paso 6, en palabras: «si alguien no tuvo la llave, o no dejó el salón, no robó el broche». En el paso 6 la ley se aplica dentro del antecedente: una ley vale sobre cualquier parte de la expresión, también dentro de una flecha. Lo que nunca se hace es reordenar los dos lados de la flecha.

*«Ahí está mi ecuación»*, dice Holmes. *«Si puedo demostrar que un sospechoso no tuvo, a la vez, la llave y la ausencia del salón, queda descartado de inmediato.»*

**Su turno.** Simplifique $(p \lor q) \land (\neg p \lor q)$ con el formato afirmación–razón.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(p \lor q) \land (\neg p \lor q)$ | Expresión original |
| 2 | $q \lor (p \land \neg p)$ | Distributividad para el $\lor$ (D→I) en (1) |
| 3 | $q \lor F$ | Complemento para el $\land$ en (2) |
| 4 | $q$ | Identidad para el $\lor$ en (3) |
{: .tabla-razon }

Es el Ejemplo 2 con $q$ en lugar de $\neg q$.

</details>

<details markdown="1">
<summary>Más ejemplos resueltos: una doble negación escondida y un condicional que se reescribe</summary>

**Ejemplo resuelto (cálculo) — una doble negación escondida.** Demuestre que $\neg(p \lor (\neg p \land q)) \equiv \neg p \land \neg q$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg(p \lor (\neg p \land q))$ | Lado izquierdo |
| 2 | $\neg p \land \neg(\neg p \land q)$ | De Morgan para el $\lor$ en (1) |
| 3 | $\neg p \land (\neg(\neg p) \lor \neg q)$ | De Morgan para el $\land$ en (2) |
| 4 | $\neg p \land (p \lor \neg q)$ | Doble negación en (3) |
| 5 | $(\neg p \land p) \lor (\neg p \land \neg q)$ | Distributividad para el $\land$ en (4) |
| 6 | $F \lor (\neg p \land \neg q)$ | Complemento para el $\land$ en (5) |
| 7 | $\neg p \land \neg q$ | Identidad para el $\lor$ en (6) |
{: .tabla-razon }

$\therefore\; \neg(p \lor (\neg p \land q)) \equiv \neg p \land \neg q$. En los pasos 6 y 7, la Conmutatividad queda implícita ($\neg p \land p$ y $F \lor X$).

**Ejemplo resuelto (cálculo) — un condicional que se reescribe.** Demuestre que $p \rightarrow (q \lor \neg r) \equiv (r \land p) \rightarrow q$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $p \rightarrow (q \lor \neg r)$ | Lado izquierdo |
| 2 | $\neg p \lor (q \lor \neg r)$ | Implicación en (1) |
| 3 | $\neg(r \land p) \lor q$ | De Morgan para el $\land$ (D→I) en (2) |
| 4 | $(r \land p) \rightarrow q$ | Implicación (D→I) en (3) |
{: .tabla-razon }

$\therefore\; p \rightarrow (q \lor \neg r) \equiv (r \land p) \rightarrow q$. En el paso 3 se reordenan antes los tres términos del $\lor$, $(\neg r \lor \neg p) \lor q$ (Conmutatividad y Asociatividad implícitas), para que De Morgan los encuentre juntos.

</details>

**Para fijar:** primero las flechas, luego las negaciones, luego lo que reduce; una ley por fila, y lo que la ley no toca se copia igual.

---

# Parte V — Demostrar una tautología

*Lectura: unos 6 minutos.*

Una fórmula es tautología si vale 1 en todas las filas, es decir, si equivale a la constante $V$. Con las leyes, demostrarlo es construir una cadena que termine en $V$.

**Ejemplo resuelto (justificación) — una tautología corta.** Demuestre que $(p \land q) \rightarrow (q \lor p)$ es una tautología.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(p \land q) \rightarrow (q \lor p)$ | Lado izquierdo |
| 2 | $\neg(p \land q) \lor (q \lor p)$ | Implicación en (1) |
| 3 | $(\neg p \lor \neg q) \lor (q \lor p)$ | De Morgan para el $\land$ en (2) |
| 4 | $V \lor V$ | Complemento para el $\lor$ en (3) (×2) |
| 5 | $V$ | Dominación para el $\lor$ en (4) |
{: .tabla-razon }

$\therefore\; (p \land q) \rightarrow (q \lor p) \equiv V$: es una tautología. En el paso 4 se reordenan antes los cuatro términos, $(\neg p \lor p) \lor (\neg q \lor q)$ (Conmutatividad y Asociatividad del $\lor$, implícitas), y cada par da $V$.

**Ejemplo resuelto (justificación) — Ejemplo 4: la cadena larga.** Demuestre que esta fórmula es una tautología:

$$((p \rightarrow q) \land (q \rightarrow r)) \rightarrow (p \rightarrow r)$$

Es la demostración más larga de la lección: 19 pasos. Se lee en tres tramos, cada uno con una meta.

*Tramo 1 (pasos 1 a 7): quitar las flechas de fuera y abrir la negación.*

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $((p \rightarrow q) \land (q \rightarrow r)) \rightarrow (p \rightarrow r)$ | Lado izquierdo |
| 2 | $\neg((p \rightarrow q) \land (q \rightarrow r)) \lor (p \rightarrow r)$ | Implicación en (1) |
| 3 | $(\neg(p \rightarrow q) \lor \neg(q \rightarrow r)) \lor (p \rightarrow r)$ | De Morgan para el $\land$ en (2) |
| 4 | $\neg(p \rightarrow q) \lor (\neg(q \rightarrow r) \lor (p \rightarrow r))$ | Asociatividad para el $\lor$ (D→I) en (3) |
| 5 | $\neg(p \rightarrow q) \lor (\neg(\neg q \lor r) \lor (\neg p \lor r))$ | Implicación en (4) (×2) |
| 6 | $\neg(p \rightarrow q) \lor ((\neg(\neg q) \land \neg r) \lor (\neg p \lor r))$ | De Morgan para el $\lor$ en (5) |
| 7 | $\neg(p \rightarrow q) \lor ((q \land \neg r) \lor (\neg p \lor r))$ | Doble negación en (6) |
{: .tabla-razon }

**Qué conviene observar.** $\neg(p \rightarrow q)$ no se toca; la Implicación se aplica en los dos lugares donde ayuda.

*Tramo 2 (pasos 8 a 13): distribuir y hacer aparecer $V$.* Desde el paso 8, $A = \neg(p \rightarrow q)$ y $C = q \lor (\neg p \lor r)$, que aparece al distribuir, son bloques que no cambian hasta el paso 13: se escriben como una sola letra (sustitución).

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 8 | $A \lor (C \land (\neg r \lor (\neg p \lor r)))$ | Distributividad para el $\lor$ en (7) |
| 9 | $A \lor (C \land ((\neg p \lor \neg r) \lor r))$ | Asociatividad para el $\lor$ en (8) |
| 10 | $A \lor (C \land (\neg p \lor (\neg r \lor r)))$ | Asociatividad para el $\lor$ (D→I) en (9) |
| 11 | $A \lor (C \land (\neg p \lor V))$ | Complemento para el $\lor$ en (10) |
| 12 | $A \lor (C \land V)$ | Dominación para el $\lor$ en (11) |
| 13 | $A \lor C$ | Identidad para el $\land$ en (12) |
{: .tabla-razon }

**Qué conviene observar.** En el paso 8, el bloque $\neg p \lor r$ se reparte a los dos términos de $q \land \neg r$; el segundo término contiene $\neg r$ y $r$, y eso lo lleva a $V$. En los pasos 8 y 9 el orden de los términos del $\lor$ cambia sin fila propia: la Conmutatividad queda implícita, como permite la Parte III.

*Tramo 3 (pasos 14 a 19): juntar una fórmula con su negación.*

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 14 | $\neg(\neg p \lor q) \lor (q \lor (\neg p \lor r))$ | Implicación en (13) |
| 15 | $\neg(\neg p \lor q) \lor ((q \lor \neg p) \lor r)$ | Asociatividad para el $\lor$ en (14) |
| 16 | $\neg(\neg p \lor q) \lor ((\neg p \lor q) \lor r)$ | Conmutatividad para el $\lor$ en (15) |
| 17 | $(\neg(\neg p \lor q) \lor (\neg p \lor q)) \lor r$ | Asociatividad para el $\lor$ en (16) |
| 18 | $V \lor r$ | Complemento para el $\lor$ en (17) |
| 19 | $V$ | Dominación para el $\lor$ en (18) |
{: .tabla-razon }

$\therefore\; ((p \rightarrow q) \land (q \rightarrow r)) \rightarrow (p \rightarrow r) \equiv V$: es una tautología.

**Qué conviene observar.** En el paso 14, $A$ se abre con la Implicación y $C$ se escribe de nuevo; entonces aparecen $\neg p \lor q$ y su negación, y el Complemento cierra la cadena. Un bloque con nombre es una ayuda para leer: se puede abrir cuando hace falta. La Conmutatividad del paso 16 tiene fila propia porque es lo único que cambia en esa fila.

> **Error común — perder la negación al sustituir.** Un intento frecuente del Ejemplo 4 cambia, en el paso 5, $\neg(q \rightarrow r)$ por $\neg r \rightarrow \neg q$ y lo justifica como «Contrarrecíproco». Es falso: la ley cambia $q \rightarrow r$ por $\neg r \rightarrow \neg q$, y dentro de un $\neg$ el $\neg$ se queda: $\neg(q \rightarrow r) \equiv \neg(\neg r \rightarrow \neg q)$. La regla $\neg(P \rightarrow Q) \equiv \neg Q \rightarrow \neg P$ no está en la tabla y no vale: con $p = q = 1$ y $r = 0$, la fila 4 vale 1 y la fila 5 escrita así vale 0. Si más adelante se comete el mismo error con $\neg(p \rightarrow q)$, los dos errores se compensan y la cadena llega a $V$. Llegar a $V$ no salva un paso falso: una cadena con un paso falso no demuestra nada. El Ejemplo 6 de la Parte VI muestra por qué esa sustitución nunca vale.
{: .warning }

**Su turno.** Demuestre que $((p \rightarrow q) \land \neg q) \rightarrow \neg p$ es una tautología.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $((p \rightarrow q) \land \neg q) \rightarrow \neg p$ | Lado izquierdo |
| 2 | $((\neg p \lor q) \land \neg q) \rightarrow \neg p$ | Implicación en (1) |
| 3 | $\neg((\neg p \lor q) \land \neg q) \lor \neg p$ | Implicación en (2) |
| 4 | $(\neg(\neg p \lor q) \lor \neg(\neg q)) \lor \neg p$ | De Morgan para el $\land$ en (3) |
| 5 | $(\neg(\neg p \lor q) \lor q) \lor \neg p$ | Doble negación en (4) |
| 6 | $\neg(\neg p \lor q) \lor (q \lor \neg p)$ | Asociatividad para el $\lor$ (D→I) en (5) |
| 7 | $\neg(\neg p \lor q) \lor (\neg p \lor q)$ | Conmutatividad para el $\lor$ en (6) |
| 8 | $V$ | Complemento para el $\lor$ en (7) |
{: .tabla-razon }

$\therefore$ es una tautología. Como en el tramo 3 del Ejemplo 4, la cadena junta $\neg p \lor q$ con su negación.

</details>

**Para fijar:** una tautología se demuestra llegando a $V$ con pasos válidos; un paso falso invalida la cadena aunque termine en $V$.

---

# Parte VI — Contradicciones, contingencias y refutaciones

*Lectura: unos 7 minutos.*

Si la cadena llega a $F$, la fórmula es una contradicción. Pero puede que no llegue ni a $V$ ni a $F$. Esta Parte enseña qué se puede concluir entonces y qué no.

**Problema guiado.** Simplifique $(p \rightarrow q) \land (p \land \neg q)$.

**Paso 1 — Quitar la flecha.** Por Implicación: $(\neg p \lor q) \land (p \land \neg q)$.

**Paso 2 — Distribuir sobre el segundo factor.** Por Distributividad para el $\land$, con $p \land \neg q$ como el bloque que se reparte: $(\neg p \land (p \land \neg q)) \lor (q \land (p \land \neg q))$.

**Paso 3 — Reducir cada mitad.** En la primera mitad, reagrupando (Asociatividad y Conmutatividad del $\land$, implícitas), aparece $\neg p \land p$; en la segunda, $q \land \neg q$. Los dos son Complemento, $F$, y luego la Dominación del $\land$ ($F \land \neg q \equiv F$ y $p \land F \equiv F$) deja cada mitad en $F$.

**Paso 4 — Complete usted el último paso.** Con las dos mitades en $F$, la expresión es $F \lor F$. ¿Qué ley se aplica aquí, y a qué se simplifica?

<details markdown="1">
<summary>Ver la respuesta</summary>

Por Idempotencia para el $\lor$ (o por Identidad para el $\lor$, con $P = F$): $F \lor F \equiv F$. La expresión original es una **contradicción**.

</details>

**Ejemplo resuelto (justificación) — Ejemplo 5: una cadena que no llega a $V$.** ¿Es $(\neg p \land (p \rightarrow q)) \rightarrow \neg q$ una tautología?

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(\neg p \land (p \rightarrow q)) \rightarrow \neg q$ | Lado izquierdo |
| 2 | $(\neg p \land (\neg p \lor q)) \rightarrow \neg q$ | Implicación en (1) |
| 3 | $((\neg p \lor F) \land (\neg p \lor q)) \rightarrow \neg q$ | Identidad para el $\lor$ (D→I) en (2) |
| 4 | $(\neg p \lor (F \land q)) \rightarrow \neg q$ | Distributividad para el $\lor$ (D→I) en (3) |
| 5 | $(\neg p \lor F) \rightarrow \neg q$ | Dominación para el $\land$ en (4) |
| 6 | $\neg p \rightarrow \neg q$ | Identidad para el $\lor$ en (5) |
{: .tabla-razon }

La cadena es válida, pero no llega a $V$: llega a $\neg p \rightarrow \neg q$, el inverso de $p \rightarrow q$ ([lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte III). Eso, solo, no decide nada. Lo decide la tabla, con dos filas testigo:

- con $p = 0$, $q = 1$: $\neg p \rightarrow \neg q$ es $1 \rightarrow 0$, que vale 0;
- con $p = 1$, $q = 1$: $\neg p \rightarrow \neg q$ es $0 \rightarrow 0$, que vale 1.

La fórmula vale 0 en una fila y 1 en otra: es una **contingencia**, no una tautología.

**Qué conviene observar.** Los pasos 3 a 6 rehacen la Absorción, como el ejemplo modelo de la Parte III. Otra ruta, más corta: en (2), $\neg p \land (\neg p \lor q) \equiv \neg p$ por Absorción para el $\land$, y se llega a $\neg p \rightarrow \neg q$ en una línea.

> **Error común — «no llegué a $V$, luego es contingencia».** Que una cadena no llegue a $V$ ni a $F$ no demuestra nada: puede faltar una ley o haber un camino mejor. Para afirmar «contingencia» hacen falta dos filas, una en que la fórmula vale 1 y otra en que vale 0. Para afirmar «no son equivalentes», una fila en que difieren. «Forma distinta» tampoco es prueba: $\neg q \rightarrow \neg p$ y $p \rightarrow q$ se ven distintas y son equivalentes.
{: .warning }

**Ejemplo resuelto (justificación) — Ejemplo 6: la negación de un condicional.** Verdadero o falso: la negación de «Si Susana es la madre de Luis, entonces Ali es su primo» es «Si Ali no es primo de Luis, entonces Susana no es la madre de Luis».

**Paso 1 — Formalizar.** Sea $p$: «Susana es la madre de Luis» y $q$: «Ali es primo de Luis». El enunciado es $p \rightarrow q$; la propuesta es $\neg q \rightarrow \neg p$. La pregunta es si $\neg(p \rightarrow q) \equiv \neg q \rightarrow \neg p$.

**Paso 2 — Transformar la negación.**

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg(p \rightarrow q)$ | Expresión original |
| 2 | $\neg(\neg p \lor q)$ | Implicación en (1) |
| 3 | $\neg(\neg p) \land \neg q$ | De Morgan para el $\lor$ en (2) |
| 4 | $p \land \neg q$ | Doble negación en (3) |
{: .tabla-razon }

**Paso 3 — Mirar la propuesta.** Por Contrarrecíproco (D→I), $\neg q \rightarrow \neg p \equiv p \rightarrow q$: la «negación» propuesta es el enunciado original. La tabla lo confirma:

| $p$ | $q$ | $\neg(p \rightarrow q)$ | $\neg q \rightarrow \neg p$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | **0** | **1** |
| 0 | 1 | **0** | **1** |
| 1 | 0 | **1** | **0** |
| 1 | 1 | **0** | **1** |
{: .tabla-verdad }

En la primera fila ($p = 0$, $q = 0$) las columnas difieren. Basta ese único contraejemplo para descartar la equivalencia; aquí difieren las cuatro filas, como pasa siempre entre una fórmula y su negación.

**Resultado: la afirmación es falsa.** La negación de $p \rightarrow q$ no es ninguna de sus variantes (recíproco, inverso, contrarrecíproco): es $p \land \neg q$, «Susana es la madre de Luis y Ali no es su primo». Es el paso falso del Error común de la Parte V.

**Ejemplo resuelto (modelado) — Expediente, Fase 5: lo que haría falsa la ecuación.** *Se retoma la ecuación de la Fase 4.*

¿Qué tendría que pasar para que la ecuación $(\neg L \lor \neg D) \rightarrow \neg R$ fuera falsa? Holmes niega la ecuación y la simplifica:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg((\neg L \lor \neg D) \rightarrow \neg R)$ | Expresión original |
| 2 | $\neg(\neg(\neg L \lor \neg D) \lor \neg R)$ | Implicación en (1) |
| 3 | $\neg(\neg(\neg L \lor \neg D)) \land \neg(\neg R)$ | De Morgan para el $\lor$ en (2) |
| 4 | $(\neg L \lor \neg D) \land R$ | Doble negación en (3) (×2) |
{: .tabla-razon }

En palabras: alguien robó el broche sin llave, o lo robó sin dejar el salón. Los dos hechos del caso lo descartan: la cerradura no fue forzada y, para llegar al estudio, había que salir del salón ([lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Fase 3). La ecuación no se puede refutar con lo que se sabe.

**Su turno.** ¿La negación de «Si llueve, el patio está mojado» es «Si el patio no está mojado, no llueve»?

<details markdown="1">
<summary>Ver la respuesta</summary>

No. Con $p$: «llueve» y $q$: «el patio está mojado», la propuesta es $\neg q \rightarrow \neg p$, el contrarrecíproco, que equivale al original $p \rightarrow q$. La negación es $p \land \neg q$: «llueve y el patio no está mojado». Testigo: con $p = 0$, $q = 0$, la propuesta vale 1 y la negación vale 0.

</details>

**Para fijar:** una cadena que llega a $F$ prueba una contradicción; una que no llega a $V$ ni a $F$ no prueba nada, y la tabla decide con filas testigo.

---

# 🗂️ Expediente del Broche de Zafiro — La ecuación de Holmes

Con las herramientas de esta lección, Holmes logra dos avances:

1. **Combinar** sus dos condiciones necesarias en una sola fórmula y reescribirla con las leyes: $(R \rightarrow L) \land (R \rightarrow D) \equiv (\neg L \lor \neg D) \rightarrow \neg R$ (Fase 4).
2. **Comprobar** que nada de lo que se sabe hace falsa la ecuación (Fase 5).

El problema es aplicarla. Para Finch, la Srta. Hart dice $\neg D \lor \neg L$: si ella dice la verdad, el antecedente de la ecuación se cumple y Finch queda descartado. El Coronel Whitmore dice $D \land L$: si él dice la verdad, la ecuación no concluye nada, porque tener la llave y haber salido son necesarias, no suficientes (con $L = D = 1$ la ecuación vale 1 tanto con $R = 0$ como con $R = 1$). Y la permanencia del propio Whitmore en el salón solo la atestigua la Srta. Hart, cuya palabra está en entredicho.

*«Tengo la ecuación correcta»*, concluye Holmes, guardando su libreta, *«pero no una forma de decidir, entre dos testimonios que se contradicen, cuál sostiene el peso de una conclusión. Eso no es álgebra de proposiciones: es validez de argumentos. Y ahí es exactamente donde debo mirar a continuación.»*

> **Conexión con computación — un revisor de cadenas en Python.** El buscador de testigos de la 1.3, aplicado a cada paso de una cadena: devuelve el primer paso que cambia la tabla, con su fila testigo, o `None` si todos los pasos son equivalencias.
>
> ```python
> from itertools import product
>
> def implica(a, b):
>     return (not a) or b
>
> def paso_falso(cadena, n):
>     # (paso, fila) del primer paso que cambia la tabla; None si no hay
>     for i in range(1, len(cadena)):
>         for fila in product([0, 1], repeat=n):
>             if bool(cadena[i - 1](*fila)) != bool(cadena[i](*fila)):
>                 return (i + 1, fila)
>     return None
>
> # Fase 4: la ecuacion de Holmes (R: robo, L: llave, D: dejo el salon)
> ecuacion = [
>     lambda R, L, D: implica(R, L) and implica(R, D),
>     lambda R, L, D: ((not R) or L) and ((not R) or D),
>     lambda R, L, D: (not R) or (L and D),
>     lambda R, L, D: implica(R, L and D),
>     lambda R, L, D: implica(not (L and D), not R),
>     lambda R, L, D: implica((not L) or (not D), not R),
> ]
> assert paso_falso(ecuacion, 3) is None
>
> # Paso que pierde la negacion: not (q -> r) por (not r) -> (not q)
> intento = [
>     lambda p, q, r: not implica(q, r),
>     lambda p, q, r: implica(not r, not q),
> ]
> assert paso_falso(intento, 3) == (2, (0, 0, 0))
> ```
>
> El programa comprueba las afirmaciones, no las razones: una fila correcta con la ley mal nombrada pasa.
{: .tip }

¿Cuál de los dos testimonios sostiene una conclusión, y cómo se decide sin adivinar? El nombre del culpable queda para la [lección 1.5]({{ '/lessons/mod1/clase5/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Tabla de identidades | Para justificar cada paso | 13 leyes; $P$, $Q$, $R$ son cualquier fórmula; cada una se lee en los dos sentidos |
| Formato afirmación–razón | Para escribir la demostración | Una ley por fila: «Ley para el $\land$ (o el $\lor$) en (n)», con «(D→I)» si va al revés |
| Regla de oro | Al empezar | Fuera de Implicación, Contrarrecíproco y Equivalencia, ninguna ley tiene flechas: quítelas primero |
| Distributividad no es Absorción | Antes de reducir un paréntesis | La Absorción exige que el bloque de fuera esté, idéntico, dentro |
| Tautología y contradicción | Al clasificar con leyes | La cadena llega a $V$ o a $F$ con pasos válidos |
| Contingencia y no equivalencia | Si la cadena no llega | Dos filas testigo (una da 1, otra 0); una fila en que las fórmulas difieren |
| Negación del condicional | Al negar un condicional | $\neg(p \rightarrow q) \equiv p \land \neg q$; no es ninguna de sus variantes |

## Ejercicios propuestos

Van por Partes, de la II a la VI: la Parte I no tiene ejercicios propios. P12 es el reto. La autoevaluación de esta lección está en [Autoevaluación 04 - 1.4 Enfoque axiomático]({{ '/lessons/mod1/clase4_autoevaluacion/' | relative_url }}).

**Parte II — La tabla de identidades**

**P1.** *(cálculo)* ¿Qué ley, en qué columna y en qué sentido, transforma (a) $\neg p \lor \neg q$ en $\neg(p \land q)$; (b) $r \land (s \lor t)$ en $(r \land s) \lor (r \land t)$?

**P2.** *(modelado)* Escriba una condición equivalente más corta para `if (temperatura_alta and alarma_activa) or (temperatura_alta and not alarma_activa):`, diciendo qué leyes usa.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P1.** (a) De Morgan para el $\land$, leída de derecha a izquierda (D→I). (b) Distributividad para el $\land$, de izquierda a derecha (expandir).

**P2.** Con $t$: «temperatura alta» y $a$: «alarma activa»: $(t \land a) \lor (t \land \neg a) \equiv t \land (a \lor \neg a)$ (Distributividad para el $\land$, D→I) $\equiv t \land V$ (Complemento para el $\lor$) $\equiv t$ (Identidad para el $\land$). La condición es `if temperatura_alta:`.

</details>

**Parte III — Cómo se escribe una demostración**

**P3.** *(justificación)* Demuestre con el formato afirmación–razón que $\neg(p \land \neg q) \equiv p \rightarrow q$.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P3.** (1) $\neg(p \land \neg q)$, Lado izquierdo. (2) $\neg p \lor \neg(\neg q)$, De Morgan para el $\land$ en (1). (3) $\neg p \lor q$, Doble negación en (2). (4) $p \rightarrow q$, Implicación (D→I) en (3).

</details>

**Parte IV — Demostrar y simplificar**

**P4.** *(cálculo)* Simplifique $\neg(\neg p \land \neg q) \lor (p \land q)$.

**P5.** *(cálculo)* Simplifique $p \lor (\neg p \land q)$.

**P6.** *(cálculo)* Reescriba $\neg q \rightarrow (\neg p \lor r)$ como un condicional cuyo antecedente sea $p \land \neg r$.

**P7.** *(modelado)* «El sistema lanza una excepción si el archivo no existe o si los permisos son inválidos, a menos que el modo de recuperación esté activo.» Defina las proposiciones simples, formalice la regla (la receta de «a menos que» está en la [lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte I) y escriba su antecedente con una sola negación.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P4.** $p \lor q$: De Morgan para el $\land$ en el primer término, $(\neg(\neg p) \lor \neg(\neg q)) \lor (p \land q)$; Doble negación (×2), $(p \lor q) \lor (p \land q)$; y, reordenando, Absorción para el $\lor$ ($p \lor (p \land q) \equiv p$).

**P5.** $p \lor q$: Distributividad para el $\lor$, $(p \lor \neg p) \land (p \lor q)$; Complemento para el $\lor$, $V \land (p \lor q)$; Identidad para el $\land$.

**P6.** $(p \land \neg r) \rightarrow q$, en tres pasos:

- Contrarrecíproco: $\neg(\neg p \lor r) \rightarrow \neg(\neg q)$
- De Morgan para el $\lor$: $(\neg(\neg p) \land \neg r) \rightarrow \neg(\neg q)$
- Doble negación (×2): $(p \land \neg r) \rightarrow q$

**P7.** $e$: el archivo existe. $v$: los permisos son válidos. $m$: el modo de recuperación está activo. $x$: se lanza la excepción. Regla: $((\neg e \lor \neg v) \land \neg m) \rightarrow x$. Antecedente: $(\neg e \lor \neg v) \land \neg m \equiv \neg(e \land v) \land \neg m$ (De Morgan para el $\land$, D→I) $\equiv \neg((e \land v) \lor m)$ (De Morgan para el $\lor$, D→I). Regla: $\neg((e \land v) \lor m) \rightarrow x$.

</details>

**Parte V — Demostrar una tautología**

**P8.** *(justificación)* Demuestre que $((p \rightarrow q) \land p) \rightarrow q$ es una tautología.

**P9.** *(justificación)* Demuestre que $(p \land \neg p) \rightarrow q$ es una tautología.

**P10.** *(justificación)* Demuestre que $\neg(p \leftrightarrow q) \equiv (p \land \neg q) \lor (\neg p \land q)$.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P8.** Implicación (×2): $\neg((\neg p \lor q) \land p) \lor q$; De Morgan para el $\land$: $(\neg(\neg p \lor q) \lor \neg p) \lor q$; Asociatividad para el $\lor$ (D→I): $\neg(\neg p \lor q) \lor (\neg p \lor q)$; Complemento para el $\lor$: $V$.

**P9.** Implicación: $\neg(p \land \neg p) \lor q$; De Morgan para el $\land$: $(\neg p \lor \neg(\neg p)) \lor q$; Doble negación: $(\neg p \lor p) \lor q$; Complemento para el $\lor$: $V \lor q$; Dominación para el $\lor$: $V$.

**P10.** Equivalencia: $\neg((p \rightarrow q) \land (q \rightarrow p))$; De Morgan para el $\land$: $\neg(p \rightarrow q) \lor \neg(q \rightarrow p)$; Implicación (×2): $\neg(\neg p \lor q) \lor \neg(\neg q \lor p)$; De Morgan para el $\lor$ (×2): $(\neg(\neg p) \land \neg q) \lor (\neg(\neg q) \land \neg p)$; Doble negación (×2): $(p \land \neg q) \lor (q \land \neg p)$, que es el lado derecho con la Conmutatividad del $\land$ implícita. Es la fórmula de $p \oplus q$ ([lección 1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte II).

</details>

**Parte VI — Contradicciones, contingencias y refutaciones**

**P11.** *(justificación)* Con el enfoque axiomático, determine si $(p \rightarrow q) \lor (q \rightarrow p)$ es una tautología, una contradicción o una contingencia.

**P12.** *(justificación · reto)* Un compañero afirma que $\neg(p \land q) \rightarrow r \equiv (\neg p \land \neg q) \rightarrow r$. Refútelo con una fila testigo y diga qué ley aplicó mal.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P11.** Tautología. Implicación (×2): $(\neg p \lor q) \lor (\neg q \lor p)$; reordenando, Complemento para el $\lor$ (×2): $V \lor V$; Dominación para el $\lor$: $V$.

**P12.** Con $p = 1$, $q = 0$, $r = 0$: $\neg(1 \land 0) = 1$, así que el lado izquierdo es $1 \rightarrow 0 = 0$; $\neg 1 \land \neg 0 = 0$, así que el derecho es $0 \rightarrow 0 = 1$. Difieren: no son equivalentes. El error es la «falsa distributiva» ([lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II): De Morgan da $\neg(p \land q) \equiv \neg p \lor \neg q$, con el conector cambiado.

</details>

**Anote su duda para la clase:** ¿en qué paso de una cadena le costó más decidir qué ley aplicar, y por qué?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.3, Tablas 6 a 8 (equivalencias lógicas) y los ejemplos que construyen equivalencias con ellas.
- Solow, D. (2014). *How to Read and Do Proofs* (6.ª ed.). Wiley. La demostración en prosa y en dos columnas (afirmación–razón).
- Euclides. *Elementos*, edición en línea de D. E. Joyce (Clark University): [mathcs.clarku.edu/~djoyce/elements/elements.html](https://mathcs.clarku.edu/~djoyce/elements/elements.html). En inglés.
- Smullyan, R. M. (1978). *What Is the Name of This Book? The Riddle of Dracula and Other Logical Puzzles*. Prentice-Hall. Los acertijos de caballeros y bribones del Reto Final de la autoevaluación. En inglés.
- MIT OpenCourseWare. *6.042J Mathematics for Computer Science*: [ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/). En inglés.
- Stanford CS103. *Mathematical Foundations of Computing*, lección 3, «Propositional Logic»: [web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03](https://web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03/). En inglés.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
