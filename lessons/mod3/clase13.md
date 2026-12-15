---
layout: default
title: Cardinalidad y problemas con diagramas de Venn
parent: Conjuntos y Relaciones
nav_order: 4
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Correos de más
{: .no_toc }
### Identidades de cardinalidad; diagramas de Venn con elementos y con cantidades; problemas con tres conjuntos
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) el equipo respondió cinco consultas con operaciones entre conjuntos y comprobó, con De Morgan, que dos escrituras de la misma consulta dan el mismo resultado. Quedó pendiente un pedido de mercadeo: *¿cuántos* correos hay que enviar?

## El caso — la campaña de correos

La base completa tiene 1 000 usuarios registrados. De ellos, 620 tienen pedidos ($C$), 250 tienen plan premium ($P$) y 180 tienen las dos cosas. Mercadeo quiere escribir a todos los que tienen pedidos **o** plan premium.

Beto suma $620 + 250 = 870$ y pide presupuesto para 870 correos. Ana sospecha que sobran. ¿Cuántos correos hay que enviar? ¿Y cuántos registrados no recibirán ninguno?

Esta clase trata de **contar** los elementos que resultan de una operación entre conjuntos, a veces sin conocer los elementos uno por uno.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Cardinalidad $\lvert A \rvert$ | Número de elementos distintos de un conjunto finito | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) |
| Disyuntos | Dos conjuntos sin elementos comunes: $A \cap B = \varnothing$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}) |
| Conjunto potencia $\mathcal{P}(A)$ | El conjunto de todos los subconjuntos de $A$; si $A$ es finito, $\lvert \mathcal{P}(A) \rvert = 2^{\lvert A \rvert}$ | [Clase 11]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VIII |
| Las cinco operaciones y $A - B = A \cap B'$ | Unión, intersección, diferencia, complemento y diferencia simétrica | [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) |
| Notación del curso | $A + B$ es $A \cup B$ y $A \cdot B$ es $A \cap B$; no son números | [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) |

**Al terminar esta clase, usted podrá:**

- **Calcular** la cardinalidad de uniones, intersecciones, diferencias y complementos con las identidades de cardinalidad, sin contar dos veces.
- **Leer** un diagrama de Venn con elementos y uno con cantidades, sin confundirlos.
- **Resolver** problemas con tres conjuntos sumando zonas disyuntas.

Las diapositivas de esta clase son las de [Operaciones entre conjuntos e identidades]({{ '/assets/slides/clase13.pdf' | relative_url }}) (PDF), desde las identidades de cardinalidad hasta el final.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Identidades de cardinalidad

Las identidades de esta parte son para **conjuntos finitos**: con conjuntos infinitos, una resta como $\lvert A \rvert - \lvert A \cap B \rvert$ puede no tener sentido (por ejemplo, infinito menos infinito).

| Nombre | Identidad | En palabras |
|:---|:---|:---|
| Vacío | $\lvert \varnothing \rvert = 0$ | El vacío no tiene elementos |
| Unión de disyuntos | Si $A \cap B = \varnothing$, entonces $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$ | Si no comparten nada, se suman |
| Unión en general (inclusión–exclusión) | $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ | Se suman y se resta lo común, que se contó dos veces |
| Diferencia | $\lvert A - B \rvert = \lvert A \rvert - \lvert A \cap B \rvert$ | A los de $A$ se les quitan los que también están en $B$ |
| Complemento | $\lvert A' \rvert = \lvert U \rvert - \lvert A \rvert$ | Los del universo que no están en $A$ |

En las diapositivas aparecen con la notación del curso; por ejemplo, la tercera es $\lvert A + B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cdot B \rvert$.

**¿Por qué se resta la intersección?** Al sumar $\lvert A \rvert + \lvert B \rvert$, cada elemento de la zona común se cuenta **dos veces**: una como elemento de $A$ y otra como elemento de $B$. Restar $\lvert A \cap B \rvert$ lo deja contado una sola vez. Si los conjuntos son disyuntos, $\lvert A \cap B \rvert = 0$ y se recupera la segunda identidad.

**Ejemplo resuelto.** Con las letras de la [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) ($\lvert A \rvert = 5$, $\lvert B \rvert = 9$, $\lvert A \cap B \rvert = 2$, $\lvert U \rvert = 27$), sin volver a listar:

1. $\lvert A \cup B \rvert = 5 + 9 - 2 = 12$.
2. $\lvert A - B \rvert = 5 - 2 = 3$.
3. $\lvert A' \rvert = 27 - 5 = 22$.

Las tres cuentas coinciden con los conjuntos que se listaron en la Clase 12.

**Dos cuentas más que salen de la tabla:**

- **Diferencia simétrica.** Como $A - B$ y $B - A$ son disyuntos, $\lvert A \oplus B \rvert = \lvert A - B \rvert + \lvert B - A \rvert$. Con las letras: $3 + 7 = 10$. También vale $\lvert A \oplus B \rvert = \lvert A \cup B \rvert - \lvert A \cap B \rvert = 12 - 2 = 10$.
- **Despejar la intersección.** Si se conoce la unión, la inclusión–exclusión se despeja: $\lvert A \cap B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cup B \rvert$. Con las letras: $5 + 9 - 12 = 2$.

> **Error común — sumar sin restar la intersección.** $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$ solo vale si $A$ y $B$ son disyuntos. Si comparten elementos, la suma los cuenta dos veces. La notación $A + B$ invita a este error: el $+$ de los conjuntos no es una suma.
{: .warning }

> **Error común — restar las cardinalidades para la diferencia.** $\lvert A - B \rvert = \lvert A \rvert - \lvert B \rvert$ es falso. Con $A = \lbrace 1, 2\rbrace $ y $B = \lbrace 2, 3, 4\rbrace $ daría $2 - 3 = -1$, pero $A - B = \lbrace 1\rbrace $ tiene un elemento. A $A$ solo se le quitan los elementos que **comparte** con $B$: $\lvert A - B \rvert = 2 - 1 = 1$.
{: .warning }

**Más de dos conjuntos disyuntos.** Si varios conjuntos son **disyuntos dos a dos** (ningún par comparte elementos), la cardinalidad de su unión es la suma de sus cardinalidades. Se usa en la Parte III.

<details markdown="1">
<summary><b>Para profundizar: las desigualdades de cardinalidad y el ejemplo 11</b> (opcional)</summary>

Las diapositivas traen también cinco desigualdades. Para conjuntos finitos de un universo $U$:

- $\lvert A \cap B \rvert \le \lvert A \rvert$ y $\lvert A \rvert \le \lvert A \cup B \rvert$.
- Si $a \le \lvert A \rvert \le b$, entonces $\lvert U \rvert - b \le \lvert A' \rvert \le \lvert U \rvert - a$ (y al revés).
- $\max(\lvert A \rvert, \lvert B \rvert) \le \lvert A \cup B \rvert \le \min(\lvert A \rvert + \lvert B \rvert, \lvert U \rvert)$.
- $\max(0, \lvert A \rvert + \lvert B \rvert - \lvert U \rvert) \le \lvert A \cap B \rvert \le \min(\lvert A \rvert, \lvert B \rvert)$.

**Ejemplo 11 de las diapositivas.** *Al menos el 45 % de los estudiantes no aprueba Matemáticas Discretas y el 15 % no aprueba Lógica 1. ¿Cuál es el porcentaje máximo de estudiantes que aprueban ambas?*

1. Si al menos el 45 % no aprueba Discretas, a lo sumo el 55 % la aprueba: $\lvert D \rvert \le 55$ (en porcentaje, con $\lvert U \rvert = 100$). De igual forma, como el 15 % no aprueba Lógica 1, $\lvert L \rvert = 85$.
2. Por la última desigualdad, $\lvert D \cap L \rvert \le \min(\lvert D \rvert, \lvert L \rvert) \le 55$.
3. El 55 % se alcanza cuando exactamente el 45 % no aprueba Discretas ($\lvert D \rvert = 55$) y todos los que aprueban Discretas aprueban también Lógica ($D \subseteq L$), lo que es posible porque $55 \le 85$.

**Respuesta:** como máximo, el **55 %**. El ejercicio 24 del [Taller 6]({{ '/resources/talleres/taller6/' | relative_url }}) usa la cota inferior de $\lvert A \cap B \rvert$.

</details>

**Verifique usted mismo antes de seguir:** en un universo de 40 elementos, $\lvert A \rvert = 15$, $\lvert B \rvert = 20$ y $\lvert A \cap B \rvert = 6$. Calcule $\lvert A \cup B \rvert$, $\lvert A - B \rvert$ y $\lvert (A \cup B)' \rvert$.

<details markdown="1">
<summary>Ver respuesta</summary>

$\lvert A \cup B \rvert = 15 + 20 - 6 = 29$; $\lvert A - B \rvert = 15 - 6 = 9$; $\lvert (A \cup B)' \rvert = 40 - 29 = 11$.

</details>

---

# Parte II — Dos clases de diagramas de Venn: con elementos y con cantidades

Un diagrama de Venn puede mostrar **los elementos** de cada zona o **cuántos** elementos hay en cada zona. Se dibujan igual, pero se leen distinto:

<img src="{{ '/assets/images/lessons/mod3/clase13/elementos-y-cantidades.svg' | relative_url }}" alt="Dos diagramas de Venn. Izquierda, con elementos: U es el conjunto de 0 a 9; solo en A están 1 y 9; en la zona común 3, 5 y 7; solo en B el 2; fuera de los dos círculos 0, 4, 6 y 8. Derecha, con cantidades: solo en A hay 7 elementos, en la zona común 5, solo en B 2 y fuera de los dos círculos 8." width="620" style="display: block; margin: 0 auto;">

**Ejemplo resuelto — diagrama con elementos.** Con el diagrama de la izquierda, $U = \lbrace 0, 1, \dots, 9\rbrace $, $A = \lbrace 1, 3, 5, 7, 9\rbrace $ y $B = \lbrace 2, 3, 5, 7\rbrace $. Primero se leen los complementos: $A' = \lbrace 0, 2, 4, 6, 8\rbrace $ y $B' = \lbrace 0, 1, 4, 6, 8, 9\rbrace $. (Como aquí $U$ contiene los números 0 y 1, se escribe $\varnothing$ y $U$ en lugar de $0$ y $1$, y $\cup$ y $\cap$ en lugar de $+$ y $\cdot$.)

| Pedido | Desarrollo | Resultado |
|:---|:---|:---|
| $A \cap B$ | La zona común | $\lbrace 3, 5, 7\rbrace $ |
| $A \cup B$ | Los dos círculos | $\lbrace 1, 2, 3, 5, 7, 9\rbrace $ |
| $A \cup B'$ | $\lbrace 1, 3, 5, 7, 9\rbrace \cup \lbrace 0, 1, 4, 6, 8, 9\rbrace $ | $\lbrace 0, 1, 3, 4, 5, 6, 7, 8, 9\rbrace $ |
| $\lvert A \cup B' \rvert$ | Se cuentan los elementos de la fila anterior | $9$ |
| $(A \cup B)'$ | $U - (A \cup B)$: lo que queda fuera de los dos círculos | $\lbrace 0, 4, 6, 8\rbrace $ |
| $(A \cap B)'$ | $U - (A \cap B)$ | $\lbrace 0, 1, 2, 4, 6, 8, 9\rbrace $ |
| $\lvert (A' \cap B)' \rvert$ | Por De Morgan, $(A' \cap B)' = A'' \cup B'$, y por doble complemento, $A \cup B'$, que ya se calculó | $9$ |
| $(A' \cup B')'$ | Por De Morgan, $(A' \cup B')' = A'' \cap B''$, y por doble complemento, $A \cap B$, que ya se calculó | $\lbrace 3, 5, 7\rbrace $ |

Las dos últimas filas no se calculan elemento por elemento: las identidades de la [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}) las convierten en operaciones ya resueltas.

**Ejemplo resuelto — diagrama con cantidades.** En el diagrama de la derecha, **cada número es cuántos elementos hay en esa zona**, no un elemento. Se pide calcular cardinalidades con las identidades.

1. Se lee el diagrama: $\lvert A \rvert = 7 + 5 = 12$, $\lvert B \rvert = 2 + 5 = 7$, $\lvert A \cap B \rvert = 5$ y $\lvert U \rvert = 7 + 5 + 2 + 8 = 22$.
2. $\lvert A \cup B \rvert = 12 + 7 - 5 = 14$ (inclusión–exclusión). Comprobación por zonas: $7 + 5 + 2 = 14$.
3. $\lvert (A \cup B)' \rvert = 22 - 14 = 8$ (complemento): la zona exterior.
4. $\lvert A' \rvert = 22 - 12 = 10$ (complemento).
5. $\lvert A \cap B' \rvert$: como $A \cap B' = A - B$ ([Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }})), es $\lvert A - B \rvert = 12 - 5 = 7$ (diferencia). Es la zona *"solo en $A$"*.

> **Error común — leer una zona como si fuera el círculo completo.** En el diagrama de cantidades, el 7 es la zona *"solo en $A$"*; $\lvert A \rvert$ es el círculo completo, $7 + 5 = 12$. Y $B'$ no es *"solo en $A$"*: incluye también la zona exterior, así que $\lvert B' \rvert = 7 + 8 = 15$. Para $\lvert A \cap B' \rvert$ solo se queda la parte de $B'$ que está dentro de $A$: 7.
{: .warning }

**Verifique usted mismo antes de seguir:** en el diagrama de cantidades, calcule $\lvert B - A \rvert$, $\lvert A \oplus B \rvert$ y $\lvert (A \cap B)' \rvert$.

<details markdown="1">
<summary>Ver respuesta</summary>

$\lvert B - A \rvert = 7 - 5 = 2$; $\lvert A \oplus B \rvert = 7 + 2 = 9$ (las dos zonas de un solo círculo); $\lvert (A \cap B)' \rvert = 22 - 5 = 17$.

</details>

---

# Parte III — Tres conjuntos: los donantes de sangre

**Ejemplo resuelto.** Una clínica registró el tipo de sangre de 100 donantes. El tipo depende de tres marcas: el **antígeno A**, el **antígeno B** y el **factor Rh positivo**. Sean $A$ los donantes cuya sangre tiene el antígeno A, $B$ los que tienen el antígeno B y $R$ los Rh positivo. El nombre del tipo sale de los antígenos (A si solo tiene el A, B si solo tiene el B, AB si tiene los dos, O si no tiene ninguno), y el signo, del factor Rh.

<img src="{{ '/assets/images/lessons/mod3/clase13/sangre-tres-conjuntos.svg' | relative_url }}" alt="Diagrama de Venn de tres círculos A, B y R dentro del rectángulo de los 100 donantes. Cada zona muestra su tipo de sangre y cuántas personas tiene: solo A, A negativo, 6; A y B sin R, AB negativo, 1; solo B, B negativo, 2; A y R sin B, A positivo, 36; los tres, AB positivo, 3; B y R sin A, B positivo, 8; solo R, O positivo, 37; fuera de los tres, O negativo, 7." width="400" style="display: block; margin: 0 auto;">

| Tipo | Personas | ¿En $A$? | ¿En $B$? | ¿En $R$? |
|:---:|:---:|:---:|:---:|:---:|
| A⁻ | 6 | Sí | No | No |
| AB⁻ | 1 | Sí | Sí | No |
| B⁻ | 2 | No | Sí | No |
| AB⁺ | 3 | Sí | Sí | Sí |
| A⁺ | 36 | Sí | No | Sí |
| B⁺ | 8 | No | Sí | Sí |
| O⁺ | 37 | No | No | Sí |
| O⁻ | 7 | No | No | No |

Las ocho zonas son **disyuntas dos a dos** (cada donante tiene un solo tipo) y juntas forman $U$: $6 + 1 + 2 + 3 + 36 + 8 + 37 + 7 = 100$. Por eso, para contar cualquier conjunto basta **sumar sus zonas**.

1. **¿Cuántos tienen el antígeno A?** Es el círculo $A$ completo, con sus cuatro zonas: $\lvert A \rvert = 6 + 1 + 3 + 36 = 46$.
2. **¿Cuántos tienen sangre tipo A?** Son los que tienen el antígeno A **sin** el B: $A - B$, las zonas A⁻ y A⁺. $\lvert A - B \rvert = 6 + 36 = 42$. Con la identidad de la diferencia: $\lvert A \rvert - \lvert A \cap B \rvert = 46 - 4 = 42$.
3. **Julio solo puede recibir sangre sin el antígeno A** (es un dato del enunciado). ¿Cuántos donantes le sirven? Es el complemento de $A$: $\lvert A' \rvert = 100 - 46 = 54$, las zonas B⁻, B⁺, O⁺ y O⁻: $2 + 8 + 37 + 7 = 54$.
4. **¿Cuántos no son Rh positivo?** Por complemento: $\lvert R' \rvert = 100 - (36 + 3 + 8 + 37) = 100 - 84 = 16$. Sumando las zonas negativas: $6 + 1 + 2 + 7 = 16$. Los dos caminos coinciden.
5. **¿Cuántos tienen los dos antígenos, A y B?** Es la intersección, la sangre tipo AB: $\lvert A \cap B \rvert = 1 + 3 = 4$.

> **Duda frecuente — ¿"tiene el antígeno A" y "es tipo A" son lo mismo?** No. Una persona AB tiene el antígeno A, pero su sangre no es tipo A. Por eso la pregunta 1 cuenta el círculo $A$ completo (46) y la pregunta 2 solo la parte de $A$ fuera de $B$ (42). Antes de contar, decida qué zonas pide el enunciado.
{: .note }

> **Error común — restar solo el tipo A.** En la pregunta 3, $100 - 42 = 58$ deja a los 4 donantes AB entre los que le sirven a Julio, pero ellos tienen el antígeno A. Hay que quitar el círculo $A$ completo: $100 - 46 = 54$.
{: .warning }

> **Duda frecuente — ¿el 100 sale del complemento de $A$?** No: 100 es $\lvert U \rvert$, el total de donantes, y lo da el enunciado. El complemento se calcula **a partir** de ese total.
{: .note }

---

# 🗂️ Expediente Registro — la campaña de correos

*Este bloque aplica —no explica— lo visto en la clase.*

Beto sumó $\lvert C \rvert + \lvert P \rvert = 870$, pero $C$ y $P$ no son disyuntos: los 180 que tienen pedidos **y** plan premium quedaron contados dos veces. Ana aplica inclusión–exclusión:

$$\lvert C \cup P \rvert = 620 + 250 - 180 = 690$$

Hay que enviar 690 correos, y los 180 que sobraban en la cuenta de Beto son exactamente $\lvert C \cap P \rvert$. Los registrados que no recibirán ninguno son $\lvert (C \cup P)' \rvert = 1\,000 - 690 = 310$.

> **Conexión con computación — repetidos en SQL.** Al juntar dos listas de usuarios, `UNION ALL` conserva los repetidos y cuenta 870, como Beto. `UNION` trabaja como la unión de conjuntos: quita los repetidos y cuenta 690.
{: .note }

Hasta aquí, todas las operaciones combinan conjuntos de un mismo universo. En la base de datos aparece una pregunta de otra clase: emparejar **cada** usuario con **cada** producto. Eso es el *producto cartesiano*, con el que empieza el tema de las relaciones.

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Unión | $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ | Solo si son disyuntos se suma sin restar |
| Diferencia | $\lvert A - B \rvert = \lvert A \rvert - \lvert A \cap B \rvert$ | No es $\lvert A \rvert - \lvert B \rvert$ |
| Complemento | $\lvert A' \rvert = \lvert U \rvert - \lvert A \rvert$ | $\lvert U \rvert$ lo da el enunciado |
| Zonas disyuntas | Si no se cortan dos a dos, se suman | Revise que cada elemento esté en una sola zona |
| Venn con cantidades | Cada número es cuántos hay en la zona | Zona *"solo $A$"* $\neq$ círculo $A$ |
| Lectura del enunciado | *"Tipo A"* $= A - B$; *"tiene el antígeno A"* $= A$ | Decida las zonas antes de contar |
| Conjuntos finitos | Todas las identidades de cardinalidad | Con infinitos, una resta puede no tener sentido |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Para más práctica, resuelva el **Bloque G** del [Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }}) (ejercicios 21 a 24). Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase13_autoevaluacion/' | relative_url }}).

**P1.** En un universo de 60 elementos, $\lvert A \rvert = 30$, $\lvert B \rvert = 25$ y $\lvert A \cap B \rvert = 10$. Calcule $\lvert A \cup B \rvert$, $\lvert A - B \rvert$, $\lvert B - A \rvert$, $\lvert A \oplus B \rvert$ y $\lvert (A \cup B)' \rvert$.

**P2.** Con los datos del ejemplo de sangre: (a) ¿cuántos tienen sangre tipo B? (b) ¿cuántos tienen sangre tipo O? (c) ¿cuántos son Rh positivo y tienen al menos uno de los dos antígenos? Escriba cada respuesta como una operación entre $A$, $B$ y $R$ antes de contar.

**P3.** En un universo de 40 elementos, $\lvert A \rvert = 20$, $\lvert B \rvert = 18$ y $\lvert A \cup B \rvert = 32$. ¿Cuánto vale $\lvert A \cap B \rvert$? ¿Cuántos elementos no están ni en $A$ ni en $B$?

**P4.** Explique con un ejemplo propio por qué $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$ puede fallar, y diga qué condición la hace verdadera.

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** $\lvert A \cup B \rvert = 30 + 25 - 10 = 45$; $\lvert A - B \rvert = 30 - 10 = 20$; $\lvert B - A \rvert = 25 - 10 = 15$; $\lvert A \oplus B \rvert = 20 + 15 = 35$; $\lvert (A \cup B)' \rvert = 60 - 45 = 15$.

**P2.** (a) Tipo B es $B - A$: B⁻ y B⁺, $2 + 8 = 10$. (b) Tipo O es $(A \cup B)'$, ningún antígeno: O⁺ y O⁻, $37 + 7 = 44$. (c) $R \cap (A \cup B)$: A⁺, AB⁺ y B⁺, $36 + 3 + 8 = 47$.

**P3.** De la inclusión–exclusión, $32 = 20 + 18 - \lvert A \cap B \rvert$, así que $\lvert A \cap B \rvert = 6$. Fuera de los dos: $\lvert (A \cup B)' \rvert = 40 - 32 = 8$.

**P4.** Por ejemplo, con $A = \lbrace 1, 2\rbrace $ y $B = \lbrace 2, 3\rbrace $: $\lvert A \cup B \rvert = \lvert \lbrace 1, 2, 3\rbrace \rvert = 3$, pero $\lvert A \rvert + \lvert B \rvert = 4$, porque el 2 se cuenta dos veces. La igualdad es verdadera cuando $A$ y $B$ son disyuntos ($A \cap B = \varnothing$).

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 2, sección 2.2: *"Set Operations"* (cardinalidad de la unión e inclusión–exclusión).
- **[Taller 6 — Conjuntos]({{ '/resources/talleres/taller6/' | relative_url }})**, Bloque G, y la **[Autoevaluación de las Clases 12 y 13]({{ '/lessons/mod3/clase13_autoevaluacion/' | relative_url }})**.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
