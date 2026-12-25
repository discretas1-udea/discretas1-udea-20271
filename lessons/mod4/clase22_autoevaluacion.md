---
layout: default
title: Autoevaluación 22 - 4.1 Sistemas numéricos
parent: 4.1 Sistemas numéricos
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Sistemas numéricos
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 4: Álgebra de Boole
{: .no_toc }

*Complemento de práctica de: [4.1 Sistemas numéricos]({{ '/lessons/mod4/clase22/' | relative_url }})*

Salvo el Calentamiento, que repasa filas de la tabla de 0 a 15 de la Parte IV, ningún ítem repite los ejemplos de la lección: los demás usan números distintos, aunque ejerciten los mismos procedimientos. Cada conversión se comprueba volviendo a base 10, como en la lección. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

Complete cada fila con el mismo número en las otras tres bases. El binario va con 4 bits.

- (a) Decimal: 6.
- (b) Binario: $1011 _{2}$.
- (c) Octal: $14 _{8}$.
- (d) Hexadecimal: $\mathrm{F} _{16}$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

| Decimal | Binario (4 bits) | Octal · Hexadecimal |
|:---|:---|:---|
| (a) 6 | 0110 | 6 · 6 |
| (b) 11 | 1011 | 13 · B |
| (c) 12 | 1100 | 14 · C |
| (d) 15 | 1111 | 17 · F |

Por ejemplo, en (c): $14 _{8} = 1(8) + 4 = 12$, que en binario es $1100 _{2}$ y en hexadecimal es C.

*Si falló: 4.1, Parte IV (la tabla de 0 a 15) y Parte VI (los grupos de bits).*

</details>

---

## Serie 1 — Leer un número

**Ítem 2**

Decida si cada número es válido en su base. Si no lo es, diga qué dígito sobra.

- (a) $129 _{8}$
- (b) $10201 _{3}$
- (c) $\mathrm{1F} _{16}$
- (d) $\mathrm{2A} _{10}$

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

- (a) No es válido: el 9 no es dígito de base 8, que solo llega hasta el 7.
- (b) Es válido: en base 3 los dígitos son 0, 1 y 2.
- (c) Es válido: la F es el dígito hexadecimal que vale 15.
- (d) No es válido: la A no es un dígito decimal.

*Si falló: 4.1, Parte III (la definición y el Error común).*

</details>

**Ítem 3**

- (a) Calcule el valor en base 10 de $21$, de $21 _{8}$ y de $21 _{16}$.
- (b) Calcule el valor en base 10 de $11.01 _{2}$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Sin subíndice, el número está en base 10: $21$ vale veintiuno. Con subíndice:

$$\begin{aligned}21 _{8} &= 2(8^{1}) + 1(8^{0}) \\ &= 16 + 1 = 17\end{aligned}$$

$$\begin{aligned}21 _{16} &= 2(16^{1}) + 1(16^{0}) \\ &= 32 + 1 = 33\end{aligned}$$

Los mismos dígitos dan 21, 17 y 33: por eso el subíndice no se omite.

(b) A la derecha del punto, los exponentes son $-1$ y $-2$:

$$\begin{aligned}11.01 _{2} &= 1(2^{1}) + 1(2^{0}) + 0(2^{-1}) + 1(2^{-2}) \\ &= 2 + 1 + 0 + 0.25 = 3.25\end{aligned}$$

*Si falló (a): 4.1, Parte II (el Error común del subíndice). Si falló (b): 4.1, Parte II (la parte fraccionaria).*

</details>

---

## Serie 2 — Convertir

**Ítem 4**

Escriba $200$ en base 2, en base 5 y en base 16, con divisiones sucesivas, y compruebe cada resultado.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

En base 2, los residuos de $200 \div 2$, $100 \div 2$, $50 \div 2$, $25 \div 2$, $12 \div 2$, $6 \div 2$, $3 \div 2$ y $1 \div 2$ son 0, 0, 0, 1, 0, 0, 1 y 1. De abajo hacia arriba: $200 = 11001000 _{2}$.

En base 5:

| Dividendo | Cociente entre 5 | Residuo |
|:---|:---|:---|
| 200 | 40 | 0 |
| 40 | 8 | 0 |
| 8 | 1 | 3 |
| 1 | 0 | 1 |

De abajo hacia arriba: $200 = 1300 _{5}$.

En base 16: $200 \div 16$ da 12, residuo 8; $12 \div 16$ da 0, residuo 12, que es la C. Entonces $200 = \mathrm{C8} _{16}$.

Comprobación: $11001000 _{2} = 128 + 64 + 8 = 200$, $1300 _{5} = 1(125) + 3(25) = 200$ y $\mathrm{C8} _{16} = 12(16) + 8 = 200$.

*Si falló: 4.1, Parte IV.*

</details>

**Ítem 5**

Escriba $213 _{4}$ en base 7 y compruebe el resultado.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Ninguna de las dos bases es 10, así que se usa el puente. Paso 1, a base 10:

$$\begin{aligned}213 _{4} &= 2(4^{2}) + 1(4^{1}) + 3(4^{0}) \\ &= 32 + 4 + 3 = 39\end{aligned}$$

Paso 2, a base 7: $39 \div 7$ da 5, residuo 4; $5 \div 7$ da 0, residuo 5. De abajo hacia arriba, $213 _{4} = 54 _{7}$.

Comprobación: $54 _{7} = 5(7) + 4 = 39$.

*Si falló: 4.1, Parte V.*

</details>

---

## Serie 3 — El atajo

**Ítem 6**

Escriba $1011010111 _{2}$ en octal y en hexadecimal con el atajo.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

De a 3 desde la derecha, el último grupo es `1` y se rellena: `001`.

$$\underbrace{001} _{1}\;\underbrace{011} _{3}\;\underbrace{010} _{2}\;\underbrace{111} _{7}$$

De a 4 desde la derecha, el último grupo es `10` y se rellena: `0010`.

$$\underbrace{0010} _{2}\;\underbrace{1101} _{\mathrm{D}}\;\underbrace{0111} _{7}$$

Entonces $1011010111 _{2} = 1327 _{8} = \mathrm{2D7} _{16}$. Los dos valen 727 en base 10.

*Si falló: 4.1, Parte VI.*

</details>

**Ítem 7**

- (a) Escriba $\mathrm{3C5} _{16}$ en octal, pasando por binario.
- (b) Un compañero escribe $64 _{8}$ en hexadecimal cambiando dígito por dígito, y obtiene $64 _{16}$. Calcule el valor de los dos números y haga la conversión correcta.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) A binario, dígito por dígito: 3 es `0011`, C es `1100` y 5 es `0101`, así que $\mathrm{3C5} _{16} = 001111000101 _{2}$. Reagrupado de a 3 desde la derecha:

$$\underbrace{001} _{1}\;\underbrace{111} _{7}\;\underbrace{000} _{0}\;\underbrace{101} _{5}$$

Entonces $\mathrm{3C5} _{16} = 1705 _{8}$, y los dos valen 965.

(b) $64 _{8} = 6(8) + 4 = 52$, pero $64 _{16} = 6(16) + 4 = 100$: son números distintos. Entre 8 y 16 ninguna base es potencia de la otra, así que se pasa por binario: $64 _{8} = 110\,100 _{2}$, que de a 4 es $0011\,0100 _{2} = 34 _{16}$. Comprobación: $34 _{16} = 3(16) + 4 = 52$.

*Si falló (a) o (b): 4.1, Parte VI (la Estrategia y la justificación de por qué no hay atajo entre 8 y 16).*

</details>

---

## Serie 4 — Encontrar y reparar

**Ítem 8**

Cada conversión tiene un error. Encuéntrelo y corríjalo.

- (a) Para escribir $46$ en base 2, un estudiante obtiene los residuos 0, 1, 1, 1, 0, 1, en ese orden, y escribe $011101 _{2}$.
- (b) Para escribir $1101011 _{2}$ en hexadecimal, otro estudiante forma los grupos `1101` y `011` y escribe $\mathrm{D3} _{16}$.
- (c) Para escribir $52$ en base 7, un tercero obtiene los residuos 3, 0, 1 y escribe $13 _{7}$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Leyó los residuos de arriba hacia abajo. Se leen del último al primero: $46 = 101110 _{2}$. Comprobación: $101110 _{2} = 32 + 8 + 4 + 2 = 46$, mientras que $011101 _{2} = 29$.

(b) Agrupó desde la izquierda. Desde la derecha, con un cero de relleno: $0110\,1011$, es decir, $\mathrm{6B} _{16}$. Comprobación: $\mathrm{6B} _{16} = 6(16) + 11 = 107$ y $1101011 _{2} = 64 + 32 + 8 + 2 + 1 = 107$; en cambio, $\mathrm{D3} _{16} = 211$.

(c) Omitió el 0 del medio. Los residuos 3, 0, 1, leídos del último al primero, dan $103 _{7}$. Comprobación: $103 _{7} = 1(49) + 0(7) + 3 = 52$, mientras que $13 _{7} = 10$.

*Si falló (a) o (c): 4.1, Parte IV (el Error común y la observación del 0). Si falló (b): 4.1, Parte VI (el Error común).*

</details>

---

## Serie 5 — Modelar

**Ítem 9**

Otro día, la pantalla del panel de la planta del Expediente muestra el código $\mathrm{C6} _{16}$. Cada bit es un sensor, del sensor 7, a la izquierda, al sensor 0, a la derecha.

- (a) Escriba los ocho bits del estado y diga qué sensores están activos.
- (b) ¿Qué número escribiría la bitácora del técnico, en base 10, y qué código daría el manual viejo, en octal?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) C es `1100` y 6 es `0110`, así que el estado es $11000110 _{2}$. Los unos están en las posiciones 7, 6, 2 y 1: están activos los sensores 7, 6, 2 y 1.

(b) $\mathrm{C6} _{16} = 12(16) + 6 = 198$. De a 3 desde la derecha, con un cero de relleno: $011\,000\,110$, es decir, $306 _{8}$. Comprobación: $306 _{8} = 3(64) + 0(8) + 6 = 198$.

*Si falló (a): 4.1, Parte VI y el Expediente. Si falló (b): 4.1, Partes III y VI.*

</details>

---

## Reto Final — La base escondida

**Ítem 10**

En cierta base $b$, el número $121 _{b}$ vale $49$ en base 10. ¿Cuál es $b$? Justifique que es la única posible.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Por la expansión, $121 _{b} = 1(b^{2}) + 2(b^{1}) + 1(b^{0})$, que es $b^{2} + 2b + 1 = (b + 1)^{2}$. Entonces $(b + 1)^{2} = 49$, y como $b + 1$ es positivo, $b + 1 = 7$, es decir, $b = 6$.

Es válida: el dígito 2 existe en base 6, porque $2 \le 6 - 1$. Comprobación: $121 _{6} = 36 + 12 + 1 = 49$. Es la única, porque $(b + 1)^{2} = 49$ solo tiene una solución positiva.

*Si falló: 4.1, Parte II (la expansión) y Parte III (los dígitos válidos).*

</details>

---

## Cierre — Autodiagnóstico

Compare cada respuesta escrita con la revelada y anote cuántos ítems de cada serie resolvió bien. Marque también si falló alguno en el que había declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---|:---:|
| Calentamiento (las cuatro bases de 0 a 15) | 1: ___ de 1 | |
| Serie 1 (leer un número: dígitos válidos, subíndice y expansión) | 2, 3: ___ de 2 | |
| Serie 2 (convertir con divisiones y con el puente) | 4, 5: ___ de 2 | |
| Serie 3 (convertir con el atajo, y entre 8 y 16 por la base 2) | 6, 7: ___ de 2 | |
| Serie 4 (encontrar y reparar residuos, grupos y ceros) | 8: ___ de 1 | |
| Serie 5 (modelar un estado de sensores) | 9: ___ de 1 | |
| Reto Final (deducir la base) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en el orden de los residuos o en la dirección de los grupos de bits.

---

## Hoja de fórmulas y conceptos clave

*Referencia compacta. Extiende el Resumen de bolsillo de la 4.1 con lo que usan los ítems.*

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Notación posicional | $N_b = \sum d_i \times b^{i}$ | Las posiciones a la derecha del punto tienen exponente negativo |
| Dígito válido | $0 \le d_i \le b - 1$ | La base misma nunca es un dígito: ocho es $10 _{8}$ |
| Subíndice | Dice la base del número | Sin subíndice, la base es 10 |
| Expansión polinómica | De cualquier base a base 10: cada dígito por su peso, y se suma | En base 16, cambiar cada letra por su valor antes de multiplicar |
| Divisiones sucesivas | De un entero en base 10 a cualquier base: residuos del último al primero | Un residuo 0 también es un dígito |
| Puente universal | De un entero de base $m$ a base $n$: expansión a base 10, después divisiones | Comprobar volviendo a base 10 |
| Agrupación de bits | 3 bits por dígito octal, 4 por dígito hexadecimal | Desde la derecha; el relleno con ceros, a la izquierda; de vuelta, cada dígito da su grupo completo |
| Entre 8 y 16 | Pasar por la base 2 | Nunca dígito por dígito |
| Dígitos hexadecimales | A = 10, B = 11, C = 12, D = 13, E = 14, F = 15 | — |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
