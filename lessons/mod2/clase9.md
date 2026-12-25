---
layout: default
title: 2.4 Demostraciones en lógica cuantificacional
parent: Lógica Cuantificacional
nav_order: 4
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 2.4 Demostraciones en lógica cuantificacional
{: .no_toc }
### Las herramientas que ya tiene, el puente entre proposiciones y cuantificadores, instanciación y generalización universal y existencial, y demostraciones más largas
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional*

---

## Cerrando el caso anterior

La [2.3 Cuantificadores anidados]({{ '/lessons/mod2/clase8/' | relative_url }}) cerró el expediente del gallinero: el ingeniero aprendió a traducir y evaluar cuantificadores anidados, y a reconocer cuándo el orden de $\forall$ y $\exists$ cambia el significado de una fórmula. Con eso el gallinero quedó formalizado, pero el propio cierre de la 2.3 dejó una tarea pendiente: todo lo aprendido permite *traducir* y *evaluar* enunciados con cuantificadores, y todavía no permite **demostrar** que un argumento cuantificado es válido. Es el mismo trabajo que la [1.5 Argumentación lógica]({{ '/lessons/mod1/clase5/' | relative_url }}) hizo con proposiciones en el caso de la polilla. Esta lección cierra esa brecha.

## El caso — probar casos no es demostrar siempre

Ana, Beto, Carla y Diego, el mismo equipo de depuración de la 1.5, mantienen ahora el backend de un sistema de pedidos. Beto acaba de escribir una función que valida un lote completo de pedidos antes de despacharlo, y la corrió contra los 15 lotes de prueba del equipo. Los 15 pasaron. Beto quiere subir el cambio a producción antes de salir.

Carla lo detiene con una cita de Edsger Dijkstra:

> *"Las pruebas de programas pueden mostrar la presencia de errores, pero nunca su ausencia."*

Beto no entiende la objeción: probó 15 casos, los 15 funcionaron, ¿qué más se necesita? Diego, que ya intuye hacia dónde va esto, escribe en el pizarrón:

$$\text{válido}(p_1),\ \text{válido}(p_2),\ \dots,\ \text{válido}(p_{15})$$

*"Esto son quince afirmaciones particulares: quince testigos, uno por uno. Lo que tú quieres afirmar es otra cosa:"*

$$\forall x\ \bigl(\text{pedido}(x) \rightarrow \text{válido}(x)\bigr)$$

*"Y de quince testigos particulares a un 'para todo' hay una distancia que ningún número de pruebas, por sí solo, puede cerrar."* Esta lección construye las reglas que le dicen a Beto qué se necesita para cerrar esa distancia, y qué no basta, por más pruebas que acumule.

---

## Antes de comenzar — lo que ya debería saber

Esta lección continúa directamente las tres anteriores y la 1.5. Antes de seguir, repase:

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Universo y predicado | El conjunto de objetos sobre el que se razona; una propiedad que se vuelve V o F al aplicarse a un objeto | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte II |
| $\forall x\ P(x)$ y $\exists x\ P(x)$ | «Para todo»: falso con un contraejemplo. «Existe al menos uno»: falso solo si ninguno cumple | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte III |
| Formas A, E, I, O | Al traducir estas formas, $\forall$ va con $\rightarrow$ y $\exists$ va con $\land$ | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI |
| Negación de cuantificadores | $\neg\forall x\ P(x)\equiv\exists x\ \neg P(x)$ ; $\neg\exists x\ P(x)\equiv\forall x\ \neg P(x)$ | [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV |
| Alcance | Lo encerrado por el paréntesis o, sin paréntesis, la fórmula más pequeña que sigue al cuantificador | [2.3]({{ '/lessons/mod2/clase8/' | relative_url }}), Parte I |
| Libre y ligada | Ligada, si está dentro del alcance de un cuantificador de su misma variable; libre, si no lo está | [2.3]({{ '/lessons/mod2/clase8/' | relative_url }}), Parte I |
| Leyes de equivalencia | Trece leyes que transforman una fórmula en otra equivalente | [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte II |
| Reglas de inferencia y formato afirmación–razón | Cada fila de una demostración sale de filas anteriores por una regla o una ley, con su razón | [1.5]({{ '/lessons/mod1/clase5/' | relative_url }}), Partes IV y V |

**Al terminar esta lección, usted podrá:**

- **Aplicar** las cuatro reglas que quitan y ponen un cuantificador, cada una con su condición sobre la constante que usa.
- **Construir** una demostración completa en tabla Paso · Afirmación · Razón que combine esas cuatro reglas con las reglas y leyes de la 1.4 y la 1.5, como la Eliminación, la Resolución, la Adición y la Equivalencia del bicondicional.
- **Explicar** por qué es inválido un paso que salta de un caso particular a «todos» o que reutiliza una constante, y por qué una lista finita de casos no autoriza el «para todo» sobre un dominio abierto.
- **Traducir** un argumento en lenguaje natural antes de demostrarlo (universo, predicados, cada premisa con su forma y la conclusión) y **comprobar** que las premisas pueden ser verdaderas a la vez.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 20 minutos): el caso anterior y el caso; en la Parte I, la tabla de las formas; en la Parte II, la definición de demostración, el ejemplo de por qué el Modus Ponens solo no basta, la definición de instanciar y generalizar, la tabla de las cuatro reglas, la Figura 1 y la Estrategia; en la Parte III, la definición y Sócrates; en la Parte IV, las dos definiciones, el libro y el examen, y el Error común; en la Parte V, la definición y el Error común; en el Expediente, el argumento de Diego; el Veredicto y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Las herramientas que ya tiene

*Lectura: unos 7 minutos.*

Una demostración con cuantificadores usa tres herramientas que ya conoce: las formas para traducir, las leyes de equivalencia y las reglas de inferencia. Esta Parte las reúne en un solo lugar, como referencia; ninguna es nueva. Lo nuevo empieza en la Parte II.

## I.1 Las formas A, E, I, O

Las **formas aristotélicas** son cuatro patrones de proposición, la base del silogismo clásico. Cada una empareja un tipo de cuantificador con un conectivo fijo, nunca al azar ([2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI):

| Forma | Enunciado | Lógica de predicados |
|:---|:---|:---|
| **A** — universal afirmativa, $A(S,P)$ | *"Todos los S son P"* | $\forall x\ \bigl(S(x)\rightarrow P(x)\bigr)$ |
| **E** — universal negativa, $E(S,P)$ | *"Ningún S es P"* | $\forall x\ \bigl(S(x)\rightarrow \neg P(x)\bigr)$ |
| **I** — particular afirmativa, $I(S,P)$ | *"Algún S es P"* | $\exists x\ \bigl(S(x)\land P(x)\bigr)$ |
| **O** — particular negativa, $O(S,P)$ | *"Algún S no es P"* | $\exists x\ \bigl(S(x)\land \neg P(x)\bigr)$ |

**Ejemplo resuelto (modelado) — las cuatro formas.** Un ejemplo de cada una:

| Enunciado | Forma | Fórmula |
|:---|:---:|:---|
| Todos los hombres son mortales | A | $\forall x\ \bigl(hombre(x)\rightarrow mortal(x)\bigr)$ |
| Ningún cuadrado es círculo | E | $\forall x\ \bigl(cuadrado(x)\rightarrow \neg circulo(x)\bigr)$ |
| Algún estudiante es ingeniero | I | $\exists x\ \bigl(estudiante(x)\land ingeniero(x)\bigr)$ |
| Algún pájaro no vuela | O | $\exists x\ \bigl(pajaro(x)\land \neg vuela(x)\bigr)$ |

> **Error común — cambiar el conectivo de la forma.** El emparejamiento no es intercambiable: en estas formas, $\forall$ va con $\rightarrow$ (A y E) y $\exists$ va con $\land$ (I y O). Escribir $\forall x\ (S(x)\land P(x))$ para *"todos los S son P"* dice que **todo objeto del universo** es a la vez S y P: una afirmación mucho más fuerte y casi siempre falsa. Escribir $\exists x\ (S(x)\rightarrow P(x))$ para *"algún S es P"* la hace verdadera apenas exista **cualquier** objeto que no sea S, sin decir nada sobre si existe un S que sea P.
{: .warning }

## I.2 Las leyes y las reglas de la lógica proposicional

Las leyes de equivalencia de la [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte II, siguen siendo válidas dentro del alcance de un cuantificador y también entre fórmulas cuantificadas completas: basta cambiar las letras $P$, $Q$ y $R$ por fórmulas como $P(x)$ o $\forall x\ P(x)$. Esta lección usa sobre todo la Implicación, la Doble negación, el Contrarrecíproco y la Equivalencia del bicondicional, $P\leftrightarrow Q\equiv(P\rightarrow Q)\land(Q\rightarrow P)$.

<details markdown="1">
<summary>Las trece leyes de equivalencia de la 1.4</summary>

| Nombre | Equivalencia |
|:---|:---|
| Conmutatividad | $P\land Q\equiv Q\land P$ &nbsp;&nbsp; $P\lor Q\equiv Q\lor P$ |
| Asociatividad | $P\land(Q\land R)\equiv(P\land Q)\land R$ &nbsp;&nbsp; $P\lor(Q\lor R)\equiv(P\lor Q)\lor R$ |
| Distributividad | $P\land(Q\lor R)\equiv(P\land Q)\lor(P\land R)$ &nbsp;&nbsp; $P\lor(Q\land R)\equiv(P\lor Q)\land(P\lor R)$ |
| Idempotencia | $P\land P\equiv P$ &nbsp;&nbsp; $P\lor P\equiv P$ |
| Doble negación | $\neg(\neg P)\equiv P$ |
| Leyes de De Morgan | $\neg(P\land Q)\equiv\neg P\lor\neg Q$ &nbsp;&nbsp; $\neg(P\lor Q)\equiv\neg P\land\neg Q$ |
| Identidad | $P\land \mathbf{V}\equiv P$ &nbsp;&nbsp; $P\lor \mathbf{F}\equiv P$ |
| Dominación | $P\land \mathbf{F}\equiv \mathbf{F}$ &nbsp;&nbsp; $P\lor \mathbf{V}\equiv \mathbf{V}$ |
| Absorción | $P\land(P\lor Q)\equiv P$ &nbsp;&nbsp; $P\lor(P\land Q)\equiv P$ |
| Complemento | $P\land\neg P\equiv \mathbf{F}$ &nbsp;&nbsp; $P\lor\neg P\equiv \mathbf{V}$ |
| Implicación | $P\rightarrow Q\equiv\neg P\lor Q$ |
| Contrarrecíproco | $P\rightarrow Q\equiv\neg Q\rightarrow\neg P$ |
| Equivalencia del bicondicional | $P\leftrightarrow Q\equiv(P\rightarrow Q)\land(Q\rightarrow P)$ |

</details>

Las nueve reglas de inferencia de la [1.5]({{ '/lessons/mod1/clase5/' | relative_url }}), Parte IV, también siguen valiendo, una vez quitados los cuantificadores. Lo que está arriba de la barra son las premisas y lo que está debajo, la conclusión:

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

En la Simplificación y en la Eliminación, el miembro que se toma o se descarta puede ser cualquiera de los dos, y en una conjunción o una disyunción de tres puede estar en el medio: la Conmutatividad y la Asociatividad quedan implícitas, como en la 1.5.

## I.3 Las equivalencias con cuantificadores

Estas equivalencias se demostraron o se refutaron con contraejemplos en la [2.3]({{ '/lessons/mod2/clase8/' | relative_url }}), Parte IV, y la negación, en la [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV. Aquí solo va la tabla:

| Nombre | Equivalencia |
|:---|:---|
| Negación (De Morgan para cuantificadores) | $\neg\exists x\ P(x)\equiv\forall x\ \neg P(x)$ ; $\neg\forall x\ P(x)\equiv\exists x\ \neg P(x)$ |
| Distribución del $\forall$ sobre la conjunción | $\forall x\ (P(x)\land Q(x))\equiv\forall x\ P(x)\land\forall x\ Q(x)$ |
| Distribución del $\exists$ sobre la disyunción | $\exists x\ (P(x)\lor Q(x))\equiv\exists x\ P(x)\lor\exists x\ Q(x)$ |
| Distribución con $Q$ sin la variable $x$ (dominio no vacío) | $\forall x\ (P(x)\land Q)\equiv\forall x\ P(x)\land Q$ ; $\exists x\ (P(x)\lor Q)\equiv\exists x\ P(x)\lor Q$ |
| Distribución con $R$ sin la variable $x$ (cualquier dominio) | $\forall x\ (P(x)\lor R)\equiv\forall x\ P(x)\lor R$ ; $\exists x\ (P(x)\land R)\equiv\exists x\ P(x)\land R$ |
| Conmutatividad del mismo tipo | $\forall x\ \forall y\ P(x,y)\equiv\forall y\ \forall x\ P(x,y)$ ; $\exists x\ \exists y\ P(x,y)\equiv\exists y\ \exists x\ P(x,y)$ |
| Un solo sentido | $\forall x\ P(x)\lor\forall x\ Q(x)\Rightarrow\forall x\ (P(x)\lor Q(x))$ ; $\exists x\ (P(x)\land Q(x))\Rightarrow\exists x\ P(x)\land\exists x\ Q(x)$ |
| No conmutan $\forall$ y $\exists$ | $\forall x\ \exists y\ P(x,y)\not\equiv\exists y\ \forall x\ P(x,y)$ |

## I.4 Cómo se escribe una demostración

Las demostraciones de esta lección usan el formato afirmación–razón de la [1.5]({{ '/lessons/mod1/clase5/' | relative_url }}), Parte V: columnas Paso, Afirmación y Razón; cada premisa con su letra («Premisa (a)»); cada fila nueva sale de filas anteriores por una sola regla o una sola ley, y la razón cita los pasos («Modus Ponens en (2) y (3)»); la Doble negación va siempre en fila propia; y debajo de la tabla se escribe $\therefore$ con la conclusión. Con cuantificadores, la razón dirá además qué constante se usó (Parte II).

**Su turno.** *Compruebe su comprensión.* Clasifique y formalice *"Ningún pedido sin dirección de envío puede despacharse"*, con $pedido(x)$, $tieneDireccion(x)$ y $despachable(x)$.

<details markdown="1">
<summary>Ver la respuesta</summary>

Forma **E** (universal negativa), sobre el sujeto compuesto *"pedido sin dirección"*:

$$\begin{aligned}\forall x\ \Bigl(&\bigl(pedido(x)\land\neg tieneDireccion(x)\bigr)\\ &\rightarrow \neg despachable(x)\Bigr)\end{aligned}$$

El sujeto $S(x)$ de la forma E no es aquí un predicado simple, sino la conjunción $pedido(x)\land\neg tieneDireccion(x)$; el patrón $\forall x\ (S(x)\rightarrow\neg P(x))$ es el mismo.

</details>

**Para fijar:** en las formas, $\forall$ con $\rightarrow$ y $\exists$ con $\land$; las leyes y las reglas de la lógica proposicional siguen valiendo, y cada fila de una demostración lleva su razón.

---

# Parte II — De la demostración proposicional a la cuantificacional

*Lectura: unos 6 minutos.*

La Parte I reunió las herramientas que ya tiene. Esta Parte muestra por qué no alcanzan para un argumento con cuantificadores y presenta las cuatro reglas que faltan.

## II.1 Qué falta para demostrar con cuantificadores

> **Definición — demostración.** Una **demostración** es una cadena de razonamientos en la que cada paso sigue lógicamente de los anteriores, con el objetivo de justificar que una conclusión se sigue necesariamente de un conjunto de premisas.
{: .important }

En la [1.5]({{ '/lessons/mod1/clase5/' | relative_url }}), Parte I, un mismo argumento se escribía de tres formas. Con el Modus Ponens:

$$\begin{aligned}&p\rightarrow q\\&p\\ \hline &\therefore q\end{aligned}$$

es la **forma estándar**, con cada premisa en su renglón, la línea y la conclusión; $\bigl[(p\rightarrow q)\land p\bigr]\rightarrow q$ es la **forma condicional**; y $p\rightarrow q,\ p\ \vdash\ q$ es la **forma simbólica**. Las tres dicen lo mismo: si acepta $p\rightarrow q$ y acepta $p$, está obligado a aceptar $q$. En lógica proposicional, las demostraciones se construyen solo con los conectivos y las reglas de la Parte I. En lógica de predicados hacen falta, además, los cuantificadores y un puente nuevo.

**Ejemplo resuelto (justificación) — por qué el Modus Ponens solo no basta.** La 1.5 escribió el argumento de Sócrates con $p$: *"Sócrates es un hombre"* y $q$: *"Sócrates es mortal"*, y la premisa $p\rightarrow q$: *"si Sócrates es un hombre, entonces es mortal"*. Pero la frase original no dice eso: dice *"todos los hombres son mortales"*, una forma A,

$$\forall x\ \bigl(hombre(x)\rightarrow mortal(x)\bigr)$$

Sin una regla nueva, esa premisa es **letra muerta**: no hay forma de combinarla con $hombre(\text{Sócrates})$ usando solo el Modus Ponens, porque el Modus Ponens exige que las dos premisas hablen del mismo objeto concreto, y $\forall x\ (\dots)$ todavía habla de *todos*. Hace falta una regla que permita **entrar y salir** de un enunciado cuantificado: pasar de lo que vale para todos a lo que vale para Sócrates.

Y esto responde a la pregunta de Beto en el caso: contar 15 casos particulares, $\text{válido}(p_1),\dots,$ $\text{válido}(p_{15})$, nunca produce por sí solo $\forall x\ \text{válido}(x)$. Lo que sí lo produce es una de las reglas de esta lección, con su condición; y esa condición es justo la que Beto se está saltando.

## II.2 Las cuatro reglas: instanciar y generalizar

> **Definición — instanciar y generalizar.** **Instanciar** es quitar un cuantificador y poner una constante en lugar de su variable; **generalizar** es lo contrario: cambiar una constante por una variable y poner el cuantificador. Hay una regla para cada cuantificador y cada dirección: **instanciación universal (UI)**, **instanciación existencial (EI)**, **generalización universal (UG)** y **generalización existencial (EG)**. Cada una tiene una condición sobre la constante:
>
> - una **constante nueva** es una que no aparece en las premisas, ni en la conclusión, ni en un paso anterior;
> - un **individuo arbitrario** es una constante de la que la demostración no supuso nada particular: no aparece en ninguna premisa ni en ninguna fila que salió de una EI.
{: .important }

Las siglas vienen del inglés (*Universal Instantiation*, y así las demás), como en el libro de Rosen. La tabla las reúne y la Figura 1 las dibuja; las Partes III a V las desarrollan, y la IV reúne las dos existenciales.

| Regla | Condición sobre la constante $c$ | Forma |
|:---|:---|:---:|
| **Instanciación universal (UI)** | Ninguna: $c$ es cualquier objeto del dominio. | $\dfrac{\forall x\ P(x)}{\therefore\; P(c)}$ |
| **Instanciación existencial (EI)** | $c$ es una constante nueva: no aparece en las premisas, ni en la conclusión, ni en un paso anterior. | $\dfrac{\exists x\ P(x)}{\therefore\; P(c)}$ |
| **Generalización universal (UG)** | $c$ es un individuo arbitrario: no aparece en ninguna premisa ni en ninguna fila que salió de una EI. | $\dfrac{P(c)}{\therefore\; \forall x\ P(x)}$ |
| **Generalización existencial (EG)** | Ninguna: $c$ es cualquier objeto del dominio que cumple $P$. | $\dfrac{P(c)}{\therefore\; \exists x\ P(x)}$ |
{: .tabla-reglas }

![Diagrama de dos niveles. Arriba, «lo cuantificado», con las fórmulas para todo x P de x y existe x P de x. Abajo, «lo particular», con la fórmula P de c. Dos flechas bajan: la instanciación universal, desde para todo x, con cualquier c; y la instanciación existencial, desde existe x, con una c nueva. Dos flechas suben: la generalización universal, hacia para todo x, solo con una c arbitraria; y la generalización existencial, hacia existe x, con cualquier c. En el nivel de abajo, entre bajar y subir, se aplican las reglas de la 1.5.]({{ '/assets/images/lessons/mod2/clase9/f1-puente.svg' | relative_url }})

*Figura 1. El puente entre lo cuantificado y lo particular: las instanciaciones bajan, las generalizaciones suben, y abajo trabajan las reglas de la 1.5.*

> **Estrategia — demostrar con cuantificadores.** Los pasos 1 a 3 son el procedimiento de siempre; el paso 0 evita trabajar sobre un enunciado mal planteado.
>
> 0. **Traducir.** Diga el universo y los predicados, y escriba cada premisa y la conclusión. Lea las premisas y pregúntese si pueden ser verdaderas a la vez (Parte VI).
> 1. **Instanciar.** Quite los cuantificadores de las premisas. Si una premisa con $\exists$ y otra con $\forall$ deben hablar del mismo objeto, haga primero la EI, con una constante nueva, y después la UI con esa misma constante (Parte IV).
> 2. **Aplicar reglas proposicionales.** Sin cuantificadores, use las reglas y las leyes de la Parte I, como en la 1.5.
> 3. **Generalizar**, si la conclusión lo pide: con EG si es existencial; con UG solo sobre un individuo arbitrario (Parte V).
{: .tip }

**Su turno.** Escriba como forma A la premisa general que está detrás del argumento de Sócrates de la 1.5, y diga qué regla de la tabla la convierte en la premisa $p\rightarrow q$ de allá.

<details markdown="1">
<summary>Ver la respuesta</summary>

La premisa general es $\forall x\ \bigl(hombre(x)\rightarrow mortal(x)\bigr)$. La UI, con la constante Sócrates, la convierte en $hombre(\text{Sócrates})\rightarrow mortal(\text{Sócrates})$, que es la $p\rightarrow q$ de la 1.5. La Parte III hace la demostración completa.

</details>

**Para fijar:** las instanciaciones quitan el cuantificador y las generalizaciones lo ponen; la UI y la EG admiten cualquier constante, la EI exige una nueva y la UG, un individuo arbitrario.

---

# Parte III — Instanciación universal

*Lectura: unos 7 minutos.*

La primera regla baja de lo general a lo particular: si algo vale para todos, vale para cada uno.

> **Definición — instanciación universal (UI).** De $\forall x\ P(x)$ se puede escribir $P(c)$ para **cualquier** constante $c$ del dominio, nombrada en las premisas o no: si algo es cierto para todos, también lo es para uno en particular. Instanciar es quitar el $\forall x$ y poner $c$ en cada ocurrencia de $x$ que ese $\forall x$ ligaba, es decir, en las ocurrencias libres de $x$ dentro de su alcance ([2.3]({{ '/lessons/mod2/clase8/' | relative_url }}), Parte I). Si adentro hay otro cuantificador de $x$, sus ocurrencias no se tocan: de $\forall x\ \bigl(P(x)\land\exists x\ Q(x)\bigr)$ sale $P(c)\land\exists x\ Q(x)$, no $P(c)\land Q(c)$.
{: .important }

Con el dominio de todos los perros, la constante Firulais y $C(x)$: *"x es cariñoso"*, de *"Todos los perros son cariñosos"* se sigue *"Firulais es cariñoso"*:

$$\begin{aligned}&\forall x\ C(x) &&\text{Todos los perros son cariñosos}\\ \hline &\therefore C(\text{Firulais}) &&\text{Firulais es cariñoso}\end{aligned}$$

> **Duda frecuente — ¿en qué momento se reemplaza la variable por una constante?** En el momento de quitar el cuantificador: instanciar es justamente eso. Mientras el $\forall x$ siga escrito, la $x$ habla de todos; en la fila donde se aplica la UI, la $x$ desaparece y queda la constante.
{: .note }

**Ejemplo resuelto (modelado) — Sócrates es mortal.** Demuestre que las premisas *"Todos los hombres son mortales"* y *"Sócrates es un hombre"* implican la conclusión *"Sócrates es mortal"*.

**Paso 1 — El universo y los predicados, antes de traducir nada.** Universo: todos los seres vivos. Predicados: $hombre(x)$: *"x es un hombre"* y $mortal(x)$: *"x es mortal"*.

**Paso 2 — Traducir cada enunciado por separado.** *"Todos los hombres son mortales"* lleva $\forall x$ (la palabra «todos» lo dispara) y es una forma A, con $\rightarrow$. *"Sócrates es un hombre"* no lleva cuantificador: habla de un objeto concreto. La conclusión sigue el mismo patrón.

| # | Enunciado | Fórmula |
|:---:|:---|:---|
| (a) | Todos los hombres son mortales | $\forall x\ \bigl(hombre(x)\rightarrow mortal(x)\bigr)$ |
| (b) | Sócrates es un hombre | $hombre(\text{Sócrates})$ |
| Conclusión | Sócrates es mortal | $mortal(\text{Sócrates})$ |

**Paso 3 — Demostrar.** La premisa (a) es universal y la (b) habla de un objeto concreto: la UI es la que las conecta.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(hombre(x)\rightarrow mortal(x)\bigr)$ | Premisa (a) |
| 2 | $hombre(\text{Sócrates})\rightarrow mortal(\text{Sócrates})$ | UI en (1), con $x=\text{Sócrates}$ |
| 3 | $hombre(\text{Sócrates})$ | Premisa (b) |
| 4 | $mortal(\text{Sócrates})$ | Modus Ponens en (2) y (3) |
{: .tabla-razon }

$$\therefore\; mortal(\text{Sócrates})$$

En el paso 2 la UI se hace con Sócrates porque es la constante de la premisa (b): así el Modus Ponens puede usar las dos filas.

**El mismo argumento, visto como proceso.** Vale la pena hacer explícito el camino mental completo: (1) se reconoce el universo, aquí los seres vivos; (2) se marca qué palabra dispara qué cuantificador: *"todos"* dispara $\forall x$; (3) se identifican los dos predicados en juego y se conecta cada uno con la frase que lo describe; (4) se nota que la segunda premisa ya trae un objeto concreto, Sócrates; (5) ese objeto es el que permite aplicar la UI sobre la premisa (a), y de ahí en adelante el argumento es proposicional (Modus Ponens). Es el orden de trabajo que conviene seguir en cualquier demostración con cuantificadores: universo, predicados, premisas traducidas, la constante que permite instanciar y la regla que sigue.

> **Duda frecuente — ¿por qué no tomar como universo «los hombres»?** Se puede, y la premisa (a) quedaría $\forall x\ mortal(x)$. Pero así se pierde la forma A y el uso completo de las premisas, y aparece la duda de qué pasa con quien no es hombre. Sirve cualquier universo que contenga a los hombres: la [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte VI, tradujo esta misma frase con el universo de las personas. En los ejercicios, el universo suele venir en el enunciado.
{: .note }

**Ejemplo resuelto (cálculo) — 4 es un número positivo.** Universo: los números reales, $\mathbb{R}$. Premisas: (a) *"Todo número real es positivo o es negativo o es cero"*; (b) *"4 no es un número negativo"*; (c) *"4 no es cero"*. Conclusión: *"4 es un número positivo"*. Los predicados son las propias desigualdades: $x>0$, $x<0$ y $x=0$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl((x>0)\lor(x<0)\lor(x=0)\bigr)$ | Premisa (a) |
| 2 | $(4>0)\lor(4<0)\lor(4=0)$ | UI en (1), con $x=4$ |
| 3 | $\neg(4<0)$ | Premisa (b) |
| 4 | $(4>0)\lor(4=0)$ | Eliminación en (2) y (3) |
| 5 | $\neg(4=0)$ | Premisa (c) |
| 6 | $4>0$ | Eliminación en (4) y (5) |
{: .tabla-razon }

$$\therefore\; 4>0$$

En el paso 4 el disyunto que se descarta está en el medio: la Conmutatividad y la Asociatividad quedan implícitas (Parte I). La Eliminación descarta un disyunto por cada negación; con tres disyuntos hace falta aplicarla dos veces.

**Qué conviene observar.** La premisa (a) usa la disyunción inclusiva $\lor$, aunque un número no puede ser positivo y negativo a la vez. El curso trabaja solo con $\lor$: el o exclusivo no está en las tablas de leyes ni de reglas. Con $\lor$ la premisa sigue siendo verdadera, y la demostración funciona igual.

**Su turno.** Demuestre que las premisas *"Todos en este grupo de Matemáticas Discretas han tomado un curso de informática"* y *"Josefina es una estudiante de este grupo"* implican *"Josefina ha tomado un curso de informática"*. Use el universo de todos los estudiantes, $D(x)$: *"x está en este grupo de Matemáticas Discretas"* e $I(x)$: *"x ha tomado un curso de informática"*.

<details markdown="1">
<summary>Ver la respuesta</summary>

Premisas: (a) $\forall x\ \bigl(D(x)\rightarrow I(x)\bigr)$ y (b) $D(\text{Josefina})$. Conclusión: $I(\text{Josefina})$. Tiene la misma estructura que Sócrates.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(D(x)\rightarrow I(x)\bigr)$ | Premisa (a) |
| 2 | $D(\text{Josefina})\rightarrow I(\text{Josefina})$ | UI en (1), con $x=\text{Josefina}$ |
| 3 | $D(\text{Josefina})$ | Premisa (b) |
| 4 | $I(\text{Josefina})$ | Modus Ponens en (2) y (3) |
{: .tabla-razon }

$$\therefore\; I(\text{Josefina})$$

</details>

**Para fijar:** la UI quita el $\forall$ y admite cualquier constante; se elige la que aparece en las otras premisas, para que las reglas de la 1.5 puedan combinarlas.

---

# Parte IV — Instanciación y generalización existencial

*Lectura: unos 8 minutos.*

Con $\exists$ la bajada pide más cuidado: se sabe que algo existe, pero no cuál es.

> **Definición — instanciación existencial (EI).** De $\exists x\ P(x)$ se puede escribir $P(c)$ para una **constante nueva** $c$: una que no aparece en las premisas, ni en la conclusión, ni en un paso anterior. La EI le da un nombre al objeto que existe; de $c$ solo se sabe que cumple $P$, no cuál es. Por eso no puede reutilizar un nombre ya usado: mezclaría, sin querer, lo que se sabe del objeto anterior con lo que se sabe del nuevo.
{: .important }

Con el universo de todos los estudiantes y $N(x)$: *"x sacó 5.0 en el curso"*, de *"Hay alguien que sacó 5.0 en el curso"* se sigue que una constante nueva, $a$, lo sacó; $a$ nombra a ese alguien, cuya identidad no conocemos:

$$\begin{aligned}&\exists x\ N(x) &&\text{Hay alguien que sacó 5.0}\\ \hline &\therefore N(a) &&\text{Llamemos } a \text{ a ese alguien}\end{aligned}$$

> **Definición — generalización existencial (EG).** De $P(c)$ se puede escribir $\exists x\ P(x)$, **sin restricción**: si un objeto $c$ del dominio cumple la propiedad, existe al menos uno que la cumple. $c$ puede venir de una premisa o de una EI.
{: .important }

Con el mismo universo y el mismo predicado, si Bart sacó 5.0, al menos un estudiante sacó 5.0:

$$\begin{aligned}&N(\text{Bart}) &&\text{Bart sacó 5.0}\\ \hline &\therefore \exists x\ N(x) &&\text{Al menos un estudiante sacó 5.0}\end{aligned}$$

**Ejemplo resuelto (modelado) — el estudiante, el libro y el examen.** Demuestre que las premisas *"Un estudiante de este grupo no ha leído el libro"* y *"Todos en este grupo aprobaron el primer examen"* implican la conclusión *"Alguien que aprobó el primer examen no ha leído el libro"*.

**Paso 1 — Universo y predicados.** Universo: todos los estudiantes. $C(x)$: *"x está en este grupo"*; $L(x)$: *"x leyó el libro"*; $A(x)$: *"x aprobó el primer examen"*.

**Paso 2 — Traducir.** La premisa (a) y la conclusión son formas O; la (b) es una forma A.

| # | Enunciado | Fórmula |
|:---:|:---|:---|
| (a) | Un estudiante de este grupo no ha leído el libro | $\exists x\ \bigl(C(x)\land\neg L(x)\bigr)$ |
| (b) | Todos en este grupo aprobaron el primer examen | $\forall x\ \bigl(C(x)\rightarrow A(x)\bigr)$ |
| Conclusión | Alguien que aprobó el primer examen no ha leído el libro | $\exists x\ \bigl(A(x)\land\neg L(x)\bigr)$ |

**Paso 3 — Demostrar.** La premisa (a) es existencial: la primera instanciación conviene que sea la EI, porque exige una constante nueva; la UI admite cualquiera, y puede usar después la misma $a$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\exists x\ \bigl(C(x)\land\neg L(x)\bigr)$ | Premisa (a) |
| 2 | $C(a)\land\neg L(a)$ | EI en (1), con $a$ nueva |
| 3 | $C(a)$ | Simplificación en (2) |
| 4 | $\forall x\ \bigl(C(x)\rightarrow A(x)\bigr)$ | Premisa (b) |
| 5 | $C(a)\rightarrow A(a)$ | UI en (4), con $x=a$ |
| 6 | $A(a)$ | Modus Ponens en (3) y (5) |
| 7 | $\neg L(a)$ | Simplificación en (2) |
| 8 | $A(a)\land\neg L(a)$ | Conjunción en (6) y (7) |
| 9 | $\exists x\ \bigl(A(x)\land\neg L(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(A(x)\land\neg L(x)\bigr)$$

Es el procedimiento completo de la Estrategia: instanciar (pasos 2 y 5), aplicar reglas proposicionales (pasos 3, 6, 7 y 8) y generalizar (paso 9).

*Compruebe su comprensión.* En el paso 9, ¿por qué se puede usar la EG con $a$, si $a$ salió de una EI?

<details markdown="1">
<summary>Ver la respuesta</summary>

Porque la conclusión buscada (la fila «Conclusión» de la traducción) es existencial, y la EG no tiene restricción: basta que $a$ sea un objeto del dominio que cumple $A(x)\land\neg L(x)$, y los pasos 6 y 7 lo muestran. Que $a$ haya salido de una EI no le importa a la EG; a la UG sí le importaría (Parte V).

</details>

**Ejemplo resuelto (modelado) — Nueva Jersey y el océano.** *"Toda persona en Nueva Jersey vive a menos de 50 millas del océano. Alguien en Nueva Jersey nunca ha visto el océano."* Por lo tanto, *"alguien que vive a menos de 50 millas del océano nunca ha visto el océano"*.

**Traducción.** Universo: las personas. $N(x)$: *"x es de Nueva Jersey"*; $O(x)$: *"x vive a menos de 50 millas del océano"*; $V(x)$: *"x ha visto el océano"*; «nunca ha visto el océano» es $\neg V(x)$. Premisas: (a) $\forall x\ \bigl(N(x)\rightarrow O(x)\bigr)$, una forma A; (b) $\exists x\ \bigl(N(x)\land\neg V(x)\bigr)$, una forma O. Conclusión: $\exists x\ \bigl(O(x)\land\neg V(x)\bigr)$, otra forma O.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(N(x)\rightarrow O(x)\bigr)$ | Premisa (a) |
| 2 | $\exists x\ \bigl(N(x)\land\neg V(x)\bigr)$ | Premisa (b) |
| 3 | $N(c)\land\neg V(c)$ | EI en (2), con $c$ nueva |
| 4 | $N(c)\rightarrow O(c)$ | UI en (1), con $x=c$ |
| 5 | $N(c)$ | Simplificación en (3) |
| 6 | $\neg V(c)$ | Simplificación en (3) |
| 7 | $O(c)$ | Modus Ponens en (4) y (5) |
| 8 | $O(c)\land\neg V(c)$ | Conjunción en (7) y (6) |
| 9 | $\exists x\ \bigl(O(x)\land\neg V(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(O(x)\land\neg V(x)\bigr)$$

**Qué conviene observar.** Antes de demostrar, verifique que cada predicado diga lo que dice la frase. «Vive a menos de 50 millas del océano» es $O(x)$, no $N(x)$: una conclusión escrita con $N(x)$ diría «alguien de Nueva Jersey nunca ha visto el océano», que es la premisa (b) repetida.

> **Error común — EI con una constante ya usada.** Hacer primero la UI con $c$ y después la EI con la misma $c$:
>
> $$\begin{aligned}&3.\ \ N(c)\rightarrow O(c) &&\text{UI en (1), con } x=c\\ &4.\ \ N(c)\land\neg V(c) &&\text{«EI» en (2)}\end{aligned}$$
>
> El paso 4 es inválido: $c$ ya apareció en el paso 3, así que no es nueva. La premisa (b) solo garantiza que *existe alguien* de Nueva Jersey que nunca ha visto el océano, no que ese alguien sea el $c$ que ya se estaba usando. La conclusión sí se sigue de las premisas (la tabla de arriba lo demuestra), pero esa demostración no lo prueba.
>
> **Regla de oro.** Antes de escribir «EI» como razón, pregúntese: ¿esta constante ya apareció? Si apareció, la EI no puede usarla. Por eso, cuando una premisa con $\exists$ y otra con $\forall$ deben hablar del mismo objeto, la EI va primero.
{: .warning }

<details markdown="1">
<summary>Otro ejemplo resuelto: las ballenas y la contaminación del océano</summary>

**Ejemplo resuelto (modelado) — las ballenas y la contaminación del océano.** *"Alguien en este grupo disfruta observar ballenas; toda persona que disfruta observar ballenas se preocupa por la contaminación del océano."* Por lo tanto, *"hay una persona en este grupo que se preocupa por la contaminación del océano"*. Universo: las personas. $C(x)$: *"x es una persona de este grupo"*; $B(x)$: *"x disfruta observar ballenas"*; $O(x)$: *"x se preocupa por la contaminación del océano"*. Premisas: (a) $\exists x\ \bigl(C(x)\land B(x)\bigr)$ y (b) $\forall x\ \bigl(B(x)\rightarrow O(x)\bigr)$; conclusión: $\exists x\ \bigl(C(x)\land O(x)\bigr)$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\exists x\ \bigl(C(x)\land B(x)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \bigl(B(x)\rightarrow O(x)\bigr)$ | Premisa (b) |
| 3 | $C(a)\land B(a)$ | EI en (1), con $a$ nueva |
| 4 | $B(a)\rightarrow O(a)$ | UI en (2), con $x=a$ |
| 5 | $C(a)$ | Simplificación en (3) |
| 6 | $B(a)$ | Simplificación en (3) |
| 7 | $O(a)$ | Modus Ponens en (4) y (6) |
| 8 | $C(a)\land O(a)$ | Conjunción en (5) y (7) |
| 9 | $\exists x\ \bigl(C(x)\land O(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(C(x)\land O(x)\bigr)$$

**Qué conviene observar.** El orden de las partes importa según el conectivo. En una **conjunción** no importa: $C(a)\land B(a)\equiv B(a)\land C(a)$, por Conmutatividad. En una **implicación** sí: $B(x)\rightarrow O(x)$ («si disfruta observar ballenas, se preocupa por el océano») no dice lo mismo que $O(x)\rightarrow B(x)$. Por eso conviene escribir cada premisa por separado antes de combinarlas.

</details>

**Su turno.** La [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte VII, tradujo el argumento de los leones de Lewis Carroll: (a) $\forall x\ (L(x)\rightarrow F(x))$, *"Todos los leones son feroces"*; (b) $\exists x\ (L(x)\land\neg C(x))$, *"Algunos leones no toman café"*; conclusión: $\exists x\ (F(x)\land\neg C(x))$, *"Algunas criaturas feroces no toman café"*. Demuéstrelo.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(L(x)\rightarrow F(x)\bigr)$ | Premisa (a) |
| 2 | $\exists x\ \bigl(L(x)\land\neg C(x)\bigr)$ | Premisa (b) |
| 3 | $L(a)\land\neg C(a)$ | EI en (2), con $a$ nueva |
| 4 | $L(a)\rightarrow F(a)$ | UI en (1), con $x=a$ |
| 5 | $L(a)$ | Simplificación en (3) |
| 6 | $\neg C(a)$ | Simplificación en (3) |
| 7 | $F(a)$ | Modus Ponens en (4) y (5) |
| 8 | $F(a)\land\neg C(a)$ | Conjunción en (7) y (6) |
| 9 | $\exists x\ \bigl(F(x)\land\neg C(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(F(x)\land\neg C(x)\bigr)$$

Es el mismo patrón de Nueva Jersey: la EI primero, la UI en el mismo testigo y la EG al final.

</details>

**Para fijar:** la EI exige una constante nueva y por eso va primero; la UI se hace después, con esa misma constante; la EG cierra sin restricción.

---

# Parte V — Generalización universal

*Lectura: unos 6 minutos.*

Falta la regla más delicada: subir de un caso particular a todos.

> **Definición — generalización universal (UG).** De $P(c)$ se puede escribir $\forall x\ P(x)$, cambiando $c$ por $x$ en todas sus apariciones, solo si $c$ es un **individuo arbitrario**: no aparece en ninguna premisa ni en ninguna fila que salió de una EI, así que la demostración de $P(c)$ usó de $c$ solo lo que vale para todos. Es lo que hace una demostración que empieza «sea $x$ un elemento cualquiera de…». Cuando la condición se enuncia como «la variable $x$ debe ser arbitraria», se refiere al individuo $c$ con el que se hizo la demostración.
{: .important }

Esta regla se usa a menudo sin nombrarla: cada vez que un libro demuestra algo «para un $n$ cualquiera» y concluye que vale para todo $n$, está aplicando la UG.

**Ejemplo resuelto (justificación) — una generalización válida.** En el sistema de pedidos, con el universo de los pedidos del sistema, $validado(x)$: *"x pasó la validación"*, $despachable(x)$: *"x se puede despachar"* y $registrado(x)$: *"x queda registrado en la bitácora"*, demuestre que de (a) $\forall x\ \bigl(validado(x)\rightarrow despachable(x)\bigr)$ y (b) $\forall x\ \bigl(despachable(x)\rightarrow registrado(x)\bigr)$ se sigue $\forall x\ \bigl(validado(x)\rightarrow registrado(x)\bigr)$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(validado(x)\rightarrow despachable(x)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \bigl(despachable(x)\rightarrow registrado(x)\bigr)$ | Premisa (b) |
| 3 | $validado(c)\rightarrow despachable(c)$ | UI en (1), con $x=c$ |
| 4 | $despachable(c)\rightarrow registrado(c)$ | UI en (2), con $x=c$ |
| 5 | $validado(c)\rightarrow registrado(c)$ | Silogismo hipotético en (3) y (4) |
| 6 | $\forall x\ \bigl(validado(x)\rightarrow registrado(x)\bigr)$ | UG en (5) |
{: .tabla-razon }

$$\therefore\; \forall x\ \bigl(validado(x)\rightarrow registrado(x)\bigr)$$

¿Por qué el paso 6 es válido? La constante $c$ no aparece en ninguna premisa ni en una fila que salió de una EI: se introdujo con la UI, que admite cualquier constante, y todo lo que la demostración usó de $c$ (los pasos 3 a 5) vale para cualquier pedido. $c$ es un individuo arbitrario.

**Aquí es exactamente donde Beto se equivoca.** Sus constantes $p_1,\dots,p_{15}$ no son arbitrarias: son quince objetos específicos, elegidos de antemano por el equipo como muestra de prueba. De $\text{válido}(p_1),\dots,$ $\text{válido}(p_{15})$ no se puede aplicar la UG para concluir $\forall x\ \text{válido}(x)$: eso exigiría demostrar la propiedad para un pedido cualquiera, sin usar ningún dato de $p_1,\dots,p_{15}$. Quince instancias particulares, sin importar cuántas más se agreguen, siguen siendo instancias particulares, y menos aún alcanzan cuando el universo de «todos los pedidos que el sistema podría recibir» ni siquiera es una lista cerrada que se pueda agotar probando. La situación sería distinta si el dominio fuera finito y se probaran **todos** sus elementos, uno por uno: en un dominio finito, $\forall$ es una conjunción de todos los casos ([2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte III), y recorrerlos todos sí es una verificación exhaustiva. Lo que falla es dar por probado un dominio abierto con una muestra de él.

> **Error común — UG sobre una constante que no es arbitraria.** Tres casos que se ven parecidos:
>
> - **Una constante nombrada en una premisa.** De $mortal(\text{Sócrates})$ (Parte III) se sigue $\exists x\ mortal(x)$ por EG, pero **no** $\forall x\ mortal(x)$: Sócrates viene de una premisa sobre él.
> - **El testigo de una EI.** En el ejemplo del libro (Parte IV), $a$ salió de una EI: es un estudiante concreto, aunque no se sepa cuál. Por eso esa demostración termina con EG y no con UG.
> - **Una muestra.** Los 15 lotes de Beto son casos elegidos, no un individuo arbitrario.
>
> **Regla de oro.** Antes de escribir «UG» como razón, pregúntese: ¿esta constante aparece en una premisa o en una fila que salió de una EI? Si la respuesta es sí, solo puede cerrar con EG.
{: .warning }

> **Duda frecuente — ¿al generalizar, la constante vuelve a ser variable?** Sí: se quita la constante y la expresión vuelve a tener la variable con su cuantificador. Con la EG eso vale siempre; con la UG, solo si la constante es un individuo arbitrario.
{: .note }

*Antes de continuar, pregúntese:* ¿por qué la UG exige que $c$ sea arbitrario, pero la EG no?

<details markdown="1">
<summary>Ver la respuesta</summary>

Porque afirman cosas muy distintas. La UG quiere concluir que *todos* cumplen la propiedad: si $c$ tuviera algo especial (haber sido nombrado, elegido o probado), la conclusión «para todos» quedaría sin justificar más allá de ese caso. La EG solo quiere concluir que *existe al menos uno*: si un objeto del dominio cumple la propiedad, eso ya alcanza, sin necesidad de que sea «cualquiera».

</details>

**Su turno.** Con el universo de los servidores de la empresa, $expuesto(x)$: *"x tiene un puerto expuesto"* y $alerta(x)$: *"x generó una alerta"*, demuestre que de (a) $\forall x\ \bigl(expuesto(x)\rightarrow alerta(x)\bigr)$, *"todo servidor con un puerto expuesto genera una alerta"*, y (b) $\forall x\ \neg alerta(x)$, *"ningún servidor generó una alerta"*, se sigue $\forall x\ \neg expuesto(x)$. Diga por qué la UG del final es válida.

<details markdown="1">
<summary>Ver la respuesta</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(expuesto(x)\rightarrow alerta(x)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \neg alerta(x)$ | Premisa (b) |
| 3 | $expuesto(c)\rightarrow alerta(c)$ | UI en (1), con $x=c$ |
| 4 | $\neg alerta(c)$ | UI en (2), con $x=c$ |
| 5 | $\neg expuesto(c)$ | Modus Tollens en (3) y (4) |
| 6 | $\forall x\ \neg expuesto(x)$ | UG en (5) |
{: .tabla-razon }

$$\therefore\; \forall x\ \neg expuesto(x)$$

La UG es válida porque $c$ no aparece en ninguna premisa ni en una fila que salió de una EI: llegó por la UI, y los pasos 3 a 5 valen para cualquier servidor.

</details>

**Para fijar:** la UG solo generaliza un individuo arbitrario; una constante nombrada, el testigo de una EI o una muestra de casos cierran con EG, nunca con UG.

---

# Parte VI — Demostraciones más largas

*Lectura: unos 8 minutos.*

Con las cuatro reglas y las de la 1.5 se pueden armar cadenas más largas. En los tres ejemplos de esta Parte las premisas ya vienen en fórmulas, así que no hay que traducir: el trabajo está en elegir la constante, el orden y la regla de cada paso.

**Ejemplo resuelto (cálculo) — par e impar.** Universo: los enteros, $\mathbb{Z}$, con $par(x)$: *"x es par"* e $impar(x)$: *"x es impar"*. Premisas: (a) *"Para cada x, si x es par, entonces x + 4 es par"*; (b) *"Para cada x, si x es par, entonces x no es impar"*; (c) *"2 es par"*. Conclusión: *"2 + 4 no es impar"*.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(par(x)\rightarrow par(x+4)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \bigl(par(x)\rightarrow\neg impar(x)\bigr)$ | Premisa (b) |
| 3 | $par(2)$ | Premisa (c) |
| 4 | $par(2)\rightarrow par(2+4)$ | UI en (1), con $x=2$ |
| 5 | $par(2+4)\rightarrow\neg impar(2+4)$ | UI en (2), con $x=2+4$ |
| 6 | $par(2+4)$ | Modus Ponens en (3) y (4) |
| 7 | $\neg impar(2+4)$ | Modus Ponens en (5) y (6) |
{: .tabla-razon }

$$\therefore\; \neg impar(2+4)$$

Las dos premisas universales se instancian con constantes **distintas**: la (a) con $x=2$, para usarla con la premisa (c), y la (b) con $x=2+4$, para usarla con el paso 6. La UI admite cualquier constante, así que se elige la que permite encadenar los Modus Ponens.

> **Error común — demostrar con premisas que se contradicen.** Si la premisa (b) se escribiera mal, *"si x es par, entonces x no es **par**"*, junto con (c) daría $par(2)$ y $\neg par(2)$ a la vez. De premisas que se contradicen se deduce **cualquier** conclusión: por Adición, de $par(2)$ sale $par(2)\lor S$ para cualquier fórmula $S$, y por Eliminación con $\neg par(2)$ sale $S$. Así se «demostraría» $\neg impar(2+4)$ y también su negación; por eso una demostración con esas premisas no prueba nada.
>
> **Regla de oro.** Antes de demostrar, lea las premisas en lenguaje natural y pregúntese si pueden ser verdaderas a la vez (el paso 0 de la Estrategia). Si una contradice a otra, el problema está en el enunciado, no en la demostración.
{: .warning }

**Ejemplo resuelto (cálculo) — las desigualdades.** Universo: los números reales. Premisas:

$$\begin{aligned}
&(a)\ \ \forall x\ \bigl((x<4)\land(4<5)\rightarrow x<5\bigr)\\
&(b)\ \ \forall z\ \bigl((-4<-z)\leftrightarrow(z<4)\bigr)\\
&(c)\ \ 4<5 \qquad (d)\ \ -4<-3
\end{aligned}$$

Conclusión: $3<5$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl((x<4)\land(4<5)\rightarrow x<5\bigr)$ | Premisa (a) |
| 2 | $\forall z\ \bigl((-4<-z)\leftrightarrow(z<4)\bigr)$ | Premisa (b) |
| 3 | $4<5$ | Premisa (c) |
| 4 | $-4<-3$ | Premisa (d) |
| 5 | $(3<4)\land(4<5)\rightarrow 3<5$ | UI en (1), con $x=3$ |
| 6 | $(-4<-3)\leftrightarrow(3<4)$ | UI en (2), con $z=3$ |
| 7 | $\bigl((-4<-3)\rightarrow(3<4)\bigr)\land$ $\bigl((3<4)\rightarrow(-4<-3)\bigr)$ | Equivalencia del bicondicional en (6) |
| 8 | $(-4<-3)\rightarrow(3<4)$ | Simplificación en (7) |
| 9 | $3<4$ | Modus Ponens en (4) y (8) |
| 10 | $(3<4)\land(4<5)$ | Conjunción en (9) y (3) |
| 11 | $3<5$ | Modus Ponens en (5) y (10) |
{: .tabla-razon }

$$\therefore\; 3<5$$

Ningún paso usa un dato aritmético que no esté en las premisas: $3<4$ sale de la premisa (d) y del bicondicional (pasos 6 a 9). Lo nuevo es el paso 7, con la Equivalencia del bicondicional.

> **Duda frecuente — ¿por qué se aplica la equivalencia del bicondicional?** Porque ninguna regla de inferencia usa un $\leftrightarrow$ directamente. La doble implicación equivale a la conjunción de dos implicaciones simples, $(P\rightarrow Q)\land(Q\rightarrow P)$; con la Simplificación se extrae la que sirve, y con ella ya funciona el Modus Ponens.
{: .note }

**Ejemplo resuelto (cálculo) — resolución y adición.** Premisas: (a) $\forall x\ \bigl(R(x)\lor Z(x)\bigr)$; (b) $\forall x\ \bigl(\neg T(x)\rightarrow\neg R(x)\bigr)$; (c) $\exists x\ \bigl(\neg Z(x)\lor Q(x)\bigr)$. Conclusión: $\exists x\ \bigl(T(x)\lor Q(x)\lor M(x)\bigr)$. La única premisa existencial es la (c): ella da el testigo, con una constante nueva $b$, y las universales se instancian después en ese mismo $b$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(R(x)\lor Z(x)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \bigl(\neg T(x)\rightarrow\neg R(x)\bigr)$ | Premisa (b) |
| 3 | $\exists x\ \bigl(\neg Z(x)\lor Q(x)\bigr)$ | Premisa (c) |
| 4 | $\neg Z(b)\lor Q(b)$ | EI en (3), con $b$ nueva |
| 5 | $R(b)\lor Z(b)$ | UI en (1), con $x=b$ |
| 6 | $\neg T(b)\rightarrow\neg R(b)$ | UI en (2), con $x=b$ |
| 7 | $\neg(\neg T(b))\lor\neg R(b)$ | Implicación en (6) |
| 8 | $T(b)\lor\neg R(b)$ | Doble negación en (7) |
| 9 | $R(b)\lor Q(b)$ | Resolución en (5) y (4) |
| 10 | $T(b)\lor Q(b)$ | Resolución en (8) y (9) |
| 11 | $T(b)\lor Q(b)\lor M(b)$ | Adición en (10) |
| 12 | $\exists x\ \bigl(T(x)\lor Q(x)\lor M(x)\bigr)$ | EG en (11) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(T(x)\lor Q(x)\lor M(x)\bigr)$$

En el paso 9 la fórmula que se cancela es $Z(b)$: aparece negada en (4) y afirmada en (5). En el paso 10 es $R(b)$: negada en (8) y afirmada en (9).

<details markdown="1">
<summary>Otra ruta, por el Contrarrecíproco</summary>

Desde el paso 6 también se puede usar el Contrarrecíproco, $P\rightarrow Q\equiv\neg Q\rightarrow\neg P$:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 7' | $\neg(\neg R(b))\rightarrow\neg(\neg T(b))$ | Contrarrecíproco en (6) |
| 8' | $R(b)\rightarrow\neg(\neg T(b))$ | Doble negación en (7') |
| 9' | $R(b)\rightarrow T(b)$ | Doble negación en (8') |
| 10' | $\neg R(b)\lor T(b)$ | Implicación en (9') |
{: .tabla-razon }

El paso 10' es el paso 8 con los disyuntos en otro orden (la Conmutatividad queda implícita), y desde ahí la demostración sigue igual. Las dos rutas son válidas; esta usa cuatro filas en lugar de dos.

</details>

> **Duda frecuente — ¿está mal la conclusión si $M(x)$ no aparece en las premisas?** No. Una vez obtenida $T(b)\lor Q(b)$, la regla de Adición ($p\ \therefore\ p\lor q$) permite agregar $M(b)$ como disyunto: una proposición verdadera sigue siendo verdadera al agregarle cualquier disyunto.
{: .note }

**Su turno.** Complete la razón de los pasos 3, 5, 7 y 8. Premisas: (a) $\forall x\ \bigl(P(x)\leftrightarrow Q(x)\bigr)$ y (b) $\exists x\ \neg Q(x)$. Conclusión: $\exists x\ \neg P(x)$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(P(x)\leftrightarrow Q(x)\bigr)$ | Premisa (a) |
| 2 | $\exists x\ \neg Q(x)$ | Premisa (b) |
| 3 | $\neg Q(a)$ | ? |
| 4 | $P(a)\leftrightarrow Q(a)$ | UI en (1), con $x=a$ |
| 5 | $\bigl(P(a)\rightarrow Q(a)\bigr)\land\bigl(Q(a)\rightarrow P(a)\bigr)$ | ? |
| 6 | $P(a)\rightarrow Q(a)$ | Simplificación en (5) |
| 7 | $\neg P(a)$ | ? |
| 8 | $\exists x\ \neg P(x)$ | ? |
{: .tabla-razon }

<details markdown="1">
<summary>Ver la respuesta</summary>

- Paso 3: EI en (2), con $a$ nueva. Va antes que la UI del paso 4, que usa la misma $a$.
- Paso 5: Equivalencia del bicondicional en (4).
- Paso 7: Modus Tollens en (6) y (3).
- Paso 8: EG en (7).

</details>

**Para fijar:** en una demostración larga, la EI va primero, cada UI usa la constante que encadena las reglas, la Doble negación va en su propia fila y la Adición agrega lo que pide la conclusión.

---

# 🗂️ Expediente Depuración — El lote que «pasó todos los tests»

*Este bloque aplica —no explica— los conceptos ya vistos.*

Volvamos al equipo. Universo $U_{pedido}$: todos los pedidos que puede recibir el sistema. Predicado $válido(x)$: *"x tiene un estado válido"*.

Beto probó los 15 lotes de prueba, con los pedidos $p_1,\dots,p_{15}$, y todos pasaron. En símbolos, lo único que eso le da, uno a la vez, es:

$$válido(p_1),\ válido(p_2),\ \dots,\ válido(p_{15})$$

Carla señala lo que ya se vio en la Parte V: cada uno de esos quince es una instancia **particular**, con $p_1,\dots,p_{15}$ elegidos de antemano por el equipo, no arbitrarios. Ninguna cantidad de instancias particulares produce $\forall x\ válido(x)$ por generalización universal: esa regla exige un individuo arbitrario.

**El argumento de Diego.** Diego propone la única vía legítima para demostrar $\forall x\ válido(x)$: tomar un pedido **arbitrario** $c$, sin suponer nada de él, ni siquiera que esté en la lista de prueba, y argumentar desde la estructura del código: *"la función de validación revisa que el campo `estado` esté en el conjunto fijo `{pendiente, enviado, entregado, cancelado}`; y todo constructor de la clase `Pedido` del sistema asigna necesariamente uno de esos cuatro valores al crear el objeto."* Ese argumento trata a $c$ como arbitrario desde el principio: nunca usa un valor de la lista de prueba, así que autoriza la UG:

$$válido(c)\ \text{para un}\ c\ \text{arbitrario} \quad\therefore\quad \forall x\ válido(x)$$

Ana, mientras tanto, revisa un reporte de producción de la versión anterior, la que corría antes del cambio de Beto: *"existe al menos un pedido activo con estado inválido"*, es decir, $\exists x\ \bigl(activo(x)\land\neg válido(x)\bigr)$. Con la versión vieja, ese reporte basta para saber que $\forall x\ válido(x)$ era falsa: un solo pedido inválido la refuta, por el método del contraejemplo de la [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte II. Para razonar sobre ese pedido sin saber todavía cuál es, Ana aplica la EI: le da un nombre nuevo, $q$, y trabaja con $activo(q)\land\neg válido(q)$ sin suponer de qué pedido se trata. Cuando el registro le muestra cuál es, el `#4821`, eso ya no es EI: es un dato, y ahora sí puede examinar ese pedido en particular. Un reporte de falla suele dar eso: un testigo de un $\exists$ que hay que investigar, no una propiedad universal.

> **Conexión con computación — una muestra frente a un argumento.** El error de Beto tiene una versión exacta en código. `all(...)` sobre los 15 lotes es una conjunción de instancias particulares; un reporte fuera de la muestra puede tener un estado inválido; y el constructor de Diego garantiza el estado de **cualquier** pedido que cree, sin recorrer ninguna lista:
>
> ```python
> ESTADOS_VALIDOS = ("pendiente", "enviado", "entregado", "cancelado")
>
> def es_valido(pedido):
>     return pedido["estado"] in ESTADOS_VALIDOS
>
> # 1. Los 15 lotes de prueba de Beto pasan (instancias particulares)
> lotes_prueba = [{"id": i, "estado": ESTADOS_VALIDOS[i % 4]} for i in range(1, 16)]
> assert len(lotes_prueba) == 15
> assert all(es_valido(p) for p in lotes_prueba)
>
> # 2. Fuera de la muestra puede haber un pedido invalido (el reporte de Ana)
> reporte = {"id": 4821, "estado": "en_espera"}
> assert not es_valido(reporte)
> assert any(not es_valido(p) for p in lotes_prueba + [reporte])
>
> # 3. El constructor de Diego: todo pedido que crea tiene estado valido
> def crear_pedido(id_pedido, estado):
>     if estado not in ESTADOS_VALIDOS:
>         raise ValueError("estado invalido")
>     return {"id": id_pedido, "estado": estado}
>
> assert all(es_valido(crear_pedido(i, e)) for i, e in enumerate(ESTADOS_VALIDOS))
> print("todo PASA")
> ```
>
> El último `assert` solo prueba los cuatro estados: la demostración de Diego no está en él, sino en que el constructor rechaza cualquier otro valor, para un pedido arbitrario. La analogía entre `all` y $\forall$ es literal solo cuando el universo es finito y se puede recorrer, como los quince lotes; «todos los pedidos que el sistema podría recibir» no es una lista que se pueda recorrer, y ahí el $\forall$ se decide con un argumento, no ejecutando código.
{: .tip }

## Veredicto — El equipo cierra el caso

Diego resume la lección en el canal del equipo:

> *"Quince tests que pasan te dan quince instancias: ninguna cantidad de instancias particulares te da un 'para todo' por sí sola. Para eso hace falta un argumento que trate el caso como arbitrario, no una lista de casos conocidos, por larga que sea. Y cuando un test falla, ese sí es un testigo existencial legítimo: úsenlo para investigar el caso concreto, no para generalizar."*

Beto no sube el cambio esa tarde. En su lugar, reescribe la validación como una propiedad que puede argumentarse para un pedido arbitrario a partir de la definición del constructor, y deja los quince tests como una red de seguridad adicional, no como la demostración. Queda una nota en el expediente: el argumento de Diego cubre el estado con el que se crea cada pedido; si algún día el código cambiara `estado` después de crearlo, habría que demostrar también que ese cambio lo deja dentro del conjunto.

Con esto, el módulo 2 cierra con el repertorio completo de traducción, evaluación y demostración para la lógica de predicados. La frase de Diego usó una palabra que hasta ahora se dio por sabida: **conjunto**. El módulo 3 empieza justo ahí: [Conjuntos: noción y representación]({{ '/lessons/mod3/clase10/' | relative_url }}) la convierte en un objeto matemático con reglas propias, y los predicados y cuantificadores de este módulo son el lenguaje con el que se describen y se comparan los conjuntos.

---

## Errores frecuentes — repaso rápido

| Error | Dónde se explica | Por qué está mal |
|:---|:---|:---|
| Usar $\land$ con $\forall$, o $\rightarrow$ con $\exists$, al traducir «todos» o «algún» | Parte I | Invierte el emparejamiento de las formas: cambia el significado |
| Usar en la EI una constante que ya apareció (por ejemplo, la UI primero con $a$ y luego la EI con la misma $a$) | Parte IV | La EI exige una constante nueva; por eso va primero, y la UI se hace después en ese testigo |
| Exigir que la constante de la EG sea arbitraria | Partes IV y V | La EG no tiene restricción: basta un objeto del dominio que cumpla la propiedad |
| Aplicar la UG sobre una constante nombrada, el testigo de una EI o una muestra de casos | Parte V | La UG exige un individuo arbitrario; con esas constantes solo se puede cerrar con EG |
| Descartar dos disyuntos con una sola Eliminación | Parte III | La Eliminación descarta un disyunto por cada negación; con tres disyuntos hace falta aplicarla dos veces |
| Demostrar con premisas que se contradicen | Parte VI | De ellas se deduce cualquier conclusión, también la contraria: la demostración no prueba nada |

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Formas A, E, I, O | Al traducir «todos», «ningún», «algún» | A: $\forall x(S(x)\rightarrow P(x))$ · E: $\forall x(S(x)\rightarrow\neg P(x))$ · I: $\exists x(S(x)\land P(x))$ · O: $\exists x(S(x)\land\neg P(x))$ |
| Instanciación universal (UI) | Para usar una premisa universal con un objeto | $\forall x\ P(x)\ \therefore\ P(c)$, con cualquier constante $c$ |
| Instanciación existencial (EI) | Para usar una premisa existencial | $\exists x\ P(x)\ \therefore\ P(c)$, con $c$ constante nueva: no aparece en las premisas, la conclusión ni un paso anterior |
| Generalización existencial (EG) | Para cerrar con una conclusión existencial | $P(c)\ \therefore\ \exists x\ P(x)$, sin restricción: $c$ es cualquier objeto del dominio que cumple $P$ |
| Generalización universal (UG) | Para cerrar con una conclusión universal | $P(c)\ \therefore\ \forall x\ P(x)$, solo si $c$ es un individuo arbitrario: no aparece en ninguna premisa ni en ninguna fila que salió de una EI |
| El orden | Cuando una premisa con $\exists$ y otra con $\forall$ hablan del mismo objeto | EI primero, UI en ese testigo, reglas de la 1.5 y EG si la conclusión es existencial; la UG solo sobre un individuo arbitrario, nunca sobre el testigo de una EI |
| Equivalencia del bicondicional | Para usar una de las dos direcciones de un $\leftrightarrow$ | $P\leftrightarrow Q\equiv(P\rightarrow Q)\land(Q\rightarrow P)$, y después Simplificación |

## Ejercicios propuestos

Van por Partes. La autoevaluación de esta lección está en [Autoevaluación 9 - 2.4 Demostraciones en lógica cuantificacional]({{ '/lessons/mod2/clase9_autoevaluacion/' | relative_url }}). Cada demostración se escribe en la tabla Paso · Afirmación · Razón. La Parte II no tiene ejercicios propuestos: su práctica es el Su turno de la Parte II, y las Partes III a VI la ejercitan regla por regla.

**Parte I — Las herramientas que ya tiene**

**P1.** *(modelado)* Clasifique según su forma (A, E, I u O) y formalice *"Ningún servidor sin certificado SSL puede aceptar conexiones seguras"*, con $servidor(x)$, $tieneSSL(x)$ y $aceptaSeguras(x)$.

**P2.** *(modelado)* Clasifique y formalice *"Algún módulo del sistema no tiene pruebas automatizadas"*, con $modulo(x)$ y $tienePruebas(x)$.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** Forma **E**:

$$\begin{aligned}\forall x\ \Bigl(&\bigl(servidor(x)\land\neg tieneSSL(x)\bigr)\\ &\rightarrow\neg aceptaSeguras(x)\Bigr)\end{aligned}$$

El sujeto $S(x)$ es el compuesto $servidor(x)\land\neg tieneSSL(x)$, «servidor sin SSL», y $P(x)$ es $aceptaSeguras(x)$; el patrón $\forall x\ (S(x)\rightarrow\neg P(x))$ es el mismo.

**P2.** Forma **O**: $\exists x\ \bigl(modulo(x)\land\neg tienePruebas(x)\bigr)$.

</details>

**Parte III — Instanciación universal**

**P3.** *(cálculo)* Universo: las personas de un equipo de desarrollo. De las premisas (a) $\forall x\ \bigl(programador(x)\rightarrow conocePython(x)\bigr)$ y (b) $programador(\text{Marta})$, demuestre $conocePython(\text{Marta})$.

**P4.** *(cálculo)* Universo: los empleados de una empresa. Con $E(x)$: *"x es empleado certificado"* y $D(x)$: *"x puede aprobar despliegues"*, de *"Todo empleado certificado puede aprobar despliegues"* y *"Diego no puede aprobar despliegues"*, demuestre que *"Diego no es un empleado certificado"*. (Ayuda: la regla clave no es Modus Ponens.)

**P10.** *(modelado)* Universo: los microservicios de una plataforma. Formalice *"Todo microservicio con más de 500 líneas necesita revisión de arquitectura"* y *"El microservicio de pagos no necesita revisión de arquitectura"*, y demuestre que *"el microservicio de pagos no tiene más de 500 líneas"*.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P3.**

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(programador(x)\rightarrow conocePython(x)\bigr)$ | Premisa (a) |
| 2 | $programador(\text{Marta})\rightarrow conocePython(\text{Marta})$ | UI en (1), con $x=\text{Marta}$ |
| 3 | $programador(\text{Marta})$ | Premisa (b) |
| 4 | $conocePython(\text{Marta})$ | Modus Ponens en (2) y (3) |
{: .tabla-razon }

$$\therefore\; conocePython(\text{Marta})$$

**P4.** Premisas: (a) $\forall x\ \bigl(E(x)\rightarrow D(x)\bigr)$ y (b) $\neg D(\text{Diego})$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(E(x)\rightarrow D(x)\bigr)$ | Premisa (a) |
| 2 | $E(\text{Diego})\rightarrow D(\text{Diego})$ | UI en (1), con $x=\text{Diego}$ |
| 3 | $\neg D(\text{Diego})$ | Premisa (b) |
| 4 | $\neg E(\text{Diego})$ | Modus Tollens en (2) y (3) |
{: .tabla-razon }

$$\therefore\; \neg E(\text{Diego})$$

**P10.** Con $M(x)$: *"x tiene más de 500 líneas"* y $R(x)$: *"x necesita revisión de arquitectura"*, las premisas son (a) $\forall x\ \bigl(M(x)\rightarrow R(x)\bigr)$ y (b) $\neg R(\text{pagos})$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(M(x)\rightarrow R(x)\bigr)$ | Premisa (a) |
| 2 | $M(\text{pagos})\rightarrow R(\text{pagos})$ | UI en (1), con $x=\text{pagos}$ |
| 3 | $\neg R(\text{pagos})$ | Premisa (b) |
| 4 | $\neg M(\text{pagos})$ | Modus Tollens en (2) y (3) |
{: .tabla-razon }

$$\therefore\; \neg M(\text{pagos})$$

</details>

**Parte IV — Instanciación y generalización existencial**

**P5.** *(modelado)* Universo: los commits de un repositorio. De *"Algún commit de esta semana rompió la compilación"* y *"Todo commit que rompe la compilación genera una alerta automática"*, demuestre que *"algún commit de esta semana generó una alerta automática"*.

**P9.** *(justificación)* Explique, con un ejemplo distinto a los de la lección, por qué dos aplicaciones de la EI sobre la misma premisa $\exists x\ P(x)$ no dan dos testigos *distintos*.

**P11.** *(justificación)* El siguiente argumento es **inválido**. Universo: los servidores de un clúster, con $falla(x)$: *"x reporta una falla de disco"* y $caido(x)$: *"x está caído"*. Diga cuál paso viola la condición de su regla y explique por qué la conclusión no se sigue.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\exists x\ falla(x)$ | Premisa (a) |
| 2 | $\exists x\ caido(x)$ | Premisa (b) |
| 3 | $falla(s)$ | EI en (1) |
| 4 | $caido(s)$ | EI en (2) |
| 5 | $falla(s)\land caido(s)$ | Conjunción en (3) y (4) |
| 6 | $\exists x\ \bigl(falla(x)\land caido(x)\bigr)$ | EG en (5) |
{: .tabla-razon }

**P12.** *(modelado)* Universo: todos los servidores de la empresa. De *"Existe un servidor del clúster con latencia por encima del umbral"* y *"Todo servidor con latencia por encima del umbral es removido del balanceador de carga"*, demuestre que *"existe un servidor del clúster removido del balanceador de carga"*.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P5.** Con $C(x)$: *"x es un commit de esta semana"*, $R(x)$: *"x rompió la compilación"* y $A(x)$: *"x generó una alerta automática"*, las premisas son (a) $\exists x\ \bigl(C(x)\land R(x)\bigr)$ y (b) $\forall x\ \bigl(R(x)\rightarrow A(x)\bigr)$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\exists x\ \bigl(C(x)\land R(x)\bigr)$ | Premisa (a) |
| 2 | $C(a)\land R(a)$ | EI en (1), con $a$ nueva |
| 3 | $\forall x\ \bigl(R(x)\rightarrow A(x)\bigr)$ | Premisa (b) |
| 4 | $R(a)\rightarrow A(a)$ | UI en (3), con $x=a$ |
| 5 | $R(a)$ | Simplificación en (2) |
| 6 | $A(a)$ | Modus Ponens en (4) y (5) |
| 7 | $C(a)$ | Simplificación en (2) |
| 8 | $C(a)\land A(a)$ | Conjunción en (7) y (6) |
| 9 | $\exists x\ \bigl(C(x)\land A(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(C(x)\land A(x)\bigr)$$

**P9.** Cada EI necesita una constante nueva: la primera da $P(a)$ y la segunda, sobre la misma premisa, $P(b)$ con otra constante. Pero nada en $\exists x\ P(x)$ dice que $b$ sea distinto de $a$: los dos nombres pueden referirse al mismo objeto. Por ejemplo, de *"algún sensor está descalibrado"* no se sigue que haya dos sensores descalibrados, aunque se le pongan dos nombres al que existe. Para garantizar dos testigos distintos hace falta una premisa que lo diga, como $\exists x\ \exists y\ \bigl(P(x)\land P(y)\land x\neq y\bigr)$.

**P11.** El paso 4 es inválido: la EI exige una constante nueva, y $s$ ya apareció en el paso 3. La premisa (b) solo dice que algún servidor está caído, no que sea el mismo que reporta la falla. Con una constante nueva, $t$, el paso 4 sería $caido(t)$, y la Conjunción daría $falla(s)\land caido(t)$, que no lleva a la conclusión. La conclusión no se sigue: en un clúster de dos servidores, uno con falla de disco que no está caído y otro caído sin falla de disco, las dos premisas son verdaderas y la conclusión es falsa.

**P12.** Con $C(x)$: *"x es un servidor del clúster"*, $L(x)$: *"x tiene latencia por encima del umbral"* y $R(x)$: *"x es removido del balanceador de carga"*, las premisas son (a) $\exists x\ \bigl(C(x)\land L(x)\bigr)$ y (b) $\forall x\ \bigl(L(x)\rightarrow R(x)\bigr)$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\exists x\ \bigl(C(x)\land L(x)\bigr)$ | Premisa (a) |
| 2 | $C(a)\land L(a)$ | EI en (1), con $a$ nueva |
| 3 | $C(a)$ | Simplificación en (2) |
| 4 | $L(a)$ | Simplificación en (2) |
| 5 | $\forall x\ \bigl(L(x)\rightarrow R(x)\bigr)$ | Premisa (b) |
| 6 | $L(a)\rightarrow R(a)$ | UI en (5), con $x=a$ |
| 7 | $R(a)$ | Modus Ponens en (4) y (6) |
| 8 | $C(a)\land R(a)$ | Conjunción en (3) y (7) |
| 9 | $\exists x\ \bigl(C(x)\land R(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(C(x)\land R(x)\bigr)$$

</details>

**Parte V — Generalización universal**

**P6.** *(justificación)* El siguiente argumento es **inválido**. Diga cuál paso viola la condición de su regla y por qué:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $mayorDeEdad(\text{Camilo})$ | Premisa (a) |
| 2 | $\forall x\ mayorDeEdad(x)$ | UG en (1) |
{: .tabla-razon }

Resuélvalo con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P6.** El paso 2 es inválido. Camilo no es un individuo arbitrario: es una constante nombrada en la premisa (a), y la UG exige una constante que no aparezca en ninguna premisa. De $mayorDeEdad(\text{Camilo})$ solo se puede concluir, por EG, $\exists x\ mayorDeEdad(x)$.

</details>

**Parte VI — Demostraciones más largas**

**P7.** *(cálculo)* Premisas: (a) $\forall x\ \bigl(S(x)\lor T(x)\bigr)$; (b) $\forall x\ \bigl(\neg U(x)\rightarrow\neg S(x)\bigr)$; (c) $\exists x\ \bigl(\neg T(x)\lor W(x)\bigr)$. Conclusión: $\exists x\ \bigl(U(x)\lor W(x)\bigr)$. Complete la tabla: escriba la afirmación de los pasos 7 y 10 y la razón de los pasos 4, 8 y 11.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(S(x)\lor T(x)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \bigl(\neg U(x)\rightarrow\neg S(x)\bigr)$ | Premisa (b) |
| 3 | $\exists x\ \bigl(\neg T(x)\lor W(x)\bigr)$ | Premisa (c) |
| 4 | $\neg T(a)\lor W(a)$ | ? |
| 5 | $S(a)\lor T(a)$ | UI en (1), con $x=a$ |
| 6 | $\neg U(a)\rightarrow\neg S(a)$ | UI en (2), con $x=a$ |
| 7 | ? | Implicación en (6) |
| 8 | $U(a)\lor\neg S(a)$ | ? |
| 9 | $S(a)\lor W(a)$ | Resolución en (5) y (4) |
| 10 | ? | Resolución en (8) y (9) |
| 11 | $\exists x\ \bigl(U(x)\lor W(x)\bigr)$ | ? |
{: .tabla-razon }

**P8.** *(cálculo)* Universo: los números reales. Premisas: (a) $\forall x\ \bigl((x>2)\land(2>1)\rightarrow x>1\bigr)$; (b) $2>1$; (c) $5>2$. Deduzca $5>1$.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P7.** Paso 4: EI en (3), con $a$ nueva (va antes que las dos UI, que usan la misma $a$). Paso 7: $\neg(\neg U(a))\lor\neg S(a)$. Paso 8: Doble negación en (7). Paso 10: $U(a)\lor W(a)$; en el paso 9 se cancela $T(a)$ y en el 10, $S(a)$. Paso 11: EG en (10).

**P8.**

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl((x>2)\land(2>1)\rightarrow x>1\bigr)$ | Premisa (a) |
| 2 | $2>1$ | Premisa (b) |
| 3 | $5>2$ | Premisa (c) |
| 4 | $(5>2)\land(2>1)\rightarrow 5>1$ | UI en (1), con $x=5$ |
| 5 | $(5>2)\land(2>1)$ | Conjunción en (3) y (2) |
| 6 | $5>1$ | Modus Ponens en (4) y (5) |
{: .tabla-razon }

$$\therefore\; 5>1$$

</details>

**Anote su duda para la clase:** ¿en qué demostración le costó más decidir qué constante usar, o si podía generalizar al final?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.6, «Rules of Inference»: la tabla de reglas de inferencia, las reglas para enunciados cuantificados (instanciación y generalización, universal y existencial) y sus ejemplos del curso de informática y del estudiante que no leyó el libro.
- Dijkstra, E. W. (1970). *Notes on Structured Programming* (EWD249). En inglés. De ahí viene la frase de Carla sobre las pruebas de programas.
- Carroll, L. (1896). *Symbolic Logic*. En inglés. Los silogismos con premisas disparatadas, como el de los leones y el del Reto de la autoevaluación.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
