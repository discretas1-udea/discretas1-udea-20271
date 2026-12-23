---
layout: default
title: 2.1 Introducción a la lógica cuantificacional
parent: Lógica Cuantificacional
nav_order: 1
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 2.1 Introducción a la lógica cuantificacional
{: .no_toc }
### De proposiciones a predicados: universo, constantes, variables, predicados, conjunto de verdad, cuantificadores, función proposicional y traducción
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional*

---

## Cerrando el caso anterior

La lección [1.5 Argumentación lógica]({{ '/lessons/mod1/clase5/' | relative_url }}) terminó cazando un *bug* con reglas de inferencia y dejó escrita una promesa: hasta ese punto, todos los argumentos hablaban de **proposiciones completas** ($p$: «falló la caché», $q$: «el sitio está en línea»). Cada proposición era una caja cerrada: verdadera o falsa, y nada más.

Pero muchísimos razonamientos reales no son así. Hablan de «todos» y de «algunos»:

- «**Todo** usuario autenticado tiene permisos.»
- «**Existe** al menos un registro corrupto en la base de datos.»
- «**Ningún** proceso zombi responde a la señal de apagado.»

Para frases como estas, la lógica proposicional se queda corta. Esta lección cumple la promesa: abre las cajas cerradas para mirar *de qué* o *de quién* habla cada proposición, y para poder decir cosas sobre **poblaciones enteras** de objetos, no solo sobre hechos sueltos. Y para presentar esa idea, esta vez no se arranca con un detective ni con una polilla, sino con un pollo. Un pollo muy particular.

## El caso — 🐔 El Pollo Robot que rompió la lógica proposicional

Imagine una granja de investigación donde un ingeniero construye y mantiene **pollos robot**: aves mecánicas, cada una con su número de serie, su sensor, su batería y su firmware. Algunos funcionan a la perfección; otros tienen un tornillo suelto, una batería agotada o un virus en el firmware. El ingeniero enciende su tablero de monitoreo y quiere afirmar, con una sola frase, algo tan simple como:

> «Todos los pollos robot del laboratorio están funcionando correctamente.»

Y de esa frase quisiera deducir cosas concretas: si el pollo `P3` funciona, si el pollo `P7` tiene un virus, si hay **algún** pollo con falla, **cuáles** necesitan mantenimiento. Con la lógica proposicional, esa frase es una única caja cerrada, una sola letra $p$, y de una letra no se puede sacar información sobre `P3`, `P7` ni ningún otro pollo.

La pregunta de esta lección es: **¿qué lógica hace falta para hablar, con precisión matemática, de todos los pollos, de algunos y de cada uno por su nombre?** Al final, en el Expediente Gallinero, el ingeniero escribe esa frase de forma que sí puede razonar con ella, y en el Veredicto se ve dónde esas herramientas todavía se quedan cortas.

**De dónde viene la idea.** El «pollo robot» está inspirado en la serie de animación *Robot Chicken* (Adult Swim), y en particular en el sketch **«Cut Down in His Optimus Prime»** del episodio *«Junk in the Trunk»* (temporada 1, episodio 1): [ver en YouTube](https://www.youtube.com/watch?v=j9kzZfb-UfI). Es contenido de humor para público adulto; aquí solo se toma prestada la imagen del *pollo robot* como vehículo para aprender lógica de predicados: nada de la trama de la serie hace falta para estudiar esta lección. Si quiere ver un robot real con forma de ave, está [microduck](https://github.com/pollen-robotics/microduck), un pequeño robot bípedo de código abierto de Pollen Robotics y Hugging Face.

---

## Antes de comenzar — lo que ya debería saber

Esta lección **abre un módulo nuevo**: no continúa un tema técnico anterior, sino que da un salto, de la lógica proposicional a la lógica de predicados. Los prerrequisitos son pocos.

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Proposición y traducción | Un enunciado verdadero o falso, pero no ambos; «Si doña Florinda no se encuentra con Jirafales, entonces se voló con don Ramón» es $\neg p \rightarrow q$ | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte I |
| Conectivos y su valor | $\neg$, $\land$, $\lor$, $\rightarrow$, $\leftrightarrow$; $p \rightarrow q$ es falso solo con $p$ verdadera y $q$ falsa | [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Partes II y III |
| Recíproco de un condicional | $q \rightarrow p$ no equivale, en general, a $p \rightarrow q$ | [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte III |
| De Morgan | $\neg(p \land q) \equiv \neg p \lor \neg q$ y $\neg(p \lor q) \equiv \neg p \land \neg q$ | [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II |
| Negación del condicional | $\neg(p \rightarrow q) \equiv p \land \neg q$; no es ninguna de sus variantes | [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte VI |

**Al terminar esta lección, usted podrá:**

- **Identificar** en un enunciado el universo, las constantes, las variables y los predicados (con su aridad), y decidir si una expresión es una función proposicional o una proposición.
- **Evaluar**, en un universo finito dado por una tabla, el conjunto de verdad de un predicado, una proposición cuantificada o compuesta y su negación.
- **Traducir** entre el español y la lógica de predicados con el proceso de seis pasos y las formas A, E, I, O, emparejando $\forall$ con $\rightarrow$ y $\exists$ con $\land$.
- **Justificar** cómo el universo elegido cambia la forma de la fórmula y su valor de verdad, dando un universo donde un enunciado sea verdadero y otro donde sea falso.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 19 minutos): el caso; en la Parte I, el ejemplo del laboratorio y «El salto»; en la Parte II, las definiciones y la tabla de aridad; en la Parte III, las definiciones y el ejemplo del laboratorio; en la Parte IV, la definición, la primera tabla y la de libre y ligada; en la Parte V, Steinmetz y la tabla de tipos; en la Parte VI, la tabla de las formas y el Error común; en la Parte VII, el enunciado del baloncesto y sus dos soluciones; en la Parte VIII, los enunciados y la tabla del zoológico, la Duda frecuente y las leyes de negación, y la primera tabla del Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — La lógica proposicional se queda corta

*Lectura: unos 7 minutos.*

Considere el Laboratorio de Sistemas (LIS) con ocho computadores, etiquetados de `L1` a `L8` (Figura 1). El técnico afirma un solo hecho global:

> «Todos los computadores del laboratorio están funcionando correctamente.»

<img src="{{ '/assets/images/lessons/mod2/clase6/computadores_limitaciones.png' | relative_url }}" alt="Ocho computadores etiquetados L1 a L8, cada uno con un visto; la etiqueta L1 en verde y las etiquetas L4, L5 y L7 en rojo." width="440" style="display: block; margin: 0 auto;">

*Figura 1. Los ocho computadores del laboratorio. Las etiquetas en rojo, L4, L5 y L7, son los que tienen un problema.*

En lógica proposicional, esa frase es una única proposición. Se le pone una letra:

$$
\begin{array}{l}
p:\ \text{«Todos los computadores del laboratorio} \\
\qquad \text{están funcionando correctamente.»}
\end{array}
$$

Ahora bien, con **base únicamente en esa proposición $p$**, el técnico quisiera concluir afirmaciones sobre computadores concretos:

- «El computador `L1` está funcionando correctamente.»
- «El computador `L4` tiene el sistema operativo dañado.»
- «El computador `L5` tiene un virus.»
- «El computador `L7` no tiene teclado.»

El problema es demoledor: **ninguna de estas conclusiones se puede deducir de $p$**. Y no porque sean falsas, sino porque la lógica proposicional *no tiene forma de conectarlas con $p$*. Para ella, cada una de esas cuatro frases es otra caja cerrada, otra letra distinta:

$$
\begin{array}{l}
q:\ \text{«}L1\text{ funciona»} \\
r:\ \text{«}L4\text{ tiene el SO dañado»} \\
s:\ \text{«}L5\text{ tiene virus»} \\
t:\ \text{«}L7\text{ no tiene teclado»}
\end{array}
$$

Entre $p$ y $q$ no hay ninguna relación lógica que la teoría pueda ver. La proposición $p$ ni siquiera «sabe» que `L1` es uno de los computadores de los que habla. Son cinco letras sueltas, sin puentes entre ellas.

**Las tres limitaciones, en concreto.** El ejemplo expone tres carencias de la lógica proposicional:

| Limitación | En qué consiste |
|:---|:---|
| **No distingue el contenido interno de las proposiciones.** | Trata cada enunciado como un átomo indivisible. No puede razonar sobre los objetos que aparecen dentro de la frase: si se acepta como regla de fondo que un computador con el SO dañado no funciona, no hay forma de ver el choque entre «todos funcionan» y «`L4` tiene el SO dañado», porque la teoría no sabe que `L4` es uno de los computadores de los que habla $p$. |
| **No expresa generalizaciones ni excepciones de forma general.** | No puede decir «todos los computadores **excepto** `L4` funcionan», ni reglas como «**si** un computador tiene virus, **entonces** no funciona bien», al menos no de manera compacta. Con pocos computadores se podría enumerar caso por caso con una letra para cada computador ($q_1 \land q_2 \land \neg q_4 \land \dots$), pero eso no escala: para cien computadores harían falta cien letras sueltas, y ninguna regla que las conecte. |
| **No conecta internamente las ideas.** | Como no ve el interior de las frases, no puede responder «¿qué computadores pertenecen al laboratorio?», «¿qué significa "funcionar correctamente"?» o «¿un computador con virus funciona o no?». |

> **La lógica que hace falta.** La lógica proposicional es excelente para verdades **globales y simples** («llueve», «el sitio está en línea»). Para modelar un sistema realista, con objetos, propiedades individuales, reglas generales y excepciones, hace falta la **lógica de predicados**, también llamada **lógica cuantificacional** por el papel central de los cuantificadores $\forall$ y $\exists$. En este curso los dos nombres son sinónimos de una introducción a lo que, en un contexto más formal, se conoce como **lógica de primer orden** (*FOL*, por *First-Order Logic*): la que cuantifica sobre individuos.
{: .important }

**La pista está en la gramática: sujeto y predicado.** ¿Por dónde empezar a «abrir la caja»? Por algo que usted ya conoce desde la escuela: muchas oraciones que afirman algo se pueden separar en dos partes:

- **Sujeto:** de quién o de qué se habla.
- **Predicado:** lo que se dice del sujeto.

<img src="{{ '/assets/images/lessons/mod2/clase6/cumputador_bueno.png' | relative_url }}" alt="El computador L1 con un visto bueno verde." width="150" style="display: block; margin: 0 auto;">

*Figura 2. El computador L1, que funciona.*

Tome la frase del computador `L1` (Figura 2):

$$
\begin{array}{l}
\underbrace{\text{El computador }L1}_{\textbf{Sujeto}} \\
\qquad \underbrace{\text{está funcionando correctamente}}_{\textbf{Predicado}}
\end{array}
$$

O esta otra, con un perro (Figura 3):

<img src="{{ '/assets/images/lessons/mod2/clase6/perro_bart.png' | relative_url }}" alt="Ilustración del perro de Bart Simpson." width="120" style="display: block; margin: 0 auto;">

*Figura 3. El perro de Bart.*

$$\underbrace{\text{El perro de Bart}}_{\textbf{Sujeto}}\ \underbrace{\text{se llama Ayudante de Santa}}_{\textbf{Predicado}}$$

**Ejemplo resuelto (modelado) — el salto: separar el sujeto del predicado.** Escriba «El computador `L1` está funcionando correctamente» sin comprimirla en una sola letra.

En **lógica proposicional**, la unidad es la proposición: toda la frase se comprime en una letra, y solo interesa si es verdadera o falsa. En **lógica de predicados** se separa el sujeto del predicado y se modelan por separado:

- el **sujeto** se representa como un objeto o individuo: aquí, `L1`;
- el **predicado** se representa como una propiedad o relación: aquí, «…está funcionando correctamente», que se escribe $funciona(x)$.

Al unir el predicado con el objeto concreto se obtiene

$$funciona(L1),$$

que se lee «`L1` está funcionando correctamente». La diferencia con $p$ es abismal: ahora la expresión **contiene** al objeto `L1`. Se puede hablar de $funciona(L2)$, de $funciona(L7)$ o de $funciona(x)$ para un computador cualquiera $x$. Las otras tres frases quedan igual: $soMalo(L4)$, $tieneVirus(L5)$, $sinTeclado(L7)$. Acabamos de abrir la caja.

**Su turno.** *Compruebe su comprensión.* En lógica proposicional, ¿cuántas letras distintas hacen falta para representar «`L1` funciona», «`L2` funciona» y «`L3` funciona»? ¿Y en lógica de predicados, con el predicado $funciona(x)$?

<details markdown="1">
<summary>Ver la respuesta</summary>

En lógica proposicional hacen falta **tres letras distintas** ($p$, $q$, $r$), sin ninguna relación visible entre ellas. En lógica de predicados basta **un solo predicado** $funciona(x)$ aplicado a tres objetos: $funciona(L1)$, $funciona(L2)$, $funciona(L3)$. La estructura común («…funciona») queda capturada una sola vez. Esa economía es la que permite, en la Parte III, decir «todos funcionan» de un solo golpe.

</details>

**Para fijar:** la lógica proposicional ve frases enteras; la de predicados separa de quién se habla (el objeto) y lo que se dice de él (el predicado).

---

# Parte II — Universo, objetos, constantes, variables y predicados

*Lectura: unos 5 minutos.*

Para trabajar con lógica de predicados hace falta un vocabulario preciso. Esta Parte define, uno por uno, los bloques con los que se arma toda fórmula.

> **Definición — universo y objeto.** El **universo** (también llamado **dominio del discurso**) es el conjunto de **todos los objetos** sobre los que se razona: el «mundo» que se está modelando. Un **objeto** (también llamado **individuo** o **elemento**) es un **miembro concreto** del universo.
{: .important }

Un punto crucial: **el universo lo define quien modela el problema**. No es algo fijo; depende del contexto, y la misma pregunta puede tener respuestas distintas según el universo elegido:

| Contexto | Universo | Un objeto |
|:---|:---|:---|
| Computadores del laboratorio | $\lbrace L1, L2, \dots, L8\rbrace $ | $L6$ |
| Transformers | $\lbrace Megatron, Optimus, \dots\rbrace $ | $Optimus$ |
| Números reales | $(-\infty, +\infty)$ | $\pi$ |
| Apóstoles | $\lbrace Pedro, Juan, Santiago, \dots\rbrace $ | $Pedro$ |
| Números enteros, $\mathbb{Z}$ | $\lbrace \dots, -1, 0, 1, \dots\rbrace $ | $4$ |

Elegir el universo es la primera decisión de todo modelado: fija de qué objetos se puede hablar y, con ello, qué afirmaciones tienen sentido. La Parte VII muestra que también puede cambiar la forma de la fórmula.

> **Definición — constante y variable.** Una **constante** es un símbolo que **nombra a un objeto específico** del universo; se refiere siempre al mismo individuo. Una **variable** es un símbolo que representa a **cualquier objeto** del universo; no tiene un valor fijo por sí sola.
{: .important }

`L6`, `Optimus`, `Pedro` y `4` son constantes: cada una señala a un individuo fijo.

**Ejemplo resuelto (cálculo) — Homero: variable y constante.** Con el universo $U$ de los personajes de Los Simpson (Homero, Marge, Ayudante de Santa, …) y el predicado $persona(x)$: «$x$ es una persona», compare $persona(x)$ con $persona(homero)$. La distinción es la misma que en programación:

- $x$ es una **variable**: no se sabe quién es, puede cambiar. $persona(x)$ no es verdadera ni falsa hasta saber quién es $x$.
- $homero$ es una **constante**: se refiere a un individuo específico del universo. $persona(homero)$, «Homero es una persona», es verdadera.

Con la constante $ayudanteDeSanta$, el perro de la familia, $persona(ayudanteDeSanta)$ es falsa. Que la variable $x$ toma valores en el universo $U$ se escribe $x \in U$, y se lee «$x$ pertenece a $U$».

> **Definición — predicado y aridad.** Un **predicado** expresa una **propiedad** de un objeto o una **relación** entre objetos del universo: describe *qué es cierto* de ellos. Su **aridad** es el número de objetos que relaciona.
{: .important }

| Tipo | Significado | Ejemplo |
|:---|:---|:---|
| **Unitario**, $P(x)$ | Propiedad de **un** objeto | $enfermo(x)$: «$x$ está enfermo» |
| **Binario**, $Q(x, y)$ | Relación entre **dos** objetos | $medico(x, y)$: «$x$ es el médico de $y$» |
| **Ternario**, $R(x, y, z)$ | Relación entre **tres** objetos | $dijo(x, y, z)$: «$x$ le dijo a $y$ que $z$» |

**Ejemplo resuelto (modelado) — Ratchet, Optimus y $dijo$.** Formalice «Optimus Prime está enfermo», «Ratchet es el médico de Optimus» y «Ratchet le dijo a Optimus que está enfermo».

**Predicado unitario.** «Optimus Prime está enfermo» aplica $enfermo(x)$ al objeto $optimus$ (Figura 4):

<img src="{{ '/assets/images/lessons/mod2/clase6/optimus_enfermo.png' | relative_url }}" alt="Optimus Prime enfermo en cama, que representa el predicado enfermo(optimus)." width="220" style="display: block; margin: 0 auto;">

*Figura 4. Optimus Prime enfermo en cama: $enfermo(optimus)$.*

$$enfermo(optimus)$$

**Predicado binario.** «Ratchet es el médico de Optimus» relaciona **dos** objetos (Figura 5):

<img src="{{ '/assets/images/lessons/mod2/clase6/optimus-doctor.png' | relative_url }}" alt="Ratchet revisando a Optimus Prime, que representa el predicado medico(ratchet, optimus)." width="320" style="display: block; margin: 0 auto;">

*Figura 5. Ratchet revisa a Optimus: $medico(ratchet, optimus)$.*

$$medico(ratchet, optimus)$$

**Predicado ternario.** «Ratchet le dijo a Optimus que está enfermo» relaciona **tres** cosas: quién habla ($ratchet$), a quién ($optimus$) y qué ($enfermo(optimus)$):

$$dijo(ratchet,\ optimus,\ enfermo(optimus))$$

> **Duda frecuente — ¿el tercer argumento puede ser una fórmula?** Una precisión honesta: en lógica de primer orden **estricta**, el tercer argumento de $dijo$ debería ser un objeto, no una fórmula como $enfermo(optimus)$ (que es una proposición). Aquí se usa de forma **informal**, para ilustrar la idea de un predicado ternario. Más adelante en su formación verá cómo se maneja esto con todo el rigor; por ahora, quédese con la idea de que un predicado puede relacionar tres objetos.
{: .note }

**Su turno.** Con el universo $U = \lbrace L1, \dots, L8\rbrace $ y el predicado $funciona(x)$, clasifique como universo, variable o constante: (a) $U$; (b) la $x$ de $funciona(x)$; (c) el símbolo $L6$.

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Universo: el conjunto de todos los objetos sobre los que se razona. (b) Variable: representa a cualquier computador del universo. (c) Constante: nombra al computador `L6`, un objeto fijo del universo.

</details>

**Para fijar:** el universo dice de qué se habla; las constantes nombran objetos fijos, las variables a cualquiera, y los predicados dicen qué es cierto de uno o de varios de ellos.

---

# Parte III — Conjunto de verdad y cuantificadores

*Lectura: unos 6 minutos.*

Ya se puede hablar de objetos individuales. Ahora viene la pregunta «¿para cuáles se cumple?» y, con ella, la herramienta que da nombre a toda esta rama, la lógica *cuantificacional*: poder decir «todos» y «algunos».

> **Definición — conjunto de verdad.** El **conjunto de verdad** de un predicado $P(x)$ en el dominio $D$ es el **subconjunto de $D$** formado por **todos los elementos para los cuales $P$ es verdadero**: $\lbrace \ x \in D \mid P(x)\ \rbrace $.
{: .important }

**Ejemplo resuelto (cálculo) — los autobots.** Sea $D$ el dominio de todos los Transformers (Autobots y Decepticons) y el predicado $autobot(x)$: «$x$ es un autobot» (Figura 6). Su conjunto de verdad es $\lbrace \ x \in D \mid autobot(x)\ \rbrace $ (se lee «el conjunto de los $x$ de $D$ tales que $autobot(x)$»), el subconjunto de los Transformers que son autobots. Evaluando el predicado en dos objetos: $autobot(optimus) = V$ y $autobot(megatron) = F$. Así, $optimus$ **pertenece** al conjunto de verdad y $megatron$ **no**.

<img src="{{ '/assets/images/lessons/mod2/clase6/transformers.png' | relative_url }}" alt="Los Autobots en acción; el conjunto de verdad de autobot(x) reúne a los que cumplen la propiedad." width="320" style="display: block; margin: 0 auto;">

*Figura 6. Los Autobots: el conjunto de verdad de $autobot(x)$.*

> **Definición — cuantificadores.** Los **cuantificadores** indican **cuántos elementos** del dominio cumplen un predicado. El **cuantificador universal** $\forall x$ se lee «para todo $x$»: $\forall x\ P(x)$ es verdadera si $P$ se cumple para **todos** los elementos del dominio. El **cuantificador existencial** $\exists x$ se lee «existe al menos un $x$»: $\exists x\ P(x)$ es verdadera si $P$ se cumple para **al menos uno**.
{: .important }

**Ejemplo resuelto (cálculo) — las caritas.** Con el predicado $smiling(x)$: «$x$ está sonriendo» (Figura 7), evalúe $\exists x\ smiling(x)$ y $\forall x\ smiling(x)$ en las dos poblaciones de las Figuras 8 y 9.

<img src="{{ '/assets/images/lessons/mod2/clase6/cara_predicado.png' | relative_url }}" alt="Una variable x que se conecta con el predicado smiling(x)." width="150" style="display: block; margin: 0 auto;">

*Figura 7. Una carita cualquiera, $x$, y el predicado $smiling(x)$.*

En la primera población (Figura 8) solo una carita sonríe. Para el existencial basta con que **una** cumpla: $\exists x\ smiling(x) = V$. Para el universal se exige que **todas** cumplan, y cinco no sonríen: $\forall x\ smiling(x) = F$.

<img src="{{ '/assets/images/lessons/mod2/clase6/cuantificador_existencial.png' | relative_url }}" alt="Población de seis caritas: una sola sonríe y las otras cinco no." width="360" style="display: block; margin: 0 auto;">

*Figura 8. Seis caritas; solo una sonríe.*

En la segunda población (Figura 9) **todas** sonríen: $\forall x\ smiling(x) = V$, y también $\exists x\ smiling(x) = V$. Si una sola no sonriera, el universal sería falso.

<img src="{{ '/assets/images/lessons/mod2/clase6/cuantificador_universal.png' | relative_url }}" alt="Población de seis caritas en la que todas sonríen." width="360" style="display: block; margin: 0 auto;">

*Figura 9. Seis caritas; todas sonríen.*

Fíjese en lo que hizo el cuantificador: $smiling(x)$, por sí sola, no es verdadera ni falsa hasta saber quién es $x$; $\forall x\ smiling(x)$ habla de **toda la población de una vez** y sí tiene un valor. La Parte IV le pone nombre a esa diferencia.

**Ejemplo resuelto (modelado) — el laboratorio, por fin.** Escriba «Todos los computadores del laboratorio están funcionando correctamente» y decida su valor con los datos de la Figura 1.

La frase ya no es una caja cerrada. Si el universo son los computadores en general, hace falta decir cuáles son del laboratorio:

$$\forall x\ \bigl(computadorLIS(x) \rightarrow funciona(x)\bigr),$$

que se lee «para todo $x$, si $x$ es un computador del laboratorio, entonces $x$ funciona». De ella **sí** se deduce, por ejemplo, que si `L1` es un computador del laboratorio, entonces `L1` funciona: exactamente lo que la lógica proposicional no podía hacer.

Si el universo son solo los ocho, $U = \lbrace L1, \dots, L8\rbrace $, la frase es $\forall x\ funciona(x)$. Con la Figura 1: $funciona(L4)$, $funciona(L5)$ y $funciona(L7)$ son falsas, así que $\forall x\ funciona(x) = F$; y como $funciona(L1)$ es verdadera, $\exists x\ funciona(x) = V$.

**Qué conviene observar.** Con el universo amplio, $computadorLIS(x)$ aporta información y hace falta el conectivo $\rightarrow$. Con el universo de los ocho, $computadorLIS(x)$ sería verdadero para todo el universo (redundante), y la fórmula se simplifica a $\forall x\ funciona(x)$. Es el mismo fenómeno de la Parte VII y del Expediente Gallinero.

**Su turno.** Con $U = \lbrace L1, \dots, L8\rbrace $ y los datos de la Figura 1, escriba por extensión el conjunto de verdad de $funciona(x)$ y el de $tieneVirus(x)$ (de los ocho, solo `L5` tiene virus).

<details markdown="1">
<summary>Ver la respuesta</summary>

El conjunto de verdad de $funciona(x)$ es $\lbrace L1, L2, L3, L6, L8\rbrace $: todos menos `L4` (SO dañado), `L5` (virus) y `L7` (sin teclado). El de $tieneVirus(x)$ es $\lbrace L5\rbrace $.

</details>

**Para fijar:** el conjunto de verdad responde «¿para cuáles?»; $\forall$ exige que el conjunto de verdad sea todo el universo, y $\exists$, que no sea vacío.

---

# Parte IV — Función proposicional; variables libres y ligadas

*Lectura: unos 3 minutos.*

La Parte III mostró que $smiling(x)$, sola, no tiene valor de verdad, y que el cuantificador se lo da. Esa diferencia tiene nombre.

> **Definición — función proposicional.** Una **función proposicional** es una expresión que **contiene variables libres** ($x$, $y$, …) y que **todavía no es una proposición**: aún no tiene un valor de verdad.
{: .important }

Una función proposicional se convierte en **proposición** (con valor V o F) de dos maneras:

1. **Asignándole valores** a sus variables: reemplazando cada variable por un objeto concreto.
2. **Cuantificando todas sus variables libres**, como en la Parte III.

**Ejemplo resuelto (cálculo) — una variable.** Con el universo de los números enteros y $P(x)$: «$x$ es mayor que 5», clasifique $P(x)$, $P(7)$, $P(3)$, $\forall x\ P(x)$ y $\exists x\ P(x)$.

| Expresión | ¿Qué es? |
|:---:|:---|
| $P(x)$ | Función proposicional (1 variable): sin valor de verdad |
| $P(7)$ | Proposición **verdadera** ($7 > 5$) |
| $P(3)$ | Proposición **falsa** ($3 \not> 5$) |
| $\forall x\ P(x)$ | Proposición **falsa**: $P(3)$ es un caso que no cumple |
| $\exists x\ P(x)$ | Proposición **verdadera**: $P(7)$ cumple |

**Ejemplo resuelto (cálculo) — tres variables.** Con $R(x, y, z)$: «$x + y = z$» sobre los enteros:

| Expresión | ¿Qué es? |
|:---:|:---|
| $R(x, y, z)$ | Función proposicional (3 variables) |
| $R(2, -1, 5)$ | Proposición **falsa** ($2 + (-1) = 1 \neq 5$) |
| $R(3, 4, 7)$ | Proposición **verdadera** ($3 + 4 = 7$) |
| $R(x, 3, z)$ | Función proposicional (2 variables libres: $x$ y $z$) |

Si se fijan **algunas** variables pero quedan otras libres, se sigue teniendo una función proposicional, con menos variables.

**Variable libre y variable ligada.** Una **variable ligada** es una que un cuantificador alcanza; una **variable libre**, una que ningún cuantificador alcanza. El cuantificador tiene que ligar **todas** las variables libres, no solo alguna: con $R(x, y)$, la expresión $\forall x\ R(x, y)$ **todavía no es una proposición**, porque $y$ sigue libre.

| Expresión | Variables libres | ¿Qué es? |
|:---:|:---:|:---|
| $P(x)$ | $x$ | Función proposicional |
| $P(a)$, con $a$ una constante | ninguna | Proposición |
| $\forall x\ P(x)$ | ninguna ($x$ ligada) | Proposición |
| $R(x, y)$ | $x$, $y$ | Función proposicional |
| $\forall x\ R(x, y)$ | $y$ ($x$ ligada) | **Sigue siendo función proposicional** |
| $\forall x\ R(x, 3)$ | ninguna ($x$ ligada; $y$ reemplazada por $3$) | Proposición |

> **Duda frecuente — ¿predicado y función proposicional son lo mismo?** En cursos introductorios muchos textos usan los dos términos casi como sinónimos, y para efectos prácticos puede tratarlos así. La distinción fina: el **predicado** es la propiedad o relación en sí ($funciona$, $enfermo$), y la **función proposicional** es la expresión que se obtiene al aplicarlo a variables ($funciona(x)$).
{: .note }

**Su turno.** Con $Q(x)$: «$x$ es primo» sobre los enteros positivos, clasifique como función proposicional o proposición (y en este caso, V o F): (a) $Q(x)$; (b) $Q(9)$; (c) $\forall x\ Q(x)$; (d) $\forall x\ (Q(x) \lor Q(y))$.

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Función proposicional ($x$ libre). (b) Proposición falsa ($9 = 3 \cdot 3$). (c) Proposición falsa ($Q(4)$ no se cumple). (d) Función proposicional: $x$ quedó ligada, pero $y$ sigue libre.

</details>

**Para fijar:** una función proposicional tiene variables libres; se vuelve proposición cuando no le queda ninguna variable libre: asignando o cuantificando cada una.

---

# Parte V — Expresiones compuestas y verificación de tipos

*Lectura: unos 5 minutos.*

Los predicados y los cuantificadores se combinan con los **conectivos** que ya conoce ($\neg$, $\land$, $\lor$, $\rightarrow$, $\leftrightarrow$) para formar una **expresión compuesta**: una afirmación sobre varios objetos, propiedades y condiciones a la vez.

**Ejemplo resuelto (cálculo) — Steinmetz y Einstein.** El universo son las personas de la fotografía de la Figura 10, con $P(x)$: «$x$ es profesor» y $Q(x)$: «$x$ es ingeniero». Escriba «$x$ es profesor y es ingeniero» y evalúela para Charles Proteus Steinmetz ($CPS$), ingeniero eléctrico y profesor universitario.

<img src="{{ '/assets/images/lessons/mod2/clase6/charles-proteus.png' | relative_url }}" alt="Fotografía histórica en blanco y negro de un grupo de hombres con abrigo y sombrero; al centro, de traje claro, Charles Proteus Steinmetz, y entre los demás, Albert Einstein." width="240" style="display: block; margin: 0 auto;">

*Figura 10. Charles Proteus Steinmetz (al centro, de traje claro) en una fotografía histórica en la que también aparece Albert Einstein. Recorte de una fotografía del 23 de abril de 1921 en la estación de radio transatlántica de RCA en New Brunswick (Nueva Jersey); autor: Radio Corporation of America (Hagley Museum and Library, vía [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Albert_Einstein_with_engineers_and_scientists_-_RCA_radio_station_-_Hagley_Archives_-_restoration1.jpg)); dominio público.*

La expresión es $P(x) \land Q(x)$. Mientras tenga la variable libre $x$, es una **función proposicional**. Al reemplazar $x$ por $CPS$ se convierte en una **proposición**:

$$P(CPS) \land Q(CPS) = V \land V = V.$$

**Verificación de tipos.** Cuando las expresiones se complican, es fácil combinar mal las piezas. La **verificación de tipos** describe, para cada pieza, sobre qué opera y qué produce:

| Elemento | Opera sobre… y produce… | Ejemplo |
|:---|:---|:---|
| **Conectivos** ($\neg, \land, \lor, \rightarrow, \leftrightarrow$) | Proposiciones; produce una proposición | $P \land Q,\ \neg P,\ P \rightarrow Q$ |
| **Predicados** ($=$, $<$, $par$, …) | Objetos; produce una proposición | $mayorQue(x, y),\ x = y,\ par(x)$ |
| **Funciones** | Objetos; produce un **objeto** | $doble(2) = 4,\ padreDe(Lisa) = Homero$ |

La tabla muestra el caso ya instanciado: si queda una variable libre, como en $mayorQue(x, y)$, el resultado sigue siendo una función proposicional (Parte IV). La distinción más útil es la última fila: una **función**, en el sentido matemático, toma objetos y **devuelve otro objeto** ($doble(2)$ es el número 4; $padreDe(Lisa)$ es Homero), mientras que un **predicado** devuelve un valor de verdad. Confundirlos es una fuente típica de errores: $par(2)$ es verdadero; $doble(2)$ no es ni verdadero ni falso, es un número, y por eso $doble(2) \land par(2)$ no tiene sentido.

**Ejemplo resuelto (modelado) — Homero: «Sin tele y sin cerveza, Homero pierde la cabeza».** Formalícelo con el universo $U$ = las personas y cosas de la casa de los Simpson (Homero incluido), los predicados $C(x)$: «$x$ es cerveza», $T(y)$: «$y$ es un televisor», $P(z)$: «$z$ pierde la cabeza» y la constante $h$ (Homero) (Figura 11).

<img src="{{ '/assets/images/lessons/mod2/clase6/homero.png' | relative_url }}" alt="Homero pensando dos frases: una en lenguaje natural y otra en lógica formal." width="320" style="display: block; margin: 0 auto;">

*Figura 11. Homero, entre el lenguaje natural y el formal.*

$$\bigl(\neg\exists x\ C(x) \land \neg\exists y\ T(y)\bigr) \rightarrow P(h)$$

«Si no hay cerveza y no hay tele, entonces Homero pierde la cabeza.» La fórmula tiene **dos cuantificadores independientes**: cada uno abre y cierra su propio alcance.

**Qué conviene observar.** El universo hace el trabajo de «en casa»: $\neg\exists x\ C(x)$ dice «no hay cerveza **en el universo**». Con el universo de la casa, eso es «no hay cerveza en casa»; con un universo de todas las cosas del mundo, la misma fórmula diría que no existe cerveza en ninguna parte, y haría falta un predicado más, $enCasa(x)$. La constante $h$ nombra a Homero, que tiene que estar en el universo.

<details markdown="1">
<summary>Un vistazo adelante: el «modelo» (opcional)</summary>

<img src="{{ '/assets/images/lessons/mod2/clase6/modelos.png' | relative_url }}" alt="Diagrama que separa la sintaxis (fórmulas y reglas de inferencia) de la semántica (modelos)." width="360" style="display: block; margin: 0 auto;">

*Figura 12. Sintaxis y semántica: las fórmulas y sus modelos. Las etiquetas están en inglés: «Syntax» es sintaxis; «formula», fórmula; «Inference rules», reglas de inferencia; «Semantics», semántica, y «models», modelos.*

En lógica, un **modelo** es una interpretación (la Figura 12 separa las fórmulas de sus modelos) que asigna significado a los símbolos de un lenguaje lógico; se dice que es modelo de un conjunto de fórmulas si las hace verdaderas. En **lógica proposicional**, un modelo asigna a cada símbolo proposicional un valor de verdad (una fila de la tabla de verdad). Por ejemplo, con $p$: «Clotilde domina el cálculo» y $q$: «Ramón domina el cálculo», el modelo

$$w = \lbrace p: 1,\ q: 0\rbrace$$

hace verdadera $p \land \neg q$. En **lógica cuantificacional**, un modelo es más rico: define un universo de objetos y asigna un significado a cada constante, predicado y función. Elegir el universo y el significado de los predicados es, precisamente, construir el modelo.

</details>

**Su turno.** (a) Formalice «Albert Einstein era un físico nacido en Alemania» con $F(x)$: «$x$ es físico» y $N(x)$: «$x$ nació en Alemania». (b) En la fotografía de la Figura 10 está también Albert Einstein ($AE$), que era profesor pero no ingeniero. Evalúe $P(AE) \land Q(AE)$, con $P$ y $Q$ del ejemplo de Steinmetz.

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) $F(einstein) \land N(einstein)$: una expresión compuesta con la constante $einstein$; es una proposición, porque no le quedan variables libres. (b) $P(AE) \land Q(AE) = V \land F = F$: basta que falle una de las dos partes.

</details>

**Para fijar:** los conectivos operan sobre proposiciones; los predicados las producen a partir de objetos; las funciones producen objetos, no valores de verdad.

---

# Parte VI — Traducción: seis pasos y formas A, E, I, O

*Lectura: unos 4 minutos.*

Una de las habilidades centrales de esta rama, y una de las más útiles para un ingeniero, es **traducir** entre el lenguaje natural y el formal: para dar sentido preciso a un concepto nuevo, o para leer un requisito de software y capturar exactamente lo que pide, sin ambigüedad. Conviene un método ordenado:

> **Estrategia — traducir a lógica de predicados.**
>
> 1. **Identificar** las proposiciones simples o propiedades involucradas.
> 2. **Definir** los predicados y las constantes: el «diccionario» del problema.
> 3. **Determinar** el universo: ¿sobre qué se está hablando?
> 4. **Identificar la estructura**: ¿es universal, existencial, negada, condicional?
> 5. **Aplicar la forma aristotélica** que corresponda, si alguna aplica.
> 6. **Escribir** la expresión y **verificar** que captura el significado original.
>
> Los pasos 2 y 3 se revisan juntos: el universo decide qué predicados hacen falta (Parte VII).
{: .tip }

Las **formas aristotélicas** son cuatro plantillas, llamadas A, E, I y O, que cubren los patrones de cuantificación más comunes. Son una guía, no una camisa de fuerza: el lenguaje natural puede requerir combinarlas.

| Forma | Enunciado típico | Traducción |
|:---:|:---|:---:|
| **A** (universal afirmativa) | «Todo $S$ es $P$» | $\forall x\ (S(x) \rightarrow P(x))$ |
| **E** (universal negativa) | «Ningún $S$ es $P$» | $\forall x\ (S(x) \rightarrow \neg P(x))$ |
| **I** (particular afirmativa) | «Algún $S$ es $P$» | $\exists x\ (S(x) \land P(x))$ |
| **O** (particular negativa) | «Algún $S$ no es $P$» | $\exists x\ (S(x) \land \neg P(x))$ |

Las dos **universales** (A, E) usan $\forall$ con $\rightarrow$; las dos **particulares** (I, O) usan $\exists$ con $\land$.

> **Error común — emparejar mal el cuantificador y el conectivo.** Para «Algún $S$ es $P$» se tiende a escribir $\exists x\ (S(x) \rightarrow P(x))$. Por la tabla del $\rightarrow$, esa fórmula es verdadera apenas exista **un solo** objeto que **no** cumpla $S$ (antecedente falso, implicación verdadera), sin importar nada sobre $P$: no captura «algún $S$ es $P$». Al revés, $\forall x\ (S(x) \land P(x))$ no dice «todo $S$ es $P$», sino que **todo el universo** es $S$ y $P$ a la vez. Al traducir estas formas, $\forall$ va con $\rightarrow$ y $\exists$ va con $\land$. Es un patrón de traducción, no una regla de formación: las otras combinaciones son fórmulas válidas que dicen otra cosa.
{: .warning }

**Ejemplo resuelto (justificación) — el comediante.** Con $C(x)$: «$x$ es un comediante», $F(x)$: «$x$ es gracioso» y el universo de todas las personas, traduzca a lenguaje natural y diga la forma de: (a) $\forall x\ (C(x) \rightarrow F(x))$; (b) $\forall x\ (C(x) \land F(x))$; (c) $\exists x\ (C(x) \rightarrow F(x))$; (d) $\exists x\ (C(x) \land F(x))$.

La clave es leer el cuantificador y el conectivo juntos.

- **(a)** Forma A: «**Todo comediante es gracioso**» (para toda persona, si es comediante, entonces es graciosa).
- **(b)** Universal con conjunción, sin forma aristotélica: «**Todas las personas son comediantes y graciosas**». Note lo fuerte (y absurdo) de la afirmación: no habla de los comediantes, sino de **toda persona del universo**.
- **(c)** Existencial con implicación, sin forma aristotélica: «Existe una persona tal que, si es comediante, entonces es graciosa». Es una afirmación **débil**: basta una persona que **no** sea comediante para que sea verdadera.
- **(d)** Forma I: «**Hay al menos un comediante que es gracioso**».

**Qué conviene observar.** El par (c) y (d) es el Error común en acción: para decir «hay un comediante gracioso», la fórmula correcta es (d), con $\land$; la (c) es sintácticamente válida, pero dice algo mucho más débil.

**Su turno.** Diga la forma aristotélica de cada fórmula y léala en español, con el universo de los archivos y procesos de un equipo:

$$
\begin{array}{l}
\text{(a)}\ \forall x\ (archivo(x) \rightarrow \neg corrupto(x)) \\
\text{(b)}\ \exists x\ (proceso(x) \land \neg activo(x))
\end{array}
$$

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Forma E: «Ningún archivo está corrupto». (b) Forma O: «Algún proceso no está activo».

</details>

**Para fijar:** primero el diccionario y el universo; luego la estructura; las universales con $\rightarrow$, las particulares con $\land$.

---

# Parte VII — El universo decide la forma

*Lectura: unos 5 minutos.*

La Parte VI tradujo con un universo dado. Aquí el universo se elige, y la elección cambia la fórmula.

**Ejemplo resuelto (modelado) — el baloncesto.** Considere el enunciado «Para todo jugador de baloncesto $x$, $x$ es alto». ¿Cuáles de estas frases son equivalentes a él?

- **(a)** Todo jugador de baloncesto es alto.
- **(b)** Entre todos los jugadores de baloncesto, algunos son altos.
- **(c)** Algunas de las personas altas son jugadores de baloncesto.
- **(d)** Cualquier persona alta es un jugador de baloncesto.
- **(e)** Todas las personas que son jugadores de baloncesto son altas.
- **(f)** Cualquier persona que es un jugador de baloncesto es una persona alta.

**Paso 1 — Formalizar el enunciado base.** Con el universo de las personas, $basket(x)$: «$x$ es jugador de baloncesto» y $alto(x)$: «$x$ es alto», el enunciado es una forma A:

$$\forall x\ \bigl(basket(x) \rightarrow alto(x)\bigr)$$

**Paso 2 — Comparar.** Dos frases son equivalentes si sus fórmulas tienen el mismo valor de verdad en todo universo. Aquí basta comparar con la forma A:

- **(a), (e), (f)** se formalizan igual: $\forall x\ (basket(x) \rightarrow alto(x))$. **Son equivalentes.**
- **(b)** es $\exists x\ (basket(x) \land alto(x))$ (forma I): habla de algunos, no de todos. **No equivalente.**
- **(c)** es $\exists x\ (alto(x) \land basket(x))$: también existencial. **No equivalente.**
- **(d)** es $\forall x\ (alto(x) \rightarrow basket(x))$: **invierte la flecha**, es el recíproco del original. **No equivalente.**

**Respuesta.** Son equivalentes **(a), (e) y (f)**.

> **Error común — invertir la flecha.** (d) «usa las mismas palabras» y no es equivalente: $basket(x) \rightarrow alto(x)$ («si es jugador, es alto») no es lo mismo que $alto(x) \rightarrow basket(x)$ («si es alto, es jugador»). Confundir un condicional con su recíproco ([1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte III) es uno de los errores más frecuentes al traducir.
{: .warning }

**Paso 3 — Dos soluciones, según el universo.** El mismo enunciado admite dos formalizaciones correctas.

**Forma 1 — el universo son los jugadores de baloncesto.** Ser jugador ya está en el universo y no necesita predicado: $\forall x\ alto(x)$.

**Forma 2 — el universo son las personas.** Ser jugador ya no está garantizado y hay que decirlo con un predicado:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | Universo: las personas | Lo que se elige al modelar |
| 2 | Variable: $x$, una persona cualquiera | La frase habla de «todo jugador» |
| 3 | Predicados: $basket(x)$ y $alto(x)$ | «Jugador» ya no lo da el universo |
| 4 | Fórmula: $\forall x\ (basket(x) \rightarrow alto(x))$ | Forma A, $\forall$ con $\rightarrow$ |
{: .tabla-razon }

La tabla recorre los seis pasos de la Parte VI en otro orden: primero el universo (paso 3), luego la variable y los predicados (pasos 1 y 2) y al final la estructura, la forma y la fórmula (pasos 4 a 6).

**Ejemplo resuelto (justificación) — «No todo lo que brilla es oro».** Formalice el refrán y explique por qué hay dos respuestas correctas.

**Interpretación 1 — universo restringido: $U$ = las cosas que brillan.** «Brillar» ya está incorporado en el universo; solo hace falta $oro(x)$: «$x$ es oro». La frase dice que no es cierto que todos los objetos del universo sean oro:

$$\neg\ \forall x\ oro(x)$$

**Interpretación 2 — universo amplio: $U$ = todas las cosas.** «Brillar» ya **no** está garantizado y hace falta $brilla(x)$: «$x$ brilla», además de $oro(x)$:

$$\neg\ \forall x\ \bigl(brilla(x) \rightarrow oro(x)\bigr)$$

**La moraleja.** Las dos formalizaciones son correctas y dicen lo mismo *en el mundo real*, pero **se escriben distinto porque el universo es distinto**. En la primera, «brillar» es una condición de pertenencia al universo; en la segunda, un predicado que hay que verificar. **Antes de traducir, pregúntese siempre: ¿cuál es mi universo?** Esa decisión determina toda la fórmula. Los tipos también calzan: $brilla$ y $oro$ son predicados (de objetos producen un valor de verdad); $\neg$ y $\rightarrow$, conectivos; $\forall$, un cuantificador que convierte la función proposicional en proposición.

**Su turno.** Formalice «Ningún jugador de baloncesto es bajo» con los dos universos del ejemplo: (a) los jugadores de baloncesto; (b) las personas. Use $bajo(x)$: «$x$ es bajo».

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) $\forall x\ \neg bajo(x)$: el universo ya dice «jugador». (b) $\forall x\ (basket(x) \rightarrow \neg bajo(x))$: forma E, con el predicado que el universo ya no da.

</details>

**Para fijar:** un universo restringido absorbe un predicado y simplifica la fórmula; un universo amplio lo pide de vuelta, junto con su conectivo.

---

# Parte VIII — Evaluar en un universo y negar

*Lectura: unos 7 minutos.*

Con la fórmula escrita, falta saber si es verdadera en un universo concreto, y cómo negarla.

**Ejemplo resuelto (modelado) — el zoológico.** Un zoológico tiene siete perros café, dos perros negros, seis gatos grises, diez gatos negros, cinco pájaros azules, seis pájaros amarillos y un pájaro negro. Defina el universo, traduzca cada enunciado y determine su valor de verdad:

- **I.** Hay un animal en el zoológico que es rojo.
- **II.** Todo animal del zoológico o es un ave o es un mamífero.
- **III.** Todo animal del zoológico es de color café, gris o negro.
- **IV.** Hay un animal en el zoológico que no es ni gato ni perro.
- **V.** Ningún animal del zoológico es de color azul.
- **VI.** Hay en el zoológico un perro, un gato y un pájaro que tienen el mismo color.

**Universo:** los 37 animales del zoológico. **Predicados:** $perro(x)$, $gato(x)$, $ave(x)$ («$x$ es un ave», es decir, un pájaro), $mamifero(x)$ y uno por color: $rojo(x)$, $cafe(x)$, $gris(x)$, $negro(x)$, $azul(x)$, $amarillo(x)$. Como el universo ya son los animales del zoológico, no hace falta un predicado «está en el zoológico».

| Enunciado | Fórmula | Valor |
|:---:|:---|:---|
| I | $\exists x\ rojo(x)$ | F: ningún animal es rojo |
| II | $\forall x\ (ave(x) \lor mamifero(x))$ | V: perros y gatos son mamíferos; los pájaros, aves |
| III | $\forall x\ (cafe(x) \lor gris(x) \lor negro(x))$ | F: un pájaro azul no cumple |
| IV | $\exists x\ (\neg gato(x) \land \neg perro(x))$ | V: cualquier pájaro cumple |
| V | $\neg\exists x\ azul(x)$ | F: hay cinco pájaros azules |
| VI | En palabras (abajo) | V: un perro negro, un gato negro y el pájaro negro |

El VI dice «para algún color, hay un perro de ese color, un gato de ese color y un pájaro de ese color». Con los seis predicados de color se escribe como una disyunción, un término por color; el término del negro ya es verdadero.

<details markdown="1">
<summary>Ver la fórmula del VI</summary>

El término del negro es

$$
\begin{array}{l}
\exists x\ (perro(x) \land negro(x)) \\
\quad \land\ \exists y\ (gato(y) \land negro(y)) \\
\quad \land\ \exists z\ (ave(z) \land negro(z)),
\end{array}
$$

y la fórmula completa es la disyunción de ese término con los otros cinco, uno por color ($rojo$, $cafe$, $gris$, $azul$, $amarillo$). Cada cuantificador abre y cierra su propio alcance, como en el ejemplo de Homero: no hace falta anidarlos (anidar es poner un cuantificador dentro del alcance de otro; es tema de la 2.3).

</details>

> **Duda frecuente — en el V, ¿sirve $\neg\forall x\ azul(x)$?** No. $\neg\forall x\ azul(x)$ dice «**no todos** los animales son azules», que en este zoológico es **verdadero** (hay perros café). El V dice «**ninguno** es azul», que es $\neg\exists x\ azul(x)$, y es **falso**. Negar «todos» no es lo mismo que decir «ninguno».
{: .note }

**Negar un cuantificador.** La Duda frecuente lleva a la pregunta: ¿cómo se niega, en general, una afirmación cuantificada?

> **Definición — leyes de De Morgan para cuantificadores.** Negar una afirmación cuantificada **cambia el cuantificador** y niega el predicado:
> - $\neg\ \forall x\ P(x) \equiv \exists x\ \neg P(x)$: «no todos cumplen $P$» equivale a «existe al menos uno que no cumple $P$»;
> - $\neg\ \exists x\ P(x) \equiv \forall x\ \neg P(x)$: «no existe ninguno que cumpla $P$» equivale a «todos incumplen $P$».
{: .important }

Son la versión cuantificada de las leyes de De Morgan de la [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}) (Parte II): en un universo finito, $\forall$ es una conjunción larga y $\exists$, una disyunción larga. La intuición, con los pollos: decir «no todos los pollos robot funcionan» no significa que ninguno funcione, sino que **al menos uno** falla; y decir «no existe ningún pollo con virus» sí significa que **todos** están limpios. Con la ley, el V del zoológico es $\forall x\ \neg azul(x)$, y el refrán de la Parte VII queda como «existe algo que brilla y no es oro». Por la ley, $\neg\forall x\ (brilla(x) \rightarrow oro(x))$ equivale a $\exists x\ \neg(brilla(x) \rightarrow oro(x))$; y por la negación del condicional, $\neg(p \rightarrow q) \equiv p \land \neg q$ ([1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte VI), a $\exists x\ (brilla(x) \land \neg oro(x))$. El refrán niega una forma A y llega a una forma O. En general, A y O son negación una de la otra, y E e I también.

**Ejemplo resuelto (justificación) — un universo donde es verdadera y otro donde es falsa.** Para cada afirmación, dé un universo donde sea verdadera y otro donde sea falsa: (a) «Todos hablan hindi»; (b) «Hay alguien mayor de 21 años»; (c) «Cada dos personas tienen el mismo nombre»; (d) «Alguien conoce a más de otras dos personas».

**(a)** $\forall x\ hindi(x)$. Verdadera con el universo de **las personas que hablan hindi**: el universo es el conjunto de verdad, y nadie queda por fuera. Falsa con el universo de **los habitantes de la Tierra**: hay quien no habla hindi.

**(b)** Verdadera con los estudiantes de una universidad; falsa con los niños de un jardín infantil. (Su fórmula se escribe en el Problema guiado, al final de esta Parte.)

> **Error común — un universo que no garantiza el «todos».** Para que «Todos hablan hindi» sea verdadera, cada miembro del universo tiene que hablar hindi. «Los habitantes de la India» no sirve: basta un habitante que no hable hindi (un recién nacido, por ejemplo) para que sea falsa. Lo mismo con (c): «los habitantes de un pueblo» no sirve, porque basta que dos se llamen distinto. Un universo definido por la propiedad misma, o tan pequeño que se pueda revisar, sí lo garantiza.
{: .warning }

<details markdown="1">
<summary>Ver (c) y (d)</summary>

**(c)** Verdadera con un universo de **una sola persona**, por ejemplo $\lbrace$Homero Simpson$\rbrace$: no hay dos personas con nombres distintos. Falsa con **la familia Simpson**: Homero y Marge se llaman distinto. Su fórmula habla de dos personas a la vez, con dos variables; escribirla es tema de la 2.3.

**(d)** Verdadera con **los habitantes de Colombia**: alguien conoce a más de otras dos personas. Falsa con un universo como **«el primer humano en Marte»**: con menos de cuatro personas, nadie conoce a más de otras dos.

</details>

**Problema guiado — complete el último paso.** Formalice «Hay alguien mayor de 21 años», con universo «las personas» y $mayor21(x)$: «$x$ es mayor de 21 años».

**Paso 1 — Identificar la estructura.** «Hay alguien» señala una afirmación **existencial**: el cuantificador es $\exists$.

**Paso 2 — Elegir el conectivo (o su ausencia).** Hay un solo predicado y ninguna condición adicional que restrinja el sujeto: no hace falta combinar con $\land$ ni con $\rightarrow$. **Complete usted la fórmula:**

$$\exists x\ \bigl(\rule[-0.2em]{6em}{0.06em}\bigr)$$

<details markdown="1">
<summary>Ver la respuesta del último paso</summary>

$\exists x\ mayor21(x)$: «existe al menos una persona $x$ tal que $x$ es mayor de 21 años». No hace falta conectivo porque el universo ya delimita el sujeto. Compare con «algún estudiante es mayor de 21», que **sí** requiere $\exists x\ (estudiante(x) \land mayor21(x))$, forma I, porque «estudiante» es una restricción dentro de un universo más amplio.

</details>

**Su turno.** Niegue el enunciado III del zoológico, déjelo como un existencial y diga su valor de verdad.

<details markdown="1">
<summary>Ver la respuesta</summary>

Por la ley, $\neg\forall x\ (cafe(x) \lor gris(x) \lor negro(x))$ equivale a

$$\exists x\ \neg(cafe(x) \lor gris(x) \lor negro(x)),$$

y por De Morgan, a

$$\exists x\ (\neg cafe(x) \land \neg gris(x) \land \neg negro(x)).$$

Es decir, «hay un animal que no es café, ni gris, ni negro». Es **verdadera**: cualquier pájaro azul o amarillo cumple. Como el III era falso, su negación tenía que ser verdadera.

</details>

**Para fijar:** en un universo dado por una tabla, $\forall$ se confirma revisando todos y se refuta con un caso que falla; $\exists$ se confirma con uno que cumple y se refuta revisando todos; negar cambia el cuantificador y niega lo de adentro.

---

# 🗂️ Expediente Gallinero — El ingeniero pone orden en el laboratorio

*Este bloque aplica —no explica— los conceptos ya vistos.*

Vuelva al gallinero del caso. El ingeniero ya no está atado a la lógica proposicional: tiene predicados y cuantificadores. Este es su modelo formal.

**El universo:** $U = \lbrace P1, \dots, P8\rbrace $, los ocho pollos robot del laboratorio.

**El diccionario:**

| Predicado | Significado |
|:---|:---|
| $funciona(x)$ | «$x$ está operativo (sin avería)» |
| $tieneVirus(x)$ | «$x$ tiene el firmware infectado» |
| $respaldo(x, y)$ | «$x$ es el pollo de respaldo de $y$» |

**Qué conviene observar.** Como el universo ya son los ocho pollos robot, un predicado $robot(x)$ sería verdadero para todo el universo: redundante. Por eso el diccionario no lo incluye. Es el mismo principio de la Parte VII: el universo elegido determina la forma de la fórmula. En los Ejercicios propuestos de las Partes VI a VIII el universo se amplía con otros dispositivos, y ahí $robot(x)$ vuelve a hacer falta.

Ahora el ingeniero puede escribir, por fin, la frase con la que soñaba al inicio:

$$\forall x\ funciona(x)$$

«Para todo $x$ (del gallinero), $x$ funciona.» A diferencia de la caja cerrada $p$ del caso, de esta afirmación **sí** se deduce información sobre cada pollo: si $\forall x\ funciona(x)$ es verdadera, entonces en particular $funciona(P3)$ también lo es. Con el mismo vocabulario, el resto del tablero:

- «Existe al menos un pollo robot con el firmware infectado» (sin conectivo: el universo ya delimita el sujeto, como en el Problema guiado): $\exists x\ tieneVirus(x)$.
- «Ningún pollo robot con virus está operativo» (forma E): $\forall x\ \bigl(tieneVirus(x) \rightarrow \neg funciona(x)\bigr)$.
- «El pollo P7 es el respaldo del pollo P3» (predicado binario, con dos constantes del universo): $respaldo(P7, P3)$.

**El tablero.** Esta es la lectura del monitoreo:

| Pollo | $funciona$ | $tieneVirus$ |
|:---:|:---:|:---:|
| P1 | V | F |
| P2 | V | F |
| P3 | F | F |
| P4 | V | F |
| P5 | F | V |
| P6 | V | F |
| P7 | V | F |
| P8 | F | V |

Con él, el ingeniero responde las tres preguntas del caso. **¿Todos funcionan?** No: $\forall x\ funciona(x) = F$, porque falla con P3. **¿Alguno tiene virus?** Sí: $\exists x\ tieneVirus(x) = V$, con P5. **¿Cuáles necesitan mantenimiento?** El conjunto de verdad de $\neg funciona(x)$: $\lbrace P3, P5, P8\rbrace $. Y la regla «ningún pollo con virus está operativo» se cumple: P5 y P8, los dos con virus, no funcionan. Y P3, sin virus pero con falla, tiene a P7 de respaldo.

> **Conexión con computación — los cuantificadores en Python.** En un universo finito, $\forall$ es `all` y $\exists$ es `any`; el conjunto de verdad es una comprensión de conjuntos. El tablero, en código:
>
> ```python
> U = ["P1", "P2", "P3", "P4", "P5", "P6", "P7", "P8"]
> OPERATIVOS = {"P1", "P2", "P4", "P6", "P7"}
> CON_VIRUS = {"P5", "P8"}
>
> def funciona(x):
>     return x in OPERATIVOS
>
> def tiene_virus(x):
>     return x in CON_VIRUS
>
> def implica(a, b):
>     return (not a) or b                                    # a -> b es falso solo si a es V y b es F
>
> assert not all(funciona(x) for x in U)                         # para todo x, funciona(x): F
> assert any(tiene_virus(x) for x in U)                          # existe x, tieneVirus(x): V
> assert all(implica(tiene_virus(x), not funciona(x)) for x in U)  # forma E: V
> assert {x for x in U if not funciona(x)} == {"P3", "P5", "P8"}  # conjunto de verdad
>
> # la trampa del existencial con flecha: se agrega una camara al universo
> U2 = U + ["camara1"]
>
> def robot(x):
>     return x in U
>
> def vuela(x):
>     return False                                               # ningun pollo vuela
>
> assert any(implica(robot(x), vuela(x)) for x in U2)            # V por la camara
> assert not any(robot(x) and vuela(x) for x in U2)              # la forma I: F
> print("todo PASA")
> ```
>
> El último par es el Error común de la Parte VI en código: $\exists x\ (robot(x) \rightarrow vuela(x))$ resulta verdadera solo porque la cámara no es un pollo robot, aunque ningún pollo vuele.
{: .tip }

## Veredicto (parcial) — Lo que ya podemos y lo que aún no

El ingeniero resolvió su tablero. Pero al final del día se topó con una pregunta que, con las herramientas de **esta** lección, todavía no puede formalizar:

> «Existe un pollo, un tornillo y una batería tales que el tornillo y la batería pertenecen al mismo pollo, y los tres fallan a la vez.»

Una afirmación así relaciona **varios individuos a la vez**: lo que se dice del tornillo depende de cuál sea el pollo. Lo mismo pasa con «cada persona conoce a alguien», y con (c) y (d) del último ejemplo de la Parte VIII («cada dos personas tienen el mismo nombre», «alguien conoce a más de otras dos»). Para escribirlas hace falta la **cuantificación anidada**: un cuantificador dentro del alcance de otro, como en $\forall x\ \exists y\ (\dots)$.

Con lo visto llegamos hasta aquí, y no es poco: pasamos de no poder decir nada sobre `P3` a modelar poblaciones enteras, propiedades, relaciones y traducciones, incluso con **varios cuantificadores independientes** en una misma fórmula, como en el ejemplo de Homero o en el VI del zoológico, donde cada cuantificador abre y cierra su propio alcance. Lo que todavía no se puede hacer es **anidar**, y entender por qué $\forall x\ \exists y$ **no** significa lo mismo que $\exists y\ \forall x$.

**Hacia la 2.2.** La lección siguiente, [2.2 Sobre los cuantificadores]({{ '/lessons/mod2/clase7/' | relative_url }}), presenta el cuantificador de unicidad y formaliza el contraejemplo y el testigo; la [2.3 Cuantificadores anidados]({{ '/lessons/mod2/clase8/' | relative_url }}) aprende a anidar cuantificadores y por qué su **orden** cambia por completo el significado.

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Universo (dominio) | Antes de traducir: es la primera decisión | El conjunto de todos los objetos sobre los que se razona, como $\lbrace P1, \dots, P8\rbrace $ |
| Objeto (individuo) | Para hablar de un caso concreto | Un miembro del universo, como $P3$, $Optimus$ o $\pi$ |
| Constante | Para nombrar un objeto fijo | Siempre el mismo objeto del universo, como $homero$ o $P7$ |
| Variable | Para hablar de cualquier objeto | Sin valor fijo: $x$, $y$, $z$ |
| Predicado | Para decir una propiedad o una relación | Aplicado a objetos, produce V o F: $funciona(P3)$ es F; $respaldo(P7, P3)$ es V |
| Función (matemática) | Para obtener un objeto a partir de otro | Aplicada a objetos, produce **otro objeto**: $doble(x)$, $padreDe(x)$ |
| Función proposicional | Mientras queden variables libres | Aún **no** es proposición: $P(x) \land Q(x)$ |
| Variable libre y ligada | Para saber si una expresión ya es proposición | Ligada, si la alcanza un cuantificador; libre, si no. En $\forall x\ R(x, y)$, $x$ es ligada e $y$, libre |
| Conjunto de verdad | Para ver dónde se cumple un predicado | El subconjunto del dominio donde es verdadero: $\lbrace x \in D \mid autobot(x)\rbrace $ |
| Cuantificador universal | «Para todo $x$…» | $\forall x\ P(x)$ es V si todos cumplen; se refuta con un caso que falla |
| Cuantificador existencial | «Existe al menos un $x$…» | $\exists x\ P(x)$ es V si alguno cumple; se refuta revisando todos |

| Forma | Enunciado | Traducción |
|:---:|:---|:---:|
| **A** | Todo $S$ es $P$ | $\forall x\ (S(x) \rightarrow P(x))$ |
| **E** | Ningún $S$ es $P$ | $\forall x\ (S(x) \rightarrow \neg P(x))$ |
| **I** | Algún $S$ es $P$ | $\exists x\ (S(x) \land P(x))$ |
| **O** | Algún $S$ no es $P$ | $\exists x\ (S(x) \land \neg P(x))$ |

**Verificación de tipos:** los conectivos operan sobre proposiciones y producen una proposición; los predicados operan sobre objetos y producen una proposición; las funciones operan sobre objetos y producen un objeto. **Emparejamiento:** al traducir las formas A, E, I y O, $\forall$ va con $\rightarrow$ y $\exists$ con $\land$. **Negación:** $\neg\ \forall x\ P(x) \equiv \exists x\ \neg P(x)$ y $\neg\ \exists x\ P(x) \equiv \forall x\ \neg P(x)$. **Universo:** antes de traducir, ¿cuál es mi universo?

## Ejercicios propuestos

Van por Partes, dos por Parte (uno en la VII). P15 es el reto. La autoevaluación de esta lección está en [Autoevaluación 06 - 2.1 Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6_autoevaluacion/' | relative_url }}).

**Parte I — La lógica proposicional se queda corta**

**P1.** *(justificación)* El técnico afirma $p$: «Todos los sensores de la planta están calibrados». Con base únicamente en $p$, ¿se puede deducir en lógica proposicional que «el sensor S2 está calibrado»? ¿Por qué?

**P2.** *(modelado)* Separe el sujeto y el predicado de «El pollo P3 tiene la batería agotada» y escríbala con un predicado.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** No. En lógica proposicional $p$ es una caja cerrada y «el sensor S2 está calibrado» es otra letra; la teoría no sabe que S2 es uno de los sensores de los que habla $p$.

**P2.** Sujeto: «el pollo P3»; predicado: «tiene la batería agotada». Con $bateriaAgotada(x)$: $bateriaAgotada(P3)$.

</details>

**Parte II — Universo, objetos, constantes, variables y predicados**

**P3.** *(cálculo)* En $medico(ratchet, y)$, con el universo de los Transformers, clasifique $ratchet$ y $y$ como constante o variable, y diga la aridad de $medico$.

**P4.** *(cálculo)* Diga la aridad de: (a) $par(x)$; (b) $entre(x, y, z)$: «$x$ está entre $y$ y $z$»; (c) $hermano(x, y)$.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P3.** $ratchet$ es una constante (nombra a Ratchet); $y$ es una variable. $medico$ es binario: relaciona dos objetos.

**P4.** (a) Unitario. (b) Ternario. (c) Binario.

</details>

**Parte III — Conjunto de verdad y cuantificadores**

**P5.** *(cálculo)* Con el universo de los números enteros y $C(x)$: «$x^2 \le 4$», escriba por extensión el conjunto de verdad $\lbrace \ x \in \mathbb{Z} \mid C(x)\ \rbrace $.

**P6.** *(cálculo)* Con $U = \lbrace 1, 2, \dots, 10\rbrace $ y $primo(x)$, dé el conjunto de verdad de $primo(x)$ y el valor de $\forall x\ primo(x)$ y de $\exists x\ primo(x)$.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P5.** $\lbrace -2, -1, 0, 1, 2\rbrace $: los enteros cuyo cuadrado no pasa de 4; $(\pm 3)^2 = 9 > 4$ quedan fuera.

**P6.** $\lbrace 2, 3, 5, 7\rbrace $. $\forall x\ primo(x) = F$ (1 no es primo); $\exists x\ primo(x) = V$ (2 es primo).

</details>

**Parte IV — Función proposicional; variables libres y ligadas**

**P7.** *(cálculo)* Con $P(x)$: «$x$ es mayor que 5» sobre los enteros, clasifique como función proposicional o proposición (y en este caso, V o F): (a) $P(x)$; (b) $P(9)$; (c) $P(2)$; (d) $\exists x\ P(x)$.

**P8.** *(cálculo)* Con $R(x, y, z)$: «$x + y = z$» sobre los enteros, dé el valor de (a) $R(2, 3, 5)$ y (b) $R(4, 1, 6)$, y clasifique (c) $R(x, 2, z)$.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P7.** (a) Función proposicional ($x$ libre). (b) Proposición verdadera ($9 > 5$). (c) Proposición falsa ($2 \not> 5$). (d) Proposición verdadera (6 es mayor que 5).

**P8.** (a) Verdadera ($2 + 3 = 5$). (b) Falsa ($4 + 1 = 5 \neq 6$). (c) Función proposicional: le quedan dos variables libres, $x$ y $z$.

</details>

**Parte V — Expresiones compuestas y verificación de tipos**

**P9.** *(cálculo)* Con el tablero del Expediente Gallinero, evalúe $funciona(P3) \lor tieneVirus(P3)$ y $\neg funciona(P5) \land tieneVirus(P5)$.

**P10.** *(justificación)* Clasifique como conectivo, predicado o función, y diga qué produce: (a) $madreDe(x)$; (b) $mayorQue(x, y)$; (c) $\lor$.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P9.** $funciona(P3) \lor tieneVirus(P3)$ vale $F \lor F = F$. $\neg funciona(P5) \land tieneVirus(P5)$ vale $V \land V = V$.

**P10.** (a) Función: produce un objeto (una persona). (b) Predicado: produce una proposición una vez asignadas $x$ y $y$. (c) Conectivo: opera sobre proposiciones y produce una proposición.

</details>

**Parte VI — Traducción: seis pasos y formas A, E, I, O**

**Definiciones para las Partes VI a VIII.** Universo: el laboratorio de robótica, que incluye los ocho pollos robot ($P1, \dots, P8$) junto con otros dispositivos (cámaras, sensores fijos, estaciones de carga) que **no** son pollos robot. Predicados: $robot(x)$: «$x$ es un pollo robot», $funciona(x)$: «$x$ está operativo», $tieneVirus(x)$: «$x$ tiene el firmware infectado», $vuela(x)$: «$x$ puede volar». Aquí sí hace falta $robot(x)$: el universo es más amplio que en el Expediente.

**P11.** *(modelado)* Traduzca y diga la forma aristotélica: (a) «Todos los pollos robot pueden volar»; (b) «Algún pollo robot tiene el firmware infectado»; (c) «Ningún pollo robot infectado está operativo»; (d) «Algún pollo robot no está operativo».

**P12.** *(justificación)* Alguien tradujo «Algún pollo robot vuela» como $\exists x\ (robot(x) \rightarrow vuela(x))$. Explique por qué es incorrecta y escriba la correcta.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P11.** (a) $\forall x\ (robot(x) \rightarrow vuela(x))$, forma A. (b) $\exists x\ (robot(x) \land tieneVirus(x))$, forma I. (c) forma E,

$$
\begin{array}{l}
\forall x\ \bigl((robot(x) \land tieneVirus(x)) \\
\qquad \rightarrow \neg funciona(x)\bigr),
\end{array}
$$

con «pollo robot infectado» como sujeto. (d) $\exists x\ (robot(x) \land \neg funciona(x))$, forma O.

**P12.** Empareja $\exists$ con $\rightarrow$: la fórmula es verdadera en cuanto exista un solo objeto del universo que **no** sea pollo robot (una cámara: antecedente falso, implicación verdadera), sin que ningún pollo vuele. La correcta es la forma I: $\exists x\ (robot(x) \land vuela(x))$.

</details>

**Parte VII — El universo decide la forma**

**P13.** *(modelado)* Formalice «Todos los pollos robot funcionan» con el universo del Expediente (los ocho pollos) y con el universo de estos ejercicios (el laboratorio), y explique por qué las fórmulas son distintas.

<details markdown="1">
<summary>Solucionario de la Parte VII</summary>

**P13.** Con los ocho pollos: $\forall x\ funciona(x)$. Con el laboratorio: $\forall x\ (robot(x) \rightarrow funciona(x))$. En el primer universo, ser pollo robot ya lo da el universo y $robot(x)$ sobra; en el segundo hay cámaras y sensores, y hay que decirlo con el predicado y su $\rightarrow$.

</details>

**Parte VIII — Evaluar en un universo y negar**

**P14.** *(cálculo)* Escriba la negación de «Todos los pollos robot funcionan», $\neg\ \forall x\ (robot(x) \rightarrow funciona(x))$, déjela como un existencial sin $\neg$ delante del cuantificador y léala en español.

**P15.** *(justificación · reto)* Para «Todos hablan español», con $H(x)$: «$x$ habla español», dé un universo donde sea verdadera y otro donde sea falsa, de modo que el valor se pueda comprobar, y diga qué dato del segundo universo hace falso el «todos».

<details markdown="1">
<summary>Solucionario de la Parte VIII</summary>

**P14.** Por la ley, $\neg\ \forall x\ (robot(x) \rightarrow funciona(x))$ equivale a $\exists x\ \neg(robot(x) \rightarrow funciona(x))$, y esta a $\exists x\ (robot(x) \land \neg funciona(x))$, con la negación del condicional ([1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte VI): «existe al menos un pollo robot que no funciona». La negación de una forma A es una forma O.

**P15.** Verdadera con el universo de **las personas que hablan español** (el conjunto de verdad de $H$); falsa con el universo de **los habitantes de la Tierra**, donde hay quien no habla español. Lo hace falso un solo habitante que no hable español (por ejemplo, alguien que solo habla japonés): es un caso que falla. La misma fórmula, $\forall x\ H(x)$, cambia de valor según el universo.

</details>

**Anote su duda para la clase:** ¿en qué traducción le costó más decidir el universo, y cómo cambió la fórmula?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.4, «Predicates and Quantifiers»: predicados, cuantificadores, traducción y negación de cuantificadores.
- MIT OpenCourseWare. *6.042J Mathematics for Computer Science*: [ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/). En inglés. El libro del curso desarrolla las fórmulas con predicados y el orden de los cuantificadores.
- Stanford CS103, *Guide to Logic Translation* y *First-Order Translation Checklist*: [web.stanford.edu/class/archive/cs/cs103/cs103.1232](https://web.stanford.edu/class/archive/cs/cs103/cs103.1232/). En inglés. Una lista práctica para traducir a lógica de primer orden, incluido el emparejamiento cuantificador–conectivo.
- Pollen Robotics (parte de Hugging Face). *Microduck*: [github.com/pollen-robotics/microduck](https://github.com/pollen-robotics/microduck) y [pollen-robotics.com/microduck](https://pollen-robotics.com/microduck/). En inglés. Un pequeño robot bípedo con forma de pato, de código abierto (licencia Apache 2.0), citado en «De dónde viene la idea».
- Adult Swim. *Robot Chicken*, temporada 1, episodio 1, «Junk in the Trunk» (2005), sketch «Cut Down in His Optimus Prime»: [ver en YouTube](https://www.youtube.com/watch?v=j9kzZfb-UfI) (canal Adult Swim LA, con el título «Consulta Médica»). Humor para público adulto; citado en «De dónde viene la idea».
- Wikipedia. «Charles Proteus Steinmetz»: [en.wikipedia.org/wiki/Charles_Proteus_Steinmetz](https://en.wikipedia.org/wiki/Charles_Proteus_Steinmetz). En inglés. Ingeniero eléctrico y profesor de Union College; la fotografía de la Figura 10 es de una visita de 1921 a una estación de radio de Nueva Jersey, con Albert Einstein (los datos de la foto, en su pie).
- Wikipedia. «Albert Einstein»: [en.wikipedia.org/wiki/Albert_Einstein](https://en.wikipedia.org/wiki/Albert_Einstein). En inglés. Físico teórico nacido en Ulm (Imperio alemán) y profesor universitario (ETH de Zúrich, 1912).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
