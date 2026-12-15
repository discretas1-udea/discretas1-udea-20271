---
layout: default
title: Elementos extremos y cotas
parent: Conjuntos y Relaciones
nav_order: 12
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Elementos extremos y cotas
{: .no_toc }
### Maximales, máximo, cotas y supremo de un orden parcial
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En el Expediente Registro, al final de [Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }}), el equipo dibujó el Hasse de las seis tareas del lanzamiento y encontró que pantalla se puede hacer en paralelo con datos, con cadenas y con api: son incomparables.

## El caso — ¿por dónde se empieza y dónde se termina?

Con el Hasse sobre la mesa, el equipo reparte el trabajo y tiene tres preguntas:

1. ¿Con qué tareas se puede empezar el primer día?
2. ¿Hay una tarea que cierre todo el plan?
3. ¿Cuál es la primera tarea que necesita listas, a la vez, api y pantalla? ¿Hay alguna que deba estar lista antes de las dos?

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Orden parcial, $\preceq$ y $\prec$ | Reflexiva, antisimétrica y transitiva; $x \preceq y$ se lee «$x$ precede a $y$» o «$y$ sigue a $x$», y $x \not\preceq y$ lo niega; $x \prec y$ si $x \preceq y$ y $x \neq y$ | [Relaciones de orden parcial y total]({{ '/lessons/mod3/clase19/' | relative_url }}), Partes I y II |
| Comparables y testigo | $x \preceq y$ o $y \preceq x$; para negar algo basta un testigo | [Relaciones de orden parcial y total]({{ '/lessons/mod3/clase19/' | relative_url }}), Partes I y III |
| Leer el Hasse | $x \preceq y$ si $x = y$ o si un camino sube siempre de $x$ a $y$; estar más arriba no basta | [Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }}), Parte III |
| Punto suelto | Un elemento sin ninguna línea; en el Hasse de $I_A$ todos lo son | [Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }}), Parte III |
| Divisibilidad | $a \mid b$ si $b$ es múltiplo de $a$ | [Relaciones: definición, representaciones y conteo]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III |
| Conjunto potencia | $\mathcal{P}(S)$, todos los subconjuntos de $S$, ordenados por $\subseteq$ | [Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VIII, y [Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }}), ejercicio P1 |

**Al terminar esta lección, usted podrá:**

- **Identificar** los maximales, los minimales, el máximo y el mínimo de un orden parcial finito, por su Hasse o por una regla, y justificar cada «no existe» con un testigo.
- **Hallar** las cotas superiores e inferiores de un subconjunto, su supremo y su ínfimo, y **explicar** por qué no existen, separando «no hay cotas» de «hay cotas, pero ninguna precede a todas las demás» (en el ínfimo, ninguna sigue a todas las demás).
- **Distinguir** maximal de máximo, cota de supremo y «está en $B$» de «está en $A$», y **juzgar** justificaciones, entre ellas las que leen el Hasse por la altura.

Cada ejemplo resuelto y cada ejercicio propuesto dice entre paréntesis qué pide: un cálculo, una justificación o un modelado.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Maximales y minimales

La primera pregunta del caso pide las tareas que no esperan a ninguna otra, por donde se puede empezar; en el otro extremo están las que ninguna otra espera, donde el plan termina. Esos elementos tienen nombre.

En toda la lección, $(A, \preceq)$ es un orden parcial: un poset. Sus elementos extremos son los que no tienen a nadie por encima o por debajo **en el orden**, no en el dibujo.

> **Maximal y minimal.** Un elemento $a \in A$ es **maximal** si ningún elemento de $A$ lo sigue estrictamente, y **minimal** si ningún elemento de $A$ lo precede estrictamente:
>
> $$a \text{ es maximal} \iff \text{no existe } x \in A \text{ con } a \prec x$$
>
> $$a \text{ es minimal} \iff \text{no existe } x \in A \text{ con } x \prec a$$
>
> Puede haber varios maximales y varios minimales.
{: .important }

**En el Hasse.** $a$ es maximal si y solo si **ninguna línea sube desde $a$**, y minimal si y solo si ninguna línea llega a $a$ desde abajo. La razón: si $a \prec x$, el camino que sube de $a$ a $x$ empieza con una línea que sube desde $a$; y una línea que sube de $a$ a $y$ dice $a \prec y$.

**En una situación.** Si el orden es «$x$ debe estar terminada antes de empezar $y$», una tarea minimal es una que no espera a ninguna, y una maximal, una que ninguna otra espera.

**Ejemplo resuelto (cálculo) — $T_5$ sobre $\lbrace a, b, c, d, e\rbrace $.** $T_5$ tiene los 5 lazos y los pares $(a, c)$, $(b, c)$, $(e, b)$, $(e, c)$ y $(e, d)$. Su Hasse, en la Figura 1, tiene cuatro líneas: $a$–$c$, $b$–$c$, $e$–$b$ y $e$–$d$.

<img src="{{ '/assets/images/lessons/mod3/clase21/t5-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de T5. Líneas de a a c, de b a c, de e a b y de e a d. El c está arriba. El a está dibujado más arriba que b, d y e, y el d está más abajo que c y que a." width="340" style="display: block; margin: 0 auto;">

*Figura 1. Diagrama de Hasse de $T_5$.*

- **Maximales: $c$ y $d$.** Ninguna línea sube desde $c$ ni desde $d$.
- **Minimales: $a$ y $e$.** Ninguna línea llega a $a$ ni a $e$ desde abajo.
- $b$ no es ninguna de las dos cosas: $e \prec b$ y $b \prec c$.

> **Error común — buscar los extremos por la altura.** En el dibujo de $T_5$, $a$ está más arriba que $b$, $d$ y $e$, y es minimal; $d$ está más abajo que $c$ y que $a$, y es maximal. Estar más arriba que otro elemento no basta para seguirlo, y estar más abajo no basta para precederlo: deciden las líneas. Para saber si $a$ es maximal, mire si alguna línea sube desde $a$, no si hay puntos dibujados más arriba.
{: .warning }

**Ejemplo resuelto (cálculo) — por una regla, sin dibujo** (Rosen, §9.6, Ejemplo 14). En $(\lbrace 2, 4, 5, 10, 12, 20, 25\rbrace , \mid)$, $x \prec y$ quiere decir que $y$ es otro elemento del conjunto, múltiplo de $x$. Así:

- $a$ es maximal si ningún otro elemento del conjunto es múltiplo de $a$: los maximales son 12, 20 y 25. El 10 no lo es, por el 20; el 4 no lo es, por el 12 y el 20.
- $a$ es minimal si ningún otro elemento del conjunto divide a $a$: los minimales son 2 y 5.

**Ejemplo resuelto (modelado) — los roles de la plataforma.** En la plataforma del equipo, cada rol es un conjunto de permisos:

| Rol | Permisos |
|:---|:---|
| invitado | ver |
| lector | ver, comentar |
| editor | ver, comentar, editar |
| auditor | ver, comentar, registros |
| soporte | ver, registros |

El orden es «el rol $y$ tiene todos los permisos del rol $x$»:

$$x \preceq y \iff \text{permisos}(x) \subseteq \text{permisos}(y)$$

Es un orden parcial porque $\subseteq$ lo es y no hay dos roles con los mismos permisos (eso da la antisimetría).

Paso 1: los maximales son los roles que ningún otro amplía, es decir, ningún otro rol tiene todos sus permisos y alguno más. Son editor y auditor. Soporte no lo es: auditor tiene ver y registros, y además comentar. Lector tampoco: editor tiene sus dos permisos y además editar.

Paso 2: el único minimal es invitado. Su único permiso, ver, lo tiene cada rol, así que invitado precede a todos los demás y nadie lo precede estrictamente. Lector no es minimal, porque invitado lo precede.

**Qué conviene observar.** Soporte tiene menos permisos que editor y, sin embargo, no lo precede: editor no tiene registros. Contar permisos no basta; decide la inclusión, como en el Hasse deciden las líneas y no la altura.

**Su turno.** En $(\lbrace 2, 3, 6, 9, 18, 27\rbrace , \mid)$, halle los maximales y los minimales sin dibujar el Hasse.

<details markdown="1">
<summary>Ver la respuesta</summary>

Los maximales son 18 y 27: ningún otro elemento del conjunto es múltiplo de ellos. El 6 no lo es, por el 18; el 9 no lo es, por el 18 y el 27. Los minimales son 2 y 3: ningún otro elemento del conjunto los divide. El 6 no lo es, porque 2 y 3 lo dividen; el 9 no lo es, por el 3.

</details>

> **Duda frecuente — ¿un elemento puede ser maximal y minimal a la vez?** Sí, y le pasa exactamente al punto suelto: si de $a$ no sube ni baja ninguna línea, nadie lo sigue ni lo precede. En $(\lbrace 2, 4, 5\rbrace , \mid)$ el 5 es suelto: los maximales son 4 y 5, y los minimales, 2 y 5. Al revés, si $a$ tiene alguna línea, o sube una desde $a$ o llega una a $a$, y entonces no es las dos cosas.
{: .note }

---

# Parte II — Máximo y mínimo

Un maximal solo dice que nadie está por encima de él. A veces hace falta más: un elemento que esté por encima de **todos**, como una tarea que cierre todo el plan. Ese elemento, si existe, tiene nombre propio.

> **Máximo y mínimo.** Un elemento $a \in A$ es el **máximo** de $(A, \preceq)$ si todos los elementos de $A$ lo preceden, y es el **mínimo** si precede a todos:
>
> $$a \text{ es el máximo} \iff \forall x \in A\ (x \preceq a)$$
>
> $$a \text{ es el mínimo} \iff \forall x \in A\ (a \preceq x)$$
{: .important }

**Si existe, es único.** Si $a$ y $a'$ son máximos, entonces $a' \preceq a$, porque $a$ es máximo, y $a \preceq a'$, porque $a'$ también lo es. Por la antisimetría, $a = a'$. Por eso se dice **el** máximo (Rosen, §9.6, Ejercicio 40). Con el mínimo es igual.

**Si hay máximo, es el único maximal.** El máximo $m$ es maximal: si $m \prec x$, también $x \preceq m$, y la antisimetría daría $x = m$. Cualquier otro $a$ no es maximal, porque $a \prec m$. Por eso, **dos maximales distintos son un testigo de que no hay máximo**.

**En la divisibilidad.** En $(A, \mid)$, el máximo es un elemento de $A$ que es múltiplo de todos los de $A$, y el mínimo, uno que divide a todos.

**Ejemplo resuelto (cálculo) — $T_6$ sobre $\lbrace a, b, c, d\rbrace $.** Su Hasse, en la Figura 2, tiene las líneas $a$–$c$, $b$–$c$ y $c$–$d$.

<img src="{{ '/assets/images/lessons/mod3/clase21/t6-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de T6. Abajo, a y b, a la misma altura. Líneas de a a c y de b a c. De c sube una línea a d, arriba." width="260" style="display: block; margin: 0 auto;">

*Figura 2. Diagrama de Hasse de $T_6$.*

- **El máximo es $d$:** de cada elemento sube un camino hasta $d$.
- Los minimales son $a$ y $b$. **No hay mínimo:** el testigo son dos minimales distintos, $a$ y $b$. Con el mínimo vale lo mismo que con el máximo: si existe, es el único minimal.

En $T_5$ no hay máximo ni mínimo: tiene dos maximales, $c$ y $d$, y dos minimales, $a$ y $e$.

**Ejemplo resuelto (cálculo) — $(\mathcal{P}(\lbrace a, b, c\rbrace ), \subseteq)$** (Rosen, §9.6, Ejemplo 16). Su Hasse, en la Figura 3, es el del ejercicio P1 de [Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }}).

<img src="{{ '/assets/images/lessons/mod3/clase20/ej7-hasse.svg' | relative_url }}" alt="Hasse de la inclusión sobre el conjunto potencia de a, b, c, en cuatro niveles. Abajo, el vacío, con líneas a {a}, {b} y {c}. De {a} suben líneas a {a,b} y {a,c}; de {b}, a {a,b} y {b,c}; de {c}, a {a,c} y {b,c}. De {a,b}, {a,c} y {b,c} suben líneas a {a,b,c}, arriba." width="380" style="display: block; margin: 0 auto;">

*Figura 3. Diagrama de Hasse de la inclusión sobre $\mathcal{P}(\lbrace a, b, c\rbrace )$.*

- El máximo es $\lbrace a, b, c\rbrace $: todo subconjunto está contenido en él. También es el único maximal.
- El mínimo es $\varnothing$: está contenido en todos. Aquí $\varnothing$ es un elemento del poset, el conjunto vacío, y **sí existe**.

**Ejemplo resuelto (modelado) — un rol con los permisos de todos.** A los cinco roles de la Parte I se agrega admin, con ver, comentar, editar, registros y usuarios.

- **El máximo es admin:** tiene los permisos de todos los roles, así que todos lo preceden.
- **El mínimo es invitado**, como ya se veía en la Parte I: cada rol tiene su único permiso, ver.
- Antes de agregar admin no había máximo: editor y auditor eran dos maximales distintos, y eso es un testigo de que no hay máximo.

> **Duda frecuente — si hay un solo maximal, ¿es el máximo?** En un poset finito, sí. Tome cualquier $x$ y suba por las líneas mientras pueda: como $A$ es finito, en algún momento se detiene, y se detiene en un maximal. Si hay uno solo, llegó a él, así que $x$ lo precede. En un poset infinito puede fallar: en $\mathbb{N} \cup \lbrace w\rbrace $, con el orden de los números en $\mathbb{N}$ y $w$ incomparable con todos, $w$ es el único maximal, porque ningún número lo es, y no es máximo.
{: .note }

> **Error común — tomar un maximal por el máximo.** En $T_5$, $c$ es maximal y está arriba de todo el dibujo, pero no es el máximo: $d \not\preceq c$. Un maximal no tiene a nadie por encima; el máximo tiene a todos por debajo.
{: .warning }

> **Error común — escribir $\varnothing$ o «$\lbrace \, \rbrace $» para decir que no existe.** «El máximo de $T_5$ es $\varnothing$» dice que el máximo es el conjunto vacío, y $\varnothing$ ni siquiera es un elemento de $T_5$; en $\mathcal{P}(\lbrace a, b, c\rbrace )$, $\varnothing$ sí es el mínimo. Cuando un elemento no existe, escriba «no existe». $\varnothing$ va solo cuando la respuesta es un conjunto y está vacío (lo verá en la Parte III).
{: .warning }

**Su turno.** En $(\lbrace 1, 2, 4, 8\rbrace , \mid)$, halle los maximales, los minimales, el máximo y el mínimo.

<details markdown="1">
<summary>Ver la respuesta</summary>

Es un orden total, una sola línea vertical: 1–2–4–8. El 8 es el único maximal y es el máximo; el 1 es el único minimal y es el mínimo.

</details>

---

# Parte III — Cotas

La tercera pregunta del caso ya no es sobre todo el plan, sino sobre dos tareas: para hallar la primera que necesita listas, a la vez, api y pantalla, hay que saber antes cuáles las necesitan, y cuáles deben estar listas antes de las dos. Es una pregunta sobre una parte de $A$: un subconjunto $B \subseteq A$ no vacío.

> **Cota superior y cota inferior.** Sea $B \subseteq A$ no vacío. Un elemento $u \in A$ es una **cota superior** de $B$ si todos los elementos de $B$ lo preceden, y $\ell \in A$ es una **cota inferior** de $B$ si precede a todos los de $B$:
>
> $$u \text{ es cota superior de } B \iff \forall b \in B\ (b \preceq u)$$
>
> $$\ell \text{ es cota inferior de } B \iff \forall b \in B\ (\ell \preceq b)$$
>
> Las cotas se buscan en todo $A$: pueden estar en $B$ o fuera de él.
{: .important }

**En el Hasse.** $u$ es cota superior de $B$ si desde **cada** elemento de $B$ sube un camino hasta $u$, o $u$ es ese elemento; $\ell$ es cota inferior de $B$ si desde $\ell$ sube un camino hasta **cada** elemento de $B$, o $\ell$ es ese elemento.

**En la divisibilidad y en la inclusión.** En $(A, \mid)$, las cotas superiores de $B$ son los elementos de $A$ que son múltiplos de todos los de $B$, y las inferiores, los que dividen a todos. En $(\mathcal{P}(S), \subseteq)$, las cotas superiores de $B$ son los conjuntos que contienen a todos los de $B$, y las inferiores, los que están contenidos en todos.

**Ejemplo resuelto (cálculo) — $T_6$ con $B = \lbrace a, c\rbrace $.**

- **Cotas superiores: $c$ y $d$.** $c$ está en $B$, y es cota porque $a \preceq c$ y $c \preceq c$. $d$ está fuera de $B$.
- **Cota inferior: solo $a$.** $b$ no lo es, porque $b \not\preceq a$.

**Ejemplo resuelto (cálculo) — $T_7$ sobre $\lbrace a, b, c, d, e, f, g, h\rbrace $.** Su Hasse, en la Figura 4, tiene diez líneas: $a$–$c$, $b$–$c$, $c$–$d$, $c$–$e$, $d$–$f$, $d$–$g$, $e$–$f$, $e$–$g$, $f$–$h$ y $g$–$h$. Su máximo es $h$; sus minimales son $a$ y $b$, y no tiene mínimo.

<img src="{{ '/assets/images/lessons/mod3/clase21/t7-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de T7. Abajo, a y b, con líneas que suben a c. De c suben líneas a d y a e. De d y de e suben líneas a f y a g. De f y de g suben líneas a h, arriba." width="280" style="display: block; margin: 0 auto;">

*Figura 4. Diagrama de Hasse de $T_7$.*

- $B_1 = \lbrace a, b\rbrace $: sus cotas superiores son $c$, $d$, $e$, $f$, $g$ y $h$, todo lo que está encima de $a$ y de $b$. No tiene cotas inferiores: nada precede a la vez a $a$ y a $b$. El conjunto de sus cotas inferiores es $\varnothing$.
- $B_2 = \lbrace c, d, e\rbrace $: sus cotas superiores son $f$, $g$ y $h$, y sus cotas inferiores, $a$, $b$ y $c$.

**Ejemplo resuelto (modelado) — un rol para quien edita y audita.** Con los seis roles de la Parte II, una persona debe editar y revisar registros. Se buscan las cotas de $B = \lbrace \text{editor}, \text{auditor}\rbrace $.

- **Cotas superiores: solo admin.** Es el único rol que tiene todos los permisos de editor y todos los de auditor: ningún otro tiene a la vez editar y registros.
- **Cotas inferiores: invitado y lector.** Sus permisos están contenidos en los de editor y en los de auditor. Soporte no lo es, porque editor no tiene registros.

Con estos seis roles, el único que le basta a esa persona es admin, que además puede gestionar usuarios: más privilegio del que necesita. La Parte IV muestra cómo se resuelve.

> **Error común — buscar las cotas solo dentro de $B$.** En $T_6$, quien busca las cotas superiores de $\lbrace a, c\rbrace $ solo en $B$ encuentra $c$ y pierde $d$. Y quien las busca solo fuera de $B$ pierde $c$. Se recorre todo $A$.
{: .warning }

**Su turno.** En $T_7$ (Figura 4), halle las cotas superiores y las cotas inferiores de $B = \lbrace c, f\rbrace $.

<details markdown="1">
<summary>Ver la respuesta</summary>

Las cotas superiores son $f$ y $h$: $f$ está en $B$ y es cota, porque $c \preceq f$ y $f \preceq f$; $h$ está fuera de $B$. $g$ no lo es, porque $f \not\preceq g$. Las cotas inferiores son $a$, $b$ y $c$: desde $a$ y desde $b$ sube un camino hasta $c$ y hasta $f$; $c$ está en $B$ y es cota, porque $c \preceq c$ y $c \preceq f$. Las cotas se buscaron en todo $A$, dentro y fuera de $B$.

</details>

---

# Parte IV — Supremo e ínfimo

Un subconjunto puede tener muchas cotas superiores. La que interesa es la que precede a todas las demás, si existe: en el caso, la tarea que necesita listas todas las de $B$ y a la que esperan todas las otras cotas.

> **Supremo e ínfimo.** El **supremo** de $B$, $\sup B$, es una cota superior $s$ de $B$ que precede a todas las cotas superiores de $B$. El **ínfimo** de $B$, $\inf B$, es una cota inferior $i$ de $B$ a la que preceden todas las cotas inferiores de $B$:
>
> $$
> \begin{aligned}
> s = \sup B \iff {} & s \text{ es cota superior de } B \\
> & \text{y } s \preceq u \text{ para toda cota superior } u
> \end{aligned}
> $$
>
> $$
> \begin{aligned}
> i = \inf B \iff {} & i \text{ es cota inferior de } B \\
> & \text{y } \ell \preceq i \text{ para toda cota inferior } \ell
> \end{aligned}
> $$
>
> Dicho de otro modo: el supremo es el **mínimo** del conjunto de cotas superiores, y el ínfimo, el **máximo** del de cotas inferiores. Por eso, si existen, son únicos (Parte II).
{: .important }

En otros textos, el supremo se llama «mínima cota superior» y el ínfimo, «máxima cota inferior». Ahí «mínima» quiere decir **la menor de todas**, la que precede a todas las demás, no una minimal.

**Ejemplo resuelto (cálculo) — $T_6$ con $B = \lbrace a, c\rbrace $.** Las cotas superiores son $c$ y $d$, y $c \preceq d$: $\sup B = c$. La única cota inferior es $a$: $\inf B = a$.

**Ejemplo resuelto (cálculo) — $T_7$.**

| | $B_1 = \lbrace a, b\rbrace $ | $B_2 = \lbrace c, d, e\rbrace $ |
|:---|:---|:---|
| Cotas superiores | $c$, $d$, $e$, $f$, $g$, $h$ | $f$, $g$, $h$ |
| Supremo | $c$, que no está en $B_1$ | No existe: $f$ y $g$ son incomparables |
| Cotas inferiores | Ninguna: el conjunto es $\varnothing$ | $a$, $b$, $c$ |
| Ínfimo | No existe: no hay cotas inferiores | $c$, que está en $B_2$ |

- **$\sup B_1 = c$:** $c$ precede a todas las cotas superiores de $B_1$.
- **$B_2$ no tiene supremo, aunque tiene cotas superiores.** Un supremo tendría que preceder a $f$, a $g$ y a $h$. $h$ no precede a $f$; $f$ no precede a $g$, ni $g$ a $f$. Ninguna sirve.
- **$\inf B_2 = c$:** las cotas inferiores $a$, $b$ y $c$ preceden a $c$.

**¿El supremo está en $B$?** Solo cuando $B$ tiene máximo (un elemento de $B$ al que preceden todos los de $B$), y entonces el supremo es ese máximo. $B_2$ tiene mínimo, $c$, y por eso su ínfimo está en $B_2$. $B_1$ no tiene máximo, y su supremo, $c$, queda fuera.

> **Error común — decir «no existe» sin el porqué, o con el porqué equivocado.** Hay dos razones distintas para que un supremo o un ínfimo no exista:
>
> 1. no hay cotas: $B_1$ no tiene cotas inferiores, y por eso no tiene ínfimo;
> 2. hay cotas, pero ninguna precede a todas las demás (en el ínfimo, ninguna sigue a todas las demás): $B_2$ tiene las cotas superiores $f$, $g$ y $h$, y no tiene supremo.
>
> En $B_2$, $f$ y $g$ son cotas sin otra cota debajo, y aun así ninguna es el supremo: el supremo tiene que preceder a **todas** las cotas superiores, no solo no tener otra debajo. Con el ínfimo es al revés: tiene que seguir a todas las cotas inferiores, no solo no tener otra encima.
{: .warning }

**Ejemplo resuelto (cálculo) — en $\mathcal{P}(\lbrace a, b, c\rbrace )$, con $B = \lbrace \lbrace a\rbrace , \lbrace b\rbrace \rbrace $.**

- Las cotas superiores son los conjuntos que contienen a $\lbrace a\rbrace $ y a $\lbrace b\rbrace $: $\lbrace a, b\rbrace $ y $\lbrace a, b, c\rbrace $. El supremo es $\lbrace a, b\rbrace $.
- La única cota inferior es $\varnothing$, el conjunto vacío, que está contenido en los dos. El ínfimo existe y es $\varnothing$.

**Ejemplo resuelto (modelado) — el rol justo.** Siga con los seis roles de la Parte II y $B = \lbrace \text{editor}, \text{auditor}\rbrace $.

Paso 1: la única cota superior es admin, así que $\sup B = \text{admin}$. El supremo existe, pero da demasiado privilegio. Las cotas inferiores son invitado y lector, e invitado precede a lector: $\inf B = \text{lector}$, cuyos permisos son justo los que comparten editor y auditor.

Paso 2: ningún rol tiene exactamente los permisos de editor y de auditor juntos: ver, comentar, editar y registros. El equipo crea revisor, con esos cuatro. Revisor es cota superior de $B$, y sus permisos están contenidos en los de cualquier otro rol que tenga todos los de editor y de auditor (aquí, admin). Por eso, con los siete roles, $\sup B = \text{revisor}$. Agregar un rol cambió el supremo, porque las cotas se buscan en todo $A$.

Paso 3: si ya existiera un rol con esos cuatro permisos, ya sería el supremo y no haría falta otro. Uno nuevo igual rompería la antisimetría: dos roles distintos con los mismos permisos se precederían el uno al otro.

Paso 4: el supremo puede no existir. Suponga que, en lugar de revisor, existen exportador (ver, comentar, editar, registros y exportar) e informador (ver, comentar, editar, registros, informes y usuarios), y que admin tiene además exportar e informes. Las cotas superiores de $B$ son exportador, informador y admin. Exportador e informador son incomparables, así que ninguno precede al otro, y admin no precede a ninguno de los dos: **no existe** el supremo. Es la segunda razón del Error común de esta Parte: hay cotas, pero ninguna precede a todas las demás.

**Qué conviene observar.** El supremo no es «la cota superior con menos permisos»: es la cota superior cuyos permisos están contenidos en los de **todas** las demás cotas superiores. Exportador es la cota superior con menos permisos, y no es el supremo: informador no tiene exportar. Tener menos permisos no basta.

**Su turno.** En $T_7$, halle el supremo y el ínfimo de $\lbrace c, f\rbrace $ y de $\lbrace f, g\rbrace $. Si alguno no existe, diga cuál de las dos razones lo explica.

<details markdown="1">
<summary>Ver la respuesta</summary>

- $\lbrace c, f\rbrace $: las cotas superiores son $f$ y $h$, y $f \preceq h$, así que $\sup \lbrace c, f\rbrace = f$, que está en el subconjunto. Las cotas inferiores son $a$, $b$ y $c$, y las tres preceden a $c$: $\inf \lbrace c, f\rbrace = c$.
- $\lbrace f, g\rbrace $: la única cota superior es $h$, así que $\sup \lbrace f, g\rbrace = h$, que está fuera del subconjunto. Las cotas inferiores son $a$, $b$, $c$, $d$ y $e$. Un ínfimo tendría que seguir a $d$ y a $e$; $d$ no sigue a $e$, ni $e$ a $d$, y $a$, $b$ y $c$ están debajo de los dos. Ninguna sirve: hay cotas, pero ninguna sigue a todas las demás, así que **no existe** el ínfimo.

</details>

---

# 🗂️ Expediente Registro — el cierre del lanzamiento

*Este bloque aplica —no explica— lo visto en la lección.*

Sea $J$ el conjunto de las seis tareas y $L$ el orden «$x = y$, o $x$ debe estar terminada antes de empezar $y$», con las 5 líneas que se dibujaron en [Diagramas de Hasse]({{ '/lessons/mod3/clase20/' | relative_url }}), en su Expediente, y que muestra la Figura 5.

<img src="{{ '/assets/images/lessons/mod3/clase20/lanzamiento-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de las tareas del lanzamiento. A la izquierda, de abajo hacia arriba, datos, cadenas y api, unidas por líneas. A la derecha, pantalla, sola, a la altura de cadenas. Las líneas de api y de pantalla suben a pruebas, y de pruebas sube una línea a lanzar, arriba." width="360" style="display: block; margin: 0 auto;">

*Figura 5. Diagrama de Hasse de las seis tareas del lanzamiento.*

**Pregunta 1: con qué se empieza.** Con las minimales, datos y pantalla. Pantalla está dibujada a la altura de cadenas, más arriba que datos, y es minimal: ninguna línea le llega desde abajo. No hay una tarea mínima: datos y pantalla son incomparables.

**Pregunta 2: qué cierra el plan.** Lanzar es el máximo: desde cada tarea sube un camino hasta lanzar.

**Pregunta 3: la primera tarea que necesita api y pantalla.** Con $B = \lbrace \text{api}, \text{pantalla}\rbrace $:

- las cotas superiores son pruebas y lanzar, y el supremo es pruebas, que no está en $B$;
- no hay cotas inferiores: ninguna tarea tiene que estar lista antes de las dos a la vez. Pantalla no espera a ninguna, así que lo único que la precede es la misma pantalla, y pantalla no precede a api. El conjunto de cotas inferiores es $\varnothing$, y no hay ínfimo.

Las cotas inferiores de $\lbrace \text{pruebas}\rbrace $ son datos, cadenas, api, pantalla **y pruebas**: todo lo que debe estar listo antes, y la misma pruebas, porque $\text{pruebas} \preceq \text{pruebas}$.

**La auditoría.** Seguridad pide una tarea más, auditoría, que espera a api y a pantalla; lanzar espera también a auditoría. El nuevo orden sobre las siete tareas tiene 8 líneas (Figura 6).

<img src="{{ '/assets/images/lessons/mod3/clase21/j2-hasse.svg' | relative_url }}" alt="Diagrama de Hasse de las tareas con la auditoría. A la izquierda, de abajo hacia arriba, datos, cadenas y api, unidas por líneas. A la derecha, pantalla, sola, a la altura de cadenas. De api y de pantalla suben líneas a pruebas y a auditoría, que están a la misma altura. De pruebas y de auditoría suben líneas a lanzar, arriba." width="420" style="display: block; margin: 0 auto;">

*Figura 6. Diagrama de Hasse de las siete tareas, con la auditoría.*

Ahora $\lbrace \text{api}, \text{pantalla}\rbrace $ tiene tres cotas superiores, pruebas, auditoría y lanzar, y **ningún supremo**: pruebas y auditoría son incomparables, así que ninguna precede a la otra. Es el segundo caso de «no existe»: hay cotas, pero ninguna precede a todas. El equipo ya no tiene una «primera tarea» que necesite las dos: tiene dos.

> **Conexión con computación — extremos y cotas en Python.** Estas funciones calculan todo lo de la lección. `None` quiere decir «no existe»; `set()`, el conjunto vacío.
>
> ```python
> J = ["datos", "cadenas", "pantalla", "api",
>      "pruebas", "lanzar"]
> lineas = {("datos", "cadenas"), ("cadenas", "api"),
>           ("api", "pruebas"), ("pantalla", "pruebas"),
>           ("pruebas", "lanzar")}
>
> def desde_hasse(lineas, A):  # orientar, lazos y atajos (Diagramas de Hasse, Parte IV)
>     R = set(lineas) | {(x, x) for x in A}
>     while True:
>         nuevos = {(x, z) for x, y in R for w, z in R
>                   if y == w and (x, z) not in R}
>         if not nuevos:
>             return R
>         R |= nuevos
>
> def maximales(A, R):
>     return {a for a in A
>             if not any(x != a and (a, x) in R for x in A)}
>
> def minimales(A, R):
>     return {a for a in A
>             if not any(x != a and (x, a) in R for x in A)}
>
> def maximo(A, R):
>     c = [a for a in A if all((x, a) in R for x in A)]
>     return c[0] if c else None
>
> def minimo(A, R):
>     c = [a for a in A if all((a, x) in R for x in A)]
>     return c[0] if c else None
>
> def cotas_sup(B, A, R):  # se buscan en todo A
>     return {u for u in A if all((b, u) in R for b in B)}
>
> def cotas_inf(B, A, R):
>     return {v for v in A if all((v, b) in R for b in B)}
>
> def supremo(B, A, R):  # mínimo de las cotas superiores
>     return minimo(cotas_sup(B, A, R), R)
>
> def infimo(B, A, R):   # máximo de las cotas inferiores
>     return maximo(cotas_inf(B, A, R), R)
>
> L = desde_hasse(lineas, J)
> assert maximo(J, L) == "lanzar"
> assert minimales(J, L) == {"datos", "pantalla"}
> assert minimo(J, L) is None
> B = {"api", "pantalla"}
> assert cotas_sup(B, J, L) == {"pruebas", "lanzar"}
> assert supremo(B, J, L) == "pruebas"
> assert cotas_inf(B, J, L) == set()
> assert infimo(B, J, L) is None
>
> J2 = J + ["auditoria"]
> D = desde_hasse(lineas | {("api", "auditoria"),
>                           ("pantalla", "auditoria"),
>                           ("auditoria", "lanzar")}, J2)
> assert cotas_sup(B, J2, D) == {"pruebas", "auditoria",
>                                "lanzar"}
> assert supremo(B, J2, D) is None
> ```
>
> Si `supremo` usara `minimales` en lugar de `minimo`, con `J2` devolvería `{"pruebas", "auditoria"}`: dos elementos, un conjunto, y no un supremo.
{: .tip }

Con este caso se cierra el módulo 3; el [índice del módulo]({{ '/lessons/mod3/' | relative_url }}) reúne todas sus lecciones. Detrás de cada respuesta de este caso hay preguntas como «¿$x$ precede a $y$?», que tienen respuesta sí o no: un valor de verdad. Queda una pregunta para el módulo 4: ¿cómo representa y combina una computadora esos valores?

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Maximal y minimal | Ninguna línea sube desde $a$; ninguna línea llega a $a$ desde abajo | No hace falta que sea el más alto (o el más bajo) del dibujo; puede haber varios |
| Máximo y mínimo | Todos preceden a $a$; $a$ precede a todos | Si existe, es único; el máximo es el único maximal, y el mínimo, el único minimal |
| Cota superior de $B$ | $u \in A$ con $b \preceq u$ para todo $b \in B$ | Se busca en todo $A$, dentro y fuera de $B$ |
| Cota inferior de $B$ | $\ell \in A$ con $\ell \preceq b$ para todo $b \in B$ | También en todo $A$, dentro y fuera de $B$ |
| Supremo e ínfimo | El mínimo de las cotas superiores; el máximo de las inferiores | No existe si no hay cotas, o si ninguna precede a todas (en el ínfimo, ninguna sigue a todas) |
| «No existe» y $\varnothing$ | $\varnothing$ es el conjunto vacío: una lista de respuestas vacía o, en $\mathcal{P}(S)$, un elemento | Para un elemento que no existe se escribe «no existe» |

## Ejercicios propuestos

Los ejercicios van agrupados por la Parte que practican, y cada uno dice si pide un cálculo, una justificación o un modelado; los marcados «reto» son más exigentes. Las respuestas están en el solucionario, justo debajo, con la solución completa de los de justificación. P7 y P10 usan las tareas del Expediente: resuélvalos después de leerlo. Para más práctica, el [Taller 8]({{ '/resources/talleres/taller8/' | relative_url }}) trae en su Bloque D los ejercicios 11 a 13. Tres avisos sobre su notación: allí $S$ es el poset y $A$ el subconjunto, que aquí son $A$ y $B$; los ejercicios 11 y 13 dicen «elemento mayor» y «elemento menor» por máximo y mínimo; y llama «elementos distinguidos» a los extremos y a las cotas. Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase21_autoevaluacion/' | relative_url }}).

**Parte I — Maximales y minimales**

**P1.** *(cálculo)* En $(\lbrace 2, 3, 4, 6, 8, 9\rbrace , \mid)$, halle los maximales y los minimales sin dibujar el Hasse.

**P2.** *(justificación)* En el mismo poset, dé un testigo de que 4 no es maximal. ¿Hay otro?

**Parte II — Máximo y mínimo**

**P3.** *(cálculo)* En $(\lbrace 1, 2, 3, 5, 6, 10, 15, 30\rbrace , \mid)$, los divisores de 30, halle el máximo y el mínimo.

**P4.** *(justificación · reto)* Demuestre que si un poset tiene mínimo, ese mínimo es su único minimal. La Parte II lo muestra para el máximo.

**Parte III — Cotas**

**P5.** *(cálculo)* En $T_7$ (Figura 4), halle las cotas superiores y las cotas inferiores de $\lbrace d, g\rbrace $.

**P6.** *(modelado)* Con los seis roles de la Parte II, halle las cotas superiores y las cotas inferiores de $\lbrace \text{editor}, \text{soporte}\rbrace $.

**P7.** *(justificación)* Un compañero escribió esta función:

```python
def cotas_sup_mal(B, A, R):
    return {u for u in B if all((b, u) in R for b in B)}
```

¿Qué devuelve con $L$ y $B = \lbrace \text{api}, \text{pantalla}\rbrace $? ¿Y con $T_6$ y $B = \lbrace a, c\rbrace $? ¿Qué error de la Parte III comete y cómo se corrige?

**Parte IV — Supremo e ínfimo**

**P8.** *(cálculo)* En $(\mathcal{P}(\lbrace a, b, c\rbrace ), \subseteq)$, halle las cotas superiores e inferiores, el supremo y el ínfimo de $B = \lbrace \lbrace a, b\rbrace , \lbrace b, c\rbrace \rbrace $.

**P9.** *(justificación · reto)* Demuestre que si $B$ tiene máximo $m$, entonces $\sup B = m$.

**P10.** *(modelado)* Al lanzamiento de seis tareas (Figura 5) se agrega la tarea anuncio, que espera a pantalla, y ninguna tarea espera al anuncio. ¿Cuáles son ahora los maximales, los minimales y el máximo? Halle las cotas superiores e inferiores, el supremo y el ínfimo de $\lbrace \text{pruebas}, \text{anuncio}\rbrace $. Justifique cada «no existe».

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** Los maximales son 6, 8 y 9: ningún otro elemento del conjunto es múltiplo de ellos. Los minimales son 2 y 3: ningún otro elemento del conjunto los divide. El 2 no es maximal, por el 4, el 6 y el 8; el 3, por el 6 y el 9; el 4, por el 8. El 4 no es minimal, por el 2; el 6, por el 2 y el 3; el 8, por el 2 y el 4; el 9, por el 3.

**P2.** El 8, y es el único: $4 \mid 8$ y $8 \neq 4$, así que $4 \prec 8$. Ningún otro elemento del conjunto es múltiplo de 4: el 12 lo es, pero no está en el conjunto. El 2 no sirve como testigo: precede a 4, no lo sigue.

**P3.** El máximo es 30, que es múltiplo de todos, y el mínimo es 1, que divide a todos.

**P4.** Sea $m$ el mínimo. Primero, $m$ es minimal: si existiera $x$ con $x \prec m$, sería $x \preceq m$ y $x \neq m$; como $m$ es el mínimo, también $m \preceq x$, y por la antisimetría $x = m$, lo que contradice $x \neq m$. Segundo, ningún otro elemento es minimal: si $a \neq m$, como $m \preceq a$, se tiene $m \prec a$, y $m$ es un testigo de que $a$ no es minimal. Por lo tanto, $m$ es el único minimal.

**P5.** Las cotas superiores son $g$, que está en el conjunto, y $h$; $f$ no lo es, porque $g \not\preceq f$. Las inferiores son $a$, $b$, $c$ y $d$, que también está en el conjunto; $e$ no lo es, porque $e \not\preceq d$.

**P6.** La única cota superior es admin: editor tiene editar y soporte tiene registros, y solo admin tiene los dos. La única cota inferior es invitado. Lector no lo es, porque soporte no tiene comentar.

**P7.** Con $L$ devuelve `set()`, aunque las cotas superiores son pruebas y lanzar; con $T_6$ devuelve `{"c"}` y pierde $d$. Busca las cotas solo dentro de $B$: recorre `u in B` en lugar de `u in A`. Se corrige cambiando `for u in B` por `for u in A`.

**P8.** El único conjunto que contiene a $\lbrace a, b\rbrace $ y a $\lbrace b, c\rbrace $ es $\lbrace a, b, c\rbrace $: es la única cota superior y el supremo. Las cotas inferiores son los conjuntos contenidos en los dos: $\varnothing$ y $\lbrace b\rbrace $. Como $\varnothing \subseteq \lbrace b\rbrace $, el ínfimo es $\lbrace b\rbrace $.

**P9.** Sea $m$ el máximo de $B$: $m \in B$ y $b \preceq m$ para todo $b \in B$. Lo segundo dice que $m$ es cota superior de $B$. Si $u$ es cualquier cota superior de $B$, como $m \in B$, se tiene $m \preceq u$. Así, $m$ es una cota superior que precede a todas las cotas superiores: $\sup B = m$. También vale al revés: si $\sup B$ está en $B$, es el máximo de $B$. Y con el ínfimo es igual: si $B$ tiene mínimo, ese mínimo es $\inf B$.

**P10.** Los maximales son lanzar y anuncio: nadie espera a ninguna de las dos. Ya no hay máximo: son dos maximales distintos. Los minimales siguen siendo datos y pantalla. $\lbrace \text{pruebas}, \text{anuncio}\rbrace $ no tiene cotas superiores: ninguna tarea espera a las dos, y ninguna de las dos espera a la otra (pruebas no espera a anuncio, ni anuncio a pruebas), así que tampoco sirven ellas mismas. Sin cotas superiores, no tiene supremo. Su única cota inferior es pantalla, que precede a pruebas y a anuncio; datos precede a pruebas pero no a anuncio. El ínfimo es pantalla.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 9, sección 9.6: *"Partial Orderings"*, apartado *"Maximal and Minimal Elements"* (las definiciones de maximal, máximo, cota, supremo e ínfimo; el ejemplo 14, la divisibilidad sobre $\lbrace 2, 4, 5, 10, 12, 20, 25\rbrace $; el ejemplo 16, la inclusión sobre los subconjuntos de un conjunto; los ejemplos 18 y 19, cotas, supremo e ínfimo, y los ejercicios 40 y 41, la unicidad del máximo y su relación con los maximales).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
