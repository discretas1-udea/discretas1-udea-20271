---
layout: default
title: Diagramas de Hasse
parent: Conjuntos y Relaciones
nav_order: 11
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — El lanzamiento de las sugerencias
{: .no_toc }
### Del dígrafo de un orden al diagrama de Hasse, y de vuelta
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}) el equipo encontró que los planes, ordenados por sus funciones, forman un orden total, básico $\prec$ plus $\prec$ pro, y que ordenar a los usuarios por su plan no da un orden: ana y carla empatan.

## El caso — el plan del lanzamiento

Producto aprobó las sugerencias de la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}). El equipo las lanzará con seis tareas, cada una con un nombre corto: datos (preparar los datos de seguimientos), cadenas (calcular las cadenas sin atajo), api (publicarlas en la api), pantalla (diseñar la pantalla), pruebas y lanzar. Cada tarea espera a otras:

- cadenas espera a datos; api espera a cadenas;
- pruebas espera a api y a pantalla; lanzar espera a pruebas.

1. El dígrafo de «$x = y$, o $x$ debe estar terminada antes de empezar $y$» tiene demasiadas flechas. ¿Hay un dibujo más limpio?
2. ¿Qué tareas se pueden hacer en paralelo?

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Orden parcial, $\preceq$ y $\prec$ | Reflexiva, antisimétrica y transitiva; $x \prec y$ si $x \preceq y$ y $x \neq y$ | [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}), Partes I y II |
| Comparables y orden total | $x \preceq y$ o $y \preceq x$; total si todo par lo es | [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}), Parte III |
| Cadena y atajo | $(x, y), (y, z)$ con su atajo $(x, z)$; los elementos pueden repetirse | [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}), Parte I |
| Dígrafo y lazo | Un vértice por elemento, una flecha por par | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte I |
| $R_5$ | «$x \leq y$» sobre $\lbrace 1, 2, 3, 4\rbrace $, con 10 pares | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte I |
| Matriz de una relación | Fila del primer elemento, columna del segundo | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte II |
| Divisibilidad | $a \mid b$ si $b$ es múltiplo de $a$; en Python, `b % a == 0` | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III |
| Conjunto potencia | $\mathcal{P}(A)$, todos los subconjuntos de $A$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VIII |

**Al terminar esta clase, usted podrá:**

- **Construir** el diagrama de Hasse de un orden parcial finito desde sus pares, su matriz o su dígrafo, quitando todos los atajos.
- **Recuperar** del Hasse los pares o la matriz, y **leer** en él si dos elementos son comparables y si el orden es total.

Las diapositivas de esta clase son las de [Relaciones de orden]({{ '/assets/slides/clase17.pdf' | relative_url }}) (PDF), desde el diagrama de Hasse. En las diapositivas, $T_3$ es el orden de los Ejemplos 3 y 4, y $T_4$, el del Ejemplo 8.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Por qué otro dibujo

El dígrafo de $R_5$ tiene 4 lazos y 6 flechas. Muchas no dicen nada nuevo:

- los lazos, porque un orden es reflexivo;
- las flechas $(1, 3)$, $(2, 4)$ y $(1, 4)$, porque un orden es transitivo: $(1, 3)$ se recupera de $(1, 2)$ y $(2, 3)$.

<img src="{{ '/assets/images/lessons/mod3/clase20/r5-digrafo-hasse.svg' | relative_url }}" alt="Izquierda: dígrafo de R5 con lazos en 1, 2, 3 y 4 y flechas de 1 a 2, 3 y 4, de 2 a 3 y 4, y de 3 a 4. Derecha: su diagrama de Hasse, una línea vertical con 1 abajo y, subiendo, 2, 3 y 4." width="460" style="display: block; margin: 0 auto;">

> **Atajo de un orden.** En un poset $(A, \preceq)$, un par $(x, y)$ con $x \prec y$ es un **atajo del orden** si existe algún $z \in A$ tal que $x \prec z \prec y$. Como $\prec$ es estricto, $z$ es distinto de $x$ y de $y$. El $z$ se busca en la relación: en la lista de pares o en la matriz.
{: .important }

En $R_5$, los atajos son $(1, 3)$, con $z = 2$; $(2, 4)$, con $z = 3$, y $(1, 4)$, con $z = 2$ o $z = 3$.

> **Duda frecuente — ¿es el mismo atajo de la Clase 18?** No del todo. En la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}) una cadena podía pasar por un lazo: $(1, 1), (1, 2)$ es una cadena con atajo $(1, 2)$. Con esa definición, en un orden **todo** par sería atajo de sí mismo, a través de su lazo, y no quedaría nada que dibujar. Por eso aquí el $z$ debe ser distinto de $x$ y de $y$.
{: .note }

> **Diagrama de Hasse.** El **diagrama de Hasse** de un orden parcial sobre un conjunto finito tiene un punto por elemento y una línea de $x$ a $y$ por cada par $x \prec y$ que **no** es atajo, con $y$ dibujado más arriba que $x$. No lleva lazos, ni atajos, ni flechas.
{: .important }

En esta lección el diagrama se dibuja solo para un orden parcial sobre un conjunto finito, como en Rosen, §9.6. Si una relación no es orden parcial, no se dibuja (Parte IV).

> **Error común — leer una línea sin flecha en los dos sentidos.** El Hasse se dibuja sin flechas, pero cada línea se lee **siempre hacia arriba**: la línea de 1 a 2 en el Hasse de $R_5$ dice $1 \preceq 2$, no $2 \preceq 1$.
{: .warning }

---

# Parte II — Los cuatro pasos

**Del dígrafo al Hasse** (Rosen, §9.6):

1. **Quitar los lazos.** La reflexividad se da por supuesta.
2. **Quitar los atajos.** Se quita cada $(x, y)$ para el que exista $z$, distinto de $x$ y de $y$, con $(x, z)$ y $(z, y)$ en la relación.
3. **Organizar de abajo hacia arriba.** Cada flecha se redibuja con su origen debajo de su llegada.
4. **Quitar las puntas de flecha.** Todas apuntan hacia arriba, así que ya no hacen falta.

**Ejemplo resuelto — $T_3$ sobre $\lbrace a, b, c, d, e\rbrace $.** $T_3$ tiene los 5 lazos y estos 8 pares:

$$(a, b), (a, c), (a, d), (a, e), (c, b), (d, b), (d, e), (e, b)$$

*Primero, es orden parcial.* Tiene todos los lazos. Ningún par entre distintos tiene regreso. Sus cadenas entre elementos distintos son cinco, y todas tienen su atajo: $(a, c), (c, b)$ da $(a, b)$; $(a, d), (d, b)$ da $(a, b)$; $(a, d), (d, e)$ da $(a, e)$; $(a, e), (e, b)$ da $(a, b)$; $(d, e), (e, b)$ da $(d, b)$. Las demás cadenas pasan por un lazo.

*Los pasos:*

1. Se quitan los 5 lazos.
2. Se quitan 3 atajos: $(a, b)$, con $z = c$ (también sirven $d$ y $e$); $(d, b)$, con $z = e$, y $(a, e)$, con $z = d$.
3. Quedan 5 pares: $(a, c)$, $(c, b)$, $(a, d)$, $(d, e)$ y $(e, b)$. Se dibuja $a$ abajo, $b$ arriba, $c$ en una rama y $d$ debajo de $e$ en la otra.
4. Se quitan las puntas.

<img src="{{ '/assets/images/lessons/mod3/clase20/t3-digrafo-hasse.svg' | relative_url }}" alt="Izquierda: dígrafo de T3 con lazos en los cinco vértices y flechas de a a b, c, d y e, de c a b, de d a b y a e, y de e a b. Derecha: su diagrama de Hasse. Abajo, a. De a sube una línea a c y otra a d; de d sube una línea a e. De c y de e suben líneas a b, arriba." width="560" style="display: block; margin: 0 auto;">

**Cuenta de control:** $13 = 5 + 5 + 3$, los pares de $T_3$ son los lazos más las líneas más los atajos.

> **Duda frecuente — ¿qué va abajo?** El origen de cada flecha: si $x \prec y$, $x$ va debajo de $y$. Por eso ninguna línea de un Hasse es horizontal: una línea horizontal no diría cuál de los dos precede al otro. Por la misma razón, dos elementos dibujados a la misma altura son incomparables. Un elemento sin ninguna línea puede ir a cualquier altura.
{: .note }

> **Error común — buscar el atajo en el dibujo que se va borrando.** En $R_5$, alguien quita $(1, 3)$ y $(2, 4)$, mira lo que queda (1→2→3→4 y la flecha 1→4) y deja $(1, 4)$, porque ya no ve un camino de dos flechas de 1 a 4. Pero en la relación están $(1, 2)$ y $(2, 4)$: $(1, 4)$ es atajo con $z = 2$. El $z$ se busca en la lista de pares o en la matriz, no en el dibujo a medio borrar. Si se mira el dibujo, cuenta un camino de **cualquier** número de flechas.
{: .warning }

> **Error común — usar un lazo como $z$.** «Se tacha $(1, 2)$ por $(1, 1), (1, 2)$» usa $z = 1 = x$. Eso no hace de $(1, 2)$ un atajo: en el Hasse de $R_5$, 1–2 es una línea.
{: .warning }

---

# Parte III — Leer el Hasse

En un Hasse, $x \preceq y$ si $x = y$ o si hay un camino de $x$ a $y$ que **siempre sube**. Así se lee la comparabilidad.

**Ejemplo resuelto — la divisibilidad sobre $\lbrace 1, 2, 3, 4, 12\rbrace $.** El poset $(\lbrace 1, 2, 3, 4, 12\rbrace , \mid)$ tiene 13 pares: $1$ divide a los cinco; 2, a 2, 4 y 12; 3, a 3 y 12; 4, a 4 y 12, y 12, a sí mismo. Sus atajos son $(1, 4)$, con $z = 2$; $(2, 12)$, con $z = 4$, y $(1, 12)$, con $z = 2$, 3 o 4. Quedan 5 líneas: $13 = 5 + 5 + 3$.

<img src="{{ '/assets/images/lessons/mod3/clase20/divide-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de la divisibilidad sobre 1, 2, 3, 4 y 12. Abajo, 1. De 1 suben líneas a 2 y a 3. De 2 sube una línea a 4. De 4 y de 3 suben líneas a 12, arriba. El 4 está dibujado más arriba que el 3." width="260" style="display: block; margin: 0 auto;">

- $2 \preceq 12$: el camino 2–4–12 siempre sube.
- 3 y 4 son incomparables: $3 \nmid 4$ y $4 \nmid 3$, aunque el 4 esté más arriba. Ningún camino entre ellos sube siempre: 3–1–2–4 baja y luego sube, y 3–12–4 sube y luego baja.
- No es total: hay dos ramas.

> **Duda frecuente — ¿por qué se quita $(1, 12)$ si hay más de un camino?** Basta **un** $z$ para que un par sea atajo. Con $(1, 12)$ hay tres: 2, 3 y 4.
{: .note }

> **Error común — «más arriba quiere decir comparable».** Estar más arriba no basta: el 4 está más arriba que el 3 y son incomparables. Tampoco sirve un camino que baja y sube: hay que subir **siempre**.
{: .warning }

> **Error común — «sin línea quiere decir incomparable».** En el Hasse de $R_5$ no hay línea de 1 a 4, porque $(1, 4)$ es atajo, y $1 \preceq 4$: los une el camino 1–2–3–4, que siempre sube.
{: .warning }

**Ejemplo resuelto — $T_1$ y $T_2$.** Son los órdenes de la [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}).

<img src="{{ '/assets/images/lessons/mod3/clase20/t1-t2-hasse.svg' | relative_url }}" alt="Izquierda, Hasse de T1: 1 abajo, con líneas que suben a 2 y a 3, que quedan a la misma altura y sin línea entre ellos. Derecha, Hasse de T2: una línea vertical con 1 abajo y, subiendo, 2 y 3." width="400" style="display: block; margin: 0 auto;">

El Hasse de $T_1$ tiene dos ramas, y 2 y 3 son incomparables. El de $T_2$ es una sola línea vertical: todo par es comparable.

> **Orden total en el Hasse.** Un orden parcial finito es total si y solo si su Hasse es una sola línea vertical. Si no es total, el Hasse tiene ramas o piezas separadas.
{: .important }

Ojo: que haya incomparables no obliga a que haya ramas; pueden ser piezas separadas. El Hasse de $I_A$ sobre $\lbrace 1, 2, 3\rbrace $ son tres puntos sueltos, sin ninguna línea: todos los pares de distintos son incomparables y no hay ninguna rama.

---

# Parte IV — Del Hasse a los pares, y solo para órdenes

**Del Hasse a los pares**, en tres pasos:

1. **Orientar:** cada línea da un par, de abajo hacia arriba.
2. **Lazos:** se agrega $(x, x)$ para cada elemento.
3. **Atajos:** se agrega $(x, y)$ para cada camino de $x$ a $y$ que siempre sube, de **cualquier** número de líneas.

La cuenta de control es la misma: pares = lazos + líneas + atajos.

**Ejemplo resuelto — $T_4$ sobre $\lbrace a, b, c, d, e, f, g\rbrace $.**

<img src="{{ '/assets/images/lessons/mod3/clase20/t4-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de T4. Abajo, a, b y c. Líneas de a a d, de b a d, de b a e y de c a e. Más arriba, líneas de d a f y de e a f. Arriba de todo, una línea de f a g." width="300" style="display: block; margin: 0 auto;">

1. Las 7 líneas dan $(a, d)$, $(b, d)$, $(b, e)$, $(c, e)$, $(d, f)$, $(e, f)$ y $(f, g)$.
2. Los 7 lazos.
3. Los 8 atajos: $(a, f)$, $(b, f)$, $(c, f)$, $(d, g)$ y $(e, g)$, de dos líneas, y $(a, g)$, $(b, g)$ y $(c, g)$, de tres líneas.

$T_4$ tiene $7 + 7 + 8 = 22$ pares. Con filas y columnas en el orden $a, b, c, d, e, f, g$:

$$M_{T_4} = \begin{bmatrix} 1 & 0 & 0 & 1 & 0 & 1 & 1 \\ 0 & 1 & 0 & 1 & 1 & 1 & 1 \\ 0 & 0 & 1 & 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 1 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{bmatrix}$$

> **Error común — olvidar los atajos largos.** Quien agrega solo los atajos de dos líneas obtiene 19 pares y deja por fuera $(a, g)$, $(b, g)$ y $(c, g)$: el camino $a$–$d$–$f$–$g$ tiene tres líneas y siempre sube. La cuenta de control lo delata: la fila de $a$ debe tener un 1 en cada elemento al que se llega subiendo.
{: .warning }

**El Hasse es solo para órdenes.** Si la relación no es orden parcial, los pasos fallan:

- $E$, «3 divide a $x - y$» ([Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}), Parte I), no es antisimétrica: tiene $(4, 7)$ y $(7, 4)$. Un dibujo que se leyera como $E$ tendría que poner el 4 debajo del 7 y el 7 debajo del 4, y eso no se puede.
- $W = \lbrace (1, 1), (2, 2), (3, 3), (1, 2), (2, 3)\rbrace $ no es transitiva. Si alguien la dibuja como la línea vertical 1–2–3, quien lea el dibujo agrega el atajo $(1, 3)$, que no está en $W$: el dibujo dice más que la relación.
- $R_4$, «$x > y$» sobre $\lbrace 1, 2, 3, 4\rbrace $, no es reflexiva. Si alguien la dibuja como la línea vertical 4–3–2–1, con el 4 abajo, quien lea el dibujo agrega los cuatro lazos, que $R_4$ no tiene.

> **Error común — dibujar el Hasse sin revisar que sea un orden.** Antes del paso 1, compruebe las tres propiedades de la [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}). Si falta la antisimetría, ningún dibujo hacia arriba representa la relación: los pasos se traban o el dibujo se lee de vuelta sin algunos de sus pares. Si la tiene pero falta la transitividad, o los pasos se traban o el dibujo se lee de vuelta con pares que la relación no tiene. Si tiene las dos pero falta algún lazo, el dibujo se lee de vuelta con lazos que la relación no tiene.
{: .warning }

---

# 🗂️ Expediente Registro — el lanzamiento de las sugerencias

*Este bloque aplica —no explica— lo visto en la clase.*

Sea $J$ el conjunto de las seis tareas y $L$ la relación «$x = y$, o $x$ debe estar terminada antes de empezar $y$». Por la Parte IV de la [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}), $L$ es un orden parcial. Las esperas del caso son sus 5 líneas: datos–cadenas, cadenas–api, api–pruebas, pantalla–pruebas y pruebas–lanzar.

<img src="{{ '/assets/images/lessons/mod3/clase20/lanzamiento-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de las tareas del lanzamiento. A la izquierda, de abajo hacia arriba, datos, cadenas y api, unidas por líneas. A la derecha, pantalla, sola, a la altura de cadenas. Las líneas de api y de pantalla suben a pruebas, y de pruebas sube una línea a lanzar, arriba." width="360" style="display: block; margin: 0 auto;">

**Pregunta 1: el dibujo limpio.** Es el Hasse de $L$. El dígrafo tendría 18 flechas: 6 lazos, las 5 líneas y 7 atajos, como (datos, api) o (datos, lanzar), que recorre cuatro líneas. El Hasse muestra solo las 5 líneas.

**Pregunta 2: en paralelo.** Dos tareas se pueden hacer a la vez si son incomparables. Pantalla es incomparable con datos, con cadenas y con api: ningún camino que siempre sube las une. Las demás parejas son comparables, así que $L$ no es total: el Hasse tiene dos ramas que se juntan en pruebas.

> **Conexión con computación — el Hasse en las dos direcciones.** Los planificadores de tareas trabajan con un orden parcial como $L$. Estas funciones de Python hacen los dos caminos de la lección y comprueban la cuenta de control.
>
> ```python
> J = ["datos", "cadenas", "pantalla", "api",
>      "pruebas", "lanzar"]
> lineas = {("datos", "cadenas"), ("cadenas", "api"),
>           ("api", "pruebas"), ("pantalla", "pruebas"),
>           ("pruebas", "lanzar")}
>
> def cadenas_sin_atajo(R):   # la de la Clase 18
>     return {(x, y, z) for x, y in R for w, z in R
>             if y == w and (x, z) not in R}
>
> def desde_hasse(lineas, A):  # orientar, lazos, atajos
>     R = set(lineas) | {(x, x) for x in A}
>     while cadenas_sin_atajo(R):
>         R |= {(x, z) for x, _, z in cadenas_sin_atajo(R)}
>     return R
>
> def lineas_hasse(R):  # z distinto de x y de y
>     return {(x, y) for x, y in R if x != y and not any(
>             w == x and z not in (x, y) and (z, y) in R
>             for w, z in R)}
>
> L = desde_hasse(lineas, J)
> assert len(L) == 6 + 5 + 7        # lazos + líneas + atajos
> assert not cadenas_sin_atajo(L)   # transitiva
> assert all(x == y or (y, x) not in L for x, y in L)
> assert lineas_hasse(L) == lineas  # ida y vuelta
> assert ("datos", "lanzar") in L   # atajo de cuatro líneas
> paralelas = {(x, y) for x in J for y in J if x < y
>              and (x, y) not in L and (y, x) not in L}
> assert paralelas == {("api", "pantalla"),
>                      ("cadenas", "pantalla"),
>                      ("datos", "pantalla")}
> ```
>
> En `paralelas`, la condición `x < y` compara las palabras en orden alfabético, para contar cada pareja una sola vez.
{: .note }

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Atajo de un orden | $x \prec z \prec y$ para algún $z$ | $z$ distinto de $x$ y de $y$; se busca en la relación |
| Del dígrafo al Hasse | Lazos, atajos, abajo hacia arriba, puntas | Primero comprobar que es un orden |
| Leer el Hasse | $x \preceq y$ si un camino sube siempre de $x$ a $y$ | Estar más arriba no basta; sin línea puede ser atajo |
| Total en el Hasse | Una sola línea vertical | Incomparables no implica ramas |
| Del Hasse a los pares | Orientar, lazos, atajos de cualquier largo | Pares = lazos + líneas + atajos |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Para más práctica, el [Taller 8]({{ '/resources/talleres/taller8/' | relative_url }}) trae los ejercicios 8 y 9 (dibujar el Hasse de la divisibilidad) y 10 (del Hasse a los pares). Dos avisos sobre el taller: su referencia rápida pone los pasos 3 y 4 en otro orden, y aquí se sigue el de Rosen; y sus ejercicios 11 a 13, sobre elementos extremos y cotas, se trabajan después de la [Clase 21]({{ '/lessons/mod3/clase21/' | relative_url }}). Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase20_autoevaluacion/' | relative_url }}), que cubre esta clase y la [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}).

**P1.** La inclusión sobre $\mathcal{P}(\lbrace a, b, c\rbrace )$ es un orden parcial (Rosen, §9.6). Dibuje su Hasse, liste sus atajos y haga la cuenta de control.

**P2.** Dibuje el Hasse de la divisibilidad sobre $\lbrace 1, 2, 5, 10\rbrace $. ¿Es total?

**P3.** Un Hasse sobre $\lbrace 1, 2, 3, 4\rbrace $ tiene tres líneas: de 1 sube a 2, de 2 sube a 3 y de 1 sube a 4, y el 4 está dibujado más arriba que el 3. Liste los pares. ¿Es cierto que $3 \preceq 4$?

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** Los 8 subconjuntos son $\varnothing$, $\lbrace a\rbrace $, $\lbrace b\rbrace $, $\lbrace c\rbrace $, $\lbrace a, b\rbrace $, $\lbrace a, c\rbrace $, $\lbrace b, c\rbrace $ y $\lbrace a, b, c\rbrace $. El Hasse va por niveles, según el número de elementos, y cada línea une dos conjuntos que difieren en un solo elemento: son 12.

<img src="{{ '/assets/images/lessons/mod3/clase20/ej7-hasse.svg' | relative_url }}" alt="Hasse de la inclusión sobre el conjunto potencia de a, b, c, en cuatro niveles. Abajo, el vacío, con líneas a {a}, {b} y {c}. De {a} suben líneas a {a,b} y {a,c}; de {b}, a {a,b} y {b,c}; de {c}, a {a,c} y {b,c}. De {a,b}, {a,c} y {b,c} suben líneas a {a,b,c}, arriba." width="380" style="display: block; margin: 0 auto;">

Los atajos son los pares que difieren en dos o tres elementos: $(\varnothing, \lbrace a, b\rbrace )$, $(\varnothing, \lbrace a, c\rbrace )$, $(\varnothing, \lbrace b, c\rbrace )$, $(\varnothing, \lbrace a, b, c\rbrace )$, $(\lbrace a\rbrace , \lbrace a, b, c\rbrace )$, $(\lbrace b\rbrace , \lbrace a, b, c\rbrace )$ y $(\lbrace c\rbrace , \lbrace a, b, c\rbrace )$. Cuenta de control: $8 + 12 + 7 = 27$ pares. Cuidado con $(\varnothing, \lbrace a, b, c\rbrace )$: si se buscan los atajos en el dibujo mientras se borra, puede quedar sin un camino de dos líneas a la vista; en la relación, $z = \lbrace a\rbrace $ sirve.

**P2.** Los pares son 9: 4 lazos, las líneas 1–2, 1–5, 2–10 y 5–10, y el atajo $(1, 10)$. El Hasse es un rombo con 1 abajo, 2 y 5 en medio y 10 arriba. No es total: $2 \nmid 5$ y $5 \nmid 2$.

**P3.** Los 4 lazos, las líneas $(1, 2)$, $(2, 3)$ y $(1, 4)$, y el atajo $(1, 3)$: 8 pares. No: $3 \preceq 4$ es falso. El 4 está más arriba, pero el único camino de 3 a 4, 3–2–1–4, baja y luego sube.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 9, sección 9.6: *"Partial Orderings"*, apartado *"Hasse Diagrams"* (el procedimiento de los pasos, la figura de $\leq$ sobre $\lbrace 1, 2, 3, 4\rbrace $ y los ejemplos 12 y 13, este último con la inclusión sobre $\mathcal{P}(\lbrace a, b, c\rbrace )$).
- Las [diapositivas de la clase]({{ '/assets/slides/clase17.pdf' | relative_url }}) (Relaciones de orden).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
