---
layout: default
title: Taller 10 - Circuitos Lógicos
parent: Talleres de Repaso
nav_order: 10
math: mathjax
---

# Taller 10 – Matemáticas Discretas
{: .no_toc }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivo de aprendizaje

Al finalizar este taller, usted podrá obtener la expresión y la tabla de entrada y salida de un circuito lógico, nombrando la salida de cada compuerta; construir el circuito de una expresión y el de una tabla con la suma de mintérminos; y comprobar cada resultado con una fila evaluada sobre el circuito. Es la práctica de la lección [4.2 Circuitos lógicos]({{ '/lessons/mod4/clase23/' | relative_url }}).

## Referencia rápida

> Esta Referencia rápida resume la 4.2; no se transcribe de otra fuente.
{: .note }

| Concepto | Regla |
|---|---|
| Interruptores | En serie, $P \land Q$; en paralelo, $P \lor Q$; cerrado = 1 y abierto = 0 |
| NOT, AND, OR | $A'$, $AB$, $A + B$; en la notación de Boole, $1 + 1 = 1$ |
| NAND, NOR, XOR, XNOR | $(AB)'$, $(A + B)'$, $A \oplus B$ (1 con entradas distintas), $(A \oplus B)'$ (1 con entradas iguales) |
| Evaluar un circuito | De izquierda a derecha, con la tabla de cada compuerta; una NOT niega todo lo que le entra |
| Soldadura | Un punto une los cables; un cruce sin punto no conecta |
| Del circuito a la expresión | Nombrar la salida de cada compuerta, $O_1, O_2, \dots$, y sustituir hacia atrás |
| Suma de mintérminos | Un producto por cada fila con salida 1 (la variable que vale 1, sin negar; la que vale 0, negada), y se suman |

## Enunciados

### Bloque A — Del circuito a la tabla (1)
{: .no_toc }

*Adaptado del Taller 2 (2025-1) del curso, Parte 1.*

**1.** Para el circuito de la Figura 1:

![Un circuito con cuatro entradas, A, B, C y D, y una salida, X. A, B y C pasan cada una por una NOT, y las tres salidas entran a una AND de tres entradas, cuya salida pasa por otra NOT. La salida de esa NOT se bifurca en una soldadura: llega a una AND de dos entradas y a una OR de tres entradas. C también se bifurca en una soldadura, antes de su NOT: un cable baja, da la vuelta por debajo y sube hasta la segunda entrada de la AND de dos entradas, cruzando sin punto el cable que va a la OR. La salida de la AND de dos entradas y la entrada D completan las tres entradas de la OR, cuya salida es X.]({{ '/assets/images/lessons/mod4/clase23/c13-taller10-p1.svg' | relative_url }})

*Figura 1. El circuito del problema 1.*

- a. Deduzca la expresión booleana que implementa, nombrando la salida de cada compuerta.
- b. Obtenga su tabla de entrada y salida, con las 16 combinaciones en orden ascendente.
- c. Si tiene Logisim-evolution, un simulador de circuitos gratuito, arme el circuito y compare la tabla que da el programa con la suya.

La simplificación de este circuito, que también pedía el Taller 2, se estudia en la 4.3 Álgebra booleana.

### Bloque B — Problemas nuevos (2-6)
{: .no_toc }

**2.** Un foco se controla con cuatro interruptores: $A$ y $B$ están en paralelo entre sí, $C$ y $D$ también, y los dos pares están en serie. Escriba la expresión del foco y diga con cuántas de las 16 combinaciones se enciende.

**3.** $P$ y $Q$ entran a una XOR; $Q$ y $R$ entran a una NOR; las dos salidas entran a una OR, cuya salida es $S$. ¿Qué entrada se bifurca? Escriba la expresión de $S$ y su tabla de entrada y salida.

**4.** Describa el circuito de $F = (A + B')(A' + C)$: qué compuertas necesita, cómo se conectan y qué entradas se bifurcan. Calcule $F$ con $A = 1$, $B = 0$ y $C = 0$, primero con la expresión y después sobre el circuito.

**5.** Una caja negra con entradas $P$, $Q$ y $R$ da $S = 1$ exactamente cuando un número par de entradas vale 1 (cero o dos). Escriba su tabla de entrada y salida, la suma de mintérminos y las compuertas del circuito.

**6.** *(reto)* Muestre con tablas que una NOR con sus dos entradas unidas por una soldadura es una NOT, y construya una OR de $A$ y $B$ con dos compuertas NOR.

## ¿Cómo verificar sus propias respuestas?

> Antes de dar por terminado un ejercicio, revise:
> 1. ¿Nombró la salida de cada compuerta y comprobó la expresión con al menos una fila evaluada sobre el circuito?
> 2. ¿Leyó cada compuerta por su forma (entre la AND y la OR: atrás recta, AND; curva, OR) y puso el paréntesis de cada NOT que niega una expresión compuesta?
> 3. ¿Escribió las filas de la tabla en orden ascendente, con todas las combinaciones?
> 4. En una suma de mintérminos, ¿negó cada variable que vale 0 en su fila, y solo esas?
> 5. Si tiene Python a mano, `itertools.product([0, 1], repeat=4)` recorre las 16 combinaciones de cuatro entradas, y `not`, `and`, `or` y `!=` hacen de NOT, AND, OR y XOR: sirven para comprobar una tabla, no para reemplazar el procedimiento.
{: .tip }
