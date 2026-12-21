---
layout: default
title: 1.3 Equivalencia lógica y variantes del condicional
parent: Lógica Proposicional
nav_order: 3
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 1.3 Equivalencia lógica y variantes del condicional
{: .no_toc }
### Equivalencia lógica, leyes de De Morgan, recíproco, inverso y contrarrecíproco, y condiciones necesarias y suficientes
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional*

---

## Cerrando el caso anterior

La lección [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}) cerró el caso de la nave *Discovery One*: la condición de anomalía $A$ solo se activa en el escenario observado. Dejó también una observación sin nombre: en el ejercicio P10, la columna de $H \land \neg D$ resultó igual a la de $A$. Dos fórmulas distintas con la misma columna son el tema de esta lección, que pasa a un caso nuevo: ya no se pregunta cuándo es verdadera una fórmula, sino cuándo dos afirmaciones dicen lo mismo.

## El caso — El enigma de las dos versiones

**Contexto de apoyo.** Sherlock Holmes, el detective consultor creado por Arthur Conan Doyle, es célebre por resolver casos mediante deducción rigurosa: elimina explicaciones imposibles, contrasta coartadas y detecta cuándo dos testimonios no pueden ser ciertos al mismo tiempo. No es una coincidencia estilística: el método de Holmes es, en esencia, razonamiento lógico formal aplicado a hechos cotidianos, precisamente las herramientas que se desarrollan en esta lección. El caso que sigue es original (no corresponde a ninguna obra publicada de Conan Doyle); solo toma prestado el estilo del detective y su compañero, el Dr. Watson.

En una cena en Ashworth Manor, un broche de zafiro desaparece de una vitrina en el estudio del anfitrión, Lord Ashworth. El estudio permaneció cerrado con llave durante los treinta minutos que duró el robo, y la cerradura no fue forzada. Durante ese intervalo, cinco personas —Lord Ashworth, Lady Constance (su esposa), el Coronel Whitmore, la Srta. Eleanor Hart (sobrina del anfitrión) y el Sr. Alistair Finch (secretario personal de Lord Ashworth)— se encontraban, en teoría, reunidas en el salón contiguo tomando café.

Al interrogarlos, Holmes obtiene dos testimonios que no pueden ser ciertos simultáneamente:

- El **Coronel Whitmore** declara: *«Finch salió del salón, y tuvo acceso a una llave del estudio.»*
- La **Srta. Hart**, en defensa de Finch, declara: *«Finch no salió del salón, o no tuvo acceso a ninguna llave del estudio.»*

¿Son estas dos declaraciones realmente incompatibles, o podría existir una lectura que las concilie? Responder esto con precisión, no por intuición, es el primer problema que resuelve esta lección.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Tabla de verdad, tautología y contingencia | Una fila por cada combinación de valores, en 1 y 0; tautología, si la columna final es toda 1; contingencia, si tiene 1 y 0 | [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), Partes I y IV |
| Condicional y bicondicional | $p \rightarrow q$ vale 0 exactamente cuando $p = 1$ y $q = 0$ (la regla de oro del condicional); $p \leftrightarrow q$ vale 1 exactamente cuando $p$ y $q$ tienen el mismo valor | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte III |
| Recíproco y «solo si» | El recíproco de $p \rightarrow q$ es $q \rightarrow p$; «$p$ solo si $q$» es $p \rightarrow q$ | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Partes I y III |

**Al terminar esta lección, usted podrá:**

- **Demostrar** con una tabla de verdad que dos proposiciones son equivalentes, incluidas $\neg p \lor q \equiv p \rightarrow q$, las leyes de De Morgan y la doble negación.
- **Refutar** una equivalencia falsa con una fila testigo.
- **Construir** el recíproco, el inverso y el contrarrecíproco de un condicional y **decidir** cuáles equivalen al original.
- **Clasificar** una condición como necesaria, suficiente o ambas, con la prueba del contraejemplo.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 15 minutos): el caso; la Parte I hasta el Ejemplo 1; la Parte II hasta la refutación de la falsa distributiva; la definición, la Figura 2 y el patio mojado de la Parte III; la definición y la Estrategia de la Parte IV, y el Resumen de bolsillo. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Equivalencia lógica

*Lectura: unos 9 minutos.*

Ahora se comparan dos fórmulas: ¿dicen lo mismo en todos los casos? Es el problema de Holmes, que compara las dos versiones del caso en todos los escenarios, y el de quien reescribe una condición en un programa: si la fórmula nueva no dice lo mismo en todas las filas, el programa cambia de comportamiento en algún caso.

> **Equivalencia lógica.** Dos proposiciones compuestas $p$ y $q$ son **lógicamente equivalentes** (o simplemente *equivalentes*) si la proposición $p \leftrightarrow q$ es una tautología: es decir, si $p$ y $q$ tienen el mismo valor de verdad en todas las combinaciones posibles de sus variables. Esa relación es la **equivalencia lógica**, y se escribe $p \equiv q$.
>
> $\leftrightarrow$ es el conectivo, que da una columna de 1 y 0; $\equiv$ es la afirmación sobre las dos fórmulas: que esa columna es toda 1. En la tabla, lo que coincide fila por fila son las columnas de las dos fórmulas.
{: .important }

No hace falta ninguna herramienta nueva: basta la tabla de verdad de $p \leftrightarrow q$.

> **La herramienta más usada de esta lección:** la definición del condicional en términos de disyunción.
>
> $$p \rightarrow q \equiv \neg p \lor q$$
>
> Esta equivalencia es la base de casi todas las demostraciones que siguen: apréndala de memoria.
{: .important }

> **Estrategia — Demostrar o refutar una equivalencia.**
>
> 1. Cuente las variables de las dos fórmulas juntas, $n$: la tabla tiene $2^n$ filas.
> 2. Llame ① a la primera fórmula y ② a la segunda; agregue las columnas auxiliares que necesite.
> 3. Llene ① y ② fila por fila.
> 4. Agregue la columna ③ $=$ ① $\leftrightarrow$ ②.
> 5. Si ③ es toda 1, ① $\equiv$ ②. Si alguna fila da 0, esa fila es el **testigo** de que ① $\not\equiv$ ②: las dos columnas difieren en ella.
{: .tip }

![Diagrama de flujo. De dos fórmulas se construye una tabla con la columna uno, la columna dos y la columna tres, que es uno bicondicional dos. Pregunta: ¿la columna tres es toda 1? Si sí, las fórmulas son equivalentes. Si no, la fila con 0 es el testigo y no son equivalentes.]({{ '/assets/images/lessons/mod1/clase3/f1-equivalencia.svg' | relative_url }})

*Figura 1. La Estrategia de equivalencia como diagrama de flujo.*

Como muestra la Figura 1, una fila basta para refutar una equivalencia, pero no para demostrarla: para afirmar ① $\equiv$ ② hay que revisar todas las filas.

**Ejemplo resuelto (cálculo) — Ejemplo 1: $\neg p \lor q \equiv p \rightarrow q$.** Demuestre la equivalencia con la Estrategia.

Dos variables: $2^2 = 4$ filas. ① $= \neg p \lor q$, ② $= p \rightarrow q$ y ③ $=$ ① $\leftrightarrow$ ②.

| $p$ | $q$ | $\neg p$ | ① | ② | ③ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 1 | **1** |
| 0 | 1 | 1 | 1 | 1 | **1** |
| 1 | 0 | 0 | 0 | 0 | **1** |
| 1 | 1 | 0 | 1 | 1 | **1** |
{: .tabla-verdad }

La columna ③ es toda 1: el bicondicional es una tautología, así que $\neg p \lor q \equiv p \rightarrow q$. Dicho de otra manera, ① y ② coinciden en las cuatro filas.

> **Duda frecuente — ¿qué tiene que ser igual en la tabla?** Las columnas de las dos fórmulas, ① y ②, fila por fila. Las columnas de las variables ($p$ y $q$) son las mismas en las dos fórmulas por construcción: no dicen nada.
{: .note }

> **Error común — usar $\equiv$ como conectivo o para un valor.** $\equiv$ relaciona dos fórmulas en todas las filas. Una columna se rotula con $\leftrightarrow$ (la ③ del Ejemplo 1), y un valor se escribe con $=$: «$p = 0$», nunca «$p \equiv 0$» (lección 1.1, Parte III, la duda del bicondicional).
{: .warning }

**Ejemplo resuelto (cálculo) — la doble negación.** Demuestre que $\neg(\neg p) \equiv p$.

Una variable: $2^1 = 2$ filas. ① $= \neg(\neg p)$, ② $= p$ y ③ $=$ ① $\leftrightarrow$ ②.

| $p$ (②) | $\neg p$ | ① | ③ |
|:---:|:---:|:---:|:---:|
| 0 | 1 | 0 | **1** |
| 1 | 0 | 1 | **1** |
{: .tabla-verdad }

La columna ③ es toda 1: $\neg(\neg p) \equiv p$. Es la ley de la **doble negación**: negar dos veces devuelve la proposición original.

**Ejemplo resuelto (modelado) — «a menos que».** Formalice «Saldremos a caminar, a menos que esté lloviendo» y compruebe que dos traducciones dicen lo mismo.

Sea $p$: «saldremos a caminar» y $s$: «está lloviendo». El diccionario de la lección 1.1 (Parte I) traduce «$p$, a menos que $s$» como $p \lor s$. Hay además una receta mecánica, útil en enunciados largos:

1. Lo que sigue inmediatamente a «a menos que» se coloca como el **consecuente**: $s$.
2. El resto de la oración se **niega** y se coloca como el **antecedente**: «no saldremos a caminar», $\neg p$.

La receta da $\neg p \rightarrow s$: «si no salimos a caminar, entonces está lloviendo». ¿Dice lo mismo que $p \lor s$? Con ① $= p \lor s$, ② $= \neg p \rightarrow s$ y ③ $=$ ① $\leftrightarrow$ ②:

| $p$ | $s$ | ① | ② | ③ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | **1** |
| 0 | 1 | 1 | 1 | **1** |
| 1 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 1 | **1** |
{: .tabla-verdad }

La columna ③ es toda 1: la receta y el diccionario dan fórmulas equivalentes, por la misma idea del Ejemplo 1. La lectura directa «si no llueve, salimos», $\neg s \rightarrow p$, da también la columna 0, 1, 1, 1; la Parte III dice por qué. La receta amplía el diccionario de la lección 1.1.

**Ejemplo resuelto (modelado) — la regla de emergencia.** Traduzca: «El sistema activa el modo de emergencia si detecta una fuga y la presión cae por debajo del umbral, a menos que el operador lo haya desactivado manualmente.»

**Paso 1 — Proposiciones simples.** $f$: se detecta una fuga. $u$: la presión cae por debajo del umbral. $m$: el operador desactivó el modo manualmente. $a$: se activa el modo de emergencia.

**Paso 2 — Estructura.** El núcleo «si detecta fuga y la presión está bajo el umbral, activa la emergencia» es $(f \land u) \rightarrow a$. La cláusula «a menos que $m$» restringe cuándo aplica esa regla: solo si el operador **no** desactivó el sistema.

**Paso 3 — Formalizar.**

$$(f \land u \land \neg m) \rightarrow a$$

*Nota sobre la receta.* La receta funciona si se niega **todo** el resto de la oración, la regla $(f \land u) \rightarrow a$: da $\neg((f \land u) \rightarrow a) \rightarrow m$, equivalente a la fórmula del Paso 3. El riesgo es negar solo una parte: $\neg a \rightarrow m$ no es equivalente, porque con $f = u = m = a = 0$ la regla del Paso 3 vale 1 y $\neg a \rightarrow m$ vale 0. En un enunciado anidado, razonar el significado es más seguro que aplicar la receta de memoria.

**Su turno.** En la lección 1.2 (P10), con $C = H \land D$, la columna de $A = H \land \neg D \land \neg C$ coincidió con la de $H \land \neg D$. (a) Sustituya $C$ y demuestre con la Estrategia que $H \land \neg D \land \neg(H \land D) \equiv H \land \neg D$. (b) ¿Por qué no habría bastado con comprobar la fila observada, $H = 1$, $D = 0$?

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Con ① $= H \land \neg D \land \neg(H \land D)$ y ② $= H \land \neg D$, en las filas 00, 01, 10 y 11: ① vale 0, 0, 1, 0; ② vale 0, 0, 1, 0, y ③ $=$ ① $\leftrightarrow$ ② vale 1, 1, 1, 1. Son equivalentes.

(b) Porque dos fórmulas pueden coincidir en una fila y diferir en otra: para demostrar una equivalencia hay que ver todas las filas; para refutarla basta una.

</details>

**Para fijar:** $p \equiv q$ quiere decir que la columna de $p \leftrightarrow q$ es toda 1; una sola fila con 0 lo refuta.

---

# Parte II — Leyes de De Morgan y la falsa distributiva

*Lectura: unos 7 minutos.*

Negar una condición compuesta es frecuente: un testimonio que contradice a otro, o el caso de fallo de un `if`. Hacerlo a ojo puede llevar a repartir la negación sin cambiar el conector: la falsa distributiva. Augustus De Morgan estableció que la negación de una conjunción o de una disyunción sigue un patrón fijo.

> **Leyes de De Morgan.**
>
> $$\neg(p \land q) \equiv \neg p \lor \neg q \qquad\qquad \neg(p \lor q) \equiv \neg p \land \neg q$$
>
> En palabras: **negar** una expresión unida por «y» u «o» **invierte el conector** y **niega cada componente por separado**. Son las **leyes de De Morgan**: la primera para la conjunción y la segunda para la disyunción.
{: .important }

**Ejemplo resuelto (cálculo) — Ejemplo 2: la primera ley de De Morgan.** Demuestre que $\neg(p \land q) \equiv \neg p \lor \neg q$.

Dos variables: 4 filas. ① $= p \land q$, ② $= \neg$①, ③ $= \neg p \lor \neg q$ y ④ $=$ ② $\leftrightarrow$ ③.

| $p$ | $q$ | ① | ② | ③ | ④ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 | **1** |
| 0 | 1 | 0 | 1 | 1 | **1** |
| 1 | 0 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 0 | 0 | **1** |
{: .tabla-verdad }

② y ③ coinciden fila por fila, y por eso ④ es toda 1: $\neg(p \land q) \equiv \neg p \lor \neg q$.

**Antes de continuar, pregúntese:** ¿por qué las dos leyes de De Morgan cambian el conector ($\land$ por $\lor$, y $\lor$ por $\land$) al negar, en vez de simplemente negar cada término?

<details markdown="1">
<summary>Ver la respuesta</summary>

Porque negar «ambas cosas son ciertas» ($p \land q$) no significa que «ambas son falsas»: basta con que **una** de las dos falle. Por eso la negación de una conjunción se convierte en una disyunción de negaciones. Simétricamente, negar «al menos una es cierta» ($p \lor q$) exige que **ambas** sean falsas a la vez; por eso se convierte en una conjunción.

</details>

> **Error común — la «falsa distributiva».** Un error frecuente es asumir que la negación simplemente «se reparte» sin cambiar el conector, es decir, creer que $\neg(p \land q) \equiv \neg p \land \neg q$. Es **falso**, y el ejemplo siguiente lo refuta con una fila. Las leyes de De Morgan exigen cambiar también el conector, no solo negar cada término.
{: .warning }

**Ejemplo resuelto (justificación) — refutar la falsa distributiva.** Muestre que $\neg(p \land q) \not\equiv \neg p \land \neg q$.

Con ① $= \neg(p \land q)$, ② $= \neg p \land \neg q$ y ③ $=$ ① $\leftrightarrow$ ②:

| $p$ | $q$ | ① | ② | ③ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | **1** |
| 0 | 1 | 1 | 0 | **0** |
| 1 | 0 | 1 | 0 | **0** |
| 1 | 1 | 0 | 0 | **1** |
{: .tabla-verdad }

③ vale 1, 0, 0, 1: el bicondicional es una contingencia, así que las fórmulas no son equivalentes. Basta una fila con 0:

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | Tome $p = 0$, $q = 1$ | Fila candidata |
| 2 | $\neg(p \land q) = \neg 0 = 1$ | Tablas de $\land$ y $\neg$ |
| 3 | $\neg p \land \neg q = 1 \land 0 = 0$ | Tabla de $\land$ |
| 4 | Las columnas difieren en esa fila | Fila testigo |
| 5 | $\neg(p \land q) \not\equiv \neg p \land \neg q$ | Definición de equivalencia |

**Ejemplo resuelto (modelado) — Expediente, Fase 1: La contradicción.** *Se retoman las declaraciones de «El caso — El enigma de las dos versiones».*

Holmes formaliza las dos declaraciones. Sea $F$: «Finch salió del salón durante el intervalo», y $L$: «Finch tuvo acceso a una llave del estudio durante el intervalo».

- **Coronel Whitmore**: «Finch salió del salón, y tuvo acceso a una llave del estudio» $\rightarrow$ $F \land L$.
- **Srta. Hart**: «Finch no salió del salón, o no tuvo acceso a ninguna llave del estudio» $\rightarrow$ $\neg F \lor \neg L$.

Por la primera ley de De Morgan (Ejemplo 2):

$$\neg(F \land L) \equiv \neg F \lor \neg L$$

La declaración de la Srta. Hart es, formalmente, **la negación exacta** de la declaración del Coronel Whitmore: no una versión distinta con otro énfasis, sino su contradicción lógica precisa. En cada fila de la tabla del Ejemplo 2, una de las dos es verdadera y la otra falsa. Esto descarta de inmediato la posibilidad de que ambos testimonios sean, en el fondo, compatibles y solo estén expresados con palabras diferentes: uno de los dos está equivocado o mintiendo. Holmes anota el hallazgo en su libreta y continúa el interrogatorio.

> **Duda frecuente — ¿sirve De Morgan para escribir código?** Sí. En vez de `if not (sensor_activo and lectura_valida):`, se puede escribir `if not sensor_activo or not lectura_valida:`: es la misma ley. Las dos formas se evalúan en **cortocircuito** igual (si `sensor_activo` es falso, ninguna evalúa `lectura_valida`); la ventaja de la segunda es la legibilidad: dice directamente qué falla. El nombre de la variable no cambia la lógica: $p$, $q$, $r$ es el estilo de las matemáticas, y `sensor_activo`, el de la programación.
{: .note }

**Su turno.** (a) Demuestre con la Estrategia la segunda ley de De Morgan, $\neg(p \lor q) \equiv \neg p \land \neg q$. (b) Usando la primera ley, escriba una expresión equivalente a $\neg(r \land \neg s)$ sin negación externa.

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Con ① $= p \lor q$, ② $= \neg$①, ③ $= \neg p \land \neg q$ y ④ $=$ ② $\leftrightarrow$ ③, en las filas 00, 01, 10 y 11: ① vale 0, 1, 1, 1; ② y ③ valen 1, 0, 0, 0, y ④ vale 1, 1, 1, 1. Entonces $\neg(p \lor q) \equiv \neg p \land \neg q$.

(b) $\neg(r \land \neg s) \equiv \neg r \lor \neg(\neg s) \equiv \neg r \lor s$: De Morgan y luego la doble negación.

</details>

**Para fijar:** al negar, De Morgan cambia el conector y niega cada parte; negar sin cambiar el conector es la falsa distributiva.

---

# Parte III — Variantes del condicional

*Lectura: unos 8 minutos.*

Una regla se puede reformular de varias maneras, y no todas conservan su verdad. A partir de un condicional original $p \rightarrow q$ se obtienen otros tres cambiando el orden y aplicando negaciones; esta Parte muestra cuál de ellos dice lo mismo.

> **Variantes del condicional.** Las **variantes del condicional** $p \rightarrow q$ son tres:
>
> - el recíproco, $q \rightarrow p$: se cambia el orden (en inglés, *converse*; ya aparece en la lección 1.1);
> - el **inverso**, $\neg p \rightarrow \neg q$: se niegan las dos partes sin cambiar el orden (también llamado *contrario*; en inglés, *inverse*);
> - el **contrarrecíproco**, $\neg q \rightarrow \neg p$: se cambia el orden y se niegan las dos partes (en inglés, *contrapositive*).
{: .important }

| Nombre | Se obtiene… | Fórmula |
|:---|:---|:---:|
| Original | — | $p \rightarrow q$ |
| Recíproco | cambiando el orden | $q \rightarrow p$ |
| Inverso | negando las dos partes | $\neg p \rightarrow \neg q$ |
| Contrarrecíproco | cambiando el orden y negando | $\neg q \rightarrow \neg p$ |

![De la original, p condicional q, salen tres flechas: cambiar el orden lleva al recíproco, q condicional p; negar las dos lleva al inverso, no p condicional no q; las dos cosas llevan al contrarrecíproco, no q condicional no p. Un marco azul une la original con el contrarrecíproco y uno verde une el recíproco con el inverso: cada pareja es equivalente.]({{ '/assets/images/lessons/mod1/clase3/f2-variantes.svg' | relative_url }})

*Figura 2. Las variantes del condicional. Las parejas marcadas con el mismo color son equivalentes (Ejemplo 3).*

**Ejemplo resuelto (cálculo) — Ejemplo 3: ¿cuáles variantes son equivalentes?** Dada la tabla de las cuatro formas, determine cuáles son lógicamente equivalentes.

① $= p \rightarrow q$ (condicional), ② $= q \rightarrow p$ (recíproco), ③ $= \neg q \rightarrow \neg p$ (contrarrecíproco) y ④ $= \neg p \rightarrow \neg q$ (inverso).

| $p$ | $q$ | ① | ② | ③ | ④ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |
{: .tabla-verdad }

Por inspección, ① es 1, 1, 0, 1, igual a ③, y ② es 1, 0, 1, 1, igual a ④: los bicondicionales ① $\leftrightarrow$ ③ y ② $\leftrightarrow$ ④ darían 1 en las cuatro filas. Entonces:

$$p \rightarrow q \;\equiv\; \neg q \rightarrow \neg p \qquad\qquad q \rightarrow p \;\equiv\; \neg p \rightarrow \neg q$$

**El original es equivalente a su contrarrecíproco, y el recíproco al inverso.** En cambio, ① y ② difieren en las filas 01 y 10. Por eso, en la Parte I, $\neg s \rightarrow p$ dio la misma columna que $\neg p \rightarrow s$: es su contrarrecíproco.

> **Error común — tomar el recíproco o el inverso por el original.** Es común concluir apresuradamente que $p \rightarrow q \equiv q \rightarrow p$, pero en la tabla sus columnas, 1, 1, 0, 1 y 1, 0, 1, 1, no coinciden: la fila $p = 0$, $q = 1$ es testigo. Lo mismo pasa con el inverso. Como esquema, la equivalencia correcta es entre el original y **su contrarrecíproco**; el recíproco y el inverso, en general, no equivalen al original.
{: .warning }

**Ejemplo resuelto (modelado) — el patio mojado.** Dado el enunciado «Si llueve, entonces el patio está mojado», construya sus variantes y diga cuáles equivalen al original.

**Paso 1 — Proposiciones simples.** $p$: llueve. $q$: el patio está mojado.

**Paso 2 — Las variantes en español.**

- Original, $p \rightarrow q$: «Si llueve, entonces el patio está mojado.»
- Recíproco, $q \rightarrow p$: «Si el patio está mojado, entonces llueve.»
- Inverso, $\neg p \rightarrow \neg q$: «Si no llueve, entonces el patio no está mojado.»
- Contrarrecíproco, $\neg q \rightarrow \neg p$: «Si el patio no está mojado, entonces no llueve.»

**Paso 3 — Interpretar.** El recíproco y el inverso fallan por la misma razón: el patio podría estar mojado por otra causa (riego, una manguera) sin que haya llovido. Esa situación es la fila testigo:

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | No llueve y el patio está mojado (riego): $p = 0$, $q = 1$ | Fila candidata |
| 2 | $p \rightarrow q = 0 \rightarrow 1 = 1$ | Regla de oro del condicional |
| 3 | $q \rightarrow p = 1 \rightarrow 0 = 0$ | Regla de oro del condicional |
| 4 | El recíproco no equivale al original | Las columnas difieren en esa fila |

Solo el contrarrecíproco preserva con certeza la misma información que el enunciado original.

**Ejemplo resuelto (modelado) — Expediente, Fase 2: Las coartadas.**

Holmes formula una regla general para verificar coartadas. Sea $S$: «el invitado permaneció en el salón durante todo el intervalo», y $E$: «el invitado entró al estudio».

$$S \rightarrow \neg E$$

(«Si permaneció en el salón todo el tiempo, entonces no pudo entrar al estudio.») Por el Ejemplo 3, esta afirmación es equivalente a su contrarrecíproco:

$$E \rightarrow \neg S$$

(«Si entró al estudio, entonces no permaneció en el salón todo el tiempo.») Esto le da a Holmes una herramienta de doble uso: confirmar coartadas ($S$ verdadero descarta $E$) o, de manera igualmente válida, usar evidencia de haber entrado al estudio para descartar la coartada.

Lady Constance tiene tres testigos independientes que confirman que nunca salió del salón: $S$ es verdadero para ella, así que por el condicional original queda descartada de inmediato.

El Coronel Whitmore, en cambio, solo tiene un testigo de su propia permanencia en el salón: la Srta. Hart, la misma persona cuya declaración ya está en entredicho por la Fase 1. Watson sugiere razonar así: *«si Whitmore no entró al estudio, entonces permaneció en el salón»*. Holmes lo corrige de inmediato: esa es la forma del recíproco ($\neg E \rightarrow S$), no del contrarrecíproco, y no hay garantía de que sea cierta. No haber entrado al estudio no prueba haber estado en el salón; Whitmore pudo estar en cualquier otra habitación de la casa. Su coartada, a diferencia de la de Lady Constance, sigue sin confirmarse de forma concluyente.

> **Duda frecuente — ¿qué tiene que ver el contrarrecíproco con la programación?** Una *cláusula de guarda* verifica primero el caso de fallo para salir temprano. Sea $p$: «se procesa la lectura» y $v$: «el sensor es válido». La regla «se procesa la lectura solo si el sensor es válido» es $p \rightarrow v$, y su contrarrecíproco, $\neg v \rightarrow \neg p$, «si el sensor no es válido, no se procesa», es exactamente lo que dice la guarda:
>
> ```python
> def anidada(sensor_valido):
>     if sensor_valido:
>         return "procesada"
>     return None
>
> def con_guarda(sensor_valido):
>     if not sensor_valido:  # guarda: sensor no válido, no se procesa
>         return None
>     return "procesada"
>
> for v in (True, False):
>     assert anidada(v) == con_guarda(v)
> ```
>
> Las dos versiones hacen lo mismo y la segunda reduce el anidamiento. Escribir la guarda es razonar con el contrarrecíproco de la regla.
{: .note }

**Su turno.** Dada la proposición «Si gano la lotería, entonces seré feliz», defina las proposiciones simples, escriba el recíproco, el inverso y el contrarrecíproco en español y diga cuál equivale al original.

<details markdown="1">
<summary>Ver la respuesta</summary>

$p$: gano la lotería. $q$: seré feliz.

- Recíproco ($q \rightarrow p$): «Si soy feliz, entonces gané la lotería.»
- Inverso ($\neg p \rightarrow \neg q$): «Si no gano la lotería, entonces no seré feliz.»
- Contrarrecíproco ($\neg q \rightarrow \neg p$): «Si no soy feliz, entonces no gané la lotería.»

Solo el contrarrecíproco equivale al original. El recíproco y el inverso suenan razonables, pero la felicidad podría tener otras causas, igual que el patio podía mojarse sin lluvia.

</details>

**Para fijar:** original $\equiv$ contrarrecíproco y recíproco $\equiv$ inverso; el original no equivale, en general, ni a su recíproco ni a su inverso.

---

# Parte IV — Condiciones necesarias y suficientes

*Lectura: unos 13 minutos.*

Esta Parte amplía la lección 1.1: da un procedimiento a «solo si», «es suficiente» y «es necesario», que ya están en su diccionario (Parte I). Resuelve un problema práctico: leer requisitos y garantías sin invertir la flecha.

> **Condiciones suficientes y necesarias.** Sean $p$ y $q$ dos proposiciones.
>
> - $p$ es **condición suficiente** para $q$ exactamente cuando $p \rightarrow q$ es verdadero en todos los casos posibles: no hay ningún caso con $p$ verdadero y $q$ falso. Basta con que $p$ ocurra para garantizar $q$.
> - $p$ es **condición necesaria** para $q$ exactamente cuando $q \rightarrow p$ es verdadero en todos los casos posibles: no hay ningún caso con $q$ verdadero y $p$ falso. Sin $p$, $q$ no puede ocurrir; es lo mismo, por el contrarrecíproco, que $\neg p \rightarrow \neg q$.
> - $p$ es necesaria y suficiente para $q$ exactamente cuando se cumplen las dos: $p \leftrightarrow q$ es verdadero en todos los casos.
{: .important }

Para decidir, hágase dos preguntas independientes: «si tengo $p$, ¿$q$ está garantizado?» (suficiencia) y «si no tengo $p$, ¿$q$ se vuelve imposible?» (necesidad). Cuando la intuición no basta, se convierten en una búsqueda:

> **Estrategia — Necesaria o suficiente: la prueba del contraejemplo.**
>
> 1. Fije qué afirmación es $p$ y cuál es $q$.
> 2. **Suficiencia:** busque un caso con $p$ verdadero y $q$ falso. Si lo encuentra, $p$ **no** es suficiente; si no existe ninguno, **sí** lo es.
> 3. **Necesidad:** busque un caso con $q$ verdadero y $p$ falso. Si lo encuentra, $p$ **no** es necesaria; si no existe ninguno, **sí** lo es.
>
> **Criterio de esta lección.** «No suficiente» y «no necesaria» se afirman solo mostrando el caso: en matemáticas, un objeto concreto (el número 4); en una frase cotidiana, un caso que la frase permite (alguien con cita previa atendido sin hacer la fila). Si no se puede decidir si la frase permite ese caso, la respuesta es «el enunciado no lo determina».
{: .tip }

Esta búsqueda es la **prueba del contraejemplo**: no es una herramienta nueva, es la definición del condicional aplicada como algoritmo.

*Ejemplo breve:* con $p$: «múltiplo de 10» y $q$: «múltiplo de 5», no hay caso con $p$ verdadero y $q$ falso (suficiente), y el 15 es un caso con $q$ verdadero y $p$ falso (no necesaria). La Figura 3 resume las dos búsquedas.

![Dos pruebas en paralelo para p respecto de q. Suficiencia: ¿hay un caso con p verdadero y q falso? Si sí, p no es suficiente; si no, es suficiente. Necesidad: ¿hay un caso con q verdadero y p falso? Si sí, p no es necesaria; si no, es necesaria.]({{ '/assets/images/lessons/mod1/clase3/f3-necesaria-suficiente.svg' | relative_url }})

*Figura 3. La prueba del contraejemplo: dos preguntas independientes.*

**Cómo se dice en español.** En todas estas expresiones la fórmula es $p \rightarrow q$: lo suficiente es el antecedente, $p$, y lo necesario, el consecuente, $q$.

| Expresión | Suficiente | Necesaria |
|:---|:---:|:---:|
| Si $p$, entonces $q$ · $q$ si $p$ · $q$ cuando $p$ · $q$ cada vez que $p$ · $q$ siempre que $p$ | $p$ | $q$ |
| Basta que $p$ para que $q$ · Es suficiente que $p$ para que $q$ | $p$ | $q$ |
| $p$ implica $q$ | $p$ | $q$ |
| $p$ solo si $q$ · $p$ solamente si $q$ · $p$ únicamente si $q$ | $p$ | $q$ |
| $q$ es una condición necesaria para $p$ · $q$ es un requisito para $p$ | $p$ | $q$ |

Fíjese en la posición: lo necesario va después de «solo si» y de «implica», y antes de «es una condición necesaria para».

> **Error común — el «solo si» invertido.** «$p$ solo si $q$» se traduce como $p \rightarrow q$, no como $q \rightarrow p$, aunque $q$ suene a requisito previo en el tiempo: «solo si» introduce el consecuente, lo necesario (lección 1.1, Parte III).
{: .warning }

> **Duda frecuente — ¿«solo» marca siempre lo necesario?** No. En la regla de la guarda (Parte III), «se procesa la lectura solo si el sensor es válido», «solo si» marca lo necesario: el sensor válido. En «Para ser atendido, solo tienes que hacer la fila», «solo» quiere decir «nada más»: la fila basta, y eso es suficiencia. «$p$ solo si $q$» marca lo necesario ($q$); «solo tienes que $p$» marca lo suficiente ($p$). Hay que mirar si el «solo» va con «si». Si además hacer la fila es necesario, la frase no lo determina: «tienes que» suena a requisito, pero la frase no dice si hay otra vía (más abajo, en Más ejemplos resueltos, «solo tienes que»).
{: .note }

**Ejemplo resuelto (justificación) — el cuadrado.** «Si un cuadrilátero es un cuadrado, entonces es un rectángulo.» Clasifique la condición.

**Paso 1 — Identificar.** $p$: es un cuadrado. $q$: es un rectángulo.

**Paso 2 — Suficiencia.** ¿Hay un cuadrado que no sea rectángulo? No: todo cuadrado tiene cuatro ángulos rectos. **Suficiente**.

**Paso 3 — Necesidad.** ¿Hay un rectángulo que no sea cuadrado? Sí, uno de lados 1 y 2. **No necesaria**.

**Resultado**: $p$ es suficiente, pero no necesaria, para $q$.

**Ejemplo resuelto (justificación) — divisible por 2 y por 6.** «Si un número es divisible por 2, entonces es divisible por 6.» Clasifique la condición.

**Paso 1 — Identificar.** $p$: divisible por 2. $q$: divisible por 6. Se pregunta por la relación real entre $p$ y $q$, sea o no verdadero el enunciado.

**Paso 2 — Suficiencia.** Un caso con $p$ verdadero y $q$ falso:

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | Tome el número 4 | Caso candidato |
| 2 | 4 es divisible por 2: $p$ verdadero | $4 = 2 \times 2$ |
| 3 | 4 no es divisible por 6: $q$ falso | $4 < 6$ y $4 \neq 0$ |
| 4 | $p$ no es suficiente para $q$ | Prueba del contraejemplo |

**Paso 3 — Necesidad.** ¿Hay un número divisible por 6 que no sea divisible por 2? No: todo múltiplo de 6 es par, ya que $6 = 2 \times 3$. **Necesaria**.

**Resultado**: la intuición engaña. La forma «si $p$, entonces $q$» sugiere que $p$ es suficiente, pero $p$ es necesaria, no suficiente: el enunciado es falso en general, y lo cierto es su recíproco, $q \rightarrow p$.

**Ejemplo resuelto (modelado) — el pretendiente.** «Si llegas a ser su esposo, es porque se lo dijiste.» Clasifique «decírselo» respecto de «llegar a ser su esposo».

**Paso 1 — Identificar.** $p$: llegas a ser su esposo. $q$: se lo dices. La frase es $p \rightarrow q$: decírselo es lo necesario. Aquí se clasifica $q$ respecto de $p$, al revés de las letras de la Figura 3: lo que importa es qué lado de la flecha ocupa cada uno.

**Paso 2 — Necesidad.** ¿La frase permite llegar a ser su esposo sin decírselo? No: lo descarta. **$q$ es necesaria para $p$**.

**Paso 3 — Suficiencia.** ¿La frase permite decírselo sin llegar a ser su esposo? Sí: ella podría no aceptar. **$q$ no es suficiente para $p$**.

**Resultado**: $q$ es necesaria, pero no suficiente, para $p$.

**Ejemplo resuelto (modelado) — Expediente, Fase 3: Lo que las pruebas prueban (y lo que no).**

Holmes resume el estado del caso con el lenguaje de necesidad y suficiencia. Sea $R$: «robó el broche». Dado que la cerradura del estudio no fue forzada, tener acceso a una llave ($L$) es **necesaria** para haber robado el broche: sin llave, entrar era imposible, y no hay caso con $R$ verdadero y $L$ falso. Pero $L$ **no es suficiente**: tener una llave no prueba haberla usado; quien tuvo una llave y no entró es el caso con $L$ verdadero y $R$ falso.

De igual manera, haberse ausentado del salón ($F$) es **necesaria** para $R$ (había que salir para llegar al estudio), pero tampoco **suficiente**: cualquiera pudo ausentarse por una razón inocente.

*«Ninguna de las dos pruebas, por separado, basta para acusar a nadie»*, concluye Holmes ante Watson. *«Lo que necesito no es una prueba más, sino una forma de combinar las que ya tengo.»*

<details markdown="1">
<summary>Más ejemplos resueltos: la divisibilidad por 3, la fila y el «solo»</summary>

**Ejemplo resuelto (justificación) — la suma de los dígitos.** «Un número es divisible por 3 si la suma de sus dígitos es un múltiplo de 3.»

«$q$ si $p$» es $p \rightarrow q$ (diccionario de la lección 1.1, Parte I), con $p$: la suma de los dígitos es múltiplo de 3, y $q$: el número es divisible por 3. ¿Hay un caso con $p$ verdadero y $q$ falso? No: es el criterio de divisibilidad por 3. **Suficiente**. ¿Uno con $q$ verdadero y $p$ falso? No: el criterio vale en las dos direcciones. **Necesaria**. Resultado: $p \leftrightarrow q$, aunque el enunciado use «si», que gramaticalmente solo afirma una dirección.

**Ejemplo resuelto (modelado) — la fila.** «Si haces la fila, serás atendido.»

Con $p$: haces la fila, y $q$: eres atendido. ¿La frase permite hacer la fila y no ser atendido? No: lo garantiza. **Suficiente**. ¿Permite ser atendido sin hacer la fila? Sí: no descarta otras vías, como una cita previa. **No necesaria**.

**Ejemplo resuelto (modelado) — «solo tienes que».** «Para ser atendido, solo tienes que hacer la fila.»

**Paso 1 — Identificar.** $p$: haces la fila. $q$: eres atendido. «Solo tienes que $p$» quiere decir «basta con $p$; no se requiere nada más».

**Paso 2 — Suficiencia.** ¿La frase permite hacer la fila y no ser atendido? No: dice que basta. **Suficiente**.

**Paso 3 — Necesidad.** ¿La frase permite ser atendido sin hacer la fila? No se puede decidir: «tienes que» suena a requisito («para ser atendido es necesario hacer la fila»), y «solo» dice que no hace falta nada más. **El enunciado no lo determina.**

**Resultado**: $p$ es suficiente; si es necesaria, el enunciado no lo determina.

</details>

**Problema guiado.** Clasifique la condición: *«Un triángulo es equilátero si tiene sus tres ángulos iguales.»*

**Paso 1 — Identificar la forma.** «$q$ si $p$» se traduce como $p \rightarrow q$ (diccionario de la lección 1.1, Parte I). Aquí $p$: tiene sus tres ángulos iguales. $q$: es equilátero.

**Paso 2 — Suficiencia.** ¿Hay un triángulo con los tres ángulos iguales que no sea equilátero? No: los lados opuestos a ángulos iguales son iguales, así que tres ángulos iguales fuerzan tres lados iguales. **Suficiente**.

**Paso 3 — Evalúe usted la necesidad.** ¿Hay un triángulo equilátero cuyos tres ángulos no sean iguales? Complete el razonamiento antes de revelar la respuesta.

<details markdown="1">
<summary>Ver la respuesta</summary>

No hay ninguno: en un triángulo equilátero, los ángulos opuestos a lados iguales son iguales, así que los tres miden 60°. **Necesaria**. Conclusión: $p$ es necesaria y suficiente para $q$; como en la suma de los dígitos, el «si» describe un hecho que va en las dos direcciones.

</details>

**Su turno.** En el enunciado «Cuando el motor se sobrecalienta, se activa la alarma», ¿«el motor se sobrecalienta» es condición necesaria o suficiente para «se activa la alarma»?

<details markdown="1">
<summary>Ver la respuesta</summary>

Suficiente: «$q$ cuando $p$» presenta a $p$ como antecedente, y sobrecalentarse basta para que la alarma se active. No es necesaria: la frase permite que otra causa active la alarma con el motor frío.

</details>

**Para fijar:** $p$ es suficiente para $q$ exactamente cuando no hay caso con $p$ verdadero y $q$ falso, y necesaria exactamente cuando no hay caso con $q$ verdadero y $p$ falso.

---

# 🗂️ Expediente del Broche de Zafiro — Cierre parcial

Con las herramientas de esta lección, Holmes logra tres avances concretos:

1. **Confirmar formalmente**, con la primera ley de De Morgan, que las declaraciones del Coronel Whitmore y de la Srta. Hart son negaciones exactas la una de la otra: no hay lectura posible que las concilie (Fase 1).
2. **Descartar a Lady Constance** por el condicional original de la regla de coartadas, y **señalar la fragilidad** de la coartada del Coronel Whitmore, cuyo único testigo es, precisamente, la persona en disputa (Fase 2).
3. **Establecer con precisión** que ni tener acceso a una llave ni haberse ausentado del salón son, por separado, prueba suficiente de culpabilidad: apenas son necesarias (Fase 3).

Holmes centra sus sospechas en el Sr. Finch y el Coronel Whitmore, aunque los avances no descartan todavía a nadie más. Combinar las condiciones recogidas en una única expresión, que señale quién mintió y por qué, requiere algo más que tablas.

> **Conexión con computación — un buscador de testigos en Python.** La Estrategia de la Parte I en pocas líneas: recorrer las filas en el orden de la tabla y devolver la primera en que dos fórmulas difieren; si no hay ninguna, son equivalentes.
>
> ```python
> from itertools import product
>
> def implica(a, b):
>     return (not a) or b
>
> def testigo(f, g, n):
>     # Primera fila en que f y g difieren; None si son equivalentes
>     for fila in product([0, 1], repeat=n):
>         if bool(f(*fila)) != bool(g(*fila)):
>             return fila
>     return None
>
> # Fase 1: Hart dice exactamente la negación de Whitmore
> whitmore_negada = lambda F, L: not (F and L)
> hart = lambda F, L: (not F) or (not L)
> assert testigo(whitmore_negada, hart, 2) is None
>
> # Fase 2: la regla de coartadas equivale a su contrarrecíproco...
> regla = lambda S, E: implica(S, not E)
> contra = lambda S, E: implica(E, not S)
> assert testigo(regla, contra, 2) is None
>
> # ...pero no a la lectura de Watson, el recíproco
> watson = lambda S, E: implica(not E, S)
> assert testigo(regla, watson, 2) == (0, 0)
> ```
{: .tip }

**¿Es práctico?** Las tablas demuestran cualquier equivalencia, pero crecen rápido: las cinco variables del caso ($F$, $L$, $S$, $E$, $R$) ya piden $2^5 = 32$ filas; con 6, 64; con 10, 1.024. Las equivalencias sirven para demostrar y simplificar fórmulas, y más adelante para decidir si un argumento es válido; falta una forma de usarlas sin construir la tabla. *«Tengo las piezas, pero todavía no la ecuación que las una»*, dice Holmes, guardando su libreta. Esa ecuación se construye en la [lección 1.4]({{ '/lessons/mod1/clase4/' | relative_url }}); el nombre del culpable, en la [lección 1.5]({{ '/lessons/mod1/clase5/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Equivalencia lógica | Para saber si dos fórmulas dicen lo mismo | $p \equiv q$ exactamente cuando $p \leftrightarrow q$ es tautología |
| Definición del condicional | La equivalencia más usada | $p \rightarrow q \equiv \neg p \lor q$ |
| Leyes de De Morgan | Para negar una conjunción o una disyunción | $\neg(p \land q) \equiv \neg p \lor \neg q$ y $\neg(p \lor q) \equiv \neg p \land \neg q$ |
| Falsa distributiva | Error que hay que evitar | $\neg(p \land q) \not\equiv \neg p \land \neg q$; testigo: $p = 0$, $q = 1$ |
| Variantes | Equivalen el original y su contrarrecíproco, y el recíproco y el inverso | $p \rightarrow q \equiv \neg q \rightarrow \neg p$; $q \rightarrow p \equiv \neg p \rightarrow \neg q$ |
| Suficiente y necesaria | $p$ garantiza $q$; sin $p$ no hay $q$ | Sin caso con $p = 1$, $q = 0$; sin caso con $q = 1$, $p = 0$ |
| «solo si» y «a menos que» | Al traducir | «$p$ solo si $q$» es $p \rightarrow q$; «$p$, a menos que $s$» es $p \lor s$ |

## Ejercicios propuestos

Van por Partes, y cada Parte termina con un ejercicio de modelado; P8 es el reto. La autoevaluación de esta lección está en [Autoevaluación 03 - 1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3_autoevaluacion/' | relative_url }}).

**Parte I — Equivalencia lógica**

**P1.** *(cálculo)* Demuestre con la Estrategia que $\neg(p \leftrightarrow q) \equiv p \oplus q$ (recuerde: $p \oplus q$ vale 1 exactamente cuando $p$ y $q$ tienen valores distintos; lección 1.1, Parte II).

**P2.** *(modelado)* Traduzca a lógica proposicional, definiendo las proposiciones simples: «El sistema envía la alerta si la temperatura supera los 90 °C, a menos que el modo de mantenimiento esté activo.»

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** ① $= \neg(p \leftrightarrow q)$: 0, 1, 1, 0. ② $= p \oplus q$: 0, 1, 1, 0. ③ $=$ ① $\leftrightarrow$ ②: 1, 1, 1, 1. Son equivalentes.

**P2.** $t$: la temperatura supera los 90 °C. $m$: el modo de mantenimiento está activo. $a$: se envía la alerta. Fórmula: $(t \land \neg m) \rightarrow a$. También son correctas $(t \rightarrow a) \lor m$ y $\neg(t \rightarrow a) \rightarrow m$: las tres dicen lo mismo (compruébelo con la Estrategia). $(t \rightarrow a) \lor m$ es la forma del diccionario, «$P$, a menos que $m$», con $P = t \rightarrow a$; la tercera es la de la receta, como en la regla de emergencia de la Parte I. Las tres valen 0 solo con $t = 1$, $m = 0$, $a = 0$.

</details>

**Parte II — Leyes de De Morgan y la falsa distributiva**

**P3.** *(cálculo)* Con De Morgan y la doble negación, escriba una fórmula equivalente a $\neg(\neg p \land q)$ sin negación externa, y compruébela con la Estrategia.

**P4.** *(modelado)* Traduzca «No es cierto que el servidor esté activo o que el respaldo esté programado» y reescríbala sin la negación externa.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P3.** $\neg(\neg p \land q) \equiv \neg(\neg p) \lor \neg q \equiv p \lor \neg q$. ① $= \neg(\neg p \land q)$: 1, 0, 1, 1. ② $= p \lor \neg q$: 1, 0, 1, 1. ③: 1, 1, 1, 1.

**P4.** $a$: el servidor está activo. $r$: el respaldo está programado. $\neg(a \lor r) \equiv \neg a \land \neg r$: «el servidor no está activo y el respaldo no está programado».

</details>

**Parte III — Variantes del condicional**

**P5.** *(cálculo)* Dado «Si un triángulo es equilátero, entonces es isósceles», escriba el recíproco, el inverso y el contrarrecíproco, e indique cuál es lógicamente equivalente al original.

**P6.** *(cálculo)* Escriba el contrarrecíproco de $(p \land q) \rightarrow r$ y una forma equivalente sin negación de una conjunción.

**P7.** *(justificación)* Dé una fila que muestre que $q \rightarrow p \not\equiv p \rightarrow q$ y otra que muestre que $\neg p \rightarrow \neg q \not\equiv p \rightarrow q$.

**P8.** *(modelado · reto)* Traduzca a lenguaje natural $\neg a \rightarrow (b \land c)$, donde $a$: el archivo existe, $b$: se crea uno nuevo y $c$: se registra el evento. Luego escriba su contrarrecíproco, aplique De Morgan y tradúzcalo.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P5.** Recíproco: «Si es isósceles, entonces es equilátero» (falso en general). Inverso: «Si no es equilátero, entonces no es isósceles» (falso en general; equivale al recíproco). Contrarrecíproco: «Si no es isósceles, entonces no es equilátero»: es el equivalente al original.

**P6.** $\neg r \rightarrow \neg(p \land q)$, que por De Morgan se escribe $\neg r \rightarrow (\neg p \lor \neg q)$.

**P7.** Con $p = 0$, $q = 1$: $p \rightarrow q = 1$ y $q \rightarrow p = 0$. Con $p = 1$, $q = 0$: $p \rightarrow q = 0$ y $\neg p \rightarrow \neg q = 0 \rightarrow 1 = 1$. (Cada una difiere del original en las dos filas, 01 y 10.)

**P8.** «Si el archivo no existe, entonces se crea uno nuevo y se registra el evento.» Contrarrecíproco: $\neg(b \land c) \rightarrow \neg(\neg a)$, es decir, $(\neg b \lor \neg c) \rightarrow a$: «Si no se crea uno nuevo o no se registra el evento, entonces el archivo existe.»

</details>

**Parte IV — Condiciones necesarias y suficientes**

**P9.** *(justificación)* Clasifique: «Para aprobar el curso, es necesario obtener al menos 3.0 en cada corte.»

**P10.** *(justificación)* Clasifique «llueve» respecto de «las calles se mojan» en: «Si llueve, las calles se mojan.»

**P11.** *(justificación)* Clasifique: «Basta con que un número sea múltiplo de 4 para que sea par.»

**P12.** *(modelado)* Dada la proposición «Puedes matricular la asignatura solo si aprobaste el prerrequisito», defina las proposiciones simples, escriba la fórmula y diga qué es necesario para qué.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P9.** «Obtener al menos 3.0 en cada corte» es necesaria para aprobar. No es suficiente según la frase: la frase permite el caso de alguien con 3.0 en cada corte que no aprueba por otro requisito del curso.

**P10.** Suficiente, no necesaria: la frase permite que las calles se mojen por otra causa (un carro tanque) sin que llueva.

**P11.** Suficiente (todo múltiplo de 4 es par), no necesaria (el 6 es par y no es múltiplo de 4).

**P12.** $m$: puedes matricular la asignatura. $a$: aprobaste el prerrequisito. Fórmula: $m \rightarrow a$. Aprobar el prerrequisito es necesario para matricular («solo si» introduce lo necesario).

</details>

**Anote su duda para la clase:** ¿en qué ejemplo le costó más decidir qué es lo necesario y qué lo suficiente, y por qué?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.1 (condicional, recíproco, contrarrecíproco e inverso; condiciones necesarias y suficientes; «unless») y §1.3 (equivalencias lógicas y leyes de De Morgan).
- MIT OpenCourseWare. *6.042J Mathematics for Computer Science*: [ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/). En inglés.
- Stanford CS103. *Mathematical Foundations of Computing*, lección 3, «Propositional Logic»: [web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03](https://web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03/). En inglés.
- Crypto Museum. «How does an Enigma machine work?»: [cryptomuseum.com/crypto/enigma/working.htm](https://www.cryptomuseum.com/crypto/enigma/working.htm), y «Turing Bombe»: [cryptomuseum.com/crypto/bombe/index.htm](https://www.cryptomuseum.com/crypto/bombe/index.htm). Fuente de la nota histórica del Reto Final de la autoevaluación. En inglés.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
