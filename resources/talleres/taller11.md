---
layout: default
title: Taller 11 - Álgebra booleana
parent: Talleres de Repaso
nav_order: 11
math: mathjax
---

# Taller 11 – Matemáticas Discretas
{: .no_toc }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivo de aprendizaje

Al finalizar este taller, usted podrá decidir si una regla es una función booleana, comparar y operar funciones con su tabla, contar funciones, obtener el dual de una expresión, demostrar y simplificar expresiones con las leyes del álgebra booleana, verificar el resultado con la tabla y medir el ahorro en compuertas. Es la práctica de la lección [4.3 Álgebra booleana]({{ '/lessons/mod4/clase24/' | relative_url }}).

## Referencia rápida

> Esta Referencia rápida resume la 4.3; no se transcribe de otra fuente.
{: .note }

| Concepto | Regla |
|---|---|
| Función booleana de grado $n$ | $F\colon B^n \to B$: una sola salida en $B = \lbrace 0, 1\rbrace$ para cada una de las $2^n$ filas |
| Funciones iguales | Las mismas salidas en todas las filas; para que sean distintas basta una fila |
| Operaciones | $F'$, $F + G$ y $F \cdot G$ se calculan fila por fila |
| Conteo | $2^{2^n}$ funciones de grado $n$ |
| Dual | Intercambiar $+$ con $\cdot$ y 0 con 1, conservando la agrupación y sin tocar las variables ni sus primas |
| Demostrar | Una ley por línea, citada con su columna y la línea en la que se aplica; la Conmutatividad solo se omite en $x' + x$, $x' \cdot x$, $1 \cdot x$, $0 + x$, $0 \cdot x$ y $1 + x$ |
| Costo | El número de compuertas del circuito como se dibuja, contando las NOT |

## Enunciados

### Bloque A — Simplificar un circuito (1)
{: .no_toc }

*Adaptado del Taller 2 (2025-1) del curso, Parte 1.*

**1.** En el problema 1 del [Taller 10]({{ '/resources/talleres/taller10/' | relative_url }}), el circuito de la Figura 1 tiene la expresión

$$X = (A'B'C')'C + (A'B'C')' + D$$

- a. Simplifique la expresión con las leyes, una por línea y citada. Pista: escriba primero la Conmutatividad y aplique la Absorción; después, lea $A'B'C'$ de izquierda a derecha, como $(A'B')C'$, y aplique De Morgan dos veces y la Doble negación; se llega a una expresión que necesita una sola compuerta.
- b. Verifique con la tabla de las 16 combinaciones, o con Python, que la expresión simplificada tiene la misma tabla que $X$.
- c. Haga el cuadro «antes y después», contando las NOT: cuántas compuertas tiene el circuito de la Figura 1, cuántas tendría si todas fueran de dos entradas, y cuántas necesita la expresión simplificada, de las dos maneras. Una AND o una OR de $k$ entradas se arma con $k - 1$ de dos entradas, como en el Ejemplo 4b de la [4.2]({{ '/lessons/mod4/clase23/' | relative_url }}).

### Bloque B — Problemas nuevos (2-9)
{: .no_toc }

**2.** ¿Cuáles de estas reglas, con las operaciones de los números, son funciones booleanas de grado 2? Justifique cada respuesta: con una fila la que no lo sea, y con su tabla la que lo sea: el mayor de $x$ e $y$; el menor de $x$ e $y$; $\lvert x - y \rvert$; $x - y$. Las que lo sean, ¿cuál de las 16 funciones de grado 2 son?

**3.** Decida con la tabla si las expresiones de cada par son iguales: (a) $x'y + xy'$ y $(x + y) \cdot (xy)'$; (b) $x + yz$ y $(x + y) \cdot z$. Si no lo son, dé una fila en la que difieran.

**4.** Sean $F(x, y, z) = x + z$ y $G(x, y, z) = yz$. Obtenga las tablas de $F'$, $F + G$ y $F \cdot G$, y escriba una expresión corta para cada una.

**5.** ¿Cuántas funciones booleanas de grado 5 hay? ¿Cuántas funciones de grado 3 valen 1 en la fila $0\ 0\ 0$?

**6.** Obtenga el dual de $(x + y') \cdot (z + 0)$ y el de $xy + x'z + 1$.

**7.** Demuestre con las leyes la Absorción para la suma, $x + x \cdot y = x$. Después, use el principio de dualidad para escribir, sin demostrarla, la Absorción para el producto.

**8.** Simplifique $x'yz' + x'yz + xyz$, verifique con la tabla y compare el costo de los dos circuitos.

**9.** *(reto)* La función mayoría, $M = xy + xz + yz$, vale 1 cuando al menos dos de sus tres entradas valen 1. Obtenga el dual de $M$ y muestre con la tabla que es igual a $M$: la mayoría es su propio dual.

## ¿Cómo verificar sus propias respuestas?

> Antes de dar por terminado un ejercicio, revise:
> 1. ¿Cada línea de su demostración sale de la anterior por una sola ley, citada con su columna y el número de esa línea?
> 2. ¿Escribió la Conmutatividad en todos los pasos que la usan, salvo en los seis casos de la Referencia rápida?
> 3. En un dual, ¿conservó la agrupación con paréntesis y dejó las variables y sus primas como estaban?
> 4. Para afirmar que dos expresiones son iguales, ¿revisó todas las filas?
> 5. Si tiene Python a mano, `itertools.product([0, 1], repeat=4)` recorre las 16 combinaciones de cuatro entradas, y `not`, `and` y `or` hacen de NOT, AND y OR: sirven para comprobar una tabla, no para reemplazar el procedimiento.
{: .tip }
