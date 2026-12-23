---
layout: default
title: Autoevaluación 06 - 2.1 Introducción a la lógica cuantificacional
parent: 2.1 Introducción a la lógica cuantificacional
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Introducción a la lógica cuantificacional
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional
{: .no_toc }

*Complemento de práctica de: [2.1 Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }})*

Las traducciones usan las formas A, E, I, O de la Parte VI y los valores de verdad se escriben V y F. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) El técnico afirma una sola proposición, $p$: «Todos los servidores del clúster responden correctamente». Con base **únicamente** en $p$, ¿se puede deducir en lógica proposicional que «el servidor srv3 responde correctamente»? Explique en una frase por qué sí o por qué no.
- (b) Separe el sujeto y el predicado de «El servidor srv3 responde correctamente» y escríbala con un predicado.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) No se puede. $p$ es una caja cerrada: la lógica proposicional no ve su contenido y no «sabe» que srv3 es uno de los servidores de los que habla $p$. En lógica de predicados sí: de $\forall x\ (servidor(x) \rightarrow responde(x))$ y $servidor(srv3)$ se sigue $responde(srv3)$.

(b) Sujeto: «el servidor srv3»; predicado: «responde correctamente». Con $responde(x)$: $responde(srv3)$.

*Si falló (a) o (b): 2.1, Parte I (la versión con predicados, en la Parte III).*

</details>

---

**Ítem 2**

- (a) Con el universo de los procesos activos, $U = \lbrace proc1, proc2, \dots, proc6\rbrace $, y el predicado $activo(x)$, clasifique: (i) el conjunto $U$; (ii) la $x$ de $activo(x)$; (iii) el símbolo $proc3$.
- (b) Diga la aridad (unitario, binario o ternario) de: (i) $primo(x)$; (ii) $conectado(x, y)$; (iii) $envio(x, y, z)$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (i) Universo (dominio del discurso). (ii) Variable: representa a cualquier objeto del universo. (iii) Constante: el símbolo nombra al objeto proc3, que es fijo.

(b) (i) Unitario. (ii) Binario. (iii) Ternario.

*Si falló (a) o (b): 2.1, Parte II.*

</details>

---

## Serie 1 — Repeticiones básicas

**Ítem 3**

- (a) Con $U = \lbrace 1, 2, \dots, 10\rbrace $ y $multiplo3(x)$: «$x$ es múltiplo de 3», escriba por extensión el conjunto de verdad $\lbrace \ x \in U \mid multiplo3(x)\ \rbrace $.
- (b) En ese mismo universo, dé el valor de $\forall x\ multiplo3(x)$ y de $\exists x\ multiplo3(x)$.
- (c) En «Existe al menos un sensor sin batería», ¿qué cuantificador corresponde y cómo se lee su símbolo?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\lbrace 3, 6, 9\rbrace $.

(b) $\forall x\ multiplo3(x) = F$ (1 no es múltiplo de 3); $\exists x\ multiplo3(x) = V$ (3 lo es).

(c) El existencial, $\exists x$: «existe al menos un $x$ tal que…».

*Si falló (a), (b) o (c): 2.1, Parte III.*

</details>

---

**Ítem 4**

- (a) Con $S(x)$: «$x$ es par» sobre los enteros positivos, clasifique como función proposicional o proposición (y en este caso, V o F): (i) $S(x)$; (ii) $S(8)$; (iii) $S(7)$; (iv) $\exists x\ S(x)$.
- (b) Con $M(x, y)$: «$x \le y$» sobre los enteros, ¿$\forall x\ M(x, y)$ es una proposición? ¿Por qué?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (i) Función proposicional ($x$ libre). (ii) Proposición verdadera. (iii) Proposición falsa. (iv) Proposición verdadera (2 es par).

(b) No: es una función proposicional. El cuantificador liga $x$, pero $y$ sigue libre.

*Si falló (a) o (b): 2.1, Parte IV.*

</details>

---

**Ítem 5**

- (a) Con $P(x)$: «$x$ es un servidor» y $R(x)$: «$x$ está en producción», escriba la expresión compuesta «$x$ es un servidor y está en producción». Luego evalúela para la constante $srvA$, sabiendo que srvA es un servidor que no está en producción.
- (b) Diga sobre qué opera y qué produce cada símbolo: $\neg$, $par(x)$, $doble(x)$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $P(x) \land R(x)$, una función proposicional. Instanciada: $P(srvA) \land R(srvA) = V \land F = F$.

(b) $\neg$: conectivo; opera sobre proposiciones y produce una proposición. $par(x)$: predicado; opera sobre objetos y, aplicado a ellos, produce una proposición (V o F). $doble(x)$: función; opera sobre objetos y produce un objeto (un número).

*Si falló (a) o (b): 2.1, Parte V.*

</details>

---

## Serie 2 — Aplicación combinada

**Ítem 6**

En (a) a (c), traduzca a lógica de predicados y diga la forma aristotélica; en (d), lea la fórmula en español:

- (a) «Todo estudiante matriculado tiene un usuario activo», con el universo de los estudiantes de la universidad, $matriculado(x)$ y $activo(x)$: «$x$ tiene un usuario activo».
- (b) «Algún proceso está bloqueado», con el universo de todos los programas y procesos del sistema (no todos son procesos), $proceso(x)$ y $bloqueado(x)$.
- (c) «Ningún archivo corrupto se puede abrir», con el universo de los archivos del disco, $corrupto(x)$ y $abrible(x)$.
- (d) Con $C(x)$: «$x$ es comediante», $F(x)$: «$x$ es gracioso» y el universo de las personas, lea en español $\forall x\ (C(x) \land F(x))$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\forall x\ (matriculado(x) \rightarrow activo(x))$: forma A.

(b) $\exists x\ (proceso(x) \land bloqueado(x))$: forma I.

(c) $\forall x\ (corrupto(x) \rightarrow \neg abrible(x))$: forma E.

(d) «Todas las personas son comediantes y graciosas»: no dice «todo comediante es gracioso» (que sería $\forall x\ (C(x) \rightarrow F(x))$), sino algo sobre todo el universo.

*Si falló (a) a (d): 2.1, Parte VI (en (d), el Error común del emparejamiento).*

</details>

---

**Ítem 7**

- (a) Alguien tradujo «Algún sensor está dañado» como $\exists x\ (sensor(x) \rightarrow danado(x))$, con el universo de todos los equipos de la planta. Explique por qué es incorrecta y escriba la correcta.
- (b) Dada $\exists x\ (becado(x) \land destacado(x))$, con el universo de los estudiantes, diga su forma aristotélica y justifique por qué el emparejamiento cuantificador–conectivo es el correcto.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Empareja $\exists$ con $\rightarrow$: la fórmula es verdadera en cuanto exista un solo equipo que **no** sea sensor (antecedente falso, implicación verdadera), aunque ningún sensor esté dañado. Correcta: $\exists x\ (sensor(x) \land danado(x))$.

(b) Forma I. $\exists$ va con $\land$: exige un objeto que cumpla **las dos** propiedades a la vez. Con $\rightarrow$ sería verdadera apenas existiera alguien que no fuera becado.

*Si falló (a) o (b): 2.1, Parte VI.*

</details>

---

## Serie 3 — El universo y la negación

**Ítem 8**

- (a) Formalice «Todo programador conoce Python» con dos universos: (i) los programadores; (ii) las personas. Use $programador(x)$ y $python(x)$: «$x$ conoce Python».
- (b) ¿Es «Toda persona que conoce Python es programadora» equivalente a (a)(ii)? Justifique.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (i) $\forall x\ python(x)$: el universo ya dice «programador», y el predicado sobra. (ii) $\forall x\ (programador(x) \rightarrow python(x))$: forma A, con el predicado que el universo ya no da.

(b) No. Es $\forall x\ (python(x) \rightarrow programador(x))$: invierte la flecha, es el recíproco.

*Si falló (a) o (b): 2.1, Parte VII.*

</details>

---

**Ítem 9**

- (a) Niegue $\forall x\ (seguro(x) \land actualizado(x))$ y déjela como un existencial, sin $\neg$ delante del cuantificador; luego aplique De Morgan adentro.
- (b) Para «Todos manejan bien la presión», con $manejaPresion(x)$, dé un universo donde sea verdadera y diga qué tiene que tener un universo para que sea falsa.
- (c) Con el universo de los servidores de una red y $responde(x)$: «$x$ responde», ¿«No todos los servidores responden», $\neg\forall x\ responde(x)$, dice lo mismo que «ningún servidor responde»? Escriba la fórmula de esta última.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\exists x\ \neg(seguro(x) \land actualizado(x))$, y por De Morgan, $\exists x\ (\neg seguro(x) \lor \neg actualizado(x))$: «hay alguno que no es seguro o no está actualizado».

(b) Verdadera con el universo de las personas que manejan bien la presión (el conjunto de verdad del predicado). Falsa con cualquier universo que tenga al menos una persona que no la maneje bien. La misma fórmula, $\forall x\ manejaPresion(x)$, cambia de valor según el universo. Un universo como «los bomberos» no sirve para que sea verdadera: no garantiza que todos la manejen bien (el Error común de la Parte VIII).

(c) No. $\neg\forall x\ responde(x)$ dice «no todos»: basta un servidor caído. «Ningún servidor responde» es $\neg\exists x\ responde(x)$, que equivale a $\forall x\ \neg responde(x)$ y es más fuerte: todos están caídos.

*Si falló (a), (b) o (c): 2.1, Parte VIII.*

</details>

---

## Reto Final — La misión de los Vengadores

Un caso aplicado. La historia es solo el envoltorio: se resuelve con las herramientas formales de la lección.

El universo son los miembros del equipo, $U = \lbrace ironman, capitan, thor, viuda, hulk, ojo\rbrace $. Pertenecer a $U$ no implica estar disponible: eso lo dice el predicado $disponible(x)$, según la tabla de hechos. Los predicados son $tienePoderes(x)$: «$x$ tiene poderes sobrehumanos (no solo tecnología)», $esHumano(x)$: «$x$ es completamente humano» y $disponible(x)$: «$x$ está disponible para la misión».

| Vengador | tienePoderes | esHumano | disponible |
|:---|:---:|:---:|:---:|
| thor | V | F | V |
| hulk | V | F | F |
| ironman | F | V | V |
| capitan | F | V | V |
| viuda | F | V | V |
| ojo | F | V | F |

**Ítem 10**

- (a) Traduzca y diga la forma aristotélica: (i) «Todo Vengador disponible tiene poderes sobrehumanos»; (ii) «Ningún Vengador completamente humano tiene poderes sobrehumanos»; (iii) «Algún Vengador disponible tiene poderes sobrehumanos».
- (b) Con la tabla, dé el valor de verdad de (i), (ii) y (iii).
- (c) Con $x = hulk$, evalúe $tienePoderes(x) \land disponible(x)$ y escriba el conjunto de verdad de $tienePoderes(x)$.
- (d) Niegue (i), déjela como un existencial y diga, con la tabla, si es verdadera o falsa.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (i) $\forall x\ (disponible(x) \rightarrow tienePoderes(x))$: forma A. (ii) $\forall x\ (esHumano(x) \rightarrow \neg tienePoderes(x))$: forma E. (iii) $\exists x\ (disponible(x) \land tienePoderes(x))$: forma I.

(b) (i) F: $ironman$ está disponible y no tiene poderes. (ii) V: ninguno de los cuatro humanos tiene poderes. (iii) V: $thor$ está disponible y tiene poderes.

(c) $V \land F = F$: hulk no está disponible. $\lbrace thor, hulk\rbrace $.

(d) $\exists x\ (disponible(x) \land \neg tienePoderes(x))$: **verdadera**, con $ironman$ (disponible y sin poderes). Confirma que (i) es falsa.

*Si falló (a): 2.1, Parte VI. Si falló (b): 2.1, Partes III y VIII. Si falló (c): 2.1, Partes III y V. Si falló (d): 2.1, Parte VIII.*

</details>

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (identificar los bloques) | 1, 2: ___ de 2 | |
| Serie 1 (conjunto de verdad, cuantificadores, función proposicional y tipos) | 3, 4, 5: ___ de 3 | |
| Serie 2 (traducir con las formas A, E, I, O) | 6, 7: ___ de 2 | |
| Serie 3 (justificar el universo y negar) | 8, 9: ___ de 2 | |
| Reto Final (todo sobre un mismo universo) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en el emparejamiento de $\forall$ con $\rightarrow$ y de $\exists$ con $\land$.

---

## Hoja de fórmulas y conceptos clave

| Concepto | Qué es | Ejemplo |
|:---|:---|:---|
| Universo | Conjunto de todos los objetos sobre los que se razona | $\lbrace proc1, \dots, proc6\rbrace $ |
| Constante | Símbolo que nombra un objeto específico del universo | $ironman,\ thor$ |
| Variable | Símbolo que representa cualquier objeto del universo | $x,\ y,\ z$ |
| Predicado | Propiedad o relación; aplicado a objetos, produce V o F | $activo(proc1)$, $respaldo(proc1, proc2)$ |
| Función proposicional | Expresión con variables libres; aún no es proposición | $P(x) \land Q(x)$ |
| Variable libre y ligada | Ligada, si la alcanza un cuantificador; libre, si no | En $\forall x\ R(x, y)$, $x$ es ligada e $y$, libre |
| Conjunto de verdad | Subconjunto del universo donde el predicado es verdadero | $\lbrace x \in U \mid primo(x)\rbrace $ |

**Verificación de tipos:** los **conectivos** operan sobre proposiciones y producen una proposición; los **predicados** operan sobre objetos y producen una proposición; las **funciones** operan sobre objetos y producen un objeto.

**Formas aristotélicas:**

| Forma | Enunciado | Traducción |
|:---:|:---|:---:|
| **A** | Todo $S$ es $P$ | $\forall x\ (S(x) \rightarrow P(x))$ |
| **E** | Ningún $S$ es $P$ | $\forall x\ (S(x) \rightarrow \neg P(x))$ |
| **I** | Algún $S$ es $P$ | $\exists x\ (S(x) \land P(x))$ |
| **O** | Algún $S$ no es $P$ | $\exists x\ (S(x) \land \neg P(x))$ |

**Emparejamiento:** al traducir estas cuatro formas, $\forall$ va con $\rightarrow$ y $\exists$ con $\land$. Es el patrón de las formas, no una ley de toda fórmula. Escribir $\exists x\ (S(x) \rightarrow P(x))$ para «Algún $S$ es $P$» es un error: esa fórmula es verdadera apenas un objeto no cumpla $S$. A y O son negación una de la otra, y E e I también.

**Negación:** $\neg\ \forall x\ P(x) \equiv \exists x\ \neg P(x)$ y $\neg\ \exists x\ P(x) \equiv \forall x\ \neg P(x)$.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
