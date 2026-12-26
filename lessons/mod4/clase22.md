---
layout: default
title: 4.1 Sistemas numéricos
parent: Álgebra de Boole
nav_order: 1
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 4.1 Sistemas numéricos
{: .no_toc }
### La información en dos valores, la notación posicional, las bases 2, 8, 10 y 16, las divisiones sucesivas, el puente universal y el atajo entre 2, 8 y 16
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 4: Álgebra de Boole*

---

## Cerrando el caso anterior

La última lección del módulo 3, [Elementos extremos y cotas]({{ '/lessons/mod3/clase21/' | relative_url }}), cerró el caso de la plataforma con una pregunta: detrás de cada respuesta del equipo, como «¿$x$ precede a $y$?», hay un sí o un no, un valor de verdad; ¿cómo representa y combina una computadora esos valores? El módulo 4 responde bajando de la plataforma al hardware: el mismo equipo deja por un tiempo los usuarios y las relaciones y se encuentra con cables, sensores y números escritos de maneras que no conocía.

## El caso — los códigos del tablero

La plataforma consigue su primer cliente con hardware: una planta química quiere ver en el tablero de la plataforma el estado de los ocho sensores de una de sus líneas (presión, temperatura, nivel y otros). El equipo recibe tres documentos de la planta y los tres dicen algo distinto:

- la pantalla del panel de la línea muestra el código `9B`;
- la bitácora del técnico de turno, escrita a la misma hora, dice «estado 155»;
- el manual viejo de la planta, que escribe todos sus códigos en octal, asigna a lo que se ve en la línea el código `233`.

¿Son tres estados distintos, o el mismo estado escrito de tres maneras? Y si es el mismo, ¿qué sensores están activos? Para responder hay que saber cómo se escribe un número cuando cada posición vale distinto, y cómo se pasa de una forma de escribirlo a otra. Al final de la lección, en el Expediente Sensores, el equipo cierra el caso.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Valores de verdad con 1 y 0 | En las tablas de verdad del curso, 1 es Verdadero y 0 es Falso | [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), Parte I |
| Potencias | $b^{0} = 1$, $b^{1} = b$, $b^{2} = b \times b$ y $b^{-1} = 1/b$ | bachillerato |
| División entera | Dividir $a$ entre $b$ da un cociente $q$ y un residuo $r$ con $a = b \times q + r$ y $0 \le r < b$ | bachillerato |

**Al terminar esta lección, usted podrá:**

- **Escribir** un número en notación posicional, con su subíndice, y **decidir** si sus dígitos son válidos en una base.
- **Convertir** un entero entre dos bases cualesquiera con el puente (expansión polinómica y divisiones sucesivas) y **comprobar** el resultado volviendo a base 10.
- **Convertir** entre las bases 2, 8 y 16 con el atajo de grupos de 3 y 4 bits, como en los registros de computación, y **justificar** por qué funciona: $8 = 2^{3}$ y $16 = 2^{4}$; entre 8 y 16, por la base 2.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 20 minutos): el caso anterior y el caso; en la Parte I, la definición, la tabla de voltajes y el tren de pulsos; en la Parte II, la definición, los mismos dígitos en tres bases, los ocho bombillos y el Error común; en la Parte III, la definición, los dígitos válidos y el Error común; en la Parte IV, la definición, la Estrategia, 150 a base 3 y a base 7, y el Error común; en la Parte V, la definición, la Estrategia y el primer ejemplo; en la Parte VI, la Figura 3, la definición, la tabla de grupos, la Estrategia, el primer ejemplo y el Error común; en el Expediente, los tres pasos; el comienzo del Veredicto y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — La información en dos valores

*Lectura: unos 5 minutos.*

Un computador guarda textos, imágenes, sonidos y números. Antes de escribir números de distintas maneras conviene saber qué guarda en realidad: los **datos** son una representación física de la información, que se puede almacenar, transmitir y procesar. Durante siglos esa representación fue un palo tallado, un quipu, una ficha de arcilla, una tablilla cuneiforme, un jeroglífico o un ábaco; en un computador es un patrón de voltajes. Esta Parte explica por qué ese patrón usa solo dos valores. El video de TED-Ed [How exactly does binary code work?](https://ed.ted.com/lessons/how-exactly-does-binary-code-work-jose-americo-n-l-f-freitas) (en inglés, unos 4 minutos) muestra la misma idea con textos, imágenes y sonido.

> **Señal binaria y bit.** Una **señal binaria** es una señal que solo tiene dos valores posibles: alto o bajo, encendido o apagado, verdadero o falso. Cada valor se escribe con un símbolo, 1 o 0, y cada uno de esos símbolos se llama **bit** (del inglés *binary digit*, «dígito de dos valores»). Eléctricamente, cada bit es un nivel de voltaje; en los circuitos clásicos de 5 V, 0 V para el 0 y 5 V para el 1.
{: .important }

| Valor lógico | Voltaje | Bombillo |
|:---|:---|:---|
| Falso (0) | 0 V | Apagado |
| Verdadero (1) | 5 V | Encendido |

Es la misma dualidad de las proposiciones del módulo 1, que solo pueden ser falsas o verdaderas: un interruptor abierto representa el 0 (Falso) y uno cerrado, el 1 (Verdadero). Por eso la [1.2]({{ '/lessons/mod1/clase2/' | relative_url }}), Parte I, escribe las tablas de verdad con 1 y 0.

**Ejemplo resuelto (modelado) — un tren de pulsos.** Los bits `0101100100` viajan por un cable uno tras otro, como una señal eléctrica. ¿Qué voltaje lleva el cable en cada instante?

![Tren de pulsos de la secuencia 0101100100. Diez tramos de igual ancho, uno por bit, de izquierda a derecha. La señal está abajo, en 0 V, en los tramos de los bits 0, y arriba, en 5 V, en los tramos de los bits 1: abajo, arriba, abajo, arriba, arriba, abajo, abajo, arriba, abajo, abajo. Debajo de cada tramo se lee su bit y su voltaje.]({{ '/assets/images/lessons/mod4/clase22/f1-pulsos.svg' | relative_url }})

*Figura 1. El tren de pulsos de `0101100100`: un tramo por bit, en 0 V para cada 0 y en 5 V para cada 1.*

Cada bit ocupa un tramo de tiempo, como muestra la Figura 1. El 0 se envía como 0 V y el 1 como 5 V, así que el cable lleva, en orden: 0, 5, 0, 5, 5, 0, 0, 5, 0 y 0 V.

**Qué conviene observar.** La señal guarda también el orden: `0101100100` y `1111000000` tienen los mismos cuatro unos, pero son señales distintas.

**Ejemplo resuelto (justificación) — por qué solo dos niveles.** ¿Por qué no usar diez niveles de voltaje, uno por cada dígito del 0 al 9? Hay dos razones.

1. **Fácil de construir.** Un transistor funciona como un interruptor controlado eléctricamente: una señal de 0 V lo deja apagado y una de 5 V lo enciende. Dos estados de un interruptor son justo dos niveles.
2. **Tolerancia al ruido.** Una perturbación eléctrica (ruido) sube o baja un poco el voltaje, y el receptor lee el nivel más cercano. Con dos niveles, 0 V y 5 V, la lectura solo se confunde si el ruido pasa de 2,5 V, la mitad de la distancia entre los niveles. Con diez niveles repartidos entre 0 V y 4,5 V, cada uno a 0,5 V del siguiente, basta un ruido de más de 0,25 V: un margen diez veces menor. (Los números son redondos, para comparar; cada circuito real fija sus propios márgenes.)

**Su turno.** Un cable lleva, en este orden, 5 V, 0 V, 0 V, 5 V, 5 V y 0 V. ¿Qué bits transporta y cuántos son?

<details markdown="1">
<summary>Ver la respuesta</summary>

Cada 5 V es un 1 y cada 0 V es un 0: los bits son `100110`, seis bits.

</details>

**Para fijar:** en un computador, todo se guarda como bits, dos valores que eléctricamente son dos niveles de voltaje.

---

# Parte II — Notación posicional y expansión polinómica

*Lectura: unos 5 minutos.*

Con solo dos símbolos se puede escribir cualquier número si cada posición vale distinto. Es lo que se hace a diario con los diez dígitos del 0 al 9: en 52 el 5 vale cincuenta y en 25 vale cinco. Esta Parte escribe esa idea como una fórmula, y muestra que la misma cadena de dígitos vale distinto según cuánto valga cada posición.

> **Notación posicional.** En la **notación posicional**, un número se escribe como una cadena de dígitos en la que cada posición tiene un valor propio. La **base** $b$ es un entero mayor que 1. Las posiciones se cuentan $0, 1, 2, \dots$ hacia la izquierda desde el punto, y $-1, -2, \dots$ hacia la derecha. El dígito de la posición $i$, $d_i$, es un **dígito válido** de la base si $0 \le d_i \le b - 1$, y su **peso** es $b^{i}$. El valor del número es la suma de cada dígito por su peso:
>
> $$N_b = \sum_{i=-m}^{n} d_i \times b^{i}$$
>
> donde $n$ es la posición del dígito de más a la izquierda y $m$ es la cantidad de dígitos después del punto. El subíndice indica la base; sin subíndice, la base es 10.
{: .important }

Escribir un número como esa suma, cada dígito por su peso, se llama **expansión polinómica**. Siempre que se lleva un número a base 10, se usa la expansión.

**Ejemplo resuelto (cálculo) — los mismos dígitos en tres bases.** Exprese en notación posicional $432 _{10}$, $432 _{8}$, $432 _{16}$ y $1101 _{2}$, y calcule su valor en base 10.

Sobre cada dígito va su posición: en $432$, el 4 está en la posición 2, el 3 en la 1 y el 2 en la 0.

$$\begin{aligned}432 _{10} &= 4(10^{2}) + 3(10^{1}) + 2(10^{0}) \\ &= 400 + 30 + 2 = 432\end{aligned}$$

$$\begin{aligned}432 _{8} &= 4(8^{2}) + 3(8^{1}) + 2(8^{0}) \\ &= 256 + 24 + 2 = 282\end{aligned}$$

$$\begin{aligned}432 _{16} &= 4(16^{2}) + 3(16^{1}) + 2(16^{0}) \\ &= 1024 + 48 + 2 = 1074\end{aligned}$$

$$\begin{aligned}1101 _{2} &= 1(2^{3}) + 1(2^{2}) + 0(2^{1}) + 1(2^{0}) \\ &= 8 + 4 + 0 + 1 = 13\end{aligned}$$

**Qué conviene observar.** Los mismos dígitos `432` dan tres valores distintos: 432, 282 y 1074. Lo que cambia es el peso de cada posición.

**Ejemplo resuelto (cálculo) — una parte fraccionaria.** Calcule el valor de $101.11 _{2}$ y compárelo con $101.11$ en base 10.

A la derecha del punto, los exponentes son negativos: $2^{-1} = 1/2 = 0.5$ y $2^{-2} = 1/4 = 0.25$.

$$\begin{aligned}101.11 _{2} &= 1(2^{2}) + 0(2^{1}) + 1(2^{0}) \\ &\quad + 1(2^{-1}) + 1(2^{-2}) \\ &= 4 + 0 + 1 + 0.5 + 0.25 = 5.75\end{aligned}$$

$$\begin{aligned}101.11 _{10} &= 1(10^{2}) + 0(10^{1}) + 1(10^{0}) \\ &\quad + 1(10^{-1}) + 1(10^{-2}) \\ &= 101.11\end{aligned}$$

La misma cadena vale cinco con setenta y cinco centésimas en base 2, y ciento uno con once centésimas en base 10.

**Ejemplo resuelto (modelado) — el peso de un 5.** En un cheque, el valor se escribe a veces con ceros a la izquierda. ¿Cuánto vale el 5 en `$000005` y en `$500000`?

En `$000005` el 5 está en la posición 0: vale $5 \times 10^{0} = 5$ pesos. En `$500000` está en la posición 5: vale $5 \times 10^{5} = 500000$ pesos. El mismo dígito vale cinco pesos en un caso y quinientos mil en el otro; lo que cambia es su peso. Y los ceros de la izquierda en `$000005` no cambian el valor: $000005 = 5$. Ese hecho se usa en la Parte VI.

**Ejemplo resuelto (modelado) — ocho bombillos.** Una fila de ocho bombillos representa un número: encendido es 1 y apagado es 0. ¿Qué número representan los bombillos de la Figura 2?

![Ocho bombillos en fila. De izquierda a derecha están encendido, apagado, apagado, encendido, encendido, apagado, encendido y encendido, es decir, los bits 1 0 0 1 1 0 1 1. Encima de cada bombillo está su peso: 128, 64, 32, 16, 8, 4, 2 y 1. Debajo, la suma de los pesos de los encendidos: 128 + 16 + 8 + 2 + 1 = 155.]({{ '/assets/images/lessons/mod4/clase22/f2-bombillos.svg' | relative_url }})

*Figura 2. Ocho bombillos, ocho bits: cada bombillo encendido aporta su peso, y el total es 155.*

Los bombillos dicen $10011011 _{2}$. Las posiciones van de 7, a la izquierda, a 0, a la derecha, con pesos $2^{7} = 128$ hasta $2^{0} = 1$. Los apagados aportan 0, así que basta sumar los pesos de los encendidos:

$$\begin{aligned}10011011 _{2} &= 128 + 16 + 8 + 2 + 1 \\ &= 155\end{aligned}$$

**Su turno.** Calcule el valor en base 10 de $25.4 _{16}$ y de $25.4 _{8}$, y compárelos con $25.4$.

<details markdown="1">
<summary>Ver la respuesta</summary>

Con las posiciones 1, 0 y −1:

$$\begin{aligned}25.4 _{16} &= 2(16^{1}) + 5(16^{0}) + 4(16^{-1}) \\ &= 32 + 5 + 0.25 = 37.25\end{aligned}$$

$$\begin{aligned}25.4 _{8} &= 2(8^{1}) + 5(8^{0}) + 4(8^{-1}) \\ &= 16 + 5 + 0.5 = 21.5\end{aligned}$$

Y $25.4 = 25.4 _{10}$ vale veinticinco con cuatro décimas. Son tres números distintos escritos con los mismos dígitos.

</details>

> **Error común — omitir el subíndice.** Escribir $25.4$ cuando el número es $25.4 _{16}$. Sin subíndice, el número se lee en base 10 y vale $25.4$, no $37.25$. Fuera de la base 10, el subíndice es parte del número.
{: .warning }

**Para fijar:** el valor de un número es la suma de cada dígito por su peso, $b^{i}$; los mismos dígitos en otra base dan, en general, otro número (con un solo dígito, como el 5, el valor no cambia).

---

# Parte III — Las bases 2, 8, 10 y 16

*Lectura: unos 5 minutos.*

Cualquier entero mayor que 1 sirve de base, pero en computación se usan cuatro: la base 10 para las personas, la base 2 para el hardware, y las bases 8 y 16 para escribir muchos bits con pocos símbolos. Esta Parte las presenta con sus dígitos válidos.

> **Las cuatro bases del curso.**
>
> - **Decimal** (base 10): diez dígitos, del 0 al 9. Es el sistema de todos los días.
> - **Binario** (base 2): dos dígitos, 0 y 1, los bits. Por ejemplo, $0110 _{2} = 4 + 2 = 6$.
> - **Octal** (base 8): ocho dígitos, del 0 al 7. Como $8 = 2^{3}$, un dígito octal corresponde a 3 bits.
> - **Hexadecimal** (base 16): dieciséis dígitos. Como solo hay diez dígitos numéricos, se completan con letras: A = 10, B = 11, C = 12, D = 13, E = 14 y F = 15. Como $16 = 2^{4}$, un dígito hexadecimal corresponde a 4 bits.
>
> Un número es válido en una base exactamente cuando todos sus dígitos son dígitos válidos de esa base.
{: .important }

**Ejemplo resuelto (cálculo) — un octal y un hexadecimal a base 10.** Calcule el valor de $347 _{8}$ y de $\mathrm{1AD} _{16}$.

$$\begin{aligned}347 _{8} &= 3(8^{2}) + 4(8^{1}) + 7(8^{0}) \\ &= 192 + 32 + 7 = 231\end{aligned}$$

En el hexadecimal, cada letra se cambia por su valor antes de multiplicar: A = 10 y D = 13.

$$\begin{aligned}\mathrm{1AD} _{16} &= 1(16^{2}) + 10(16^{1}) + 13(16^{0}) \\ &= 256 + 160 + 13 = 429\end{aligned}$$

**Ejemplo resuelto (justificación) — dígitos válidos.** Decida si cada número es válido en su base.

- $23 _{2}$ no es válido: ni el 2 ni el 3 son dígitos de base 2.
- $102 _{2}$ no es válido: el 2 no es un bit.
- $\mathrm{1A5} _{10}$ no es válido: la A no es un dígito decimal.
- $\mathrm{1G} _{16}$ no es válido: los dígitos hexadecimales llegan hasta la F, y la G no está.
- $\mathrm{1AE} _{16}$ es válido: 1, A y E son dígitos hexadecimales.

En los cuatro casos no válidos basta un símbolo que no sea dígito de esa base para que el número no exista en esa base.

**Ejemplo resuelto (modelado) — qué base se usa para qué.** Un técnico, un programador y un contador escriben números todo el día. ¿Qué base le sirve a cada uno?

| Sistema | Dígitos | Para qué se usa |
|:---|:---|:---|
| Decimal (base 10) | 0 a 9 | Cálculos cotidianos y finanzas: el sistema de referencia de las personas |
| Binario (base 2) | 0 y 1 | El lenguaje del hardware: circuitos y lógica |
| Octal (base 8) | 0 a 7; uno equivale a 3 bits | Permisos de archivos en Unix y Linux, y algunos sistemas embebidos |
| Hexadecimal (base 16) | 0 a 9 y A a F; uno equivale a 4 bits | Direcciones de memoria, colores web, direcciones MAC y depuración |

Las personas trabajan en base 10 y el computador en base 2. Las bases 8 y 16 son formas cortas de escribir bits: el contador usa la base 10, el técnico que mira el hardware usa la 2, y el programador que lee una dirección de memoria usa la 16.

**Su turno.** Calcule el valor en base 10 de $\mathrm{3B7} _{16}$.

<details markdown="1">
<summary>Ver la respuesta</summary>

La B vale 11:

$$\begin{aligned}\mathrm{3B7} _{16} &= 3(16^{2}) + 11(16^{1}) + 7(16^{0}) \\ &= 768 + 176 + 7 = 951\end{aligned}$$

</details>

> **Error común — usar la base como dígito.** En base $b$ los dígitos van de 0 a $b - 1$: la base misma nunca es un dígito. En base 8 no existe el dígito 8, y el número ocho se escribe $10 _{8}$ (un 1 en la posición de peso 8 y un 0); en base 2, el dos se escribe $10 _{2}$, y en base 16, el dieciséis se escribe $10 _{16}$.
{: .warning }

**Para fijar:** en base $b$ hay $b$ dígitos, del 0 al $b - 1$; en base 16, las letras A a F valen de 10 a 15.

---

# Parte IV — Divisiones sucesivas

*Lectura: unos 6 minutos.*

La expansión lleva un número de cualquier base a base 10. Falta el camino de vuelta: escribir en otra base un número que está en base 10, por ejemplo para guardarlo en bits. Ese camino se hace con divisiones enteras, una tras otra.

> **Divisiones sucesivas.** Para escribir en base $b$ un entero $N$ que está en base 10, se usan las **divisiones sucesivas**: se divide $N$ entre $b$, luego el cociente entre $b$, y así hasta que el cociente sea 0. Los residuos, leídos **desde el último hasta el primero**, son los dígitos de $N$ en base $b$: el último residuo es el dígito de más a la izquierda.
{: .important }

> **Estrategia — divisiones sucesivas.**
>
> 1. Divida el número entre la base de destino y anote el cociente y el residuo.
> 2. Divida el cociente entre la base; repita hasta que el cociente sea 0.
> 3. Lea los residuos de abajo hacia arriba: ese es el número en la base de destino.
> 4. Compruebe volviendo a base 10 con la expansión.
{: .tip }

**¿Por qué de abajo hacia arriba?** Cada división escribe el número como $b \times q + r$, con el cociente $q$ y el residuo $r$ (como en base 10: $432 = 10 \times 43 + 2$): el residuo es el dígito de las unidades, y el cociente guarda los demás. Por eso el primer residuo es el dígito de la derecha y el último, el de la izquierda.

**Ejemplo resuelto (cálculo) — 150 a base 3 y a base 7.** Escriba $150$ en base 3 y en base 7.

| Dividendo | Cociente entre 3 | Residuo |
|:---|:---|:---|
| 150 | 50 | 0 |
| 50 | 16 | 2 |
| 16 | 5 | 1 |
| 5 | 1 | 2 |
| 1 | 0 | 1 |

De abajo hacia arriba: $150 = 12120 _{3}$. Comprobación: $12120 _{3} = 1(81) + 2(27) + 1(9) + 2(3) + 0(1)$, que da $81 + 54 + 9 + 6 + 0 = 150$.

| Dividendo | Cociente entre 7 | Residuo |
|:---|:---|:---|
| 150 | 21 | 3 |
| 21 | 3 | 0 |
| 3 | 0 | 3 |

De abajo hacia arriba: $150 = 303 _{7}$. Comprobación: $303 _{7} = 3(49) + 0(7) + 3(1) = 150$.

**Qué conviene observar.** El residuo 0 del medio es un dígito y se escribe: el resultado es $303 _{7}$, no $33 _{7}$, que vale $3(7) + 3 = 24$.

**Ejemplo resuelto (cálculo) — 5 y 10 en bases 8 y 2.** Escriba $5$ y $10$ en base 8 y en base 2.

- $5 \div 8$ da cociente 0 y residuo 5, así que $5 = 5 _{8}$. En base 2:

  | Dividendo | Cociente entre 2 | Residuo |
  |:---|:---|:---|
  | 5 | 2 | 1 |
  | 2 | 1 | 0 |
  | 1 | 0 | 1 |

  De abajo hacia arriba: $5 = 101 _{2}$.
- $10 \div 8$ da cociente 1 y residuo 2, y $1 \div 8$ da cociente 0 y residuo 1, así que $10 = 12 _{8}$. En base 2:

  | Dividendo | Cociente entre 2 | Residuo |
  |:---|:---|:---|
  | 10 | 5 | 0 |
  | 5 | 2 | 1 |
  | 2 | 1 | 0 |
  | 1 | 0 | 1 |

  De abajo hacia arriba: $10 = 1010 _{2}$. En hexadecimal, diez es la A.

Así se llenan las filas de la tabla de 0 a 15 en las cuatro bases, que conviene tener a mano.

<details markdown="1">
<summary>La tabla de 0 a 15 en las cuatro bases</summary>

| Decimal | Binario (4 bits) | Octal · Hexadecimal |
|:---|:---|:---|
| 0 | 0000 | 0 · 0 |
| 1 | 0001 | 1 · 1 |
| 2 | 0010 | 2 · 2 |
| 3 | 0011 | 3 · 3 |
| 4 | 0100 | 4 · 4 |
| 5 | 0101 | 5 · 5 |
| 6 | 0110 | 6 · 6 |
| 7 | 0111 | 7 · 7 |
| 8 | 1000 | 10 · 8 |
| 9 | 1001 | 11 · 9 |
| 10 | 1010 | 12 · A |
| 11 | 1011 | 13 · B |
| 12 | 1100 | 14 · C |
| 13 | 1101 | 15 · D |
| 14 | 1110 | 16 · E |
| 15 | 1111 | 17 · F |

Los ceros de la izquierda en la columna binaria completan 4 bits y no cambian el valor: $0101 _{2} = 101 _{2} = 5$.

</details>

**Ejemplo resuelto (modelado) — ¿cabe en el contador?** Un contador de piezas guarda su cuenta en 6 bits. ¿Puede guardar el número 50? ¿Y el 70?

Cada residuo es un dígito, así que la cantidad de divisiones dice cuántos bits necesita el número.

| Dividendo | Cociente entre 2 | Residuo |
|:---|:---|:---|
| 50 | 25 | 0 |
| 25 | 12 | 1 |
| 12 | 6 | 0 |
| 6 | 3 | 0 |
| 3 | 1 | 1 |
| 1 | 0 | 1 |

Son seis residuos: $50 = 110010 _{2}$, que cabe en 6 bits. Con 70 hacen falta siete divisiones y da $70 = 1000110 _{2}$: siete bits, no cabe. Comprobación: $1000110 _{2} = 64 + 4 + 2 = 70$. El mayor número que cabe en 6 bits es $111111 _{2} = 63$.

**Su turno.** Escriba $13$ en base 2 y en base 8.

<details markdown="1">
<summary>Ver la respuesta</summary>

En base 2: $13 \div 2$ da 6, residuo 1; $6 \div 2$ da 3, residuo 0; $3 \div 2$ da 1, residuo 1; $1 \div 2$ da 0, residuo 1. De abajo hacia arriba, $13 = 1101 _{2}$.

En base 8: $13 \div 8$ da 1, residuo 5; $1 \div 8$ da 0, residuo 1. Entonces $13 = 15 _{8}$.

Comprobación: $1101 _{2} = 8 + 4 + 0 + 1 = 13$ y $15 _{8} = 1(8) + 5 = 13$.

</details>

> **Error común — leer los residuos de arriba hacia abajo.** En 150 a base 3, los residuos de arriba hacia abajo son 0, 2, 1, 2, 1. Escribir $02121 _{3}$ da otro número: $02121 _{3} = 2(27) + 1(9) + 2(3) + 1 = 70$, no 150. El primer residuo es el dígito de la derecha, y el último, el de la izquierda.
{: .warning }

**Para fijar:** hacia base 10, la expansión; desde base 10, las divisiones sucesivas, con los residuos leídos del último al primero.

---

# Parte V — El puente universal

*Lectura: unos 5 minutos.*

Con la expansión y las divisiones ya se puede convertir entre dos bases cualesquiera, aunque ninguna de las dos sea 10: basta pasar por la base 10, que hace de puente.

> **Puente universal.** Para convertir un entero de base $m$ a base $n$, el **puente universal** lo lleva primero de base $m$ a base 10 con la expansión polinómica, y después de base 10 a base $n$ con las divisiones sucesivas:
>
> $$N_m \;\xrightarrow{\text{expansión}}\; N_{10} \;\xrightarrow{\text{divisiones}}\; N_n$$
>
> Funciona con cualquier par de bases.
{: .important }

> **Estrategia — el puente.**
>
> 1. Si la base de origen no es 10, lleve el número a base 10 con la expansión.
> 2. Si la base de destino no es 10, lleve el resultado a esa base con las divisiones sucesivas.
> 3. Compruebe: el resultado, expandido, debe dar el mismo valor en base 10.
{: .tip }

**Ejemplo resuelto (cálculo) — $\mathrm{6A} _{16}$ a base 4.** Escriba $\mathrm{6A} _{16}$ en base 4.

Paso 1, a base 10 con la expansión (A = 10):

$$\begin{aligned}\mathrm{6A} _{16} &= 6(16^{1}) + 10(16^{0}) \\ &= 96 + 10 = 106\end{aligned}$$

Paso 2, de base 10 a base 4:

| Dividendo | Cociente entre 4 | Residuo |
|:---|:---|:---|
| 106 | 26 | 2 |
| 26 | 6 | 2 |
| 6 | 1 | 2 |
| 1 | 0 | 1 |

De abajo hacia arriba: $\mathrm{6A} _{16} = 1222 _{4}$. Comprobación: $1222 _{4} = 1(64) + 2(16) + 2(4) + 2(1) = 106$.

**Ejemplo resuelto (cálculo) — $42 _{5}$ a base 9 y a base 2.** Escriba $42 _{5}$ en base 9 y en base 2.

Paso 1, a base 10, una sola vez para los dos destinos:

$$\begin{aligned}42 _{5} &= 4(5^{1}) + 2(5^{0}) \\ &= 20 + 2 = 22\end{aligned}$$

Paso 2, a base 9: $22 \div 9$ da 2, residuo 4; $2 \div 9$ da 0, residuo 2. De abajo hacia arriba, $42 _{5} = 24 _{9}$.

Paso 2, a base 2:

| Dividendo | Cociente entre 2 | Residuo |
|:---|:---|:---|
| 22 | 11 | 0 |
| 11 | 5 | 1 |
| 5 | 2 | 1 |
| 2 | 1 | 0 |
| 1 | 0 | 1 |

De abajo hacia arriba, $42 _{5} = 10110 _{2}$. Comprobación: $24 _{9} = 2(9) + 4 = 22$ y $10110 _{2} = 16 + 4 + 2 = 22$.

**Ejemplo resuelto (modelado) — un cronómetro y un registro.** Un cronómetro marca 2 horas, 5 minutos y 30 segundos, y un registro de la máquina que lo lee guarda el tiempo en segundos, escrito en hexadecimal. ¿Qué guarda el registro?

Horas, minutos y segundos son una notación posicional en base 60: cada posición vale 60 veces la de su derecha, y sus «dígitos» van de 0 a 59. El puente sirve igual. Paso 1, a base 10:

$$\begin{aligned}&2(60^{2}) + 5(60^{1}) + 30(60^{0}) \\ &= 7200 + 300 + 30 = 7530\end{aligned}$$

Paso 2, de base 10 a base 16:

| Dividendo | Cociente entre 16 | Residuo |
|:---|:---|:---|
| 7530 | 470 | 10 (A) |
| 470 | 29 | 6 |
| 29 | 1 | 13 (D) |
| 1 | 0 | 1 |

De abajo hacia arriba, el registro guarda $\mathrm{1D6A} _{16}$. Comprobación: $\mathrm{1D6A} _{16} = 1(4096) + 13(256) + 6(16) + 10(1)$, que da $4096 + 3328 + 96 + 10 = 7530$.

> **Duda frecuente — ¿el puente sirve entre una base par y una impar? ¿Y con parte decimal?** Sirve entre cualquier par de bases, par o impar, como en $42 _{5} = 10110 _{2}$. Con parte decimal, la expansión funciona (Parte II), pero llevar la parte fraccionaria **desde** base 10 a otra base tiene un procedimiento propio que no es parte de este curso. En los ejercicios, las divisiones sucesivas se hacen solo con números enteros.
{: .note }

**Su turno.** Escriba $31 _{4}$ en base 6.

<details markdown="1">
<summary>Ver la respuesta</summary>

Paso 1: $31 _{4} = 3(4) + 1 = 13$. Paso 2: $13 \div 6$ da 2, residuo 1; $2 \div 6$ da 0, residuo 2. De abajo hacia arriba, $31 _{4} = 21 _{6}$. Comprobación: $21 _{6} = 2(6) + 1 = 13$.

</details>

**Para fijar:** entre dos bases cualesquiera, primero a base 10 con la expansión y después a la base de destino con las divisiones.

---

# Parte VI — El atajo entre 2, 8 y 16

*Lectura: unos 8 minutos.*

El puente siempre funciona, pero entre las bases 2, 8 y 16 hay un camino más corto que no pasa por la base 10 y que se hace sin divisiones. Es el que se usa al leer un registro o una dirección de memoria. La Figura 3 muestra los dos caminos.

![Mapa de las conversiones. A la izquierda, el puente universal: una caja «base m» lleva con una flecha rotulada «expansión» a una caja «base 10», y de ella sale otra flecha rotulada «divisiones sucesivas» a una caja «base n». A la derecha, el atajo: tres cajas, «base 2» abajo, «base 8» arriba a la izquierda y «base 16» arriba a la derecha. Entre base 2 y base 8 hay una flecha doble rotulada «grupos de 3 bits», y entre base 2 y base 16 otra rotulada «grupos de 4 bits». Entre base 8 y base 16 no hay flecha; una nota dice: entre 8 y 16, por la base 2.]({{ '/assets/images/lessons/mod4/clase22/f3-mapa.svg' | relative_url }})

*Figura 3. Los dos caminos: el puente universal, por la base 10, entre dos bases cualesquiera, y el atajo entre 2, 8 y 16, que entre 8 y 16 pasa por la base 2.*

> **Agrupación de bits.** Como $8 = 2^{3}$, cada dígito octal corresponde a un grupo de exactamente 3 bits, y como $16 = 2^{4}$, cada dígito hexadecimal corresponde a un grupo de 4 bits. La **agrupación de bits** convierte sin pasar por la base 10:
>
> - de binario a octal o a hexadecimal, se agrupan los bits **desde la derecha**, de a 3 o de a 4; si el último grupo de la izquierda queda incompleto, se rellena con ceros a la izquierda, y cada grupo se cambia por su dígito;
> - de octal o hexadecimal a binario, cada dígito se cambia por su grupo de 3 o de 4 bits.
>
> El atajo vale porque una base es potencia de la otra. Entre 8 y 16 ninguna es potencia de la otra: se pasa por la base 2.
{: .important }

Para usar el atajo hay que tener a mano los grupos; conviene aprenderlos de memoria.

| Valor | Dígito octal y sus 3 bits | Dígito hexadecimal y sus 4 bits |
|:---|:---|:---|
| 0 | 0 = 000 | 0 = 0000 |
| 1 | 1 = 001 | 1 = 0001 |
| 2 | 2 = 010 | 2 = 0010 |
| 3 | 3 = 011 | 3 = 0011 |
| 4 | 4 = 100 | 4 = 0100 |
| 5 | 5 = 101 | 5 = 0101 |
| 6 | 6 = 110 | 6 = 0110 |
| 7 | 7 = 111 | 7 = 0111 |
| 8 | — | 8 = 1000 |
| 9 | — | 9 = 1001 |
| 10 | — | A = 1010 |
| 11 | — | B = 1011 |
| 12 | — | C = 1100 |
| 13 | — | D = 1101 |
| 14 | — | E = 1110 |
| 15 | — | F = 1111 |

> **Estrategia — el atajo.**
>
> 1. De binario a octal o hexadecimal: agrupe los bits desde la derecha, de a 3 o de a 4; rellene con ceros a la izquierda el último grupo; cambie cada grupo por su dígito.
> 2. De octal o hexadecimal a binario: cambie cada dígito por su grupo completo de 3 o de 4 bits: un 2 hexadecimal es `0010`, no `10`.
> 3. Entre octal y hexadecimal: pase por binario con el paso 2 y reagrupe con el paso 1.
{: .tip }

**Ejemplo resuelto (cálculo) — $11110101101 _{2}$ a octal y a hexadecimal.** Escriba $11110101101 _{2}$ en base 8 y en base 16.

En grupos de 3 desde la derecha, el último queda con dos bits, `11`, y se rellena con un cero: `011`.

$$\underbrace{011} _{3}\;\underbrace{110} _{6}\;\underbrace{101} _{5}\;\underbrace{101} _{5}$$

En grupos de 4 desde la derecha, el último queda con tres bits, `111`, y se rellena: `0111`.

$$\underbrace{0111} _{7}\;\underbrace{1010} _{\mathrm{A}}\;\underbrace{1101} _{\mathrm{D}}$$

Entonces $11110101101 _{2} = 3655 _{8} = \mathrm{7AD} _{16}$. Los dos valen 1965 en base 10.

**Ejemplo resuelto (cálculo) — $1111110 _{2}$ a octal y a hexadecimal.** Escriba $1111110 _{2}$ en base 8 y en base 16.

$$\underbrace{001} _{1}\;\underbrace{111} _{7}\;\underbrace{110} _{6} \qquad \underbrace{0111} _{7}\;\underbrace{1110} _{\mathrm{E}}$$

En octal, el primer grupo se completó con dos ceros; en hexadecimal, con uno. Entonces $1111110 _{2} = 176 _{8} = \mathrm{7E} _{16}$, y los dos valen 126.

**Ejemplo resuelto (justificación) — por qué funciona, y por qué no entre 8 y 16.** En binario, el peso de la posición $4k$ es $2^{4k} = (2^{4})^{k} = 16^{k}$. Un grupo de 4 bits en las posiciones $4k$ a $4k + 3$ aporta su valor, de 0 a 15, multiplicado por $16^{k}$: exactamente lo que aporta un dígito hexadecimal en la posición $k$. Con grupos de 3 bits pasa lo mismo, porque $2^{3k} = 8^{k}$.

Entre 8 y 16 no hay atajo de un dígito por grupo: un dígito octal es un grupo de 3 bits y uno hexadecimal, de 4, así que un dígito de una base no corresponde a un número entero de dígitos de la otra. Por ejemplo, $70 _{8} = 7(8) + 0 = 56$. Por binario: $70 _{8} = 111\,000 _{2}$, que reagrupado de a 4 es $0011\,1000 _{2} = 38 _{16}$, y $38 _{16} = 3(16) + 8 = 56$. Cambiar dígito por dígito daría $70 _{16} = 112$: otro número.

**Ejemplo resuelto (modelado) — los permisos de un archivo.** En Unix y Linux, los permisos de un archivo se escriben en octal, como `755`: un dígito para el dueño, uno para su grupo y uno para los demás. Cada dígito son 3 bits, que dicen si se permite leer (r), escribir (w) y ejecutar (x). ¿Qué permite `755`?

$$755 _{8} = \underbrace{111} _{7}\;\underbrace{101} _{5}\;\underbrace{101} _{5}$$

El dueño tiene `111`: leer, escribir y ejecutar (`rwx`). El grupo y los demás tienen `101`: leer y ejecutar, sin escribir (`r-x`). Cada permiso es un bit, y el octal escribe los nueve bits con tres dígitos.

<details markdown="1">
<summary>Más ejemplos resueltos: de hexadecimal y octal a binario</summary>

**Ejemplo resuelto (cálculo) — $\mathrm{9F2} _{16}$ y $170 _{8}$ a binario.** Cada dígito se cambia por su grupo:

$$\begin{aligned}\mathrm{9F2} _{16} &= \underbrace{1001} _{9}\;\underbrace{1111} _{\mathrm{F}}\;\underbrace{0010} _{2} \\ &= 100111110010 _{2}\end{aligned}$$

$$\begin{aligned}170 _{8} &= \underbrace{001} _{1}\;\underbrace{111} _{7}\;\underbrace{000} _{0} \\ &= 001111000 _{2}\end{aligned}$$

Los ceros de la izquierda no cambian el valor: $001111000 _{2} = 1111000 _{2} = 120$. Se escriben para conservar los grupos completos.

</details>

**Su turno.** Escriba $\mathrm{2D} _{16}$ en base 8, pasando por binario.

<details markdown="1">
<summary>Ver la respuesta</summary>

A binario, dígito por dígito: $\mathrm{2D} _{16} = 0010\,1101 _{2} = 101101 _{2}$. Reagrupado de a 3 desde la derecha: $101\,101$, es decir, $55 _{8}$. Comprobación: $\mathrm{2D} _{16} = 2(16) + 13 = 45$ y $55 _{8} = 5(8) + 5 = 45$. Los dos ceros de la izquierda del 2 se pueden quitar porque quedan al comienzo del número; en cualquier otra posición, como el 2 de $\mathrm{9F2} _{16}$, el grupo va completo.

</details>

> **Error común — agrupar desde la izquierda.** En $1111110 _{2}$, agrupar de a 3 desde la izquierda da `111`, `111` y un `0` suelto; completarlo a la derecha, `000`, escribe $770 _{8} = 504$, no 126. Los ceros que se agregan a la derecha cambian el valor; los de la izquierda, no. Se agrupa desde la derecha y se rellena a la izquierda.
{: .warning }

**Para fijar:** entre 2 y 8, grupos de 3 bits; entre 2 y 16, grupos de 4; siempre desde la derecha. Entre 8 y 16, por la base 2.

---

## Para profundizar

*Este bloque no se evalúa.*

**La suma binaria.** Las operaciones en base 2 siguen las reglas de la base 10, con el 2 en el papel del 10: $1 _{2} + 1 _{2} = 10 _{2}$, porque uno más uno es dos, que en binario se escribe con un 1 que se lleva a la posición siguiente. Por ejemplo, $1001 _{2} + 111 _{2} = 10000 _{2}$ ($9 + 7 = 16$). La aritmética binaria se estudia en Arquitectura de Computadores. En la [4.2 Circuitos lógicos]({{ '/lessons/mod4/clase23/' | relative_url }}), Parte III, aparece otro signo $+$, el del álgebra booleana, con el que $1 + 1 = 1$: no es esta suma.

**La parte fraccionaria desde base 10.** Existe un procedimiento para llevar a otra base la parte fraccionaria de un número en base 10; no es parte de este curso.

---

# 🗂️ Expediente Sensores — Los códigos del tablero

*Este bloque aplica —no explica— los conceptos ya vistos.*

Volvamos al equipo. La pantalla del panel dice `9B`, la bitácora dice 155 y el manual dice `233`. La pista está en los dígitos: de las cuatro bases de la lección, solo la 16 tiene la B, así que el código del panel es hexadecimal, $\mathrm{9B} _{16}$. El manual escribe en octal, $233 _{8}$, y la bitácora del técnico, en base 10, como todo número que se escribe sin subíndice.

**Paso 1, el panel.** Con el atajo, cada dígito hexadecimal es un grupo de 4 bits: 9 es `1001` y B es `1011`.

$$\begin{aligned}\mathrm{9B} _{16} &= \underbrace{1001} _{9}\;\underbrace{1011} _{\mathrm{B}} \\ &= 10011011 _{2}\end{aligned}$$

**Paso 2, el manual.** Reagrupado de a 3 desde la derecha, con un cero de relleno:

$$\begin{aligned}10011011 _{2} &= \underbrace{010} _{2}\;\underbrace{011} _{3}\;\underbrace{011} _{3} \\ &= 233 _{8}\end{aligned}$$

**Paso 3, la bitácora.** Con la expansión: $\mathrm{9B} _{16} = 9(16) + 11 = 155$, y $233 _{8} = 2(64) + 3(8) + 3 = 155$.

Los tres documentos dicen lo mismo: $\mathrm{9B} _{16} = 233 _{8} = 155 = 10011011 _{2}$. Y los ocho bits son los ocho sensores de la línea, del sensor 7, a la izquierda, al sensor 0, a la derecha: están activos los sensores 7, 4, 3, 1 y 0. Son los mismos ocho bombillos de la Figura 2, ahora en un tablero.

> **Conexión con computación — conversiones propias contra `int(s, b)`.** Dos funciones hacen a mano lo que hace la lección: `a_decimal` es la expansión polinómica y `desde_decimal` son las divisiones sucesivas. Python ya trae `int(cadena, base)`, que convierte a base 10; las funciones propias se comparan con ella.
>
> ```python
> DIGITOS = "0123456789ABCDEF"
>
> def a_decimal(cadena, base):
>     """Expansion polinomica: cada digito por su peso, y se suma."""
>     total = 0
>     n = len(cadena)
>     for i, d in enumerate(cadena):
>         valor = DIGITOS.index(d)
>         if valor >= base:
>             raise ValueError("digito no valido en esta base: " + d)
>         total += valor * base ** (n - 1 - i)
>     return total
>
> def desde_decimal(numero, base):
>     """Divisiones sucesivas: los residuos, del ultimo al primero."""
>     if numero == 0:
>         return "0"
>     residuos = []
>     while numero > 0:
>         numero, r = divmod(numero, base)
>         residuos.append(DIGITOS[r])
>     return "".join(reversed(residuos))
>
> # Los tres documentos de la planta dicen el mismo numero
> panel, bitacora, manual = "9B", "155", "233"
> assert a_decimal(panel, 16) == a_decimal(bitacora, 10) == a_decimal(manual, 8) == 155
>
> # Los ocho bits del estado y los sensores activos (del 7 al 0)
> estado = desde_decimal(155, 2)
> assert estado == "10011011"
> activos = [7 - i for i, bit in enumerate(estado) if bit == "1"]
> assert activos == [7, 4, 3, 1, 0]
>
> # Las funciones propias coinciden con int(s, b)
> for cadena, base in [("9B", 16), ("233", 8), ("10011011", 2), ("303", 7)]:
>     assert a_decimal(cadena, base) == int(cadena, base)
>     assert desde_decimal(int(cadena, base), base) == cadena
>
> # Un digito igual o mayor que la base se rechaza
> try:
>     a_decimal("83", 7)
>     assert False, "83 no es un numero de base 7"
> except ValueError:
>     pass
> print("todo PASA")
> ```
>
> El `for` de las cuatro comparaciones prueba cuatro casos, no todos: lo que garantiza que las dos funciones sirven para cualquier entero no negativo (en bases de 2 a 16, con las letras A a F en mayúscula) es la definición de la notación posicional, de la que salen la expansión y las divisiones.
{: .tip }

## Veredicto — El equipo cierra el caso

El equipo escribe en el canal de la planta:

> *"Los tres códigos son el mismo estado: 9B en hexadecimal, 233 en octal y 155 en decimal son los ocho bits 10011011. Están activos los sensores 7, 4, 3, 1 y 0. Para no repetir la confusión, el tablero de la plataforma mostrará el código con su base, $\mathrm{9B} _{16}$, y al lado la lista de sensores activos."*

La planta responde con un pedido nuevo: quiere que una alarma se encienda sola según la combinación de sensores que esté activa, sin que nadie mire la pantalla. Los bits ya tienen nombre; falta saber cómo el hardware los combina para tomar una decisión. Eso es lo que hace un circuito lógico, el tema de la [4.2 Circuitos lógicos]({{ '/lessons/mod4/clase23/' | relative_url }}).

---

## Errores frecuentes — repaso rápido

| Error | Dónde se explica | Por qué está mal |
|:---|:---|:---|
| Omitir el subíndice de la base | Parte II | Sin subíndice, el número se lee en base 10 |
| Usar un dígito igual o mayor que la base | Parte III | En base $b$, los dígitos van de 0 a $b - 1$ |
| Leer los residuos de arriba hacia abajo | Parte IV | El último residuo es el dígito de la izquierda |
| Omitir un 0 interior, como $33 _{7}$ por $303 _{7}$ | Parte IV | Cada residuo es un dígito, también el 0 |
| Agrupar los bits desde la izquierda | Parte VI | Se agrupa desde la derecha y se rellena a la izquierda |
| Cambiar dígito por dígito entre 8 y 16 | Parte VI | Ninguna de las dos es potencia de la otra: se pasa por la base 2 |

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Notación posicional | Para leer cualquier número | $N_b = \sum d_i \times b^{i}$, con $0 \le d_i \le b - 1$ |
| Expansión polinómica | De cualquier base a base 10 | Cada dígito por su peso $b^{i}$, y se suma |
| Divisiones sucesivas | De un entero en base 10 a cualquier base | Residuos leídos del último al primero |
| Puente universal | Un entero, entre dos bases cualesquiera | $N_m \to N_{10} \to N_n$ |
| Agrupación de bits | Entre 2, 8 y 16 | 3 bits por dígito octal y 4 por dígito hexadecimal, desde la derecha; entre 8 y 16, por la base 2 |
| Dígitos hexadecimales | Base 16 | A = 10, B = 11, C = 12, D = 13, E = 14, F = 15 |

## Ejercicios propuestos

Van por Partes. La autoevaluación de esta lección está en [Autoevaluación 22 - 4.1 Sistemas numéricos]({{ '/lessons/mod4/clase22_autoevaluacion/' | relative_url }}), y el taller, en [Taller 9 - Sistemas Numéricos]({{ '/resources/talleres/taller9/' | relative_url }}).

**Parte I — La información en dos valores**

**P1.** *(cálculo)* Escriba los voltajes que lleva un cable que transmite los bits `10110`, en ese orden.

**P2.** *(modelado)* Un receptor lee cuatro voltajes: 0,2 V; 4,9 V; 5,1 V y 0,1 V. Si cada lectura se asigna al nivel más cercano, 0 V o 5 V, ¿qué bits recibió?

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** 5 V, 0 V, 5 V, 5 V y 0 V.

**P2.** 0,2 V y 0,1 V están más cerca de 0 V; 4,9 V y 5,1 V, de 5 V. Los bits son `0110`.

</details>

**Parte II — Notación posicional y expansión polinómica**

**P3.** *(cálculo)* Calcule el valor en base 10 de $3021 _{4}$ y de $110.01 _{2}$.

**P4.** *(justificación)* ¿Cuál es el mayor número de tres dígitos en base 8? Escriba su expansión y su valor en base 10, y explique por qué es una unidad menos que $8^{3}$.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P3.** $3021 _{4} = 3(64) + 0(16) + 2(4) + 1(1) = 201$ y $110.01 _{2} = 4 + 2 + 0 + 0 + 0.25 = 6.25$.

**P4.** Es $777 _{8} = 7(64) + 7(8) + 7(1) = 511$, una unidad menos que $8^{3} = 512$. La razón: cada 7 es $8 - 1$, y al multiplicar, los términos del medio se cancelan.

$$\begin{aligned}777 _{8} &= (8 - 1)(64) + (8 - 1)(8) + (8 - 1)(1) \\ &= (512 - 64) + (64 - 8) + (8 - 1) \\ &= 512 - 1 = 8^{3} - 1\end{aligned}$$

</details>

**Parte III — Las bases 2, 8, 10 y 16**

**P5.** *(cálculo)* Calcule el valor en base 10 de $\mathrm{2F} _{16}$ y de $765 _{8}$.

**P6.** *(justificación)* Decida si cada número es válido en su base y diga por qué: $1010 _{2}$, $802 _{8}$, $\mathrm{7G} _{16}$, $999 _{10}$ y $1210 _{2}$.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P5.** $\mathrm{2F} _{16} = 2(16) + 15 = 47$ y $765 _{8} = 7(64) + 6(8) + 5 = 501$.

**P6.** $1010 _{2}$ es válido (solo 0 y 1). $802 _{8}$ no: el 8 no es dígito de base 8. $\mathrm{7G} _{16}$ no: la G no es dígito hexadecimal. $999 _{10}$ es válido. $1210 _{2}$ no: el 2 no es un bit.

</details>

**Parte IV — Divisiones sucesivas**

**P7.** *(cálculo)* Escriba $100$ en base 2, en base 8 y en base 16, con divisiones sucesivas. Para la base 2, complete la tabla: escriba los dos cocientes y los dos residuos que faltan.

| Dividendo | Cociente entre 2 | Residuo |
|:---|:---|:---|
| 100 | 50 | 0 |
| 50 | 25 | 0 |
| 25 | ? | 1 |
| 12 | 6 | ? |
| 6 | ? | 0 |
| 3 | 1 | ? |
| 1 | 0 | 1 |

**P8.** *(modelado)* Un registro guarda números de 5 bits. ¿Cabe el 40? ¿Cuál es el mayor número que cabe?

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P7.** La tabla completa:

| Dividendo | Cociente entre 2 | Residuo |
|:---|:---|:---|
| 100 | 50 | 0 |
| 50 | 25 | 0 |
| 25 | 12 | 1 |
| 12 | 6 | 0 |
| 6 | 3 | 0 |
| 3 | 1 | 1 |
| 1 | 0 | 1 |

De abajo hacia arriba: $100 = 1100100 _{2}$. En base 8: $100 \div 8$ da 12, residuo 4; $12 \div 8$ da 1, residuo 4; $1 \div 8$ da 0, residuo 1. De abajo hacia arriba, $144 _{8}$. En base 16: $100 \div 16$ da 6, residuo 4; $6 \div 16$ da 0, residuo 6. De abajo hacia arriba, $64 _{16}$. Comprobación: $1100100 _{2} = 64 + 32 + 4 = 100$, $144 _{8} = 1(64) + 4(8) + 4 = 100$ y $64 _{16} = 6(16) + 4 = 100$.

**P8.** $40 \div 2$ da 20, residuo 0; $20 \div 2$ da 10, residuo 0; $10 \div 2$ da 5, residuo 0; $5 \div 2$ da 2, residuo 1; $2 \div 2$ da 1, residuo 0; $1 \div 2$ da 0, residuo 1. De abajo hacia arriba, $40 = 101000 _{2}$: seis divisiones, es decir, 6 bits, así que no cabe. Comprobación: $101000 _{2} = 32 + 8 = 40$. El mayor número de 5 bits es $11111 _{2} = 31$, porque $16 + 8 + 4 + 2 + 1 = 31$.

</details>

**Parte V — El puente universal**

**P9.** *(cálculo)* Escriba $123 _{4}$ en base 5 y compruebe el resultado.

**P10.** *(justificación · reto)* Sin hacer divisiones, explique por qué $64$ se escribe $100 _{8}$ en base 8 y $1000000 _{2}$ en base 2.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P9.** $123 _{4} = 1(16) + 2(4) + 3 = 27$. Luego $27 \div 5$ da 5, residuo 2; $5 \div 5$ da 1, residuo 0; $1 \div 5$ da 0, residuo 1. De abajo hacia arriba, $102 _{5}$. Comprobación: $102 _{5} = 25 + 0 + 2 = 27$.

**P10.** $64 = 8^{2}$, así que es un 1 en la posición 2 de base 8 y ceros en las demás: $100 _{8}$. También $64 = 2^{6}$, un 1 en la posición 6 de base 2: $1000000 _{2}$. En cualquier base $b$, la potencia $b^{k}$ se escribe como un 1 seguido de $k$ ceros.

</details>

**Parte VI — El atajo entre 2, 8 y 16**

**P11.** *(cálculo)* Escriba $101101110 _{2}$ en octal y en hexadecimal con el atajo.

**P12.** *(modelado)* Un archivo tiene permisos `640`. Escriba sus nueve bits y diga qué puede hacer el dueño, su grupo y los demás.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P11.** De a 3: $101\,101\,110$, es decir, $556 _{8}$. De a 4, con relleno: $0001\,0110\,1110$, es decir, $\mathrm{16E} _{16}$. Los dos valen 366.

**P12.** $640 _{8} = 110\,100\,000 _{2}$. El dueño puede leer y escribir (`rw-`), el grupo solo leer (`r--`) y los demás nada (`---`).

</details>

**Anote su duda para la clase:** ¿en qué conversión dudó más sobre el orden: al leer los residuos o al formar los grupos de bits?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §4.2, «Integer Representations and Algorithms»: la representación de un entero en base $b$, el algoritmo de las divisiones sucesivas y la conversión entre binario, octal y hexadecimal.
- Freitas, J. A. N. L. F. *How exactly does binary code work?* TED-Ed. En inglés. El video de la Parte I.
- The Open Group (2024). *The Open Group Base Specifications*, Issue 8, utilidad [`chmod`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html). En inglés. Los permisos de archivo en octal de la Parte VI.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
