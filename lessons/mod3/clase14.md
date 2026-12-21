---
layout: default
title: N-tuplas y producto cartesiano
parent: Conjuntos y Relaciones
nav_order: 5
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Todos con todos
{: .no_toc }
### N-tuplas; producto cartesiano de dos y de varios conjuntos; potencia cartesiana; cardinalidad del producto
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}) el equipo contó los correos de la campaña sin contar a nadie dos veces: 690, no 870. Todas esas cuentas combinaban conjuntos de un mismo universo, los usuarios registrados. Ahora llegan pedidos que **emparejan** elementos de conjuntos distintos.

## El caso — la tabla de recomendaciones

La tienda tiene seis usuarios registrados, $U = \lbrace \text{ana}, \text{beto}, \text{carla}, \text{diego}, \text{eva}, \text{frank}\rbrace $, y lanza un catálogo piloto de cuatro productos, $K = \lbrace \text{cuaderno}, \text{lápiz}, \text{mochila}, \text{termo}\rbrace $. Mercadeo pide tres cosas:

1. Guardar cada pedido de forma que nadie confunda quién compró, qué compró y cuándo.
2. Una tabla de recomendaciones con **cada** usuario frente a **cada** producto. ¿Cuántas filas tendrá?
3. Beto quiere correr la misma tabla sobre la base completa: 1 000 usuarios, 500 productos y 2 canales de aviso (correo y aplicación). ¿Cuántas filas son? ¿Conviene ejecutarla?

Ni la unión ni la intersección sirven aquí: un usuario y un producto no son elementos del mismo universo. Hace falta un objeto nuevo, en el que **el orden importa**.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Igualdad de conjuntos | Dos conjuntos son iguales si tienen los mismos elementos; el orden y las repeticiones no cuentan | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte I |
| Cardinalidad $\lvert A \rvert$ | Número de elementos distintos de un conjunto finito | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VII |
| Conjunto potencia y cadenas de bits | Si $\lvert A \rvert = n$, $A$ tiene $2^n$ subconjuntos, uno por cada cadena de $n$ bits | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VIII |
| De Morgan | $\neg(p \land q) \equiv \neg p \lor \neg q$ | [Lección 1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II, y [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) |
| Intersección y diferencia | $A \cap B$: los elementos que están en ambos; $A - B$: los que están en $A$ pero no en $B$ | [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}), Partes I y II |
| Disyuntos | Dos conjuntos sin elementos comunes: $A \cap B = \varnothing$. Si $A$ y $B$ son disyuntos, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VI; la suma, [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}), Parte I |
| Inclusión–exclusión | $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ | [Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }}), Parte I |

**Al terminar esta clase, usted podrá:**

- **Distinguir** una n-tupla de un conjunto (orden, repeticiones e igualdad posición por posición) y **representar** un dato como n-tupla, diciendo qué significa cada posición.
- **Construir** el producto cartesiano de dos o más conjuntos finitos pequeños, **decidir** si una tupla pertenece a él y **mostrar con un testigo** que $A \times B$ y $B \times A$ son, en general, distintos.
- **Calcular** cuántos elementos tiene un producto cartesiano de conjuntos finitos sin listarlo, y **modelar** un conteo de un contexto como un producto.

Las diapositivas de esta clase son las de [Producto cartesiano y funciones]({{ '/assets/slides/clase14.pdf' | relative_url }}) (PDF), hasta la cardinalidad del producto. Las relaciones se estudian en la [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}) y las funciones, en la [Clase 16]({{ '/lessons/mod3/clase16/' | relative_url }}).

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — N-tuplas: cuando el orden importa

Un conjunto no guarda orden ni repeticiones: $\lbrace 3, 2, 2027\rbrace $ y $\lbrace 2, 3, 2027\rbrace $ son el mismo conjunto. Pero la fecha 3 de febrero de 2027 no es la fecha 2 de marzo de 2027. Para guardar una fecha hace falta otra cosa.

> **N-tupla.** Para un entero positivo $n$, una **n-tupla** $(a_1, a_2, \dots, a_n)$ es una lista finita de $n$ elementos en un orden fijo. El elemento $a_i$ es su **componente** $i$-ésima. Una 2-tupla se llama **par ordenado** y una 3-tupla, **terna**.
{: .important }

Las tuplas se escriben con **paréntesis** y los conjuntos con **llaves**. La diferencia no es de forma:

| | Conjunto | N-tupla |
|:---|:---|:---|
| ¿Importa el orden? | No: $\lbrace 1, 2, 3\rbrace = \lbrace 3, 2, 1\rbrace $ | Sí: $(1, 2, 3) \neq (3, 2, 1)$ |
| ¿Se permiten repeticiones? | No cuentan: $\lbrace 1, 2, 2\rbrace = \lbrace 1, 2\rbrace $ | Sí: $(1, 2, 2)$ es una terna, distinta del par $(1, 2)$ |
| ¿Cuándo son iguales? | Si tienen los mismos elementos | Si tienen la misma longitud y coinciden **posición por posición** |

> **Igualdad de n-tuplas.** Dos n-tuplas son iguales si y solo si son iguales componente a componente:
>
> $$(a_1, a_2, \dots, a_n) = (b_1, b_2, \dots, b_n) \iff a_1 = b_1 \land a_2 = b_2 \land \cdots \land a_n = b_n$$
>
{: .important }

**Ejemplo resuelto.** Sean $t = (1, 2, 3, 4)$, $u = (1, 2, 3, 4)$ y $w = (1, 2, 3, 5)$. Entonces $t = u$, porque coinciden en las cuatro posiciones, y $t \neq w$, porque la cuarta componente es distinta (4 frente a 5). En esta lección, las tuplas se nombran con minúscula y los conjuntos con mayúscula.

Las componentes de una tupla pueden venir del mismo conjunto, como en $(2.5, -3.1, 7.0)$, con las tres en $\mathbb{R}$, o de conjuntos distintos, como en $(\text{"ana"}, \text{"termo"}, 3)$: un texto, otro texto y un número.

> **Error común — tratar una tupla como un conjunto.** $(1, 2) = (2, 1)$ es falso: el par $(a, b)$ solo es igual al par $(b, a)$ cuando $a = b$. Tampoco se puede escribir $\lbrace 0, 4\rbrace $ cuando se quiere decir el par $(0, 4)$: con llaves se pierde el orden, y $\lbrace 0, 4\rbrace = \lbrace 4, 0\rbrace $.
{: .warning }

> **Duda frecuente — ¿una n-tupla es lo mismo que un vector?** Se parecen mucho: un vector de $\mathbb{R}^3$, como $(2, 3, 3)$, es una terna de números reales. La diferencia está en el contexto. En álgebra lineal los vectores además se suman y se multiplican por números; en este curso basta con la lista ordenada, y el contexto dice qué significa cada posición.
{: .note }

**Verifique usted mismo antes de seguir:** ¿son iguales $(2, 5, 5)$ y $(2, 5)$? ¿Y $\lbrace 2, 5, 5\rbrace $ y $\lbrace 5, 2\rbrace $?

<details markdown="1">
<summary>Ver respuesta</summary>

$(2, 5, 5) \neq (2, 5)$: tienen distinta longitud (una es terna y la otra, par). En cambio, $\lbrace 2, 5, 5\rbrace = \lbrace 5, 2\rbrace $: en un conjunto las repeticiones y el orden no cuentan.

</details>

---

# Parte II — Dónde aparecen las n-tuplas

En cada caso, lo primero es decir **qué significa cada posición**:

| Dato | Tupla | Qué significa cada posición |
|:---|:---|:---|
| Punto del plano | $(3, 2)$ | $(x, y)$: abscisa y ordenada |
| Fecha | $(1, 6, 2025)$ | (día, mes, año): 1 de junio de 2025. $(6, 1, 2025)$ es el 6 de enero |
| Color en pantalla | $(255, 0, 0)$ | (rojo, verde, azul), cada uno de 0 a 255 (8 bits por canal). $(0, 0, 255)$ es azul y $(128, 128, 128)$, gris: la repetición está permitida |
| Fila de una tabla | $(205, \text{"Laura"}, \text{"Gómez"}, 3)$ | (ID, nombre, apellido, semestre) en una tabla de estudiantes: una 4-tupla |
| Imagen de $28 \times 28$ píxeles | Una lista de 784 tonos, leyendo los píxeles fila por fila | Una 784-tupla ($28 \cdot 28 = 784$), como la que recibe un programa que reconoce dígitos escritos a mano |

**Ejemplo resuelto — una imagen binaria.** En una imagen binaria cada píxel es blanco (1) o negro (0). La convención de esta lección es:

- las filas y las columnas se numeran **desde 0**, con el origen en la esquina **superior izquierda**;
- cada píxel se describe con la terna **(fila, columna, tono)**.

<img src="{{ '/assets/images/lessons/mod3/clase14/imagen-binaria.svg' | relative_url }}" alt="Imagen binaria de 2 filas y 3 columnas, con las filas numeradas 0 y 1 a la izquierda y las columnas 0, 1 y 2 arriba. Fila 0: blanco, negro, blanco. Fila 1: negro, blanco, negro. El píxel de la fila 0, columna 0 está marcado con un borde grueso y el rótulo (0, 0, 1); el de la fila 1, columna 2, con el rótulo (1, 2, 0)." width="460" style="display: block; margin: 0 auto;">

La imagen es la matriz de tonos

$$\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}$$

Con la convención:

1. El píxel de la fila 0, columna 0 es blanco: su terna es $(0, 0, 1)$.
2. El píxel de la fila 1, columna 2 es negro: su terna es $(1, 2, 0)$.
3. La imagen completa son seis ternas, una por píxel: $(0, 0, 1)$, $(0, 1, 0)$, $(0, 2, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ y $(1, 2, 0)$.

> **Error común — leer las posiciones en otro orden.** Si se mezcla (fila, columna) con (columna, fila), la terna describe otro píxel o uno que no existe: el píxel de la fila 1, columna 2 escrito como $(2, 1, 0)$ pide una fila 2 que esta imagen no tiene. Muchos programas de dibujo dan la posición como $(x, y)$, es decir, (columna, fila). Ninguna convención es la correcta: lo que no se puede es mezclarlas. Por eso una tupla siempre va acompañada de lo que significa cada posición.
{: .warning }

**Verifique usted mismo antes de seguir:** en la misma imagen, ¿qué terna describe el píxel de la fila 1, columna 1? ¿Es $(0, 1, 1)$ una terna de esta imagen?

<details markdown="1">
<summary>Ver respuesta</summary>

El píxel de la fila 1, columna 1 es blanco: $(1, 1, 1)$. La terna $(0, 1, 1)$ no es de esta imagen: el píxel de la fila 0, columna 1 es negro, así que su terna es $(0, 1, 0)$.

</details>

---

# Parte III — El producto cartesiano de dos conjuntos

> **Producto cartesiano.** Dados dos conjuntos $A$ y $B$, el **producto cartesiano** $A \times B$ es el conjunto de **todos** los pares ordenados cuya primera componente está en $A$ y cuya segunda componente está en $B$:
>
> $$A \times B = \lbrace (a, b) \mid a \in A \land b \in B\rbrace $$
>
> Un par pertenece al producto si **cada** componente está en su conjunto. Por De Morgan, para que **no** pertenezca basta con que **una** componente falle:
>
> $$(a, b) \notin A \times B \iff a \notin A \lor b \notin B$$
>
{: .important }

**Ejemplo resuelto.** Sean $A = \lbrace 0, 1, 2\rbrace $ y $B = \lbrace 4, 5\rbrace $. Una tabla de doble entrada, con una fila por cada elemento de $A$ y una columna por cada elemento de $B$, genera todos los pares sin olvidar ninguno:

| $A \times B$ | $4$ | $5$ |
|:---:|:---:|:---:|
| $0$ | $(0, 4)$ | $(0, 5)$ |
| $1$ | $(1, 4)$ | $(1, 5)$ |
| $2$ | $(2, 4)$ | $(2, 5)$ |

$$A \times B = \lbrace (0, 4), (0, 5), (1, 4), (1, 5), (2, 4), (2, 5)\rbrace $$

Son 3 filas de 2 pares cada una: $\lvert A \times B \rvert = 3 \cdot 2 = 6$. Si se cambia el orden de los factores, las filas son ahora los elementos de $B$:

$$B \times A = \lbrace (4, 0), (4, 1), (4, 2), (5, 0), (5, 1), (5, 2)\rbrace $$

También tiene 6 pares, pero **no es el mismo conjunto**. Un testigo basta para mostrarlo: $(0, 4) \in A \times B$, pero $(0, 4) \notin B \times A$, porque su primera componente, $0$, no está en $B$.

**Pertenencia, paso a paso.** Con los mismos $A$ y $B$:

- $(2, 5) \in A \times B$, porque $2 \in A$ y $5 \in B$.
- $(5, 2) \notin A \times B$, porque $5 \notin A$ (y además $2 \notin B$).
- $(3, 4) \notin A \times B$: $4 \in B$, pero $3 \notin A$, y con una componente que falle es suficiente.

> **Error común — creer que $A \times B = B \times A$ porque tienen el mismo tamaño.** Que $\lvert A \times B \rvert = \lvert B \times A \rvert$ no dice nada sobre sus elementos. Los dos productos solo son iguales en casos especiales: cuando $A = B$, o cuando alguno de los dos conjuntos es vacío (los dos productos son entonces vacíos, como se ve en la Parte V). En cualquier otro caso basta un testigo, como $(0, 4)$ arriba.
{: .warning }

> **Error común — negar la pertenencia con "y".** Para decir que $(a, b) \notin A \times B$ no hace falta que fallen las dos componentes: $(3, 4)$ está fuera aunque $4 \in B$. La negación de $a \in A \land b \in B$ es $a \notin A \lor b \notin B$, no $a \notin A \land b \notin B$.
{: .warning }

**Ejemplo resuelto — combos de desayuno.** Un restaurante arma combos con una comida de $C = \lbrace \text{rosquilla}, \text{arepa}, \text{pan}\rbrace $ y una bebida de $D = \lbrace \text{café}, \text{jugo}\rbrace $. Cada combo es un par (comida, bebida), así que los combos son $C \times D$:

$$C \times D = \lbrace (\text{rosquilla}, \text{café}), (\text{rosquilla}, \text{jugo}), (\text{arepa}, \text{café}), (\text{arepa}, \text{jugo}), (\text{pan}, \text{café}), (\text{pan}, \text{jugo})\rbrace $$

Hay $3 \cdot 2 = 6$ combos.

**Verifique usted mismo antes de seguir:** con $A = \lbrace 1, 2\rbrace $ y $B = \lbrace a, b, c\rbrace $, escriba $A \times B$ y $B \times A$, y dé un testigo de que son distintos.

<details markdown="1">
<summary>Ver respuesta</summary>

$A \times B = \lbrace (1, a), (1, b), (1, c), (2, a), (2, b), (2, c)\rbrace $ y $B \times A = \lbrace (a, 1), (a, 2), (b, 1), (b, 2), (c, 1), (c, 2)\rbrace $. Los dos tienen 6 pares. Un testigo: $(1, a) \in A \times B$, pero $(1, a) \notin B \times A$, porque $1 \notin B$.

</details>

---

# Parte IV — Producto de varios conjuntos y potencia cartesiana

> **Producto cartesiano de $n$ conjuntos.** El producto de $A_1, A_2, \dots, A_n$ es el conjunto de las n-tuplas cuya componente $i$-ésima está en $A_i$:
>
> $$A_1 \times A_2 \times \cdots \times A_n = \lbrace (a_1, a_2, \dots, a_n) \mid a_i \in A_i \text{ para } i = 1, 2, \dots, n\rbrace $$
>
{: .important }

**Ejemplo resuelto — un árbol de decisiones.** Sean $A = \lbrace 1, 2\rbrace $, $B = \lbrace a, b\rbrace $ y $C = \lbrace \bullet, \bigstar\rbrace $. Para formar una terna de $A \times B \times C$ se decide primero la componente de $A$, luego la de $B$ y por último la de $C$. Cada camino del árbol, de la raíz a una hoja, es una terna:

<img src="{{ '/assets/images/lessons/mod3/clase14/arbol-producto.svg' | relative_url }}" alt="Árbol de decisiones. Desde la raíz salen dos ramas, 1 y 2 (primera componente, de A). De cada una salen dos ramas, a y b (segunda componente, de B). De cada una de esas salen dos ramas, punto y estrella (tercera componente, de C). Las 8 hojas, de izquierda a derecha, son las ternas (1, a, punto), (1, a, estrella), (1, b, punto), (1, b, estrella), (2, a, punto), (2, a, estrella), (2, b, punto) y (2, b, estrella)." width="640" style="display: block; margin: 0 auto;">

$$A \times B \times C = \lbrace (1, a, \bullet), (1, a, \bigstar), (1, b, \bullet), (1, b, \bigstar), (2, a, \bullet), (2, a, \bigstar), (2, b, \bullet), (2, b, \bigstar)\rbrace $$

Hay $2 \cdot 2 \cdot 2 = 8$ ternas: 2 ramas, cada una se abre en 2 y cada una de esas en 2. El orden de los factores sigue importando: $B \times A \times C$ también tiene 8 ternas, pero son otras, como $(a, 1, \bullet)$, cuya primera componente viene de $B$.

**Ejemplo resuelto — el tablero de ajedrez.** En la notación del ajedrez, las columnas del tablero se nombran con las letras de la $a$ a la $h$ y las filas con los números del 1 al 8. Aquí las letras son **nombres de columnas**, no conjuntos. Sean $L = \lbrace a, b, c, d, e, f, g, h\rbrace $ las columnas y $N = \lbrace 1, 2, 3, 4, 5, 6, 7, 8\rbrace $ las filas.

<img src="{{ '/assets/images/lessons/mod3/clase14/tablero-caballos.svg' | relative_url }}" alt="Tablero de ajedrez de 8 por 8 con las columnas a a h abajo y las filas 1 a 8 a la izquierda. Cuatro casillas están resaltadas con una C de caballo: b1, g1, b8 y g8, las posiciones iniciales de los caballos." width="380" style="display: block; margin: 0 auto;">

1. Cada casilla es un par (columna, fila): la casilla que los jugadores llaman *b1* es el par $(b, 1)$. El tablero completo es $L \times N$, con $8 \cdot 8 = 64$ casillas.
2. Los caballos empiezan la partida en $b1$, $g1$, $b8$ y $g8$. Ese conjunto también es un producto cartesiano, de una parte de las columnas por una parte de las filas:

   $$\lbrace (b, 1), (b, 8), (g, 1), (g, 8)\rbrace = \lbrace b, g\rbrace \times \lbrace 1, 8\rbrace $$

3. En cambio, las dos casillas $\lbrace (b, 1), (g, 8)\rbrace $ **no** forman un producto cartesiano. Un producto que las contenga debe tener $b$ y $g$ entre las columnas, y $1$ y $8$ entre las filas, así que contendría también $(b, 8)$ y $(g, 1)$, que no están.

**Cómo decidir si un conjunto de tuplas es un producto.** Se reúnen las primeras componentes en un conjunto, las segundas en otro, y así con cada posición. El conjunto de tuplas es un producto cartesiano si y solo si contiene **todas** las combinaciones de esos conjuntos. Basta encontrar una combinación que falte para responder que no.

> **Potencia cartesiana.** El producto de un conjunto consigo mismo $n$ veces se escribe $A^n = A \times A \times \cdots \times A$. Por ejemplo, $\mathbb{R}^2 = \mathbb{R} \times \mathbb{R}$ son los puntos del plano y $\mathbb{R}^3$, los del espacio.
{: .important }

**Ejemplo resuelto — las ternas de bits.** $\lbrace 0, 1\rbrace ^3$ es el conjunto de las ternas de ceros y unos:

$$\lbrace 0, 1\rbrace ^3 = \lbrace (0,0,0), (0,0,1), (0,1,0), (0,1,1), (1,0,0), (1,0,1), (1,1,0), (1,1,1)\rbrace $$

Son las 8 cadenas de bits de `000` a `111` de la [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) (Parte VIII), escritas como ternas: para el conjunto $\lbrace a, b, c\rbrace $, la terna $(1, 0, 1)$ es el subconjunto $\lbrace a, c\rbrace $. También son las 8 filas de la tabla de verdad de una fórmula con tres variables, con 1 para V y 0 para F.

---

# Parte V — Cuántos elementos tiene un producto

> **Cardinalidad del producto cartesiano.** Si $A$, $B$ y $A_1, \dots, A_n$ son conjuntos **finitos** y $n \ge 1$:
>
> $$\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$$
>
> $$\lvert A_1 \times A_2 \times \cdots \times A_n \rvert = \lvert A_1 \rvert \cdot \lvert A_2 \rvert \cdots \lvert A_n \rvert$$
>
> $$\lvert A^n \rvert = \lvert A \rvert^n$$
>
{: .important }

**¿Por qué se multiplica?** En la tabla de doble entrada de la Parte III hay una fila por cada elemento de $A$ y una columna por cada elemento de $B$, y cada casilla es un par distinto: $\lvert A \rvert$ filas de $\lvert B \rvert$ pares cada una. En el árbol de la Parte IV, cada nivel multiplica el número de caminos por el tamaño del conjunto siguiente.

Con esta regla, los ejemplos anteriores se cuentan sin listar: $3 \cdot 2 = 6$ combos, $2 \cdot 2 \cdot 2 = 8$ ternas, $8 \cdot 8 = 64$ casillas y $\lvert \lbrace 0, 1\rbrace ^3 \rvert = 2^3 = 8$.

**Ejemplo resuelto — cuántas imágenes binarias hay.** La imagen de la Parte II tiene $2 \cdot 3 = 6$ píxeles. Allí se describió con seis ternas, una por píxel. Otra forma de escribir la misma imagen es leer sus tonos fila por fila: así, la imagen **completa** es una sola 6-tupla de tonos, $(1, 0, 1, 0, 1, 0)$, es decir, un elemento de $\lbrace 0, 1\rbrace ^6$. Por eso hay $\lvert \lbrace 0, 1\rbrace ^6 \rvert = 2^6 = 64$ imágenes binarias de $2 \times 3$. No son $2 \cdot 3 \cdot 2 = 12$: ese número cuenta las ternas (fila, columna, tono) posibles, y cada terna describe **un píxel**, no una imagen.

**Dos casos límite:**

- **Con el conjunto vacío.** $A \times \varnothing = \varnothing \times A = \varnothing$: si no hay segunda componente posible (o primera, en $\varnothing \times A$), no se puede formar ningún par. Coincide con $\lvert A \rvert \cdot 0 = 0$.
- **Con conjuntos infinitos.** $\mathbb{R}^2$ es una potencia cartesiana, pero la fórmula $\lvert A^n \rvert = \lvert A \rvert^n$ es para conjuntos finitos: $\mathbb{R}$ no tiene un número finito de elementos que multiplicar.

> **Error común — sumar en lugar de multiplicar.** Con 3 comidas y 2 bebidas no hay $3 + 2 = 5$ combos, sino $3 \cdot 2 = 6$: cada comida se combina con **cada** bebida. La suma de cardinalidades sirve para unir conjuntos disyuntos ([Clase 13]({{ '/lessons/mod3/clase13/' | relative_url }})), no para emparejar. Por la misma razón, $A \times \varnothing$ no es $A$: es vacío.
{: .warning }

> **Error común — igualar un conjunto con un número.** Escribir $L \times N = 64$ mezcla dos cosas: $L \times N$ es un conjunto de 64 pares y 64 es su cardinalidad. Lo correcto es $\lvert L \times N \rvert = 64$.
{: .warning }

> **Error común — confundir $A^2$ con $\mathcal{P}(A)$.** Con $A = \lbrace 1, 2, 3\rbrace $, $A^2$ tiene $3^2 = 9$ pares, mientras que $\mathcal{P}(A)$ tiene $2^3 = 8$ subconjuntos. En $\lvert A \rvert^n$ la base es el tamaño de $A$; en $2^{\lvert A \rvert}$, el 2 es la decisión de que cada elemento entre o no entre.
{: .warning }

> **Duda frecuente — ¿el $\times$ del producto cartesiano es el producto cruz de vectores, o el $\cdot$ de la Clase 12?** Ninguno de los dos. El producto cruz es una operación entre dos vectores de $\mathbb{R}^3$ que da otro vector. En la [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}), $A \cdot B$ es la intersección de conjuntos. Aquí, $A \times B$ es un conjunto de pares, y el $\cdot$ de $\lvert A \rvert \cdot \lvert B \rvert$ es la multiplicación de dos **números**.
{: .note }

**Verifique usted mismo antes de seguir:** con $\lvert A \rvert = 3$ y $\lvert B \rvert = 4$, calcule $\lvert A \times B \rvert$, $\lvert B \times A \rvert$, $\lvert A^2 \rvert$, $\lvert A \times B \times \varnothing \rvert$ y $\lvert \mathcal{P}(A) \rvert$.

<details markdown="1">
<summary>Ver respuesta</summary>

$\lvert A \times B \rvert = 3 \cdot 4 = 12$; $\lvert B \times A \rvert = 4 \cdot 3 = 12$ (mismo tamaño, otros pares); $\lvert A^2 \rvert = 3^2 = 9$; $\lvert A \times B \times \varnothing \rvert = 3 \cdot 4 \cdot 0 = 0$; $\lvert \mathcal{P}(A) \rvert = 2^3 = 8$.

</details>

---

# 🗂️ Expediente Registro — todos con todos

*Este bloque aplica —no explica— lo visto en la clase.*

**Pedido 1: guardar un pedido.** El equipo guarda cada pedido como una 5-tupla (usuario, producto, día, mes, año). Ana compró un termo el 3 de febrero de 2027: $(\text{ana}, \text{termo}, 3, 2, 2027)$. Al migrar la tabla, un importador lee las fechas como (mes, día, año) y el pedido aparece el 2 de marzo. El error no está en los datos sino en el significado de las posiciones: hay que declararlo, como en la imagen binaria de la Parte II. Y un conjunto no habría servido: $\lbrace 3, 2, 2027\rbrace = \lbrace 2, 3, 2027\rbrace $.

**Pedido 2: la tabla de recomendaciones.** Cada fila es un par (usuario, producto), así que la tabla es $U \times K$, con $\lvert U \times K \rvert = 6 \cdot 4 = 24$ filas, sin listarlas. El programa que la lee espera primero al usuario: si recibe $K \times U$, la fila $(\text{termo}, \text{ana})$ no le sirve, aunque las dos tablas tengan 24 filas.

**Pedido 3: la escala de Beto.** Con 1 000 usuarios, 500 productos y 2 canales, la tabla completa sería un producto de tres conjuntos: $1\,000 \cdot 500 \cdot 2 = 1\,000\,000$ filas. Ana hace la cuenta **antes** de ejecutar y propone empezar por el catálogo piloto. Después, Beto cruza los 1 000 usuarios con las ofertas relámpago de la semana, $O$, y obtiene 0 filas, no 1 000: esta semana no hay ofertas, $O = \varnothing$, y el producto de cualquier conjunto por $\varnothing$ es vacío.

> **Conexión con computación — el producto en Python y en SQL.** En Python, `itertools.product` genera el producto cartesiano. Se usa sobre **listas**, que tienen un orden fijo: sobre conjuntos de Python, el orden en que salen los pares puede cambiar de una ejecución a otra (los pares son los mismos).
>
> ```python
> from itertools import product
>
> U = ["ana", "beto", "carla",
>      "diego", "eva", "frank"]
> K = ["cuaderno", "lápiz", "mochila", "termo"]
>
> UxK = list(product(U, K))
> assert len(UxK) == len(U) * len(K) == 24
> assert ("ana", "termo") in UxK
> assert ("termo", "ana") not in UxK
>
> assert (3, 2, 2027) != (2, 3, 2027)  # tuplas
> assert {3, 2, 2027} == {2, 3, 2027}  # conjuntos
>
> assert list(product(U, [])) == []    # con el vacío
> bits = list(product([0, 1], repeat=3))
> assert len(bits) == 2 ** 3 == 8
> ```
>
> En SQL, `CROSS JOIN` entre una tabla de 6 usuarios y una de 4 productos devuelve 24 filas, una por cada par. Una consulta que cruza dos tablas y olvida la condición de enlace (por ejemplo, `FROM usuarios, productos` sin `WHERE`) produce el mismo efecto: el millón de filas de Beto.
{: .note }

De las 24 parejas de $U \times K$, solo algunas son compras reales: por ejemplo, $(\text{ana}, \text{termo})$ sí y $(\text{beto}, \text{termo})$ no. Las compras forman un **subconjunto** de $U \times K$. Un subconjunto de un producto cartesiano tiene nombre propio, *relación*, y es el tema de la próxima clase.

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| N-tupla | Lista ordenada: $(a_1, \dots, a_n)$ | Paréntesis, no llaves; el orden y las repeticiones cuentan |
| Igualdad de tuplas | Misma longitud y componente a componente | $(1, 2) \neq (2, 1)$ y $(1, 2, 2) \neq (1, 2)$ |
| Significado de las posiciones | Se declara: (fila, columna, tono), (día, mes, año)… | No mezclar convenciones |
| Producto cartesiano | $A \times B = \lbrace (a, b) \mid a \in A \land b \in B\rbrace $ | En general $A \times B \neq B \times A$ |
| No pertenencia | $(a, b) \notin A \times B \iff a \notin A \lor b \notin B$ | Basta con que falle una componente |
| Potencia cartesiana | $A^n = A \times \cdots \times A$ ($n$ veces) | $\lvert A^2 \rvert \neq \lvert \mathcal{P}(A) \rvert$ en general |
| Cardinalidad | $\lvert A_1 \times \cdots \times A_n \rvert = \lvert A_1 \rvert \cdots \lvert A_n \rvert$, para conjuntos finitos | Se multiplica, no se suma; con $\varnothing$ da 0 |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Para más práctica, resuelva el **Bloque D** del [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}) (ejercicios 9 a 12); puede comprobar cada resultado contando: $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$. Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase14_autoevaluacion/' | relative_url }}).

**P1.** Sean $A = \lbrace x, y, z\rbrace $ y $B = \lbrace 0, 1\rbrace $. Escriba $A \times B$ con una tabla de doble entrada y diga cuántos elementos tiene. ¿Pertenecen $(y, 1)$, $(1, y)$ y $(w, 0)$ a $A \times B$? Justifique cada respuesta.

**P2.** En el tablero de ajedrez de la Parte IV, escriba como un producto cartesiano el conjunto de las cuatro esquinas del tablero, y el de las 16 casillas de las filas 1 y 2.

**P3.** Una contraseña de prueba tiene una vocal minúscula seguida de dos dígitos. Escriba el conjunto de contraseñas como un producto cartesiano y calcule cuántas hay. ¿Es $(3, a, 7)$ una de ellas?

**P4.** Explique con un ejemplo propio por qué $\lvert A \times B \rvert = \lvert B \times A \rvert$ no implica $A \times B = B \times A$, y diga en qué casos los dos productos sí son iguales.

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** $A \times B = \lbrace (x, 0), (x, 1), (y, 0), (y, 1), (z, 0), (z, 1)\rbrace $, con $3 \cdot 2 = 6$ elementos (filas $x$, $y$, $z$; columnas $0$, $1$). $(y, 1) \in A \times B$, porque $y \in A$ y $1 \in B$. $(1, y) \notin A \times B$, porque $1 \notin A$ (ese par está en $B \times A$). $(w, 0) \notin A \times B$, porque $w \notin A$, aunque $0 \in B$.

**P2.** Esquinas: $\lbrace a, h\rbrace \times \lbrace 1, 8\rbrace $, con $2 \cdot 2 = 4$ casillas. Filas 1 y 2: $L \times \lbrace 1, 2\rbrace $, con $8 \cdot 2 = 16$ casillas.

**P3.** Con $V = \lbrace a, e, i, o, u\rbrace $ y $D = \lbrace 0, 1, \dots, 9\rbrace $, las contraseñas son $V \times D \times D$, con $\lvert V \times D \times D \rvert = 5 \cdot 10 \cdot 10 = 500$ elementos. $(3, a, 7)$ no es una de ellas: su primera componente, $3$, no es una vocal (el orden importa).

**P4.** Por ejemplo, con $A = \lbrace 1\rbrace $ y $B = \lbrace 2\rbrace $: $A \times B = \lbrace (1, 2)\rbrace $ y $B \times A = \lbrace (2, 1)\rbrace $ tienen un elemento cada uno, pero $(1, 2) \neq (2, 1)$, así que los productos son distintos. Son iguales solo cuando $A = B$ o cuando $A$ o $B$ es vacío (los dos productos son entonces $\varnothing$).

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 2, sección 2.1: *"Sets"* (n-tuplas y producto cartesiano); capítulo 6, sección 6.1: *"The Basics of Counting"* (regla del producto).
- **[Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }})**, Bloque D, y la **[Autoevaluación de la Clase 14]({{ '/lessons/mod3/clase14_autoevaluacion/' | relative_url }})**.
- Las [diapositivas de la clase]({{ '/assets/slides/clase14.pdf' | relative_url }}) traen además la definición de función y material de consulta que no hace parte de esta lección.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
