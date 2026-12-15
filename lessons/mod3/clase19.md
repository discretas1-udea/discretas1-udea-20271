---
layout: default
title: Relaciones de orden parcial y total
parent: Conjuntos y Relaciones
nav_order: 10
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Ordenar la vitrina
{: .no_toc }
### Orden parcial, poset, comparables y orden total
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}) el equipo buscó las cadenas sin atajo de la relación «$x$ sigue a $y$» y obtuvo tres sugerencias: que ana siga a carla, que beto siga a eva y que frank siga a carla.

## El caso — dos pedidos para la vitrina

La tienda tiene tres planes de suscripción, $N = \lbrace \text{básico}, \text{plus}, \text{pro}\rbrace $, y la relación $P$ de la [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}) dice qué plan tiene cada usuario: ana, carla y eva tienen plus; beto, diego y frank, básico.

1. Producto quiere mostrar los planes en una fila, del más pequeño al más grande. Cada plan incluye estas funciones: básico, el catálogo; plus, el catálogo y las sugerencias; pro, el catálogo, las sugerencias y el envío gratis.
2. Mercadeo quiere ordenar a los usuarios por su plan: $x$ va antes que $y$ si el plan de $x$ es el de $y$ o uno más pequeño.

¿Alguna de las dos relaciones «ordena» en el sentido que define esta clase?

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Reflexiva | Todos los lazos $(x, x)$ están | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte II |
| Antisimétrica y su negación | Entre distintos, nunca ida y vuelta; no lo es si hay $(x, y)$ y $(y, x)$ con $x \neq y$ | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte III |
| Cadena, atajo y transitiva | Toda cadena $(x, y), (y, z)$ tiene su atajo $(x, z)$ | [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}), Parte I |
| $R_4$ y $R_5$ | «$x > y$» y «$x \leq y$» sobre $\lbrace 1, 2, 3, 4\rbrace $ | [Clase 17]({{ '/lessons/mod3/clase17/' | relative_url }}), Parte I |
| Matriz de una relación | Fila del primer elemento, columna del segundo | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte II |
| Divisibilidad | «$a$ divide a $b$», $a \mid b$: $b$ es múltiplo de $a$ | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III, y [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}), Parte IV |
| Identidad | $I_A = \lbrace (x, x) \mid x \in A\rbrace $ | [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}), Parte II |
| Testigo | Para negar un «para todo» basta un caso que falle | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte II |

**Al terminar esta clase, usted podrá:**

- **Decidir** si una relación sobre un conjunto finito es orden parcial, orden total o ninguno, y **justificar** cada «no» con un testigo: falta un lazo, hay ida y vuelta entre distintos, una cadena no tiene su atajo, o hay dos elementos incomparables.
- **Modelar** una situación como relación y **decidir** si es un orden, separando lo que exige la situación de lo que depende de los datos.

Las diapositivas de esta clase son las de [Relaciones de orden]({{ '/assets/slides/clase17.pdf' | relative_url }}) (PDF), hasta el orden total. En las diapositivas, la relación $E$ de la Parte I se llama $R$, y las relaciones $T_1$ y $T_2$ de las Partes II y III se llaman $R_1$ y $R_2$ (Ejemplos 1 y 2).

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — El nombre propio: orden parcial

La [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}) terminó con dos relaciones que comparten tres propiedades: $R_5$, «$x \leq y$» sobre $\lbrace 1, 2, 3, 4\rbrace $, y la divisibilidad sobre el mismo conjunto. Las dos son reflexivas, antisimétricas y transitivas.

> **Orden parcial.** Una relación $R$ sobre un conjunto $A$ es un **orden parcial** si es reflexiva, antisimétrica y transitiva.
{: .important }

$R_5$ y la divisibilidad sobre $\lbrace 1, 2, 3, 4\rbrace $ son órdenes parciales. Para decir que una relación **no** es orden parcial basta un testigo de una sola propiedad que falle.

**Ejemplo resuelto — sin lazos no hay orden.** $R_4$, «$x > y$» sobre $\lbrace 1, 2, 3, 4\rbrace $, es antisimétrica y transitiva ([Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}), Parte II). Pero $(1, 1) \notin R_4$, porque 1 no es mayor que 1: no es reflexiva, así que no es orden parcial. Lo mismo pasa con «$x$ es mayor (de edad) que $y$» sobre un grupo de personas: nadie es mayor que sí mismo.

**Ejemplo resuelto — $E$, «3 divide a $x - y$».** Sobre $A = \lbrace 2, 3, 4, 6, 7, 9\rbrace $, el par $(x, y)$ está en $E$ si $x - y$ es múltiplo de 3. Por ejemplo, $(9, 3) \in E$, porque $9 - 3 = 6 = 3 \cdot 2$, y $(3, 9) \in E$, porque $3 - 9 = -6 = 3 \cdot (-2)$; en cambio, $(2, 7) \notin E$, porque $2 - 7 = -5$ no es múltiplo de 3, es decir, $3 \nmid (2 - 7)$. $E$ tiene 14 pares: los 6 lazos y

$$(3, 6), (6, 3), (3, 9), (9, 3), (6, 9), (9, 6), (4, 7), (7, 4)$$

1. Es reflexiva: $x - x = 0 = 3 \cdot 0$ para todo $x$.
2. Es transitiva: si $x - y$ y $y - z$ son múltiplos de 3, su suma $x - z$ también lo es.
3. **No** es antisimétrica: $(3, 6) \in E$ y $(6, 3) \in E$, con $3 \neq 6$.

$E$ no es orden parcial. Es simétrica: si $x - y$ es múltiplo de 3, también lo es $y - x$.

> **Error común — «reflexiva y transitiva, entonces es un orden».** $E$ es reflexiva y transitiva, y no es orden parcial: le falta la antisimetría. Antes de llamar orden a una relación, revise las **tres** propiedades.
{: .warning }

Cambiar una sola propiedad cambia el tipo de relación. Una relación reflexiva, **simétrica** y transitiva, como $E$, se llama **relación de equivalencia** (Rosen, §9.5); este curso no la desarrolla. Las dos clases no se excluyen: la identidad $I_A$ es reflexiva, simétrica, antisimétrica y transitiva, así que es a la vez equivalencia y orden parcial.

> **Duda frecuente — ¿«parcial» se dice de cada propiedad o de la relación?** De la relación completa. «Orden parcial» es el nombre de la relación que cumple las tres propiedades a la vez; no existe una «reflexividad parcial».
{: .note }

---

# Parte II — Notación: precede, poset y orden estricto

Cuando $R$ es un orden parcial sobre $A$, se escribe $x \preceq y$ en lugar de $(x, y) \in R$.

> **Precede y poset.** Si $x \preceq y$, se dice que $x$ **precede** a $y$. El par $(A, \preceq)$, un conjunto con un orden parcial, se llama **conjunto parcialmente ordenado**, o **poset** (del inglés *partially ordered set*). Si además $x \neq y$, se escribe $x \prec y$ y se dice que $x$ **precede estrictamente** a $y$.
{: .important }

Con esta notación, las tres propiedades se leen así:

- reflexiva: $x \preceq x$ para todo $x \in A$;
- antisimétrica: si $x \preceq y$ y $y \preceq x$, entonces $x = y$;
- transitiva: si $x \preceq y$ y $y \preceq z$, entonces $x \preceq z$.

El símbolo $\preceq$ sirve para cualquier orden parcial; $\leq$ se reserva para el orden usual de los números. Por ejemplo, la divisibilidad sobre $\lbrace 1, 2, 3, 4\rbrace $ es el poset $(\lbrace 1, 2, 3, 4\rbrace , \mid)$, y la inclusión sobre los subconjuntos de un conjunto también es un orden parcial (Rosen, §9.6, Ejemplo 3).

**Ejemplo resuelto — $T_1$ sobre $\lbrace 1, 2, 3\rbrace $.** $T_1 = \lbrace (1, 1), (2, 2), (3, 3), (1, 2), (1, 3)\rbrace $. ¿Es orden parcial?

$$M_{T_1} = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

1. **Reflexiva:** la diagonal es toda 1.
2. **Antisimétrica:** $(1, 2)$ y $(1, 3)$ no tienen regreso; en la matriz, cada 1 fuera de la diagonal tiene un 0 en su espejo.
3. **Transitiva:** de 2 y de 3 solo salen sus lazos, así que toda cadena pasa por un lazo. Son siete: $(1, 1), (1, 1)$; $(1, 1), (1, 2)$; $(1, 1), (1, 3)$; $(1, 2), (2, 2)$; $(1, 3), (3, 3)$; $(2, 2), (2, 2)$, y $(3, 3), (3, 3)$. El atajo de cada una es un par de $T_1$.

$T_1$ es orden parcial: $1 \prec 2$ y $1 \prec 3$.

---

# Parte III — Comparables y orden total

En $T_1$, ni $(2, 3)$ ni $(3, 2)$ están: el orden no dice cuál de los dos va primero.

> **Comparables.** En un poset $(A, \preceq)$, dos elementos $x$ y $y$ son **comparables** si $x \preceq y$ o $y \preceq x$. Si no lo son, son **incomparables**.
{: .important }

> **Orden total.** Un orden parcial $\preceq$ sobre $A$ es un **orden total** si todo par de elementos de $A$ es comparable:
>
> $$\forall x, y \in A,\ x \preceq y \lor y \preceq x$$
>
> Para negarlo basta un testigo: dos elementos incomparables.
{: .important }

- $T_1$ no es total: 2 y 3 son incomparables.
- La divisibilidad sobre $\lbrace 1, 2, 3, 4\rbrace $ no es total: $2 \nmid 3$ y $3 \nmid 2$.
- $(\mathbb{Z}, \leq)$ es total: dados dos enteros, uno siempre es menor o igual que el otro. Por ejemplo, $-5 \leq 0$ y $5 \leq 5$.

**Ejemplo resuelto — $T_2$ sobre $\lbrace 1, 2, 3\rbrace $, en dos partes.** $T_2 = \lbrace (1, 1), (1, 2), (1, 3), (2, 2), (2, 3), (3, 3)\rbrace $.

$$M_{T_2} = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$$

*Parte 1: es orden parcial.* La diagonal es toda 1. Ningún 1 fuera de la diagonal tiene un 1 en su espejo. Su única cadena entre elementos distintos es $(1, 2), (2, 3)$, y su atajo $(1, 3)$ está; las demás pasan por un lazo.

*Parte 2: es total.* Basta revisar los pares de elementos distintos: $(1, 2)$, $(1, 3)$ y $(2, 3)$ están en $T_2$. Así, $T_2$ es «$x \leq y$» sobre $\lbrace 1, 2, 3\rbrace $: $1 \prec 2 \prec 3$.

> **Error común — declarar total sin revisar que sea un orden.** Sobre $\lbrace 1, 2\rbrace $, la relación $\lbrace (1, 1), (2, 2), (1, 2), (2, 1)\rbrace $ hace comparables a todos los pares, pero no es antisimétrica, por $(1, 2)$ y $(2, 1)$. No es orden parcial, así que tampoco es orden total. Si se quita $(2, 1)$, queda el orden total $1 \prec 2$, y si se quita $(1, 2)$, el orden total $2 \prec 1$. El orden total se verifica siempre en las dos partes.
{: .warning }

> **Duda frecuente — ¿la totalidad necesita los lazos?** Los trae ella misma: si se toma $y = x$, la condición dice $x \preceq x$. Además, en la matriz de un orden total, de cada par de casillas espejo fuera de la diagonal exactamente una vale 1: al menos una por la totalidad y no las dos por la antisimetría.
{: .note }

**Verifique usted mismo antes de seguir:** sobre $\lbrace 1, 2, 3\rbrace $, ¿qué par hay que agregar a $T_1$ para que sea un orden total? ¿Hay una sola respuesta?

<details markdown="1">
<summary>Ver respuesta</summary>

Hay dos. Con $(2, 3)$ se obtiene $T_2$: $1 \prec 2 \prec 3$. Con $(3, 2)$ se obtiene $\lbrace (1, 1), (2, 2), (3, 3), (1, 2), (1, 3), (3, 2)\rbrace $: su única cadena entre distintos es $(1, 3), (3, 2)$, con su atajo $(1, 2)$; es el orden total $1 \prec 3 \prec 2$. Agregar los dos pares rompería la antisimetría.

</details>

---

# Parte IV — Modelar con un orden

Como en la [Clase 18]({{ '/lessons/mod3/clase18/' | relative_url }}), Parte IV, ante una situación se pregunta, para cada propiedad: ¿se cumple con cualquier dato posible, o hay datos con los que se cumple y datos con los que no?

**Ejemplo resuelto — las tareas de un proyecto.** Sobre las tareas de un proyecto que se puede terminar, sea $x \preceq y$ si $x = y$ o si $x$ debe estar terminada antes de empezar $y$ (Rosen, §9.6.1, lo usa en su introducción).

1. **Reflexiva**, por el «$x = y$»: la exige la definición.
2. **Transitiva**: si $x$ termina antes de que empiece $y$, y $y$ termina antes de que empiece $z$, entonces $x$ termina antes de que empiece $z$. La exige la situación.
3. **Antisimétrica**: si $x \neq y$, $x$ terminara antes de empezar $y$ y $y$ antes de empezar $x$, ninguna de las dos podría empezar primero, y el proyecto no se podría terminar. La exige la situación.
4. **Total**: depende de los datos. Si cada tarea espera a la anterior, todas son comparables. Si dos tareas no dependen una de la otra, son incomparables: se pueden hacer en paralelo.

**Ejemplo resuelto — los empates.** Sobre un grupo de personas, sea «$x$ nació el mismo día que $y$ o antes». Es reflexiva y transitiva con cualquier dato, y todo par es comparable. La antisimetría depende de los datos:

- si dos personas distintas nacieron el mismo día, cada una está relacionada con la otra: no es antisimétrica y no es orden;
- si no hay dos personas con la misma fecha, es un orden total.

> **Error común — un empate rompe la antisimetría.** Una relación del tipo «$x$ tiene lo mismo o menos que $y$» (edad, precio, nota) relaciona en los dos sentidos a dos elementos distintos con el mismo valor. Con un solo empate deja de ser orden, aunque todos los pares sean comparables.
{: .warning }

---

# 🗂️ Expediente Registro — ordenar la vitrina

*Este bloque aplica —no explica— lo visto en la clase.*

**Pedido 1: los planes en una fila.** Sea $F$ la relación sobre $N$: $(x, y) \in F$ si todas las funciones del plan $x$ están en el plan $y$. Como cada plan agrega funciones al anterior, $F$ tiene 6 pares: los 3 lazos, $(\text{básico}, \text{plus})$, $(\text{básico}, \text{pro})$ y $(\text{plus}, \text{pro})$.

- Es reflexiva, antisimétrica (ningún par entre distintos tiene regreso) y transitiva (la cadena $(\text{básico}, \text{plus}), (\text{plus}, \text{pro})$ tiene su atajo): es orden parcial.
- Los tres pares de planes distintos son comparables: es orden total, básico $\prec$ plus $\prec$ pro. La fila existe.

**Pedido 2: los usuarios por su plan.** Sea $V$ la relación sobre los seis usuarios: $(x, y) \in V$ si el plan de $x$ precede al de $y$ en $F$. $V$ tiene 27 pares: cada uno de los 3 usuarios de básico con los 6 usuarios, y cada uno de los 3 de plus con los 3 de plus.

- Es reflexiva y transitiva, y todo par de usuarios es comparable.
- **No** es antisimétrica: ana y carla tienen plus, así que $(\text{ana}, \text{carla}) \in V$ y $(\text{carla}, \text{ana}) \in V$, con ana $\neq$ carla.

$V$ no es orden: es el error común de los empates. Mercadeo puede mostrar a los usuarios por grupos de plan, pero dentro de un grupo la relación no dice quién va primero. Que haya empates depende de los datos: si cada usuario tuviera un plan distinto, $V$ sería un orden total; con seis usuarios y tres planes, eso no puede pasar.

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Orden parcial | Reflexiva, antisimétrica y transitiva | Revisar las tres; sin lazos no hay orden |
| Poset | $(A, \preceq)$; $x \prec y$ si $x \preceq y$ y $x \neq y$ | $\leq$ es solo el orden de los números |
| Comparables | $x \preceq y$ o $y \preceq x$ | Un par incomparable basta para negar la totalidad |
| Orden total | Orden parcial con todo par comparable | Se verifica en dos partes; la totalidad sola no basta |
| Modelar | ¿Se cumple con todo dato posible? | Un empate rompe la antisimetría |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Para más práctica, el [Taller 8]({{ '/resources/talleres/taller8/' | relative_url }}) trae los ejercicios 1 a 7. Allí $aRb$ significa $(a, b) \in R$, y POSET es lo mismo que poset.

**P1.** Sobre $\lbrace 1, 2, 3, 4\rbrace $, ¿es $Q = \lbrace (1, 1), (2, 2), (3, 3), (4, 4), (1, 3), (2, 4)\rbrace $ un orden parcial? ¿Es total?

**P2.** Sobre $\lbrace 1, 2, 3, 4\rbrace $, ¿es $\lbrace (1, 1), (2, 2), (3, 3), (1, 2), (2, 3), (1, 3)\rbrace $ un orden parcial?

**P3.** La tienda pesa sus productos: lápiz, 10 g; cuaderno, 300 g; termo, 500 g; mochila, 500 g. ¿Es «$x$ pesa lo mismo o menos que $y$» un orden sobre los cuatro productos? ¿Qué parte de la respuesta depende de los datos?

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** Sí es orden parcial. Reflexiva: los cuatro lazos están. Antisimétrica: $(1, 3)$ y $(2, 4)$ no tienen regreso. Transitiva: de 3 y de 4 solo salen sus lazos, así que toda cadena pasa por un lazo y su atajo es un par de $Q$. No es total: 1 y 2 son incomparables (también 1 y 4, 2 y 3, 3 y 4).

**P2.** No: le falta el lazo $(4, 4)$, así que no es reflexiva. Es antisimétrica y transitiva, pero basta una propiedad que falle.

**P3.** No es orden: termo y mochila pesan lo mismo, así que cada uno está relacionado con el otro, y no es antisimétrica. La reflexividad y la transitividad valen con cualquier peso; la antisimetría depende de los datos: si la mochila pesara 600 g, sería un orden total, lápiz $\prec$ cuaderno $\prec$ termo $\prec$ mochila.

</details>

En la [Clase 20]({{ '/lessons/mod3/clase20/' | relative_url }}) se dibuja un orden parcial con el diagrama de Hasse.

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 9, sección 9.6: *"Partial Orderings"* (definición 1, *partial ordering* y *poset*; ejemplos 1 a 4; definición 2, *comparable*; definición 3, *totally ordered*; ejemplos 5 a 7); sección 9.5: *"Equivalence Relations"* (definición 1).
- Las [diapositivas de la clase]({{ '/assets/slides/clase17.pdf' | relative_url }}) (Relaciones de orden).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
