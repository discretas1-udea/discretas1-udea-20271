---
layout: default
title: Taller 9 - Sistemas Numéricos
parent: Talleres de Repaso
nav_order: 9
math: mathjax
---

# Taller 9 – Matemáticas Discretas
{: .no_toc }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivo de aprendizaje

Al finalizar este taller, usted podrá escribir un número en notación posicional y decidir si sus dígitos son válidos en una base, convertir enteros entre dos bases cualesquiera con el puente universal (expansión polinómica y divisiones sucesivas), y convertir entre las bases 2, 8 y 16 con la agrupación de bits. Es la práctica de la lección [4.1 Sistemas numéricos]({{ '/lessons/mod4/clase22/' | relative_url }}).

## Referencia rápida

> Esta Referencia rápida resume la 4.1; no se transcribe de otra fuente.
{: .note }

| Concepto | Regla |
|---|---|
| Notación posicional | $N_b = \sum d_i \times b^{i}$, con $0 \le d_i \le b - 1$; sin subíndice, la base es 10 |
| Expansión polinómica | De cualquier base a base 10: cada dígito por su peso $b^{i}$, y se suma |
| Divisiones sucesivas | De un entero en base 10 a cualquier base: se divide entre la base hasta que el cociente sea 0; los residuos se leen del último al primero |
| Puente universal | De un entero de base $m$ a base $n$: primero a base 10 con la expansión, después a base $n$ con las divisiones |
| Agrupación de bits | 3 bits por dígito octal y 4 por dígito hexadecimal, desde la derecha, con ceros de relleno a la izquierda; de vuelta, cada dígito da su grupo completo; entre 8 y 16, por la base 2 |
| Dígitos hexadecimales | A = 10, B = 11, C = 12, D = 13, E = 14, F = 15 |

## Enunciados

### Bloque A — Conversiones entre bases (1-5)
{: .no_toc }

*Adaptado del Taller 2 (2025-1) del curso, Parte 2.*

**1.** Halle el número en la base pedida:

- a. $67 _{8}$ a base 5.
- b. Explique por qué $83 _{7}$ no es un número de base 7. Después, escriba $63 _{7}$ en base 3.
- c. $32 _{4}$ a base 2.

**2.** Convierta a base 10:

- a. $103 _{8}$
- b. $7765 _{8}$
- c. $\mathrm{5C8} _{16}$
- d. $\mathrm{FB17} _{16}$

**3.** Convierta a octal y a hexadecimal estos números de base 10:

- a. $435$
- b. $52$
- c. $142$
- d. $2890$

**4.** Convierta a hexadecimal, a octal y a base 10 estos números binarios:

- a. $10111 _{2}$
- b. $100110000010 _{2}$
- c. $10100110 _{2}$

**5.** Convierta a binario:

- a. $13 _{8}$
- b. $321 _{8}$
- c. $\mathrm{EB} _{16}$
- d. $700 _{16}$

### Bloque B — Problemas nuevos (6-10)
{: .no_toc }

**6.** Escriba $212 _{3}$ en base 5 con el puente universal, y compruebe el resultado volviendo a base 10.

**7.** Calcule el valor en base 10 de $110.101 _{2}$.

**8.** Escriba $1110001 _{2}$ en octal y en hexadecimal con la agrupación de bits. ¿Cuántos ceros de relleno necesita cada agrupación?

**9.** En una página web, el color `#1E90FF` se escribe con tres pares de dígitos hexadecimales: el primer par es la cantidad de rojo, el segundo la de verde y el tercero la de azul, cada una de 0 a 255. ¿Cuánto rojo, verde y azul tiene ese color, en base 10?

**10.** *(reto)* En cierta base $b$, el número $144 _{b}$ vale $81$ en base 10. Halle $b$ y compruebe que todos los dígitos de $144 _{b}$ son válidos en esa base.

## ¿Cómo verificar sus propias respuestas?

> Antes de dar por terminado un ejercicio, revise:
> 1. ¿Comprobó cada conversión volviendo a base 10 con la expansión polinómica? Si los dos valores no coinciden, hay un error.
> 2. En las divisiones sucesivas, ¿leyó los residuos del último al primero y escribió también los residuos 0?
> 3. En la agrupación de bits, ¿agrupó desde la derecha y puso los ceros de relleno a la izquierda?
> 4. Entre octal y hexadecimal, ¿pasó por la base 2 en lugar de cambiar dígito por dígito?
> 5. Si tiene Python a mano, `int("7765", 8)` da el valor en base 10 de $7765 _{8}$, y `format(435, "o")` y `format(435, "X")` dan $435$ en octal y en hexadecimal: sirven para comprobar, no para reemplazar el procedimiento.
{: .tip }
