---
layout: default
title: 1.5 Argumentación lógica
parent: Lógica Proposicional
nav_order: 5
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 1.5 Argumentación lógica
{: .no_toc }
### Argumentos y validez, renglón crítico, reglas de inferencia, demostración afirmación–razón y traducción
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional*

---

## Cerrando el caso anterior

La lección [1.4 Enfoque axiomático]({{ '/lessons/mod1/clase4/' | relative_url }}) dejó a Holmes con su ecuación, $(\neg L \lor \neg D) \rightarrow \neg R$ (Parte IV, Fase 4), y una pregunta: de dos testimonios que se contradicen, ¿cuál sostiene una conclusión? Lo que le falta es la validez de argumentos, el tema de esta lección. Con ella, al final de la Parte VII (Fase 6), el caso del Broche de Zafiro recibe el nombre del culpable. Esta lección trae, además, su propio caso.

## El caso — El Bug de la Polilla

**Contexto de apoyo.** En 1947, un equipo de la Universidad de Harvard trabajaba en el **Mark II**, una computadora electromecánica gigantesca hecha de relés y cables. En algún momento la máquina empezó a arrojar errores consistentes. Tras revisar el hardware pieza por pieza, el equipo encontró la causa entre los contactos del **Relé #70, Panel F**: una polilla atrapada. La retiraron, la pegaron con cinta en la bitácora del laboratorio (Figura 1) y anotaron al lado:

> *"First actual case of bug being found."*
> (Primer caso real de un *bug* encontrado.)

<img src="{{ '/assets/images/lessons/mod1/clase5/first-bug.jpg' | relative_url }}" alt="Página de la bitácora del Mark II de 1947 con la polilla pegada con cinta junto a la anotación «Relay #70 Panel F (moth) in relay» y, debajo, «First actual case of bug being found»." width="420">

*Figura 1. La página de la bitácora del Mark II con la polilla. Fotografía de la Marina de los Estados Unidos (Naval History and Heritage Command, NH 96566-KN); dominio público. El original se conserva en el Smithsonian.*

Entre quienes trabajaban en ese equipo estaba **Grace Hopper** (Figura 2), matemática y luego contralmirante de la Marina de los Estados Unidos, una de las mentes más influyentes de la computación temprana: fue pionera de los **compiladores** (los programas que traducen código a lenguaje de máquina) y del lenguaje **COBOL**, y ayudó a popularizar los términos *bug* y *debugging* que usted usará el resto de su carrera.

<img src="{{ '/assets/images/lessons/mod1/clase5/grace-hopper.jpg' | relative_url }}" alt="Retrato de Grace Hopper con el uniforme de gala de la Marina de los Estados Unidos y la gorra de oficial, delante de una bandera." width="260">

*Figura 2. Grace Hopper en 1984, con el grado de comodoro. Retrato oficial de la Marina de los Estados Unidos (Naval History and Heritage Command, NH 96919-KN); dominio público.*

**Nota histórica honesta.** La anécdota de la polilla es real y esa bitácora se conserva hoy en el Smithsonian. Sin embargo, el término *bug* («bicho», en el sentido de fallo técnico) ya se usaba antes en ingeniería —se le atribuye incluso a Thomas Edison—, y hay cierto debate sobre quién exactamente halló la polilla ese día. Lo tomamos como lo que es: una buena historia, no un dato absoluto. Lo que sí es indiscutible es el método.

Lo importante para nosotros no es la polilla. Es *cómo* se encontró: no adivinando, sino **aislando la causa de forma sistemática**, descartando lo que no podía ser hasta que solo quedó una posibilidad. Ese es exactamente el razonamiento que esta lección convierte en matemática.

**Un bug que nadie logra reproducir.** Un equipo pequeño mantiene una aplicación en producción. Desde hace días, un error aparece de forma intermitente y nadie logra ponerse de acuerdo sobre su causa. En la reunión de depuración, cada integrante aporta una observación que ha confirmado revisando los registros (*logs*) del sistema:

- **Ana:** *«Si falló el servicio de pagos, entonces registró un tiempo de espera agotado (timeout).»*
- **Beto:** *«En los logs no hay ningún timeout del servicio de pagos.»*
- **Carla:** *«Falló el servicio de pagos o falló la caché: el monitoreo confirma que al menos uno de los dos falló.»*
- **Diego:** *«Si falló la caché, entonces el tiempo de respuesta se disparó por encima de un segundo.»*

Cada afirmación, por separado, es un hecho verificado. La pregunta del equipo es: **con estos hechos, ¿qué se puede concluir con certeza sobre la causa?** ¿Se puede *demostrar* dónde está el problema, o cada quien está adivinando?

Al final de esta lección se vuelve a esta reunión y se cierra el caso: no por votación ni por corazonada, sino con una deducción que cualquiera del equipo pueda verificar paso a paso.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Traducción y condicional | Un enunciado se escribe con proposiciones simples y conectivos; $p \rightarrow q$ es falso solo cuando $p$ es verdadera y $q$ es falsa | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Partes I y III |
| Tabla de verdad y tautología | Una fila por cada combinación de valores, en 1 y 0; tautología, si la columna final es toda 1 | [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), Partes I y IV |
| Contrarrecíproco | $p \rightarrow q \equiv \neg q \rightarrow \neg p$; el recíproco y el inverso, en general, no le equivalen | [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte III |
| Leyes y formato afirmación–razón | Implicación, De Morgan y Doble negación; una ley por fila, con su razón | [1.4 Enfoque axiomático]({{ '/lessons/mod1/clase4/' | relative_url }}), Partes II y III |

**Al terminar esta lección, usted podrá:**

- **Representar** un argumento en sus tres formas (estándar, condicional y simbólica) e identificar sus premisas y su conclusión, también en lenguaje natural.
- **Decidir** con una tabla de verdad si un argumento es válido, señalando sus renglones críticos y, si no lo es, el renglón que lo refuta, incluidas las dos falacias del condicional.
- **Demostrar** la validez de un argumento con el formato afirmación–razón, combinando reglas de inferencia y leyes de la 1.4, y citando en cada fila la regla y los pasos de donde sale.
- **Traducir** un argumento en lenguaje natural (un caso de depuración, un dilema) y decidir qué se puede concluir con certeza.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 20 minutos): el caso desde «Un bug que nadie logra reproducir» (la historia de la polilla puede esperar); en la Parte I, las definiciones y las tres formas; en la Parte II, el renglón crítico, la Estrategia y el primer ejemplo; en la Parte III, la Figura 5 y el sombrero; en la Parte IV, la tabla de reglas; en la Parte V, el formato y el Método 2 del ejemplo de los dos métodos; en la Parte VI, el Error común de la negación perdida; en la Parte VII, la Estrategia y la Fase 6, y la primera tabla del Resumen de bolsillo (la de las reglas repite la de la Parte IV). Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Argumentos y validez

*Lectura: unos 8 minutos.*

La lección 1.1 dejó una idea que aquí se vuelve central: un condicional $P \rightarrow Q$ es falso en un solo caso, cuando $P$ es verdadera y $Q$ es falsa. A $P$ se le llama también premisa, hipótesis o antecedente; a $Q$, conclusión, tesis o consecuente. ¿Cuándo es correcto un argumento? La respuesta tiene la misma forma: un argumento falla solo si sus premisas son verdaderas y su conclusión es falsa.

> **Definición — argumento.** En lógica proposicional, un **argumento** es una secuencia de proposiciones. Todas, excepto la última, se llaman **premisas**; la última se llama **conclusión**. La **forma del argumento** es su estructura lógica: el esqueleto que conecta las premisas con la conclusión, independientemente de sobre qué traten.
{: .important }

Las premisas $P_1, P_2, \dots, P_n$ son los hechos o suposiciones de partida; la conclusión $Q$ es lo que se pretende deducir de ellos. Se escriben las premisas una debajo de otra, una línea, y la conclusión debajo. El símbolo $\therefore$ se lee «por lo tanto»:

$$
\begin{array}{c}
P_1 \\
P_2 \\
\vdots \\
P_n \\
\hline
\therefore\ Q
\end{array}
$$

**Verdad no es lo mismo que validez.** En el lenguaje cotidiano se usan *verdadero* y *válido* casi como sinónimos. En lógica son cosas distintas, y confundirlas es una de las principales fuentes de error al razonar.

- La **verdad** es una propiedad de una **proposición**. Depende del contexto: una proposición es verdadera si lo que afirma coincide con los hechos. *«Medellín está en Colombia»* es verdadera; *«Medellín está en Brasil»* es falsa.
- La **validez** es una propiedad de un **argumento**. Depende solo de su **forma**, no de si sus proposiciones son verdaderas en el mundo real.

> **Definición — argumento válido.** Un argumento es **válido** si, para toda asignación de valores de verdad que haga verdaderas todas las premisas, la conclusión también es verdadera. Es decir: es imposible que la conclusión sea falsa cuando todas las premisas son verdaderas.
{: .important }

La validez **no exige que las premisas sean verdaderas en la realidad**. Exige que la estructura sea correcta. Compare estos dos argumentos, que tienen **la misma forma**:

$$
\begin{array}{l}
\text{Si llueve, la calle se moja.} \\
\text{Llueve.} \\
\hline
\therefore\ \text{La calle se moja.}
\end{array}
$$

$$
\begin{array}{l}
\text{Si la Luna es de queso, hay ratones astronautas.} \\
\text{La Luna es de queso.} \\
\hline
\therefore\ \text{Hay ratones astronautas.}
\end{array}
$$

Ambos tienen exactamente la forma $p \rightarrow q$; $p$; por lo tanto $q$, y ambos son **válidos**. En el segundo, las premisas son un disparate, pero eso no lo hace inválido. La validez solo garantiza que, *si se aceptaran* las premisas, la conclusión sería inevitable.

> **Error común — confundir verdad con validez.** Validez no significa que lo que dice el argumento sea verdad en la vida real: significa que, si se aceptan las premisas (aunque sean absurdas), la conclusión se sigue por obligación. Tampoco al revés: una conclusión verdadera no hace válido un argumento, y unas premisas falsas no lo hacen inválido. La invalidez es un defecto de **forma**, que se detecta con un escenario en que las premisas se cumplen y la conclusión falla; la Parte II lo busca con una tabla.
{: .warning }

**Tres formas de escribir el mismo argumento.** Conviene reconocer tres notaciones equivalentes, porque se usan según el contexto:

| Forma | ¿Cuándo se usa? | Representación |
|:---|:---|:---|
| **Forma estándar** (o vertical) | Para demostraciones paso a paso | $\dfrac{p \rightarrow q \atop p}{\therefore\; q}$ |
| **Forma condicional** | Para validar con **tabla de verdad** | $[(p \rightarrow q) \land p] \rightarrow q$ |
| **Forma simbólica** | Para enunciar un problema en una línea | $p \rightarrow q,\ p \vdash q$ |

La forma condicional convierte todo el argumento en **una sola proposición**: la conjunción de las premisas es el antecedente y la conclusión, el consecuente:

$$(P_1 \land P_2 \land \cdots \land P_n) \rightarrow Q$$

Y aquí está el puente con lo que ya sabe: **el argumento es válido exactamente cuando su forma condicional es tautología**. Si encuentra que a esta forma se la llama «tautología», es por esa razón; aquí se le dice forma condicional, porque la de un argumento no válido no es tautología. En la forma simbólica, las comas reemplazan la conjunción entre las premisas y el símbolo $\vdash$ separa las premisas de la conclusión. Escribirlo no dice que el argumento sea válido; eso se decide con una tabla o con una demostración.

**Ejemplo resuelto (cálculo) — un argumento en sus tres formas.** Escriba en las tres formas el argumento con premisas $p \rightarrow (q \lor \neg r)$ y $q \rightarrow (p \land r)$, y conclusión $p \rightarrow r$.

En forma estándar, cada premisa en su renglón, la línea y la conclusión:

$$
\begin{array}{c}
p \rightarrow (q \lor \neg r) \\
q \rightarrow (p \land r) \\
\hline
\therefore\ p \rightarrow r
\end{array}
$$

En forma condicional, la conjunción de las premisas implica la conclusión: $\bigl[(p \rightarrow (q \lor \neg r)) \land (q \rightarrow (p \land r))\bigr] \rightarrow (p \rightarrow r)$. En forma simbólica, con comas: $p \rightarrow (q \lor \neg r),\ q \rightarrow (p \land r) \vdash p \rightarrow r$. Ninguna de las tres dice todavía si el argumento es válido: la Parte II lo decide con su tabla.

**Identificar premisas y conclusión en lenguaje natural.** En un argumento escrito en palabras no siempre es evidente cuál es la conclusión. Ciertos conectores, los **indicadores**, actúan como señales:

| Indican **premisa** | Indican **conclusión** |
|:---|:---|
| Puesto que | Por lo tanto |
| Dado que | Por tanto |
| Ya que | Por consiguiente |
| Porque | En consecuencia |
| Toda vez que | Por lo que |
| Considerando que | Se sigue que |
| Tomando en cuenta que | Se infiere que |
| Como | Se deduce que |
| | Luego |
| | Resulta que |

«Si» y «siempre que» no están en la tabla: introducen el antecedente de un condicional dentro de una premisa ([lección 1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Partes I y III). Regla práctica: la conclusión suele ir después de un indicador de conclusión, y las premisas son todo lo demás que la sostiene.

**Ejemplo resuelto (modelado) — el argumento de Sócrates.** El ejemplo más antiguo y conocido de argumento válido:

$$
\begin{array}{l}
\text{Si Sócrates es un hombre, entonces es mortal.} \\
\text{Sócrates es un hombre.} \\
\hline
\therefore\ \text{Sócrates es mortal.}
\end{array}
$$

Con $p$: *«Sócrates es un hombre»* y $q$: *«Sócrates es mortal»*, la forma estándar es la de arriba con $p \rightarrow q$ y $p$ como premisas; la forma condicional, $[(p \rightarrow q) \land p] \rightarrow q$; y la simbólica, $p \rightarrow q,\ p \vdash q$. Esta forma (afirmar el antecedente de un condicional para obtener el consecuente) es tan común y tan segura que tiene nombre propio: **Modus Ponens**. La Parte IV la presenta junto con las demás reglas de inferencia.

> **Duda frecuente — ¿la forma condicional de un argumento es siempre una tautología?** No: lo es exactamente cuando el argumento es válido. La del argumento de Sócrates lo es. La del sombrero de la Parte III, $[(p \rightarrow q) \land q] \rightarrow p$, no lo es: vale 0 en la fila $p = 0$, $q = 1$.
{: .note }

**Su turno.** En el argumento *«Puesto que la alarma suena siempre que hay humo, y la alarma no suena, se infiere que no hay humo»*, identifique las premisas y la conclusión, y escríbalo en las tres formas con $h$: «hay humo» y $a$: «la alarma suena».

<details markdown="1">
<summary>Ver la respuesta</summary>

«Se infiere que» marca la conclusión: «no hay humo», $\neg h$. Las premisas son «la alarma suena siempre que hay humo» («siempre que» introduce el antecedente: $h \rightarrow a$) y «la alarma no suena», $\neg a$. Forma estándar: $h \rightarrow a$ y $\neg a$ sobre la línea, $\therefore\ \neg h$ debajo. Forma condicional: $[(h \rightarrow a) \land \neg a] \rightarrow \neg h$. Forma simbólica: $h \rightarrow a,\ \neg a \vdash \neg h$.

</details>

**Para fijar:** la verdad es de las proposiciones; la validez, de los argumentos, y depende solo de la forma.

---

# Parte II — Validez con tablas: el renglón crítico

*Lectura: unos 7 minutos.*

El primer método para decidir si un argumento es válido es directo y mecánico: **construir la tabla de verdad** y revisar todos los escenarios posibles. Es el **enfoque basado en modelos** de la 1.4: examina, uno por uno, todos los «mundos posibles» (todas las combinaciones de valores de verdad).

![Mapa de las demostraciones. Una demostración puede ser de equivalencia o de validez. Las dos se pueden hacer con el enfoque basado en modelos, con tablas de verdad, o con el enfoque axiomático. Esta lección trata la validez: con tablas en las Partes II y III, y con el enfoque axiomático, con reglas de inferencia y leyes, en las Partes IV a VII.]({{ '/assets/images/lessons/mod1/clase5/f3-mapa.svg' | relative_url }})

*Figura 3. El mismo mapa de la 1.4; esta lección trata la validez (las cajas en verde), por los dos enfoques.*

Como muestra la Figura 3, la 1.4 demostró equivalencias; aquí se decide la validez, primero con tablas y luego con reglas. No todas las filas de la tabla importan por igual: la validez se decide mirando solo un tipo de fila.

> **Definición — renglón crítico.** Un **renglón crítico** es una fila de la tabla en la que **todas las premisas son verdaderas** a la vez. El argumento es **válido** si en *todos* los renglones críticos la conclusión es verdadera, y **no válido** si hay *al menos un* renglón crítico con la conclusión falsa.
{: .important }

Un solo renglón crítico con conclusión falsa basta para tumbar el argumento: es el contraejemplo que muestra que las premisas pueden cumplirse sin obligar a la conclusión. Dicho de otra forma: un argumento es válido exactamente cuando ningún renglón crítico tiene conclusión 0; una fila con conclusión 0 que no es crítica no dice nada.

> **Estrategia — validar con una tabla.** La Figura 4 la muestra como diagrama de flujo.
>
> 1. **Identifique** las premisas y la conclusión.
> 2. **Construya** la tabla de verdad con una columna por cada premisa y una para la conclusión.
> 3. **Localice** los renglones críticos (todas las premisas en 1) y mire la conclusión solo en ellos: si alguna vale 0, el argumento no es válido y ese renglón es el contraejemplo; si todas valen 1, es válido.
{: .tip }

![Diagrama de flujo para validar un argumento con una tabla de verdad. Identificar premisas y conclusión; construir la tabla; marcar los renglones críticos, donde todas las premisas valen 1; preguntar si alguno tiene la conclusión en 0. Si la respuesta es sí, el argumento no es válido y ese renglón es el contraejemplo. Si es no, el argumento es válido.]({{ '/assets/images/lessons/mod1/clase5/f4-tabla.svg' | relative_url }})

*Figura 4. La Estrategia como diagrama de flujo: la pregunta final se hace solo sobre los renglones críticos.*

**Ejemplo resuelto (cálculo) — un argumento no válido.** Determine si es válido el argumento de la Parte I, con premisas ① $p \rightarrow (q \lor \neg r)$ y ② $q \rightarrow (p \land r)$, y conclusión $p \rightarrow r$.

Hay tres variables: $2^3 = 8$ filas. Los renglones críticos, donde ① y ② valen 1, van en negrita:

| $p$ | $q$ | $r$ | ① | ② | $p \rightarrow r$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **0** | **0** | **0** | **1** | **1** | **1** |
| **0** | **0** | **1** | **1** | **1** | **1** |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 | 1 |
| **1** | **0** | **0** | **1** | **1** | **0** |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 0 | 0 |
| **1** | **1** | **1** | **1** | **1** | **1** |
{: .tabla-verdad }

Los renglones críticos son 000, 001, 100 y 111. En el 100, las dos premisas valen 1 y la conclusión $p \rightarrow r$ vale 0. Ese único contraejemplo es suficiente: **el argumento no es válido.**

<details markdown="1">
<summary>La tabla completa, con las columnas auxiliares y la forma condicional</summary>

La columna $F$ es la forma condicional, $(① \land ②) \rightarrow (p \rightarrow r)$. Validar con la tabla se parece a demostrar una tautología, salvo que solo interesan los renglones críticos: $F$ vale 0 exactamente en el renglón crítico con conclusión 0.

| $p$ | $q$ | $r$ | $q \lor \neg r$ | $p \land r$ | $F$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 | 1 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | **0** |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |
{: .tabla-verdad }

</details>

> **Error común — tomar cualquier fila con conclusión 0 por contraejemplo.** En la tabla de arriba, la fila 110 también tiene $p \rightarrow r = 0$, pero ahí la premisa ② vale 0: no es crítica y no dice nada sobre la validez. Un contraejemplo necesita las **dos** cosas a la vez: todas las premisas en 1 y la conclusión en 0.
{: .warning }

**Ejemplo resuelto (cálculo) — un argumento válido.** Dado el argumento $[B \land ((B \land C) \rightarrow \neg A) \land (B \rightarrow C)] \rightarrow \neg A$, diga en qué forma está, escríbalo en las otras dos y decida si es válido.

Está en forma condicional: la conjunción de las premisas implica la conclusión. En forma estándar, las premisas $B$, $(B \land C) \rightarrow \neg A$ y $B \rightarrow C$ sobre la línea y $\therefore\ \neg A$ debajo; en forma simbólica, $B,\ (B \land C) \rightarrow \neg A,$ $B \rightarrow C \vdash \neg A$. La primera premisa, ①, es la propia columna $B$; las otras dos son ② $(B \land C) \rightarrow \neg A$ y ③ $B \rightarrow C$:

| $A$ | $B$ (①) | $C$ | ② | ③ | $\neg A$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 0 | 1 |
| **0** | **1** | **1** | **1** | **1** | **1** |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 | 0 |
{: .tabla-verdad }

Solo la fila 011 tiene las tres premisas en 1, y en ella $\neg A$ vale 1. Hay un solo renglón crítico y no refuta nada: **el argumento es válido.** Las filas con $\neg A = 0$ no son críticas.

**Su turno.** El argumento $p \rightarrow q,\ q \rightarrow r \vdash r \rightarrow p$ no es válido. Encuentre, con su tabla, un renglón que lo refute.

<details markdown="1">
<summary>Ver la respuesta</summary>

Hay dos: 001 y 011. En el 001, $p \rightarrow q = 0 \rightarrow 0 = 1$ y $q \rightarrow r = 0 \rightarrow 1 = 1$ (es crítico), pero $r \rightarrow p = 1 \rightarrow 0 = 0$. En el 011, $p \rightarrow q = 1$, $q \rightarrow r = 1$ y $r \rightarrow p = 0$. Cualquiera de los dos basta.

</details>

**Para fijar:** un argumento es válido exactamente cuando ningún renglón crítico tiene conclusión 0; las filas que no son críticas no cuentan.

---

# Parte III — Las dos falacias

*Lectura: unos 5 minutos.*

Con un condicional $p \rightarrow q$ y una segunda premisa simple se pueden hacer cuatro jugadas: afirmar o negar el antecedente, y afirmar o negar el consecuente. Dos son seguras; las otras dos parecen razonables y no lo son. Esta Parte usa las tablas de la Parte II para separarlas.

> **Definición — falacia.** Una **falacia** es una forma de argumento que parece válida y no lo es: tiene al menos un renglón crítico con la conclusión falsa. Las dos más frecuentes con un condicional son **afirmar el consecuente** ($p \rightarrow q$ y $q$, por lo tanto $p$) y **negar el antecedente** ($p \rightarrow q$ y $\neg p$, por lo tanto $\neg q$).
{: .important }

**Ejemplo resuelto (modelado) — el sombrero.** Represente simbólicamente y decida si es válido:

$$
\begin{array}{l}
\text{Si } 2 = 3\text{, entonces yo me comí mi sombrero.} \\
\text{Me comí mi sombrero.} \\
\hline
\therefore\ 2 = 3
\end{array}
$$

Con $p$: «$2 = 3$» y $q$: «me comí mi sombrero», la forma estándar tiene las premisas $p \rightarrow q$ y $q$ y la conclusión $p$; la forma condicional es $[(p \rightarrow q) \land q] \rightarrow p$, y la simbólica, $p \rightarrow q,\ q \vdash p$. Es afirmar el consecuente. La tabla:

| $p$ | $q$ | $p \rightarrow q$ | $q$ | $p$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 | 0 |
| **0** | **1** | **1** | **1** | **0** |
| 1 | 0 | 0 | 0 | 1 |
| **1** | **1** | **1** | **1** | **1** |
{: .tabla-verdad }

En el renglón crítico 01, las dos premisas son verdaderas y la conclusión es falsa: **el argumento no es válido.** En palabras: si fuera válido, siempre que $p \rightarrow q$ y $q$ fueran ciertas, $p$ también debería serlo; pero basta que $p$ sea falsa y $q$ verdadera para que las dos premisas se cumplan sin que $p$ se cumpla.

La misma trampa aparece en la vida diaria: «si estudio, apruebo; aprobé; luego estudié». Parece razonable, pero tiene la forma del sombrero: la premisa no dice que estudiar sea la única forma de aprobar, y el renglón 01 (no estudió, aprobó) cumple las dos premisas. Ver que se cumple el consecuente no permite recuperar el antecedente.

**Antes de continuar, pregúntese:** ¿en qué se diferencia la forma válida de Sócrates (Modus Ponens: $p \rightarrow q,\ p \vdash q$) de esta falacia ($p \rightarrow q,\ q \vdash p$)?

<details markdown="1">
<summary>Ver la respuesta</summary>

En Modus Ponens se afirma el **antecedente** ($p$) para obtener el consecuente ($q$), y eso es válido: en su tabla, el único renglón crítico es el 11, con conclusión 1. En la falacia se afirma el **consecuente** ($q$) para intentar recuperar el antecedente ($p$), y eso no se puede: el renglón 01 lo refuta. La flecha deja pasar del antecedente al consecuente, no al revés. Tampoco dice que $p$ cause $q$: el condicional solo compara valores de verdad ([lección 1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte III, Error común).

</details>

**La otra falacia: negar el antecedente.** De $p \rightarrow q$ y $\neg p$ se pretende concluir $\neg q$:

| $p$ | $q$ | $p \rightarrow q$ | $\neg p$ | $\neg q$ |
|:---:|:---:|:---:|:---:|:---:|
| **0** | **0** | **1** | **1** | **1** |
| **0** | **1** | **1** | **1** | **0** |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 0 |
{: .tabla-verdad }

Los renglones críticos son 00 y 01, y en el 01 la conclusión vale 0: **no es válido**. Es el mismo renglón que refuta al sombrero: $p$ falsa y $q$ verdadera. La Figura 5 reúne las cuatro jugadas sobre $p \rightarrow q$.

![Cuadrícula de dos por dos con las cuatro formas de razonar desde un condicional «si p, entonces q». Arriba, afirmar el antecedente (de p, concluir q): válida, Modus Ponens; y negar el consecuente (de no q, concluir no p): válida, Modus Tollens. Abajo, afirmar el consecuente (de q, concluir p) y negar el antecedente (de no p, concluir no q): falacias, las dos refutadas por el renglón p = 0, q = 1.]({{ '/assets/images/lessons/mod1/clase5/f5-jugadas.svg' | relative_url }})

*Figura 5. Las cuatro jugadas sobre $p \rightarrow q$: dos reglas arriba y dos falacias abajo, refutadas por el mismo renglón.*

> **Error común — Modus Tollens no es la falacia de afirmar el consecuente.** Las dos parten de $p \rightarrow q$. Modus Tollens usa $\neg q$ (niega el consecuente) para concluir $\neg p$, y es **válida** (la Parte IV lo comprueba con su tabla). La falacia usa $q$ (afirma el consecuente) para concluir $p$, y es **no válida**. Lo mismo separa a Modus Ponens de negar el antecedente. La diferencia está en qué se afirma o se niega: antes de aplicar una regla, compruebe que la segunda premisa es el antecedente afirmado o el consecuente negado; si es al revés, busque el renglón con el antecedente en 0 y el consecuente en 1 (el 01 de $p \rightarrow q$).
{: .warning }

**Su turno.** ¿Es válido el argumento *«Si el código compila, pasa las pruebas. El código no compila. Por lo tanto, no pasa las pruebas»*? Si no lo es, dé el renglón que lo refuta.

<details markdown="1">
<summary>Ver la respuesta</summary>

Con $c$: «el código compila» y $t$: «pasa las pruebas», la forma es $c \rightarrow t,\ \neg c \vdash \neg t$: negar el antecedente. **No es válido.** El renglón $c = 0$, $t = 1$ lo refuta: $c \rightarrow t = 1$ y $\neg c = 1$ (es crítico), pero $\neg t = 0$. Quizá en la realidad un código que no compila tampoco pase las pruebas, pero eso no lo dice ninguna premisa: una conclusión verdadera no hace válido un argumento.

</details>

**Para fijar:** con $p \rightarrow q$ y una segunda premisa simple, afirmar el antecedente o negar el consecuente es válido; afirmar el consecuente o negar el antecedente es una falacia.

---

# Parte IV — Reglas de inferencia

*Lectura: unos 7 minutos.*

Las tablas de verdad son **infalibles**: revisan todos los escenarios. Pero tienen un defecto práctico. Con $n$ variables proposicionales, la tabla tiene $2^n$ filas:

| Variables ($n$) | Filas ($2^n$) |
|:-:|:-:|
| 3 | 8 |
| 5 | 32 |
| 6 | 64 |
| 10 | 1.024 |
| 20 | 1.048.576 |

Con más de 5 o 6 variables, construir la tabla completa a mano es impráctico. Una **prueba** toma otro camino: parte de las premisas y llega a la conclusión por pasos, cada uno justificado; para elegir qué paso dar se usa la intuición, pero cada paso se comprueba. La tabla crece como $2^n$; una demostración no recorre las filas: su largo depende del argumento. Una cadena de 10 premisas, $p_1 \rightarrow p_2, \dots, p_9 \rightarrow p_{10}$ y $p_1$, se demuestra en 19 filas frente a las 1.024 de su tabla.

**El silogismo.** Un **silogismo** es un argumento de **dos premisas y una conclusión**. La primera premisa se llama **premisa mayor** y la segunda, **premisa menor**.

**Ejemplo resuelto (modelado) — la contraseña.** Escriba en las tres formas:

$$
\begin{array}{l}
\text{Si tiene contraseña vigente, puede entrar a la red.} \\
\text{Tiene contraseña vigente.} \\
\hline
\therefore\ \text{Puede entrar a la red.}
\end{array}
$$

Con $p$: *«tiene contraseña vigente»* y $q$: *«puede entrar a la red»*, la premisa mayor es $p \rightarrow q$ y la menor, $p$. Forma condicional: $[(p \rightarrow q) \land p] \rightarrow q$; forma simbólica: $p \rightarrow q,\ p \vdash q$. Es la misma forma que la de Sócrates: el silogismo más famoso, el **Modus Ponens**.

> **Definición — regla de inferencia.** Una **regla de inferencia** es una forma de argumento que ya se demostró válida. Se usa como una «pieza de construcción» segura: cada vez que en una demostración aparezcan las premisas de una regla, se tiene permiso de escribir su conclusión como un hecho nuevo.
{: .important }

Piénselo como el enfoque axiomático de la [lección 1.4]({{ '/lessons/mod1/clase4/' | relative_url }}) (Parte I), un nivel más arriba: allá se **transformaba** *una* expresión en otra equivalente (con leyes de equivalencia); aquí se **deriva** una conclusión nueva a partir de varias premisas (con reglas de inferencia).

**Las 9 reglas de inferencia.** En cada regla, lo que está **arriba** de la barra son las premisas (lo que ya se tiene) y lo que está **debajo** es la conclusión (lo que se tiene permiso de escribir); las comas separan las premisas. Los nombres de las reglas son los que se citan en cada demostración.

| Nombre | Idea intuitiva | Regla |
|:---|:---|:---:|
| **Modus Ponens** | Si se cumple la condición, se cumple lo que el condicional promete. | $\dfrac{p \rightarrow q,\ p}{\therefore\; q}$ |
| **Modus Tollens** | Si lo prometido no se cumple, la condición no se cumplió. | $\dfrac{p \rightarrow q,\ \neg q}{\therefore\; \neg p}$ |
| **Silogismo hipotético** (Transitividad) | Si $p$ lleva a $q$ y $q$ lleva a $r$, entonces $p$ lleva a $r$. | $\dfrac{p \rightarrow q,\ q \rightarrow r}{\therefore\; p \rightarrow r}$ |
| **Silogismo disyuntivo** (Eliminación) | Si tengo dos opciones y descarto una, queda la otra. | $\dfrac{p \lor q,\ \neg p}{\therefore\; q}$ |
| **Simplificación** | Si tengo el todo, tengo cada parte. | $\dfrac{p \land q}{\therefore\; p}$ |
| **Adición** | Si algo es verdad, «eso o cualquier cosa» también. | $\dfrac{p}{\therefore\; p \lor q}$ |
| **Conjunción** | Dos verdades se pueden unir en una sola. | $\dfrac{p,\ q}{\therefore\; p \land q}$ |
| **Prueba de división por casos** | Si mis dos opciones llevan al mismo sitio, ese sitio es seguro. | $\dfrac{p \lor q,\ p \rightarrow r,\ q \rightarrow r}{\therefore\; r}$ |
| **Resolución** | Se cancela una fórmula que aparece afirmada en una y negada en la otra; queda el resto. | $\dfrac{\neg p \lor r,\ p \lor q}{\therefore\; q \lor r}$ |
{: .tabla-reglas }

Los dos silogismos se citan en las demostraciones como Silogismo hipotético y Eliminación.

Como las leyes de la 1.4, las reglas valen con cualquier fórmula en lugar de $p$, $q$ y $r$: en la Resolución, por ejemplo, $p$ puede ser $\neg s$ o $(a \land b)$. Lo que no se puede es cancelar dos fórmulas a la vez: de $p \lor q$ y $\neg p \lor \neg q$, cancelando $p$ y $q$ no quedaría nada, como si las dos fueran incompatibles; pero son verdaderas juntas con $p = 1$ y $q = 0$.

**Ejemplo resuelto (justificación) — Modus Tollens es válido.** Compruébelo con su tabla.

| $p$ | $q$ | $p \rightarrow q$ | $\neg q$ | $\neg p$ |
|:---:|:---:|:---:|:---:|:---:|
| **0** | **0** | **1** | **1** | **1** |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 |
{: .tabla-verdad }

El único renglón crítico es el 00, y en él $\neg p$ vale 1: **es válido.** Compárelo con la tabla de afirmar el consecuente de la Parte III: las dos empiezan por $p \rightarrow q$, pero allí el renglón 01 es crítico porque la segunda premisa es $q$; aquí, con $\neg q$, no lo es.

**Su turno.** Compruebe con una tabla que el Silogismo disyuntivo (Eliminación), $p \lor q,\ \neg p \vdash q$, es válido.

<details markdown="1">
<summary>Ver la respuesta</summary>

| $p$ | $q$ | $p \lor q$ | $\neg p$ | $q$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 |
| **0** | **1** | **1** | **1** | **1** |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

El único renglón crítico es el 01, con conclusión 1: es válido. La fila 00 tiene conclusión 0, pero no es crítica ($p \lor q = 0$).

</details>

**Para fijar:** una regla de inferencia es un argumento válido que se usa como pieza; la tabla crece como $2^n$, la demostración no.

---

# Parte V — Demostrar la validez: el formato afirmación–razón

*Lectura: unos 8 minutos.*

Con las reglas de la Parte IV y las leyes de la 1.4 se puede demostrar que un argumento es válido sin construir su tabla. Las demostraciones se escriben, como en la 1.4, en una tabla de **afirmación–razón**, con una diferencia importante. Allá cada fila era una *transformación* de la anterior en otra **equivalente** ($\equiv$): la primera fila y la última decían lo mismo con distinta forma. Aquí cada fila que no es premisa es un *hecho nuevo*, deducido de filas anteriores mediante una regla de inferencia o una ley de equivalencia: no se transforma una sola expresión, se **construyen** hechos hasta llegar a la conclusión.

> **El formato afirmación–razón para argumentos:**
>
> - Columnas Paso, Afirmación y Razón. Una premisa lleva la razón «Premisa (a)», con su letra.
> - Cada fila que no es premisa sale de filas anteriores por una sola regla o una sola ley: «Modus Ponens en (1) y (2)», «Doble negación en (5)». La razón cita los pasos de donde sale.
> - Como en la 1.4, la Conmutatividad y la Asociatividad del $\land$ y del $\lor$ pueden quedar implícitas. La **Doble negación va siempre en fila propia**, también cuando la pide una regla: para usar Modus Tollens con $C \rightarrow \neg D$ y $D$, primero se escribe $\neg(\neg D)$.
> - La última fila es la conclusión, y debajo de la tabla se escribe $\therefore$ con ella.
{: .important }

> **Duda frecuente — ¿por qué de $C \rightarrow \neg D$ y $D$ sale $\neg C$?** Es Modus Tollens con $q = \neg D$: la regla pide la negación de lo prometido, $\neg(\neg D)$. Tener $D$ no es, letra por letra, tener $\neg(\neg D)$: por eso la demostración escribe primero $\neg(\neg D)$ en fila propia, con la Doble negación de derecha a izquierda (la razón dice «Doble negación (D→I)»), y solo entonces aplica la regla. Así lo hace la fila 5 del Su turno de esta Parte.
{: .note }

> **Estrategia — demostrar con reglas.** La Figura 6 la muestra como diagrama de flujo.
>
> 1. **Escriba** cada premisa con su letra: todas al principio o cuando la necesite (la Parte VI compara los dos estilos).
> 2. **Fije la meta**: tenga clara la conclusión a la que debe llegar.
> 3. **Busque patrones**: una, dos o tres filas que encajen con una regla, o una que encaje con una ley.
> 4. **Derive**: escriba lo que la regla o la ley permite, citando su nombre y los pasos usados. Si ninguna regla encaja, reescriba una fila con una ley (Implicación, De Morgan, Contrarrecíproco, Doble negación).
> 5. **Itere** hasta obtener la meta.
{: .tip }

![Diagrama de flujo para demostrar la validez de un argumento. Tomar las premisas, al inicio o al necesitarlas; fijar la meta; preguntar si alguna regla de inferencia encaja con filas ya escritas o con una premisa. Si encaja, derivar una fila nueva citando la regla y los pasos. Si no, reescribir una fila con una ley de la 1.4, como Implicación, De Morgan, Contrarrecíproco o Doble negación. Después de cada fila nueva, preguntar si ya se llegó a la meta: si sí, cerrar con «por lo tanto»; si no, volver a preguntar si encaja una regla.]({{ '/assets/images/lessons/mod1/clase5/f6-afirmacion-razon.svg' | relative_url }})

*Figura 6. La Estrategia como diagrama de flujo: una regla si encaja; si no, una ley que prepare la fila.*

**Ejemplo resuelto (justificación) — el mismo argumento, dos métodos.** Decida si es válido el argumento con premisas (a) $p$, (b) $p \rightarrow q$, (c) $s \lor r$ y (d) $r \rightarrow \neg q$, y conclusión $s \lor t$. Su forma condicional es $\bigl[p \land (p \rightarrow q) \land (s \lor r) \land (r \rightarrow \neg q)\bigr] \rightarrow (s \lor t)$.

*Método 1 — Tabla de verdad.* Hay cinco variables, así que la tabla completa tiene $2^5 = 32$ filas. En vez de escribirla entera, se buscan los renglones críticos. Para que (a) y (b) sean verdaderas a la vez se necesita $p = 1$ y $q = 1$. Con $q = 1$, la premisa (d) se vuelve $r \rightarrow 0$, que solo es verdadera si $r = 0$. Con $r = 0$, la premisa (c) obliga a $s = 1$. La variable $t$ queda libre. Quedan exactamente **dos renglones críticos**:

| $p$ | $q$ | $r$ | $s$ | $t$ | $s \lor t$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 0 | 1 | 0 | **1** |
| 1 | 1 | 0 | 1 | 1 | **1** |
{: .tabla-verdad }

En los dos la conclusión vale 1: **el argumento es válido.**

*Método 2 — Reglas de inferencia.* La meta es $s \lor t$.

**Paso 1 — Obtener $q$.** De $p$ (a) y $p \rightarrow q$ (b), por Modus Ponens.

**Paso 2 — Reescribir la premisa (d).** $r \rightarrow \neg q$ tiene $r$ en el antecedente, pero lo que ya se tiene es $q$. El Contrarrecíproco le da la vuelta, y la Doble negación la deja como $q \rightarrow \neg r$.

**Paso 3 — Obtener $\neg r$.** Con $q$ y $q \rightarrow \neg r$, por Modus Ponens.

**Paso 4 — Cerrar.** Con $\neg r$ y la premisa (c), por Eliminación, sale $s$; y de $s$, por Adición, $s \lor t$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $p$ | Premisa (a) |
| 2 | $p \rightarrow q$ | Premisa (b) |
| 3 | $q$ | Modus Ponens en (1) y (2) |
| 4 | $r \rightarrow \neg q$ | Premisa (d) |
| 5 | $\neg(\neg q) \rightarrow \neg r$ | Contrarrecíproco en (4) |
| 6 | $q \rightarrow \neg r$ | Doble negación en (5) |
| 7 | $\neg r$ | Modus Ponens en (3) y (6) |
| 8 | $s \lor r$ | Premisa (c) |
| 9 | $s$ | Eliminación en (7) y (8) |
| 10 | $s \lor t$ | Adición en (9) |
{: .tabla-razon }

$$\therefore\; s \lor t$$

**Qué conviene observar.** Compare el costo de los dos métodos. Con cinco variables, el atajo de los renglones críticos dejó 2 filas de 32, pero para encontrarlas hubo que razonar con todas las premisas a la vez. La demostración llegó en 10 filas, y cada una se comprueba por separado. Con más variables la tabla crece como $2^n$, y la demostración no recorre esas filas: su largo depende del argumento. Esa es la razón de ser del enfoque axiomático. Las reglas muestran que un argumento es válido; no encontrar la demostración no prueba que no lo sea: para eso hace falta un renglón crítico con conclusión 0 (Parte II).

**Su turno.** Demuestre con el formato afirmación–razón: $s,\ s \rightarrow t,\ u \rightarrow \neg t,\ u \lor w \vdash w \lor x$.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $s$ | Premisa (a) |
| 2 | $s \rightarrow t$ | Premisa (b) |
| 3 | $t$ | Modus Ponens en (1) y (2) |
| 4 | $u \rightarrow \neg t$ | Premisa (c) |
| 5 | $\neg(\neg t)$ | Doble negación (D→I) en (3) |
| 6 | $\neg u$ | Modus Tollens en (4) y (5) |
| 7 | $u \lor w$ | Premisa (d) |
| 8 | $w$ | Eliminación en (6) y (7) |
| 9 | $w \lor x$ | Adición en (8) |
{: .tabla-razon }

$$\therefore\; w \lor x$$

Es la misma forma que el ejemplo de los dos métodos, por otra ruta: Modus Tollens con la Doble negación en lugar del Contrarrecíproco. La fila 5 es la que exige el formato.

</details>

<details markdown="1">
<summary>Duda frecuente: ¿cuántos pasos cita una razón?</summary>

> **Duda frecuente — ¿cuántos pasos cita una razón?** Una regla cita uno, dos o tres pasos: la Simplificación y la Adición, uno (la fila 10 del ejemplo de los dos métodos); la Prueba de división por casos, tres; las demás, dos. Una ley de equivalencia cita siempre uno, porque transforma una sola fila (las filas 5 y 6 del mismo ejemplo).
{: .note }

</details>

**Para fijar:** cada fila que no es premisa es un hecho nuevo que sale de filas anteriores por una regla o una ley, citada con sus pasos; la Doble negación nunca queda implícita.

---

# Parte VI — Demostraciones largas: dos estilos

*Lectura: unos 7 minutos.*

Con muchas premisas, la tabla afirmación–razón se puede escribir de dos maneras: **todas las premisas primero** y después los pasos, o **cada premisa cuando se necesita** (estilo incremental). Las dos son correctas; la segunda deja ver por qué entra cada premisa. Esta Parte resuelve dos argumentos largos, cada uno con otra ruta plegada.

**Ejemplo resuelto (justificación) — estilo incremental.** Demuestre que es válido:

$$
\begin{array}{rl}
p \rightarrow q & \text{(a)} \\
r \lor s & \text{(b)} \\
\neg s \rightarrow \neg t & \text{(c)} \\
\neg q \lor s & \text{(d)} \\
\neg s & \text{(e)} \\
(\neg p \land r) \rightarrow u & \text{(f)} \\
w \lor t & \text{(g)} \\
\hline
\therefore\ u \land r &
\end{array}
$$

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg s \rightarrow \neg t$ | Premisa (c) |
| 2 | $\neg s$ | Premisa (e) |
| 3 | $\neg t$ | Modus Ponens en (1) y (2) |
| 4 | $r \lor s$ | Premisa (b) |
| 5 | $r$ | Eliminación en (2) y (4) |
| 6 | $w \lor t$ | Premisa (g) |
| 7 | $w$ | Eliminación en (3) y (6) |
| 8 | $\neg q \lor s$ | Premisa (d) |
| 9 | $\neg q$ | Eliminación en (2) y (8) |
| 10 | $p \rightarrow q$ | Premisa (a) |
| 11 | $\neg p$ | Modus Tollens en (9) y (10) |
| 12 | $\neg p \land r$ | Conjunción en (5) y (11) |
| 13 | $(\neg p \land r) \rightarrow u$ | Premisa (f) |
| 14 | $u$ | Modus Ponens en (12) y (13) |
| 15 | $u \land r$ | Conjunción en (5) y (14) |
{: .tabla-razon }

$$\therefore\; u \land r$$

**Qué conviene observar.** Esta demostración usa las siete premisas, pero las filas 1, 3, 6 y 7 no llevan a la meta: si se borran, las demás siguen siendo correctas. La fila 2 se usa tres veces: una premisa se puede citar todas las veces que haga falta.

<details markdown="1">
<summary>La misma demostración, con todas las premisas primero</summary>

**Estrategia.** La meta es $u \land r$. Para $u$ hay que disparar la premisa (f), cuyo antecedente es $\neg p \land r$: hay que conseguir $\neg p$ y $r$ por separado. $\neg s$ (e) es la palanca inicial: con (d) da $\neg q$, y de ahí, con (a), sale $\neg p$; con (b) da $r$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $p \rightarrow q$ | Premisa (a) |
| 2 | $r \lor s$ | Premisa (b) |
| 3 | $\neg s \rightarrow \neg t$ | Premisa (c) |
| 4 | $\neg q \lor s$ | Premisa (d) |
| 5 | $\neg s$ | Premisa (e) |
| 6 | $(\neg p \land r) \rightarrow u$ | Premisa (f) |
| 7 | $w \lor t$ | Premisa (g) |
| 8 | $\neg q$ | Eliminación en (4) y (5) |
| 9 | $\neg p$ | Modus Tollens en (1) y (8) |
| 10 | $r$ | Eliminación en (2) y (5) |
| 11 | $\neg p \land r$ | Conjunción en (9) y (10) |
| 12 | $u$ | Modus Ponens en (6) y (11) |
| 13 | $u \land r$ | Conjunción en (12) y (10) |
{: .tabla-razon }

$$\therefore\; u \land r$$

Las premisas (c) y (g) nunca se usan. Es normal: un argumento puede tener premisas que no hacen falta para la conclusión; lo que importa es que exista *un* camino desde las premisas hasta la meta.

</details>

**Ejemplo resuelto (justificación) — reglas y leyes en la misma cadena.** Demuestre que es válido:

$$
\begin{array}{rl}
(\neg p \lor q) \rightarrow r & \text{(a)} \\
s \lor \neg q & \text{(b)} \\
\neg t & \text{(c)} \\
p \rightarrow t & \text{(d)} \\
(\neg p \land r) \rightarrow \neg s & \text{(e)} \\
\hline
\therefore\ \neg q &
\end{array}
$$

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(\neg p \lor q) \rightarrow r$ | Premisa (a) |
| 2 | $s \lor \neg q$ | Premisa (b) |
| 3 | $\neg t$ | Premisa (c) |
| 4 | $p \rightarrow t$ | Premisa (d) |
| 5 | $(\neg p \land r) \rightarrow \neg s$ | Premisa (e) |
| 6 | $\neg p$ | Modus Tollens en (3) y (4) |
| 7 | $\neg(\neg p \land r) \lor \neg s$ | Implicación en (5) |
| 8 | $(\neg(\neg p) \lor \neg r) \lor \neg s$ | De Morgan para el $\land$ en (7) |
| 9 | $(p \lor \neg r) \lor \neg s$ | Doble negación en (8) |
| 10 | $\neg r \lor \neg s$ | Eliminación en (6) y (9) |
| 11 | $\neg q \lor \neg r$ | Resolución en (2) y (10) |
| 12 | $\neg(\neg p \lor q) \lor r$ | Implicación en (1) |
| 13 | $(\neg(\neg p) \land \neg q) \lor r$ | De Morgan para el $\lor$ en (12) |
| 14 | $(p \land \neg q) \lor r$ | Doble negación en (13) |
| 15 | $\neg q \lor (p \land \neg q)$ | Resolución en (11) y (14) |
| 16 | $\neg q$ | Absorción para el $\lor$ en (15) |
{: .tabla-razon }

$$\therefore\; \neg q$$

**Qué conviene observar.** Cuando ninguna regla encaja, una ley de la 1.4 prepara la fila: la Implicación quita la flecha (filas 7 y 12) y De Morgan mete la negación (filas 8 y 13). Las Dobles negaciones de las filas 9 y 14 van en fila propia, como pide el formato; por eso esta cadena tiene dos filas más de las que se suelen escribir en el tablero. En la fila 10, la Eliminación quita $p$ de una disyunción de tres términos (la Asociatividad queda implícita), y en la 16 la Absorción se aplica con la Conmutatividad implícita: $\neg q \lor (\neg q \land p) \equiv \neg q$.

<details markdown="1">
<summary>Otra ruta, solo con reglas</summary>

**Estrategia.** La meta es $\neg q$. Si se logra $\neg s$, con (b), por Eliminación, sale $\neg q$. Para $\neg s$ hay que disparar (e), cuyo antecedente es $\neg p \land r$. $\neg p$ sale de (d) con $\neg t$; con $\neg p$ se consigue también $r$ a través de (a).

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(\neg p \lor q) \rightarrow r$ | Premisa (a) |
| 2 | $s \lor \neg q$ | Premisa (b) |
| 3 | $\neg t$ | Premisa (c) |
| 4 | $p \rightarrow t$ | Premisa (d) |
| 5 | $(\neg p \land r) \rightarrow \neg s$ | Premisa (e) |
| 6 | $\neg p$ | Modus Tollens en (4) y (3) |
| 7 | $\neg p \lor q$ | Adición en (6) |
| 8 | $r$ | Modus Ponens en (1) y (7) |
| 9 | $\neg p \land r$ | Conjunción en (6) y (8) |
| 10 | $\neg s$ | Modus Ponens en (5) y (9) |
| 11 | $\neg q$ | Eliminación en (2) y (10) |
{: .tabla-razon }

$$\therefore\; \neg q$$

Una demostración no es única: el mismo argumento se demuestra en 16 filas con leyes o en 11 solo con reglas.

</details>

> **Error común — perder la negación al aplicar la Implicación.** En el ejemplo de las reglas y leyes, la fila 7 aplica la Implicación a la premisa (e), $(\neg p \land r) \rightarrow \neg s$, y cambia $A \rightarrow B$ por $\neg A \lor B$ con $A = \neg p \land r$: la negación cubre **todo** el antecedente, $\neg(\neg p \land r) \lor \neg s$. Escribir $(\neg p \land r) \lor \neg s$ pierde esa negación y cambia la fila: con $p = 1$, $r = 1$ y $s = 1$, la premisa (e) vale 1 y la fila mal escrita vale 0.
{: .warning }

> **Error común — una razón que no produce la fila.** Antes de escribir una razón, compruebe que la regla o la ley da exactamente esa fila con los pasos citados. La Resolución necesita una fórmula afirmada en una fila y negada en la otra: en la fila 15 de ese mismo ejemplo se cancela $r$, negada en (11) y afirmada en (14); citar (12) y (14), donde $r$ aparece afirmada en las dos, no produce nada. Y De Morgan se nombra por el conectivo que se niega: la fila 8 niega un $\land$, así que es De Morgan para el $\land$, aunque el resultado tenga $\lor$.
{: .warning }

> **Duda frecuente — ¿hay que usar todas las premisas, y en orden?** No. Las premisas se pueden traer en cualquier orden y citar más de una vez, y una demostración puede dejar premisas sin usar. Lo que no se puede es citar un paso que todavía no se ha escrito.
{: .note }

**Su turno.** Demuestre con el formato afirmación–razón: $(\neg p \lor q) \rightarrow r,\ \neg r \vdash p$.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(\neg p \lor q) \rightarrow r$ | Premisa (a) |
| 2 | $\neg r$ | Premisa (b) |
| 3 | $\neg(\neg p \lor q)$ | Modus Tollens en (1) y (2) |
| 4 | $\neg(\neg p) \land \neg q$ | De Morgan para el $\lor$ en (3) |
| 5 | $p \land \neg q$ | Doble negación en (4) |
| 6 | $p$ | Simplificación en (5) |
{: .tabla-razon }

$$\therefore\; p$$

</details>

**Para fijar:** cuando ninguna regla encaja, una ley prepara la fila; cada razón tiene que producir exactamente su fila con los pasos que cita.

---

# Parte VII — Del lenguaje natural a la demostración

*Lectura: unos 7 minutos.*

Los argumentos reales no llegan en símbolos: llegan en frases, como las observaciones del equipo de Ana. Esta Parte junta todo lo anterior en un solo procedimiento y lo aplica a dos casos, un dilema y el robo del Broche de Zafiro, y a un tercero plegado al final: una ley.

> **Estrategia — del lenguaje natural a la demostración.**
>
> 1. **Separe** la conclusión de las premisas con los indicadores de la Parte I («por lo tanto», «por lo que», «porque»…).
> 2. **Defina** una letra (o una sigla corta) para cada proposición simple, en forma afirmativa; las negaciones se escriben con $\neg$.
> 3. **Traduzca** cada premisa y la conclusión con los conectivos de la [lección 1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Partes II y III.
> 4. **Fije la meta y demuestre** con el formato afirmación–razón de la Parte V.
{: .tip }

**Ejemplo resuelto (modelado) — el dilema de Superman: la traducción.**

> *«Si Superman fuera capaz y estuviera dispuesto a prevenir el mal, lo haría. Si Superman fuera incapaz de prevenir el mal, sería impotente; si no estuviera dispuesto a prevenir el mal, sería malévolo. Superman no previene el mal. Si Superman existe, no es ni malévolo ni impotente; por lo tanto, Superman no existe.»*

«Por lo tanto» marca la conclusión. Las proposiciones simples:

| Letra o sigla | Proposición |
|:---:|:---|
| $SCM$ | Superman es capaz de prevenir el mal |
| $SDM$ | Superman está dispuesto a prevenir el mal |
| $SM$ | Superman previene el mal |
| $SI$ | Superman es impotente |
| $SMal$ | Superman es malévolo |
| $SE$ | Superman existe |

$$
\begin{array}{rl}
(SCM \land SDM) \rightarrow SM & \text{(a)} \\
\neg SCM \rightarrow SI & \text{(b)} \\
\neg SDM \rightarrow SMal & \text{(c)} \\
\neg SM & \text{(d)} \\
SE \rightarrow (\neg SMal \land \neg SI) & \text{(e)} \\
\hline
\therefore\ \neg SE &
\end{array}
$$

En (e), los paréntesis no cambian nada (la jerarquía de la [lección 1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte IV, agrupa el $\land$ antes que el $\rightarrow$), pero se escriben para que se lea de una vez que la conjunción entera, «ni malévolo ni impotente», es lo prometido por $SE$. La meta es $\neg SE$: por Modus Tollens en (e), basta negar lo prometido, $\neg(\neg SMal \land \neg SI)$. Inténtelo antes de abrir la solución.

<details markdown="1">
<summary>Una solución de referencia (16 filas)</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(SCM \land SDM) \rightarrow SM$ | Premisa (a) |
| 2 | $\neg SM$ | Premisa (d) |
| 3 | $\neg(SCM \land SDM)$ | Modus Tollens en (1) y (2) |
| 4 | $\neg SCM \rightarrow SI$ | Premisa (b) |
| 5 | $\neg SDM \rightarrow SMal$ | Premisa (c) |
| 6 | $\neg(\neg SCM) \lor SI$ | Implicación en (4) |
| 7 | $\neg(\neg SDM) \lor SMal$ | Implicación en (5) |
| 8 | $SCM \lor SI$ | Doble negación en (6) |
| 9 | $SDM \lor SMal$ | Doble negación en (7) |
| 10 | $\neg SCM \lor \neg SDM$ | De Morgan para el $\land$ en (3) |
| 11 | $SI \lor \neg SDM$ | Resolución en (8) y (10) |
| 12 | $SI \lor SMal$ | Resolución en (9) y (11) |
| 13 | $\neg(\neg(SI \lor SMal))$ | Doble negación (D→I) en (12) |
| 14 | $\neg(\neg SI \land \neg SMal)$ | De Morgan para el $\lor$ en (13) |
| 15 | $SE \rightarrow (\neg SMal \land \neg SI)$ | Premisa (e) |
| 16 | $\neg SE$ | Modus Tollens en (14) y (15) |
{: .tabla-razon }

$$\therefore\; \neg SE$$

En la fila 16, $\neg SI \land \neg SMal$ y $\neg SMal \land \neg SI$ se toman como la misma fórmula (Conmutatividad implícita). La idea de la ruta: las filas 8 a 12 muestran que Superman es impotente o malévolo; las 13 y 14 lo escriben como la negación de lo que promete (e).

</details>

**Ejemplo resuelto (modelado) — Expediente del Broche de Zafiro, Fase 6: el culpable.** *Se retoman $R$, $L$ y $D$ de la [lección 1.4]({{ '/lessons/mod1/clase4/' | relative_url }}) (Parte IV, Fase 4), referidas al Sr. Finch: $R$, «robó el broche»; $L$, «tuvo acceso a una llave del estudio»; $D$, «dejó el salón durante el intervalo».*

A Holmes le faltaba un cierre: saber que el ladrón está entre los cinco del salón. Lo obtiene de la casa misma. La única puerta del ala del estudio da al salón, y durante el intervalo nadie más que los cinco estuvo en él: **el broche lo tomó una de las cinco personas del salón** (N1). Y Lord Ashworth declara que esa tarde **confió la única llave del estudio a su secretario, el Sr. Finch; nadie más tuvo acceso a ella** (N2).

Para no escribir una ecuación por sospechoso, Holmes agrupa a los otros cuatro (Lord Ashworth, Lady Constance, el Coronel Whitmore y la Srta. Hart): $O$: «alguno de los otros cuatro robó el broche»; $K$: «alguno de los otros cuatro tuvo acceso a una llave»; $D_O$: «alguno de los otros cuatro dejó el salón».

$$
\begin{array}{rl}
O \lor R & \text{(a)} \\
\neg K & \text{(b)} \\
(\neg K \lor \neg D_O) \rightarrow \neg O & \text{(c)} \\
R \rightarrow (L \land D) & \text{(d)} \\
\hline
\therefore\ L \land D &
\end{array}
$$

La premisa (a) es N1 (uno de los cinco) y la (b), N2 (la única llave la tenía Finch). La (d) es la ecuación de la 1.4 para Finch, en la forma de su paso 4 (Parte IV, Fase 4); los pasos 5 y 6 de esa Fase la convierten en $(\neg L \lor \neg D) \rightarrow \neg R$. La (c) se sigue de la ecuación escrita para cada uno de los cuatro: si ninguno tuvo llave, ninguno robó.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg K$ | Premisa (b) |
| 2 | $\neg K \lor \neg D_O$ | Adición en (1) |
| 3 | $(\neg K \lor \neg D_O) \rightarrow \neg O$ | Premisa (c) |
| 4 | $\neg O$ | Modus Ponens en (2) y (3) |
| 5 | $O \lor R$ | Premisa (a) |
| 6 | $R$ | Eliminación en (4) y (5) |
| 7 | $R \rightarrow (L \land D)$ | Premisa (d) |
| 8 | $L \land D$ | Modus Ponens en (6) y (7) |
{: .tabla-razon }

$$\therefore\; L \land D$$

La fila 4 descarta a los otros cuatro; la fila 6 nombra al culpable: **el Sr. Finch robó el broche**. La fila 8 dice que Finch tuvo la llave y dejó el salón.

**Qué conviene observar.** Sin un cierre como N1, ningún descarte nombra a nadie: la ecuación solo dice quién *no* pudo ser. Cada hecho nuevo tiene su fuente: N1, la disposición del ala; N2, la declaración de Lord Ashworth. La fila 8 es, salvo el orden, la declaración del Coronel Whitmore sobre Finch ($D \land L$); la de la Srta. Hart, $\neg D \lor \neg L$, es su negación exacta ([lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II, Fase 1): la Srta. Hart mintió. La Adición de la fila 2 no es un truco: la ecuación pide «sin llave **o** sin salir», y basta una de las dos.

*«Lo que mi olfato sospechaba, la lógica lo ha demostrado»*, dice Holmes. *«Y cualquiera puede revisar cada renglón.»*

**Su turno.** Traduzca y demuestre: *«Si el pedido no llegó a tiempo, se abre un reclamo. Si se abre un reclamo, no se despacha el siguiente pedido. O se despacha el siguiente pedido o el cliente cancela. El cliente no canceló. Por lo tanto, el pedido llegó a tiempo.»*

<details markdown="1">
<summary>Ver la respuesta</summary>

$g$: el pedido llegó a tiempo; $e$: se abre un reclamo; $d$: se despacha el siguiente pedido; $c$: el cliente cancela. Premisas: (a) $\neg g \rightarrow e$, (b) $e \rightarrow \neg d$, (c) $d \lor c$, (d) $\neg c$; conclusión: $g$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg g \rightarrow e$ | Premisa (a) |
| 2 | $e \rightarrow \neg d$ | Premisa (b) |
| 3 | $d \lor c$ | Premisa (c) |
| 4 | $\neg c$ | Premisa (d) |
| 5 | $d$ | Eliminación en (3) y (4) |
| 6 | $\neg(\neg d)$ | Doble negación (D→I) en (5) |
| 7 | $\neg e$ | Modus Tollens en (2) y (6) |
| 8 | $\neg(\neg g)$ | Modus Tollens en (1) y (7) |
| 9 | $g$ | Doble negación en (8) |
{: .tabla-razon }

$$\therefore\; g$$

Tiene la misma forma que el ejemplo de la ley (en «Más ejemplos resueltos», al final de esta Parte).

</details>

<details markdown="1">
<summary>Más ejemplos resueltos: la ley y la constitución (9 filas)</summary>

**Ejemplo resuelto (modelado) — la ley y la constitución.** Demuestre que el argumento es válido:

> *«Si la ley no fue aprobada, entonces la constitución del país queda sin modificaciones. Si la constitución queda sin modificaciones, no se pueden elegir nuevos diputados. O se eligen nuevos diputados o el informe del presidente se retrasará. El informe no se retrasó. Por lo que la ley fue aprobada.»*

*Paso 1.* «Por lo que» marca la conclusión: «la ley fue aprobada». Las cuatro frases anteriores son premisas.

*Paso 2.* $L$: la ley fue aprobada; $C$: la constitución queda sin modificaciones; $D$: se pueden elegir nuevos diputados; $I$: el informe del presidente se retrasará. La premisa (c) dice «se eligen»; se traduce con la misma $D$, porque el argumento usa las dos frases como la misma afirmación.

*Paso 3.*

$$
\begin{array}{rl}
\neg L \rightarrow C & \text{(a)} \\
C \rightarrow \neg D & \text{(b)} \\
D \lor I & \text{(c)} \\
\neg I & \text{(d)} \\
\hline
\therefore\ L &
\end{array}
$$

*Paso 4.* La meta es $L$. De (c) y (d) sale $D$; con (b), por Modus Tollens, $\neg C$; con (a), otra vez Modus Tollens, $\neg(\neg L)$; y la Doble negación cierra en $L$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg L \rightarrow C$ | Premisa (a) |
| 2 | $C \rightarrow \neg D$ | Premisa (b) |
| 3 | $D \lor I$ | Premisa (c) |
| 4 | $\neg I$ | Premisa (d) |
| 5 | $D$ | Eliminación en (3) y (4) |
| 6 | $\neg(\neg D)$ | Doble negación (D→I) en (5) |
| 7 | $\neg C$ | Modus Tollens en (2) y (6) |
| 8 | $\neg(\neg L)$ | Modus Tollens en (1) y (7) |
| 9 | $L$ | Doble negación en (8) |
{: .tabla-razon }

$$\therefore\; L$$

</details>

**Para fijar:** separar, definir, traducir y demostrar; cada hecho nuevo de un caso necesita su fuente.

---

# 🗂️ Expediente del Bug de la Polilla — Bitácora de depuración

Volvamos a la reunión del equipo. Ana, Beto, Carla y Diego tienen cuatro observaciones confirmadas, pero nadie ha sabido combinarlas. Hagamos lo que hizo el equipo del Mark II con la polilla: no adivinar, sino **aislar la causa** con un razonamiento que cualquiera pueda auditar.

## Fase 1 — Formalizar los testimonios

Las proposiciones simples:

- $T$: el servicio de pagos registró un *timeout*.
- $F_p$: falló el servicio de pagos.
- $F_c$: falló la caché.
- $R$: el tiempo de respuesta superó un segundo.

Los cuatro testimonios quedan así:

$$
\begin{array}{rl}
F_p \rightarrow T & \text{(a) — Ana} \\
\neg T & \text{(b) — Beto} \\
F_p \lor F_c & \text{(c) — Carla} \\
F_c \rightarrow R & \text{(d) — Diego}
\end{array}
$$

La meta no la fija nadie de antemano: es *descubrir* qué falló. Dejemos que las reglas nos lleven.

## Fase 2 — Deducir la causa

**Paso 1 — Descartar el servicio de pagos.** Ana dice que un fallo de pagos deja un *timeout* (a), y Beto confirmó que no hubo ninguno (b). Por Modus Tollens, no falló el servicio de pagos: $\neg F_p$. *(Es el mismo movimiento de quien descarta un relé sano: si no aparece la huella que su fallo dejaría, no fue él.)*

**Paso 2 — Señalar al culpable.** Carla confirmó que al menos uno de los dos falló: $F_p \lor F_c$. Descartado $F_p$, por Eliminación solo queda $F_c$: **falló la caché**.

**Paso 3 — Deducir el síntoma.** Si falló la caché, Diego dice que el tiempo de respuesta se disparó (d). Por Modus Ponens: $R$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $F_p \rightarrow T$ | Premisa (a) |
| 2 | $\neg T$ | Premisa (b) |
| 3 | $F_p \lor F_c$ | Premisa (c) |
| 4 | $F_c \rightarrow R$ | Premisa (d) |
| 5 | $\neg F_p$ | Modus Tollens en (1) y (2) |
| 6 | $F_c$ | Eliminación en (3) y (5) |
| 7 | $R$ | Modus Ponens en (4) y (6) |
| 8 | $F_c \land R$ | Conjunción en (6) y (7) |
{: .tabla-razon }

$$\therefore\; F_c \land R$$

**Falló la caché, y el tiempo de respuesta se disparó.**

## Fase 3 — Predecir un síntoma verificable

La fila 7 es una **predicción comprobable**: el equipo puede ir a los *logs* de rendimiento y buscar respuestas de más de un segundo. Si los *logs* no muestran respuestas lentas, alguna de las cuatro observaciones es falsa (Modus Tollens); si las muestran, la predicción se cumple, pero eso no prueba las observaciones: concluirlo sería afirmar el consecuente.

## El veredicto

El equipo no votó ni siguió una corazonada. Con cuatro observaciones que cada quien tenía por separado, tres reglas señalaron la caché y dedujeron un síntoma que se puede verificar. La discusión se resolvió en ocho filas que **cualquiera del equipo puede revisar y confirmar**: de eso se trata una buena depuración. Esta vez las cuatro observaciones hicieron falta; en los argumentos largos de la Parte VI, en cambio, algunas premisas no se usaron, y eso también es normal.

> **Conexión con computación — un buscador de renglones críticos en Python.** La Parte II, en código: la función recorre las $2^n$ filas y devuelve el primer renglón crítico con conclusión 0, o `None` si el argumento es válido.
>
> ```python
> from itertools import product
>
> def implica(a, b):
>     return (not a) or b
>
> def renglon_falla(premisas, conclusion, n):
>     # primer renglon critico con conclusion 0, o None si el argumento es valido
>     for fila in product([0, 1], repeat=n):
>         if all(p(*fila) for p in premisas) and not conclusion(*fila):
>             return fila
>     return None
>
> # la polilla: valido (variables fp, t, fc, r)
> assert renglon_falla([lambda fp, t, fc, r: implica(fp, t),
>                       lambda fp, t, fc, r: not t,
>                       lambda fp, t, fc, r: fp or fc,
>                       lambda fp, t, fc, r: implica(fc, r)],
>                      lambda fp, t, fc, r: fc and r, 4) is None
> # el sombrero (afirmar el consecuente) y negar el antecedente: falla en (0, 1)
> assert renglon_falla([lambda p, q: implica(p, q), lambda p, q: q],
>                      lambda p, q: p, 2) == (0, 1)
> assert renglon_falla([lambda p, q: implica(p, q), lambda p, q: not p],
>                      lambda p, q: not q, 2) == (0, 1)
> # las 9 reglas de la Parte IV: todas validas (variables p, q, r)
> reglas = [
>     ([lambda p, q, r: implica(p, q), lambda p, q, r: p], lambda p, q, r: q),
>     ([lambda p, q, r: implica(p, q), lambda p, q, r: not q], lambda p, q, r: not p),
>     ([lambda p, q, r: implica(p, q), lambda p, q, r: implica(q, r)],
>      lambda p, q, r: implica(p, r)),
>     ([lambda p, q, r: p or q, lambda p, q, r: not p], lambda p, q, r: q),
>     ([lambda p, q, r: p and q], lambda p, q, r: p),
>     ([lambda p, q, r: p], lambda p, q, r: p or q),
>     ([lambda p, q, r: p, lambda p, q, r: q], lambda p, q, r: p and q),
>     ([lambda p, q, r: p or q, lambda p, q, r: implica(p, r),
>       lambda p, q, r: implica(q, r)], lambda p, q, r: r),
>     ([lambda p, q, r: p or q, lambda p, q, r: (not p) or r],
>      lambda p, q, r: q or r),
> ]
> assert all(renglon_falla(ps, c, 3) is None for ps, c in reglas)
> print("todo PASA")
> ```
>
> Con $n$ variables, la función revisa hasta $2^n$ filas: es la tabla de verdad, con el mismo crecimiento de la Parte IV.
{: .tip }

## Cierre — El olfato, la lógica y una polilla

Esta lección empezó con una polilla atrapada en un relé y terminó con un equipo que resolvió, en ocho filas, un *bug* que llevaba días sin explicación, y con Holmes nombrando al ladrón del broche. Entre la bitácora del Mark II y un servicio de pagos hay más de setenta años de distancia y la misma idea: **la deducción rigurosa no adivina, aísla**.

Lo que Holmes hacía por intuición entrenada, lo que el equipo del Mark II hizo con método de laboratorio, y lo que este curso convierte en matemática es la misma habilidad, y trasciende cualquier carrera. Un médico que descarta diagnósticos, una abogada que arma un caso, un ingeniero que caza un error en producción: todos hacen, con más o menos formalidad, lo que usted acaba de aprender a escribir en una tabla afirmación–razón.

Grace Hopper no fue solo la persona asociada a la primera «polilla». Fue una de las mentes que hicieron posible que hoy usted programe en lenguajes legibles en vez de en ceros y unos. Que una de las fundadoras de la disciplina en la que se está formando haya sido una matemática con un olfato extraordinario para los errores no es un dato decorativo: es un recordatorio de quiénes construyeron este campo, y de que el rigor lógico, no la corazonada, es lo que lo sostiene.

**Hacia el módulo 2.** Hasta ahora, todos los argumentos trataron sobre proposiciones completas ($p$, $q$, «falló la caché»). Pero muchos razonamientos reales hablan de «todos» y «algunos»: «todo usuario autenticado tiene permisos», «existe al menos un registro corrupto». Para formalizarlos, la lógica proposicional se queda corta: hacen falta los **cuantificadores** de la lógica de predicados, el tema de la primera lección del módulo 2, [Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Argumento | Para leer un razonamiento | Premisas y conclusión; tres formas: estándar, condicional y simbólica (con $\vdash$) |
| Verdad y validez | Antes de juzgar | La verdad es de las proposiciones; la validez, de la forma del argumento |
| Validez por tabla | Con pocas variables | Válido cuando en todo renglón crítico (premisas en 1) la conclusión vale 1; un solo renglón crítico con conclusión 0 basta para refutarlo |
| Dos falacias | Con un condicional entre las premisas | Afirmar el consecuente («si $p$, entonces $q$» y «$q$», luego «$p$») y negar el antecedente («si $p$, entonces $q$» y «no $p$», luego «no $q$»): las dos fallan con $p = 0$, $q = 1$ |
| Reglas de inferencia | Con muchas variables | Las nueve de la tabla de abajo; cuando ninguna encaja, una ley de la 1.4 prepara la fila. Muestran la validez; no hallar la demostración no prueba la invalidez (eso lo hace un renglón crítico con conclusión 0) |
| Formato afirmación–razón | Al escribir la demostración | Una regla o ley por fila, con los pasos que cita; la Doble negación, en fila propia |
| Del lenguaje natural | Con un argumento en frases | Separar, definir, traducir y demostrar |

| Regla | Forma simbólica |
|:---|:---|
| Modus Ponens | $p \rightarrow q,\ p \;\vdash\; q$ |
| Modus Tollens | $p \rightarrow q,\ \neg q \;\vdash\; \neg p$ |
| Silogismo hipotético | $p \rightarrow q,\ q \rightarrow r \;\vdash\; p \rightarrow r$ |
| Silogismo disyuntivo (Eliminación) | $p \lor q,\ \neg p \;\vdash\; q$ |
| Simplificación | $p \land q \;\vdash\; p$ |
| Adición | $p \;\vdash\; p \lor q$ |
| Conjunción | $p,\ q \;\vdash\; p \land q$ |
| Prueba de división por casos | $p \lor q,\ p \rightarrow r,\ q \rightarrow r \;\vdash\; r$ |
| Resolución | $p \lor q,\ \neg p \lor r \;\vdash\; q \lor r$ |

## Ejercicios propuestos

Van por Partes, dos por Parte. P14 es el reto. La autoevaluación de esta lección está en [Autoevaluación 05 - 1.5 Argumentación lógica]({{ '/lessons/mod1/clase5_autoevaluacion/' | relative_url }}).

**Parte I — Argumentos y validez**

**P1.** *(cálculo)* Escriba el argumento $p \lor q,\ \neg q \vdash p$ en forma estándar y en forma condicional.

**P2.** *(modelado)* En «El servidor responde, porque la base de datos está activa y la red funciona», ¿cuál es la conclusión, cuáles son las premisas y qué palabra lo indica?

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** Estándar: $p \lor q$ y $\neg q$ sobre la línea, $\therefore\ p$ debajo. Condicional: $((p \lor q) \land \neg q) \rightarrow p$.

**P2.** «Porque» es indicador de premisa: lo que sigue son las premisas, «la base de datos está activa» y «la red funciona». La conclusión es «el servidor responde», aunque vaya primero.

</details>

**Parte II — Validez con tablas: el renglón crítico**

**P3.** *(cálculo)* Con una tabla de verdad, decida si es válido: $p \rightarrow q,\ q \rightarrow r \vdash p \rightarrow r$.

**P4.** *(cálculo)* Con una tabla de verdad, decida si es válido: $p \lor q,\ \neg p \vdash q$.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P3.** **Válido.** Los renglones críticos ($p \rightarrow q$ y $q \rightarrow r$ en 1) son $000$, $001$, $011$ y $111$ (en el orden $p\,q\,r$), y en los cuatro $p \rightarrow r$ vale 1. Es el Silogismo hipotético de la Parte IV.

**P4.** **Válido.** El único renglón crítico es $p = 0$, $q = 1$, y ahí la conclusión vale 1. Es el Silogismo disyuntivo de la Parte IV.

</details>

**Parte III — Las dos falacias**

**P5.** *(cálculo)* ¿Es válido $p \rightarrow q,\ \neg p \vdash \neg q$? Si no lo es, dé el renglón crítico que lo refuta y el nombre de la falacia.

**P6.** *(modelado)* «Si el servidor está saturado, la página no carga. La página no carga. Por lo tanto, el servidor está saturado.» Traduzca con $s$: «el servidor está saturado» y $g$: «la página carga», y decida si es válido.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P5.** **No válido:** es la falacia de negar el antecedente. Con $p = 0$, $q = 1$, las dos premisas valen 1 y la conclusión $\neg q$ vale 0.

**P6.** $s \rightarrow \neg g,\ \neg g \vdash s$. **No válido:** es la falacia de afirmar el consecuente. Con $s = 0$, $g = 0$ (el servidor no está saturado y la página no carga por otra causa), las dos premisas valen 1 y la conclusión vale 0.

</details>

**Parte IV — Reglas de inferencia**

**P7.** *(cálculo)* De $p \rightarrow q$, $q \rightarrow r$ y $p$ se quiere llegar a $r$. ¿Qué regla, aplicada dos veces, lo permite? Escriba las dos aplicaciones.

**P8.** *(cálculo)* De $(p \land q) \rightarrow r$, $p$ y $q$ se quiere llegar a $r$. ¿Qué dos reglas hacen falta, y en qué orden?

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P7.** Modus Ponens: de $p \rightarrow q$ y $p$ sale $q$; de $q \rightarrow r$ y $q$ sale $r$.

**P8.** Primero la Conjunción: de $p$ y $q$ sale $p \land q$. Después Modus Ponens: de $(p \land q) \rightarrow r$ y $p \land q$ sale $r$.

</details>

**Parte V — Demostrar la validez: el formato afirmación–razón**

**P9.** *(justificación)* Demuestre con el formato afirmación–razón: $p \lor q,\ \neg p,\ q \rightarrow r \vdash r$.

**P10.** *(justificación)* Demuestre con el formato afirmación–razón: $p \rightarrow q,\ r \rightarrow s,\ p \lor r,\ \neg q \vdash s$.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P9.** (1) $p \lor q$, Premisa (a). (2) $\neg p$, Premisa (b). (3) $q \rightarrow r$, Premisa (c). (4) $q$, Eliminación en (1) y (2). (5) $r$, Modus Ponens en (3) y (4).

**P10.** (1) a (4), las premisas (a) a (d). (5) $\neg p$, Modus Tollens en (1) y (4). (6) $r$, Eliminación en (3) y (5). (7) $s$, Modus Ponens en (2) y (6).

</details>

**Parte VI — Demostraciones largas: dos estilos**

**P11.** *(justificación)* Demuestre: $a \rightarrow b,\ b \rightarrow c,\ \neg c,\ a \lor d,\ d \rightarrow e \vdash e$.

**P12.** *(justificación)* Demuestre: $\neg(p \land q),\ p \vdash \neg q$. Ninguna regla se aplica directamente a la primera premisa: ¿qué ley la prepara?

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P11.** (1) a (5), las premisas (a) a (e). (6) $a \rightarrow c$, Silogismo hipotético en (1) y (2). (7) $\neg a$, Modus Tollens en (6) y (3). (8) $d$, Eliminación en (4) y (7). (9) $e$, Modus Ponens en (5) y (8).

**P12.** (1) $\neg(p \land q)$, Premisa (a). (2) $p$, Premisa (b). (3) $\neg p \lor \neg q$, De Morgan para el $\land$ en (1). (4) $\neg(\neg p)$, Doble negación (D→I) en (2). (5) $\neg q$, Eliminación en (3) y (4).

</details>

**Parte VII — Del lenguaje natural a la demostración**

**P13.** *(modelado)* Traduzca y demuestre: «Si el despliegue fue exitoso, el sitio está en línea. El sitio no está en línea. O el despliegue fue exitoso o hubo un *rollback*. Si hubo *rollback*, se envió una alerta. Por lo tanto, se envió una alerta.»

**P14.** *(modelado · reto)* Traduzca y demuestre: «Si el fallo está en el *backend*, hay que actualizar la API. Si el fallo está en la aplicación móvil, también hay que actualizar la API. El fallo está en el *backend* o en la aplicación móvil. Si hay que actualizar la API, se reinicia el servidor. Si se reinicia el servidor, se avisa a los usuarios. Por lo tanto, se avisa a los usuarios.»

<details markdown="1">
<summary>Solucionario de la Parte VII</summary>

**P13.** $D$: el despliegue fue exitoso; $S$: el sitio está en línea; $R$: hubo *rollback*; $A$: se envió una alerta. $D \rightarrow S,\ \neg S,\ D \lor R,\ R \rightarrow A \vdash A$. (1) a (4), las premisas (a) a (d). (5) $\neg D$, Modus Tollens en (1) y (2). (6) $R$, Eliminación en (3) y (5). (7) $A$, Modus Ponens en (4) y (6).

**P14.** $b$: el fallo está en el *backend*; $m$: el fallo está en la aplicación móvil; $u$: hay que actualizar la API; $i$: se reinicia el servidor; $q$: se avisa a los usuarios. $b \rightarrow u,\ m \rightarrow u,\ b \lor m,\ u \rightarrow i,\ i \rightarrow q \vdash q$. (1) a (5), las premisas (a) a (e). (6) $u$, Prueba de división por casos en (3), (1) y (2). (7) $i$, Modus Ponens en (4) y (6). (8) $q$, Modus Ponens en (5) y (7).

</details>

**Anote su duda para la clase:** ¿en qué fila de una demostración le costó más decidir qué regla aplicar, y por qué?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.6, «Rules of Inference»: argumentos válidos, reglas de inferencia, Resolución y falacias.
- MIT OpenCourseWare. *6.042J Mathematics for Computer Science*: [ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/). En inglés.
- National Museum of American History (Smithsonian), la bitácora del Mark II (objeto nmah_334663): [americanhistory.si.edu/collections/object/nmah_334663](https://americanhistory.si.edu/collections/object/nmah_334663). Es el original de la Figura 1. En inglés.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
