---
layout: default
title: "Conjuntos: noción y representación"
parent: Conjuntos y Relaciones
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — ¿Cuántos usuarios hay de verdad?
{: .no_toc }
### Conjunto, elemento y pertenencia; representación por extensión y por comprensión; conjuntos numéricos; conjunto universal y diagramas de Venn
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 9]({{ '/lessons/mod2/clase9/' | relative_url }}) el equipo cerró el módulo de lógica cuantificacional: Diego demostró que todo pedido del sistema es válido sin probar caso por caso, porque *"el campo `estado` siempre está en el conjunto fijo `{pendiente, enviado, entregado, cancelado}`"*. Esa frase usó una palabra que hasta ahora dimos por sabida: **conjunto**. En este módulo la convertimos en un objeto matemático con reglas propias. Los predicados y cuantificadores del Módulo 2 no se quedan atrás: son exactamente el lenguaje con el que se describen y se comparan conjuntos.

## El caso — ocho inicios de sesión, ¿ocho usuarios?

Ana, Beto, Carla y Diego mantienen ahora el tablero de métricas del sistema de pedidos. El tablero muestra **"8 usuarios activos en la última hora"**. Ana revisa el registro de inicios de sesión de esa hora:

`beto, ana, carla, beto, diego, ana, eva, beto`

*"Son ocho líneas"*, dice Beto, *"el tablero está bien."* Carla no está de acuerdo: *"Son ocho **inicios de sesión**. La pregunta era cuántos **usuarios**."* Diego agrega una segunda duda: *"Y 'activos' ¿de qué? ¿De todos los usuarios registrados, o solo de los que tienen plan premium?"*

Para responder bien hacen falta tres ideas de esta clase: qué es un conjunto (y por qué no es lo mismo que una lista), cómo describir un conjunto con una regla en lugar de enumerarlo, y por qué todo conjunto vive dentro de un **universo** que hay que declarar.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Dominio (universo de discurso) | El conjunto de objetos sobre el que se razona | [Clase 6]({{ '/lessons/mod2/clase6/' | relative_url }}) |
| Predicado $P(x)$ | Una propiedad que se vuelve verdadera o falsa al aplicarla a un objeto del dominio | [Clase 6]({{ '/lessons/mod2/clase6/' | relative_url }}) |
| Conectivos $\land$, $\lor$, $\neg$ | $\land$ se lee *"y"*, $\lor$ se lee *"o"* y $\neg$ se lee *"no"*. Sirven para combinar condiciones: *"es par **y** es menor que 10"* | [Módulo 1]({{ '/lessons/mod1/' | relative_url }}) |

Eso es todo lo que se necesita. Este documento no depende de conexión a internet para estudiarlo.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — ¿De dónde salen los conjuntos y para qué sirven?

**Georg Cantor (1845–1918)** formuló la teoría de conjuntos a finales del siglo XIX. Su idea parece modesta —agrupar objetos y estudiar el grupo como un objeto nuevo— pero con ella demostró algo que sorprendió a los matemáticos de su época: que hay **infinitos de distintos tamaños**. Hoy se le considera el fundador de la teoría de conjuntos.

Por la misma época, en 1881, el matemático inglés **John Venn** introdujo una forma de dibujar conjuntos como figuras cerradas dentro de un rectángulo: los **diagramas de Venn** (también llamados de Venn-Euler).

En computación, los conjuntos aparecen en todas partes:

- **Bases de datos.** En 1970, Edgar F. Codd propuso el **modelo relacional**, en el que una tabla es, matemáticamente, un *conjunto* de filas. Es el modelo de las bases de datos que verá más adelante en la carrera.
- **Lenguajes de programación.** Python tiene el tipo `set`, con las mismas reglas que verá en esta clase (al final hay un recuadro con ejemplos que se pueden ejecutar).
- **Conteo.** Contar elementos de conjuntos es la base del análisis de algoritmos y de la probabilidad.

En este curso se trabaja la **teoría de conjuntos ingenua**: la noción de conjunto se toma como intuitiva, sin la lista de axiomas que usan los matemáticos profesionales. Para todo lo que necesita un ingeniero de sistemas, es suficiente.

---

# Parte II — Conjunto, elemento y pertenencia

> **Conjunto:** una colección **no ordenada** de objetos **distintos**. Los objetos que lo forman son sus **elementos** (o miembros).
{: .important }

Por convención, los conjuntos se nombran con **letras mayúsculas** ($A$, $B$, $S$) y los elementos con **minúsculas** ($a$, $b$, $x$).

| Símbolo | Se lee | Ejemplo |
|:---:|:---|:---|
| $a \in A$ | *"$a$ pertenece a $A$"*, *"$a$ es elemento de $A$"* | $\text{Maggie} \in \lbrace \text{Homero}, \text{Marge}, \text{Bart}, \text{Lisa}, \text{Maggie}\rbrace $ |
| $a \notin A$ | *"$a$ no pertenece a $A$"* | $\text{Peter Griffin} \notin \lbrace \text{Homero}, \text{Marge}, \text{Bart}, \text{Lisa}, \text{Maggie}\rbrace $ |

> **Duda frecuente — ¿cuál es la diferencia entre conjunto y elemento?** El conjunto es la agrupación completa (la familia Simpson); un elemento es cada miembro individual (Maggie). Escribir $\text{Maggie} \in S$ relaciona un elemento con un conjunto; nunca se escribe "$S \in \text{Maggie}$".
{: .note }

---

# Parte III — Dos formas de escribir un conjunto

## III.1 Por extensión: listar los elementos

Se escriben todos los elementos entre llaves, separados por comas: $V = \lbrace a, e, i, o, u\rbrace $.

Las dos palabras clave de la definición, *no ordenada* y *distintos*, tienen consecuencias directas:

1. **El orden no importa:** $\lbrace a, b, c, d\rbrace  = \lbrace b, c, a, d\rbrace $.
2. **Repetir no cambia nada:** $\lbrace a, b, c, b, c, d\rbrace  = \lbrace a, b, c, d\rbrace $. Un elemento está o no está; no está "dos veces".
3. **Los puntos suspensivos** ($\dots$) se permiten solo cuando el patrón es inequívoco: $\lbrace 1, 2, \dots, 99\rbrace $, $\mathbb{Z} = \lbrace \dots, -1, 0, 1, \dots\rbrace $, $\lbrace a, b, c, \dots, z\rbrace $.

> **Duda frecuente — si escribo las letras de "matemáticas discretas", ¿la "c" repetida se cuenta dos veces?** No. En un conjunto cada elemento aparece una sola vez: el conjunto de letras de esa frase tiene la "c" una vez, aunque la frase la use dos veces.
{: .note }

> **Error común — puntos suspensivos sin patrón.** $\lbrace 17, 19, 20, \dots, 21\rbrace $ no describe nada: entre 20 y 21 no hay otro entero, y el salto de 17 a 19 no deja ver ninguna regla. Si no hay un patrón claro, liste todos los elementos: $\lbrace 17, 19, 20, 21\rbrace $.
{: .warning }

## III.2 Por comprensión: dar una regla

En lugar de enumerar, se da la **condición** que cumplen los elementos:

$$A = \lbrace x \in D \mid P(x)\rbrace $$

Se lee *"el conjunto de los $x$ del dominio $D$ **tales que** $P(x)$"*. Cada parte tiene un papel:

| Parte | Papel |
|:---|:---|
| $x$ | Variable que recorre los candidatos |
| $D$ | **Dominio**: de dónde se toman los candidatos (el mismo universo de discurso de la [Clase 6]({{ '/lessons/mod2/clase6/' | relative_url }})) |
| $\mid$ (o $:$) | Se lee *"tal que"* |
| $P(x)$ | **Predicado**: el conjunto se queda con los $x$ de $D$ que lo hacen verdadero |

Por ejemplo, con $D$ = los personajes de *Padre de familia* y $M(x)$: *"$x$ es miembro de la familia Griffin"*:

$$G = \lbrace x \in D \mid M(x)\rbrace  = \lbrace \text{Peter}, \text{Lois}, \text{Meg}, \text{Chris}, \text{Stewie}, \text{Brian}\rbrace $$

| | Por extensión | Por comprensión |
|:---|:---|:---|
| Qué hace | Enumera los elementos | Da la condición que los caracteriza |
| Útil para | Conjuntos finitos y pequeños | Conjuntos grandes o infinitos, o definidos por una regla |
| Vocales | $\lbrace a, e, i, o, u\rbrace $ | $\lbrace x \in \text{Alfabeto} \mid x \text{ es vocal}\rbrace $ |
| Pares positivos menores que 10 | $\lbrace 2, 4, 6, 8\rbrace $ | $\lbrace x \in \mathbb{Z} \mid x \text{ es par} \land x > 0 \land x < 10\rbrace $ |

> **Error común — una condición a la que le falta algo.** Para *"los pares positivos menores que 10"* es tentador escribir $\lbrace x \mid x \text{ es par} \land x < 10\rbrace $. Pero esa condición también la cumplen $0, -2, -4, \dots$: no describe el mismo conjunto que $\lbrace 2, 4, 6, 8\rbrace $. La condición debe recoger **todo** lo que dice el enunciado (aquí, *positivo*) y el dominio debe quedar explícito ($x \in \mathbb{Z}$). Antes de dar por buena una comprensión, pruebe un par de valores "raros" (0, un negativo) y vea si se cuelan.
{: .warning }

> **Duda frecuente — si escribo la lista de elementos, ¿es representación por comprensión?** No: listar los elementos es **por extensión**. Por comprensión es cuando se da una condición.
{: .note }

## III.3 Ejemplo resuelto — de una forma a la otra

Escriba cada conjunto por extensión y por comprensión.

| Conjunto | Por extensión | Por comprensión |
|:---|:---|:---|
| a. Los enteros positivos impares menores que 10 | $\lbrace 1, 3, 5, 7, 9\rbrace $ | $\lbrace x \in \mathbb{N} \mid x \text{ es impar} \land x < 10\rbrace $ |
| b. Los enteros positivos menores que 100 | $\lbrace 1, 2, \dots, 99\rbrace $ | $\lbrace x \in \mathbb{Z} \mid 1 \le x \le 99\rbrace $ |
| c. Los enteros menores que 100 | $\lbrace \dots, -1, 0, 1, \dots, 98, 99\rbrace $ | $\lbrace x \in \mathbb{Z} \mid x < 100\rbrace $ |

**Paso a paso del inciso a.** El enunciado pide tres cosas: entero, positivo e impar, menor que 10.

1. Dominio: $\mathbb{N} = \lbrace 0, 1, 2, \dots\rbrace $ (los naturales; ver la Parte IV) ya garantiza *entero* y *no negativo*.
2. ¿Falta decir *positivo*? El único natural que no es positivo es el 0, y el 0 no es impar: la condición *impar* ya lo deja fuera. Por eso basta con $x \text{ es impar} \land x < 10$.
3. Comprobación con los valores "raros": $0$ (no es impar, queda fuera), $-1$ (no está en $\mathbb{N}$, queda fuera), $10$ y $11$ (no son menores que 10). El resultado es exactamente $\lbrace 1, 3, 5, 7, 9\rbrace $.

En el inciso b, el orden no importa: $\lbrace 99, 98, \dots, 1\rbrace $ es el mismo conjunto que $\lbrace 1, 2, \dots, 99\rbrace $.

> **Duda frecuente — ¿hay una sola comprensión correcta?** No. Dos comprensiones con distinto dominio o distinta condición son igualmente válidas si producen **exactamente los mismos elementos**. Por ejemplo, en $\mathbb{Z}$ la condición $1 \le x \le 99$ es lo mismo que $x > 0 \land x < 100$, así que $\lbrace x \in \mathbb{Z} \mid 1 \le x \le 99\rbrace  = \lbrace x \in \mathbb{Z} \mid x > 0 \land x < 100\rbrace $. Para revisar su respuesta, no compare la escritura con la del solucionario: compare los elementos, y pruebe los valores "raros".
{: .note }

---

# Parte IV — Los conjuntos numéricos del curso

| Conjunto | Por extensión | Por comprensión o descripción |
|:---|:---|:---|
| $\mathbb{N}$: naturales | $\lbrace 0, 1, 2, \dots\rbrace $ | $\lbrace x \in \mathbb{Z} \mid x \ge 0\rbrace $ |
| $\mathbb{Z}$: enteros | $\lbrace \dots, -2, -1, 0, 1, 2, \dots\rbrace $ | Los naturales y sus opuestos |
| $\mathbb{Z}^+$: enteros positivos | $\lbrace 1, 2, 3, \dots\rbrace $ | $\lbrace x \in \mathbb{Z} \mid x > 0\rbrace $ |
| $\mathbb{Q}$: racionales | No se pueden listar con un patrón sencillo | Los reales que se pueden escribir como $p/q$, con $p, q$ enteros y $q \neq 0$ |
| $\mathbb{Q}'$: irracionales | — | Los reales que **no** son racionales, como $\sqrt{2}$ o $\pi$ |
| $\mathbb{R}$: reales | — | Toda la recta numérica, $(-\infty, \infty)$ |
| $\mathbb{R}^+$: reales positivos | — | $\lbrace x \in \mathbb{R} \mid x > 0\rbrace $ |

> **Convención del curso:** $\mathbb{N}$ **incluye el 0** (es la convención de Rosen). Algunos textos de colegio empiezan en 1; si consulta otra fuente, revise qué convención usa.
{: .important }

Cada conjunto de la cadena $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$ está contenido en el siguiente, y los irracionales completan los reales por fuera de los racionales:

```mermaid
flowchart TB
  subgraph R["ℝ: reales"]
    direction LR
    subgraph Q["ℚ: racionales"]
      subgraph Z["ℤ: enteros"]
        N["ℕ: naturales"]
      end
    end
    I["ℚ': irracionales"]
  end
```

> **Duda frecuente — ¿el 0 es un entero positivo?** No: el 0 no es positivo ni negativo. Por eso $0 \in \mathbb{N}$ pero $0 \notin \mathbb{Z}^+$.
{: .note }

> **Duda frecuente — en la definición de $\mathbb{Q}$, ¿no hay que decir de dónde salen $p$ y $q$?** Sí. Una escritura como $\lbrace x \in \mathbb{R} \mid x = p/q\rbrace $ deja $p$ y $q$ sin cuantificar (son *variables libres*: letras que aparecen sin decir de dónde salen, como en la [Clase 8]({{ '/lessons/mod2/clase8/' | relative_url }})). La versión precisa, para quien quiera verla, está en el recuadro siguiente; para el curso basta la descripción en palabras de la tabla.
{: .note }

<details markdown="1">
<summary><b>Opcional: los racionales con cuantificadores</b></summary>

Un racional es un real que **se puede escribir** como cociente de enteros. Con la lógica cuantificacional del Módulo 2:

$$\mathbb{Q} = \lbrace x \in \mathbb{R} \mid \exists p\, \exists q\, (p \in \mathbb{Z} \land q \in \mathbb{Z} \land q \neq 0 \land x = p/q)\rbrace $$

Se lee: *"los reales $x$ para los que existen enteros $p$ y $q$, con $q \neq 0$, tales que $x = p/q$"*. Ahora $p$ y $q$ están ligadas por $\exists$.

</details>

**Ejemplo resuelto — ¿a cuáles pertenece cada número?**

| Número | $\mathbb{N}$ | $\mathbb{Z}^+$ | $\mathbb{Z}$ | $\mathbb{Q}$ | $\mathbb{R}$ | Razón |
|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| $7$ | $\in$ | $\in$ | $\in$ | $\in$ | $\in$ | Natural positivo; $7 = 7/1$ |
| $0$ | $\in$ | $\notin$ | $\in$ | $\in$ | $\in$ | El 0 no es positivo |
| $-2$ | $\notin$ | $\notin$ | $\in$ | $\in$ | $\in$ | Entero negativo; $-2 = -2/1$ |
| $0.5$ | $\notin$ | $\notin$ | $\notin$ | $\in$ | $\in$ | $0.5 = 1/2$ |
| $\sqrt{2}$ | $\notin$ | $\notin$ | $\notin$ | $\notin$ | $\in$ | Es irracional: $\sqrt{2} \in \mathbb{Q}'$ |

---

# Parte V — El conjunto universal y los diagramas de Venn

## V.1 El contexto importa: el conjunto universal

> **Conjunto universal** $U$: el conjunto de **todos** los elementos posibles en un contexto. Todos los demás conjuntos del problema se toman dentro de $U$. Es la misma idea que el dominio $D$ de la comprensión.
{: .important }

$U$ no es fijo: depende del problema.

| Contexto | Conjunto universal |
|:---|:---|
| Letras del abecedario | $U = \lbrace a, b, \dots, ñ, \dots, z\rbrace $ |
| Naturales menores que 10 | $U = \lbrace 0, 1, 2, \dots, 9\rbrace $ |
| Palos de una baraja de póker | $U = \lbrace ♠, ♥, ♦, ♣\rbrace $ |

Esta es exactamente la segunda duda de Diego en el caso: *"activos ¿de qué?"*. Sin declarar $U$, la pregunta no tiene una sola respuesta.

## V.2 Diagramas de Venn

En un **diagrama de Venn**:

1. $U$ se dibuja como un **rectángulo**, y cada conjunto como una **figura cerrada** (casi siempre un círculo) dentro de él.
2. Los elementos que están en dos conjuntos a la vez van en la zona donde las figuras se **superponen**.
3. Los elementos de $U$ que no están en ningún conjunto quedan dentro del rectángulo, fuera de las figuras.

En el curso, la representación gráfica de conjuntos se limita a los diagramas de Venn. Para los conjuntos numéricos infinitos también se usa la recta numérica (por ejemplo, $\mathbb{R}$ es toda la recta).

**Ejemplo resuelto — ubicar elementos.** Sean $U = \lbrace 0, 1, \dots, 9\rbrace $, $A = \lbrace x \in U \mid x \text{ es par}\rbrace $ y $B = \lbrace x \in U \mid x \text{ es múltiplo de } 3\rbrace $.

1. Por extensión: $A = \lbrace 0, 2, 4, 6, 8\rbrace $ y $B = \lbrace 0, 3, 6, 9\rbrace $ (el 0 es múltiplo de 3, porque $0 = 3 \cdot 0$). En $\mathbb{Z}$, los múltiplos de 3 son los números de la forma $3 \cdot k$ con $k \in \mathbb{Z}$: el 0 y también los negativos, como $-3 = 3 \cdot (-1)$. Aquí no aparecen negativos porque $U$ va del 0 al 9.
2. En los dos a la vez: $0$ y $6$. Van en la zona común.
3. Solo en $A$: $2, 4, 8$. Solo en $B$: $3, 9$.
4. En ninguno: $1, 5, 7$. Van dentro del rectángulo, fuera de los círculos.

<img src="{{ '/assets/images/lessons/mod3/clase10/venn-pares-multiplos3.svg' | relative_url }}" alt="Diagrama de Venn: un rectángulo U con los números del 0 al 9 y dos círculos que se superponen. El círculo A contiene solo el 2, el 4 y el 8; el círculo B contiene solo el 3 y el 9; la zona común contiene el 0 y el 6; fuera de los círculos quedan el 1, el 5 y el 7." width="440" style="display: block; margin: 0 auto;">

La zona común tiene nombre propio, **intersección**, y se estudia más adelante, con las operaciones entre conjuntos.

---

# 🗂️ Expediente Registro — el tablero, corregido

*Este bloque aplica —no explica— lo visto en la clase.*

El equipo declara primero el contexto: $U$ = los usuarios registrados en la plataforma. Luego escribe el grupo que el tablero quería contar.

**Por comprensión:**

$$\text{Activos} = \lbrace x \in U \mid x \text{ inició sesión en la última hora}\rbrace $$

**Por extensión**, a partir del registro: las ocho líneas `beto, ana, carla, beto, diego, ana, eva, beto` describen el mismo conjunto que $\lbrace \text{ana}, \text{beto}, \text{carla}, \text{diego}, \text{eva}\rbrace $, porque repetir no cambia un conjunto.

Carla tenía razón: el registro es una **lista** (guarda orden y repeticiones), y la pregunta del tablero era por un **conjunto**. Hay 5 usuarios activos, no 8. Y la duda de Diego se resuelve con un segundo conjunto dentro del mismo $U$: $\text{Premium} = \lbrace x \in U \mid x \text{ tiene plan premium}\rbrace $. En un diagrama de Venn, los usuarios activos con plan premium quedan en la zona común de los dos círculos.

> **Conexión con computación — la misma idea en Python.** El tipo `set` sigue las reglas de esta clase, y la *comprensión de conjuntos* de Python copia la notación $\lbrace x \in D \mid P(x)\rbrace $:
>
> ```python
> inicios = ["beto", "ana", "carla", "beto", "diego", "ana", "eva", "beto"]
> activos = set(inicios)                      # de lista a conjunto: se van las repeticiones
> assert len(inicios) == 8
> assert activos == {"ana", "beto", "carla", "diego", "eva"}
> assert len(activos) == 5
>
> assert {1, 2, 3} == {3, 2, 1, 1}             # el orden y la repetición no importan
>
> D = range(-20, 20)                           # dominio de prueba
> P = {x for x in D if x % 2 == 0 and x > 0 and x < 10}   # {x ∈ D | x par ∧ x > 0 ∧ x < 10}
> assert P == {2, 4, 6, 8}
> mal = {x for x in D if x % 2 == 0 and x < 10}           # falta "x > 0"
> assert 0 in mal and -2 in mal                # se cuelan el 0 y los negativos
> ```
>
> En SQL ocurre lo mismo: una consulta puede devolver filas repetidas, y `SELECT DISTINCT` las elimina para quedarse con un conjunto.
{: .note }

---

## Ejercicios propuestos

Las respuestas finales están en el **Solucionario**, al final del documento. Para más práctica, resuelva el **Bloque A** del [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}) (ejercicios 1 y 2); los demás bloques se apoyan en la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) y en la clase siguiente.

**P1.** Escriba por extensión: (a) $\lbrace x \in \mathbb{Z} \mid -3 \le x < 2\rbrace $; (b) $\lbrace x \in \mathbb{N} \mid x^2 < 10\rbrace $; (c) las letras de la palabra *"conjunto"*.

**P2.** Escriba por comprensión: (a) $\lbrace 5, 10, 15, 20, \dots\rbrace $; (b) $\lbrace -1, 1\rbrace $, usando una condición con $x^2$.

**P3.** Alguien propone $\lbrace x \mid x \text{ es múltiplo de } 5 \land x < 30\rbrace $ para *"los múltiplos positivos de 5 menores que 30"*. ¿Qué elementos se cuelan? Corrija la comprensión.

**P4.** ¿Son verdaderas o falsas? (a) $-3 \in \mathbb{N}$; (b) $0 \in \mathbb{Z}^+$; (c) $\tfrac{3}{4} \in \mathbb{Q}$; (d) $\sqrt{2} \in \mathbb{Q}$.

**P5.** Con $U = \lbrace 1, 2, \dots, 10\rbrace $, $A = \lbrace x \in U \mid x \le 4\rbrace $ y $B = \lbrace x \in U \mid x \text{ es impar}\rbrace $, indique qué números van en la zona común, cuáles solo en $A$, cuáles solo en $B$ y cuáles fuera de los dos círculos.

---

## Veredicto — El equipo cierra el caso

Diego deja la regla de trabajo en el canal del equipo:

> *"Antes de contar, preguntemos qué estamos contando: ¿una lista o un conjunto? Y antes de describir un grupo, declaremos el universo. Un tablero que no lo hace puede estar contando bien la pregunta equivocada."*

Beto corrige el tablero para que cuente usuarios distintos. Pero el caso deja una pregunta abierta: el número de elementos de un conjunto, ese 5, tiene nombre propio, **cardinalidad**, y no es la única forma de comparar conjuntos. En la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) el equipo tendrá que verificar que unos conjuntos están **dentro** de otros, que otros no comparten nada, y contar cuántas combinaciones posibles hay que probar.

---

## Errores frecuentes — repaso rápido

| Error | Por qué está mal | Dónde se explica |
|:---|:---|:---|
| Contar los elementos de una lista con repeticiones como si fueran distintos | En un conjunto cada elemento aparece una vez | Parte III.1, Expediente |
| Usar puntos suspensivos sin un patrón claro | El lector no puede reconstruir el conjunto | Parte III.1 |
| Escribir una comprensión sin el dominio o sin todas las condiciones del enunciado | Se cuelan elementos que no deberían estar (el 0, los negativos) | Parte III.2 |
| Suponer que $\mathbb{N}$ empieza en 1, o que el 0 es positivo | En el curso $0 \in \mathbb{N}$ y $0 \notin \mathbb{Z}^+$ | Parte IV |
| Interpretar un diagrama de Venn sin saber cuál es $U$ | Lo que queda "fuera de los círculos" depende de $U$ | Parte V |

---

## Resultados de aprendizaje

Al finalizar este documento, usted debería ser capaz de:

- **Decidir** si un objeto pertenece o no a un conjunto ($\in$, $\notin$).
- **Representar** un conjunto por extensión y por comprensión, y **pasar** de una forma a la otra, con el dominio y la condición completos.
- **Ubicar** un número en los conjuntos numéricos $\mathbb{N}$, $\mathbb{Z}^+$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{Q}'$ y $\mathbb{R}$.
- **Construir** un diagrama de Venn de dos conjuntos con su conjunto universal.

## Ficha de bolsillo

| Concepto | Notación | Recuerde |
|:---|:---|:---|
| Pertenencia | $a \in A$, $a \notin A$ | Relaciona un **elemento** con un **conjunto** |
| Por extensión | $\lbrace a, b, c\rbrace $ | Orden y repetición no importan; $\dots$ solo con patrón claro |
| Por comprensión | $\lbrace x \in D \mid P(x)\rbrace $ | Dominio explícito y condición completa |
| Naturales | $\mathbb{N} = \lbrace 0, 1, 2, \dots\rbrace $ | Incluye el 0 |
| Enteros positivos | $\mathbb{Z}^+ = \lbrace 1, 2, \dots\rbrace $ | No incluye el 0 |
| Conjunto universal | $U$ | Depende del contexto; en Venn es el rectángulo |

## Referencias y material para profundizar
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 2, sección 2.1: *"Sets"*.
- **Codd, E. F.** (1970). *A Relational Model of Data for Large Shared Data Banks*. Communications of the ACM, 13(6), 377–387. El artículo que fundó las bases de datos relacionales (lectura opcional, para curiosos).
- **[Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }})**, Bloque A.

> Si el acceso a internet es limitado, no es necesario consultar estas fuentes para completar el curso: el contenido de este documento es suficiente.
{: .note }

## Solucionario — Ejercicios propuestos

<details markdown="1">
<summary><b>Presione aquí para ver las respuestas</b></summary>
<br>

**P1.** (a) $\lbrace -3, -2, -1, 0, 1\rbrace $ (el 2 no entra: la condición es $x < 2$). (b) $\lbrace 0, 1, 2, 3\rbrace $, porque $3^2 = 9 < 10$ y $4^2 = 16$ ya no. (c) $\lbrace c, o, n, j, u, t\rbrace $: la palabra tiene 8 letras, pero la "o" y la "n" se repiten, así que el conjunto tiene 6 elementos.

**P2.** (a) $\lbrace x \in \mathbb{Z}^+ \mid x \text{ es múltiplo de } 5\rbrace $, o bien $\lbrace x \in \mathbb{Z} \mid x \text{ es múltiplo de } 5 \land x > 0\rbrace $. (b) $\lbrace x \in \mathbb{Z} \mid x^2 = 1\rbrace $; con dominio $\mathbb{R}$ también vale, porque las únicas soluciones reales de $x^2 = 1$ son $-1$ y $1$.

**P3.** Se cuelan el $0$ y todos los múltiplos negativos de 5 ($-5, -10, \dots$). Corrección: $\lbrace x \in \mathbb{Z} \mid x \text{ es múltiplo de } 5 \land x > 0 \land x < 30\rbrace  = \lbrace 5, 10, 15, 20, 25\rbrace $, o bien $\lbrace x \in \mathbb{Z}^+ \mid x \text{ es múltiplo de } 5 \land x < 30\rbrace $.

**P4.** (a) Falsa. (b) Falsa: el 0 no es positivo. (c) Verdadera: es un cociente de enteros. (d) Falsa: $\sqrt{2}$ es irracional.

**P5.** $A = \lbrace 1, 2, 3, 4\rbrace $ y $B = \lbrace 1, 3, 5, 7, 9\rbrace $. Zona común: $1, 3$. Solo en $A$: $2, 4$. Solo en $B$: $5, 7, 9$. Fuera de los círculos: $6, 8, 10$.

</details>

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
