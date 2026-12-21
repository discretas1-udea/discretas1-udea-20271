---
layout: default
title: 1.2 Tablas de verdad y clasificación de proposiciones
parent: Lógica Proposicional
nav_order: 2
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 1.2 Tablas de verdad y clasificación de proposiciones
{: .no_toc }
### Tabla de verdad, Protocolo de 6 pasos, convención 1 y 0, tautología, contradicción y contingencia
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional*

---

## Cerrando el caso anterior

Esta lección sigue con el caso de la nave *Discovery One*, que se abrió en [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}). El recordatorio de abajo da el contexto necesario.

**Recordatorio mínimo**: la nave *Discovery One*, en ruta a Júpiter, tiene a bordo la computadora **HAL 9000**. HAL reportó un fallo en la unidad AE-35 (el componente que alinea la antena con la Tierra) que Bowman no pudo confirmar con una inspección física.

## El caso — Dónde quedamos

En la lección 1.1, usando axiomas de verdad y jerarquía de operadores, se definió la condición de anomalía

$$
A = H \land \neg D \land \neg C, \qquad \text{con } C = H \land D
$$

y se evaluó **únicamente para el caso observado** ($H=V$, HAL reportó el fallo; $D=F$, la inspección no lo detectó), obteniendo $A=V$. Allí $C$ es el fallo confirmado por el protocolo ($C = H \land D$: HAL lo reporta y la inspección lo detecta), y $A = V$ dice que hay una *discrepancia*: HAL reporta un fallo que la inspección no detecta.

Pero quedó una pregunta sin resolver: **¿es este el único escenario en el que se produce una anomalía, o existen otros?** Evaluar un solo caso no permite responder eso: para saberlo con certeza haría falta revisar **todas** las combinaciones posibles de valores de $H$ y $D$. Esa es exactamente la herramienta que se desarrolla en esta lección: las tablas de verdad.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Axiomas de verdad | Cuándo es verdadero cada uno de los seis operadores: negación, conjunción, disyunción, disyunción exclusiva, condicional y bicondicional | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}) |
| Jerarquía de operadores | En qué orden se agrupan los operadores de una fórmula sin paréntesis (prioridad y asociatividad) | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}) |
| Traducción | Pasar un enunciado a una fórmula, con su diccionario de variables | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}) |

La jerarquía, de mayor a menor prioridad (convención del curso): $\neg$, $\land$, $\lor$, $\oplus$, $\rightarrow$, $\leftrightarrow$; y $p \rightarrow q \rightarrow r$ se agrupa como $p \rightarrow (q \rightarrow r)$.

**Al terminar esta lección, usted podrá:**

- **Construir** la tabla de verdad completa de una proposición de hasta tres variables con el Protocolo de 6 pasos: $2^n$ filas, las entradas en el orden del curso y las columnas auxiliares según la jerarquía.
- **Clasificar** una proposición como tautología, contradicción o contingencia por su columna final, y justificar con una fila testigo que no es tautología (una fila con 0) o que no es contradicción (una fila con 1).
- **Formalizar** una condición de un sistema, decidir con su tabla en cuántos casos se cumple y qué dice su tipo del diseño.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 18 minutos): el caso, la Parte I, la Parte II hasta el Problema guiado, la definición y la Estrategia de la Parte IV, y la tabla y el veredicto del Expediente. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Qué es una tabla de verdad y cómo se construye

*Lectura: unos 7 minutos.*

En la lección 1.1 se evaluó una fórmula con un solo caso de datos. La pregunta del caso pide más: en vez de evaluar un caso, evaluarlos todos, en orden. Para eso sirven las tablas de verdad: permiten evaluar de manera sencilla proposiciones complejas.

> **Tabla de verdad.** Es una herramienta tabular para analizar todos los posibles valores de verdad de una expresión: tiene una fila por cada combinación de valores de sus variables. Las columnas de las variables son las **entradas** de la tabla; las de las subexpresiones intermedias, las **columnas auxiliares**, y la de la expresión completa, la **columna final**.
{: .important }

Para llenar las columnas se usan los axiomas de verdad de la lección 1.1. Este es el repaso, en V y F y con las filas en el orden FF, FV, VF, VV de $p$ y $q$:

| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \oplus q$ | $p \rightarrow q$ | $p \leftrightarrow q$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| F | F | V | F | F | F | V | V |
| F | V | V | F | V | V | V | F |
| V | F | F | F | V | V | F | F |
| V | V | F | V | V | F | V | V |
{: .tabla-verdad }

Cómo se lee cada columna:

- $\neg p$, negación: invierte el valor de verdad.
- $p \land q$, conjunción («y»): V solo cuando las dos son V.
- $p \lor q$, disyunción («o» inclusiva): F solo cuando las dos son F.
- $p \oplus q$, disyunción exclusiva («o» exclusiva): V cuando los valores son distintos.
- $p \rightarrow q$, condicional: F solo con antecedente V y consecuente F.
- $p \leftrightarrow q$, bicondicional: V cuando los valores son iguales.

> **Error común — leer $\lor$ como «o…, pero no ambos».** $p \lor q$ vale V también cuando las dos valen V; $p \oplus q$, no. En la fila $p = V$, $q = V$, $p \lor q = V$ y $p \oplus q = F$: esa fila es la única en que se distinguen.
{: .warning }

Desde aquí, las tablas se escriben en la notación de la ingeniería:

> **Convención — 1 y 0.** En las tablas de verdad de este curso se usa la notación binaria de la ingeniería: **1 para Verdadero y 0 para Falso**. Las filas van en orden binario ascendente: la primera es toda 0 y la última toda 1, como al contar 00, 01, 10, 11.
{: .important }

Es la misma convención de la programación: en Python, `True` y `False` se comportan como 1 y 0 (la Conexión con computación del Expediente lo usa).

Toda tabla se construye con los mismos seis pasos:

> **Estrategia — Protocolo de 6 pasos.**
>
> 1. **Identificar las variables proposicionales:** cuente las letras distintas de la expresión; son $n$.
> 2. **Determinar el número de filas:** $N = 2^n$.
> 3. **Construir las columnas de las variables (Entradas):** cada columna empieza en 0; la primera variable cambia cada $2^{n-1}$ filas, la segunda cada $2^{n-2}$, y la última en cada fila: la variable $i$, contando desde la izquierda, cambia cada $2^{n-i}$ filas.
> 4. **Agregar las columnas auxiliares:** descomponga la fórmula desde el conectivo principal y numere las subexpresiones: ①, ②…
> 5. **Evaluar la expresión paso a paso:** cada columna auxiliar se calcula con columnas ya llenas, de la subexpresión más interna a la más externa, en el orden que fija la jerarquía; la columna de la fórmula completa va al final.
> 6. **Revisar y validar** la tabla completa: ¿hay $N = 2^n$ filas? ¿se respeta el patrón de las entradas? ¿cada columna usa la tabla de su operador?
{: .tip }

![Diagrama de flujo del Protocolo de 6 pasos. De la fórmula se pasa, en orden, a: 1, variables; 2, filas, N igual a 2 a la n; 3, entradas, cada columna empieza en 0; 4, auxiliares, descomponer desde el conectivo principal y numerar; 5, evaluar de la subexpresión más interna a la más externa; 6, revisar y validar. Una pregunta final revisa las filas, el patrón de las entradas y las tablas de los operadores: si algo falla, se vuelve al paso 3; si no, la columna final está lista.]({{ '/assets/images/lessons/mod1/clase2/f1-protocolo.svg' | relative_url }})

*Figura 1. El Protocolo de 6 pasos como diagrama de flujo.*

La Figura 1 muestra el protocolo de arriba abajo; el paso 6 devuelve al paso 3 si la tabla no pasa la revisión.

**Ejemplo resuelto (cálculo) — Ejemplo 1: $P \land \neg P$, paso a paso.** Construya la tabla de verdad de $P \land \neg P$.

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | Una variable, $P$: $n = 1$ | Variables |
| 2 | $N = 2^1 = 2$ filas | Número de filas |
| 3 | Entradas de $P$: 0, 1 | Orden ascendente |
| 4 | Una auxiliar: ① $= \neg P$ | Descomposición |
| 5 | ① vale 1, 0; la final vale 0, 0 | Tablas de $\neg$ y de $\land$ |
| 6 | 2 filas, y cada columna usa su tabla | Validación |

| $P$ | ① $\neg P$ | Final |
|:---:|:---:|:---:|
| 0 | 1 | **0** |
| 1 | 0 | **0** |
{: .tabla-verdad }

La columna final es **0 en ambas filas**: el resultado es siempre falso, sin importar el valor de $P$.

> **Error común — un número de filas distinto de $2^n$, o un patrón mal repartido.** Con 3 variables van 8 filas, no 6 ni 9. Si las entradas no siguen el patrón (la primera variable cambia cada $2^{n-1}$ filas, la segunda cada $2^{n-2}$…), alguna combinación se repite y otra falta. El paso 6 del protocolo existe para atrapar este error.
{: .warning }

**Su turno.** (a) Construya la tabla de verdad de $p \leftrightarrow \neg q$. (b) ¿Cuántas filas requiere la tabla de una expresión con 4 variables distintas?

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) La auxiliar es ① $= \neg q$, y la final, $p \leftrightarrow$ ①.

| $p$ | $q$ | ① $\neg q$ | Final |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | **0** |
| 0 | 1 | 0 | **1** |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 0 | **0** |
{: .tabla-verdad }

(b) $2^4 = 16$ filas.

</details>

**Para fijar:** una tabla de verdad con $n$ variables tiene $2^n$ filas, una por cada combinación de entradas.

---

# Parte II — Dos variables: descomponer antes de llenar

*Lectura: unos 8 minutos.*

Con dos variables la tabla tiene 4 filas, y la fórmula ya tiene varias capas. Antes de llenar columnas conviene descomponerla: así se sabe qué columnas auxiliares hacen falta y en qué orden se llenan.

**Ejemplo resuelto (cálculo) — Ejemplo 2: $(P \rightarrow Q) \rightarrow (\neg P \lor Q)$.** Construya su tabla de verdad.

**Paso 1 — Identificar variables y calcular el número de filas.** Hay dos variables, $P$ y $Q$: $N = 2^2 = 4$ filas.

**Paso 2 — Descomponer desde el conectivo principal.** Los paréntesis dejan en el centro el condicional principal. Su antecedente es ① $= P \rightarrow Q$, y su consecuente, ② $= \neg P \lor Q$. La fórmula completa es ① $\rightarrow$ ②. Para llenar ② hace falta antes la columna de $\neg P$.

![Árbol de la fórmula. Arriba, la columna final, uno condicional dos, que es el conectivo principal. De ella bajan dos ramas: a la izquierda, uno, P condicional Q, con las hojas P y Q; a la derecha, dos, no P o Q, con las ramas no P, que a su vez baja a P, y Q.]({{ '/assets/images/lessons/mod1/clase2/f2-arbol-ejemplo2.svg' | relative_url }})

*Figura 2. El árbol de subexpresiones del ejemplo: cada nodo es una columna de la tabla.*

En la Figura 2, cada nodo que no es una variable es una columna: se llenan de abajo arriba.

**Paso 3 — Llenar las columnas en el orden del árbol.** En orden: ① $= P \rightarrow Q$, $\neg P$, ② $= \neg P \lor Q$ y la final, ① $\rightarrow$ ②.

| $P$ | $Q$ | ① | $\neg P$ | ② | Final |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 1 | **1** |
| 0 | 1 | 1 | 1 | 1 | **1** |
| 1 | 0 | 0 | 0 | 0 | **1** |
| 1 | 1 | 1 | 0 | 1 | **1** |
{: .tabla-verdad }

En la fila $P = 1$, $Q = 0$, la columna ① consulta la tabla del condicional con antecedente 1 y consecuente 0: es la única fila en que un condicional vale 0.

**Paso 4 — Interpretar.** La columna final es **1 en las cuatro filas**: el resultado es siempre verdadero, sin importar los valores de $P$ y $Q$.

**Antes de continuar, pregúntese:** ¿por qué la fórmula da 1 en todas las filas?

<details markdown="1">
<summary>Ver la respuesta</summary>

Compare ① y ②: son iguales fila por fila (1, 1, 0, 1), y un condicional entre dos valores iguales ($1 \rightarrow 1$ o $0 \rightarrow 0$) vale 1. En general, un condicional ① $\rightarrow$ ② da 1 en todas las filas exactamente cuando, en cada fila donde ① vale 1, ② también vale 1.

</details>

> **Error común — quitar paréntesis porque «la jerarquía se encarga».** Los paréntesis del enunciado son parte de la fórmula. $\neg(p \land q)$ y $\neg p \land q$ no tienen la misma tabla: con $p = 0$ y $q = 0$, la primera vale 1 y la segunda 0. Del mismo modo, $(p \rightarrow q) \rightarrow p$ no es $p \rightarrow q \rightarrow p$, que por la convención del curso se agrupa a la derecha, como $p \rightarrow (q \rightarrow p)$: con $p = 0$ y $q = 0$, la primera vale 0 y la segunda 1. Copie la fórmula con todos sus paréntesis antes de descomponerla.
{: .warning }

**Problema guiado.** Complete la última columna de la tabla de $p \land (q \lor \neg p)$. La auxiliar es ① $= q \lor \neg p$, y la final, $p \land$ ①.

| $p$ | $q$ | $\neg p$ | ① | Final |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | ___ |
| 0 | 1 | 1 | 1 | ___ |
| 1 | 0 | 0 | 0 | ___ |
| 1 | 1 | 0 | 1 | ___ |
{: .tabla-verdad }

<details markdown="1">
<summary>Ver la respuesta</summary>

La final es $p \land$ ①: vale 1 exactamente cuando las dos valen 1.

| $p$ | ① | Final |
|:---:|:---:|:---:|
| 0 | 1 | **0** |
| 0 | 1 | **0** |
| 1 | 0 | **0** |
| 1 | 1 | **1** |
{: .tabla-verdad }

</details>

**Ejemplo resuelto (modelado) — el backup de medianoche.** «El backup automático se ejecuta si y solo si es medianoche y no hay una copia ya en curso.» Con $m$: «es medianoche» y $c$: «hay una copia ya en curso», ¿en cuántas de las 4 combinaciones posibles se ejecuta el backup?

**Paso 1 — Formalizar la condición.** La frase dice cuándo se ejecuta: «es medianoche y no hay una copia en curso», es decir, $m \land \neg c$. El «si y solo si» une la acción con su condición completa; no va entre $m$ y $c$.

**Paso 2 — Construir la tabla.** La auxiliar es $\neg c$, y la final, $m \land \neg c$.

| $m$ | $c$ | $\neg c$ | Final |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | **0** |
| 0 | 1 | 0 | **0** |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 0 | **0** |
{: .tabla-verdad }

**Paso 3 — Interpretar.** El backup se ejecuta en **1 de las 4** combinaciones: $m = 1$, $c = 0$.

> **Error común — poner el «si y solo si» entre las condiciones.** Formalizar la regla del backup como $m \leftrightarrow \neg c$ da 1 también con $m = 0$ y $c = 1$: diría que el backup se ejecuta fuera de la medianoche cuando hay una copia en curso. El «si y solo si» une la acción («se ejecuta») con su condición completa, $m \land \neg c$, y lo que se tabula es esa condición.
{: .warning }

**Su turno.** Construya la tabla de verdad de $[(P \rightarrow Q) \land \neg Q] \rightarrow \neg P$.

<details markdown="1">
<summary>Ver la respuesta</summary>

Las columnas, en orden: ① $= P \rightarrow Q$, $\neg Q$, ② $=$ ① $\land \neg Q$, $\neg P$ y la final, ② $\rightarrow \neg P$.

| $P$ | $Q$ | ① | $\neg Q$ | ② | $\neg P$ | Final |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 1 | 1 | **1** |
| 0 | 1 | 1 | 0 | 0 | 1 | **1** |
| 1 | 0 | 0 | 1 | 0 | 0 | **1** |
| 1 | 1 | 1 | 0 | 0 | 0 | **1** |
{: .tabla-verdad }

La columna final es 1 en las cuatro filas. Fíjese en la fila $P = 0$, $Q = 0$: ② vale 1 y $\neg P$ vale 1. En las demás, ② vale 0, y un condicional con antecedente 0 vale 1.

</details>

**Para fijar:** primero se descompone desde el conectivo principal; después se llena columna por columna, de adentro hacia afuera.

---

# Parte III — Tres variables: ocho filas

*Lectura: unos 8 minutos.*

Con tres variables la tabla pasa a $2^3 = 8$ filas, y el paso 3, las entradas, es donde más se tropieza: el patrón es contar en binario de 000 a 111.

![Tres columnas de entradas, P, S y Q, con 8 filas. La columna P tiene cuatro ceros y luego cuatro unos: cambia cada 4 filas. La columna S tiene dos ceros, dos unos, dos ceros y dos unos: cambia cada 2 filas. La columna Q alterna 0 y 1: cambia en cada fila. La primera fila es 000 y la última 111.]({{ '/assets/images/lessons/mod1/clase2/f3-entradas-tres-variables.svg' | relative_url }})

*Figura 3. El patrón de las entradas con tres variables: la primera cambia cada 4 filas, la segunda cada 2 y la última en cada fila.*

La Figura 3 es la parte izquierda de cualquier tabla de tres variables: las columnas auxiliares se agregan a su derecha.

> **Duda frecuente — ¿en qué orden pongo las variables?** Cualquier orden da una tabla correcta si cubre las 8 combinaciones. En este curso se usa el orden en que las variables aparecen al leer la fórmula ($P$, $S$, $Q$ en el Ejemplo 3), para que dos tablas se puedan comparar fila por fila.
{: .note }

**Ejemplo resuelto (cálculo) — Ejemplo 3: $P \lor S \rightarrow (Q \lor \neg P)$.** Construya su tabla de verdad.

**Paso 1 — Variables y filas.** $P$, $S$ y $Q$: $N = 2^3 = 8$ filas.

**Paso 2 — Descomponer.** Por la jerarquía, $\lor$ va antes que $\rightarrow$: el conectivo principal es el condicional. Su antecedente es ① $= P \lor S$, y su consecuente, ② $= Q \lor \neg P$. La final es ① $\rightarrow$ ②.

**Paso 3 — Llenar.**

| $P$ | $S$ | $Q$ | ① | $\neg P$ | ② | Final |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 | 1 | **1** |
| 0 | 0 | 1 | 0 | 1 | 1 | **1** |
| 0 | 1 | 0 | 1 | 1 | 1 | **1** |
| 0 | 1 | 1 | 1 | 1 | 1 | **1** |
| 1 | 0 | 0 | 1 | 0 | 0 | **0** |
| 1 | 0 | 1 | 1 | 0 | 1 | **1** |
| 1 | 1 | 0 | 1 | 0 | 0 | **0** |
| 1 | 1 | 1 | 1 | 0 | 1 | **1** |
{: .tabla-verdad }

**Paso 4 — Interpretar.** La columna final no es constante: vale 0 en las filas $P = 1$, $S = 0$, $Q = 0$ y $P = 1$, $S = 1$, $Q = 0$, y 1 en las otras seis. Así se lee la fila de $P = 1$, $S = 0$, $Q = 0$:

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | $\neg P = 0$ | Tabla de $\neg$ |
| 2 | ① $= 1 \lor 0 = 1$ | Tabla de $\lor$ |
| 3 | ② $= 0 \lor 0 = 0$ | Tabla de $\lor$ |
| 4 | Final $= 1 \rightarrow 0 = 0$ | Antecedente 1, consecuente 0 |

**Ejemplo resuelto (justificación) — Ejemplo 4: $(P \rightarrow Q) \land (Q \rightarrow R) \rightarrow (P \rightarrow R)$.** Construya su tabla y justifique por qué la columna final es toda 1.

**Paso 1 — Descomponer.** Las auxiliares son ① $= P \rightarrow Q$, ② $= Q \rightarrow R$ y ③ $= P \rightarrow R$. Por la jerarquía, $\land$ va antes que $\rightarrow$: ④ $=$ ① $\land$ ② es el antecedente del condicional principal, y ③ su consecuente. La final es ④ $\rightarrow$ ③.

**Paso 2 — Llenar.** Las cabeceras ① a ④ son las de la leyenda del paso 1.

| $P$ | $Q$ | $R$ | ① | ② | ③ | ④ | Final |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 | **1** |
| 0 | 0 | 1 | 1 | 1 | 1 | 1 | **1** |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 | **1** |
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | **1** |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | **1** |
| 1 | 0 | 1 | 0 | 1 | 1 | 0 | **1** |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | **1** |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | **1** |
{: .tabla-verdad }

**Paso 3 — Justificar.** Un condicional solo vale 0 con antecedente 1 y consecuente 0. Basta revisar las filas con ④ $= 1$: son 000, 001, 011 y 111, y en las cuatro ③ también vale 1. En las otras cuatro, ④ vale 0 y el condicional vale 1.

> **Error común — invertir antecedente y consecuente.** En el Ejemplo 4, la jerarquía hace de ④ el antecedente y de ③ el consecuente. Leído al revés, ③ $\rightarrow$ ④ vale 0 en la fila $P = 0$, $Q = 1$, $R = 0$ (allí ③ $= 1$ y ④ $= 0$), y la fórmula dejaría de dar 1 en todas las filas. El antecedente es lo que queda antes de la flecha principal.
{: .warning }

**Ejemplo resuelto (modelado) — la alarma de humo.** «La alarma se activa si el sensor de humo detecta algo y el sistema no está en modo de prueba, o si se presiona el botón de pánico.» Con $s$: «el sensor detecta algo», $t$: «el sistema está en modo de prueba» y $b$: «se presiona el botón de pánico», ¿en cuántas de las 8 combinaciones se activa la alarma?

**Paso 1 — Formalizar.** $s \land \neg t \lor b$, que por la jerarquía se agrupa como $(s \land \neg t) \lor b$.

**Paso 2 — Construir la tabla.** ① $= s \land \neg t$; la final es ① $\lor b$.

| $s$ | $t$ | $b$ | $\neg t$ | ① | Final |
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

**Paso 3 — Interpretar.** La alarma se activa en **5 de las 8** combinaciones: todas menos aquellas en que $b = 0$ y, a la vez, $s = 0$ o $t = 1$.

**Su turno.** Construya la tabla de verdad de $R \land S \rightarrow \neg T$ y diga en qué filas vale 0.

<details markdown="1">
<summary>Ver la respuesta</summary>

Por la jerarquía, $(R \land S) \rightarrow \neg T$. En el orden de $R$, $S$, $T$ de 000 a 111: ① $= R \land S$ vale 0, 0, 0, 0, 0, 0, 1, 1; $\neg T$ vale 1, 0, 1, 0, 1, 0, 1, 0, y la final, ① $\rightarrow \neg T$, vale 1, 1, 1, 1, 1, 1, 1, 0.

Vale 0 solo en la última fila, $R = S = T = 1$: es la única con antecedente 1 y consecuente 0.

</details>

**Para fijar:** con $n$ variables, la primera cambia cada $2^{n-1}$ filas y la última en cada fila.

---

# Parte IV — Tautología, contradicción y contingencia

*Lectura: unos 7 minutos.*

Cuando escribe una condición en código (`if temperatura > 90:`) o diseña una condición de seguridad en un sistema, generalmente espera que a veces se cumpla y a veces no, dependiendo del estado real del sistema. Si al analizarla descubre que en su forma proposicional siempre se cumple, o que nunca se cumple, eso casi nunca es un caso especial afortunado: casi siempre es señal de un error de lógica. Una condición de seguridad que siempre se cumple da una falsa sensación de estar «siempre verificando», cuando en realidad no evalúa nada. Una condición que nunca se cumple vuelve inalcanzable todo el código que depende de ella: es lo que en programación se conoce como **código muerto**, una rama que nunca se ejecutará, sin importar la entrada. Muchos compiladores y herramientas de análisis estático advierten de estos patrones («condición siempre verdadera» o «siempre falsa») precisamente porque casi nunca son intencionales.

> **Tautología, contradicción y contingencia.** Según su valor de verdad en todas sus posibles interpretaciones (las filas de su tabla de verdad), una proposición compuesta es:
>
> - una **tautología** si su columna final es toda 1;
> - una **contradicción** si su columna final es toda 0;
> - una **contingencia** si su columna final tiene al menos un 1 y al menos un 0.
{: .important }

Ya vio los tres tipos sin nombrarlos. El Ejemplo 1, $P \land \neg P$, es una contradicción; el Ejemplo 2, $(P \rightarrow Q) \rightarrow (\neg P \lor Q)$, y el Ejemplo 4 son tautologías, y el Ejemplo 3, $P \lor S \rightarrow (Q \lor \neg P)$, es una contingencia: vale 0 en dos filas y 1 en las otras seis (los Ejemplos 3 y 4 están en la Parte III).

> **Estrategia — Clasificar una proposición.**
>
> 1. Construya la tabla con el Protocolo de 6 pasos.
> 2. Mire solo la columna final: toda 1, tautología; toda 0, contradicción; con 1 y 0, contingencia.
> 3. Para negar que sea tautología o contradicción basta una fila: una fila con 0 prueba que no es tautología, y una fila con 1 prueba que no es contradicción. Esa fila sirve de testigo. Para negar que sea contingencia no basta una fila: hay que ver la columna entera.
{: .tip }

![Diagrama de decisión. De la columna final de la tabla se pregunta: ¿toda 1? Si sí, tautología. Si no, se pregunta: ¿toda 0? Si sí, contradicción. Si no, contingencia: tiene 1 y 0. Una nota dice que para negar tautología o contradicción basta una fila: un 0 niega tautología, y un 1 niega contradicción.]({{ '/assets/images/lessons/mod1/clase2/f4-clasificar.svg' | relative_url }})

*Figura 4. Clasificar una proposición mirando solo su columna final.*

La Figura 4 resume la Estrategia: dos preguntas sobre la columna final bastan.

**Ejemplo resuelto (cálculo) — $p \lor \neg p$ y $p \land \neg p$.** Clasifique las dos proposiciones.

**Paso 1 — Construir las tablas.** Una variable, $N = 2^1 = 2$ filas. ① $= p \lor \neg p$ y ② $= p \land \neg p$.

| $p$ | $\neg p$ | ① | ② |
|:---:|:---:|:---:|:---:|
| 0 | 1 | **1** | **0** |
| 1 | 0 | **1** | **0** |
{: .tabla-verdad }

**Paso 2 — Clasificar.** La columna de ① es siempre 1: $p \lor \neg p$ es una tautología. La de ② es siempre 0: $p \land \neg p$ es una contradicción.

**Ejemplo resuelto (justificación) — $[(\neg q \lor p) \rightarrow \neg p] \land q$.** Clasifique la proposición y justifique con filas testigo.

**Paso 1 — Descomponer y llenar.** ① $= \neg q \lor p$; ② $=$ ① $\rightarrow \neg p$; la final es ② $\land q$.

| $p$ | $q$ | $\neg q$ | ① | $\neg p$ | ② | Final |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 1 | 1 | **0** |
| 0 | 1 | 0 | 0 | 1 | 1 | **1** |
| 1 | 0 | 1 | 1 | 0 | 0 | **0** |
| 1 | 1 | 0 | 1 | 0 | 0 | **0** |
{: .tabla-verdad }

**Paso 2 — Clasificar con testigos.**

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | Con $p = 0$, $q = 1$, la final vale 1 | No es contradicción |
| 2 | Con $p = 0$, $q = 0$, la final vale 0 | No es tautología |
| 3 | Es una contingencia | Tiene un 1 y un 0 |

> **Error común — clasificar con un solo caso.** Que una fórmula valga 1 en la fila que se probó no la hace tautología: el Ejemplo 3 vale 1 con $P = S = Q = 0$, y es una contingencia. Para afirmar que una fórmula es tautología hay que ver todas sus filas; para negarlo basta una fila con 0. Del mismo modo, que valga 0 en una fila no la hace contradicción: para afirmarlo hay que ver todas sus filas, y para negarlo basta una fila con 1.
{: .warning }

**Antes de continuar, pregúntese:** de los tres tipos, ¿cuál es el único que garantiza que una expresión sea verdadera sin necesidad de conocer los valores de sus variables?

<details markdown="1">
<summary>Ver la respuesta</summary>

La tautología. Por definición, vale 1 en todas las filas de su tabla de verdad, así que su valor no depende de qué valores tomen sus variables, a diferencia de una contingencia, cuyo valor sí depende de eso, y de una contradicción, que nunca vale 1.

</details>

**Su turno.** Clasifique $(\neg q \lor p) \rightarrow (\neg p \land q)$ y, si descarta «tautología» o «contradicción», dé una fila testigo para cada una.

<details markdown="1">
<summary>Ver la respuesta</summary>

① $= \neg q \lor p$; ② $= \neg p \land q$; la final es ① $\rightarrow$ ②.

| $p$ | $q$ | ① | ② | Final |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 | **0** |
| 0 | 1 | 0 | 1 | **1** |
| 1 | 0 | 1 | 0 | **0** |
| 1 | 1 | 1 | 0 | **0** |
{: .tabla-verdad }

Es una contingencia. Con $p = 0$, $q = 1$ vale 1: no es contradicción. Con $p = 0$, $q = 0$ vale 0: no es tautología. Fíjese en que tiene la misma columna final que el ejemplo anterior, aunque las fórmulas son distintas: cuándo pasa eso es el tema de la lección 1.3.

</details>

**Para fijar:** el tipo se lee en la columna final, y para negar que sea tautología o contradicción basta una fila.

---

# 🗂️ Expediente El Incidente del Discovery One — El Veredicto

*Se retoma la condición de anomalía de la lección 1.1, ahora con el método sistemático de las tablas de verdad.*

En la lección 1.1 se evaluó la condición de anomalía $A = H \land \neg D \land \neg C$ (con $C = H \land D$) únicamente para el caso observado ($H=V$, $D=F$). Siguiendo el Protocolo de 6 pasos, se construye a continuación la tabla completa, considerando las 4 combinaciones posibles de $H$ y $D$:

**Paso 1 — Variables y filas.** Dos variables ($H$, $D$): $N = 2^2 = 4$ filas.

> **Duda frecuente — ¿por qué la tabla de $A$ tiene 4 filas si aparecen $H$, $D$ y $C$?** Porque $C$ no es una entrada: su valor lo fijan $H$ y $D$, ya que $C = H \land D$. Las entradas son solo las variables que pueden tomar cualquier valor, $H$ y $D$, y $2^2 = 4$.
{: .note }

**Paso 2 — Columnas auxiliares y evaluación.** La columna $C$ es $H \land D$, y la final, $A = H \land \neg D \land \neg C$.

| $H$ | $D$ | $C$ | $\neg D$ | $\neg C$ | $A$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 | **0** |
| 0 | 1 | 0 | 0 | 1 | **0** |
| 1 | 0 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 0 | 0 | **0** |
{: .tabla-verdad }

**Paso 3 — Interpretar.** La condición de anomalía resulta verdadera en exactamente **una** de las cuatro combinaciones posibles: $H = 1$, $D = 0$, precisamente el escenario observado en el caso. No es un resultado garantizado de antemano (no ocurre en los otros tres escenarios), pero tampoco es un resultado imposible: existe exactamente una combinación de valores que lo produce, y es justamente la que se observó.

**Veredicto**: la tabla confirma que, con los datos observados, $A$ es verdadera, y que esa es la única de las cuatro combinaciones que la hace verdadera. La tabla no dice si los datos son ciertos, ni revela *por qué* ocurrió la discrepancia: esa parte de la historia se deja para quien desee ver la película completa. Lo que sí muestra, con las herramientas desarrolladas en las lecciones 1.1 y 1.2, es que la situación reportada corresponde, de manera lógicamente precisa, al único escenario de los cuatro posibles en que la condición de anomalía se cumple.

**Un hallazgo adicional**: vale la pena notar qué tipo de proposición es $A$ misma, según la clasificación de la Parte IV.

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | Con $H = 1$, $D = 0$, $A = 1$ | No es contradicción |
| 2 | Con $H = 0$, $D = 0$, $A = 0$ | No es tautología |
| 3 | $A$ es una contingencia | Tiene un 1 y un 0 |

Esto no es un detalle menor. Si $A$ hubiera resultado ser una tautología, la alarma se dispararía sin importar las circunstancias: una alarma que nunca se apaga es tan inútil como no tener alarma. Si hubiera sido una contradicción, ninguna combinación de datos habría podido activarla, y una anomalía real habría pasado desapercibida sin importar qué tan grave fuera. Ser contingencia es necesario para que $A$ sirva de alarma, pero no basta: además debe ser verdadera justo en los escenarios de discrepancia (HAL reporta un fallo que la inspección no detecta), y la tabla muestra que lo es: vale 1 exactamente con $H = 1$, $D = 0$.

> **Conexión con computación — la tabla de $A$ en Python.** En Python, `True` y `False` se comportan como 1 y 0, y `itertools.product` recorre las combinaciones de entradas en el orden de la tabla. Cuando en Lógica y Representación I construya una tabla de casos de prueba para verificar todas las combinaciones de entrada de una función, estará aplicando el mismo Protocolo de 6 pasos.
>
> ```python
> from itertools import product
>
> entradas = list(product([0, 1], repeat=2))
> # (0, 0), (0, 1), (1, 0), (1, 1): el orden de la tabla
>
> columna = []
> for H, D in entradas:
>     C = H and D
>     A = H and (not D) and (not C)
>     columna.append(int(A))
>
> activan = [e for e, a in zip(entradas, columna) if a]
>
> assert columna == [0, 0, 1, 0]
> # solo el caso observado activa A
> assert activan == [(1, 0)]
> # A es una contingencia
> assert any(columna) and not all(columna)
> ```
{: .tip }

Las herramientas empleadas hasta ahora tienen, sin embargo, un límite práctico: una tabla de verdad tiene $2^n$ filas. Una expresión con 5 variables ya requiere 32 filas; una con 10 variables requeriría 1024. Construir la tabla completa deja de ser una opción práctica mucho antes de eso. ¿Cuándo dicen lo mismo dos fórmulas, y se puede saber sin construir la tabla completa? La primera es la pregunta de la lección siguiente, [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}); la segunda, la de la lección 1.4.

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Número de filas | Antes de dibujar la tabla | $N = 2^n$, con $n$ variables |
| Entradas | Paso 3 del protocolo | Cada columna empieza en 0; la variable $i$, desde la izquierda, cambia cada $2^{n-i}$ filas |
| Protocolo de 6 pasos | Para construir cualquier tabla | Variables, filas, entradas, auxiliares, evaluar, revisar |
| Convención | En todas las tablas del curso | 1 para Verdadero y 0 para Falso; filas de la toda 0 a la toda 1 |
| Condicional | Al llenar su columna | $p \rightarrow q$ vale 0 exactamente cuando $p = 1$ y $q = 0$ |
| Disyunción exclusiva | Al llenar su columna | $p \oplus q$ vale 1 exactamente cuando $p$ y $q$ difieren |
| Tautología | Columna final toda 1 | Para negarlo basta una fila con 0 |
| Contradicción | Columna final toda 0 | Para negarlo basta una fila con 1 |
| Contingencia | Columna final con 1 y 0 | Una fila con 1 y otra con 0 la prueban |

## Ejercicios propuestos

Van de la mecánica al reto. La autoevaluación de esta lección está en [Autoevaluación 02 - 1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2_autoevaluacion/' | relative_url }}).

**Parte I — Qué es una tabla de verdad y cómo se construye**

**P1.** *(cálculo)* Complete la tabla de $p \oplus \neg q$: entradas $p$ y $q$ en el orden del curso, la auxiliar $\neg q$ y la final.

**P2.** *(cálculo)* ¿Cuántas filas tendría la tabla de verdad de una expresión con 6 variables distintas? No construya la tabla: calcule el número de filas y diga cada cuántas filas cambia la primera variable.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** $\neg q$: 1, 0, 1, 0. Final: 1, 0, 0, 1.

**P2.** $2^6 = 64$ filas. La primera variable cambia cada $2^{6-1} = 32$ filas.

</details>

**Parte II — Dos variables: descomponer antes de llenar**

**P3.** *(cálculo)* Construya la tabla de verdad de $p \leftrightarrow (q \lor \neg p)$.

**P4.** *(cálculo)* Construya la tabla de verdad de $(p \land q) \lor (\neg p \land \neg q)$.

**P5.** *(modelado)* «El riego se enciende si y solo si el suelo está seco y no está lloviendo.» Con $s$: «el suelo está seco» y $l$: «está lloviendo», formalice la condición y diga en cuántas de las 4 combinaciones se enciende el riego.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P3.** ① $= q \lor \neg p$: 1, 1, 0, 1. Final, $p \leftrightarrow$ ①: 0, 0, 0, 1.

**P4.** $p \land q$: 0, 0, 0, 1; $\neg p \land \neg q$: 1, 0, 0, 0. Final: 1, 0, 0, 1.

**P5.** La condición es $s \land \neg l$ (el «si y solo si» une la acción con su condición). Final: 0, 0, 1, 0: se enciende en 1 de las 4 combinaciones, $s = 1$, $l = 0$.

</details>

**Parte III — Tres variables: ocho filas**

**P6.** *(modelado)* «El ventilador se enciende si la temperatura es alta, o si hay humo y la ventana está cerrada.» Con $a$: «la temperatura es alta», $h$: «hay humo» y $v$: «la ventana está cerrada», formalice la condición y diga en cuántas de las 8 combinaciones se enciende el ventilador.

**P7.** *(justificación · reto)* ¿Es $(P \rightarrow Q) \land (Q \rightarrow R) \rightarrow (R \rightarrow P)$ una fórmula que da 1 en todas las filas? Construya su tabla y justifique con una fila.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P6.** $a \lor (h \land v)$. Final: 0, 0, 0, 1, 1, 1, 1, 1: se enciende en 5 de las 8 combinaciones, las cuatro con $a = 1$ y la de $a = 0$, $h = 1$, $v = 1$.

**P7.** No. ① $= P \rightarrow Q$ y ② $= Q \rightarrow R$, con ④ $=$ ① $\land$ ②, y ③ $= R \rightarrow P$. Final, ④ $\rightarrow$ ③: 1, 0, 1, 0, 1, 1, 1, 1. En la fila $P = 0$, $Q = 0$, $R = 1$: ① $= 1$ y ② $= 1$, así que ④ $= 1$; ③ $= 1 \rightarrow 0 = 0$. El condicional tiene antecedente 1 y consecuente 0, y vale 0. También vale 0 en la fila $P = 0$, $Q = 1$, $R = 1$.

</details>

**Parte IV — Tautología, contradicción y contingencia**

**P8.** *(justificación)* Clasifique $(p \land q) \rightarrow (p \lor q)$ y justifique.

**P9.** *(justificación)* Un compañero afirma que $(p \lor q) \rightarrow p$ es una tautología porque «vale 1 cuando $p = 1$». Muestre con una fila que se equivoca.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P8.** Tautología. El condicional solo podría valer 0 en una fila con $p \land q = 1$ y $p \lor q = 0$, y esa fila no existe: si las dos valen 1, también vale 1 la disyunción. Final: 1, 1, 1, 1.

**P9.** La fila $p = 0$, $q = 1$: $p \lor q = 1$ y $p = 0$, así que $(p \lor q) \rightarrow p = 1 \rightarrow 0 = 0$. Una fila con 0 basta para negar que sea tautología. Final: 1, 0, 1, 1: es una contingencia.

</details>

**Integración**

**P10.** *(modelado · reto)* En el Expediente, ¿hace falta el $\neg C$ en $A = H \land \neg D \land \neg C$? Construya la tabla de $H \land \neg D$, compárela con la de $A$ y explique el resultado con la definición de $C$.

<details markdown="1">
<summary>Solucionario de la Integración</summary>

**P10.** Con estas entradas, no hace falta. $H \land \neg D$ vale 0, 0, 1, 0, la misma columna que $A$. La razón: cuando $\neg D = 1$, es $D = 0$, y entonces $C = H \land D = 0$, así que $\neg C = 1$ y no cambia la conjunción. Si $C$ fuera un dato independiente, con su propia columna de entradas, la respuesta sería otra: con $H = 1$, $D = 0$, $C = 1$, $A$ vale 0 y $H \land \neg D$ vale 1.

</details>

**Anote su duda para la clase:** ¿en qué paso del protocolo se le complicó el Ejemplo 4, y por qué?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.1 (tablas de verdad) y §1.3 (tautología, contradicción y contingencia).
- MIT OpenCourseWare. *6.042J Mathematics for Computer Science*: [ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/). En inglés.
- Stanford CS103. *Mathematical Foundations of Computing*, lección 3, «Propositional Logic»: [web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03](https://web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03/). En inglés.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
