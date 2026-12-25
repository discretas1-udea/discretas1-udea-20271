---
layout: default
title: 2.2 Sobre los cuantificadores
parent: Lógica Cuantificacional
nav_order: 2
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 2.2 Sobre los cuantificadores
{: .no_toc }
### Cuantificador de unicidad, dependencia del dominio, cuantificadores como conjunción y disyunción, la negación cuantificacional revisitada y la traducción fina
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional*

---

## Cerrando el caso anterior

La [2.1 Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }}) terminó con el tablero del gallinero resuelto y una frase que el ingeniero todavía no pudo formalizar:

> «Existe un pollo, un tornillo y una batería tales que el tornillo y la batería pertenecen al mismo pollo, y los tres fallan a la vez.»

Esa frase pide **anidar** cuantificadores, y ese vacío sigue abierto: es el tema de la [2.3 Cuantificadores anidados]({{ '/lessons/mod2/clase8/' | relative_url }}). Esta lección resuelve otras piezas que también faltaban: cómo decir que existe **exactamente un** objeto con cierta propiedad, y por qué el valor de verdad de una afirmación cuantificada puede cambiar por completo según el universo que se elija.

## El caso — 🐔 Uno y Solo Uno: una pregunta del jefe

El ingeniero recibe un correo de su jefe con una pregunta para el reporte semanal:

> *"¿Hay un pollo que actúe como 'líder de sincronización' de la bandada — uno y solo uno?"*

Es una pregunta que suena sencilla, pero *"uno y solo uno"* es más exigente que *"al menos uno"*: con lo visto en la 2.1 no basta con un $\exists$. Al final de la lección, en el Expediente Gallinero, el ingeniero le responde a su jefe con precisión matemática.

**La otra pregunta del jefe.** El jefe también preguntó, de pasada, si el gallinero tiene un técnico común para todos los pollos o si cada pollo tiene el suyo. Esa pregunta va a tener que esperar: para responderla con rigor hace falta combinar dos cuantificadores en una misma fórmula, uno dentro del alcance del otro, y eso es justo lo que la 2.1 dejó pendiente y esta lección todavía no cubre. Vuelve en el Veredicto.

---

## Antes de comenzar — lo que ya debería saber

Esta lección continúa directamente la anterior. Antes de seguir, repase:

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Universo y predicado | El conjunto de todos los objetos sobre los que se razona; una propiedad que se vuelve V o F al aplicarse a un objeto, como $funciona(x)$ | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte II |
| Cuantificadores | $\forall x\ P(x)$ es falso exactamente cuando hay al menos un elemento que no cumple $P$; $\exists x\ P(x)$ es falso exactamente cuando ninguno lo cumple | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte III |
| Formas A, E, I, O | Al traducir estas formas, $\forall$ va con $\rightarrow$ y $\exists$ va con $\land$ | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI |
| El universo decide la forma | Un universo amplio pide de vuelta el predicado que un universo restringido ya daba | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VII |
| Negación de cuantificadores | $\neg\ \forall x\ P(x) \equiv \exists x\ \neg P(x)$ y $\neg\ \exists x\ P(x) \equiv \forall x\ \neg P(x)$ | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VIII |
| De Morgan | $\neg(p \land q) \equiv \neg p \lor \neg q$ y $\neg(p \lor q) \equiv \neg p \land \neg q$ | [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II |
| Condicional como disyunción | $p \rightarrow q \equiv \neg p \lor q$ | [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte I |
| Negación del condicional | $\neg(p \rightarrow q) \equiv p \land \neg q$ | [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte VI |

**Al terminar esta lección, usted podrá:**

- **Determinar** si $\exists!\ x\ P(x)$ es verdadera en un dominio dado, comprobando por separado que alguno cumple $P$ y que no hay dos que la cumplan, y **escribir** su forma desarrollada con $\exists$, $\forall$ y la igualdad.
- **Decidir** el valor de verdad de una proposición cuantificada en dominios distintos, con un caso que la confirme o la refute o con un argumento general, y escribirla como conjunción o disyunción cuando el dominio es finito.
- **Negar** una afirmación cuantificada hasta que el $\neg$ quede pegado al predicado, y **justificar** la ley con la conjunción y la disyunción de un dominio finito.
- **Traducir** entre la frase y la fórmula con un dominio restringido o amplio, incluidas especificaciones y frases donde «algún» o «que sea» no dicen lo que parecen.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 16 minutos): el caso; en la Parte I, la definición, la tabla de las caritas y la fórmula; en la Parte II, la tabla de los dominios y la definición; en la Parte III, la definición y el ejemplo de Martin, Nelson y Bart; en la Parte IV, la derivación en un dominio finito y el Error común; en la Parte V, la Estrategia y el ejemplo de $x^2 \ge x$; en la Parte VI, los triángulos, perros y programas y el ejemplo de Java; en la Parte VII, los cachivaches y su Error común; la tabla del líder de sincronización, el Veredicto y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — El cuantificador de unicidad ( $\exists!$ )

*Lectura: unos 6 minutos.*

## I.1 Cuando «existe uno» no basta

El cuantificador existencial $\exists x\ P(x)$ solo garantiza que **hay al menos un** objeto que cumple $P$: podría haber uno, podría haber cien. Muchas veces se necesita algo más fuerte: decir que hay **uno y solo uno**.

> **Definición — cuantificador de unicidad.** El **cuantificador de unicidad**, $\exists!\ x\ P(x)$, afirma que **existe exactamente un** elemento del dominio que cumple $P(x)$. Se lee *"existe un único x tal que…"*, *"existe exactamente un x tal que…"* o *"hay uno y solo un x tal que…"*. Pide dos cosas: **existencia** (al menos un elemento cumple $P$) y **unicidad** (no hay dos elementos distintos que la cumplan).
{: .important }

Antes de formalizarlo, compare los tres cuantificadores sobre poblaciones de caritas con el predicado $smiling(x)$: *"x sonríe"*.

**$\exists$, al menos una.** Basta con que una sonría, sin importar cuántas más frunzan el ceño (Figura 1).

<img src="{{ '/assets/images/lessons/mod2/clase7/exists.png' | relative_url }}" alt="Grupo de caritas donde solo una sonríe y las demás no; alcanza con esa para que el existencial sea verdadero" width="340" style="display: block; margin: 0 auto;">

*Figura 1. Una población de caritas donde solo una sonríe: $\exists x\ smiling(x)$ es verdadera.*

**$\forall$, todas.** Se exige que todas sonrían: una sola que no sonría lo arruina (Figura 2).

<img src="{{ '/assets/images/lessons/mod2/clase7/for-all.png' | relative_url }}" alt="Grupo de caritas donde todas sonríen; se necesita esto para que el universal sea verdadero" width="340" style="display: block; margin: 0 auto;">

*Figura 2. Una población de caritas donde todas sonríen: $\forall x\ smiling(x)$ es verdadera.*

**$\exists!$, exactamente una.** Se exige que sonría una y ninguna más: ni cero, ni dos o más (Figura 3).

<img src="{{ '/assets/images/lessons/mod2/clase7/only-one.png' | relative_url }}" alt="Grupo de caritas donde exactamente una sonríe; el cuantificador de unicidad es verdadero" width="340" style="display: block; margin: 0 auto;">

*Figura 3. La misma población de la Figura 1, con una sola carita que sonríe: $\exists!\ x\ smiling(x)$ es verdadera.*

**Ejemplo resuelto (cálculo) — los tres cuantificadores en tres poblaciones.** ¿Qué valor tienen $\forall x\ smiling(x)$, $\exists x\ smiling(x)$ y $\exists!\ x\ smiling(x)$ cuando todas sonríen, cuando sonríe una sola y cuando no sonríe ninguna?

| Población | Por qué | $\forall$ · $\exists$ · $\exists!$ |
|:---|:---|:---:|
| Todas sonríen (Figura 2) | Todas cumplen; hay al menos una; pero hay más de una | V · V · F |
| Sonríe una sola (Figuras 1 y 3) | No todas cumplen; hay una; y es la única | F · V · V |
| No sonríe ninguna | Ninguna cumple | F · F · F |

Fíjese en dos cosas. Cuando sonríe una sola, $\exists$ y $\exists!$ son **ambas** verdaderas a la vez: no compiten, $\exists!$ simplemente exige más. Y cuando todas sonríen, $\exists!$ es **falsa** aunque $\forall$ sea verdadera: hay demasiadas.

## I.2 No es un cuantificador nuevo, es un atajo

$\exists!$ no agrega poder expresivo nuevo al lenguaje: es una abreviatura de algo que ya se puede escribir combinando $\exists$, $\forall$ y la igualdad. La idea tiene dos partes:

| Parte | Qué exige | En símbolos |
|:---|:---|:---|
| Existencia | Que haya al menos un objeto que cumpla $P$ | $\exists x\ P(x)$ |
| Unicidad | Que cualquier otro objeto que también cumpla $P$ sea, en realidad, ese mismo objeto | $\forall y\ \bigl(P(y) \rightarrow y = x\bigr)$ |

Uniendo ambas partes:

$$\exists!\ x\ P(x) \quad\equiv\quad \exists x\ \Bigl(P(x) \land \forall y\ \bigl(P(y) \rightarrow y = x\bigr)\Bigr)$$

que se lee *"existe un x que cumple P, y además cualquier y que también cumpla P es igual a ese mismo x"*.

**Qué conviene observar.** La fórmula tiene un $\forall y$ **dentro del alcance** de un $\exists x$: es un uso puntual de la anidación, solo para escribir la definición de unicidad. La anidación en general es el tema de la [2.3]({{ '/lessons/mod2/clase8/' | relative_url }}), Parte II.

**Ejemplo resuelto (justificación) — par y primo.** Sea el dominio $\mathbb{Z}^+$ (enteros positivos) y el predicado $P(x)$: *"x es par y primo"*. ¿Es verdadera $\exists!\ x\ P(x)$?

$$\underbrace{2}_{\text{par y primo}},\quad \underbrace{4, 6, 8, \dots}_{\text{pares, pero no primos}},\quad \underbrace{3, 5, 7, \dots}_{\text{primos, pero no pares}}$$

El número $2$ cumple $P$: es par y primo. Y es el **único**: si $n>2$ es par, entonces $n=2k$ con $k>1$; por lo tanto $2$ es un divisor de $n$ distinto de $1$ y de $n$ mismo, así que $n$ no es primo. Por lo tanto $\exists!\ x\ P(x)$ es **verdadera**, con testigo $x=2$. Un **testigo** es el objeto concreto que se exhibe para probar una afirmación existencial.

> **Error común — un testigo no basta para $\exists!$.** Declarar $\exists!\ x\ P(x)$ verdadera apenas se encuentra **un** testigo, sin comprobar que sea el único. Encontrar un testigo solo resuelve la existencia; falta mostrar que ningún otro elemento cumple $P$: caso por caso si el dominio es finito, o con un argumento general, como en el ejemplo de par y primo. Basta con que aparezca uno más para que $\exists!$ se vuelva falsa, aunque $\exists$ siga siendo verdadera.
{: .warning }

**Su turno.** *Compruebe su comprensión.* Sea el dominio $\lbrace 1,2,3,4,5\rbrace $ y $Q(x)$: *"x es múltiplo de 3"*. ¿Es verdadera $\exists!\ x\ Q(x)$?

<details markdown="1">
<summary>Ver la respuesta</summary>

Sí. El único múltiplo de $3$ en $\lbrace 1,2,3,4,5\rbrace $ es $3$ mismo ($1, 2, 4, 5$ no lo son). Existencia: $Q(3)$ es verdadero. Unicidad: ningún otro elemento del dominio cumple $Q$. Por lo tanto $\exists!\ x\ Q(x)$ es verdadera.

</details>

**Para fijar:** $\exists!$ pide existencia y unicidad; un testigo resuelve la primera, y la segunda pide descartar a todos los demás.

---

# Parte II — El valor de verdad depende del dominio

*Lectura: unos 5 minutos.*

## II.1 La misma fórmula, universos distintos

En la 2.1 ya apareció (Ejercicio propuesto P15 de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VIII) que una misma afirmación cuantificada puede ser verdadera en un universo y falsa en otro. Aquí se formaliza con casos que muestran las combinaciones posibles.

**Ejemplo resuelto (cálculo) — un predicado, tres dominios.** Sea $P(x)$: *"x < 2"* y, para el último dominio, también $Q(x)$: *"x > 2"*.

| Dominio y predicado | Por qué | $\forall$ · $\exists$ |
|:---|:---|:---:|
| Enteros positivos, $\lbrace 1, 2, 3, \dots\rbrace $, con $P$ | $2<2$ es falso (no todos), pero $1<2$ es verdadero (existe al menos uno) | F · V |
| Enteros negativos, $\lbrace \dots, -3, -2, -1\rbrace $, con $P$ | Todo entero negativo es menor que $2$ | V · V |
| $\lbrace 3, 4, 5\rbrace $ con $P$ | Ningún elemento es menor que $2$ | F · F |
| $\lbrace 3, 4, 5\rbrace $ con $Q$ | Los tres son mayores que $2$ | V · V |

Fíjese en que **ni el predicado ni la fórmula cambiaron** en las tres primeras filas: lo único que cambió fue el universo, y eso bastó para mover el valor de verdad de los dos cuantificadores. Por eso una traducción declara siempre su dominio: si el ejercicio no lo da, usted lo elige, con contexto y coherencia, y lo escribe.

> **Duda frecuente — ¿y si el ejercicio no da el dominio?** Usted lo define, con contexto y coherencia, y lo escribe al lado de la fórmula. «Todos aprobaron» puede referirse a los estudiantes de un grupo o a los de toda la universidad; las dos elecciones son válidas, pero cambian lo que afirma la frase y, a veces, su valor de verdad.
{: .note }

> **Duda frecuente — ¿pueden ser $\forall$ verdadera y $\exists$ falsa a la vez?** No, en un dominio que tenga al menos un elemento: si la propiedad se cumple para todos, en particular se cumple para al menos uno. Por eso, de las cuatro combinaciones posibles, una nunca ocurre:
>
> | $\forall x\ P(x)$ | $\exists x\ P(x)$ | ¿Posible? |
> |:---:|:---:|:---|
> | V | V | Sí, como con los enteros negativos |
> | F | V | Sí, como con los enteros positivos |
> | F | F | Sí, como $P$ en $\lbrace 3,4,5\rbrace $ |
> | V | F | **Nunca**, en un dominio no vacío |
>
> Toda la teoría de esta lección asume que el dominio nunca es vacío: es la convención estándar en lógica de primer orden y la que se usa en todo el curso. Un **dominio vacío** es uno sin ningún elemento; en él, $\forall x\ P(x)$ sería verdadera por vacuidad (no hay ningún elemento que la contradiga) y $\exists x\ P(x)$ sería falsa (no hay ningún testigo).
{: .note }

## II.2 El método del contraejemplo

Para refutar una afirmación existencial ($\exists x\ P(x)$ es falsa) hay que mostrar que ningún elemento cumple $P$: caso por caso si el dominio es finito, o con un argumento general si no lo es (los dos caminos aparecen en las Partes III y V). Para refutar una afirmación **universal** basta con mucho menos trabajo.

> **Definición — método del contraejemplo.** El **método del contraejemplo** es la técnica de refutación que consiste en encontrar **un solo caso** donde una proposición universal ($\forall x\ P(x)$) no se cumple: un elemento $x_0$ del dominio tal que $P(x_0)$ sea falso. Un único contraejemplo basta para declarar falsa toda la afirmación, sin importar cuántos elementos sí la cumplan. Su espejo para el existencial es el testigo de la Parte I: un solo caso que cumple basta para confirmar $\exists x\ P(x)$.
{: .important }

**Ejemplo resuelto (cálculo) — $x^2 \ge x$ en los reales.** Considere $\forall x\in\mathbb{R},\ x^2\geq x$. Encuentre un contraejemplo que demuestre que es falso.

**Paso 1 — Aplicar el método del contraejemplo.** Basta con un solo real que rompa la desigualdad. Los números entre $0$ y $1$ son buenos candidatos, porque al elevarlos al cuadrado se hacen *más pequeños*, no más grandes.

**Paso 2 — Probar $x_0=\tfrac12$.**

$$x_0^2 = \left(\frac12\right)^2 = \frac14 \qquad\text{y}\qquad \frac14 < \frac12$$

Como $x_0^2 < x_0$, la desigualdad falla en $x_0=\tfrac12\in\mathbb{R}$. Por lo tanto $\forall x\in\mathbb{R},\ x^2\geq x$ es **falso**: un solo contraejemplo basta. La Parte V vuelve a este predicado con los enteros.

**Su turno.** Sea $Q(x)$: $x<2$, con dominio $\mathbb{R}$. ¿Cuál es el valor de verdad de $\forall x\ Q(x)$? Justifique con el método del contraejemplo.

<details markdown="1">
<summary>Ver la respuesta</summary>

Falso. Basta un real que no sea menor que $2$: con $x_0=2$, $2<2$ es falso. Por lo tanto $\forall x\in\mathbb{R},\ Q(x)$ es **falso**.

</details>

**Para fijar:** el mismo predicado cambia de valor con el universo; un universal se refuta con un contraejemplo, y un existencial se confirma con un testigo.

---

# Parte III — Cuantificadores como conjunción y disyunción

*Lectura: unos 4 minutos.*

## III.1 En un dominio finito, un cuantificador es una conjunción o una disyunción disfrazada

Ya se sabe que $\forall x\ P(x)$ exige que $P$ se cumpla para todos, y $\exists x\ P(x)$, que se cumpla para al menos uno. Cuando el dominio es **finito**, esta idea se puede escribir sin ningún cuantificador, reemplazándolo por una larga conjunción o disyunción.

> **Definición — cuantificadores en un dominio finito.** Si el dominio finito es $U=\lbrace x_1, x_2, \dots, x_n\rbrace $, entonces:
>
> $$\forall x\ P(x) \;\equiv\; P(x_1) \land P(x_2) \land \cdots \land P(x_n)$$
>
> $$\exists x\ P(x) \;\equiv\; P(x_1) \lor P(x_2) \lor \cdots \lor P(x_n)$$
>
> Esta equivalencia **no** se puede aplicar en dominios infinitos dentro de la lógica de primer orden clásica que se estudia aquí: ahí no existe una fórmula finita que tenga un término por cada elemento del dominio.
{: .important }

**Ejemplo resuelto (modelado) — Martin, Nelson y Bart.** Sea el dominio $U=\lbrace Martin, Nelson, Bart\rbrace $ (Figura 4) y el predicado $aprobo(x)$: *"x aprobó"*.

<img src="{{ '/assets/images/lessons/mod2/clase7/martin-nelson-bart.png' | relative_url }}" alt="Martin, Nelson y Bart, los tres estudiantes que forman el dominio U del ejemplo" width="320" style="display: block; margin: 0 auto;">

*Figura 4. Martin, Nelson y Bart (Los Simpson), los tres elementos del dominio.*

Enunciado *"Todos los estudiantes aprobaron"*:

$$\begin{aligned}
\forall x\ aprobo(x) &\equiv aprobo(Martin) \\
&\land aprobo(Nelson) \\
&\land aprobo(Bart)
\end{aligned}$$

Enunciado *"Algunos estudiantes aprobaron"*:

$$\begin{aligned}
\exists x\ aprobo(x) &\equiv aprobo(Martin) \\
&\lor aprobo(Nelson) \\
&\lor aprobo(Bart)
\end{aligned}$$

La primera dice que los tres aprobaron, todos a la vez: basta con que uno repruebe para que toda la conjunción sea falsa. La segunda dice que al menos uno aprobó: basta con que uno apruebe para que toda la disyunción sea verdadera. Es el mismo patrón de las tablas de verdad: $\forall$ se comporta como un $\land$ gigante, y $\exists$ como un $\lor$ gigante.

**Ejemplo resuelto (cálculo) — un universal y un existencial, caso por caso.** (a) Sea $D=\lbrace 1,2,3,4,5\rbrace $. Demuestre que $\forall x\in D,\ x^2\geq x$ es verdadero. (b) Sea $E=\lbrace 5,6,7,8\rbrace $. Demuestre que $\exists m\in E,\ m^2=m$ es falso.

**(a) Paso 1 — Escribir el universal como conjunción.** Como $D$ tiene solo cinco elementos, $\forall x\in D,\ x^2\geq x$ es la conjunción de cinco desigualdades, y basta revisar cada una:

| $x$ | $x^2$ | ¿$x^2 \ge x$? |
|:---:|:---:|:---:|
| 1 | 1 | Sí |
| 2 | 4 | Sí |
| 3 | 9 | Sí |
| 4 | 16 | Sí |
| 5 | 25 | Sí |

**(a) Paso 2 — Concluir.** Los cinco términos de la conjunción son verdaderos ($V \land V \land V \land V \land V = V$), así que $\forall x\in D,\ x^2\geq x$ es **verdadero**.

**(b) Paso 1 — Escribir el existencial como disyunción.** Hay que revisar los cuatro elementos de $E$, porque una disyunción solo es falsa si **todos** sus términos lo son:

$$\begin{aligned}
5^2=25\neq 5 \qquad 6^2=36\neq 6 \\
7^2=49\neq 7 \qquad 8^2=64\neq 8
\end{aligned}$$

**(b) Paso 2 — Concluir.** Los cuatro términos son falsos ($F \lor F \lor F \lor F = F$). Por lo tanto $\exists m\in E,\ m^2=m$ es **falso**.

**Su turno.** Con el dominio $U=\lbrace Martin, Nelson, Bart\rbrace $ del ejemplo, escriba *"Ningún estudiante aprobó"* sin cuantificadores.

<details markdown="1">
<summary>Ver la respuesta</summary>

*"Ningún estudiante aprobó"* dice que los tres reprobaron:

$$\begin{array}{l}
\neg aprobo(Martin) \land \neg aprobo(Nelson) \\
\quad\land \neg aprobo(Bart)
\end{array}$$

Es $\forall x\ \neg aprobo(x)$ escrito como conjunción; la Parte IV muestra por qué es lo mismo que $\neg\ \exists x\ aprobo(x)$.

</details>

**Para fijar:** en un dominio finito, $\forall$ es una conjunción con un término por elemento y $\exists$ es una disyunción; se confirman o se refutan revisando los términos.

---

# Parte IV — La negación de cuantificadores, revisitada

*Lectura: unos 6 minutos.*

## IV.1 La regla ya la sabemos: ahora vemos de dónde sale

En la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VIII, la regla de negación de cuantificadores quedó como definición, con la idea de la conjunción larga; aquí se deriva paso a paso:

$$\begin{aligned}
\neg\ \forall x\ P(x) &\equiv \exists x\ \neg P(x) \\
\neg\ \exists x\ P(x) &\equiv \forall x\ \neg P(x)
\end{aligned}$$

Estas dos equivalencias se conocen como las **leyes de De Morgan para cuantificadores**, por su parecido con las leyes de De Morgan de la lógica proposicional ($\neg(p\land q)\equiv\neg p\lor\neg q$). No hace falta memorizarlas sueltas: se pueden **justificar** con herramientas que ya se tienen.

**Justificación en un dominio finito.** Retome la Parte III: en un dominio finito $U=\lbrace x_1,\dots,x_n\rbrace $, $\forall x\ P(x) \equiv P(x_1)\land\cdots\land P(x_n)$. Se niegan ambos lados y se aplica De Morgan proposicional ([1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II), de dos términos a la vez tantas veces como haga falta:

$$\begin{aligned}
\neg\bigl(\forall x\ P(x)\bigr) &\equiv \neg\bigl(P(x_1)\land P(x_2)\land\cdots\land P(x_n)\bigr) \\
&\equiv \neg P(x_1)\lor\neg P(x_2)\lor\cdots\lor\neg P(x_n)
\end{aligned}$$

Y esa disyunción es, otra vez por la Parte III (aplicada ahora al predicado $\neg P$), exactamente $\exists x\ \neg P(x)$:

$$\neg\bigl(\forall x\ P(x)\bigr) \;\equiv\; \exists x\ \neg P(x)$$

Es una derivación genuina: parte de la equivalencia entre $\forall$ y una conjunción (establecida en la Parte III) y de De Morgan proposicional; en ningún momento se usó la propia regla que se quería obtener.

**¿Y en un dominio infinito?** Ahí no hay una conjunción finita que expandir, así que el argumento anterior no aplica directamente. Pero la equivalencia sigue siendo válida por una razón semántica, directamente desde el significado de los cuantificadores: $\neg\bigl(\forall x\ P(x)\bigr)$ es verdadera exactamente cuando $\forall x\ P(x)$ es falsa, es decir, cuando **no** es cierto que *todo* elemento cumpla $P$, lo cual, por la propia definición de «para todo», significa que hay al menos un elemento que no lo cumple. Eso es, precisamente, $\exists x\ \neg P(x)$.

El resultado dice algo revelador: *"todos los computadores funcionan"* es exactamente lo mismo que *"no existe ninguno que no funcione"*: la misma idea, expresada con el cuantificador contrario.

> **Error común — negar solo el cuantificador.** Cambiar el cuantificador y olvidar negar el predicado interno. $\neg\bigl(\forall x\ funciona(x)\bigr)$ **no** es $\exists x\ funciona(x)$: eso diría que sigue habiendo un computador que funciona, lo cual no niega nada. La negación correcta es $\exists x\ \neg funciona(x)$: tiene que haber uno que **no** funcione. Revise siempre que el $\neg$ haya quedado pegado al predicado, no perdido en el camino.
{: .warning }

**Antes de continuar, pregúntese.** ¿Cuáles son los dos pasos mecánicos para negar una afirmación cuantificada, sin importar qué tan complicado sea el predicado interno?

<details markdown="1">
<summary>Ver la respuesta</summary>

1. **Cambiar el cuantificador** ($\forall\to\exists$ o $\exists\to\forall$).
2. **Negar la proposición interna** ($P\to\neg P$), simplificando dobles negaciones si aparecen ($\neg\neg P\equiv P$).

</details>

**Ejemplo resuelto (cálculo) — negar desigualdades.** Con dominio $\mathbb{R}$, ¿cuáles son las negaciones de $\forall x\ (x^2>x)$ y $\exists x\ (x^2=2)$?

**Paso 1 — Negar la primera.** Se cambia el cuantificador y se niega el interior. $\neg\bigl(x^2>x\bigr)$ es $x^2\leq x$ (la negación de «mayor que» es «menor o igual que»):

$$\neg\ \forall x\ (x^2>x) \;\equiv\; \exists x\ \neg(x^2>x) \;\equiv\; \exists x\ (x^2\leq x)$$

**Paso 2 — Negar la segunda.** $\neg(x^2=2)$ es $x^2\neq 2$:

$$\neg\ \exists x\ (x^2=2) \;\equiv\; \forall x\ \neg(x^2=2) \;\equiv\; \forall x\ (x^2\neq 2)$$

> **Duda frecuente — al negar «mayor que», ¿se niega también la variable?** No. Se cambia solo el operador de relación, como con las desigualdades en la recta numérica: la negación de $>$ es $\le$, la de $\ge$ es $<$ y la de $=$ es $\neq$. La variable $x$ y el cuadrado quedan igual.
{: .note }

**Ejemplo resuelto (modelado) — el político y los frijoles con mazamorra.** ¿Cuáles son las negaciones de *"Hay un político honesto"* y *"Todos los colombianos comen frijoles con mazamorra"*?

**Paso 1 — Formalizar la primera.** Dominio: las personas. Predicados: $P(x)$: *"x es político"*, $H(x)$: *"x es honesto"*. Es una forma I: $\exists x\ (P(x)\land H(x))$.

**Paso 2 — Negar con las leyes de De Morgan cuantificacionales:**

$$\begin{aligned}
\neg\ \exists x\ \bigl(P(x)\land H(x)\bigr) &\equiv \forall x\ \neg\bigl(P(x)\land H(x)\bigr) \\
&\equiv \forall x\ \bigl(\neg P(x) \lor \neg H(x)\bigr)
\end{aligned}$$

**Paso 3 — Reconocer la disyunción como un condicional.** $\neg P(x)\lor\neg H(x)$ tiene la forma $\neg p\lor q \equiv p\rightarrow q$, con $q=\neg H(x)$:

$$\forall x\ \bigl(\neg P(x) \lor \neg H(x)\bigr) \;\equiv\; \forall x\ \bigl(P(x) \rightarrow \neg H(x)\bigr)$$

En lenguaje natural: **"ningún político es honesto"**, una forma E.

**Paso 4 — Formalizar la segunda.** Dominio: los colombianos. Predicados: $F(x)$: *"x come frijoles"* y $M(x)$: *"x come mazamorra"*. El «con» se modela como «y»: $\forall x\ (F(x)\land M(x))$.

**Paso 5 — Negar:**

$$\begin{aligned}
\neg\ \forall x\ \bigl(F(x)\land M(x)\bigr) &\equiv \exists x\ \neg\bigl(F(x)\land M(x)\bigr) \\
&\equiv \exists x\ \bigl(\neg F(x)\lor\neg M(x)\bigr)
\end{aligned}$$

**"Existe al menos un colombiano que no come frijoles o no come mazamorra."** Fíjese en el $\lor$: De Morgan cambia la conjunción en disyunción. Escribir $\exists x\ (\neg F(x)\land\neg M(x))$ («alguno no come ninguno de los dos») diría más de lo que dice la negación.

**Su turno.** *Problema guiado.* Niegue cada una de las siguientes expresiones, simplificando hasta que el símbolo $\neg$ quede pegado directamente al predicado (nunca delante de un cuantificador). El primer caso ya está resuelto como modelo; siga usted con los otros tres.

- **(a)** $\forall x\ \neg P(x)$. **Resuelto:** $\neg\bigl(\forall x\ \neg P(x)\bigr) \equiv \exists x\ \neg\neg P(x) \equiv \exists x\ P(x)$. Se cambió $\forall\to\exists$, se negó el interior, y $\neg\neg P(x)$ se simplificó a $P(x)$.
- **(b)** $\exists x\ Q(x)$.
- **(c)** $\forall x\ \bigl(P(x)\rightarrow Q(x)\bigr)$, una forma A. Recuerde de la [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte VI, que $\neg(p\rightarrow q)\equiv p\land\neg q$.
- **(d)** $\exists x\ \bigl(P(x)\land\neg Q(x)\bigr)$, una forma O.

<details markdown="1">
<summary>Ver la solución de (b), (c) y (d)</summary>

**(b)** $\neg\bigl(\exists x\ Q(x)\bigr) \equiv \forall x\ \neg Q(x)$.

**(c)** Primero se cambia el cuantificador y se niega el interior; luego se niega el condicional con $\neg(p\rightarrow q)\equiv p\land\neg q$:

$$\begin{aligned}
\neg\Bigl(\forall x\ \bigl(P(x)\rightarrow Q(x)\bigr)\Bigr) &\equiv \exists x\ \neg\bigl(P(x)\rightarrow Q(x)\bigr) \\
&\equiv \exists x\ \bigl(P(x)\land\neg Q(x)\bigr)
\end{aligned}$$

**(d)** El mismo procedimiento, en sentido contrario ($\neg p\lor q\equiv p\rightarrow q$):

$$\begin{aligned}
\neg\Bigl(\exists x\ \bigl(P(x)\land\neg Q(x)\bigr)\Bigr) &\equiv \forall x\ \neg\bigl(P(x)\land\neg Q(x)\bigr) \\
&\equiv \forall x\ \bigl(\neg P(x)\lor Q(x)\bigr) \\
&\equiv \forall x\ \bigl(P(x)\rightarrow Q(x)\bigr)
\end{aligned}$$

Fíjese en algo bonito: **(c) y (d) resultaron ser la negación exacta una de la otra**. La negación de una forma A es siempre una forma O, y viceversa; así funcionan las cuatro formas aristotélicas en pares: A con O, y E con I.

</details>

**Para fijar:** negar es cambiar el cuantificador y negar lo de adentro; en un dominio finito, es De Morgan proposicional aplicado a la conjunción o a la disyunción larga.

---

# Parte V — Decidir el valor de verdad

*Lectura: unos 5 minutos.*

Con un testigo, un contraejemplo o un argumento general ya se puede decidir el valor de casi cualquier proposición cuantificada sencilla. La pregunta es cuál de los cuatro caminos toca.

> **Estrategia — decidir el valor de una proposición cuantificada.** Antes de calcular, identifique qué quiere mostrar:
>
> | Quiere… | Basta con… | Ejemplo de esta Parte |
> |:---|:---|:---|
> | Confirmar un universal | Un argumento general que valga para cualquier elemento (o revisar uno por uno, si el dominio es finito) | $x+1>x$ en $\mathbb{R}$ |
> | Refutar un universal | Un contraejemplo: un solo elemento que no cumpla | $x^2>0$ en $\mathbb{R}$, con $x_0=0$ |
> | Confirmar un existencial | Un testigo: un solo elemento que cumpla | $m^2=m$ en $\mathbb{Z}^+$, con $m=1$ |
> | Refutar un existencial | Mostrar que ninguno cumple: caso por caso o con un argumento general | $x=x+1$ en $\mathbb{R}$ (plegado al final de la Parte) |
{: .tip }

**Ejemplo resuelto (cálculo) — un testigo basta.** Demuestre que $\exists m\in\mathbb{Z}^+$ tal que $m^2=m$ es verdadero.

**Paso 1 — Para un existencial, basta con un testigo.** No hace falta revisar todo $\mathbb{Z}^+$: alcanza con un solo entero positivo que cumpla la igualdad.

**Paso 2 — Probar $m=1$.** $1^2 = 1 = m$. Se cumple. Por lo tanto $\exists m\in\mathbb{Z}^+,\ m^2=m$ es **verdadero**, con testigo $m=1$.

**Ejemplo resuelto (justificación) — un universal verdadero sobre los reales.** Sea $P(x)$ la afirmación $x+1>x$. ¿Cuál es el valor de verdad de $\forall x\ P(x)$, con dominio $\mathbb{R}$?

**Paso 1 — Reescribir la desigualdad de forma más simple.** $x+1>x$ es equivalente a $1>0$ (restando $x$ a ambos lados), una afirmación que no depende en absoluto de $x$.

**Paso 2 — Concluir.** Como $1>0$ es verdadera siempre, sin importar qué real se sustituya por $x$, $\forall x\in\mathbb{R},\ P(x)$ es **verdadero**: no existe ningún real que pueda romperla.

> **Duda frecuente — si $P(2)$ es verdadera, ¿ya quedó demostrado el $\forall$?** No. $P(2)$ ($3>2$) solo muestra que **un** real cumple la desigualdad: eso confirmaría un $\exists$, no un $\forall$. Para el universal hace falta un argumento que valga para **cualquier** $x$, como la reducción a $1>0$ del Paso 1, o mostrar que no hay contraejemplo posible.
{: .note }

**Ejemplo resuelto (cálculo) — un contraejemplo menos obvio.** Sea $P(x)$ la afirmación $x^2>0$. ¿Cuál es el valor de verdad de $\forall x\ P(x)$, con dominio $\mathbb{R}$?

**Paso 1 — Recordar que el cuadrado de un real nunca es negativo, pero sí puede ser cero.** El caso frontera que hay que probar es $x=0$.

**Paso 2 — Probar $x_0=0$.** $0^2=0$, y $0>0$ es falso. Por lo tanto $\forall x\in\mathbb{R},\ P(x)$ es **falso**: el contraejemplo es precisamente el elemento neutro de la suma.

**Ejemplo resuelto (justificación) — el mismo predicado, dos dominios.** ¿Cuál es el valor de verdad de $\forall x\ (x^2\geq x)$ si el dominio son los números reales? ¿Y si son los números enteros?

**Paso 1 — Caso $\mathbb{R}$.** Ya se resolvió en la Parte II: con el contraejemplo $x_0=\tfrac12$, $\bigl(\tfrac12\bigr)^2=\tfrac14<\tfrac12$, así que es **falso**.

**Paso 2 — Caso $\mathbb{Z}$.** Ahora no hay fracciones disponibles como contraejemplo, y se razona por casos:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | Si $x\leq 0$, entonces $x^2\geq 0\geq x$ | El cuadrado nunca es negativo, y $x$ es negativo o cero |
| 2 | Si $x\geq 1$, entonces $x^2 = x\cdot x \geq x\cdot 1 = x$ | Se multiplica $x\geq 1$ por $x$, que es positivo |
| 3 | Todo entero cumple $x\leq 0$ o $x\geq 1$ | Entre $0$ y $1$ no hay enteros |
| 4 | $\forall x\in\mathbb{Z}\ (x^2\geq x)$ es verdadero | Los casos 1 y 2 cubren todo $\mathbb{Z}$ |
{: .tabla-razon }

**Paso 3 — Concluir.** Sobre $\mathbb{Z}$, $\forall x\ (x^2\geq x)$ es **verdadero**: el mismo predicado que era falso sobre $\mathbb{R}$ cambia de valor al restringir el dominio a los enteros, porque el contraejemplo $\tfrac12$ ya no está disponible.

<details markdown="1">
<summary>Más ejemplos resueltos: interpretar un universal, un existencial verdadero y uno falso</summary>

**Interpretar, sin evaluar.** ¿Qué significa $\forall x\ N(x)$ si $N(x)$ es *"la computadora x está conectada a la red"* y el dominio consta de todas las computadoras del campus? $\forall x$ exige la propiedad para *cada* elemento del dominio, y aquí el dominio son *todas las computadoras del campus* (no solo las de un laboratorio). La afirmación significa: **"todas las computadoras del campus están conectadas a la red"**. Bastaría una sola computadora desconectada para hacerla falsa.

**Un existencial verdadero.** Sea $P(x)$: $x>3$, con dominio $\mathbb{R}$. Un testigo basta: $x=4$ cumple $4>3$. Por lo tanto $\exists x\in\mathbb{R},\ P(x)$ es **verdadero**.

**Un existencial falso.** Sea $Q(x)$: $x=x+1$, con dominio $\mathbb{R}$. Restando $x$ a ambos lados, $x=x+1$ es equivalente a $0=1$, una contradicción que no depende de $x$. Como ningún real puede satisfacer $0=1$, no hay ningún testigo posible: $\exists x\in\mathbb{R},\ Q(x)$ es **falso**. Aquí el existencial se refutó con un argumento general, sin revisar uno por uno.

</details>

**Su turno.** ¿Cuál es el valor de verdad de $\exists x\ (2x=1)$ con dominio $\mathbb{Z}$? ¿Y con dominio $\mathbb{R}$? Diga qué camino de la Estrategia usó en cada caso.

<details markdown="1">
<summary>Ver la respuesta</summary>

Con $\mathbb{Z}$: **falso**. Refutar un existencial pide un argumento general: $2x$ es par para todo entero $x$, y $1$ es impar, así que ningún entero cumple $2x=1$. Con $\mathbb{R}$: **verdadero**, con testigo $x=\tfrac12$, pues $2\cdot\tfrac12=1$. Es el espejo del ejemplo de $x^2 \ge x$: allí la fracción $\tfrac12$ refutaba el universal en $\mathbb{R}$; aquí confirma el existencial.

</details>

**Para fijar:** primero se decide qué se quiere mostrar; un caso basta para confirmar un $\exists$ o refutar un $\forall$, y lo otro pide un argumento general o revisar todo el dominio finito.

---

# Parte VI — De la fórmula a la frase y de vuelta

*Lectura: unos 6 minutos.*

La 2.1 dejó el proceso de seis pasos y las formas A, E, I, O ([2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI) y la regla de que el universo decide la forma (Parte VII). Esta Parte los usa en los dos sentidos: de la frase a la fórmula y de la fórmula a la frase.

**Ejemplo resuelto (modelado) — «Todo estudiante de lógica es curioso».** Traduzca el enunciado a lógica de primer orden.

| Elemento | En este enunciado |
|:---|:---|
| Dominio | Las personas |
| Variable | $x$, una persona cualquiera |
| Constantes | Ninguna |
| Predicados | $L(x)$: «$x$ es estudiante de lógica»; $C(x)$: «$x$ es curioso» |
| Cuantificador | $\forall$, porque la frase habla de «todo» estudiante |

Con esa tabla, la frase es una forma A: $\forall x\ \bigl(L(x)\rightarrow C(x)\bigr)$.

**Ejemplo resuelto (cálculo) — de la fórmula a la frase.** Reescriba sin $\forall$ ni $\exists$, en español: (a) $\forall x\in\mathbb{R},\ x^2\geq 0$; (b) $\forall x\in\mathbb{R},\ x^2\neq 1$; (c) $\exists m\in\mathbb{Z}^+$ tal que $m^2=m$.

- **(a)** «Todo número real tiene un cuadrado no negativo», o «El cuadrado de cualquier número real es no negativo».
- **(b)** «Ningún número real tiene un cuadrado igual a $1$», o «No hay números reales cuyo cuadrado sea $1$». Evite «todos los reales no tienen cuadrado igual a $1$»: en español también se lee como «no todos», que es otra afirmación. Y fíjese en que traducir no es decidir: la frase es **falsa**, porque $x=1$ y $x=-1$ tienen cuadrado $1$.
- **(c)** «Hay un entero positivo igual a su propio cuadrado», o «Algún entero positivo es igual a su cuadrado». Es verdadera, con testigo $m=1$, y además es el único.

<details markdown="1">
<summary>Otro ejemplo resuelto: de la frase a la fórmula con el dominio escrito</summary>

Reescriba con lenguaje formal: (a) «Para cualquier entero $n$, $2n$ es par»; (b) «Existe al menos un número real $x$ tal que $x^2\leq 0$».

**(a)** Dominio: los enteros. Predicado: $P(n)$: «$2n$ es par». Fórmula: $\forall n\in\mathbb{Z},\ P(n)$. Es verdadera: $2n$ es el doble de un entero.

**(b)** Dominio: los reales. Predicado: $Q(x)$: «$x^2\leq 0$». Fórmula: $\exists x\in\mathbb{R},\ Q(x)$. Es verdadera, y su único testigo es $x=0$.

</details>

**Ejemplo resuelto (modelado) — triángulos, perros y programas, con dos universos.** Escriba con cuantificadores: «Todos los triángulos tienen tres lados», «Ningún perro tiene alas» y «Algunos programas están estructurados». Predicados: $T(x)$: «$x$ es un triángulo», $L(x)$: «$x$ tiene tres lados», $P(x)$: «$x$ es un perro», $A(x)$: «$x$ tiene alas», $G(x)$: «$x$ es un programa», $E(x)$: «$x$ está estructurado».

| Frase | Universo | Fórmula |
|:---|:---|:---|
| Todos los triángulos tienen tres lados | Los triángulos | $\forall x\ L(x)$ |
| Todos los triángulos tienen tres lados | Las figuras geométricas | $\forall x\ (T(x)\rightarrow L(x))$ |
| Ningún perro tiene alas | Los perros | $\forall x\ \neg A(x)$ |
| Ningún perro tiene alas | Los animales | $\forall x\ (P(x)\rightarrow\neg A(x))$ |
| Algunos programas están estructurados | Los programas | $\exists x\ E(x)$ |
| Algunos programas están estructurados | Los archivos de un computador | $\exists x\ (G(x)\land E(x))$ |

**Qué conviene observar.** Al ampliar el universo, el predicado que el universo daba ($T$, $P$ o $G$) vuelve como filtro, con su conectivo: $\rightarrow$ con $\forall$, $\land$ con $\exists$. La forma E también se escribe $\neg\ \exists x\ (P(x)\land A(x))$, «no existe un perro con alas», que es la misma afirmación por la Parte IV.

**Ejemplo resuelto (modelado) — Java en dos universos, y su negación.** Traduzca «Todos los estudiantes de este grupo han tomado un curso de Java» y «Algún estudiante de este grupo ha tomado un curso de Java»; luego niegue las dos.

**Paso 1 — Universo restringido: los estudiantes del grupo.** Con $J(x)$: «$x$ ha tomado un curso de Java», la primera es $\forall x\ J(x)$ y la segunda es $\exists x\ J(x)$.

**Paso 2 — Universo amplio: las personas.** Ser estudiante del grupo ya no lo da el universo y hace falta $S(x)$: «$x$ es estudiante de este grupo». La primera es la forma A, $\forall x\ \bigl(S(x)\rightarrow J(x)\bigr)$, y la segunda es la forma I, $\exists x\ \bigl(S(x)\land J(x)\bigr)$. Escribir $\forall x\ (S(x)\land J(x))$ diría que **todas las personas** son estudiantes del grupo, y $\exists x\ (S(x)\rightarrow J(x))$ sería verdadera con cualquier persona que no sea del grupo: es el Error común de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI.

**Paso 3 — Negar la forma A** (universo de las personas):

$$\begin{aligned}
\neg\ \forall x\ \bigl(S(x)\rightarrow J(x)\bigr) &\equiv \exists x\ \neg\bigl(S(x)\rightarrow J(x)\bigr) \\
&\equiv \exists x\ \neg\bigl(\neg S(x)\lor J(x)\bigr) \\
&\equiv \exists x\ \bigl(\neg\neg S(x)\land\neg J(x)\bigr) \\
&\equiv \exists x\ \bigl(S(x)\land\neg J(x)\bigr)
\end{aligned}$$

«Existe un estudiante de este grupo que no ha tomado un curso de Java.»

**Paso 4 — Negar la forma I:**

$$\begin{aligned}
\neg\ \exists x\ \bigl(S(x)\land J(x)\bigr) &\equiv \forall x\ \neg\bigl(S(x)\land J(x)\bigr) \\
&\equiv \forall x\ \bigl(\neg S(x)\lor\neg J(x)\bigr)
\end{aligned}$$

«Para toda persona, o no es estudiante de este grupo o no ha tomado un curso de Java»: ningún estudiante del grupo ha tomado Java. Piense en un diagrama de Venn del universo de las personas, con $S$ y $J$ como dos regiones que se cruzan: la negación de la forma A señala un punto de $S$ fuera de $J$; la de la forma I dice que la parte común de $S$ y $J$ está vacía.

> **Duda frecuente — en el Paso 3, ¿de dónde sale la doble negación?** Primero se reemplaza el condicional con $S\rightarrow J \equiv \neg S\lor J$. Al negar esa disyunción con De Morgan, aparece $\neg(\neg S(x))$, que se cancela por doble negación y vuelve a ser $S(x)$. Por eso el resultado final tiene $S(x)$ afirmado y $J(x)$ negado.
{: .note }

<details markdown="1">
<summary>Otro ejemplo resuelto: Sócrates, con una constante</summary>

Las premisas «Todos los hombres son mortales» y «Sócrates es un hombre», y la conclusión «Sócrates es mortal». Dominio: las personas. Predicados: $H(x)$: «$x$ es un hombre», $M(x)$: «$x$ es mortal». Constante: $s$, Sócrates. Premisas: $\forall x\ \bigl(H(x)\rightarrow M(x)\bigr)$ y $H(s)$. Conclusión: $M(s)$. Aquí solo se traduce; la [2.4]({{ '/lessons/mod2/clase9/' | relative_url }}) demuestra la conclusión en su Parte III, con la instanciación universal.

</details>

**Su turno.** Sea $A$ el conjunto de los habitantes del continente africano y $F(x)$: «$x$ habla francés». Escriba en español: (a) $\forall x\in A,\ F(x)$; (b) $\exists x\in A,\ F(x)$.

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) «Todos los africanos hablan francés». (b) «Algunos africanos hablan francés», o «Hay al menos un africano que habla francés». El universo $A$ ya dice «africano», así que no hace falta un predicado para eso.

</details>

**Para fijar:** al traducir, primero el universo; si es amplio, el predicado que filtra vuelve con $\rightarrow$ bajo $\forall$ y con $\land$ bajo $\exists$; y al negar una forma A sale una forma O.

---

# Parte VII — Especificaciones y frases que engañan

*Lectura: unos 7 minutos.*

En ingeniería, las frases que hay que formalizar son reglas de un sistema, y una lectura equivocada cambia el comportamiento esperado.

**Ejemplo resuelto (modelado) — especificaciones de un sistema.** Utilice predicados y cuantificadores para expresar: *"Todo mensaje de correo mayor a un megabyte será comprimido"* y *"Si el usuario está activo, al menos un enlace de red estará disponible"*.

**Paso 1 — Definir el diccionario de la primera.** Dominio: los mensajes de correo. $M(x)$: *"x es mayor a un megabyte"*, $C(x)$: *"x será comprimido"*. La estructura es *"todo M es C"*: forma A.

**Paso 2 — Formalizar.**

$$\forall x\ \bigl(M(x) \rightarrow C(x)\bigr)$$

**Paso 3 — Definir el diccionario de la segunda.** Hay dos ideas distintas: el estado de un usuario y la disponibilidad de *algún* enlace de red. Sea $A$: *"el usuario está activo"* (una condición simple del contexto) y $D(y)$: *"el enlace de red y está disponible"*, con $y$ recorriendo el conjunto de enlaces de red.

**Paso 4 — Formalizar como un condicional cuyo consecuente es una afirmación existencial.**

$$A \rightarrow \exists y\ D(y)$$

Leer mal esta especificación (por ejemplo, exigir que *todos* los enlaces estén disponibles en vez de *al menos uno*) cambiaría por completo el comportamiento esperado del sistema.

**Ejemplo resuelto (modelado) — los cachivaches.** Sea el dominio $U$ formado por cachivaches, aparatos raros y cosas, con $F(x)$: *"x es un cachivache"*, $S(x)$: *"x es un aparato raro"*, $T(x)$: *"x es una cosa"*. Escriba en lenguaje formal: *"Nada es un aparato raro"*; *"Todos los cachivaches son aparatos raros"*; *"Algunos cachivaches son cosas"*; *"Si algún cachivache es un aparato raro, entonces también es una cosa"*; *"Cualquier cachivache que sea aparato raro, es también una cosa"*.

**Paso 1 — "Nada es un aparato raro" es una negación de existencial disfrazada.** Decir que *nada* cumple $S$ es decir que no existe ningún $x$ que la cumpla: $\neg\exists x\ S(x)$, que por la Parte IV equivale a $\forall x\ \neg S(x)$.

**Paso 2 — "Todos los cachivaches son aparatos raros" es forma A.** $\forall x\ (F(x)\rightarrow S(x))$.

**Paso 3 — "Algunos cachivaches son cosas" es forma I.** $\exists x\ (F(x)\land T(x))$.

**Paso 4 — Las dos últimas frases son la misma afirmación con distintas palabras.** Aunque *"si algún cachivache es…"* contiene la palabra *"algún"*, la estructura *"si… entonces"* aplicada objeto por objeto es universal, no existencial: es la trampa del Error común de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI, en sentido inverso. Aquí el *"algún"* no dispara un $\exists$, porque la frase describe una regla que aplica a *cualquier* cachivache que además sea aparato raro. Ambas se traducen igual:

$$\forall x\ \bigl((F(x)\land S(x)) \rightarrow T(x)\bigr)$$

> **Error común — traducir por palabras clave.** Ver «algún» y escribir $\exists$, o ver «que sea» y escribir solo $\land$. Las dos traducciones que salen así fallan. $\exists x\ \bigl((F(x)\land S(x))\rightarrow T(x)\bigr)$ es verdadera en cuanto haya un objeto que no sea cachivache (el antecedente falso hace verdadero el condicional), sin decir nada de los cachivaches. $\forall x\ \bigl(F(x)\land S(x)\land T(x)\bigr)$ exige que **todo** objeto sea cachivache, aparato raro y cosa a la vez: en un universo con un solo objeto que no es cachivache es falsa, mientras que la traducción correcta es verdadera. Lea la estructura completa de la frase, no sus palabras sueltas.
{: .warning }

**Una honestidad necesaria.** La frase *"si algún cachivache es un aparato raro, entonces también es una cosa"*, leída de forma completamente literal en español, admite cierta ambigüedad: alguien podría entenderla como *"existe un cachivache que es aparato raro, y ese en particular es una cosa"* (una lectura existencial), en vez de la lectura universal que se acaba de usar. En la práctica, el contexto de la frase completa (una regla general, no la descripción de un caso puntual) deja claro que la lectura universal es la que se busca, y es también la que produce una traducción útil. Pero vale la pena quedarse con la idea: el lenguaje natural rara vez es matemáticamente inequívoco, y frente a una frase ambigua conviene preguntarse qué información aportaría cada lectura antes de formalizar.

**Ejemplo resuelto (modelado) — los leones de Lewis Carroll.** Lewis Carroll (seudónimo de C. L. Dodgson, autor de *Alicia en el País de las Maravillas*) escribió también sobre lógica simbólica. Traduzca su argumento: *"Todos los leones son feroces"*, *"Algunos leones no toman café"*, *"Algunas criaturas feroces no toman café"*.

**Paso 1 — Definir el dominio y el diccionario.** Dominio: todas las criaturas. $L(x)$: *"x es un león"*, $F(x)$: *"x es feroz"*, $C(x)$: *"x toma café"*.

**Paso 2 — La primera es forma A.** $\forall x\ (L(x)\rightarrow F(x))$.

**Paso 3 — La segunda es forma O.** *"Algunos leones no toman café"* es *"algún L es no-C"*: $\exists x\ (L(x)\land\neg C(x))$.

**Paso 4 — La tercera, la conclusión, también es forma O**, pero sobre «criaturas feroces» en vez de «leones»: $\exists x\ (F(x)\land\neg C(x))$.

**Un vistazo adelante.** La conclusión realmente *se deduce* de las dos premisas: si existe un león que no toma café (premisa 2), y ese león en particular es feroz porque todo león lo es (premisa 1), entonces ese mismo individuo es una criatura feroz que no toma café, exactamente la conclusión. Encadenar cuantificadores de esta manera para demostrar argumentos es el tema de la [2.4]({{ '/lessons/mod2/clase9/' | relative_url }}), Parte IV.

**Su turno.** En el laboratorio de robótica de los Ejercicios propuestos de la 2.1 (los ocho pollos robot y otros dispositivos, como cámaras), con $robot(x)$: «$x$ es un pollo robot», $tieneVirus(x)$: «$x$ tiene el firmware infectado» y $aislado(x)$: «$x$ será aislado» (nuevo aquí), traduzca *"Todo pollo robot con virus será aislado"* y explique por qué no sirve

$$\begin{array}{l}
\exists x\ \bigl((robot(x)\land tieneVirus(x)) \\
\quad\rightarrow aislado(x)\bigr)
\end{array}$$

<details markdown="1">
<summary>Ver la respuesta</summary>

$\forall x\ \bigl((robot(x)\land tieneVirus(x))\rightarrow aislado(x)\bigr)$: una regla sobre cualquier pollo robot con virus, con sujeto compuesto. La versión con $\exists$ y $\rightarrow$ es verdadera apenas haya en el laboratorio un objeto que no sea un pollo robot con virus (una cámara, por ejemplo), aunque ningún pollo infectado sea aislado: no dice lo que pide la regla.

</details>

**Para fijar:** formalice la estructura de la frase, no sus palabras; «algún» dentro de un «si… entonces» suele ser una regla universal.

---

# 🗂️ Expediente Gallinero — El reporte para el jefe

*Este bloque aplica —no explica— los conceptos ya vistos.*

Vuelva al ingeniero y a la pregunta de su jefe. El universo es el del Expediente de la 2.1: $U=\lbrace P1,\dots,P8\rbrace $, los ocho pollos robot.

**El líder de sincronización.** La pregunta del jefe, *"¿hay un pollo que actúe como líder de sincronización, uno y solo uno?"*, es una pregunta de unicidad. Sea el predicado $lider(x)$: *"x es el líder de sincronización de la bandada"*; en la bandada, el líder es el pollo que emite la señal de sincronización, así que $lider(x)$ es verdadero exactamente para los pollos que la emiten. La pregunta se formaliza con lo visto en la Parte I:

$$\exists!\ x\ lider(x)$$

El ingeniero revisa la tabla de configuración de la bandada:

| Pollo | ¿Emite señal de sincronización? |
|:---:|:---:|
| `P1` | Sí |
| `P2` | No |
| `P3` | No |
| `P4` | No |
| `P5` | No |
| `P6` | No |
| `P7` | No |
| `P8` | No |

**Verifique usted mismo, antes de seguir leyendo:** ¿se cumple la existencia ($\exists x\ lider(x)$)? ¿Se cumple la unicidad (ningún otro pollo además de `P1`)? Con esta tabla, ambas se comprueban en una sola pasada, como el caso por caso de la Parte III. Como se cumplen las dos, $\exists!\ x\ lider(x)$ es verdadera, con testigo `P1`.

**Elección de líder.** Este mismo patrón, garantizar que existe **exactamente un** responsable de algo, tiene nombre en sistemas reales: se llama **elección de líder** (*leader election*), y es una pieza de los algoritmos de consenso como Raft o Paxos en sistemas distribuidos (Raft, por ejemplo, garantiza que en cada período haya a lo sumo un líder, y elige uno nuevo cuando falta). En una base de datos, una restricción `UNIQUE` aplica la mitad de esa idea a los datos: garantiza por diseño que a lo sumo un registro tenga cierto valor (la unicidad, sin la existencia).

> **Conexión con computación — contar testigos en Python.** En un universo finito, $\exists!$ es «exactamente un testigo»: se cuentan los elementos que cumplen el predicado. La forma desarrollada de la Parte I se escribe con `any` y `all`, y se puede comprobar contra el conteo en todas las tablas posibles de la bandada:
>
> ```python
> from itertools import product
> from fractions import Fraction
>
> U = ["P1", "P2", "P3", "P4", "P5", "P6", "P7", "P8"]
> SENAL = {"P1"}                       # los pollos que emiten la senal
>
> def lider(x):
>     return x in SENAL
>
> def testigos(P, U):
>     return [x for x in U if P(x)]
>
> def existe_uno_solo(P, U):           # forma desarrollada de la Parte I
>     # (not P(y)) or y == x  es  P(y) -> y == x
>     return any(P(x) and all((not P(y)) or y == x for y in U) for x in U)
>
> assert testigos(lider, U) == ["P1"]
> assert existe_uno_solo(lider, U)
>
> # la forma desarrollada coincide con "exactamente un testigo" en las 2^8 tablas
> for fila in product([False, True], repeat=len(U)):
>     tabla = dict(zip(U, fila))
>     P = lambda x: tabla[x]
>     assert existe_uno_solo(P, U) == (len(testigos(P, U)) == 1)
>
> # el contraejemplo de la Parte II, con aritmetica exacta
> x0 = Fraction(1, 2)
> assert not (x0 ** 2 >= x0)
> print("todo PASA")
> ```
>
> El ciclo recorre las $2^8 = 256$ formas de marcar a los ocho pollos como líderes o no, y en todas la fórmula de la Parte I da lo mismo que contar testigos.
{: .tip }

## Veredicto (parcial) — El reporte queda a medias

El ingeniero responde el correo de su jefe:

> **Respuesta a la pregunta del líder de sincronización.** *"Sí: hay un único líder de sincronización de la bandada."* En símbolos: $\exists!\ x\ lider(x)$ es verdadera, con testigo `P1`.

Con eso, el ingeniero envía su reporte, pero todavía le debe a su jefe la respuesta sobre el técnico. Ya sabe cómo se verían las dos lecturas con dos cuantificadores: *"cada pollo tiene su técnico"* sería algo como $\forall x\ \exists y\ tecnico(y,x)$, y *"hay un técnico que atiende a todos los pollos"* sería algo como $\exists y\ \forall x\ tecnico(y,x)$; que ese técnico sea además uno solo pediría $\exists!$. Sospecha que **no son la misma afirmación**. Comprobarlo con rigor, decidir cuál es la verdadera y entender por qué invertir el orden de dos cuantificadores puede cambiar el significado es el trabajo de la [2.3 Cuantificadores anidados]({{ '/lessons/mod2/clase8/' | relative_url }}): su Parte I trata cómo se agrupan los cuantificadores con los conectivos (la precedencia), y su Parte II, la anidación y su orden.

---

## Errores frecuentes — repaso rápido

| Error | Dónde se explica | Por qué está mal |
|:---|:---|:---|
| Confundir $\exists$ con $\exists!$ | Parte I | Encontrar un testigo no descarta que exista un segundo |
| Creer posible un $\forall$ verdadero con un $\exists$ falso | Parte II | En un dominio no vacío, $\forall x\ P(x)\Rightarrow\exists x\ P(x)$ siempre |
| Negar solo el cuantificador, dejando el predicado sin negar | Parte IV | $\neg\forall x\ funciona(x)$ **no** es $\exists x\ funciona(x)$ |
| Dar por demostrado un $\forall$ con un caso que cumple | Parte V | Un caso confirma un $\exists$; el $\forall$ pide un argumento general |
| Ampliar el universo y olvidar el predicado que filtra | Parte VI | Con las personas, «todo estudiante del grupo» pide $S(x)\rightarrow\dots$ |
| Leer «si algún X que sea Y, entonces Z» como existencial | Parte VII | La estructura «si… entonces» suele ser universal, aunque contenga «algún» |

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Unicidad | Para decir «exactamente uno» | $\exists!\ x\ P(x) \equiv \exists x\bigl(P(x)\land\forall y(P(y)\rightarrow y=x)\bigr)$ |
| Método del contraejemplo | Para refutar un $\forall$ | Encontrar $x_0$ tal que $P(x_0)$ es falso |
| Método del testigo | Para confirmar un $\exists$ | Encontrar $x_0$ tal que $P(x_0)$ es verdadero |
| $\forall$ como $\land$ (dominio finito) | Con un dominio finito, todos a la vez | $\forall x\ P(x) \equiv P(x_1)\land\cdots\land P(x_n)$ |
| $\exists$ como $\lor$ (dominio finito) | Con un dominio finito, al menos uno | $\exists x\ P(x) \equiv P(x_1)\lor\cdots\lor P(x_n)$ |
| Negación de cuantificadores | Para negar: cambia el cuantificador y niega el interior | $\neg\forall x\ P(x)\equiv\exists x\ \neg P(x)$ ; $\neg\exists x\ P(x)\equiv\forall x\ \neg P(x)$ |
| Dominio no vacío | Siempre: $\forall$ verdadera y $\exists$ falsa nunca van juntas | $\forall x\ P(x)\Rightarrow\exists x\ P(x)$ |

**Universo:** antes de traducir, ¿cuál es mi universo? Si no lo da el ejercicio, se elige y se escribe.

## Ejercicios propuestos

Van por Partes. La autoevaluación de esta lección está en [Autoevaluación 7 - 2.2 Sobre los cuantificadores]({{ '/lessons/mod2/clase7_autoevaluacion/' | relative_url }}).

**Parte I — El cuantificador de unicidad**

**P1.** *(cálculo)* Sea el dominio de los enteros positivos menores que $20$, y $Q(x)$ la afirmación *"x es múltiplo de 7"*. ¿Es verdadera $\exists!\ x\ Q(x)$? Justifique.

**P2.** *(cálculo)* Sea $P(x)$: *"x es primo"*, con dominio $\mathbb{Z}^+$. Determine el valor de verdad de $\exists!\ x\ (P(x) \land x<3)$.

**P3.** *(justificación)* En un sistema de autenticación, sea $A(x)$: *"x es el administrador activo del sistema"*, con dominio los usuarios del sistema. La política de seguridad exige que $\exists!\ x\ A(x)$. Explique en una frase qué garantiza esta política, y qué cambiaría si en su lugar se hubiera exigido solo $\exists x\ A(x)$.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** Falsa. En $\lbrace 1,\dots,19\rbrace $ hay **dos** múltiplos de $7$: el propio $7$ y $14$. La existencia se cumple, pero falla la unicidad: hay más de un testigo, así que $\exists!\ x\ Q(x)$ es falsa. (Si el dominio fuera «menor que $10$», el único testigo sería $7$ y la respuesta sí sería verdadera: la unicidad es sensible al tamaño exacto del dominio.)

**P2.** Los primos menores que $3$ en $\mathbb{Z}^+$: solo el $2$ ($1$ no es primo). Verdadera, con testigo $x=2$.

**P3.** $\exists!\ x\ A(x)$ garantiza que hay **exactamente un** administrador activo a la vez: ni cero (el sistema siempre tiene responsable) ni más de uno (no hay conflicto de autoridad simultánea). Con solo $\exists x\ A(x)$, el sistema permitiría que dos o más administradores estuvieran activos al mismo tiempo, sin garantizar que la responsabilidad esté asignada a una sola persona.

</details>

**Parte II — El valor de verdad depende del dominio**

**P4.** *(modelado)* Proponga un dominio donde la afirmación *"todos hablan inglés"* sea verdadera, y otro donde sea falsa. (Mismo principio del ejemplo «un predicado, tres dominios».)

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P4.** Un ejemplo: verdadera con el universo de las personas que hablan inglés (el conjunto de verdad del predicado), o con tres personas $\lbrace a,b,c\rbrace $ de las que se sabe que lo hablan; falsa con el universo de todos los seres humanos, porque basta una persona que no hable inglés (alguien que solo habla japonés, por ejemplo) para refutar el «todos».

</details>

**Parte III — Cuantificadores como conjunción y disyunción**

**P5.** *(cálculo)* Sea el dominio $U=\lbrace u1,u2,u3\rbrace $ (tres usuarios) y el predicado $activo(x)$. Escriba $\forall x\ activo(x)$ y $\exists x\ activo(x)$ como conjunción y disyunción, respectivamente, sin usar cuantificadores.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P5.**

$$\begin{array}{l}
\forall x\ activo(x) \equiv activo(u1)\land activo(u2) \\
\quad\land activo(u3)
\end{array}$$

$$\begin{array}{l}
\exists x\ activo(x) \equiv activo(u1)\lor activo(u2) \\
\quad\lor activo(u3)
\end{array}$$

</details>

**Parte IV — La negación de cuantificadores, revisitada**

**P6.** *(cálculo)* Con el dominio de los estudiantes de un curso, escriba la negación de *"Todo estudiante entregó la tarea a tiempo"*, simplificada hasta dejarla como un existencial.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P6.** Con $E(x)$: *"x entregó la tarea a tiempo"*, la frase es $\forall x\ E(x)$. Su negación: $\exists x\ \neg E(x)$, *"existe al menos un estudiante que no entregó la tarea a tiempo"*.

</details>

**Parte V — Decidir el valor de verdad**

**P7.** *(justificación)* Proponga un contraejemplo que demuestre que $\forall x\in\mathbb{R},\ x^3\geq x$ es falsa. Luego proponga un dominio finito de al menos dos elementos donde la misma afirmación sí sea verdadera.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P7.** Contraejemplo: $x=-2$, pues $(-2)^3=-8$ y $-8\geq -2$ es falso (también sirve $x=\tfrac12$: $\tfrac18\geq\tfrac12$ es falso). Dominio finito donde sí es verdadera: $\lbrace 0,1\rbrace $, pues $0^3=0\geq 0$ y $1^3=1\geq 1$.

</details>

**Parte VI — De la fórmula a la frase y de vuelta**

**Definiciones para P8.** Universo: el laboratorio de robótica ampliado, que incluye los ocho pollos robot ($P1,\dots,P8$) junto con otros dispositivos. Predicados de los Ejercicios propuestos de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Partes VI a VIII: $robot(x)$: «$x$ es un pollo robot» y $funciona(x)$: «$x$ está operativo»; y $bateria(x)$: *"x tiene batería"*, nuevo aquí.

**P8.** *(modelado)* Traduzca *"Ningún pollo robot sin batería está operativo"*, e identifique la forma aristotélica correspondiente.

**P9.** *(modelado)* Sea el predicado $S(x,y)$: *"x supervisa a y"*, con dominio los pollos robot. Traduzca *"hay un pollo que se supervisa a sí mismo"* usando un cuantificador existencial y repitiendo la misma variable en ambas posiciones del predicado.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P8.** Forma **E** (universal negativa), con sujeto compuesto «pollo robot sin batería»:

$$\forall x\ \bigl((robot(x)\land\neg bateria(x))\rightarrow\neg funciona(x)\bigr)$$

**P9.** $\exists x\ S(x,x)$: *"existe un x tal que x se supervisa a sí mismo"*.

</details>

**Parte VII — Especificaciones y frases que engañan**

**P10.** *(modelado)* Con el dominio de los archivos de un servidor, traduzca a predicados y cuantificadores: *"Si un archivo supera los 500 MB, se enviará una alerta"*. Luego escriba su negación.

<details markdown="1">
<summary>Solucionario de la Parte VII</summary>

**P10.** $A(x)$: *"x supera los 500 MB"*, $V(x)$: *"se enviará una alerta por x"*. Traducción: $\forall x\ (A(x)\rightarrow V(x))$, una regla para cualquier archivo. Negación: $\exists x\ (A(x)\land\neg V(x))$, *"existe un archivo que supera los 500 MB y no genera alerta"*.

</details>

**Anote su duda para la clase:** ¿en qué ejemplo le costó más decidir si bastaba un caso o hacía falta un argumento general?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.4, «Predicates and Quantifiers»: el cuantificador de unicidad, los cuantificadores en un dominio finito, la negación de cuantificadores y la traducción; su Ejemplo 26 es el argumento de los leones de Lewis Carroll, tomado de *Symbolic Logic*. La §1.5, «Nested Quantifiers», es la base de la 2.3.
- Lehman, E., Leighton, F. T. y Meyer, A. R. *Mathematics for Computer Science* (MIT). En inglés. La sección 3.6, «Predicate Formulas», trata los cuantificadores y su orden.
- Stanford CS103 — *Guide to Logic Translation*: [web.stanford.edu/class/cs103/guide_to_translation](https://web.stanford.edu/class/cs103/guide_to_translation). En inglés. Una lista práctica para traducir a lógica de primer orden.
- Ongaro, D. y Ousterhout, J. (2014). «In Search of an Understandable Consensus Algorithm». *USENIX Annual Technical Conference*. En inglés. El algoritmo Raft, que elige un líder entre varios servidores; citado en «Elección de líder».
- Lamport, L. (1998). «The Part-Time Parliament». *ACM Transactions on Computer Systems*, 16(2), 133–169. En inglés. Paxos, el algoritmo de consenso que Raft busca hacer más fácil de entender; citado en «Elección de líder».

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
