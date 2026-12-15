---
layout: default
title: Transitividad y lectura de propiedades en matrices y dígrafos
parent: Conjuntos y Relaciones
nav_order: 9
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — A quién sugerir
{: .no_toc }
### Transitividad y antitransitividad; las tres familias en la matriz y en el dígrafo
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}) el equipo estudió la relación «$x$ sigue a $y$» sobre los usuarios de la tienda:

$$S = \lbrace (\text{ana}, \text{beto}), (\text{beto}, \text{ana}), (\text{beto}, \text{carla}), (\text{carla}, \text{eva}), (\text{eva}, \text{carla}), (\text{frank}, \text{ana}), (\text{frank}, \text{beto})\rbrace $$

Encontró que $S$ es antirreflexiva (nadie se sigue a sí mismo) y que no es ni simétrica ni antisimétrica.

## El caso — la tercera pregunta y un pedido nuevo

1. Si ana sigue a beto y beto sigue a carla, ¿ana sigue a carla?
2. Producto quiere sugerirle a cada usuario a quién seguir: a las personas que siguen aquellos a quienes él sigue, si todavía no las sigue y si no es él mismo.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Dígrafo y lazo | Un vértice por elemento, una flecha por par; $(x, x)$ es un lazo | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte I |
| Reflexividad y simetría | Reflexiva, antirreflexiva, simétrica, antisimétrica y asimétrica | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Partes II a IV |
| Negar frente a «anti» | Negar: existe uno que falla; «anti»: ninguno cumple | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte IV |
| Matriz de una relación | Fila del primer elemento, columna del segundo; 1 si el par está | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte II |
| Divisibilidad y hora siguiente | Dos relaciones sobre un conjunto | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III |
| Vacuidad | Un condicional con antecedente falso es verdadero; por eso $\varnothing \subseteq A$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte V |
| Negar un cuantificador | $\neg \forall x\, P(x) \equiv \exists x\, \neg P(x)$ | [Clase 07]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte IV |

**Al terminar esta clase, usted podrá:**

- **Decidir** si una relación es transitiva o antitransitiva, y **justificar** cada «no» con una cadena cuyos pares estén en la relación.
- **Reconocer** cuándo una propiedad se cumple por vacuidad.
- **Leer** las propiedades de las tres familias en la matriz y en el dígrafo.
- **Modelar** una situación como relación sobre un conjunto y **separar** lo que exige la situación de lo que depende de los datos.

Las diapositivas de esta clase son las mismas de la [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}): [Relaciones (parte 2): propiedades y representaciones]({{ '/assets/slides/clase16.pdf' | relative_url }}) (PDF), desde la transitividad. En las diapositivas, las relaciones $Q_1, \dots, Q_6$ de la Parte IV se llaman $R_1, \dots, R_6$, y las relaciones $R_1, \dots, R_6$ de esta lección, $R, S, T, U, V$ y $W$.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Transitividad

En el dígrafo, dos flechas seguidas, una de $x$ a $y$ y otra de $y$ a $z$, forman un camino de dos pasos.

> **Cadena y atajo.** Una **cadena** de $R$ es un par de pares $(x, y), (y, z) \in R$ en el que el segundo empieza donde termina el primero. Su **atajo** es el par $(x, z)$. Los elementos $x$, $y$ y $z$ no tienen que ser distintos: $(1, 2), (2, 1)$ es una cadena con atajo $(1, 1)$.
{: .important }

> **Transitiva.** Una relación $R$ sobre $A$ es **transitiva** si toda cadena tiene su atajo en $R$:
>
> $$\forall x, y, z \in A,\ \bigl((x, y) \in R \land (y, z) \in R\bigr) \rightarrow (x, z) \in R$$
>
> En el dígrafo, todo camino de dos flechas tiene la flecha directa.
{: .important }

**Ejemplo resuelto — $R_4$, «$x > y$» sobre $\lbrace 1, 2, 3, 4\rbrace $.** $R_4 = \lbrace (2, 1), (3, 1), (3, 2), (4, 1), (4, 2), (4, 3)\rbrace $. Sus cadenas son exactamente cuatro, y todas tienen su atajo:

1. $(3, 2), (2, 1)$: el atajo $(3, 1)$ está en $R_4$.
2. $(4, 2), (2, 1)$: el atajo $(4, 1)$ está en $R_4$.
3. $(4, 3), (3, 1)$: el atajo $(4, 1)$ está en $R_4$.
4. $(4, 3), (3, 2)$: el atajo $(4, 2)$ está en $R_4$.

<img src="{{ '/assets/images/lessons/mod3/clase18/cadena-r4.svg' | relative_url }}" alt="Dígrafo de R4, mayor que, sobre 1, 2, 3 y 4, sin lazos: flechas de 2 a 1, de 3 a 1, de 3 a 2, de 4 a 1, de 4 a 2 y de 4 a 3. En rojo, la cadena de 4 a 3 y de 3 a 2; en verde punteado, su atajo, la flecha de 4 a 2." width="300" style="display: block; margin: 0 auto;">

En la figura, la cadena 4 de la lista va en rojo y su atajo, en verde punteado. $R_4$ es transitiva. También lo es $R_5$, «$x \leq y$»: si $x \leq y$ y $y \leq z$, entonces $x \leq z$.

**Ejemplo resuelto — $R_6 = \lbrace (3, 4)\rbrace $.** Del 4 no sale ninguna flecha, así que $R_6$ no tiene ninguna cadena. La condición de la definición es un condicional cuyo antecedente es falso para todo $x, y, z$: se cumple siempre. $R_6$ es **transitiva por vacuidad**, como $\varnothing \subseteq A$ en la Clase 11.

> **Duda frecuente — ¿un lazo forma una cadena?** Sí. En $\lbrace (1, 1), (1, 2)\rbrace $, el par $(1, 1)$ seguido de sí mismo es una cadena con atajo $(1, 1)$, y $(1, 1), (1, 2)$ es otra, con atajo $(1, 2)$. Los dos atajos están en la relación: es transitiva, pero no por vacuidad, porque sí tiene cadenas.
{: .note }

Al negar, el $\forall$ pasa a $\exists$ y $\neg(p \rightarrow q) \equiv p \land \neg q$:

> **No transitiva.** $R$ es **no transitiva** si alguna cadena no tiene su atajo:
>
> $$\exists x, y, z \in A,\ (x, y) \in R \land (y, z) \in R \land (x, z) \notin R$$
>
{: .important }

- $R_1$: $(3, 4), (4, 1) \in R_1$, pero $(3, 1) \notin R_1$.
- $R_2$: $(2, 1), (1, 2) \in R_2$, pero $(2, 2) \notin R_2$.
- $R_3$: $(2, 1), (1, 4) \in R_3$, pero $(2, 4) \notin R_3$.

> **Error común — un contraejemplo con pares que no están en la relación.** Un contraejemplo de la transitividad solo prueba algo si se comprueban tres cosas:
>
> 1. el primer par $(x, y)$ está en $R$;
> 2. el segundo par está en $R$ y empieza en el **mismo** $y$: es $(y, z)$;
> 3. el atajo $(x, z)$ **no** está en $R$.
>
> Si falla cualquiera de las tres, la cadena no prueba nada, aunque la conclusión «no es transitiva» resulte cierta por otra razón.
{: .warning }

**Verifique usted mismo antes de seguir:** sobre $\lbrace 1, 2, 3\rbrace $, ¿son transitivas? (a) $\lbrace (1, 2), (2, 3), (1, 3)\rbrace $; (b) $\lbrace (1, 2), (2, 3)\rbrace $; (c) $\lbrace (2, 3)\rbrace $.

<details markdown="1">
<summary>Ver respuesta</summary>

(a) Sí: su única cadena, $(1, 2), (2, 3)$, tiene su atajo $(1, 3)$. (b) No: $(1, 2), (2, 3) \in R$, pero $(1, 3) \notin R$. (c) Sí, por vacuidad: del 3 no sale ninguna flecha, así que no hay cadenas.

</details>

---

# Parte II — Antitransitividad y el mapa de las tres familias

> **Antitransitiva.** Una relación $R$ sobre $A$ es **antitransitiva** si ninguna cadena tiene su atajo:
>
> $$\forall x, y, z \in A,\ \bigl((x, y) \in R \land (y, z) \in R\bigr) \rightarrow (x, z) \notin R$$
>
> Este nombre se usa en el curso; Rosen y otros textos de referencia no lo definen.
{: .important }

Dos consecuencias se siguen de la definición:

1. **Un lazo impide la antitransitividad.** Si $(x, x) \in R$, la cadena $(x, x), (x, x)$ exige que su atajo $(x, x)$ no esté en $R$, y sí está. Por eso $R_1$, $R_2$, $R_3$ y $R_5$, que tienen lazos, no son antitransitivas.
2. **Sin cadenas, se cumplen las dos.** $R_6$ no tiene cadenas, así que es transitiva y antitransitiva a la vez, las dos por vacuidad. Y solo las relaciones sin cadenas tienen las dos propiedades.

$R_4$ no es antitransitiva: la cadena $(4, 3), (3, 1)$ tiene su atajo $(4, 1)$.

**Ejemplo resuelto — la hora siguiente.** Sobre $\lbrace 1, \dots, 12\rbrace $, la relación de la [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), $(x, y)$ si $y$ es la hora siguiente a $x$, tiene cadenas como $(1, 2), (2, 3)$. El atajo sería $(1, 3)$, y la hora siguiente a la 1 es la 2, no la 3. Lo mismo pasa con cada cadena: la hora siguiente de la siguiente nunca es la siguiente. La relación es antitransitiva y, por la misma cadena, no transitiva.

**Transitividad y antitransitividad, como la simetría y la antisimetría, no son opuestas:**

| | Antitransitiva | No antitransitiva |
|:---|:---|:---|
| **Transitiva** | $R_6$ (sin cadenas) | $R_4$, $R_5$ |
| **No transitiva** | La hora siguiente | $R_1$, $R_2$, $R_3$ |

> **Error común — creer que «no transitiva» y «antitransitiva» son lo mismo.** $R_2$ es no transitiva, porque la cadena $(2, 1), (1, 2)$ no tiene su atajo, pero no es antitransitiva: tiene el lazo $(1, 1)$. Y una relación sin cadenas no es «no transitiva»: es transitiva por vacuidad.
{: .warning }

**El patrón de las tres familias.** Es la tabla de la Clase 17, con la transitividad agregada. **Negar**: existe uno que falla; «anti»: ninguno cumple.

| Familia | Afirmación | Fórmula o regla |
|:---|:---|:---|
| Reflexividad | Se cumple: reflexiva | $\forall x \in A,\ (x, x) \in R$ |
| | **Negar**: no reflexiva | $\exists x \in A,\ (x, x) \notin R$ |
| | **«Anti»**: antirreflexiva | $\forall x \in A,\ (x, x) \notin R$ |
| Simetría | Se cumple: simétrica | $\forall x, y \in A,\ (x, y) \in R \rightarrow (y, x) \in R$ |
| | **Negar**: no simétrica | $\exists x, y \in A,\ (x, y) \in R \land (y, x) \notin R$ |
| | **«Anti»**: asimétrica | $\forall x, y \in A,\ (x, y) \in R \rightarrow (y, x) \notin R$ |
| Transitividad | Se cumple: transitiva | Toda cadena tiene su atajo |
| | **Negar**: no transitiva | Alguna cadena no tiene su atajo |
| | **«Anti»**: antitransitiva | Ninguna cadena tiene su atajo |

**Las seis relaciones, completas.**

| Relación | Reflexividad | Simetría | Transitividad |
|:---|:---|:---|:---|
| $R_1$ | Ninguna | Ninguna | Ninguna |
| $R_2$ | Ninguna | Simétrica | Ninguna |
| $R_3$ | Reflexiva | Simétrica | Ninguna |
| $R_4$, «$x > y$» | Antirreflexiva | Antisimétrica y asimétrica | Transitiva |
| $R_5$, «$x \leq y$» | Reflexiva | Antisimétrica | Transitiva |
| $R_6$ | Antirreflexiva | Antisimétrica y asimétrica | Transitiva y antitransitiva |

---

# Parte III — Leer todo en la matriz y en el dígrafo

Sea $R$ una relación sobre $A$ con matriz $M_R = [m_{ij}]$, donde $m_{ij}$ es el 0 o el 1 de la fila $i$ y la columna $j$, con las filas y las columnas en el mismo orden. Cada regla vale **si y solo si**:

| Propiedad | En la matriz | En el dígrafo |
|:---|:---|:---|
| Reflexiva | Toda la diagonal es 1 | Todos los vértices tienen lazo |
| Antirreflexiva | Toda la diagonal es 0 | Ningún lazo |
| Simétrica | $m_{ij} = m_{ji}$ para todo $i, j$ | Toda flecha tiene su regreso |
| Antisimétrica | Si $i \neq j$, no valen 1 a la vez $m_{ij}$ y $m_{ji}$ | Entre vértices distintos, nunca ida y vuelta |
| Transitiva | Si $m_{ij} = 1$ y $m_{jk} = 1$, entonces $m_{ik} = 1$ | Todo camino de dos flechas tiene su atajo |

**Ejemplo resuelto.** Una relación sobre $\lbrace 1, 2, 3\rbrace $ tiene la matriz:

$$M_R = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$$

1. La diagonal es toda 1: es reflexiva.
2. La matriz es igual a su reflejo respecto a la diagonal: es simétrica.
3. $m_{12} = m_{21} = 1$ con $1 \neq 2$: no es antisimétrica.
4. $m_{12} = 1$ y $m_{23} = 1$, pero $m_{13} = 0$: la cadena $(1, 2), (2, 3)$ no tiene su atajo, así que no es transitiva.

**Ejemplos resueltos — dos dígrafos sobre $\lbrace a, b, c, d\rbrace $.** Son los Ejemplos 7 y 8 de las diapositivas:

<img src="{{ '/assets/images/lessons/mod3/clase18/ejemplos-7-8.svg' | relative_url }}" alt="Dos paneles con los vértices a, b, c y d, sin lazos. Izquierda, Ejemplo 7: flecha de a a b y flechas en los dos sentidos entre b y d; c no tiene flechas. Derecha, Ejemplo 8: flechas de a a b, de a a c y de c a b; d no tiene flechas." width="620" style="display: block; margin: 0 auto;">

**Ejemplo 7,** $R = \lbrace (a, b), (b, d), (d, b)\rbrace $:

- no hay lazos: es antirreflexiva;
- $(a, b)$ no tiene regreso: no es simétrica;
- $(b, d)$ y $(d, b)$ son ida y vuelta entre vértices distintos: no es antisimétrica;
- $(a, b), (b, d) \in R$, pero $(a, d) \notin R$: no es transitiva. Otra cadena sin atajo: $(b, d), (d, b)$, sin $(b, b)$.

> **Error común — justificar con flechas que no están.** Una justificación equivocada frecuente para el Ejemplo 7 dice: «no es transitiva, porque hay flechas de $a$ a $c$ y de $c$ a $b$, pero no de $a$ a $d$». La conclusión es cierta, pero la justificación falla dos veces: $(a, c)$ y $(c, b)$ no están en $R$, y el atajo de esa cadena sería $(a, b)$, no $(a, d)$. Antes de citar una cadena, compruebe sus tres pasos (Parte I) contra la lista de pares o la matriz.
{: .warning }

**Ejemplo 8,** $R = \lbrace (a, b), (a, c), (c, b)\rbrace $:

- no hay lazos: es antirreflexiva;
- ningún par tiene regreso: es antisimétrica, y como no tiene lazos, asimétrica;
- su única cadena es $(a, c), (c, b)$, y su atajo $(a, b)$ **sí** está en $R$: es transitiva.

> **Error común — concluir sin mirar la lista.** Una lectura apresurada del Ejemplo 8 dice «no es transitiva, porque no hay flecha de $a$ a $b$». Sí la hay: es el primer par de la lista y el 1 de la casilla $(a, b)$ de la matriz. Cada afirmación sobre una flecha se comprueba en la lista de pares.
{: .warning }

---

# Parte IV — Repaso y modelado

**Ejemplo resuelto — $Q_1$ y $Q_2$ sobre $\lbrace 1, 2, 3, 4\rbrace $.** Son los literales (a) y (b) del ejercicio 2 del [Taller 7]({{ '/resources/talleres/taller7/' | relative_url }}):

$$Q_1 = \lbrace (2, 2), (2, 3), (2, 4), (3, 2), (3, 3), (3, 4)\rbrace \qquad Q_2 = \lbrace (1, 1), (1, 2), (2, 1), (2, 2), (3, 3), (4, 4)\rbrace $$

$$M_{Q_1} = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 1 \\ 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

$$M_{Q_2} = \begin{bmatrix} 1 & 1 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

<img src="{{ '/assets/images/lessons/mod3/clase18/q1-q2.svg' | relative_url }}" alt="Dos paneles con los vértices 1, 2, 3 y 4. Izquierda, Q1: lazos en 2 y 3, flechas en los dos sentidos entre 2 y 3, y flechas de 2 a 4 y de 3 a 4; 1 y 4 no tienen lazo y del 1 y del 4 no sale ninguna flecha. Derecha, Q2: lazos en los cuatro vértices y flechas en los dos sentidos entre 1 y 2; no hay más flechas." width="620" style="display: block; margin: 0 auto;">

| | $Q_1$ | $Q_2$ |
|:---|:---|:---|
| Reflexividad | Ninguna: tiene $(2, 2)$ y le falta $(1, 1)$ | Reflexiva: diagonal toda en 1 |
| Simetría | Ninguna: $(2, 4)$ sin $(4, 2)$; $(2, 3)$ y $(3, 2)$ | Simétrica; no antisimétrica por $(1, 2)$ y $(2, 1)$ |
| Transitividad | Transitiva: toda cadena va de $\lbrace 2, 3\rbrace $ a $\lbrace 2, 3, 4\rbrace $, y esos pares están todos | Transitiva: cada cadena queda dentro de $\lbrace 1, 2\rbrace $ o es un lazo |

En $Q_1$, las filas del 1 y del 4 son toda ceros: $\operatorname{dom}(Q_1) = \lbrace 2, 3\rbrace $, aunque la matriz tenga cuatro filas.

**Ejemplo resuelto — la divisibilidad.** Sobre $\lbrace 1, 2, 3, 4\rbrace $, «$a$ divide a $b$» ([Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III) es:

- reflexiva: todo número se divide a sí mismo;
- antisimétrica: si $a$ divide a $b$ y $b$ divide a $a$, con números positivos, entonces $a = b$; y no simétrica: 1 divide a 2, pero 2 no divide a 1;
- transitiva: si $a$ divide a $b$ y $b$ divide a $c$, entonces $a$ divide a $c$.

**Ejemplo resuelto — lo que exige la situación y lo que depende de los datos.** En un grupo de amigos, sea «$x$ le prestó dinero a $y$ este mes». Para cada propiedad se pregunta: ¿se cumple con cualquier dato posible, o hay datos con los que se cumple y datos con los que no?

1. Nadie se presta dinero a sí mismo, así que la relación es antirreflexiva con cualquier dato: la exige la situación.
2. Si Luis le prestó a Marta y Marta no le prestó a Luis, no es simétrica. Si los únicos préstamos fueron de Luis a Marta y de Marta a Luis, sí lo es. Hay datos de las dos clases: la simetría depende de los datos.
3. Si Luis le prestó a Marta y Marta a Nora, nada obliga a que Luis le haya prestado a Nora: sin ese préstamo, no es transitiva. Si el único préstamo fue de Luis a Marta, es transitiva por vacuidad. También depende de los datos.

El caso en que nadie le prestó a nadie también es un dato posible: la relación es $\varnothing$, que es simétrica, antisimétrica, asimétrica, transitiva y antitransitiva por vacuidad. Para mostrar que una propiedad depende de los datos bastan dos situaciones posibles: una en la que se cumple y otra en la que no. La divisibilidad es el caso contrario: sus tres propiedades valen sobre cualquier conjunto de enteros positivos, porque las exige la definición de «divide». En la tienda del Expediente pasa lo mismo que con los préstamos: «$x$ sigue a $y$» es antirreflexiva por una regla de la tienda, pero si es simétrica o transitiva depende de quién siga a quién.

$R_5$, «$x \leq y$», y la divisibilidad comparten tres propiedades: reflexiva, antisimétrica y transitiva. Esa combinación tiene nombre propio y es el tema de la [Clase 19]({{ '/lessons/mod3/clase19/' | relative_url }}).

---

# 🗂️ Expediente Registro — a quién sugerir

*Este bloque aplica —no explica— lo visto en la clase.*

**Pregunta 3: si ana sigue a beto y beto sigue a carla, ¿ana sigue a carla?** No: $(\text{ana}, \text{beto}), (\text{beto}, \text{carla}) \in S$, pero $(\text{ana}, \text{carla}) \notin S$. $S$ es no transitiva. Tampoco es antitransitiva: la cadena $(\text{frank}, \text{ana}), (\text{ana}, \text{beto})$ tiene su atajo, $(\text{frank}, \text{beto})$.

**El pedido de producto.** Las sugerencias son las cadenas sin atajo cuyo primer y último usuario son distintos:

- ana → beto → carla: sugerir que ana siga a carla;
- beto → carla → eva: sugerir que beto siga a eva;
- frank → beto → carla: sugerir que frank siga a carla.

Las cadenas que vuelven al mismo usuario, como ana → beto → ana, no dan sugerencias: nadie se sigue a sí mismo.

Mientras haya un seguimiento mutuo, $S$ nunca será transitiva: la cadena $(\text{ana}, \text{beto}), (\text{beto}, \text{ana})$ exige el lazo $(\text{ana}, \text{ana})$, y la tienda no lo permite.

> **Conexión con computación — las propiedades como funciones.** Cada propiedad es una función de Python que recorre los pares. Las cadenas sin atajo son a la vez los testigos de «no transitiva» y la lista de sugerencias.
>
> ```python
> U = ["ana", "beto", "carla", "diego", "eva", "frank"]
> S = {("ana", "beto"), ("beto", "ana"), ("beto", "carla"),
>      ("carla", "eva"), ("eva", "carla"),
>      ("frank", "ana"), ("frank", "beto")}
>
> def reflexiva(R, A):
>     return all((x, x) in R for x in A)
>
> def antirreflexiva(R, A):
>     return all((x, x) not in R for x in A)
>
> def simetrica(R):
>     return all((y, x) in R for x, y in R)
>
> def antisimetrica(R):
>     # si x != y, el regreso (y, x) no debe estar
>     return all(x == y or (y, x) not in R for x, y in R)
>
> def cadenas_sin_atajo(R):
>     return {(x, y, z) for x, y in R for w, z in R
>             if y == w and (x, z) not in R}
>
> def transitiva(R):
>     return not cadenas_sin_atajo(R)
>
> assert antirreflexiva(S, U) and not reflexiva(S, U)
> assert not simetrica(S) and not antisimetrica(S)
> assert not transitiva(S)
> sugerencias = {(x, z) for x, y, z in cadenas_sin_atajo(S)
>                if x != z}
> assert sugerencias == {("ana", "carla"), ("beto", "eva"),
>                        ("frank", "carla")}
> assert transitiva({(3, 4)})  # por vacuidad
> ```
>
{: .note }

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Cadena y atajo | $(x, y), (y, z)$; atajo $(x, z)$ | $x$, $y$ y $z$ pueden repetirse; un lazo es una cadena consigo mismo |
| Transitiva | Toda cadena tiene su atajo | Sin cadenas, lo es por vacuidad |
| No transitiva | Alguna cadena no tiene su atajo | Los dos pares de la cadena deben estar en $R$ |
| Antitransitiva | Ninguna cadena tiene su atajo | Un lazo la impide; sin cadenas, se cumple junto con la transitividad |
| En la matriz | $m_{ij} = 1$ y $m_{jk} = 1$ ⇒ $m_{ik} = 1$ | Las reglas valen «si y solo si» |
| En el dígrafo | Todo camino de dos flechas tiene la flecha directa | Comprobar cada flecha en la lista de pares |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Para más práctica, el [Taller 7]({{ '/resources/talleres/taller7/' | relative_url }}) trae los ejercicios 2 a 5 (propiedades), 11 a 17 (matrices) y 19 a 21 (dígrafos). Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase18_autoevaluacion/' | relative_url }}), que cubre esta clase y la [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}).

**P1.** Son los literales (c) a (f) del ejercicio 2 del Taller 7, sobre $\lbrace 1, 2, 3, 4\rbrace $. Clasifique cada relación en las tres familias. $Q_3 = \lbrace (2, 4), (4, 2)\rbrace $; $Q_4 = \lbrace (1, 2), (2, 3), (3, 4)\rbrace $; $Q_5 = \lbrace (1, 1), (2, 2), (3, 3), (4, 4)\rbrace $; $Q_6 = \lbrace (1, 3), (1, 4), (2, 3), (2, 4), (3, 1), (3, 4)\rbrace $.

**P2.** Sobre $\lbrace a, b, c, d\rbrace $, clasifique $\lbrace (a, a)\rbrace $ en las tres familias.

**P3.** Sobre $\lbrace a, b, c, d\rbrace $, clasifique $\lbrace (a, d), (b, c)\rbrace $ en las tres familias.

**P4.** Agregue a $Q_4$ los pares que falten, y solo esos, para que sea transitiva. ¿Qué relación conocida resulta?

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** $Q_3$: antirreflexiva; simétrica, y no antisimétrica por $(2, 4)$ y $(4, 2)$; no transitiva, porque $(2, 4), (4, 2)$ no tiene su atajo $(2, 2)$, y antitransitiva, porque sus dos cadenas no tienen atajo. $Q_4$: antirreflexiva; asimétrica, y por tanto antisimétrica; no transitiva, por $(1, 2), (2, 3)$ sin $(1, 3)$, y antitransitiva. $Q_5 = I_A$: reflexiva; simétrica y antisimétrica; transitiva, y no antitransitiva porque tiene lazos. $Q_6$: antirreflexiva; ninguna en la simetría, por $(1, 4)$ sin $(4, 1)$ y por $(1, 3)$ y $(3, 1)$; no transitiva, por $(1, 3), (3, 1)$ sin $(1, 1)$, y no antitransitiva, porque $(1, 3), (3, 4)$ tiene su atajo $(1, 4)$.

**P2.** Ninguna en la reflexividad: tiene el lazo en $a$ y le falta en $b$. Simétrica y antisimétrica, porque solo tiene un lazo; no asimétrica. Transitiva: su única cadena es $(a, a), (a, a)$, y su atajo $(a, a)$ está; no es un caso de vacuidad. No antitransitiva, por el lazo.

**P3.** Antirreflexiva. Asimétrica, y por tanto antisimétrica; no simétrica, por $(a, d)$ sin $(d, a)$. Transitiva y antitransitiva por vacuidad: de $d$ y de $c$ no sale ninguna flecha, así que no hay cadenas.

**P4.** Faltan $(1, 3)$, $(2, 4)$ y, después de agregarlos, $(1, 4)$. Resulta $\lbrace (1, 2), (1, 3), (1, 4), (2, 3), (2, 4), (3, 4)\rbrace $, la relación «$x < y$» sobre $\lbrace 1, 2, 3, 4\rbrace $.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 9, sección 9.1: *"Relations and Their Properties"* (definición 5: *transitive*; ejemplos 10 y 13; ejercicio 3, las relaciones $Q_1$ a $Q_6$); sección 9.3: *"Representing Relations"* (ejemplo 3 y las reglas de la matriz y del dígrafo).
- Las [diapositivas de la clase]({{ '/assets/slides/clase16.pdf' | relative_url }}) (Relaciones, parte 2).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
