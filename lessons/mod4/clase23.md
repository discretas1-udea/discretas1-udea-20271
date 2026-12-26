---
layout: default
title: 4.2 Circuitos lógicos
parent: Álgebra de Boole
nav_order: 2
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 4.2 Circuitos lógicos
{: .no_toc }
### Interruptores en serie y en paralelo, la caja negra, las siete compuertas, y cómo se pasa del circuito a la tabla y a la expresión, y de vuelta
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 4: Álgebra de Boole*

---

## Cerrando el caso anterior

La [4.1 Sistemas numéricos]({{ '/lessons/mod4/clase22/' | relative_url }}) cerró con un pedido de la planta química: una alarma que se encienda sola según la combinación de sensores que esté activa, sin que nadie mire la pantalla. Los bits de los sensores ya tienen nombre. Falta saber cómo el hardware los combina para tomar una decisión.

## El caso — el panel viejo de la alarma

La planta ya tiene un panel viejo que hace algo parecido: recibe tres sensores, $x$, $y$ y $z$ (cada uno vale 1 si detecta su condición y 0 si no), y enciende una luz de alarma, $f$. Nadie conserva la descripción del panel en palabras; solo queda el dibujo de su circuito. Un técnico nuevo lo lee y escribe en la bitácora: «la alarma suena con cualquier combinación de sensores». Pero el registro del panel muestra la luz **apagada** con $x = 0$, $y = 0$ y $z = 1$.

¿Se equivoca el técnico o se equivoca el registro? Para decidirlo hay que leer un circuito pieza por pieza y obtener su tabla. Al final de la lección, en el Expediente Sensores, el equipo cierra el caso.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Negación, conjunción, disyunción y disyunción exclusiva | $\neg p$, $p \land q$, $p \lor q$ y $p \oplus q$, con sus tablas de verdad | [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}) |
| Bicondicional | $p \leftrightarrow q$ es verdadero cuando $p$ y $q$ tienen el mismo valor | [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}) |
| Tablas de verdad con 1 y 0 | Con $n$ variables hay $2^{n}$ filas, en orden ascendente | [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), Parte I |
| Señal binaria y bit | Una señal con dos valores, 0 y 1, que eléctricamente son dos voltajes | [4.1]({{ '/lessons/mod4/clase22/' | relative_url }}), Parte I |

**Al terminar esta lección, usted podrá:**

- **Relacionar** los interruptores en serie y en paralelo y las siete compuertas con su tabla y su expresión, en la notación de la lógica proposicional y en la de Boole.
- **Obtener** la tabla y la expresión de un circuito dado, nombrando la salida de cada compuerta, y **comprobarla** con una fila evaluada sobre el circuito.
- **Construir** el circuito de una expresión, y el de una tabla con la suma de mintérminos.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 20 minutos): el caso anterior y el caso; en la Parte I, las dos definiciones y la Figura 1; en la Parte II, la definición y el párrafo de la compuerta lógica; en la Parte III, la definición, la Figura 3 y el párrafo que la sigue, la tabla de las dos notaciones y el Error común; en la Parte IV, la definición, la Figura 6, la tabla de verdad y el Error común; en la Parte V, la Estrategia, el Ejemplo 1b y el Error común; en la Parte VI, la definición, la Estrategia y el Ejemplo 3a; en la Parte VII, la definición, la Estrategia y la tabla y la expresión del Ejemplo 5; en el Expediente, los pasos 1 a 3; el Veredicto y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Interruptores en serie y en paralelo

*Lectura: unos 5 minutos.*

En 1854, George Boole escribió la lógica con símbolos algebraicos. Casi un siglo después, en un artículo de 1938 que salió de su tesis de maestría, Claude Shannon mostró que un interruptor se comporta como una proposición: está cerrado o abierto, como una proposición es verdadera o falsa. Con esa idea, el álgebra de Boole sirvió para analizar cualquier circuito hecho con interruptores, y más tarde los circuitos de los computadores.

| | George Boole | Claude Shannon |
|:---|:---|:---|
| Época | Siglo XIX (1815–1864) | Siglo XX (1916–2001) |
| Aporte | Escribió la lógica con símbolos algebraicos: el álgebra de Boole | Aplicó el álgebra de Boole a los circuitos de interruptores |
| Obra | *An Investigation of the Laws of Thought* (1854) | *A Symbolic Analysis of Relay and Switching Circuits* (1938) |

> **Circuito lógico.** Un **circuito lógico** (o circuito digital) recibe señales binarias de entrada y produce señales binarias de salida: cada entrada y cada salida vale 0 o 1. En los circuitos de esta Parte, un interruptor cerrado vale 1 y uno abierto vale 0; un foco encendido vale 1 y uno apagado vale 0.
{: .important }

**Ejemplo resuelto (modelado) — un interruptor y un foco.** Un circuito tiene un solo interruptor, $P$, y un foco, $L$. Visto desde afuera es una caja con una entrada, $P$, y una salida, $L$. ¿Qué relación hay entre los dos?

| $P$ | $L$ |
|:---:|:---:|
| 0 | 0 |
| 1 | 1 |
{: .tabla-verdad }

Con el interruptor abierto la corriente no pasa y el foco está apagado; cerrado, la corriente pasa y el foco se enciende. El foco repite el estado del interruptor: $L = P$.

> **Interruptores en serie y en paralelo.** Dos interruptores están **en serie** cuando la corriente tiene que pasar por los dos, uno después del otro. Están **en paralelo** cuando la corriente tiene dos caminos y puede pasar por cualquiera de ellos.
{: .important }

![Dos circuitos con una pila, dos interruptores, P y Q, y un foco L. Arriba, en serie: P y Q están uno después del otro en el mismo cable, y debajo se lee: L es P y Q. Abajo, en paralelo: P está en un camino y Q en otro, los dos caminos se unen antes del foco, y debajo se lee: L es P o Q. Una nota dice: interruptor cerrado = 1, abierto = 0; foco encendido = 1, apagado = 0.]({{ '/assets/images/lessons/mod4/clase23/f1-interruptores.svg' | relative_url }})

*Figura 1. Dos interruptores en serie (arriba) y en paralelo (abajo).*

**Ejemplo resuelto (justificación) — dos interruptores en serie.** En el circuito de arriba de la Figura 1, ¿cuándo se enciende el foco?

| $P$ | $Q$ | $L$ |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |
{: .tabla-verdad }

La corriente tiene que atravesar los dos interruptores. Con $P$ cerrado y $Q$ abierto (la fila $1\ 0$), la corriente se detiene en $Q$ y el foco está apagado. Solo se enciende con los dos cerrados. Es la tabla de la conjunción: $L = P \land Q$.

**Ejemplo resuelto (modelado) — dos interruptores en paralelo.** En el circuito de abajo de la Figura 1, ¿cuándo se enciende el foco?

| $P$ | $Q$ | $L$ |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |
{: .tabla-verdad }

Basta un camino cerrado para que la corriente llegue al foco. Solo se apaga con los dos abiertos. Es la tabla de la disyunción: $L = P \lor Q$.

<details markdown="1">
<summary>Una nota histórica: la convención de Shannon</summary>

La tabla del artículo de Shannon usa la convención contraria a la de este curso: allí el 0 es el circuito cerrado y la suma $X + Y$ representa la conexión en serie. Las dos convenciones describen los mismos circuitos; este curso usa la de la Figura 1, con cerrado = 1, en serie = $\land$ y en paralelo = $\lor$.

</details>

**Su turno.** Un interruptor $P$ está en serie con un par de interruptores, $Q$ y $R$, que están en paralelo entre sí. ¿Qué expresión tiene el foco? ¿Se enciende con $P = 1$, $Q = 0$ y $R = 1$?

<details markdown="1">
<summary>Ver la respuesta</summary>

La corriente tiene que pasar por $P$ y después por $Q$ o por $R$: $L = P \land (Q \lor R)$. Con $P = 1$, $Q = 0$ y $R = 1$: $Q \lor R = 1$ y $L = 1 \land 1 = 1$. El foco se enciende.

</details>

**Para fijar:** en serie, la corriente pasa por los dos interruptores: $\land$. En paralelo, por cualquiera: $\lor$.

---

# Parte II — La caja negra, la tabla de entrada y salida y la compuerta lógica

*Lectura: unos 5 minutos.*

Un circuito real tiene miles de piezas, pero para usarlo basta saber qué sale con cada combinación de entradas. Esta Parte describe un circuito desde afuera y presenta las piezas con que se arma por dentro.

> **Caja negra y tabla de entrada y salida.** Una **caja negra** es un modelo de un sistema del que se observan las entradas y las salidas, sin mirar cómo funciona por dentro. Su funcionamiento queda descrito por completo con su **tabla de entrada y salida**: la tabla de verdad que lista todas las combinaciones de las entradas, en orden ascendente, con la salida de cada una. La salida es una función de las entradas; con tres entradas, $S = f(P, Q, R)$.
{: .important }

![A la izquierda, una caja negra con tres flechas que entran, P, Q y R, y una que sale, S; debajo se lee S = f(P, Q, R). A la derecha, el sumador completo como caja negra: entran A, B y C sub in, salen S y C sub out; debajo se lee S = f1(A, B, C sub in) y C sub out = f2(A, B, C sub in).]({{ '/assets/images/lessons/mod4/clase23/f2-caja-negra.svg' | relative_url }})

*Figura 2. La caja negra de tres entradas y una salida (izquierda) y una etapa del sumador completo (derecha).*

**Ejemplo resuelto (cálculo) — leer una tabla de entrada y salida.** Una caja negra con entradas $P$, $Q$ y $R$ y salida $S$ tiene esta tabla. ¿Cuánto vale $S$ con $P = 1$, $Q = 0$ y $R = 1$? ¿Y con las tres en 1?

| $P$ | $Q$ | $R$ | $S$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |
{: .tabla-verdad }

Se busca la fila con esos valores. La fila $1\ 0\ 1$ da $S = 0$, y la fila $1\ 1\ 1$ da $S = 1$.

**Qué conviene observar.** La consulta se hace por los valores de las entradas, no por el número de la fila: «la tercera fila» es $0\ 1\ 0$ en esta tabla, pero sería otra en una tabla ordenada de otra manera.

Los circuitos complicados se arman con circuitos pequeños llamados **compuertas lógicas**: una compuerta lógica es un circuito con una o más entradas y una salida, que calcula un conectivo de la lógica. Las Partes III y IV presentan siete.

**Ejemplo resuelto (modelado) — el sumador completo.** Un computador suma números binarios bit a bit. Una etapa de un sumador suma un bit de cada número, $A$ y $B$, más el acarreo que llega de la etapa anterior, $C_{\text{in}}$. Da dos salidas: el bit de la suma, $S$, y el acarreo que pasa a la etapa siguiente, $C_{\text{out}}$. Como caja negra (Figura 2, derecha), $S = f_1(A, B, C_{\text{in}})$ y $C_{\text{out}} = f_2(A, B, C_{\text{in}})$. Por dentro se arma con compuertas lógicas, que las Partes III y IV presentan; para usarlo basta su tabla.

<details markdown="1">
<summary>La tabla del sumador completo</summary>

Cada fila suma tres bits; por ejemplo, $1 + 0 + 1 = 2 = 10 _{2}$.

$S$ es el bit de la derecha del resultado y $C_{\text{out}}$ el de la izquierda: en el ejemplo, $S = 0$ y $C_{\text{out}} = 1$.

| $A$ | $B$ | $C_{\text{in}}$ | $S$ | $C_{\text{out}}$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |
{: .tabla-verdad }

La columna $S$ es la misma $S$ del ejemplo anterior: aquella caja negra era el bit de la suma de un sumador.

</details>

**Su turno.** ¿Cuántas filas tiene la tabla de entrada y salida de una caja negra con cuatro entradas? En la tabla del primer ejemplo, ¿cuánto vale $S$ con $P = 0$, $Q = 1$ y $R = 1$?

<details markdown="1">
<summary>Ver la respuesta</summary>

Con cuatro entradas hay $2^{4} = 16$ combinaciones: 16 filas. En la tabla del primer ejemplo, la fila $0\ 1\ 1$ da $S = 0$.

</details>

**Para fijar:** una caja negra se describe por completo con su tabla de entrada y salida; por dentro se arma con compuertas lógicas.

---

# Parte III — Las compuertas NOT, AND y OR

*Lectura: unos 7 minutos.*

Las tres compuertas básicas calculan los tres conectivos del módulo 1: la negación, la conjunción y la disyunción. Con ellas ya se puede escribir lo que hace un circuito, con una expresión.

> **Expresión booleana y compuertas NOT, AND y OR.** Una variable que solo toma los valores 0 y 1, como una señal de entrada, es una variable booleana. Una **expresión booleana** combina variables booleanas con los conectivos $\neg$, $\land$ y $\lor$. Las tres compuertas básicas calculan esos conectivos:
>
> - **NOT** (negación): una entrada; la salida es 1 si la entrada es 0, y 0 si la entrada es 1.
> - **AND** (conjunción): la salida es 1 exactamente cuando todas sus entradas son 1.
> - **OR** (disyunción): la salida es 0 exactamente cuando todas sus entradas son 0.
{: .important }

Cada compuerta tiene su símbolo, que se usa para dibujar los circuitos (Figura 3).

![Tres compuertas lógicas, cada una con sus entradas a la izquierda y su salida X a la derecha. NOT: un triángulo con un círculo pequeño en la punta, con una entrada A. AND: dos entradas, A y B, y un cuerpo con la parte de atrás recta y el frente redondo. OR: dos entradas, A y B, y un cuerpo con la parte de atrás curva y el frente en punta.]({{ '/assets/images/lessons/mod4/clase23/c01-basicas.svg' | relative_url }})

*Figura 3. Los símbolos de las compuertas NOT, AND y OR.*

La forma distingue cada compuerta: la NOT es un triángulo con un círculo pequeño en la punta; la AND tiene la parte de atrás recta y el frente redondo; la OR, la parte de atrás curva y el frente en punta. En las figuras de circuitos, el cuadrado de cada entrada y el círculo grande de cada salida no son compuertas: marcan dónde entra y dónde sale la señal.

En los circuitos se usa una notación más corta, la notación de Boole: la negación se escribe con una prima, la conjunción con un punto (o sin nada, como un producto) y la disyunción con un más. El 0 hace de Falso y el 1 de Verdadero.

| Compuerta | Conectivo | Lógica proposicional y notación de Boole |
|:---|:---|:---|
| NOT | negación | $X = \neg A$, o $X = A'$ |
| AND | conjunción | $X = A \land B$, o $X = A \cdot B = AB$ |
| OR | disyunción | $X = A \lor B$, o $X = A + B$ |

Sus tablas son las de la negación, la conjunción y la disyunción, con 0 y 1:

| $A$ | NOT $A'$ |
|:---:|:---:|
| 0 | 1 |
| 1 | 0 |
{: .tabla-verdad }

| $A$ | $B$ | AND $AB$ | OR $A + B$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |
{: .tabla-verdad }

**Ejemplo resuelto (cálculo) — las cuentas de la notación de Boole.** Calcule $1 + 1$, $1 + 0 \cdot 1$ y $(0 + 1)'$.

| Por qué | Cuenta |
|:---|:---|
| La OR vale 1 si alguna entrada vale 1 | $1 + 1 = 1$ |
| Primero el producto y después la suma | $1 + 0 \cdot 1 = 1 + 0 = 1$ |
| Primero el paréntesis y después la prima | $(0 + 1)' = 1' = 0$ |

El orden es el de la jerarquía de la [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte IV: la negación va antes que la conjunción, y esta antes que la disyunción. En $P'Q + R$, primero se calcula $P'$, después $P'Q$ y al final la suma.

> **Error común — leer el «+» como la suma aritmética.** En la notación de Boole, $+$ es la disyunción: $1 + 1 = 1$, porque «verdadero o verdadero» es verdadero. No es la suma de números, en la que uno más uno es dos: en binario, $1 _{2} + 1 _{2} = 10 _{2}$, como en el Para profundizar de la [4.1]({{ '/lessons/mod4/clase22/' | relative_url }}). Del mismo modo, $1 \cdot 1 = 1$ y $1 \cdot 0 = 0$.
{: .warning }

**Ejemplo resuelto (modelado) — tres representaciones de un circuito.** En la planta, una luz de aviso, $R$, debe encenderse cuando el sensor $Q$ detecta líquido en un tanque y la bomba que lo vacía, $P$, está apagada. La señal $P$ pasa por una NOT, y su salida entra a una AND junto con $Q$; la salida de la AND es $R$ (Figura 4). Escriba la expresión de $R$ en las dos notaciones y su tabla.

![Un circuito con dos entradas, P y Q, y una salida, R. P entra a una NOT; la salida de la NOT y Q entran a una AND, cuya salida es R.]({{ '/assets/images/lessons/mod4/clase23/c03-rpq.svg' | relative_url }})

*Figura 4. El circuito de $R = P'Q$.*

La NOT da $P'$, y la AND la combina con $Q$:

$$R = \neg P \land Q \qquad\qquad R = P'Q$$

| $P$ | $Q$ | $P'$ | $R$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 |
{: .tabla-verdad }

$R$ vale 1 solo con $P = 0$ y $Q = 1$: la luz avisa exactamente cuando hay líquido y la bomba está apagada. El circuito, la tabla y la expresión son tres representaciones de lo mismo. Cada expresión se escribe en una sola notación: $\neg P \land Q$ o $P'Q$, sin mezclar el $\neg$ de la lógica con el punto de Boole. La Figura 5 resume cómo se pasa de una representación a otra y en qué Parte se aprende cada camino.

![Un triángulo con tres cajas: Circuito arriba, Tabla de entrada y salida abajo a la izquierda y Expresión booleana abajo a la derecha. Flechas: de Circuito a Tabla, evaluar cada fila (Parte V); de Circuito a Expresión, nombrar cada salida (Parte VI); de Expresión a Circuito, seguir los paréntesis (Parte VII); de Tabla a Expresión, sumar un producto por fila con salida 1 (VII); de Expresión a Tabla, evaluar (III).]({{ '/assets/images/lessons/mod4/clase23/f3-triangulo.svg' | relative_url }})

*Figura 5. Las tres representaciones de un circuito y los caminos entre ellas.*

<details markdown="1">
<summary>Una compuerta que no cambia nada</summary>

El foco de la Parte I, con $L = P$, también se puede ver como una compuerta de una entrada cuya salida es igual a su entrada. Se llama buffer y sirve para reforzar una señal débil. Como no cambia la tabla, en este curso no se usa.

</details>

**Su turno.** Escriba $\neg P \lor (Q \land R)$ en notación de Boole y calcule su valor con $P = 1$, $Q = 1$ y $R = 0$.

<details markdown="1">
<summary>Ver la respuesta</summary>

En notación de Boole es $P' + QR$. Con $P = 1$, $Q = 1$ y $R = 0$: $P' = 0$ y $QR = 1 \cdot 0 = 0$, así que $P' + QR = 0 + 0 = 0$.

</details>

**Para fijar:** NOT es $\neg$ o $'$; AND es $\land$ o $\cdot$; OR es $\lor$ o $+$, y en esa notación $1 + 1 = 1$.

---

# Parte IV — Las compuertas NAND, NOR, XOR y XNOR

*Lectura: unos 5 minutos.*

Además de las tres básicas hay otras cuatro compuertas de uso frecuente. Dos de ellas son una básica seguida de una negación; las otras dos comparan sus entradas.

> **Compuertas NAND, NOR, XOR y XNOR.**
>
> - **NAND**: una AND seguida de una NOT; vale 0 exactamente cuando sus dos entradas son 1.
> - **NOR**: una OR seguida de una NOT; vale 1 exactamente cuando sus dos entradas son 0.
> - **XOR** (o exclusivo): vale 1 cuando sus entradas son distintas, es decir, cuando exactamente una vale 1.
> - **XNOR**: una XOR seguida de una NOT; vale 1 cuando sus entradas son iguales.
{: .important }

![Cuatro compuertas, cada una con entradas A y B y salida X. NAND: el cuerpo de la AND con un círculo pequeño a la salida. NOR: el cuerpo de la OR con un círculo a la salida. XOR: el cuerpo de la OR con una segunda curva detrás. XNOR: el cuerpo de la XOR con un círculo a la salida.]({{ '/assets/images/lessons/mod4/clase23/c02-derivadas.svg' | relative_url }})

*Figura 6. Los símbolos de las compuertas NAND, NOR, XOR y XNOR: el círculo pequeño pegado a la salida de la compuerta es una negación.*

| Compuerta | Qué hace | Lógica proposicional y notación de Boole |
|:---|:---|:---|
| NAND | AND negada | $X = \neg(A \land B)$, o $X = (AB)' = A \uparrow B$ |
| NOR | OR negada | $X = \neg(A \lor B)$, o $X = (A + B)' = A \downarrow B$ |
| XOR | o exclusivo | $X = A \oplus B$ |
| XNOR | XOR negada | $X = A \leftrightarrow B$, o $X = (A \oplus B)' = A \odot B$ |

Los símbolos $\uparrow$, $\downarrow$ y $\odot$ aparecen en otros textos; en esta lección se usa la forma con la prima. La flecha $\uparrow$ no quiere decir «sube» ni $\downarrow$ «baja»: son nombres de la NAND y la NOR.

| $A$ | $B$ | NAND | NOR | XOR | XNOR |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |
{: .tabla-verdad }

**Ejemplo resuelto (justificación) — la NAND es la AND negada.** Compare la columna NAND con la columna AND de la Parte III: en cada fila, una vale 1 donde la otra vale 0. Lo mismo pasa entre NOR y OR, y entre XNOR y XOR. Por eso las tres se dibujan como su compuerta base con un círculo de negación a la salida (Figura 6).

**Ejemplo resuelto (modelado) — la XNOR compara dos señales.** Dos sensores miden lo mismo y deberían marcar igual. ¿Qué compuerta avisa si están de acuerdo?

La XNOR vale 1 cuando sus entradas son iguales ($0\ 0$ o $1\ 1$) y 0 cuando son distintas. Con los dos sensores en sus entradas, la salida 1 dice «coinciden» y la salida 0 dice «no coinciden». La XOR hace lo contrario: su salida 1 avisa una discrepancia.

> **Error común — confundir la XOR con la OR.** Las dos dan 1 cuando una sola entrada es 1, pero difieren en la fila $1\ 1$: la OR da 1 y la XOR da 0. La XOR exige que **exactamente** una entrada valga 1; la OR, que al menos una. En el símbolo, la XOR tiene una segunda curva detrás del cuerpo.
{: .warning }

> **Duda frecuente — ¿hacen falta las siete compuertas?** No. Con NOT, AND y OR se puede construir cualquier circuito lógico, y la Parte VII muestra cómo a partir de una tabla. Incluso la NAND sola alcanza para construir todas las demás; Rosen (§12.2) llama a esa propiedad completitud funcional. Las siete se usan porque ahorran compuertas y cables.
{: .note }

**Su turno.** ¿Qué compuerta de dos entradas vale 1 solo en la fila $0\ 0$? ¿Y cuál vale 0 solo en la fila $1\ 1$?

<details markdown="1">
<summary>Ver la respuesta</summary>

La NOR vale 1 solo cuando las dos entradas son 0. La NAND vale 0 solo cuando las dos son 1.

</details>

**Para fijar:** NAND, NOR y XNOR son AND, OR y XOR negadas; la XOR da 1 con entradas distintas, y la XNOR con entradas iguales.

---

# Parte V — Evaluar un circuito y obtener su tabla

*Lectura: unos 5 minutos.*

Con las siete compuertas ya se puede leer un circuito: dadas las entradas, se calcula la salida compuerta por compuerta, de izquierda a derecha.

> **Estrategia — evaluar un circuito.**
>
> 1. Identifique cada compuerta por su forma: la AND tiene la parte de atrás recta, la OR curva y la XOR con una curva doble; un círculo pequeño pegado a la salida de la compuerta es una negación.
> 2. Escriba el valor de cada entrada sobre su cable.
> 3. Avance de izquierda a derecha: cada compuerta recibe los valores que le llegan y, con su tabla, escribe el suyo sobre el cable de salida.
> 4. Para la tabla de entrada y salida, repita los pasos 2 y 3 con cada combinación, en orden ascendente.
{: .tip }

**Ejemplo resuelto (cálculo) — Ejemplo 1a.** En el circuito de la Figura 7, ¿cuánto vale $R$ con $P = 0$ y $Q = 1$?

![El circuito de R = P'Q con los valores escritos en rojo sobre cada cable: P vale 0, Q vale 1, la salida de la NOT vale 1 y la salida de la AND, R, vale 1.]({{ '/assets/images/lessons/mod4/clase23/c04-ej1a.svg' | relative_url }})

*Figura 7. El Ejemplo 1a, con el valor de cada cable para $P = 0$ y $Q = 1$.*

La NOT convierte $P = 0$ en $P' = 1$. La AND recibe $1$ y $Q = 1$, así que da $1$: $R = 1$. La expresión es $R = \neg P \land Q$, o $R = P'Q$; con esos valores, $0' \cdot 1 = 1 \cdot 1 = 1$, lo mismo que dio el circuito.

**Ejemplo resuelto (cálculo) — Ejemplo 1b.** En el circuito de la Figura 8, $P$ y $Q$ entran a una OR, su salida pasa por una NOT, y esa salida entra a una AND junto con $R$. ¿Cuánto vale $S$ con $P = 1$, $Q = 0$ y $R = 1$? ¿Qué expresión tiene?

![Un circuito con entradas P, Q y R y salida S. P y Q entran a una OR; su salida entra a una NOT; la salida de la NOT y R entran a una AND, cuya salida es S. En rojo, los valores para P = 1, Q = 0 y R = 1: la OR da 1, la NOT da 0 y la AND da 0.]({{ '/assets/images/lessons/mod4/clase23/c05-ej1b.svg' | relative_url }})

*Figura 8. El Ejemplo 1b, con el valor de cada cable para $P = 1$, $Q = 0$ y $R = 1$.*

| Compuerta | Recibe | Da |
|:---|:---|:---|
| OR | P y Q | $P + Q = 1 + 0 = 1$ |
| NOT | la salida de la OR | $(P + Q)' = 1' = 0$ |
| AND | la NOT y R | $R(P + Q)' = 1 \cdot 0 = 0$ |

La salida es $S = 0$. La NOT está **después** de la OR, así que niega todo lo que sale de la OR:

$$S = R \land \neg(P \lor Q) \qquad\qquad S = R(P + Q)'$$

> **Error común — negar solo la primera variable.** Escribir $S = R(P' + Q)$ para el Ejemplo 1b, como si la NOT estuviera sobre $P$. La NOT recibe la salida de la OR y niega todo lo que le entra: $(P + Q)'$. Las dos expresiones dan 0 con $P = 1$, $Q = 0$ y $R = 1$, por eso el error no se nota con esa fila; pero con $P = 0$, $Q = 1$ y $R = 1$ la expresión equivocada da $1 \cdot (1 + 1) = 1$ y el circuito da $1 \cdot (0 + 1)' = 0$.
{: .warning }

**Ejemplo resuelto (cálculo) — Ejemplo 2.** En el circuito de la Figura 9, $P$ entra directo a una OR y $Q$ pasa por una NOT antes de entrar a la misma OR. Obtenga su tabla de entrada y salida.

![Un circuito con entradas P y Q y salida R. P entra directo a una OR; Q pasa por una NOT y su salida entra a la misma OR, cuya salida es R.]({{ '/assets/images/lessons/mod4/clase23/c06-ej2.svg' | relative_url }})

*Figura 9. El Ejemplo 2: $R = P + Q'$.*

Se calcula primero el cable de la NOT, $Q'$, y después la OR, fila por fila:

| $P$ | $Q$ | $Q'$ | $R$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
{: .tabla-verdad }

La expresión es $R = P \lor \neg Q$, o $R = P + Q'$. La tabla lo confirma: $R$ vale 0 solo con $P = 0$ y $Q = 1$.

**Su turno.** Obtenga la tabla completa del circuito de la Figura 8. ¿En qué filas vale 1 la salida?

<details markdown="1">
<summary>Ver la respuesta</summary>

$(P + Q)'$ vale 1 solo con $P = 0$ y $Q = 0$, y la AND exige además $R = 1$. La salida vale 1 solo en la fila $0\ 0\ 1$; en las otras siete vale 0.

| $P$ | $Q$ | $R$ | $S$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 |
{: .tabla-verdad }

</details>

**Para fijar:** se evalúa de izquierda a derecha, con la tabla de cada compuerta; una NOT niega todo lo que le entra.

---

# Parte VI — Soldaduras y circuitos con bifurcaciones

*Lectura: unos 5 minutos.*

En los circuitos anteriores, cada señal llegaba a una sola compuerta. A menudo una misma señal tiene que llegar a dos compuertas, y el cable se bifurca. Esta Parte enseña a leer esos circuitos y a escribir su expresión.

> **Soldadura.** Cuando un cable se bifurca, el punto donde se unen los cables se marca con un punto, que se llama **soldadura**: todos los cables que salen de ese punto llevan la misma señal. Dos cables que se cruzan **sin** punto no se tocan.
{: .important }

> **Estrategia — del circuito a la expresión.**
>
> 1. Nombre la salida de cada compuerta, de izquierda a derecha: $O_1$, $O_2$, …
> 2. Escriba cada salida en términos de lo que le entra; en una soldadura, la misma señal llega a todas las compuertas que toca.
> 3. Sustituya hacia atrás hasta que la expresión de la salida solo tenga las entradas; cada negación de una expresión compuesta va con su paréntesis.
> 4. Compruebe la expresión con al menos una fila evaluada directamente sobre el circuito.
{: .tip }

**Ejemplo resuelto (justificación) — Ejemplo 3a.** Encuentre la expresión del circuito de la Figura 10 y explique qué hace.

![Un circuito con entradas P y Q y salida R. P y Q se bifurcan en dos soldaduras: cada una llega a una OR, arriba, y a una AND, abajo. La salida de la OR se llama O sub 1; la de la AND, O sub 2, pasa por una NOT, cuya salida es O sub 3. O sub 1 y O sub 3 entran a una AND final, cuya salida es R. Hay dos cruces sin punto: el cable de Q cruza el de P que baja, y el ramal de P que va a la AND cruza el de Q que baja.]({{ '/assets/images/lessons/mod4/clase23/c07-ej3a.svg' | relative_url }})

*Figura 10. El Ejemplo 3a: los puntos son soldaduras; donde los cables se cruzan sin punto, no se tocan.*

Por las soldaduras, $P$ y $Q$ llegan a la OR y a la AND de abajo.

| Compuerta | Salida |
|:---|:---|
| la OR | $O_1 = P + Q$ |
| la AND de abajo | $O_2 = PQ$ |
| la NOT | $O_3 = O_2' = (PQ)'$ |
| la AND final | $R = O_1 O_3 = (P + Q)(PQ)'$ |

En lógica proposicional, $R = (P \lor Q) \land \neg(P \land Q)$. La tabla:

| $P$ | $Q$ | $O_1$ | $O_2$ | $O_3$ | $R$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 |
{: .tabla-verdad }

$R$ vale 1 cuando exactamente una entrada vale 1: $P + Q$ pide al menos una, y $(PQ)'$ descarta que sean las dos. Es la tabla de la XOR de la Parte IV: este circuito de cuatro compuertas hace lo mismo que una sola XOR.

**Ejemplo resuelto (cálculo) — Ejemplo 3b.** En el circuito de la Figura 11, $P$ y $Q$ entran a una AND, $R$ pasa por una NOT, y una segunda AND combina las dos salidas. Escriba su expresión.

![Un circuito con entradas P, Q y R y salida S. P y Q entran a una AND; R entra a una NOT; las salidas de la AND y de la NOT entran a una segunda AND, cuya salida es S.]({{ '/assets/images/lessons/mod4/clase23/c08-ej3b.svg' | relative_url }})

*Figura 11. El Ejemplo 3b: $S = PQR'$.*

$O_1 = PQ$, $O_2 = R'$ y $S = O_1 O_2 = PQR'$; en lógica proposicional, $S = P \land Q \land \neg R$. Vale 1 solo con $P = 1$, $Q = 1$ y $R = 0$. Comprobación con esa fila sobre el circuito: la primera AND da 1, la NOT da $0' = 1$ y la segunda AND da 1.

> **Error común — leer una OR como una AND.** Escribir un producto donde el circuito tiene una OR. La forma decide: entre la AND y la OR, la de atrás curva es la OR, y su salida es una suma. En el Ejemplo 3a, leer la OR de arriba como una AND da $O_1 = PQ$ y $R = (PQ)(PQ)'$, que vale 0 en las cuatro filas. La comprobación del paso 4 de la Estrategia lo atrapa: con $P = 0$ y $Q = 1$, el circuito da 1. En el Expediente, al final de la lección, el técnico comete este mismo error.
{: .warning }

**Su turno.** La señal $P$ se bifurca en una soldadura: llega a una NOR junto con $Q$ y a una OR. La salida de la NOR también entra a esa OR, cuya salida es $T$. Escriba la expresión de $T$ y su tabla.

<details markdown="1">
<summary>Ver la respuesta</summary>

$O_1 = (P + Q)'$ y $T = O_1 + P = (P + Q)' + P$.

| $P$ | $Q$ | $O_1$ | $T$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 |
{: .tabla-verdad }

La tabla es la misma de $P + Q'$, el Ejemplo 2.

</details>

**Para fijar:** un punto es una soldadura y une los cables; un cruce sin punto no conecta. Se nombra cada salida y se sustituye hacia atrás.

---

# Parte VII — De la expresión y de la tabla al circuito

*Lectura: unos 7 minutos.*

El camino de vuelta: dada una expresión, se construye su circuito siguiendo los paréntesis; dada solo una tabla, primero se escribe una expresión que la cumpla.

**Ejemplo resuelto (cálculo) — Ejemplo 4a.** Construya el circuito de $F = (\neg P \land Q) \lor \neg Q$.

En notación de Boole, $F = P'Q + Q'$. Las entradas son $P$ y $Q$, y la salida es $F$. Por dentro, de los paréntesis hacia afuera: una NOT da $P'$; una AND la combina con $Q$ y da $P'Q$; otra NOT da $Q'$; una OR final une $P'Q$ con $Q'$ (Figura 12). La señal $Q$ llega a la AND y a la segunda NOT, así que se bifurca en una soldadura.

![Un circuito con entradas P y Q y salida F. P pasa por una NOT; su salida y Q entran a una AND. Q se bifurca en una soldadura y también entra a una segunda NOT. Las salidas de la AND y de la segunda NOT entran a una OR, cuya salida es F.]({{ '/assets/images/lessons/mod4/clase23/c09-ej4a.svg' | relative_url }})

*Figura 12. El Ejemplo 4a: $F = P'Q + Q'$.*

Comprobación con la fila $P = 1$, $Q = 1$: $P'Q = 0 \cdot 1 = 0$ y $Q' = 0$, así que $F = 0 + 0 = 0$. En las otras tres filas, $F$ vale 1: es la misma tabla de la NAND. Dos circuitos distintos pueden tener la misma tabla.

**Ejemplo resuelto (cálculo) — Ejemplo 4b.** Construya el circuito de $F = ((P \land Q) \land (R \land S)) \land T$ con compuertas AND de dos entradas.

En notación de Boole, $F = ((PQ)(RS))T = PQRST$. Se siguen los paréntesis: una AND da $PQ$, otra da $RS$, una tercera las une y la cuarta agrega $T$ (Figura 13). $F$ vale 1 solo si las cinco entradas valen 1.

![Un circuito con entradas P, Q, R, S y T y salida F. P y Q entran a una AND; R y S, a otra AND; las dos salidas entran a una tercera AND; su salida y T entran a una cuarta AND, cuya salida es F.]({{ '/assets/images/lessons/mod4/clase23/c10-ej4b.svg' | relative_url }})

*Figura 13. El Ejemplo 4b, con cuatro compuertas AND de dos entradas.*

<details markdown="1">
<summary>Otra versión: una AND de cinco entradas</summary>

Una sola compuerta AND con cinco entradas, $P$, $Q$, $R$, $S$ y $T$, hace lo mismo: su salida es 1 solo si todas sus entradas son 1. El circuito es más simple y la tabla es la misma.

</details>

> **Mintérmino.** En una tabla de entrada y salida, el **mintérmino** de una fila es el producto (AND) de todas las variables, cada una sin negar si en esa fila vale 1 y negada si vale 0. El mintérmino de una fila vale 1 en esa fila y 0 en todas las demás. La suma (OR) de los mintérminos de las filas cuya salida es 1 tiene exactamente la tabla dada. Si ninguna fila tiene salida 1, la salida es la constante 0.
{: .important }

> **Estrategia — de la tabla al circuito.**
>
> 1. Marque las filas cuya salida es 1.
> 2. Escriba el mintérmino de cada una: la variable que vale 1, sin negar; la que vale 0, negada.
> 3. Sume los mintérminos.
> 4. Construya el circuito: una NOT por cada variable que aparece negada, una AND por mintérmino y una OR que las une.
> 5. Compruebe la expresión en las filas de la tabla.
{: .tip }

**Ejemplo resuelto (modelado) — Ejemplo 5.** En la planta, una válvula de alivio, $S$, se abre según tres sensores, $P$, $Q$ y $R$, y el ingeniero de seguridad entregó la tabla de cuándo debe abrirse. Diseñe un circuito con esta tabla de entrada y salida.

| $P$ | $Q$ | $R$ | $S$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |
{: .tabla-verdad }

Las filas con $S = 1$ son $1\ 0\ 0$, $1\ 0\ 1$ y $1\ 1\ 1$. Sus mintérminos:

| Fila | Qué variables van negadas | Mintérmino |
|:---|:---|:---|
| 1 0 0 | Q y R, que valen 0 | $PQ'R'$, o $P \land \neg Q \land \neg R$ |
| 1 0 1 | Q, que vale 0 | $PQ'R$, o $P \land \neg Q \land R$ |
| 1 1 1 | ninguna | $PQR$, o $P \land Q \land R$ |

$$S = PQ'R' + PQ'R + PQR$$

El circuito (Figura 14) tiene una NOT para $Q$ y otra para $R$, tres AND de tres entradas y una OR de tres entradas. Comprobación con una fila de salida 0, la $1\ 1\ 0$: $PQ'R' = 1 \cdot 0 \cdot 1 = 0$, $PQ'R = 1 \cdot 0 \cdot 0 = 0$ y $PQR = 1 \cdot 1 \cdot 0 = 0$, así que $S = 0$ y la válvula sigue cerrada, como dice la tabla.

![Un circuito con entradas P, Q y R arriba a la izquierda y salida S a la derecha. Cada entrada baja por un cable vertical; Q y R pasan además por una NOT y bajan por otros dos cables. De esos cinco cables salen, por soldaduras, las entradas de tres AND de tres entradas: la primera recibe P, Q y R; la segunda, P, Q negada y R; la tercera, P, Q negada y R negada. Las tres salidas entran a una OR de tres entradas, cuya salida es S. Los cables horizontales cruzan los verticales sin punto donde no se conectan.]({{ '/assets/images/lessons/mod4/clase23/c11-ej5.svg' | relative_url }})

*Figura 14. El Ejemplo 5: $S = PQ'R' + PQ'R + PQR$, una AND por mintérmino (en la figura, de abajo hacia arriba) y una OR que las une.*

> **Duda frecuente — ¿por qué una AND en cada fila y una OR entre filas?** Cada AND vale 1 solo en su fila. La OR vale 1 cuando alguna de las AND vale 1, es decir, exactamente en las filas elegidas, y vale 0 en las demás. Esta forma de escribir una función se llama suma de mintérminos; la 4.4 Formas canónicas y diseño la estudia a fondo.
{: .note }

**Su turno.** Escriba la suma de mintérminos de la tabla de la XOR, con entradas $P$ y $Q$ ($0\ 0 \to 0$, $0\ 1 \to 1$, $1\ 0 \to 1$, $1\ 1 \to 0$) y diga qué compuertas necesita su circuito.

<details markdown="1">
<summary>Ver la respuesta</summary>

Las filas con salida 1 son $0\ 1$ y $1\ 0$: los mintérminos son $P'Q$ y $PQ'$, y la expresión es $P'Q + PQ'$. El circuito necesita dos NOT (para $P'$ y $Q'$), dos AND de dos entradas y una OR.

</details>

**Para fijar:** de una expresión, el circuito sigue los paréntesis; de una tabla, se suman los mintérminos de las filas con salida 1.

---

## Para profundizar

*Este bloque no se evalúa.*

**Shannon y la información.** Diez años después de ese artículo, Shannon publicó *A Mathematical Theory of Communication* (1948), el artículo que fundó la teoría de la información y popularizó la palabra *bit*, que, según el mismo artículo, le sugirió John Tukey.

**Las compuertas por dentro.** Cada compuerta se construye con transistores, que funcionan como los interruptores de la Parte I. Cómo se hace, y cómo se arma un procesador con compuertas, se estudia en Arquitectura de Computadores.

---

# 🗂️ Expediente Sensores — El panel de la alarma

*Este bloque aplica —no explica— los conceptos ya vistos.*

Volvamos al equipo. El dibujo del panel viejo es la Figura 15: tres entradas, $x$, $y$ y $z$, y una salida, $f$, la luz de alarma.

![El circuito del panel, con entradas x, y y z y salida f. x se bifurca en una soldadura: llega a una OR de arriba y a una OR de abajo. y se bifurca: pasa por una NOT hacia la OR de arriba y baja, por un cable largo, hasta la OR final. z entra a la OR de abajo. La salida de la OR de arriba pasa por una NOT. Esa salida y la de la OR de abajo entran a una tercera OR, cuya salida pasa por otra NOT. La salida de esa NOT y el cable de y entran a la OR final, cuya salida es f.]({{ '/assets/images/lessons/mod4/clase23/c12-panel.svg' | relative_url }})

*Figura 15. El circuito del panel de la alarma: tres NOT y cuatro OR.*

**Paso 1, la caja negra.** Entradas $x$, $y$ y $z$; salida $f$. Las compuertas de dos entradas tienen la parte de atrás curva: son cuatro OR. Las otras tres son NOT.

**Paso 2, la expresión.** Con la Estrategia de la Parte VI, de izquierda a derecha:

| Compuerta | Salida |
|:---|:---|
| NOT de $y$ | $y'$ |
| OR de arriba | $O_1 = x + y'$ |
| NOT de arriba | $O_2 = (x + y')'$ |
| OR de abajo | $O_3 = x + z$ |
| OR del medio | $O_4 = O_2 + O_3$ |
| NOT del medio | $O_5 = O_4'$ |
| OR final | $f = y + O_5$ |

Sustituyendo hacia atrás:

$$f = y + \big((x + y')' + (x + z)\big)'$$

**Paso 3, la fila del registro.** Con $x = 0$, $y = 0$ y $z = 1$: $y' = 1$, $O_1 = 0 + 1 = 1$, $O_2 = 0$, $O_3 = 0 + 1 = 1$, $O_4 = 0 + 1 = 1$, $O_5 = 0$ y $f = 0 + 0 = 0$. La luz está apagada, como dice el registro. El técnico leyó $O_4$ como un producto: con $0 \cdot 1 = 0$ habría obtenido $O_5 = 1$ y $f = 1$. Esa lectura da 1 en las ocho filas, y por eso concluyó que la alarma suena siempre.

**Paso 4, la tabla.** Repitiendo el paso 3 con cada combinación:

| $x$ | $y$ | $z$ | $f$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |
{: .tabla-verdad }

> **Conexión con computación — el panel y la lectura del técnico en Python.** La función `panel` sigue la Figura 15 compuerta por compuerta; `lectura_del_tecnico` es la misma expresión con un producto (`and`) en lugar de la OR de $O_4$. Python recorre las ocho filas y compara.
>
> ```python
> from itertools import product
>
> def panel(x, y, z):
>     """El circuito de la Figura 15, compuerta por compuerta."""
>     o1 = x or not y       # OR de x con y'
>     o2 = not o1           # NOT
>     o3 = x or z           # OR de x con z
>     o4 = o2 or o3         # OR que une O2 y O3
>     o5 = not o4           # NOT
>     return int(y or o5)   # OR final con y
>
> def lectura_del_tecnico(x, y, z):
>     """La misma expresion, con un producto donde el panel tiene la OR de O4."""
>     return int(y or not ((not (x or not y)) and (x or z)))
>
> filas = list(product([0, 1], repeat=3))
> tabla = [panel(x, y, z) for x, y, z in filas]
> assert tabla == [1, 0, 1, 1, 0, 0, 1, 1]
>
> # La lectura del tecnico vale 1 en las ocho filas: no puede ser el panel
> assert all(lectura_del_tecnico(x, y, z) == 1 for x, y, z in filas)
>
> # La fila del registro las separa
> assert panel(0, 0, 1) == 0 and lectura_del_tecnico(0, 0, 1) == 1
> print("todo PASA")
> ```
>
> El programa revisa las ocho combinaciones, todas las que hay: aquí la comparación por fuerza bruta sí es una prueba completa.
{: .tip }

## Veredicto — El equipo cierra el caso

El equipo escribe en el canal de la planta:

> *"El registro tiene razón: con x = 0, y = 0 y z = 1 la luz del panel se apaga. El técnico leyó como producto una compuerta OR; con esa lectura la alarma sonaría siempre. Adjuntamos la tabla completa del panel: la luz se enciende en cinco de las ocho combinaciones."*

La planta responde con otra pregunta: el panel usa siete compuertas para dar esa tabla, ¿hay un circuito más barato que dé la misma? Responderla exige simplificar expresiones, el tema de la 4.3 Álgebra booleana.

---

## Errores frecuentes — repaso rápido

| Error | Dónde se explica | Por qué está mal |
|:---|:---|:---|
| Leer el $+$ de Boole como suma aritmética | Parte III | $+$ es la disyunción: $1 + 1 = 1$ |
| Confundir la XOR con la OR | Parte IV | En la fila $1\ 1$, la OR da 1 y la XOR da 0 |
| Negar solo la primera variable | Parte V | La NOT niega todo lo que le entra: $(P + Q)'$ |
| Leer una OR como una AND | Parte VI | La parte de atrás curva es una OR: su salida es una suma |

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Interruptores en serie y en paralelo | Circuitos de interruptores | En serie, $\land$; en paralelo, $\lor$ |
| Caja negra | Describir un circuito desde afuera | Su tabla de entrada y salida, en orden ascendente |
| NOT, AND, OR | Las compuertas básicas | $A'$, $AB$, $A + B$, con $1 + 1 = 1$ |
| NAND, NOR, XOR, XNOR | Compuertas derivadas | $(AB)'$, $(A + B)'$, $A \oplus B$, $(A \oplus B)'$ |
| Evaluar un circuito | De circuito a tabla | De izquierda a derecha, con la tabla de cada compuerta |
| Soldadura | Un cable que se bifurca | Un punto une los cables; un cruce sin punto no conecta |
| Del circuito a la expresión | De circuito a expresión | Nombrar $O_1, O_2, \dots$ y sustituir hacia atrás |
| Suma de mintérminos | De tabla a expresión | Un producto por cada fila con salida 1 (1 sin negar, 0 negada), y se suman |

## Ejercicios propuestos

Van por Partes. La autoevaluación de esta lección está en [Autoevaluación 23 - 4.2 Circuitos lógicos]({{ '/lessons/mod4/clase23_autoevaluacion/' | relative_url }}), y el taller, en [Taller 10 - Circuitos Lógicos]({{ '/resources/talleres/taller10/' | relative_url }}).

**Parte I — Interruptores en serie y en paralelo**

**P1.** *(modelado)* En un pasillo, dos interruptores, $P$ y $Q$, están en paralelo entre sí, y ese par está en serie con un tercero, $R$. Escriba la expresión del foco y diga con cuántas de las ocho combinaciones se enciende.

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** La corriente pasa por $P$ o por $Q$, y después por $R$: $L = (P \lor Q) \land R$. Se enciende cuando $R = 1$ y al menos uno de $P$ y $Q$ vale 1: con $0\ 1\ 1$, $1\ 0\ 1$ y $1\ 1\ 1$, tres combinaciones.

</details>

**Parte II — La caja negra, la tabla de entrada y salida y la compuerta lógica**

**P2.** *(cálculo)* Una caja negra de tres entradas, $P$, $Q$ y $R$, da $S = 1$ exactamente cuando al menos dos entradas valen 1. Escriba su tabla de entrada y salida en orden ascendente.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P2.**

| $P$ | $Q$ | $R$ | $S$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |
{: .tabla-verdad }

$S = 1$ en las filas $0\ 1\ 1$, $1\ 0\ 1$, $1\ 1\ 0$ y $1\ 1\ 1$, y $S = 0$ en $0\ 0\ 0$, $0\ 0\ 1$, $0\ 1\ 0$ y $1\ 0\ 0$. Es la columna $C_{\text{out}}$ del sumador completo de la Parte II: el acarreo sale cuando al menos dos de los tres bits son 1.

</details>

**Parte III — Las compuertas NOT, AND y OR**

**P3.** *(cálculo)* Escriba $\neg(P \land Q) \lor R$ en notación de Boole y calcule su valor con $P = 1$, $Q = 1$ y $R = 0$.

**P4.** *(justificación)* En notación de Boole, ¿es cierto que $1 + 1 + 0 = 1$ y que $1 \cdot 0 + 1 = 1$? ¿Cuánto darían esas dos cuentas con la suma y el producto de números?

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P3.** $(PQ)' + R$. Con $P = 1$, $Q = 1$ y $R = 0$: $PQ = 1$, $(PQ)' = 0$ y $0 + 0 = 0$.

**P4.** Sí: $1 + 1 + 0 = 1$, porque basta un 1 para que la disyunción valga 1, y $1 \cdot 0 + 1 = 0 + 1 = 1$. Con números, la primera da 2 y la segunda da 1: coinciden en la segunda, no en la primera.

</details>

**Parte IV — Las compuertas NAND, NOR, XOR y XNOR**

**P5.** *(cálculo)* Con $A = 0$ y $B = 1$, escriba la salida de las siete compuertas (la NOT, sobre $A$).

**P6.** *(modelado)* La luz de una escalera se controla con dos interruptores, uno abajo y otro arriba: al cambiar cualquiera de los dos, la luz cambia de estado. Con los dos interruptores en 0, la luz está apagada. ¿Qué compuerta describe la luz? Justifique con su tabla.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P5.** NOT $A' = 1$; AND $0$; OR $1$; NAND $1$; NOR $0$; XOR $1$; XNOR $0$.

**P6.** Con los dos interruptores como entradas y la luz como salida:

| Abajo | Arriba | Luz |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |
{: .tabla-verdad }

Desde $0\ 0$ (apagada), cambiar uno de los dos la enciende: $0\ 1 \to 1$ y $1\ 0 \to 1$. Cambiar después el otro la apaga: $1\ 1 \to 0$. La tabla $0, 1, 1, 0$ es la de la XOR.

</details>

**Parte V — Evaluar un circuito y obtener su tabla**

**P7.** *(cálculo)* $P$ y $Q$ entran a una OR; $R$ pasa por una NOT; las dos salidas entran a una AND, cuya salida es $S$. Calcule $S$ con $P = 0$, $Q = 1$ y $R = 0$, y escriba la expresión de $S$.

**P8.** *(justificación)* Un estudiante dice que el circuito «$Q$ pasa por una NOT y su salida entra a una AND junto con $P$» tiene la expresión $(PQ)'$. Encuentre una fila en la que su expresión y el circuito den valores distintos.

<details markdown="1">
<summary>Solucionario de la Parte V</summary>

**P7.** La OR da $0 + 1 = 1$, la NOT da $0' = 1$ y la AND da $1 \cdot 1 = 1$: $S = 1$. La expresión es $S = (P + Q)R'$.

**P8.** El circuito es $PQ'$: la NOT está sobre $Q$, antes de la AND. Con $P = 0$ y $Q = 0$, el circuito da $0 \cdot 1 = 0$, y $(PQ)'$ da $(0)' = 1$.

</details>

**Parte VI — Soldaduras y circuitos con bifurcaciones**

**P9.** *(cálculo)* La señal $P$ se bifurca en una soldadura: llega a una AND junto con $Q$ y a una OR junto con $R$. Las salidas de la AND y de la OR entran a una XOR, cuya salida es $E$. Escriba la expresión de $E$ y su tabla.

**P10.** *(justificación · reto)* $P$ y $Q$ se bifurcan en soldaduras. Una AND recibe $P'$ y $Q$; otra AND recibe $P$ y $Q'$; una OR une las dos salidas. Demuestre con la tabla que este circuito hace lo mismo que una XOR.

<details markdown="1">
<summary>Solucionario de la Parte VI</summary>

**P9.** $O_1 = PQ$, $O_2 = P + R$ y $E = PQ \oplus (P + R)$.

| $P$ | $Q$ | $R$ | $PQ$ | $P + R$ | $E$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 0 |
{: .tabla-verdad }

**P10.** La expresión es $P'Q + PQ'$.

| $P$ | $Q$ | $P'Q$ | $PQ'$ | $P'Q + PQ'$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 |
{: .tabla-verdad }

La última columna, $0, 1, 1, 0$, es la de la XOR: las dos dan el mismo valor en las cuatro combinaciones, todas las que hay.

</details>

**Parte VII — De la expresión y de la tabla al circuito**

**P11.** *(cálculo)* Describa el circuito de $F = (P + Q')R$: qué compuertas necesita y cómo se conectan. Calcule $F$ con $P = 0$, $Q = 0$ y $R = 1$.

**P12.** *(modelado)* Una salida $S$ debe valer 1 exactamente cuando $P = 1$ y $Q$ y $R$ son distintas. Complete la columna $S$ de la tabla y escriba el mintérmino de cada fila con salida 1. Después escriba la suma de mintérminos y las compuertas del circuito.

| $P$ | $Q$ | $R$ | $S$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | ___ |
| 1 | 0 | 0 | ___ |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | ___ |
| 1 | 1 | 1 | ___ |
{: .tabla-verdad }

<details markdown="1">
<summary>Solucionario de la Parte VII</summary>

**P11.** Una NOT da $Q'$; una OR une $P$ con $Q'$; una AND une esa salida con $R$. Con $P = 0$, $Q = 0$ y $R = 1$: $Q' = 1$, $P + Q' = 1$ y $F = 1 \cdot 1 = 1$.

**P12.** Los huecos, de arriba abajo: $0\ 1\ 1$ da $S = 0$, porque $P = 0$; $1\ 0\ 0$ da $S = 0$, porque $Q$ y $R$ son iguales; $1\ 1\ 0$ da $S = 1$; $1\ 1\ 1$ da $S = 0$, porque $Q$ y $R$ son iguales. $S = 1$ solo en las filas $1\ 0\ 1$ y $1\ 1\ 0$; en las otras seis, $S = 0$. Los mintérminos son $PQ'R$ y $PQR'$, y $S = PQ'R + PQR'$. El circuito lleva una NOT para $Q$, otra para $R$, dos AND de tres entradas y una OR de dos entradas. Comprobación con una fila de salida 0, la $1\ 1\ 1$: $PQ'R = 1 \cdot 0 \cdot 1 = 0$ y $PQR' = 1 \cdot 1 \cdot 0 = 0$, así que $S = 0$, como dice la tabla.

</details>

**Anote su duda para la clase:** ¿en qué circuito dudó más: al decidir si una compuerta era OR o AND, o al seguir un cable que se cruza con otro?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §12.3, «Logic Gates»: las compuertas, los circuitos combinacionales y el sumador; §12.2, «Representing Boolean Functions»: la suma de mintérminos y la completitud funcional.
- Shannon, C. E. (1938). *A Symbolic Analysis of Relay and Switching Circuits*. *Transactions of the American Institute of Electrical Engineers*, 57. En inglés. El artículo de la Parte I, que salió de su tesis de maestría.
- Shannon, C. E. (1948). *A Mathematical Theory of Communication*. *Bell System Technical Journal*, 27. En inglés. El artículo de Para profundizar.
- Boole, G. (1854). *An Investigation of the Laws of Thought*. Walton and Maberly. En inglés. La obra de la Parte I.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
