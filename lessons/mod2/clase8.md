---
layout: default
title: 2.3 Cuantificadores anidados
parent: Lógica Cuantificacional
nav_order: 3
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 2.3 Cuantificadores anidados
{: .no_toc }
### Alcance y precedencia, cuantificadores anidados y su orden, traducción, equivalencias cuantificacionales y ambigüedad
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional*

---

## Cerrando el caso anterior

La [2.2 Sobre los cuantificadores]({{ '/lessons/mod2/clase7/' | relative_url }}) dejó el reporte del ingeniero a medias. La pregunta del líder de sincronización quedó respondida, pero el jefe también había preguntado, de pasada:

> *"El gallinero, ¿tiene un técnico común para todos los pollos, o cada pollo tiene el suyo?"*

Y que ese técnico común fuera además uno solo pediría $\exists!$. El ingeniero ya tiene dos fórmulas candidatas y sospecha que no dicen lo mismo:

$$\forall x\ \exists y\ tecnico(y,x) \qquad\text{frente a}\qquad \exists y\ \forall x\ tecnico(y,x)$$

Desde la [2.1 Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }}) sigue pendiente, además, una frase: «Existe un pollo, un tornillo y una batería tales que el tornillo y la batería pertenecen al mismo pollo, y los tres fallan a la vez.» Las dos piden poner un cuantificador dentro de otro. Esta lección construye esa herramienta, y el Expediente del final cierra las dos.

## El caso — un malentendido en la fábrica de microchips

Imagine que visita una fábrica de microchips y el guía le dice: *"Hay una persona que supervisa todos los detalles del proceso de producción."* Esa frase admite, honestamente, dos lecturas muy distintas:

1. **Hay una misma persona** que supervisa cada detalle del proceso.
2. **Para cada detalle** del proceso hay alguien que lo supervisa, y podrían ser personas distintas para detalles distintos.

En una conversación, la salida es preguntar: el guía sabe cuál de las dos quiso decir. En una especificación de software no siempre hay a quién preguntar, y la ambigüedad ha costado caro más de una vez:

- la sonda *Mars Climate Orbiter* (1999) se destruyó al entrar en la atmósfera de Marte: un equipo entregó los datos en unidades inglesas, aunque la especificación exigía unidades métricas, y el equipo que los recibió no verificó que cumplieran la especificación;
- el cohete *Ariane 5* (vuelo 501, 1996) explotó 37 segundos después del lanzamiento: un componente de software del Ariane 4 se reutilizó sin validar sus supuestos, y una conversión de un número de 64 a 16 bits se desbordó;
- el sistema de gestión de Hershey's (1999) falló en plena temporada de Halloween: el cronograma se comprimió de 48 a 30 meses y obligó a poner en marcha tres sistemas a la vez, con pruebas insuficientes.

Ninguno de los tres fue un error de orden de cuantificadores, pero los tres comparten una raíz: un supuesto que nadie dejó explícito (las unidades, el contexto de un componente, lo que se podía entregar a tiempo). El orden de «para todo» y «existe» es uno de los lugares donde la lógica formal obliga a dejar explícito lo que una frase deja abierto, y en esta lección se construyen las herramientas para hacerlo.

---

## Antes de comenzar — lo que ya debería saber

Esta lección continúa directamente las dos anteriores. Antes de seguir, repase:

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Universo y predicado | El conjunto de objetos sobre el que se razona; una propiedad que se vuelve V o F al aplicarse a un objeto | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte II |
| Variable libre y ligada | Ligada, si está dentro del alcance de un cuantificador que la introduce; libre, si no | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte IV |
| Formas A, E, I, O | Al traducir estas formas, $\forall$ va con $\rightarrow$ y $\exists$ va con $\land$ | [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI |
| Cuantificador de unicidad | $\exists!$ pide existencia y unicidad: al menos uno, y no dos | [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte I |
| Dominio no vacío | En un dominio no vacío, un $\forall$ verdadero implica el $\exists$ | [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte II |
| Cuantificadores en un dominio finito | $\forall$ es una conjunción y $\exists$ una disyunción de todos los casos | [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte III |
| Negación de cuantificadores | Se cambia el cuantificador y se niega el interior completo | [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV |
| Jerarquía de los conectivos | Sin paréntesis, $\neg$ va primero, luego $\land$, $\lor$, $\rightarrow$ y $\leftrightarrow$ | [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte IV |

**Al terminar esta lección, usted podrá:**

- **Determinar** el alcance de cada cuantificador de una fórmula, con paréntesis o sin ellos, y **reconocer** las variables que una fórmula mal escrita deja libres.
- **Decidir** el valor de verdad de una fórmula con dos o tres cuantificadores anidados, con un testigo que puede depender de la variable de afuera o con un contraejemplo, y **explicar** por qué cambiar el orden de $\forall$ y $\exists$ puede cambiar el resultado.
- **Traducir** entre la frase y la fórmula con cuantificadores anidados, refinando el modelo con predicados de tipo y condiciones como $x\neq y$, y **distinguir** las ambigüedades sintáctica, de alcance y semántica.
- **Aplicar y justificar** las equivalencias cuantificacionales (distributividad, conmutatividad de cuantificadores del mismo tipo, negación) y **refutar** con un contraejemplo las que no valen.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 17 minutos): el caso anterior y el caso; en la Parte I, el ejemplo del estudiante y el libro y la definición; en la Parte II, la definición, el par de «ama», la tabla de quién sigue a quién, la Figura 1 y el Error común de invertir el orden; en la Parte III, la Estrategia y el ejemplo de refinar el modelo; en la Parte IV, Bart y Milhouse y la tabla de equivalencias; en la Parte V, las tres ambigüedades; en la Parte VI, el inverso; en el Expediente, las tres preguntas, la bitácora y las Preguntas 1 y 2; el Veredicto y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Alcance y precedencia

*Lectura: unos 6 minutos.*

## I.1 Hasta dónde llega un cuantificador

**Ejemplo resuelto (cálculo) — el estudiante y el libro.** Traduzca *"Todos los estudiantes leen al menos un libro"* y diga sobre qué parte de la fórmula actúa cada cuantificador.

**Paso 1 — Análisis.** El universo mezcla personas y cosas, así que hacen falta predicados que digan de qué clase es cada elemento: $estudiante(x)$: *"x es un estudiante"*, $libro(y)$: *"y es un libro"* y $lee(x,y)$: *"x lee y"*.

**Paso 2 — Paráfrasis.** *"Para cada estudiante existe al menos un libro que ese estudiante lee."*

**Paso 3 — Fórmula.** Por fuera queda una forma A (todo estudiante…) y por dentro una forma I (existe un libro que…):

$$\forall x\ \underbrace{\Bigl(estudiante(x) \rightarrow \exists y\ \bigl(libro(y)\land lee(x,y)\bigr)\Bigr)}_{\text{lo que cubre }\forall x}$$

Dentro de ese paréntesis grande hay uno más pequeño:

$$\exists y\ \underbrace{\bigl(libro(y)\land lee(x,y)\bigr)}_{\text{lo que cubre }\exists y}$$

El $\forall x$ actúa sobre todo el paréntesis grande, incluido el $\exists y$ completo; el $\exists y$ actúa solo sobre la conjunción interna. Eso deja claro qué variable pertenece a qué cuantificador.

> **Definición — alcance y precedencia.** El **alcance** de un cuantificador es la parte de la fórmula a la que se aplica. Con paréntesis, es exactamente lo que queda encerrado. Sin paréntesis, rige la **precedencia de los cuantificadores**: $\forall$ y $\exists$ se aplican antes que todos los conectivos, así que el alcance es solo la fórmula más pequeña que sigue al cuantificador (un predicado, una negación como $\neg P(x)$ u otro cuantificador con su alcance, como $\exists y\ P(x,y)$), no todo lo que sigue en la línea.
{: .important }

Es la misma idea de la jerarquía de los conectivos de la [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte IV, donde $\neg$ se aplica antes que $\land$: ahora $\forall$ y $\exists$ se ponen en el primer lugar de la fila. Con esa convención, $\forall x\ P(x)\lor Q(x)$ se lee $\bigl(\forall x\ P(x)\bigr)\lor Q(x)$, y $\forall x\ \exists y\ P(x,y)$ se lee $\forall x\ \bigl(\exists y\ P(x,y)\bigr)$.

**Qué conviene observar.** Es la convención de este curso y del libro de Rosen, pero no la de todos los textos de lógica. Por eso conviene no depender de ella: la Regla de oro del Error común de abajo elimina la duda de quien lee.

> **Error común — un cuantificador seguido de un conectivo, sin paréntesis.**
>
> - $\forall x\ P(x)\lor Q(x)$ se lee $\bigl(\forall x\ P(x)\bigr)\lor Q(x)$: el $\forall x$ solo alcanza a $P(x)$, y la $x$ de $Q(x)$ queda **libre**, sin cuantificador que la ligue. La fórmula está bien escrita, pero no es una proposición cerrada: no tiene un valor de verdad fijo. Si la intención era ligar también esa $x$, la fórmula es $\forall x\ \bigl(P(x)\lor Q(x)\bigr)$, una fórmula distinta (y esta vez sí, una proposición).
> - $\forall x\ P(x)\rightarrow\exists y\ Q(y)$ se lee $\bigl(\forall x\ P(x)\bigr)\rightarrow\exists y\ Q(y)$: una implicación entre dos fórmulas independientes. Si se quería que toda la implicación quedara bajo el $\forall x$, se escribe $\forall x\ \bigl(P(x)\rightarrow\exists y\ Q(y)\bigr)$, que dice otra cosa.
>
> **Regla de oro.** Cuando un cuantificador va seguido de más de un predicado o de un conectivo, **use paréntesis siempre** para dejar explícito hasta dónde llega su alcance. No confíe en la precedencia salvo en el caso más simple: un cuantificador seguido de un solo predicado.
{: .warning }

## I.2 Ocurrencias libres y ligadas, otra vez

La [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte IV, ya distinguió las variables libres de las ligadas; con el alcance definido, la distinción se puede decir con precisión. Una **ocurrencia** de una variable es **ligada** si está dentro del alcance de un cuantificador que la introduce, y **libre** si no. En la fórmula del estudiante y el libro todas las ocurrencias de $x$ y de $y$ son ligadas; en $\forall x\ P(x)\lor Q(x)$, la $x$ de $Q(x)$ es libre, y por eso esa fórmula no es una proposición cerrada.

Sustituir una variable por un objeto concreto solo tiene sentido en sus ocurrencias libres: una ocurrencia ligada ya está hablando «de todos» o «de alguno», no de un objeto en particular. Esa idea es la base de las reglas de inferencia con cuantificadores de la [2.4 Demostraciones en lógica cuantificacional]({{ '/lessons/mod2/clase9/' | relative_url }}); por ahora basta con reconocer a simple vista lo libre y lo ligado.

**Su turno.** *Compruebe su comprensión.* Con $robot(x)$: *"x es un pollo robot"*, $esBateria(y)$: *"y es una batería"* y $compatible(x,y)$: *"la batería y es compatible con el robot x"*, ¿cuál es el alcance de $\forall y$ en la fórmula de abajo? ¿Y el de $\exists x$?

$$\exists x\ \Bigl(robot(x) \land \forall y\ \bigl(esBateria(y)\rightarrow compatible(x,y)\bigr)\Bigr)$$

<details markdown="1">
<summary>Ver la respuesta</summary>

El alcance de $\forall y$ es solo $esBateria(y)\rightarrow compatible(x,y)$: la implicación que encierra el paréntesis que se abre justo después de $\forall y$. El alcance de $\exists x$ es todo el paréntesis grande, desde $robot(x)$ hasta el final. No queda ninguna ocurrencia libre: la $x$ de $compatible(x,y)$ está dentro del alcance de $\exists x$.

</details>

**Para fijar:** con paréntesis, el alcance es lo encerrado; sin ellos, solo la fórmula más pequeña que sigue al cuantificador. Ante la duda, paréntesis.

---

# Parte II — Cuantificadores anidados: el orden importa

*Lectura: unos 7 minutos.*

## II.1 Qué es un cuantificador anidado

En la fórmula del estudiante y el libro, el $\exists y$ quedó dentro del alcance del $\forall x$. Esa situación tiene nombre.

> **Definición — cuantificadores anidados.** Una fórmula tiene **cuantificadores anidados** cuando un cuantificador aparece dentro del alcance de otro, como el $\exists y$ dentro del $\forall x$ del estudiante y el libro. Cuando se mezclan $\forall$ y $\exists$, el orden en que se escriben **no se puede cambiar** en general: cambiarlo puede cambiar el significado.
{: .important }

**Ejemplo resuelto (modelado) — todos aman a alguien, alguien ama a todos.** Con el universo de las personas y $ama(x,y)$: *"x ama a y"*, traduzca las dos frases. Una paráfrasis ayuda a ver qué cuantificador va primero:

| Frase | Paráfrasis | Fórmula |
|:---|:---|:---|
| Todos aman a alguien | Todos **tienen a alguien** a quien aman | $\forall x\ \exists y\ ama(x,y)$ |
| Alguien ama a todos | **Existe alguien** que ama a todos | $\exists x\ \forall y\ ama(x,y)$ |

En la primera, cada $x$ tiene su propio $y$, que puede cambiar de una persona a otra. En la segunda, hay una misma persona $x$ que ama a todas las $y$. Y nada impide, en la primera, que el $y$ elegido sea el propio $x$: una persona que solo se ama a sí misma también la cumple. La Parte III muestra cómo excluir ese caso.

**Ejemplo resuelto (cálculo) — quién sigue a quién.** Sea el universo $U=\lbrace Ana, Beto, Carla\rbrace$ y $sigue(x,y)$: *"x sigue a y en redes sociales"*, con un ciclo: Ana sigue a Beto, Beto sigue a Carla y Carla sigue a Ana. Compare $\forall x\ \exists y\ sigue(x,y)$ con $\exists y\ \forall x\ sigue(x,y)$.

| $x$ | ¿A quién sigue $x$? |
|:---:|:---:|
| Ana | Beto |
| Beto | Carla |
| Carla | Ana |

**Paso 1 — $\forall x\ \exists y\ sigue(x,y)$, «cada persona sigue a alguien».** El testigo puede **depender de quién sea $x$**: Ana sigue a Beto, Beto a Carla y Carla a Ana. Las tres siguen a alguien. **Verdadera.**

**Paso 2 — $\exists y\ \forall x\ sigue(x,y)$, «hay (al menos) una cuenta a la que todos siguen».** Haría falta un mismo $y$ para las tres. A Beto solo lo sigue Ana; a Carla, solo Beto; a Ana, solo Carla. Ningún nombre aparece en las tres filas de la tabla. **Falsa.**

**Conclusión.** Con la misma relación, $\forall x\ \exists y\ sigue(x,y)$ es **verdadera** y $\exists y\ \forall x\ sigue(x,y)$ es **falsa**.

## II.2 Las seis combinaciones con dos variables

Con dos variables y el mismo predicado $ama(x,y)$ hay seis maneras de cuantificar que dicen cosas distintas:

| # | Se lee | Fórmula |
|:---:|:---|:---|
| 1 | Todos aman a todos (mismo tipo: el orden se puede cambiar) | $\forall x\ \forall y\ ama(x,y)$ |
| 2 | Alguien ama a alguien (mismo tipo: el orden se puede cambiar) | $\exists x\ \exists y\ ama(x,y)$ |
| 3 | Todos tienen a alguien a quien aman | $\forall x\ \exists y\ ama(x,y)$ |
| 4 | Hay alguien a quien todos aman | $\exists y\ \forall x\ ama(x,y)$ |
| 5 | Alguien ama a todos | $\exists x\ \forall y\ ama(x,y)$ |
| 6 | Todos tienen a alguien que los ama | $\forall y\ \exists x\ ama(x,y)$ |

Las filas 1 y 2 muestran la **conmutatividad de los cuantificadores del mismo tipo**: $\forall x\ \forall y\ P(x,y)\equiv\forall y\ \forall x\ P(x,y)$ y $\exists x\ \exists y\ P(x,y)\equiv\exists y\ \exists x\ P(x,y)$. Recorrer «primero todos los $x$ y luego todos los $y$» o al revés cubre los mismos pares. Las filas 3 y 4, y también la 5 y la 6, tienen los mismos cuantificadores en distinto orden, y no dicen lo mismo. La Figura 1 compara las filas 3 y 4.

![Dos paneles con las mismas tres personas, Ana, Beto y Carla, en una columna x a la izquierda y otra vez en una columna y a la derecha; una flecha de x hacia y significa que x ama a y. Caso 3, para todo x existe y: Ana ama a Beto, Beto ama a Carla y Carla ama a Ana; de cada persona sale una flecha, y llegan a personas distintas. Caso 4, existe y para todo x: Ana, Beto y Carla aman a Carla; todas las flechas llegan a la misma persona, que está resaltada.]({{ '/assets/images/lessons/mod2/clase8/f1-casos-3-y-4.svg' | relative_url }})

*Figura 1. Los casos 3 y 4 con tres personas. En el 3, de cada $x$ sale una flecha, y las flechas pueden llegar a personas distintas o a la misma; en el 4, todas llegan a la misma persona.*

**Qué conviene observar.**

- Con un universo no vacío, el caso 4 implica el 3 (si todos aman a una misma persona, cada uno tiene a alguien a quien ama) y el 5 implica el 6. Al revés no: el ciclo de Ana, Beto y Carla cumple el 3 y no el 4. Además, el 1 implica todos los demás, y todos implican el 2.
- Las dos lecturas de la fábrica de microchips del caso son los casos 5 y 6: en la lectura 1, una misma persona $x$ supervisa todos los detalles $y$; en la 2, para cada detalle $y$ existe alguien $x$ que lo supervisa.

> **Error común — invertir el orden sin darse cuenta.** Traducir *"cada persona tiene un plato favorito"* como $\exists y\ \forall x\ favorito(x,y)$ dice, en realidad, *"hay (al menos) un plato que es favorito de todos"*: una afirmación mucho más fuerte y probablemente falsa. La traducción correcta es $\forall x\ \exists y\ favorito(x,y)$: cada quien con el suyo, no necesariamente el mismo.
{: .warning }

> **Error común — reutilizar la variable.** En $\forall x\ \exists x\ marca(x,x)$ (una persona $x$ que marca como favorita una página $x$), el segundo cuantificador reutiliza la $x$. Dentro de su alcance, toda $x$ pertenece al $\exists$, no al $\forall$ de afuera: el $\exists$ «sombrea» al $\forall$. La fórmula no queda sin sentido, pero a simple vista no se sabe cuál es cuál. Con un universo no vacío, dice lo mismo que $\exists x\ marca(x,x)$. **Corrección:** $\forall x\ \exists y\ marca(x,y)$, cada cuantificador con su propia variable.
{: .warning }

<details markdown="1">
<summary>Por qué el $\forall x$ de afuera no hace nada</summary>

Después del $\exists x$ ya no queda ninguna $x$ libre sobre la que pueda actuar el $\forall x$: todas quedaron ligadas por el $\exists$. Por eso, con un universo no vacío, $\forall x\ \exists x\ marca(x,x)$ dice exactamente lo mismo que $\exists x\ marca(x,x)$, «alguien marcó como favorita su propia página», con un $\forall x$ inútil al frente. Es la idea de la Parte IV.3 llevada al extremo: un cuantificador cuya variable no aparece **libre** en lo que sigue no cambia nada.

</details>

**Su turno.** Con el mismo universo $\lbrace Ana, Beto, Carla\rbrace$, cambie la relación: ahora Ana sigue a Carla, Beto sigue a Carla y Carla se sigue a sí misma. ¿Qué valor tienen $\forall x\ \exists y\ sigue(x,y)$ y $\exists y\ \forall x\ sigue(x,y)$?

<details markdown="1">
<summary>Ver la respuesta</summary>

Las dos son **verdaderas**. Cada persona sigue a alguien (las tres, a Carla), así que $\forall x\ \exists y\ sigue(x,y)$ es verdadera. Y Carla es seguida por las tres, así que $\exists y\ \forall x\ sigue(x,y)$ también es verdadera, con testigo $y=Carla$. El orden no hace que $\exists\forall$ sea siempre falsa: la hace **más exigente**. Cuando se cumple, también se cumple $\forall\exists$.

</details>

**Para fijar:** con $\forall x\ \exists y$, el $y$ puede cambiar con cada $x$; con $\exists y\ \forall x$, tiene que ser el mismo para todos.

---

# Parte III — Traducir con varios cuantificadores

*Lectura: unos 8 minutos.*

Cuando una frase mezcla varios cuantificadores, conviene un procedimiento fijo en vez de traducir «a ojo». Cinco recomendaciones lo resumen: (1) el orden importa; (2) cada cuantificador lleva su propia variable; (3) el alcance es lo que encierran los paréntesis o, sin ellos, la fórmula más pequeña que sigue al cuantificador; (4) ante la duda, paréntesis; (5) el dominio queda explícito. La Estrategia las pone en el orden en que se usan.

> **Estrategia — traducir una frase con varios cuantificadores.** Es la de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VI, con sus seis pasos agrupados en tres (el 1, el 3 y el 5 de abajo) y dos pasos nuevos para anidar: la paráfrasis y las condiciones.
>
> 1. **Universo y diccionario.** Diga el universo, las constantes y cada predicado con su lectura: los pasos 1 a 3 de la 2.1 (recomendación 5).
> 2. **Paráfrasis.** Reescriba la frase con «para cada… existe…» hasta que se vea qué cuantificador va primero (recomendación 1).
> 3. **De afuera hacia adentro.** Escriba cada cuantificador con su propia variable y sus paréntesis; bajo un $\forall$ el predicado que filtra va con $\rightarrow$ (forma A) y bajo un $\exists$ va con $\land$ (forma I): los pasos 4 y 5 de la 2.1, una vez por cuantificador (recomendaciones 2 a 4).
> 4. **Condiciones.** Agregue lo que la frase supone y la fórmula todavía no dice, como $x\neq y$.
> 5. **Leer de vuelta.** Lea la fórmula en voz alta, sin mirar la frase, y compare: ¿dice lo mismo? Es el paso 6 de la 2.1. Si no dice lo mismo, vuelva al paso 2.
{: .tip }

**Ejemplo resuelto (modelado) — un profesor que supervisa.** Traduzca *"Cada profesor supervisa al menos un estudiante"*.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $profesor(p)$, $estudiante(e)$, $supervisa(p,e)$ | Universo: las personas; tres predicados |
| 2 | Para cada profesor existe un estudiante al que supervisa | Paráfrasis: primero «cada», después «existe» |
| 3 | $\forall p\ \bigl(profesor(p)\rightarrow\exists e\ (estudiante(e)\land supervisa(p,e))\bigr)$ | Forma A por fuera y forma I por dentro |
| 4 | Sin condiciones nuevas | Un profesor no es su propio estudiante: nada que excluir |
| 5 | «Todo el que sea profesor supervisa a alguien que es estudiante» | Leída de vuelta, dice lo mismo que la frase |
{: .tabla-razon }

Es la regla de emparejamiento de la 2.1 aplicada dos veces, una dentro de la otra.

**Ejemplo resuelto (modelado) — refinar el modelo.** Vuelva a *"Todos tienen a alguien a quien aman"* de la Parte II y vea qué cambia cuando el universo crece o la frase supone algo más.

**Caso base.** Universo: las personas, con $ama(x,y)$. La fórmula es la del caso 3: $\forall x\ \exists y\ ama(x,y)$.

**Restricción 1 — un universo más amplio.** Ahora el universo son los seres vivos (personas, animales, plantas). Para hablar solo de personas se agrega $persona(x)$: *"x es una persona"*. Por fuera queda una forma A y por dentro una forma I:

$$\begin{aligned}
&\forall x\ \Bigl(persona(x)\rightarrow\\
&\qquad\exists y\ \bigl(persona(y)\land ama(x,y)\bigr)\Bigr)
\end{aligned}$$

**Restricción 2 — sin el amor propio.** La frase no se refiere a quien solo se ama a sí mismo, así que se agrega $x\neq y$:

$$\begin{aligned}
&\forall x\ \Bigl(persona(x)\rightarrow\\
&\qquad\exists y\ \bigl(persona(y)\land x\neq y\land ama(x,y)\bigr)\Bigr)
\end{aligned}$$

Se lee: *"todas las personas tienen a alguien a quien aman, distinto de sí mismas"*. Cada condición hace la fórmula más precisa y deja menos lecturas posibles, aunque también más larga. La restricción 2 dice más que la 1: una persona que solo se ama a sí misma cumple la 1 y no la 2.

> **Duda frecuente — ¿por qué $\rightarrow$ con $persona(x)$ y $\land$ con $persona(y)$?** Porque son formas distintas. Bajo el $\forall x$, ser persona es la **condición** para que se aplique lo que sigue (forma A): a un ser vivo que no es persona la fórmula no le exige nada, porque $persona(x)$ es falsa y la implicación es verdadera. Bajo el $\exists y$ se afirma que **existe** alguien que **es** persona **y** es amado (forma I). Con $\rightarrow$ dentro del $\exists$, bastaría un ser vivo que no fuera persona para hacer verdadera la parte interna, y la fórmula ya no diría nada sobre el amor.
{: .note }

**Ejemplo resuelto (modelado) — usuarios y enlaces.** La [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte VII, tradujo *"Si el usuario está activo, al menos un enlace de red estará disponible"* con un solo usuario implícito. Ahora el universo tiene usuarios y enlaces, y la frase pasa a ser *"Si un usuario está activo, al menos un enlace de red estará disponible"*.

**Paso 1 — Diccionario.** $A(x)$: *"el usuario x está activo"*; $D(y)$: *"el enlace y está disponible"*.

**Paso 2 — Paráfrasis.** *"Si un usuario **cualquiera** está activo, al menos un enlace estará disponible."* Un «un usuario» dentro de un «si… entonces» habla de cualquier usuario: es una regla.

**Paso 3 — Fórmula.** «Un usuario cualquiera» es un $\forall x$ que abarca toda la implicación, y «al menos un enlace» es un $\exists y$ en la conclusión:

$$\forall x\ \bigl(A(x)\rightarrow\exists y\ D(y)\bigr)$$

**Paso 4 — Condiciones.** No hace falta ninguna: «activo» y «disponible» ya son predicados.

**Paso 5 — Leer de vuelta.** Es falsa exactamente cuando hay algún usuario activo y ningún enlace disponible, que es justo lo que la frase prohíbe.

**Qué conviene observar.**

- También es correcta $\bigl(\exists x\ A(x)\bigr)\rightarrow\exists y\ D(y)$, *"si hay algún usuario activo, hay algún enlace disponible"*, donde el $\exists x$ cubre solo el antecedente. Las dos son falsas en la misma situación, porque la conclusión no habla de $x$.
- Lo incorrecto es poner el $\exists x$ por fuera de toda la implicación: $\exists x\ \bigl(A(x)\rightarrow\exists y\ D(y)\bigr)$ es verdadera apenas haya un elemento que no esté activo, aunque no haya ningún enlace. Es el error de los cachivaches de la 2.2.
- Anotar al margen «$x$ es un usuario» ayuda a leer, pero no restringe nada: $\forall x$ recorre todo el universo. Lo que restringe es un predicado de tipo:

  $$\begin{array}{l}
  \forall x\ \bigl((usuario(x)\land A(x)) \\
  \quad\rightarrow\exists y\ (enlace(y)\land D(y))\bigr)
  \end{array}$$

  Esa fórmula dice lo mismo si $A$ solo vale para usuarios y $D$ solo para enlaces. Un cuantificador con su universo escrito, como el $\forall x\in U_{pollo}$ del Expediente, sí restringe: es una forma abreviada de la forma A.

**Su turno.** Con el universo de las personas, $persona(x)$ y $sigue(x,y)$: *"x sigue a y"*, traduzca *"cada persona sigue a alguien más"* con los pasos de la Estrategia.

<details markdown="1">
<summary>Ver la respuesta</summary>

**Paso 1.** $persona(x)$ y $sigue(x,y)$. **Paso 2.** *"Para cada persona $x$ existe una persona $y$, distinta de $x$, tal que $x$ sigue a $y$."* **Pasos 3 y 4.** Forma A por fuera, forma I por dentro, y la condición $x\neq y$ que pide «alguien más»:

$$\begin{aligned}
&\forall x\ \Bigl(persona(x)\rightarrow\\
&\qquad\exists y\ \bigl(persona(y)\land x\neq y\land sigue(x,y)\bigr)\Bigr)
\end{aligned}$$

**Paso 5.** Leída de vuelta: «toda persona sigue a otra persona». Sin $x\neq y$, alguien que solo se siguiera a sí mismo la cumpliría.

</details>

**Para fijar:** primero la paráfrasis, después la fórmula de afuera hacia adentro; $\rightarrow$ bajo el $\forall$, $\land$ bajo el $\exists$, y al final, leer de vuelta.

---

# Parte IV — Equivalencias cuantificacionales

*Lectura: unos 5 minutos.*

## IV.1 Qué significa que dos fórmulas cuantificadas sean equivalentes

En la Parte II, dos fórmulas con los mismos símbolos en otro orden resultaron decir cosas distintas. Para saber cuándo dos fórmulas dicen lo mismo hace falta una definición precisa.

> **Definición — equivalencia de fórmulas cuantificadas.** Dos fórmulas $S$ y $T$ con predicados y cuantificadores son **lógicamente equivalentes** ($S\equiv T$) si tienen el **mismo valor de verdad** para cualquier predicado que se sustituya en ellas y para cualquier dominio que se elija. No basta con que coincidan en un ejemplo: deben coincidir siempre.
{: .important }

Todas las equivalencias de la lógica proposicional ([1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte II) siguen valiendo **dentro del alcance** de un cuantificador, con predicados en lugar de letras. Por ejemplo, la doble negación da $\forall x\ \neg\neg S(x)\equiv\forall x\ S(x)$, y la definición del condicional da $\forall x\ \bigl(P(x)\rightarrow Q(x)\bigr)\equiv\forall x\ \bigl(\neg P(x)\lor Q(x)\bigr)$.

## IV.2 Negación (repaso)

$$\neg\ \forall x\ P(x) \equiv \exists x\ \neg P(x) \qquad\qquad \neg\ \exists x\ P(x) \equiv \forall x\ \neg P(x)$$

La [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV, muestra de dónde salen; aquí no se repite la demostración. Combinadas con la doble negación permiten decir lo mismo con el otro cuantificador: *"a todos les gusta volar"* es $\forall x\ P(x)\equiv\neg\exists x\ \neg P(x)$, *"no hay nadie a quien no le guste volar"*.

## IV.3 Distribución de cuantificadores — cuándo sí funciona

> **Distributividad de los cuantificadores.** El $\forall$ se distribuye sobre la conjunción y el $\exists$ sobre la disyunción:
>
> $$\forall x\ \bigl(P(x) \land Q(x)\bigr) \equiv \forall x\ P(x) \land \forall x\ Q(x)$$
>
> $$\exists x\ \bigl(P(x) \lor Q(x)\bigr) \equiv \exists x\ P(x) \lor \exists x\ Q(x)$$
>
> Y si una fórmula $Q$ **no contiene** la variable cuantificada $x$, con un dominio no vacío, como en la 2.2:
>
> $$\forall x\ \bigl(P(x) \land Q\bigr) \equiv \forall x\ P(x) \land Q$$
>
> $$\exists x\ \bigl(P(x) \lor Q\bigr) \equiv \exists x\ P(x) \lor Q$$
{: .important }

**Ejemplo resuelto (justificación) — el parcial y el quiz.** Con los estudiantes del curso, $P(x)$: *"x aprobó el parcial"* y $Q(x)$: *"x aprobó el quiz"*. *"Todos aprobaron el parcial y el quiz"* dice exactamente lo mismo que *"todos aprobaron el parcial, y todos aprobaron el quiz"*. Y *"alguien aprobó el parcial o el quiz"* dice lo mismo que *"alguien aprobó el parcial, o alguien aprobó el quiz"*.

**Justificación en un dominio finito.** Las leyes no se memorizan sueltas: se derivan. Sea $U=\lbrace x_1,\dots,x_n\rbrace$. Como $\forall$ es una conjunción de todos los casos ([2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte III):

$$\begin{aligned}
&\forall x\ (P(x)\land Q(x))\\
&\quad\equiv \bigl(P(x_1)\land Q(x_1)\bigr)\land\cdots\\
&\qquad\quad\land\bigl(P(x_n)\land Q(x_n)\bigr)\\
&\quad\equiv \bigl(P(x_1)\land\cdots\land P(x_n)\bigr)\\
&\qquad\quad\land\bigl(Q(x_1)\land\cdots\land Q(x_n)\bigr)\\
&\quad\equiv \forall x\ P(x)\land\forall x\ Q(x)
\end{aligned}$$

El segundo paso solo reagrupa, por la conmutatividad y la asociatividad de $\land$ ([1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte II). La misma reagrupación, con $\lor$ en lugar de $\land$, prueba la versión de $\exists$.

<details markdown="1">
<summary>¿Y en un dominio infinito?</summary>

Ahí no hay una conjunción finita que expandir, pero la equivalencia se demuestra por doble implicación, sin suponer nada sobre el tamaño del dominio.

**($\Rightarrow$)** Suponga que $\forall x\ (P(x)\land Q(x))$ es verdadera. Para *cualquier* elemento $a$ del dominio, $P(a)\land Q(a)$ es verdadera: $P(a)$ es verdadera **y** $Q(a)$ es verdadera. Como $a$ era arbitrario, $\forall x\ P(x)$ es verdadera, y por separado $\forall x\ Q(x)$ también. Luego $\forall x\ P(x)\land\forall x\ Q(x)$ es verdadera.

**($\Leftarrow$)** Suponga que $\forall x\ P(x)\land\forall x\ Q(x)$ es verdadera. Entonces $P(a)$ vale para todo $a$ y $Q(a)$ vale para todo $a$. Tome cualquier $a$: $P(a)$ y $Q(a)$ son verdaderas, así que $P(a)\land Q(a)$ es verdadera. Como $a$ era arbitrario, $\forall x\ (P(x)\land Q(x))$ es verdadera.

Cada lado implica al otro, así que son equivalentes, y el argumento nunca usó que el dominio fuera finito: vale igual en $\mathbb{R}$, en $\mathbb{Z}$ o en cualquier otro dominio infinito.

</details>

**Qué conviene observar.** Aquí $\forall$ va con $\land$ y $\exists$ con $\lor$. No lo confunda con el emparejamiento de las formas aristotélicas de la 2.1, donde $\forall$ va con $\rightarrow$ y $\exists$ con $\land$: son reglas distintas para cosas distintas.

## IV.4 Cuidado — cuándo NO se puede distribuir

> **Error común — distribuir $\forall$ sobre $\lor$, o $\exists$ sobre $\land$.** En general no son equivalencias:
>
> $$\forall x\ \bigl(P(x) \lor Q(x)\bigr) \not\equiv \forall x\ P(x) \lor \forall x\ Q(x)$$
>
> $$\exists x\ \bigl(P(x) \land Q(x)\bigr) \not\equiv \exists x\ P(x) \land \exists x\ Q(x)$$
>
> Solo una dirección es válida: $\forall x\ P(x)\lor\forall x\ Q(x)\Rightarrow\forall x\ \bigl(P(x)\lor Q(x)\bigr)$ y $\exists x\ \bigl(P(x)\land Q(x)\bigr)\Rightarrow\exists x\ P(x)\land\exists x\ Q(x)$. Para la otra dirección basta **un** contraejemplo: un dominio y unos predicados donde los dos lados difieran.
{: .warning }

**Ejemplo resuelto (cálculo) — Bart y Milhouse.** Con $P(x)$: *"x aprobó el parcial"* y $Q(x)$: *"x aprobó el quiz"*, suponga un curso de **solo dos** estudiantes: Milhouse aprobó el parcial y no el quiz, y Bart aprobó el quiz y no el parcial.

| Frase | Valor | Fórmula |
|:---|:---:|:---|
| Todos aprobaron el parcial o el quiz | V: cada uno aprobó una de las dos | $\forall x\ \bigl(P(x)\lor Q(x)\bigr)$ |
| Todos aprobaron el parcial, o todos aprobaron el quiz | F: Bart no aprobó el parcial y Milhouse no aprobó el quiz | $\forall x\ P(x)\lor\forall x\ Q(x)$ |

Misma situación, valores distintos: el $\forall$ no se distribuye sobre el $\lor$.

**Ejemplo resuelto (cálculo) — con números, el $\exists$ sobre el $\land$.** Dominio $\lbrace 1,2\rbrace$, $par(x)$: *"x es par"*, $impar(x)$: *"x es impar"*. $\exists x\ (par(x)\land impar(x))$ pregunta si algún número del dominio es par e impar **a la vez**: ninguno lo es, así que es **falsa**. Pero $\exists x\ par(x)$ es verdadera ($2$) y $\exists x\ impar(x)$ es verdadera ($1$), así que $\exists x\ par(x)\land\exists x\ impar(x)$ es **verdadera**. Falsa frente a verdadera: no son equivalentes.

<details markdown="1">
<summary>Otro contraejemplo, con números: el $\forall$ sobre el $\lor$</summary>

Con el mismo dominio $\lbrace 1,2\rbrace$ y los mismos predicados: $par(1)\lor impar(1)$ es verdadero (impar) y $par(2)\lor impar(2)$ es verdadero (par), así que $\forall x\ (par(x)\lor impar(x))$ es **verdadera**. Pero $\forall x\ par(x)$ es falsa ($1$ no es par) y $\forall x\ impar(x)$ es falsa ($2$ no es impar), así que $\forall x\ par(x)\lor\forall x\ impar(x)$ es **falsa**. Es el mismo fenómeno de Bart y Milhouse, con números.

</details>

**La tabla de equivalencias.** Lo visto en la Parte II y en esta Parte cabe en cinco filas:

| Nombre | Equivalencia |
|:---|:---|
| Negación (De Morgan para cuantificadores) | $\neg\exists x\ P(x)\equiv\forall x\ \neg P(x)$ ; $\neg\forall x\ P(x)\equiv\exists x\ \neg P(x)$ |
| Distribución del $\forall$ sobre la conjunción | $\forall x\ (P(x)\land Q(x))\equiv\forall x\ P(x)\land\forall x\ Q(x)$ |
| Distribución del $\exists$ sobre la disyunción | $\exists x\ (P(x)\lor Q(x))\equiv\exists x\ P(x)\lor\exists x\ Q(x)$ |
| Distribución con $Q$ sin la variable $x$ (dominio no vacío) | $\forall x\ (P(x)\land Q)\equiv\forall x\ P(x)\land Q$ ; $\exists x\ (P(x)\lor Q)\equiv\exists x\ P(x)\lor Q$ |
| Conmutatividad del mismo tipo | $\forall x\ \forall y\ P(x,y)\equiv\forall y\ \forall x\ P(x,y)$ ; $\exists x\ \exists y\ P(x,y)\equiv\exists y\ \exists x\ P(x,y)$ |

<details markdown="1">
<summary>Para quien quiera ir más allá — la Forma Normal Prenex</summary>

En un dominio no vacío, toda fórmula de la lógica de predicados se puede reescribir en una forma equivalente con *todos* los cuantificadores al frente, seguidos de una fórmula sin cuantificadores. Por ejemplo, $\forall x\ (P(x)\rightarrow\exists y\ Q(x,y))$ se puede reescribir como $\forall x\ \exists y\ (P(x)\rightarrow Q(x,y))$. Esa forma se llama **Forma Normal Prenex**, y la usan por dentro los demostradores automáticos de teoremas y los programas que resuelven restricciones lógicas. No hace falta para este curso; Rosen la trata en los ejercicios 50 y 51 de la §1.5.

</details>

**Su turno.** Con los mismos datos de Bart y Milhouse, compare $\exists x\ \bigl(P(x)\land Q(x)\bigr)$ con $\exists x\ P(x)\land\exists x\ Q(x)$. ¿Qué valor tiene cada una?

<details markdown="1">
<summary>Ver la respuesta</summary>

$\exists x\ (P(x)\land Q(x))$, *"alguien aprobó el parcial y el quiz"*, es **falsa**: Milhouse no aprobó el quiz y Bart no aprobó el parcial. $\exists x\ P(x)\land\exists x\ Q(x)$, *"alguien aprobó el parcial, y alguien aprobó el quiz"*, es **verdadera**: Milhouse y Bart. Es el mismo fenómeno de par e impar: el $\exists$ no se distribuye sobre el $\land$.

</details>

**Para fijar:** $\forall$ se distribuye sobre $\land$ y $\exists$ sobre $\lor$; al revés, solo una dirección vale, y un contraejemplo basta para refutar la otra.

---

# Parte V — Ambigüedad en lógica formal

*Lectura: unos 5 minutos.*

Volviendo al caso de apertura: la frase del guía admite dos lecturas, y las dos son razonables. Eso tiene un nombre. Una expresión es **ambigua** cuando admite más de una interpretación válida, y para aclararla hace falta más contexto.

En la vida diaria la ambigüedad es común y casi siempre se resuelve sola. La palabra *"perico"*, según la región, puede ser un ave, un café pequeño o unos huevos revueltos, y el contexto suele bastar para saber cuál. Con los requerimientos de un programa no es así. En la universidad, el enunciado de un ejercicio llega ya formalizado y un malentendido cuesta una nota; en la vida profesional, llega del cliente, en sus propias palabras, y un malentendido cuesta dinero, la reputación o el empleo. Por eso en matemáticas, en lógica y en computación se necesita que un enunciado se interprete **exactamente igual** cada vez que se lee.

> **Tres tipos de ambigüedad.**
>
> **Ambigüedad sintáctica.** Una fórmula sin paréntesis admite más de una forma de agrupar sus operadores. Ejemplo: $p\lor q\land r$, que puede leerse $(p\lor q)\land r$ o $p\lor(q\land r)$. Se resuelve con la jerarquía de los conectivos ([1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte IV), que pone $\land$ antes que $\lor$, o con paréntesis.
>
> **Ambigüedad de alcance.** Una oración con varios cuantificadores admite más de un orden entre ellos, y cada orden dice otra cosa. Ejemplo: *"Todos los estudiantes leyeron un libro"*: ¿el mismo libro para todos, $\exists y\ \forall x\ leyo(x,y)$, o cada quien el suyo, $\forall x\ \exists y\ leyo(x,y)$? Se resuelve fijando el orden de los cuantificadores: es el tema de la Parte II.
>
> **Ambigüedad semántica.** Un término admite más de un significado. Ejemplo: *"El banco está cerca del río"*: ¿la entidad financiera o el asiento? En símbolos, $banco(x)$ no tiene una interpretación fija hasta que se dice qué significa. Se resuelve fijando la interpretación (el dominio y el significado de cada predicado) antes de evaluar.
{: .important }

**Ejemplo resuelto (cálculo) — las dos lecturas de $p\lor q\land r$ no son equivalentes.** Basta una asignación en la que den valores distintos. Con $p=V$, $q=F$ y $r=F$:

| Lectura | Evaluación | Resultado |
|:---|:---|:---:|
| $(p\lor q)\land r$ | $(V\lor F)\land F = V\land F$ | F |
| $p\lor(q\land r)$ | $V\lor(F\land F) = V\lor F$ | V |

Con la jerarquía de la 1.1, la fórmula sin paréntesis se lee de la segunda manera: $p\lor q\land r\equiv p\lor(q\land r)$.

**Qué conviene observar.** En la ambigüedad de alcance, lo ambiguo es la **oración**, no las fórmulas: cada fórmula fija una sola lectura. Por eso traducir obliga a decidir, y la paráfrasis de la Parte III (*"todos tienen un libro que leyeron"*) es la forma de dejar escrita la decisión.

> **Duda frecuente — ¿es fiel al enunciado la segunda lectura del guía?** Hay quien señala que la lectura 2 (un encargado distinto para cada detalle) no es del todo fiel a *"**hay una** persona que supervisa todo"*: para serlo, haría falta además una persona por encima de los encargados, que los supervise a ellos. Es una **tercera** interpretación, y en una fábrica real es la que más sentido tiene. La lección es la misma: una frase con *"hay una"* y *"todos"* no dice por sí sola cuál de las estructuras describe, y quien escribe la especificación tiene que decirlo.
{: .note }

Los tres casos del comienzo (la sonda, el cohete y el sistema de Hershey's) no fueron errores de lógica formal, sino supuestos que nadie dejó escritos. La lógica formal no evita esos errores por sí sola; lo que hace es obligar a escribir el supuesto, y un supuesto escrito se puede revisar.

**Su turno.** Diga qué tipo de ambigüedad tiene cada expresión y cómo se resuelve.

1. La fórmula $p\land q\lor r$.
2. *"Todos los estudiantes tienen un tutor."*
3. *"La planta está apagada."*

<details markdown="1">
<summary>Ver la respuesta</summary>

1. **Sintáctica**: puede agruparse $(p\land q)\lor r$ o $p\land(q\lor r)$. Con la jerarquía de la 1.1, $\land$ va primero: se lee $(p\land q)\lor r$. Con $p=F$, $q=F$ y $r=V$ las dos lecturas dan V y F, así que no son equivalentes.
2. **De alcance**: ¿el mismo tutor para todos, $\exists y\ \forall x\ tutor(y,x)$, o cada estudiante el suyo, $\forall x\ \exists y\ tutor(y,x)$? Se resuelve fijando el orden de los cuantificadores.
3. **Semántica**: *"planta"* puede ser una fábrica, un vegetal o un equipo eléctrico (una planta de energía). Se resuelve fijando qué significa el predicado antes de evaluar.

</details>

**Para fijar:** la ambigüedad sintáctica es de agrupación, la de alcance es de orden de los cuantificadores y la semántica es de significado de un término; cada una se resuelve dejando explícito lo que la frase deja abierto.

---

# Parte VI — Decidir el valor de verdad con dos cuantificadores

*Lectura: unos 5 minutos.*

La [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte V, enseñó a decidir el valor de una fórmula con un cuantificador: un testigo para el $\exists$, un contraejemplo para refutar el $\forall$. Con dos cuantificadores el método es el mismo, aplicado de afuera hacia adentro. Lo nuevo es que el testigo de adentro puede depender de la variable de afuera.

> **Estrategia — decidir el valor de dos cuantificadores anidados.**
>
> 1. **Lea de afuera hacia adentro.** El cuantificador de afuera dice qué se recorre primero.
> 2. **Con $\forall x\ \exists y$:** para cada $x$, busque un testigo $y$. El testigo **puede depender de $x$**; si lo escribe en función de $x$ (por ejemplo, $y=x+1$), queda probado para todos los $x$ a la vez.
> 3. **Con $\exists y\ \forall x$:** busque **un solo** $y$, fijo, y pruébelo contra todos los $x$. Si cada candidato falla con algún $x$, la fórmula es falsa.
> 4. **Para refutar,** niegue la fórmula (2.2, Parte IV) y muestre un testigo de la negación. Por ejemplo, $\neg\ \forall x\ \exists y\ P(x,y)\equiv\exists x\ \forall y\ \neg P(x,y)$: basta **un** $x$ para el que ningún $y$ sirva.
> 5. **Con $\forall\forall$ y con $\exists\exists$,** como con uno solo: un par que falle refuta el primero; un par que cumpla prueba el segundo.
{: .tip }

La tabla resume cuándo es verdadera y cuándo es falsa cada combinación. Las filas van en el orden de la tabla de las seis combinaciones de la Parte II; la columna «falsa» es siempre la negación de la fórmula.

| Es verdadera cuando… | Es falsa cuando… | Fórmula |
|:---|:---|:---|
| todo par $(x,y)$ cumple | algún par no cumple | $\forall x\ \forall y\ P(x,y)$ |
| algún par cumple | ningún par cumple | $\exists x\ \exists y\ P(x,y)$ |
| para cada $x$ hay un $y$ que cumple | hay un $x$ para el que ningún $y$ cumple | $\forall x\ \exists y\ P(x,y)$ |
| hay un $y$ que cumple con todos los $x$ | para cada $y$ hay un $x$ que no cumple | $\exists y\ \forall x\ P(x,y)$ |
| hay un $x$ que cumple con todos los $y$ | para cada $x$ hay un $y$ que no cumple | $\exists x\ \forall y\ P(x,y)$ |
| para cada $y$ hay un $x$ que cumple | hay un $y$ para el que ningún $x$ cumple | $\forall y\ \exists x\ P(x,y)$ |

**Ejemplo resuelto (cálculo) — siempre hay un número mayor.** Dominio $\mathbb{N}$, $P(x,y)$: $y>x$.

- $\forall x\ \exists y\ (y>x)$: para cada $x$, el testigo $y=x+1$ cumple $x+1>x$. El testigo depende de $x$, y eso está permitido. **Verdadera.**
- $\exists y\ \forall x\ (y>x)$: pediría un número mayor que todos los naturales a la vez. Para cualquier candidato $y$, el propio $x=y$ falla, porque $y>y$ es falso. **Falsa.**

Mismo predicado, mismos cuantificadores, otro orden y otro valor.

**Ejemplo resuelto (justificación) — "cada número real tiene un inverso".** La frase no dice si el inverso es aditivo o multiplicativo, y el resultado cambia. En $\mathbb{R}$:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \exists y\ (x+y=0)$ es verdadera | Para cada $x$, el testigo $y=-x$ cumple $x+(-x)=0$ |
| 2 | $\forall x\ \exists y\ (x\cdot y=1)$ es falsa | Para $x=0$ no hay ningún $y$: $0\cdot y=0\neq 1$. Un solo $x$ sin testigo refuta el $\forall$ |
| 3 | $\forall x\ \bigl(x\neq 0\rightarrow\exists y\ (x\cdot y=1)\bigr)$ es verdadera | Para cada $x\neq 0$, el testigo $y=1/x$ cumple; con $x=0$ el condicional es verdadero |
| 4 | $\exists y\ \forall x\ (x+y=0)$ es falsa | Si $y$ sirviera para $x=6$, sería $y=-6$; pero $1+(-6)=-5\neq 0$. Ningún $y$ fijo sirve para todos los $x$ |
{: .tabla-razon }

Al traducir *"inverso"*, deje explícito cuál usa. El paso 4 es el error de invertir el orden de la Parte II, con números.

**Ejemplo resuelto (cálculo) — las cuatro combinaciones de $x\cdot y=0$.** Dominio $\mathbb{R}$.

- $\forall x\ \forall y\ (x\cdot y=0)$: el par $(1,1)$ da $1\neq 0$. **Falsa.**
- $\forall x\ \exists y\ (x\cdot y=0)$: para cada $x$, el testigo $y=0$ cumple $x\cdot 0=0$. **Verdadera.**
- $\exists x\ \forall y\ (x\cdot y=0)$: el testigo $x=0$ cumple $0\cdot y=0$ para todo $y$. **Verdadera.**
- $\exists x\ \exists y\ (x\cdot y=0)$: basta el par $(0,0)$. **Verdadera.**

Aquí $\exists x\ \forall y$ también es verdadera: el orden no siempre cambia el valor. Lo que no se puede es suponer que no lo cambia.

<details markdown="1">
<summary>Más ejemplos resueltos: otra constante, el mismo tipo y tres variables</summary>

**$x\cdot y=1$ en $\mathbb{R}$.** $\forall x\ \forall y$ es falsa: el par $(1,2)$ da $2\neq 1$. $\forall x\ \exists y$ es falsa: para $x=0$ no hay testigo. $\exists x\ \forall y$ es falsa: con $y=0$, $x\cdot 0=0\neq 1$ para cualquier $x$. $\exists x\ \exists y$ es verdadera: el par $(1,1)$.

**Cuando el orden no importa.** Con $P(x,y)$: $x+y=y+x$ en $\mathbb{R}$, $\forall x\ \forall y\ P(x,y)$ y $\forall y\ \forall x\ P(x,y)$ recorren exactamente los mismos pares, así que son equivalentes. Las dos son verdaderas, porque la suma de reales conmuta.

**Tres variables.** Con $Q(x,y,z)$: $x+y=z$ en $\mathbb{R}$, $\forall x\ \forall y\ \exists z\ Q(x,y,z)$ es verdadera: para cada par, el testigo $z=x+y$ existe (la suma es cerrada en $\mathbb{R}$). En cambio, $\exists z\ \forall x\ \forall y\ Q(x,y,z)$ es falsa: el par $(2,3)$ pide $z=5$ y el par $(-2,3)$ pide $z=1$, y ningún $z$ fijo da las dos.

</details>

**Su turno.** Dominio $\mathbb{Z}$, $P(x,y)$: $y<x$. Decida el valor de $\forall x\ \exists y\ (y<x)$ y de $\exists y\ \forall x\ (y<x)$.

<details markdown="1">
<summary>Ver la respuesta</summary>

$\forall x\ \exists y\ (y<x)$ es **verdadera**: para cada $x$, el testigo $y=x-1$ cumple $x-1<x$, y $x-1$ es un entero. $\exists y\ \forall x\ (y<x)$ es **falsa**: un $y$ así sería menor que todos los enteros, incluido él mismo, y $y<y$ es falso. Es el espejo del ejemplo de $y>x$ en $\mathbb{N}$.

</details>

**Para fijar:** con $\forall x\ \exists y$ el testigo puede cambiar con $x$; con $\exists y\ \forall x$ tiene que ser **el mismo** para todos; para refutar, se busca un testigo de la negación.

---

# Parte VII — De la fórmula a la frase

*Lectura: unos 5 minutos.*

Leer una fórmula con varios cuantificadores es el camino inverso de la Parte III: de afuera hacia adentro, un cuantificador a la vez, y al final una frase fluida que diga lo mismo. Leer de vuelta es también el último paso de la Estrategia de la Parte III: así se comprueba una traducción.

**Ejemplo resuelto (modelado) — los correos del curso.** Sea $Q(x,y)$: *"x le ha enviado un correo electrónico a y"*, con dominio los estudiantes del curso de Discretas 1. Diga con palabras qué afirma cada fórmula.

- **(a) $\exists x\ \exists y\ Q(x,y)$.** Al menos un estudiante le envió un correo a algún estudiante del curso (posiblemente a sí mismo, si nada lo impide).
- **(b) $\exists x\ \forall y\ Q(x,y)$.** Hay un estudiante que les envió un correo a **todos** los estudiantes del curso.
- **(c) $\forall x\ \exists y\ Q(x,y)$.** Cada estudiante le envió un correo a por lo menos un estudiante del curso, no necesariamente al mismo.
- **(d) $\forall y\ \exists x\ Q(x,y)$.** Cada estudiante recibió por lo menos un correo de algún estudiante del curso.
- **(e) $\forall y\ \forall x\ Q(x,y)$.** Todos les enviaron un correo a todos, sin excepción.

**Qué conviene observar.** (b) y (c) usan los mismos dos cuantificadores en orden distinto. (b) pide un **remitente universal**: al menos uno, el mismo para todos los destinatarios; (c) pide que cada quien haya escrito al menos un correo, a quien sea. En (d), la variable del $\forall$ es la del destinatario: por eso la frase habla de quien **recibe**.

**Ejemplo resuelto (modelado) — una ley de los signos.** Diga con palabras qué afirma $\forall x\ \forall y\ \bigl((x>0)\land(y>0)\rightarrow xy>0\bigr)$, en $\mathbb{R}$.

- **Paso 1 — Leer los cuantificadores y el condicional.** Para todo real $x$ y todo real $y$: si $x$ es positivo y $y$ es positivo, entonces $xy$ es positivo.
- **Paso 2 — Decirlo en una frase.** *"El producto de dos números positivos es positivo."* Es una de las leyes de los signos de la multiplicación.

**Ejemplo resuelto (modelado) — computadores y amistad.** Dominio: los estudiantes de una escuela; $C(x)$: *"x tiene un computador"*; $F(x,y)$: *"x y y son amigos"*. Diga con palabras qué afirma $\forall x\ \bigl(C(x)\lor\exists y\ (C(y)\land F(x,y))\bigr)$.

- **Paso 1 — El cuantificador de afuera.** Para cada estudiante $x$…
- **Paso 2 — La disyunción.** …$x$ tiene un computador, **o** existe un $y$ que tiene un computador y es amigo de $x$.
- **Paso 3 — Decirlo en una frase.** *"Cada estudiante de la escuela tiene un computador o tiene un amigo que lo tiene."*

> **Duda frecuente — si la frase habla de más de dos individuos, ¿hacen falta más variables?** Sí: una variable por cada individuo que haya que nombrar por separado. Y dos variables distintas no nombran, por sí solas, objetos distintos: $y$ y $z$ pueden tomar el mismo valor. Si la frase exige que sean distintos, la fórmula lo dice con $y\neq z$, como en el ejemplo siguiente.
{: .note }

**Ejemplo resuelto (modelado) — amigos que no son amigos entre sí.** Con el mismo dominio y $F(x,y)$, diga con palabras qué afirma

$$\exists x\ \forall y\ \forall z\ \bigl(F(x,y)\land F(x,z)\land y\neq z\rightarrow\neg F(y,z)\bigr)$$

- **Paso 1 — El cuantificador de afuera.** Existe un estudiante $x$ tal que…
- **Paso 2 — El condicional de adentro.** …para cualesquiera estudiantes $y$ y $z$: si $x$ es amigo de los dos y $y\neq z$, entonces $y$ y $z$ **no** son amigos entre sí.
- **Paso 3 — Decirlo en una frase.** *"Hay un estudiante cuyos amigos no son amigos entre sí."*

> **Error común — leer *"cuyos amigos…"* como si exigiera que tenga amigos. Un caso límite que vale la pena notar.** Si $x$ tiene menos de dos amigos (ninguno o uno solo), no hay ningún par $y\neq z$ de amigos suyos, así que el antecedente del condicional nunca se cumple y $\forall y\ \forall z\ (\dots\rightarrow\dots)$ es **verdadera por vacuidad**. Un estudiante con menos de dos amigos satisface la fórmula, aunque la lectura intuitiva de la frase sugiera otra cosa. Para excluir ese caso hay que agregar la condición $\exists y\ \exists z\ \bigl(F(x,y)\land F(x,z)\land y\neq z\bigr)$: que existan al menos dos amigos distintos.
{: .warning }

**Su turno.** Con los correos del curso, diga con palabras qué afirma $\exists y\ \forall x\ Q(x,y)$, el caso que no estaba en la lista.

<details markdown="1">
<summary>Ver la respuesta</summary>

*"Hay un estudiante que recibió un correo de todos los estudiantes del curso."* El $\exists$ de afuera fija un destinatario $y$, el mismo para todos, y el $\forall x$ recorre a los remitentes. Compare con (d): allí cada estudiante recibió algún correo, cada quien de alguien; aquí hay un **destinatario universal**.

</details>

**Para fijar:** se lee de afuera hacia adentro y se termina con una frase fluida; un $\forall$ sobre un condicional que nunca se dispara es verdadero por vacuidad.

---

# Parte VIII — De la frase a la fórmula

*Lectura: unos 6 minutos.*

Esta Parte aplica la Estrategia de la Parte III a frases más largas, con dos tipos de objetos, con funciones y con unicidad.

**Ejemplo resuelto (modelado) — Ricardo Corazón de León y el rey Juan.** Ricardo Corazón de León fue rey de Inglaterra de 1189 a 1199; su hermano menor, Juan, reinó de 1199 a 1216. Suponga que un juglar dice ciertas cosas sobre los reyes, y que hay que escribirlas en lógica de predicados. El ejemplo está adaptado de Russell y Norvig, *Artificial Intelligence: A Modern Approach*.

**Paso 1 — El diccionario.**

- **Universo:** dos tipos de objetos, las personas (Ricardo, Juan, Robin Hood…) y las cosas (la corona, las piernas…).
- **Constantes:** $Ricardo$, $Juan$, $Corona$.
- **Predicados:** $King(x)$: *"x es rey"*; $Person(x)$: *"x es una persona"*; $Brother(x,y)$: *"x es hermano de y"*; $Wears(x,y)$: *"x lleva puesto y"*; $OnHead(x,y)$: *"x tiene y sobre su cabeza"*; $IsCrown(y)$: *"y es una corona"*; y otros como $Broken(x)$: *"x está roto"*.
- **Función:** $LeftLeg(x)$: *"la pierna izquierda de x"*.

Una función no es un predicado: $LeftLeg(Ricardo)$ es un **objeto** (una pierna), no algo verdadero o falso; $Broken(LeftLeg(Ricardo))$ sí es una proposición. Es la tabla de tipos de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte V.

**Paso 2 — Las frases con cuantificadores.** Los enunciados 1 a 7, sin cuantificadores, van plegados al final del ejemplo.

| # | Lo que dice el juglar | Fórmula |
|:---:|:---|:---|
| 8 | Todo rey es una persona | $\forall x\ \bigl(King(x)\rightarrow Person(x)\bigr)$ |
| 9 | El hermano de un rey es un rey | $\forall x\ \forall y\ \bigl(Brother(x,y)\land King(y)\rightarrow King(x)\bigr)$ |
| 10 | Si alguien lleva puesta la corona, entonces es rey | $\forall x\ \bigl(Wears(x,Corona)\rightarrow King(x)\bigr)$ |
| 11 | Todo el que tiene la corona sobre su cabeza es rey | $\forall x\ \bigl(OnHead(x,Corona)\rightarrow King(x)\bigr)$ |

**Paso 3 — Leer de vuelta.**

- **El 9** tiene dos cuantificadores del mismo tipo: $\forall x\ \forall y$ se puede escribir $\forall y\ \forall x$ sin cambiar nada (Parte II).
- **El 10** dice *"alguien"*, pero se traduce con $\forall$. Dentro de un *"si…, entonces…"*, *"alguien"* significa *"cualquiera que"*: la frase pone una condición que se aplica a todos. Con $\exists$, $\exists x\ \bigl(Wears(x,Corona)\rightarrow King(x)\bigr)$ sería verdadera apenas hubiera **una** persona sin la corona, porque para ella el condicional es verdadero. Es el mismo error de los cachivaches de la [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte VII.
- **El 11** se puede escribir también así:

  $$\begin{array}{l}
  \forall x\ \forall y\ \bigl(IsCrown(y)\land OnHead(x,y) \\
  \quad\rightarrow King(x)\bigr)
  \end{array}$$

  Pero esa fórmula dice otra cosa: *"todo el que tiene **una** corona sobre su cabeza es rey"*. Las dos versiones no son equivalentes en general. Si $IsCrown(Corona)$ es verdadera, la segunda implica la primera; al revés no, porque podría haber otra corona sobre la cabeza de alguien que no es rey.

<details markdown="1">
<summary>Los enunciados 1 a 7 del juglar, sin cuantificadores</summary>

| # | Lo que dice el juglar | Fórmula |
|:---:|:---|:---|
| 1 | Ricardo es un rey | $King(Ricardo)$ |
| 2 | Juan es una persona | $Person(Juan)$ |
| 3 | Juan es hermano de Ricardo | $Brother(Juan,Ricardo)$ |
| 4 | Juan traicionó a Ricardo | $Betrayed(Juan,Ricardo)$ |
| 5 | Ricardo lleva puesta la corona | $Wears(Ricardo,Corona)$ |
| 6 | Juan es malvado y codicioso | $Evil(Juan)\land Greedy(Juan)$ |
| 7 | La pierna izquierda de Ricardo está rota | $Broken(LeftLeg(Ricardo))$ |

</details>

**Ejemplo resuelto (modelado) — "todos tienen un único mejor amigo".** Dominio: las personas; $B(x,y)$: *"y es el mejor amigo de x"*.

- **Paso 1 — Reconocer el patrón.** *"Para cada uno, exactamente uno"*: un $\forall$ con un $\exists!$ dentro de su alcance.
- **Paso 2 — Con el cuantificador de unicidad.** $\forall x\ \exists!\ y\ B(x,y)$.
- **Paso 3 — Sin el atajo**, expandiendo $\exists!$ como en la [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte I, dentro del alcance del $\forall x$:

$$\forall x\ \exists y\ \Bigl(B(x,y)\land\forall z\ \bigl(z\neq y\rightarrow\neg B(x,z)\bigr)\Bigr)$$

> **Error común — una tentación que no funciona.** Podría parecer que $\forall x\ \exists y\ \exists z\ \bigl(B(x,y)\land B(x,z)\land z=y\bigr)$ también expresa unicidad, por el aire de "dos variables que terminan siendo iguales". No es así: basta que $x$ tenga un mejor amigo $y_0$ para cumplirla con $y=z=y_0$, y la fórmula nunca compara a $y_0$ con un **segundo** candidato distinto, así que no descarta que existan más. La unicidad exige, como en el Paso 3, un tercer nombre $z$ y la condición explícita de que todo $z$ distinto de $y$ **no** cumpla $B(x,z)$.
{: .warning }

**Ejemplo resuelto (modelado) — una mujer que ha volado en todas las aerolíneas.** Escriba *"Hay una mujer que ha tomado un vuelo en todas las aerolíneas del mundo."*

- **Paso 1 — Universo y diccionario.** Hay dos tipos de objetos, personas y aerolíneas, en un solo universo que se filtra con predicados: $mujer(x)$: *"x es mujer"*; $aerolinea(y)$: *"y es una aerolínea"*; $volo(x,y)$: *"x ha tomado un vuelo en la aerolínea y"*.
- **Paso 2 — Paráfrasis.** *"Existe un x que es mujer y tal que, para cada y, si y es una aerolínea, entonces x voló en y."*
- **Paso 3 — De afuera hacia adentro.** *"Hay una que…"* es forma I ($\exists$ con $\land$); *"todas las aerolíneas"*, dentro de ella, es forma A ($\forall$ con $\rightarrow$):

$$\exists x\ \Bigl(mujer(x)\land\forall y\ \bigl(aerolinea(y)\rightarrow volo(x,y)\bigr)\Bigr)$$

**Antes de continuar, pregúntese:** ¿por qué la parte de *"aerolínea"* usa $\rightarrow$ y la de *"mujer"* usa $\land$?

<details markdown="1">
<summary>Ver la respuesta</summary>

Porque están bajo cuantificadores distintos. *"Mujer"* está bajo un $\exists$ (*"existe **una** que…"*), y el $\exists$ va con $\land$ (forma I). *"Aerolínea"* está bajo un $\forall$ (*"…en **todas** las…"*), y el $\forall$ va con $\rightarrow$ (forma A). Con $\land$ en lugar de $\rightarrow$, la fórmula diría que **todo** objeto del universo es una aerolínea en la que $x$ voló, incluidas las personas.

</details>

<details markdown="1">
<summary>Otro ejemplo resuelto: una condición que lleva un cuantificador adentro</summary>

**Ejemplo resuelto (modelado) — "si una persona es mujer y es madre o padre de alguien, entonces es la madre de alguien"** (Rosen, §1.5). Dominio: las personas; $mujer(x)$: *"x es mujer"*; $progenitor(x)$: *"x es madre o padre de alguien"*; $madreDe(x,y)$: *"x es la madre de y"*.

$$\begin{array}{l}
\forall x\ \Bigl(\bigl(mujer(x)\land progenitor(x)\bigr) \\
\quad\rightarrow\exists y\ madreDe(x,y)\Bigr)
\end{array}$$

El $\exists y$ está dentro del consecuente, pero como $y$ no aparece en el antecedente, también se puede escribir al frente:

$$\begin{array}{l}
\forall x\ \exists y\ \bigl((mujer(x)\land progenitor(x)) \\
\quad\rightarrow madreDe(x,y)\bigr)
\end{array}$$

Es la idea de la Forma Normal Prenex de la Parte IV.

</details>

<details markdown="1">
<summary>La (d) de la 2.1, en fórmula: «alguien conoce a más de otras dos personas»</summary>

Con $co(x,y)$: *"x conoce a y"*, en un universo de personas. *"Más de otras dos"* es *"al menos tres personas distintas, y distintas de $x$"*: hacen falta tres variables más, y todas las condiciones de distinción.

$$\begin{aligned}
\exists x\ \exists y\ \exists z\ \exists w\ \bigl(&y\neq z\land y\neq w\land z\neq w\\
&\land x\neq y\land x\neq z\land x\neq w\\
&\land co(x,y)\land co(x,z)\land co(x,w)\bigr)
\end{aligned}$$

Con menos de cuatro personas en el universo, es **falsa**: no hay cuatro objetos distintos. Sin las condiciones $x\neq y$, $x\neq z$ y $x\neq w$ se colaría *"se conoce a sí mismo"*, y la fórmula podría ser verdadera con solo tres personas.

</details>

**Su turno.** La (c) de la [2.1]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte VIII, quedó sin fórmula: *"Cada dos personas tienen el mismo nombre."* Escríbala con $mismoNombre(x,y)$: *"x y y tienen el mismo nombre"*, y diga su valor con el universo $\lbrace$Homero$\rbrace$ y con la familia Simpson.

<details markdown="1">
<summary>Ver la respuesta</summary>

*"Cada dos personas"* son dos personas **distintas**, así que la condición va en el antecedente:

$$\forall x\ \forall y\ \bigl(x\neq y\rightarrow mismoNombre(x,y)\bigr)$$

Con $\lbrace$Homero$\rbrace$ es **verdadera**: el único par es $x=y=$ Homero, y con él el antecedente $x\neq y$ es falso. Con la familia Simpson es **falsa**: Homero y Marge son distintos y no tienen el mismo nombre.

</details>

**Para fijar:** *"alguien"* dentro de un *"si…, entonces…"* se traduce con $\forall$; la unicidad pide comparar con un segundo candidato; personas distintas se dicen con $\neq$.

---

# 🗂️ Expediente Gallinero — El orden importa: el reporte, esta vez completo

*Este bloque aplica —no explica— los conceptos ya vistos.*

**La frase pendiente de la 2.1.** Con un solo universo para el laboratorio (pollos y piezas), $robot(x)$, $tornillo(y)$, $esBateria(z)$: *"z es una batería"*, $pertenece(y,x)$: *"y pertenece a x"* y $funciona(x)$, la frase *"existe un pollo, un tornillo y una batería tales que el tornillo y la batería pertenecen al mismo pollo, y los tres fallan a la vez"* queda así:

$$\begin{aligned}
&\exists x\ \exists y\ \exists z\ \bigl(robot(x)\land tornillo(y)\\
&\quad\land esBateria(z)\land pertenece(y,x)\\
&\quad\land pertenece(z,x)\land\neg funciona(x)\\
&\quad\land\neg funciona(y)\land\neg funciona(z)\bigr)
\end{aligned}$$

Los tres cuantificadores son del mismo tipo, así que su orden se puede cambiar (Parte II). Lo que no se puede quitar es que las tres variables estén en el mismo alcance: *"pertenecen al **mismo** pollo"* exige que $y$ y $z$ se refieran al $x$ que ya se nombró.

**El técnico.** El universo de pollos es el de siempre, $U_{pollo}=\lbrace P1,\dots,P8\rbrace$, y se agrega el de técnicos, $U_{tec}=\lbrace T1,T2,T3\rbrace$, con $tecnico(y,x)$: *"el técnico y le da mantenimiento al pollo x"*. El ingeniero se da cuenta de que la pregunta del jefe son, en realidad, **tres** preguntas:

| Pregunta | Fórmula |
|:---|:---|
| 1. ¿Cada pollo tiene su técnico? | $\forall x\in U_{pollo}\ \exists y\in U_{tec}\ tecnico(y,x)$ |
| 2. ¿Hay al menos un técnico común a los ocho? | $\exists y\in U_{tec}\ \forall x\in U_{pollo}\ tecnico(y,x)$ |
| 3. ¿Hay **exactamente un** técnico común a los ocho? | $\exists!\ y\in U_{tec}\ \forall x\in U_{pollo}\ tecnico(y,x)$ |

**Dos formas de escribir lo mismo.** Aquí se escribe $\forall x\in U_{pollo}$ porque el ingeniero tiene dos universos separados y con nombre. Con un solo universo filtrado por un predicado, como en la aerolínea de la Parte VIII, se escribiría $\forall x\ \bigl(pollo(x)\rightarrow\dots\bigr)$, y para el $\exists$, $\exists y\ \bigl(tec(y)\land\dots\bigr)$. Las dos notaciones dicen lo mismo; se elige la que se lea mejor.

El ingeniero revisa la bitácora de asignaciones:

| Pollo | Técnico asignado |
|:---:|:---:|
| `P1` | `T1` |
| `P2` | `T1` |
| `P3` | `T2` |
| `P4` | `T2` |
| `P5` | `T3` |
| `P6` | `T3` |
| `P7` | `T1` |
| `P8` | `T2` |

**Pregunta 1.** Cada uno de los ocho pollos tiene una fila con su técnico, y el testigo $y$ depende de $x$: a `P1` le sirve `T1`; a `P3`, `T2`. **Verdadera.**

**Pregunta 2.** `T1` cubre solo a `P1`, `P2` y `P7`; `T2`, solo a `P3`, `P4` y `P8`; `T3`, solo a `P5` y `P6`. Ningún técnico aparece en las ocho filas. **Falsa.**

**Pregunta 3.** Si no hay ningún técnico común, mucho menos hay exactamente uno. **Falsa**, por la misma razón que la Pregunta 2.

Para ver divergir las Preguntas 2 y 3, imagine otra bitácora: que `T1` y `T2` estuvieran **cada uno**, por separado, certificados para los ocho pollos (en vez de que cada uno cubra solo a tres pollos). Entonces la Pregunta 2 sería **verdadera** (`T1` es testigo), pero la 3 seguiría siendo **falsa**: `T2` es un segundo testigo, y la unicidad exige descartarlo. La existencia pide encontrar uno; la unicidad pide, además, comprobar que no hay un segundo.

> **Conexión con computación — el orden de los cuantificadores es el orden de los recorridos.** En un universo finito, $\forall$ es `all` y $\exists$ es `any`, y anidar cuantificadores es anidar recorridos: el de afuera en la fórmula es el de afuera en el código. El programa comprueba las tres preguntas, la bitácora imaginada y, por fuerza bruta sobre las $2^6=64$ bitácoras posibles con 2 técnicos y 3 pollos, que $\exists y\ \forall x$ implica $\forall x\ \exists y$ y que al revés no vale:
>
> ```python
> from itertools import product
>
> POLLOS = ["P1", "P2", "P3", "P4", "P5", "P6", "P7", "P8"]
> TECNICOS = ["T1", "T2", "T3"]
> BITACORA = {"P1": "T1", "P2": "T1", "P3": "T2", "P4": "T2",
>             "P5": "T3", "P6": "T3", "P7": "T1", "P8": "T2"}
>
> def tecnico(y, x):                   # el tecnico y atiende al pollo x
>     return BITACORA[x] == y
>
> # Pregunta 1: para todo x existe y (el recorrido de afuera es el de x)
> assert all(any(tecnico(y, x) for y in TECNICOS) for x in POLLOS)
> # Pregunta 2: existe y para todo x (el recorrido de afuera es el de y)
> assert not any(all(tecnico(y, x) for x in POLLOS) for y in TECNICOS)
>
> # La bitacora hipotetica: T1 y T2 certificados, cada uno, para los ocho
> CERT = {("T1", x) for x in POLLOS} | {("T2", x) for x in POLLOS}
> comunes = [y for y in TECNICOS if all((y, x) in CERT for x in POLLOS)]
> assert len(comunes) >= 1             # existe un tecnico comun: verdadera
> assert len(comunes) != 1             # existe uno solo: falsa (son dos)
>
> # Fuerza bruta: 2 tecnicos y 3 pollos, las 2^6 = 64 bitacoras posibles
> TS, PS = ["A", "B"], [1, 2, 3]
> pares = [(y, x) for y in TS for x in PS]
> al_reves_falla = False
> for fila in product([False, True], repeat=len(pares)):
>     R = {p for p, marcado in zip(pares, fila) if marcado}
>     ey_ax = any(all((y, x) in R for x in PS) for y in TS)
>     ax_ey = all(any((y, x) in R for y in TS) for x in PS)
>     assert (not ey_ax) or ax_ey      # existe-para todo implica para todo-existe
>     if ax_ey and not ey_ax:
>         al_reves_falla = True        # la otra direccion no vale
> assert al_reves_falla
> print("todo PASA")
> ```
>
> La analogía es literal solo cuando el universo es finito y se puede recorrer, como los ocho pollos. Varios ejemplos de esta lección trabajan sobre $\mathbb{R}$ o $\mathbb{N}$, donde ningún recorrido termina: ahí el valor de verdad se decide con testigos y contraejemplos, no ejecutando código. La lógica de primer orden no es un algoritmo; `all` y `any` son una ayuda para la intuición, no una definición.
{: .tip }

## Veredicto — El reporte queda cerrado

El ingeniero completa su respuesta al jefe:

> **Sobre el líder de sincronización** (respondido en la 2.2): hay uno y solo uno, `P1`.
>
> **Sobre el técnico:** *"El gallinero no tiene un técnico común a los ocho pollos: el mantenimiento está repartido entre tres personas. Lo que sí es cierto es que cada pollo tiene su técnico asignado; ninguno queda sin responsable."* En símbolos: $\forall x\in U_{pollo}\ \exists y\in U_{tec}\ tecnico(y,x)$ es verdadera, y $\exists y\in U_{tec}\ \forall x\in U_{pollo}\ tecnico(y,x)$ es falsa.

Con esto el gallinero queda formalizado: se puede hablar de todos, de algunos, de exactamente uno y de cómo se relacionan varios objetos entre sí, aunque un cuantificador dependa de otro. Lo que sigue es usar estas herramientas no solo para traducir, sino para **demostrar**: la [2.4 Demostraciones en lógica cuantificacional]({{ '/lessons/mod2/clase9/' | relative_url }}) extiende a la lógica de predicados las reglas de inferencia que la [1.5]({{ '/lessons/mod1/clase5/' | relative_url }}) usó con proposiciones en el caso de la polilla.

---

## Errores frecuentes — repaso rápido

| Error | Dónde se explica | Por qué está mal |
|:---|:---|:---|
| Escribir un cuantificador seguido de un conectivo, sin paréntesis | Parte I | Sin paréntesis, el cuantificador alcanza solo la fórmula más pequeña que lo sigue: lo de después queda fuera |
| Suponer que $\forall x\ \exists y\ P(x,y)$ y $\exists y\ \forall x\ P(x,y)$ dicen lo mismo | Parte II | Con $\forall$ y $\exists$ mezclados, el orden cambia el significado |
| Reutilizar el nombre de una variable en dos cuantificadores anidados | Parte II | El cuantificador de adentro tapa al de afuera, y la fórmula dice otra cosa |
| Distribuir $\forall$ sobre $\lor$, o $\exists$ sobre $\land$ | Parte IV | Solo vale una dirección; un contraejemplo refuta la otra |
| Leer *"x tiene amigos que…"* como si exigiera que $x$ tenga al menos dos | Parte VII | $\forall y\ \forall z\ (\dots\rightarrow\dots)$ es verdadera por vacuidad si $x$ no tiene dos amigos distintos |
| Traducir *"si alguien…, entonces…"* con $\exists$ | Parte VIII | Dentro de un condicional, *"alguien"* significa *"cualquiera que"*: va $\forall$ |
| Igualar dos variables y llamarlo unicidad | Parte VIII | No descarta un segundo candidato distinto |

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Alcance | Para saber hasta dónde llega un cuantificador | Lo encerrado por el paréntesis o, sin paréntesis, la fórmula más pequeña que sigue al cuantificador |
| Libre y ligada | Para saber qué variable se puede sustituir | Ligada, dentro del alcance de un cuantificador de su misma variable; libre, si no lo está |
| El orden importa (tipos mezclados) | Con $\forall$ y $\exists$ juntos | $\forall x\ \exists y\ P(x,y)\not\equiv\exists y\ \forall x\ P(x,y)$ |
| El orden no importa (mismo tipo) | Con dos $\forall$ o dos $\exists$ | $\forall x\ \forall y\ P\equiv\forall y\ \forall x\ P$ ; $\exists x\ \exists y\ P\equiv\exists y\ \exists x\ P$ |
| Distribución válida | $\forall$ con $\land$, $\exists$ con $\lor$ | $\forall x\ \bigl(P(x)\land Q(x)\bigr)\equiv\forall x\ P(x)\land\forall x\ Q(x)$ ; $\exists x\ \bigl(P(x)\lor Q(x)\bigr)\equiv\exists x\ P(x)\lor\exists x\ Q(x)$ |
| Distribución inválida | $\forall$ con $\lor$, $\exists$ con $\land$: se refuta con un contraejemplo | $\forall x\ \bigl(P(x)\lor Q(x)\bigr)\not\equiv\forall x\ P(x)\lor\forall x\ Q(x)$ ; $\exists x\ \bigl(P(x)\land Q(x)\bigr)\not\equiv\exists x\ P(x)\land\exists x\ Q(x)$ |
| La dirección que sí vale | Un solo sentido | $\forall x\ P(x)\lor\forall x\ Q(x)\Rightarrow\forall x\ \bigl(P(x)\lor Q(x)\bigr)$ ; $\exists x\ \bigl(P(x)\land Q(x)\bigr)\Rightarrow\exists x\ P(x)\land\exists x\ Q(x)$ ; $\exists y\ \forall x\ P(x,y)\Rightarrow\forall x\ \exists y\ P(x,y)$ |
| Negación anidada | Para refutar una fórmula con dos cuantificadores | Se niega cada cuantificador, de afuera hacia adentro: $\neg\forall x\ \exists y\ P(x,y)\equiv\exists x\ \forall y\ \neg P(x,y)$ |
| Tres ambigüedades | Al leer una frase o una fórmula | Sintáctica (agrupación), de alcance (orden de los cuantificadores), semántica (significado de un término) |

## Ejercicios propuestos

Van por Partes. La autoevaluación de esta lección está en [Autoevaluación 8 - 2.3 Cuantificadores anidados]({{ '/lessons/mod2/clase8_autoevaluacion/' | relative_url }}).

**Definiciones para varios ejercicios.** Universo: el laboratorio de robótica ampliado, con los ocho pollos robot $P1,\dots,P8$, otros dispositivos, sus componentes y los técnicos $T1,T2,T3$. Predicados ya conocidos: $robot(x)$, $funciona(x)$, $tieneVirus(x)$, $bateria(x)$: *"x tiene batería"* (como en la 2.2), y $tecnico(y,x)$ del Expediente.

**Parte I — Alcance y precedencia.** Esta Parte no tiene ejercicios propuestos: su práctica es el Su turno de la Parte I y los ítems 1 y 2 de la autoevaluación.

**Parte II — Cuantificadores anidados: el orden importa**

**P4.** *(cálculo)* Sea $D=\lbrace 1,2,3\rbrace$ y $P(x,y)$: $x<y$. Calcule el valor de verdad de $\forall x\ \forall y\ P(x,y)$, $\forall x\ \exists y\ P(x,y)$, $\exists x\ \forall y\ P(x,y)$ y $\exists x\ \exists y\ P(x,y)$.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P4.** $\forall x\ \forall y$ es **falsa**: $1<1$ es falso. $\forall x\ \exists y$ es **falsa**: para $x=3$ no hay ningún $y\in D$ con $3<y$. $\exists x\ \forall y$ es **falsa** por otra razón: ningún $x$ es menor que sí mismo, así que con $y=x$ falla para cada $x$. $\exists x\ \exists y$ es **verdadera**: $1<2$.

</details>

**Parte III — Traducir con varios cuantificadores**

**P6.** *(modelado)* Sea $S(x,y)$: *"x supervisa a y"*, con dominio los pollos robot. Traduzca *"hay un pollo que se supervisa a sí mismo, pero ningún otro pollo lo supervisa"*, con la condición $x\neq y$ donde corresponda.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P6.** $\exists x\ \bigl(S(x,x)\land\forall y\ (y\neq x\rightarrow\neg S(y,x))\bigr)$: existe un pollo que se supervisa a sí mismo, y ningún pollo distinto de él lo supervisa.

</details>

**Parte IV — Equivalencias cuantificacionales**

**P5.** *(justificación)* Dé un contraejemplo propio, con un dominio y unos predicados distintos de los de la lección, que muestre que $\exists x\ (P(x)\land Q(x))\not\equiv\exists x\ P(x)\land\exists x\ Q(x)$.

**P7.** *(cálculo)* Simplifique la negación de $\forall x\ \exists y\ P(x,y)$ hasta que el $\neg$ quede pegado al predicado. (Aplique la negación de cuantificadores de la 2.2, Parte IV, una vez por cuantificador.)

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P5.** Un ejemplo: dominio $\lbrace gato, perro\rbrace$, $P(x)$: *"x maúlla"*, $Q(x)$: *"x ladra"*. $\exists x\ (P(x)\land Q(x))$ es falsa: ningún animal del dominio hace las dos cosas. $\exists x\ P(x)\land\exists x\ Q(x)$ es verdadera: el gato maúlla y el perro ladra.

**P7.** Se cambia cada cuantificador, de afuera hacia adentro:

$$\neg\ \forall x\ \exists y\ P(x,y)\equiv\exists x\ \neg\ \exists y\ P(x,y)\equiv\exists x\ \forall y\ \neg P(x,y)$$

</details>

**Parte V — Ambigüedad en lógica formal**

**P3.** *(modelado)* Traduzca *"todo pollo tiene al menos un tornillo que le pertenece"*, con $tornillo(y)$ y $pertenece(y,x)$: *"y pertenece a x"*. Luego escriba la lectura que diría *"hay un único tornillo, compartido por todos los pollos"*, y diga qué tipo de ambigüedad separa las dos lecturas.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P3.** La primera, *"cada uno el suyo"*:

$$\begin{array}{l}
\forall x\ \bigl(robot(x) \\
\quad\rightarrow\exists y\ (tornillo(y)\land pertenece(y,x))\bigr)
\end{array}$$

La segunda, con el $\exists!$ afuera:

$$\begin{array}{l}
\exists!\ y\ \bigl(tornillo(y) \\
\quad\land\forall x\ (robot(x)\rightarrow pertenece(y,x))\bigr)
\end{array}$$

El $\exists!$ es necesario: sin él, la fórmula diría que existe *al menos* un tornillo así, no que sea el único. Las separa una ambigüedad **de alcance** (cuál cuantificador va afuera); el $\exists!$ agrega, además, la unicidad que pide «único».

</details>

**Parte VI — Decidir el valor de verdad con dos cuantificadores**

**P1.** *(cálculo)* Dominio $\mathbb{R}$, $P(x,y)$: $x-y=0$. Decida el valor de $\forall x\ \exists y\ P(x,y)$ y de $\exists y\ \forall x\ P(x,y)$, y justifique cada uno.

**P9.** *(cálculo)* Dominio $\mathbb{R}$, $Q(x,y,z)$: $x\cdot y=z$. Decida el valor de $\forall x\ \forall y\ \exists z\ Q(x,y,z)$ y de $\exists z\ \forall x\ \forall y\ Q(x,y,z)$.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P1.** $\forall x\ \exists y\ (x-y=0)$ es **verdadera**: para cada $x$, el testigo $y=x$ cumple $x-x=0$. $\exists y\ \forall x\ (x-y=0)$ es **falsa**: pediría un $y$ igual a todos los reales a la vez; si $y$ sirve para $x=0$, es $y=0$, y entonces falla con $x=1$.

**P9.** $\forall x\ \forall y\ \exists z\ (x\cdot y=z)$ es **verdadera**: para cada par, el testigo $z=x\cdot y$ existe en $\mathbb{R}$. $\exists z\ \forall x\ \forall y\ (x\cdot y=z)$ es **falsa**: $2\cdot 3=6$ y $2\cdot 4=8$, y ningún $z$ fijo es las dos cosas.

</details>

**Parte VII — De la fórmula a la frase**

**P2.** *(modelado)* Con $esBateria(y)$: *"y es una batería"* y $compatible(x,y)$: *"la batería y es compatible con el robot x"*, diga con palabras qué afirma esta fórmula:

$$\begin{array}{l}
\exists x\ \bigl(robot(x) \\
\quad\land\forall y\ (esBateria(y)\rightarrow compatible(x,y))\bigr)
\end{array}$$

<details markdown="1">
<summary>Solucionario de la Parte VII</summary>

**P2.** *"Hay un robot con el que todas las baterías son compatibles"*: un robot universalmente compatible.

</details>

**Parte VIII — De la frase a la fórmula**

**P8.** *(modelado)* Traduzca *"ningún pollo sin batería tiene un técnico asignado"* y diga a qué forma aristotélica corresponde su estructura general, antes de agregar el cuantificador del técnico.

<details markdown="1">
<summary>Solucionario de la Parte VIII</summary>

**P8.**

$$\begin{array}{l}
\forall x\ \bigl((robot(x)\land\neg bateria(x)) \\
\quad\rightarrow\neg\exists y\ tecnico(y,x)\bigr)
\end{array}$$

Antes del cuantificador del técnico, la estructura es *"ningún S es P"*, con un sujeto compuesto: la forma **E**.

</details>

**Integración**

**P10.** *(justificación)* El jefe hace una última pregunta: *"¿existe una configuración del gallinero en la que un solo técnico baste para todos los pollos?"* Sin usar números ni nombres concretos, explique qué tendría que cambiar en la bitácora para que $\exists y\ \forall x\ tecnico(y,x)$ pasara de falsa a verdadera.

<details markdown="1">
<summary>Solucionario de Integración</summary>

**P10.** Tendría que haber un técnico que aparezca en **todas** las filas de la bitácora. Como la bitácora tiene una fila por pollo, con un técnico cada una, eso significa que todas las filas digan el mismo técnico; y entonces ese técnico es además el único que cubre a todos, porque ningún otro aparece en ninguna fila. Basta que una sola fila tenga un técnico distinto para que la fórmula vuelva a ser falsa: es el método del contraejemplo de la 2.2.

</details>

**Anote su duda para la clase:** ¿en qué ejemplo le costó más decidir si el testigo podía cambiar con la variable de afuera?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.4, «Predicates and Quantifiers»: la precedencia de los cuantificadores, las equivalencias y la distribución (ejercicios 48 y 49). §1.5, «Nested Quantifiers»: el orden de los cuantificadores, la traducción con varios cuantificadores (su Ejemplo 11 es el de la madre) y la Forma Normal Prenex (ejercicios 50 y 51).
- Russell, S. y Norvig, P. *Artificial Intelligence: A Modern Approach*. Pearson. En inglés. El capítulo de lógica de primer orden: de él está adaptado el ejemplo de Ricardo Corazón de León y el rey Juan.
- Lehman, E., Leighton, F. T. y Meyer, A. R. *Mathematics for Computer Science* (MIT). En inglés. La sección 3.6, «Predicate Formulas», trata los cuantificadores y su orden.
- Stanford CS103 — *Guide to Logic Translation*: [web.stanford.edu/class/cs103/guide_to_translation](https://web.stanford.edu/class/cs103/guide_to_translation). En inglés. Una lista práctica para traducir a lógica de primer orden.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
