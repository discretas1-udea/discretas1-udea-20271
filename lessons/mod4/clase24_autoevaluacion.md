---
layout: default
title: Autoevaluación 24 - 4.3 Álgebra booleana
parent: 4.3 Álgebra booleana
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Álgebra booleana
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 4: Álgebra de Boole
{: .no_toc }

*Complemento de práctica de: [4.3 Álgebra booleana]({{ '/lessons/mod4/clase24/' | relative_url }})*

Ningún ítem repite los ejemplos de la lección: las funciones y las expresiones son otras, aunque ejerciten los mismos procedimientos. En cada demostración, cite la ley con su columna y la línea en la que se aplica, como en la lección. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) Calcule $0 \cdot 1' + 1$ y $(1 + 0)' \cdot 1$.
- (b) Traduzca la igualdad $1 \cdot 0' + 0 = 1$ a una equivalencia de la lógica proposicional.
- (c) Traduzca la equivalencia $\neg(V \land F) \equiv V$ a una igualdad del álgebra booleana.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $0 \cdot 1' + 1 = 0 \cdot 0 + 1 = 0 + 1 = 1$. Y $(1 + 0)' \cdot 1 = 1' \cdot 1 = 0 \cdot 1 = 0$.

(b) $(V \land \neg F) \lor F \equiv V$: el 1 es $V$, el 0 es $F$, el producto es $\land$, la suma es $\lor$, la prima es $\neg$ y el $=$ pasa a $\equiv$.

(c) $(1 \cdot 0)' = 1$, con $=$ y no con $\equiv$. Comprobación: $(1 \cdot 0)' = 0' = 1$.

*Si falló (a): 4.2, Parte III (el orden de las operaciones). Si falló (b) o (c): 4.3, Parte I.*

</details>

---

## Serie 1 — Funciones y representaciones

**Ítem 2**

¿Cuáles de estas reglas son funciones booleanas de grado 2 o de grado 1? Justifique cada respuesta.

- (a) $F(x, y) = xy$.
- (b) $P(x, y) = x \cdot y + 1$, con la suma y el producto de números.
- (c) $N(x) = 1 - x$, con la resta de números.
- (d) Una regla $R$ que a la pareja $(0, 0)$ le asigna 0 y también 1, y a las otras tres parejas les asigna 1.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Sí: a cada pareja de $B^2$ le asigna una sola salida, y las cuatro salidas (0, 0, 0, 1) están en $B$.

(b) No: $P(1, 1) = 1 \cdot 1 + 1 = 2$, que no está en $B$.

(c) Sí: $N(0) = 1$ y $N(1) = 0$, una salida en $B$ para cada entrada. Es el complemento, $x'$.

(d) No: a la pareja $(0, 0)$ le asigna dos salidas. Todas sus salidas están en $\lbrace 0, 1\rbrace$, pero una función asigna **una sola** salida a cada pareja.

*Si falló: 4.3, Parte II (la definición y la Duda frecuente «¿cómo se justifica que una función es booleana?»).*

</details>

**Ítem 3**

Sea $F(x, y, z) = xz + y'$.

- (a) Construya su tabla con el índice de cada fila.
- (b) Diga qué vértices del cubo se marcan.
- (c) ¿Cuántas compuertas tiene el circuito de la suma de mintérminos de $F$? ¿Y el de $xz + y'$?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a)

| *i* | *x* | *y* | *z* | *xz* | *y'* | *F* |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 0 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 0 | 0 | 0 |
| 4 | 1 | 0 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 1 | 1 |
| 6 | 1 | 1 | 0 | 0 | 0 | 0 |
| 7 | 1 | 1 | 1 | 1 | 0 | 1 |
{: .tabla-verdad }

(b) Las filas con $F = 1$ son 0, 1, 4, 5 y 7: se marcan los vértices 000, 001, 100, 101 y 111.

(c) La suma de mintérminos, $x'y'z' + x'y'z + xy'z' + xy'z + xyz$, usa $x'$, $y'$ y $z'$: 3 NOT, 5 AND de tres entradas y 1 OR de cinco entradas, 9 compuertas. $xz + y'$ usa 1 AND, 1 NOT y 1 OR: 3 compuertas.

*Si falló (a): 4.3, Parte II (el índice) y Parte III. Si falló (b): Parte III (el cubo). Si falló (c): Parte III y 4.2, Parte VII.*

</details>

---

## Serie 2 — Igualdad, operaciones y conteo

**Ítem 4**

- (a) ¿Son iguales $(xy)'$ y $x'y'$?
- (b) ¿Son iguales $xy + xy'$ y $x$?
- (c) ¿Son iguales $(x + y)'$ y $x'y'$?
- (d) Ana compara $x + y$ con $xy' + x'y$ en las filas $0\ 0$ y $0\ 1$; en las dos coinciden, y concluye que son iguales. ¿Tiene razón?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) No. En la fila $0\ 1$: $(0 \cdot 1)' = 0' = 1$, mientras que $x'y' = 1 \cdot 0 = 0$. Es De Morgan mal aplicado: $(xy)' = x' + y'$.

(b) Sí. En las filas $0\ 0$, $0\ 1$, $1\ 0$, $1\ 1$, $xy + xy'$ vale 0, 0, 1, 1, igual que $x$.

(c) Sí. Las dos valen 1, 0, 0, 0 en las cuatro filas: es De Morgan para la suma.

(d) No. Dos filas no bastan para afirmar que son iguales. En la fila $1\ 1$, $x + y = 1$ y $xy' + x'y = 0$: son distintas.

*Si falló: 4.3, Parte IV (la definición y el Error común).*

</details>

**Ítem 5**

Sean $F(x, y) = x + y$ y $G(x, y) = x'$.

- (a) Obtenga las tablas de $F'$, $F + G$ y $F \cdot G$.
- (b) Diga cuál de las 16 funciones de grado 2 es cada una.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) En las filas $0\ 0$, $0\ 1$, $1\ 0$, $1\ 1$: $F$ vale 0, 1, 1, 1 y $G$ vale 1, 1, 0, 0. Entonces $F'$ vale 1, 0, 0, 0; $F + G$ vale 1, 1, 1, 1, y $F \cdot G$ vale 0, 1, 0, 0.

(b) $F' = x'y'$ es $F_{15}$, la NOR. $F + G$ es $F_{1}$, la constante 1. $F \cdot G = x'y$ es $F_{14}$.

*Si falló (a): 4.3, Parte IV (las operaciones). Si falló (b): Parte V (la tabla de las 16 funciones).*

</details>

**Ítem 6**

- (a) ¿Cuántas filas tiene la tabla de una función de grado 3, y cuántas funciones de grado 3 hay?
- (b) ¿Y de grado 4?
- (c) Beto dice: «con 3 variables hay $4^3 = 64$ funciones». ¿En qué se equivoca?
- (d) ¿Cuántas funciones de grado 2 valen 1 en exactamente dos filas? ¿Cuáles son?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $2^3 = 8$ filas y $2^{2^3} = 2^8 = 256$ funciones.

(b) $2^4 = 16$ filas y $2^{16} = 65\,536$ funciones.

(c) Usó el número de variables en el exponente. Cada una de las 8 filas tiene dos salidas posibles, así que hay $2^8 = 256$ funciones, no 64.

(d) Seis: hay que elegir las dos filas con salida 1 entre cuatro, y hay 6 maneras. Son $F_{4} = x$, $F_{6} = y$, $F_{7}$ (XNOR), $F_{10}$ (XOR), $F_{11} = y'$ y $F_{13} = x'$.

*Si falló (a), (b) o (c): 4.3, Parte V (el teorema y el Error común). Si falló (d): Parte V (la tabla de las 16 funciones).*

</details>

---

## Serie 3 — Dualidad y demostraciones

**Ítem 7**

- (a) Obtenga el dual de $x + y'z + 0$.
- (b) Carla dice: «el dual de $xy + z$ es $x + yz$». Corríjala y dé una fila en la que su respuesta y la correcta den valores distintos.
- (c) En la Parte VII se demostró $x + x'y = x + y$. Use el principio de dualidad para escribir otra identidad sin demostrarla.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $x \cdot (y' + z) \cdot 1$. El producto $y'z$ pasa a la suma $y' + z$, que va entre paréntesis; las dos sumas pasan a productos y el 0 a 1. La $y'$ sigue con su prima.

(b) El dual de $xy + z$, que es $(x \cdot y) + z$, es $(x + y) \cdot z$: Carla no conservó la agrupación. Con $x = 1$, $y = 0$ y $z = 0$: $(x + y) \cdot z = 1 \cdot 0 = 0$, mientras que $x + yz = 1 + 0 = 1$.

(c) $x \cdot (x' + y) = x \cdot y$. Es una identidad porque es el dual de una identidad.

*Si falló: 4.3, Parte VI (la definición del dual, la Estrategia y el Error común).*

</details>

**Ítem 8**

Complete las razones de esta demostración de $y' \cdot (x + y) = y' \cdot x$ y verifíquela con la tabla.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $y' \cdot (x + y)$ | Lado izquierdo |
| 2 | $y' \cdot x + y' \cdot y$ | ___ |
| 3 | $y' \cdot x + 0$ | ___ |
| 4 | $y' \cdot x$ | ___ |
{: .tabla-razon }

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $y' \cdot (x + y)$ | Lado izquierdo |
| 2 | $y' \cdot x + y' \cdot y$ | Distributividad para el producto en (1) |
| 3 | $y' \cdot x + 0$ | Complemento para el producto en (2) |
| 4 | $y' \cdot x$ | Identidad para la suma en (3) |
{: .tabla-razon }

En el paso 3, $y' \cdot y = 0$ es el Complemento con la prima a la izquierda, uno de los seis casos en los que la Conmutatividad no se escribe; en el paso 4, $y' \cdot x + 0 = y' \cdot x$ es la Identidad tal como está en la tabla.

| $x$ | $y$ | $x + y$ | $y' \cdot (x + y)$ | $y' \cdot x$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |
{: .tabla-verdad }

Las dos últimas columnas coinciden.

*Si falló: 4.3, Parte VII (la Estrategia y el Ejemplo 7).*

</details>

---

## Serie 4 — Simplificar y medir

**Ítem 9**

Simplifique $G = xyz + xyz' + x'z$, verifique el resultado con la tabla y compare el costo de los dos circuitos.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $xyz + xyz' + x'z$ | Expresión original |
| 2 | $xy(z + z') + x'z$ | Distributividad para el producto en (1) |
| 3 | $xy \cdot 1 + x'z$ | Complemento para la suma en (2) |
| 4 | $xy + x'z$ | Identidad para el producto en (3) |
{: .tabla-razon }

Verificación: $xy + x'z$ vale 1 cuando $x = y = 1$ (filas 6 y 7) o cuando $x = 0$ y $z = 1$ (filas 1 y 3). $G$ también vale 1 en esas cuatro filas: $xyz$ es la fila 7, $xyz'$ la 6, y $x'z$ vale 1 en las filas 1 y 3.

| *i* | *x* | *y* | *z* | *G* | *xy + x'z* |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 2 | 0 | 1 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | 0 | 0 |
| 6 | 1 | 1 | 0 | 1 | 1 |
| 7 | 1 | 1 | 1 | 1 | 1 |
{: .tabla-verdad }

Costo: $G$ como está escrita necesita 2 NOT ($x'$ y $z'$), 2 AND de tres entradas, 1 AND de dos y 1 OR de tres: 6 compuertas. $xy + x'z$ necesita 1 NOT, 2 AND y 1 OR: 4 compuertas.

*Si falló: 4.3, Parte VIII (la Estrategia y el Ejemplo 8).*

</details>

---

## Reto Final — La demostración con dos errores

**Ítem 10**

Un estudiante quiere demostrar la Absorción para la suma, $x + x \cdot y = x$, y escribe:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x + x \cdot y$ | Lado izquierdo |
| 2 | $x \cdot 1 + x \cdot y$ | Identidad para el producto en (1) |
| 3 | $x \cdot (1 + y)$ | Distributividad para el producto en (2) |
| 4 | $x \cdot y$ | Dominación para la suma en (3) |
| 5 | $x$ | Identidad para el producto en (2) |
{: .tabla-razon }

- (a) Encuentre la primera línea que no es igual a la anterior y dé una fila que lo muestre.
- (b) Encuentre la cita equivocada.
- (c) Escriba la demostración corregida.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) La línea 4. La Dominación para la suma dice $1 + y = 1$, así que de $x \cdot (1 + y)$ sale $x \cdot 1$, no $x \cdot y$. Con $x = 1$ e $y = 0$: $x \cdot (1 + y) = 1 \cdot 1 = 1$, mientras que $x \cdot y = 0$. La línea 5 tampoco es igual a la 4, pero no por un error propio: arrastra el de la línea 4, y su error es la cita, el del inciso (b).

(b) El paso 5 cita la línea 2; debe aplicar la Identidad a la línea anterior, la 4.

(c)

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $x + x \cdot y$ | Lado izquierdo |
| 2 | $x \cdot 1 + x \cdot y$ | Identidad para el producto en (1) |
| 3 | $x \cdot (1 + y)$ | Distributividad para el producto en (2) |
| 4 | $x \cdot 1$ | Dominación para la suma en (3) |
| 5 | $x$ | Identidad para el producto en (4) |
{: .tabla-razon }

*Si falló: 4.3, Parte VII (el Error común).*

</details>

---

## Cierre — Autodiagnóstico

Compare cada respuesta escrita con la revelada y anote cuántos ítems de cada serie resolvió bien. Marque también si falló alguno en el que había declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---|:---:|
| Calentamiento (calcular y traducir entre la lógica y el álgebra booleana) | 1: ___ de 1 | |
| Serie 1 (funciones booleanas y sus representaciones) | 2, 3: ___ de 2 | |
| Serie 2 (igualdad, operaciones y conteo) | 4, 5, 6: ___ de 3 | |
| Serie 3 (dualidad y demostraciones) | 7, 8: ___ de 2 | |
| Serie 4 (simplificar y medir el ahorro) | 9: ___ de 1 | |
| Reto Final (encontrar y reparar una demostración) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en el dual o en la cita de una línea.

---

## Hoja de fórmulas y conceptos clave

*Referencia compacta. Extiende el Resumen de bolsillo de la 4.3 con lo que usan los ítems.*

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Álgebra booleana | $B = \lbrace 0, 1\rbrace$ con $'$, $\cdot$ y $+$; las afirmaciones con $=$ | $1 + 1 = 1$; en la lógica se escribe $\equiv$ |
| Función booleana de grado $n$ | $F\colon B^n \to B$ | Una sola salida en $B$ para cada fila |
| Índice | La fila leída en binario | La fila $1\ 1\ 0$ es la 6 |
| Funciones iguales | Las mismas salidas en todas las filas | Distintas: basta una fila |
| Operaciones | $F'$, $F + G$, $F \cdot G$, fila por fila | Son NOT, OR y AND a la salida |
| Conteo | $2^n$ filas y $2^{2^n}$ funciones | No es $4^n$ ni $2^{2n}$ |
| Dual | Intercambiar $+$ con $\cdot$ y 0 con 1 | Conservar la agrupación; no tocar las variables ni sus primas |
| Demostrar | Una ley por línea, citada con su columna y su línea | La Conmutatividad solo se omite en $x' + x$, $x' \cdot x$, $1 \cdot x$, $0 + x$, $0 \cdot x$ y $1 + x$ |
| Costo | Compuertas como se dibujan, con las NOT | Verificar con la tabla antes de contar |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
