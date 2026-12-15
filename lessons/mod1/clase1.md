---
layout: default
title: 1.1 Proposiciones, lenguaje formal y jerarquía de operadores
parent: Lógica Proposicional
nav_order: 1
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 1.1 Proposiciones, lenguaje formal y jerarquía de operadores
{: .no_toc }
### Proposición, traducción al lenguaje formal, axiomas de verdad de los seis operadores, jerarquía y deducción
{: .no_toc }

*Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## El caso — una regla, dos lecturas

Ana, Beto, Carla y Diego mantienen el sistema de pedidos de la plataforma. Un cliente les envía esta regla:

*«Un usuario puede aprobar un pedido si es administrador o supervisor y el pedido no supera el tope.»*

Beto y Carla la programan por separado. Diego la prueba con un usuario que es administrador, no es supervisor y tiene un pedido que supera el tope: el código de Beto le permite aprobarlo y el de Carla no. El equipo tiene dos preguntas:

1. ¿Por qué dos personas leyeron dos reglas distintas en la misma frase, y cómo se escribe la regla sin ambigüedad?
2. Si un usuario no cumple la condición, ¿la regla le prohíbe aprobar el pedido?

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Oración | Tiene sujeto y predicado, y puede afirmar, preguntar, ordenar o exclamar | Lengua castellana, bachillerato |
| Desigualdades entre números | «7 > 10» es falso y «−8 > −16» es verdadero | Aritmética, bachillerato |
| Variable | Una letra que representa un valor que puede cambiar | Álgebra, bachillerato |

**Al terminar esta lección, usted podrá:**

- **Decidir** si un enunciado es una proposición, y si es simple o compuesta, y justificarlo con la definición.
- **Traducir** un enunciado del español al lenguaje formal, con su diccionario de variables, su conector principal y sus paréntesis.
- **Evaluar** una fórmula de los seis operadores con valores dados, agrupando según la jerarquía y la asociatividad del curso.
- **Deducir** los valores que fija una información dada, separar lo determinado de lo indeterminado y **juzgar** una justificación con un caso que la refute.

Cada ejemplo resuelto y cada ejercicio propuesto dice entre paréntesis qué pide: un cálculo, una justificación o un modelado.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Proposiciones y lenguaje formal

Diego encontró dos programas distintos para una sola frase: el español permite leer la misma oración de varias maneras. Para razonar sin ambigüedad hacen falta dos cosas: enunciados que tengan un solo valor, verdadero o falso, y un lenguaje en el que cada fórmula se lea de una sola manera.

No todo enunciado afirma algo. Una oración puede tener cuatro intenciones:

| Tipo | Para qué sirve | Ejemplo |
|:---|:---|:---|
| Declarativo | Afirmar algo | «El 7 es un número primo.» |
| Interrogativo | Preguntar | «¿Llegó el paquete?» |
| Imperativo | Ordenar o pedir | «Cierre la puerta.» |
| Exclamativo | Expresar una emoción | «¡Qué día tan largo!» |

Solo un enunciado declarativo puede ser verdadero o falso.

> **Proposición.** Una **proposición** es un enunciado declarativo que es verdadero o falso, pero no ambos. Su **valor de verdad** es V si es verdadera y F si es falsa.
>
> Una **proposición simple** no se puede separar en proposiciones más pequeñas. Una **proposición compuesta** se forma a partir de una o más proposiciones con palabras como «no», «y», «o», «si…, entonces…» o «si y solo si». Basta un «no»: «El 9 no es primo» ya es compuesta, porque se forma con la proposición «El 9 es primo».
{: .important }

**Ejemplo resuelto (justificación) — simple, compuesta o ninguna.** Clasifique cada enunciado y justifique.

- «Jacob y Esaú son hijos de Isaac.» **Compuesta.** Afirma dos cosas: «Jacob es hijo de Isaac» y «Esaú es hijo de Isaac». La «y» se puede repartir: el predicado vale para cada sujeto por separado.
- «Jacob y Esaú son hermanos.» **Simple.** Afirma una relación entre los dos. Repartirla da «Jacob es hermano» y «Esaú es hermano», que no dicen lo mismo: ¿hermano de quién? La «y» une los sujetos de una sola relación, no dos proposiciones.
- «El guasón no es un superhéroe.» **Compuesta.** Se forma con la proposición «El guasón es un superhéroe» y el «no».
- «¿Quién es el hermano mayor?» **No es proposición.** Es una pregunta: no afirma nada.

**Qué conviene observar.** Repartir el predicado es una guía de lectura, no una definición. Con «Ana y Beto cargaron la caja» no basta: puede ser que cada uno cargó la caja o que la cargaron entre los dos, y solo el contexto lo dice.

> **Error común — contar las «y» en lugar de las proposiciones.** Decir que «Jacob y Esaú son hermanos» es compuesta porque lleva «y» confunde la palabra con lo que afirma. Y decir que «Jacob y Esaú son hijos de Isaac» es simple porque habla «de un solo hecho» pierde que se puede afirmar de cada uno por separado. Pregunte qué afirma la frase de cada sujeto.
{: .warning }

> **Duda frecuente — ¿todo enunciado declarativo es una proposición?** No. «$x + 1 = 2$» no es verdadero ni falso mientras $x$ no tenga un valor: es un enunciado abierto. Y «Esta oración es falsa» tampoco: si fuera verdadera, diría la verdad y sería falsa; si fuera falsa, sería falso que es falsa y sería verdadera. No puede tener ninguno de los dos valores; es la paradoja del mentiroso.
{: .note }

**El lenguaje formal.** Para escribir una proposición sin ambigüedad se usan letras para las proposiciones simples y un símbolo para cada palabra que las une.

> **Variable proposicional y operador lógico.** Una **variable proposicional** es una letra ($p$, $q$, $r$, $s$…) que representa una proposición. Un **operador lógico** es un símbolo que forma una proposición compuesta a partir de una o más proposiciones. El curso usa seis:
>
> $$\neg \qquad \land \qquad \lor \qquad \oplus \qquad \to \qquad \leftrightarrow$$
>
> Los paréntesis indican qué se agrupa con qué.
{: .important }

Cada operador traduce algunas palabras del español. Su significado exacto, es decir, cuándo da V y cuándo da F, llega en las Partes II y III.

| Palabras en español | Se escribe |
|:---|:---|
| «no», «no es cierto que» | $\neg p$ |
| «y», «pero», «aunque» | $p \land q$ |
| «o» | $p \lor q$ |
| «o…, pero no ambos» | $p \oplus q$ |
| «si $p$, entonces $q$», «$q$ si $p$», «$p$ solo si $q$» | $p \to q$ |
| «si y solo si» | $p \leftrightarrow q$ |

Una fórmula con varios operadores tiene uno que la gobierna toda: el **conector principal**, el que se aplica de último. En $\neg h \land \neg s$ es $\land$, y en $\neg (h \land s)$ es $\neg$.

**Para traducir**, en tres pasos:

1. Identifique las palabras que niegan o unen proposiciones y decida cuál es el conector principal.
2. Defina una variable para cada proposición simple: es el diccionario de la traducción.
3. Ensamble la fórmula y ponga paréntesis alrededor de cada parte compuesta que une el conector principal (una negación, como $\neg q$ o $\neg (p \land q)$, no los necesita). Si la frase admite más de una agrupación, escriba cada lectura con sus paréntesis.

**Ejemplo resuelto (modelado) — «pero» y «ni… ni».**

- «Juan es estudiante de matemáticas, pero no de ciencias de la computación.» Paso 1: «pero» une dos afirmaciones; es el conector principal y se escribe $\land$. Paso 2: $p$: «Juan es estudiante de matemáticas»; $q$: «Juan es estudiante de ciencias de la computación». Paso 3: $p \land \neg q$.
- «Ni hace calor ni está soleado.» Paso 1: «ni… ni» dice «no hace calor y no está soleado». Paso 2: $h$: «hace calor»; $s$: «está soleado». Paso 3: $\neg h \land \neg s$.

**Ejemplo resuelto (modelado) — la regla del caso.** Paso 2 primero, el diccionario: $a$: «el usuario es administrador»; $s$: «el usuario es supervisor»; $t$: «el pedido supera el tope». La condición dice «es administrador o supervisor y el pedido no supera el tope». Paso 1: hay un «o», una «y» y un «no», y la frase no dice cuál es el conector principal. Hay dos lecturas, y cada una se escribe con paréntesis:

- si el principal es el «o», la condición es $a \lor (s \land \neg t)$: un administrador aprueba siempre, y un supervisor solo bajo el tope. Es la lectura de Beto;
- si el principal es la «y», la condición es $(a \lor s) \land \neg t$: el tope vale para los dos roles. Es la lectura de Carla.

**Qué conviene observar.** Los paréntesis obligan a decidir lo que la frase dejó abierto. La lógica no dice cuál quiso el cliente: eso se le pregunta.

**Su turno.** Clasifique «El 3 y el 5 son primos» y «El 3 y el 5 son primos entre sí» (sin un divisor común mayor que 1), y traduzca la que sea compuesta con su diccionario.

<details markdown="1">
<summary>Ver la respuesta</summary>

«El 3 y el 5 son primos» es **compuesta**: afirma «el 3 es primo» y «el 5 es primo». Con $p$: «el 3 es primo» y $q$: «el 5 es primo», se escribe $p \land q$. «El 3 y el 5 son primos entre sí» es **simple**: dice que el único divisor positivo común de los dos es 1, una relación entre ellos. «El 3 es primo entre sí» no tiene sentido: la «y» no se reparte.

</details>

---

# Parte II — Negación, conjunción y disyunciones

Diego sabe el valor de cada proposición simple de su prueba. Para saber si la regla de Beto o la de Carla permite aprobar, hace falta saber qué valor toma una proposición compuesta a partir de los valores de sus partes. Eso lo fija, para cada operador, una regla.

> **Axioma de verdad.** El **axioma de verdad** de un operador dice qué valor toma la proposición compuesta para cada combinación de valores de sus partes.
>
> - La **negación** de $p$, $\neg p$ («no $p$»), es verdadera cuando $p$ es falsa, y falsa cuando $p$ es verdadera.
> - La **conjunción** $p \land q$ («$p$ y $q$») es verdadera solo cuando $p$ y $q$ son verdaderas.
> - La **disyunción** $p \lor q$ («$p$ o $q$») es falsa solo cuando $p$ y $q$ son falsas. También es verdadera cuando las dos lo son.
> - La **disyunción exclusiva** $p \oplus q$ («$p$ o $q$, pero no ambos») es verdadera cuando exactamente una de las dos es verdadera.
{: .important }

Las tablas muestran cada combinación. Las filas van de F a V, en el orden FF, FV, VF, VV. En computación se escribe 1 por V y 0 por F; con esa notación, las filas son 00, 01, 10 y 11: contar en binario.

| $p$ | $\neg p$ |
|:---:|:---:|
| F | V |
| V | F |

| $p$ | $q$ | $p \land q$ |
|:---:|:---:|:---:|
| F | F | F |
| F | V | F |
| V | F | F |
| V | V | V |

| $p$ | $q$ | $p \lor q$ |
|:---:|:---:|:---:|
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | V |

| $p$ | $q$ | $p \oplus q$ |
|:---:|:---:|:---:|
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | F |

La negación se aplica solo a lo que tiene inmediatamente a su derecha: $\neg p \land q$ es $(\neg p) \land q$. Para negar toda la conjunción se escribe $\neg (p \land q)$.

**Ejemplo resuelto (cálculo) — conjunciones con valores conocidos.** Sean $P$: «Zidane jugó en el Real Madrid» (V), $Q$: «Zidane es francés» (V) y $R$: «Zidane es colombiano» (F).

- $P \land Q$: $V \land V = V$.
- $P \land R$: $V \land F = F$. Basta una parte falsa.
- $P \land \neg R$: primero $\neg R = V$; luego $V \land V = V$.

**Ejemplo resuelto (justificación) — «o» frente a «o…, pero no ambos».** Sean $e$: «Anselmo estudia» y $t$: «Anselmo trabaja». «Anselmo estudia o trabaja» se traduce $e \lor t$. «Me gusta el pan o la torta, pero no ambos» se traduce $P \oplus T$, con $P$: «me gusta el pan» y $T$: «me gusta la torta». Las dos fórmulas difieren en un solo caso: cuando las dos partes son verdaderas. Si Anselmo estudia y trabaja, $e \lor t = V \lor V = V$: la frase es verdadera. Si me gustan los dos, $P \oplus T = V \oplus V = F$: la frase es falsa, porque dijo «pero no ambos». Ese caso es el testigo de que no son el mismo operador.

**Ejemplo resuelto (modelado) — las dos lecturas con los datos de Diego.** El usuario es administrador ($a = V$), no es supervisor ($s = F$) y el pedido supera el tope ($t = V$), así que $\neg t = F$.

- Lectura de Beto: $a \lor (s \land \neg t) = V \lor (F \land F) = V \lor F = V$. Puede aprobar.
- Lectura de Carla: $(a \lor s) \land \neg t = (V \lor F) \land F = V \land F = F$. No puede.

Las dos lecturas son dos fórmulas distintas, y con estos datos dan valores distintos. Es lo que vio Diego.

**Su turno.** Sean $h$: «hace calor» (V) y $s$: «el día está soleado» (F). Halle el valor de $\neg h \land s$ y de $\neg h \land \neg s$.

<details markdown="1">
<summary>Ver la respuesta</summary>

Primero las negaciones: $\neg h = F$ y $\neg s = V$. Luego $\neg h \land s = F \land F = F$ y $\neg h \land \neg s = F \land V = F$. Las dos son falsas, porque en las dos la primera parte, $\neg h$, es falsa.

</details>

> **Error común — negar con un contrario.** Con $B$: «Batman es un villano» (F), su negación no es «Batman es un héroe», sino «Batman no es un villano». Un personaje que no es héroe ni villano lo muestra: para él, «es un villano» y «es un héroe» son falsas las dos, y la negación de una proposición falsa tiene que ser verdadera. «Héroe» es un contrario de «villano»: no pueden ser verdaderas a la vez, pero sí falsas a la vez.
{: .warning }

> **Duda frecuente — ¿«el número es par o impar» se traduce con $\lor$ o con $\oplus$?** Las dos traducciones son correctas. Un entero no puede ser par e impar a la vez, así que el único caso en que $\lor$ y $\oplus$ difieren, las dos partes verdaderas, no ocurre: en todos los casos posibles dan el mismo valor. El curso escribe $\lor$ por una regla de traducción: $\oplus$ solo cuando la frase dice «pero no ambos».
{: .note }

---

# Parte III — Condicional y bicondicional

La regla del caso dice «puede aprobar **si** se cumple la condición». Es un contrato: promete algo cuando la condición se cumple. Falta saber qué afirma cuando la condición no se cumple, y en qué se diferencia de «si y solo si».

> **Condicional y bicondicional.**
>
> - El **condicional** $p \to q$ («si $p$, entonces $q$») es falso solo cuando $p$ es verdadera y $q$ es falsa. $p$ es el **antecedente** y $q$ el **consecuente**. También se lee «$q$ si $p$» y «$p$ solo si $q$».
> - El **bicondicional** $p \leftrightarrow q$ («$p$ si y solo si $q$») es verdadero cuando $p$ y $q$ tienen el mismo valor.
{: .important }

| $p$ | $q$ | $p \to q$ |
|:---:|:---:|:---:|
| F | F | V |
| F | V | V |
| V | F | F |
| V | V | V |

| $p$ | $q$ | $p \leftrightarrow q$ |
|:---:|:---:|:---:|
| F | F | V |
| F | V | F |
| V | F | F |
| V | V | V |

«$p$ solo si $q$» dice que $p$ no ocurre sin $q$: si $p$ es verdadera, $q$ tiene que serlo. Eso es $p \to q$. No es $q \to p$: con $p = V$ y $q = F$, la frase se incumple y $p \to q = V \to F = F$, mientras que $q \to p = F \to V = V$. En cambio, «como», «ya que» y «porque» afirman las dos partes, y se traducen $\land$: «Como llovió, se canceló el partido» afirma que llovió y que se canceló.

**Ejemplo resuelto (cálculo) — con números.** Sean $P$: «$7 > 10$» (F) y $Q$: «$-8 > -16$» (V).

- «$7 > 10$ si y solo si $-8 > -16$»: $P \leftrightarrow Q = F \leftrightarrow V = F$.
- «Si $7 > 10$, entonces $-8 > -16$»: $P \to Q = F \to V = V$.
- «Si $-8 > -16$, entonces $7 > 10$»: $Q \to P = V \to F = F$.

**Qué conviene observar.** $P \to Q$ y $Q \to P$ dan valores distintos con los mismos datos: invertir un condicional cambia lo que afirma.

**Ejemplo resuelto (modelado) — «si», «solo si» y «como».**

- «Si tiene una contraseña vigente, entonces puede iniciar sesión en la red.» Con $c$: «tiene una contraseña vigente» e $i$: «puede iniciar sesión en la red»: $c \to i$.
- «John batirá el récord mundial de la milla solo si corre la milla en menos de cuatro minutos.» Con $r$: «John batirá el récord» y $m$: «John corre la milla en menos de cuatro minutos»: $r \to m$. Correr en menos de cuatro minutos es necesario, no suficiente.
- «Como Jacob le dio un plato de cabrito a su padre, obtuvo la bendición.» Con $L$: «Jacob le dio un plato de cabrito a su padre» y $B$: «Jacob obtuvo la bendición»: $L \land B$. La fórmula conserva lo que se afirma y pierde la causa.

**Ejemplo resuelto (modelado) — «si» frente a «si y solo si» en una regla.** La plataforma tiene esta regla: «Un pedido tiene envío gratis si es nacional y el cliente no tiene deudas». Con $n$: «el pedido es nacional», $d$: «el cliente tiene deudas» y $e$: «el pedido tiene envío gratis», la regla es $(n \land \neg d) \to e$. Llega un pedido nacional de un cliente con deudas: $n = V$, $d = V$.

Paso 1: la condición vale $n \land \neg d = V \land F = F$.

Paso 2: con «si», la regla es $F \to e$, que es verdadera con $e = V$ y con $e = F$. La regla se cumple en los dos casos: *no se puede saber* si el pedido tiene envío gratis. La regla no dice qué pasa cuando la condición falla; otra promoción podría dárselo.

Paso 3: si la política dice «tiene envío gratis **si y solo si** es nacional y el cliente no tiene deudas», la regla es $e \leftrightarrow (n \land \neg d)$, es decir, $e \leftrightarrow F$. Solo $e = F$ la cumple: el pedido no tiene envío gratis.

**Su turno.** La regla es «Un estudiante se gradúa solo si aprueba el trabajo de grado». (a) Tradúzcala. (b) La regla se cumple y Eva se graduó: ¿aprobó el trabajo de grado? (c) La regla se cumple y Luis aprobó el trabajo de grado: ¿se graduó?

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Con $g$: «el estudiante se gradúa» y $t$: «aprueba el trabajo de grado», la regla es $g \to t$. (b) Sí. Con $g = V$, la regla es $V \to t$, que solo es verdadera con $t = V$. (c) No se puede saber. Con $t = V$, la regla es $g \to V$, que es verdadera con $g = V$ y con $g = F$: aprobar el trabajo de grado es necesario, pero la regla no dice que baste.

</details>

> **Error común — leer el condicional al revés o como una causa.** Tres formas del mismo error:
>
> 1. Tomar $p \to q$ por $q \to p$. «Si $7 > 10$, entonces $-8 > -16$» es verdadera y su recíproco es falso.
> 2. Traducir «$p$ solo si $q$» como $q \to p$. «Solo si» presenta el consecuente: lo necesario.
> 3. Leer $p \to q$ como «$p$ causa $q$». El condicional solo compara valores de verdad: «Si $7 > 10$, entonces $-8 > -16$» es verdadera, y una desigualdad no causa la otra.
{: .warning }

> **Error común — traducir «como» por $\to$.** «Como Jacob le dio un plato de cabrito a su padre, obtuvo la bendición» afirma las dos cosas. Si ninguna fuera cierta ($L = F$, $B = F$), la frase sería falsa: $L \land B = F \land F = F$. Pero $L \to B = F \to F = V$: el condicional diría que la frase es verdadera. Se escribe $L \land B$.
{: .warning }

> **Duda frecuente — ¿por qué $p \to q$ es verdadero si el antecedente es falso?** Porque el contrato solo obliga cuando se cumple la condición. «Si hay una falla, se envía un aviso» no se incumple cuando no hay falla, se envíe o no un aviso. Lo único que la incumple es una falla sin aviso: $V \to F$.
{: .note }

> **Duda frecuente — ¿$\leftrightarrow$ es lo mismo que $\equiv$?** No. $p \leftrightarrow q$ es una proposición compuesta: con unos valores es verdadera y con otros, falsa. El signo $\equiv$, que se define en [Equivalencias y álgebra de proposiciones]({{ '/lessons/mod1/clase3/' | relative_url }}), compara dos fórmulas y dice que tienen el mismo valor en todas las combinaciones. Que $p \leftrightarrow q$ sea verdadera con $p = F$, $q = F$ no dice nada de las otras combinaciones. Por eso, en esta lección un valor se escribe «$p \land q$ es falsa» o «$V \land F = F$», nunca «$p \land q \equiv F$». La tabla de [Notación del curso]({{ '/resources/notacion/' | relative_url }}) separa los dos signos.
{: .note }

---

# Parte IV — Jerarquía, evaluación y deducción

Beto escribió su condición sin paréntesis: `a or s and not t`. Para que una fórmula sin todos sus paréntesis se lea de una sola manera, hace falta una convención que diga qué operador se aplica primero.

> **Jerarquía y asociatividad.** La **jerarquía** es el orden en que se aplican los operadores cuando faltan paréntesis: primero $\neg$, luego $\land$, $\lor$, $\oplus$, $\to$ y, de último, $\leftrightarrow$. La **asociatividad** dice cómo se agrupa una cadena del mismo operador: $\land$, $\lor$ y $\oplus$ se agrupan de izquierda a derecha; $\to$ y $\leftrightarrow$, de derecha a izquierda.
>
> $$p \to q \to r \quad \text{se agrupa como} \quad p \to (q \to r)$$
>
> Es la convención de este curso. Los paréntesis siempre mandan sobre ella.
{: .important }

| Prioridad | Operador | Ejemplo |
|:---|:---|:---|
| 1 (la más alta) | negación ($\neg$) | $\neg p \land q$ se agrupa como $(\neg p) \land q$ |
| 2 | conjunción ($\land$) | $p \lor q \land r$ se agrupa como $p \lor (q \land r)$ |
| 3 | disyunción ($\lor$) | $p \lor q \oplus r$ se agrupa como $(p \lor q) \oplus r$ |
| 4 | disyunción exclusiva ($\oplus$) | $p \oplus q \to r$ se agrupa como $(p \oplus q) \to r$ |
| 5 | condicional ($\to$), de derecha a izquierda | $p \to q \to r$ se agrupa como $p \to (q \to r)$ |
| 6 (la más baja) | bicondicional ($\leftrightarrow$) | $p \to q \leftrightarrow r$ se agrupa como $(p \to q) \leftrightarrow r$ |

Rosen ordena $\neg$, $\land$, $\lor$, $\to$ y $\leftrightarrow$ como este curso, pero no ubica $\oplus$ ni fija la asociatividad: recomienda escribir los paréntesis. Por eso, si una fórmula va a salir del curso, escríbalos. En una cadena del mismo operador, agrupar a la izquierda o a la derecha da el mismo valor con $\land$, $\lor$, $\oplus$ y $\leftrightarrow$; con $\to$ no, como muestra el primer Error común de esta Parte. Python tiene su propia jerarquía y pone `^` antes que `not`, `and` y `or`; el Expediente lo muestra.

Para evaluar una fórmula: ponga los paréntesis que dicta la jerarquía, sustituya los valores y resuelva de adentro hacia afuera, empezando por las negaciones.

**Ejemplo resuelto (cálculo) — los paréntesis cambian el valor.** Con $p = V$ y $q = V$:

- $(p \lor q) \land \neg (p \land q) = (V \lor V) \land \neg (V \land V)$, que da $V \land \neg V = V \land F = F$.
- Sin los primeros paréntesis, $p \lor q \land \neg (p \land q)$ se agrupa como $p \lor (q \land \neg (p \land q))$, porque $\land$ va antes que $\lor$: $V \lor (V \land F) = V \lor F = V$.

Con $p = V$ y $q = F$, la primera da $(V \lor F) \land \neg (V \land F) = V \land V = V$. La primera fórmula dice «$p$ o $q$, pero no ambos»; quitarle los paréntesis la convierte en otra.

**Ejemplo resuelto (justificación) — deducir con un valor indeterminado.** Se sabe que $R \lor P$, $Q \land P$ y $P$ son falsas. ¿Qué valores tienen $P$, $Q$ y $R$?

Paso 1: $P = F$, por el dato.

Paso 2: $R \lor P = F$. Una disyunción es falsa solo si sus dos partes lo son: $R = F$.

Paso 3: $Q \land P = Q \land F$, que es falsa con $Q = V$ y con $Q = F$. El dato se cumple con los dos valores: $Q$ *queda indeterminado*.

Comprobación: $(P, Q, R) = (F, V, F)$ y $(F, F, F)$ hacen falsas las tres proposiciones. Son dos testigos de que los datos no fijan $Q$.

**Ejemplo resuelto (modelado) — leer el registro de una alerta.** La plataforma tiene esta regla: «Se envía una alerta si hay un intento fallido de acceso y el sistema no está en mantenimiento». Con $f$: «hay un intento fallido de acceso», $m$: «el sistema está en mantenimiento» y $r$: «se envía una alerta», la regla es $(f \land \neg m) \to r$.

- A las 03:00 la regla se incumplió. Un condicional es falso solo si el antecedente es verdadero y el consecuente falso: $f \land \neg m = V$ y $r = F$. Entonces $f = V$ y $m = F$: hubo un intento fallido, el sistema no estaba en mantenimiento y no se envió la alerta. Es la única combinación posible.
- A las 04:00 la regla se cumplió, el sistema estaba en mantenimiento ($m = V$) y no se envió alerta ($r = F$). El antecedente vale $f \land F = F$, y $F \to F = V$ con $f = V$ y con $f = F$. El registro no dice si hubo un intento fallido: $f$ queda indeterminado.

**Su turno.** Se sabe que $(Q \to R) \to (P \land Q \lor R)$ es falsa. ¿Qué valores tienen $P$, $Q$ y $R$?

<details markdown="1">
<summary>Ver la respuesta</summary>

El conector principal es el $\to$ de afuera, y un condicional es falso solo así: $Q \to R = V$ y $P \land Q \lor R = F$. Por la jerarquía, $P \land Q \lor R$ es $(P \land Q) \lor R$, y es falsa solo si $R = F$ y $P \land Q = F$. Con $R = F$, $Q \to R = Q \to F$ es verdadera solo si $Q = F$. Queda $P \land Q = P \land F = F$, que se cumple con $P = V$ y con $P = F$. Resultado: $Q = F$, $R = F$, y $P$ *queda indeterminado*. Comprobación: con $(P, Q, R) = (V, F, F)$, $(F \to F) \to ((V \land F) \lor F) = V \to F = F$; con $(F, F, F)$ también da $V \to F = F$.

</details>

> **Error común — agrupar el condicional de izquierda a derecha.** Con $p = F$ y $r = F$, y cualquier valor de $q$: $p \to (q \to r) = F \to (q \to F) = V$, porque el antecedente es falso; en cambio, $(p \to q) \to r = V \to F = F$. Una cadena de $\to$ se agrupa de derecha a izquierda. Tampoco se lee la fórmula de izquierda a derecha sin mirar la jerarquía: en $p \lor q \land r$, la $\land$ va primero aunque esté a la derecha.
{: .warning }

> **Error común — deducir de más.** Si los datos se cumplen con $Q = V$ y con $Q = F$, $Q$ queda indeterminado: no es falsa porque «nada obligó a que fuera verdadera». Antes de dar un valor, compruebe el otro: si también cumple todos los datos, la respuesta es «no se puede saber», con sus dos testigos.
{: .warning }

---

# 🗂️ Expediente Registro — la regla de aprobación

*Este bloque aplica —no explica— lo visto en la lección.*

Con el diccionario de la Parte I, $a$: «el usuario es administrador», $s$: «el usuario es supervisor» y $t$: «el pedido supera el tope».

**Pregunta 1: por qué hubo dos reglas.** La frase del cliente tiene un «o» y una «y» sin paréntesis, y no dice cuál es el conector principal. Beto escribió `a or s and not t`. Por la jerarquía, sin paréntesis $a \lor s \land \neg t$ se agrupa como $a \lor (s \land \neg t)$, y Python lo agrupa igual, porque `and` va antes que `or`. Carla escribió $(a \lor s) \land \neg t$. Con los datos de Diego, la de Beto vale V y la de Carla, F (Parte II). La jerarquía dice cómo se lee lo que Beto escribió, no lo que el cliente quiso. El equipo le pregunta, y el cliente confirma que el tope vale para los dos roles: la condición es $c = (a \lor s) \land \neg t$, con los paréntesis escritos.

**Pregunta 2: qué pasa si no se cumple la condición.** Con $p$: «el usuario puede aprobar el pedido», la regla del cliente es $c \to p$. Una usuaria que no es administradora ni supervisora tiene $a = F$ y $s = F$, así que $c = F$, y $F \to p$ es verdadera con $p = V$ y con $p = F$. Con «si», la regla no le prohíbe aprobar (Parte III). Un control de acceso necesita, además, que solo se pueda aprobar cuando se cumple la condición: $p \to c$. Con la regla $c \to p$, las dos juntas son $p \leftrightarrow c$, y con $c = F$ solo $p = F$ la cumple. El equipo escribe la regla definitiva con «si y solo si».

> **Conexión con computación — las dos lecturas en Python.** El código evalúa las dos condiciones con los datos de Diego y comprueba lo que dice cada regla cuando la condición es falsa. En Python, $\to$ no existe: $c \to p$ se escribe `(not c) or p`, y $p \leftrightarrow c$, `p == c` con dos valores booleanos.
>
> ```python
> # Datos de Diego: administrador (a), no supervisor (s),
> # pedido sobre el tope (t)
> a, s, t = True, False, True
> beto = a or s and not t        # Python hace and antes que or
> carla = (a or s) and not t
> assert beto == True
> assert carla == False
>
> # Usuaria sin rol, pedido bajo el tope
> a, s, t = False, False, False
> c = (a or s) and not t         # la condicion es falsa
> for p in (True, False):        # p: puede aprobar
>     # con "si", c -> p se cumple con los dos valores de p
>     assert ((not c) or p) == True
> # con "si y solo si", p == c se cumple solo con p = False
> assert (True == c) == False
> assert (False == c) == True
> ```
>
> Cuidado con `^`, que en Python es $\oplus$ sobre booleanos: Python lo aplica antes que `not`, `and` y `or`. `p or q ^ r` es `p or (q ^ r)`, al revés que el curso, y `not p ^ q` es `not (p ^ q)`. Tampoco `p == q == r` es una cadena de $\leftrightarrow$: Python la lee como `p == q and q == r`. Con `^` y `==`, escriba los paréntesis.
{: .tip }

Con los datos de Diego, las dos lecturas difieren. ¿Difieren en otras combinaciones de $a$, $s$ y $t$? Son 8 combinaciones, y revisarlas todas en orden es el trabajo de la tabla de verdad, en [la lección siguiente]({{ '/lessons/mod1/clase2/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Proposición | Enunciado declarativo con un solo valor | Verdadera o falsa, nunca las dos; una pregunta o un enunciado abierto no lo es |
| Simple o compuesta | Simple: no se separa en proposiciones más pequeñas. Compuesta: se forma con palabras como «no», «y», «pero», «como», «o», «si…», «si y solo si» | Una «y» que no se reparte puede dejarla simple |
| Negación | «no», «no es cierto que»: niega la proposición a la que se aplica, no la cambia por un contrario | $\neg p$ es V exactamente cuando $p$ es F |
| Conjunción | «y», «pero», «ni… ni» (con dos negaciones), «como» | $p \land q$ es V exactamente cuando las dos son V |
| Disyunción | «o»; incluye el caso en que las dos son V | $p \lor q$ es F exactamente cuando las dos son F |
| Disyunción exclusiva | «o…, pero no ambos» | $p \oplus q$ es V exactamente cuando una sola es V |
| Condicional | «si $p$, entonces $q$», «$q$ si $p$», «$p$ solo si $q$» | $p \to q$ es F exactamente cuando $p = V$ y $q = F$ |
| Bicondicional | «si y solo si» | $p \leftrightarrow q$ es V exactamente cuando $p$ y $q$ tienen el mismo valor |
| Jerarquía | Fórmulas sin todos sus paréntesis | $\neg$, $\land$, $\lor$, $\oplus$, $\to$, $\leftrightarrow$; $\land$, $\lor$ y $\oplus$ de izquierda a derecha; $\to$ y $\leftrightarrow$ de derecha a izquierda |
| Deducción | Hallar valores a partir de datos | Si los dos valores cumplen los datos, la variable queda indeterminada |

## Ejercicios propuestos

Los ejercicios van agrupados por la Parte que practican, y cada uno dice si pide un cálculo, una justificación o un modelado; los marcados «reto» son más exigentes. Las respuestas están en el solucionario, justo debajo, con la solución completa de los de justificación. Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod1/clase1_autoevaluacion/' | relative_url }}).

**Parte I — Proposiciones y lenguaje formal**

**P1.** *(justificación)* Diga si cada enunciado es una proposición simple, una compuesta o no es proposición, y justifique: (a) «12 es divisible entre 3 y entre 4.» (b) «Las rectas $r$ y $s$ son paralelas.» (c) «$y - 3 > 0$.» (d) «No es cierto que 9 sea primo.»

**P2.** *(modelado)* Traduzca con su diccionario: (a) «El servidor responde, pero la base de datos no.» (b) «Ni el servidor ni la base de datos responden.»

**Parte II — Negación, conjunción y disyunciones**

**P3.** *(cálculo)* Con $p = V$, $q = F$ y $r = F$, halle el valor de (a) $\neg p \lor r$; (b) $p \oplus \neg q$; (c) $\neg (q \lor r) \land p$.

**P4.** *(justificación)* Diego propone «El pedido está rechazado» como la negación de «El pedido está aprobado». ¿Es correcta? Si no, dé un caso que lo muestre y escriba la negación.

**P5.** *(modelado)* Traduzca y diga qué valor toma cada frase cuando sus dos partes son verdaderas: (a) «El usuario entra con contraseña o con llave de seguridad.» (b) «El informe se exporta en CSV o en JSON, pero no en ambos.»

**Parte III — Condicional y bicondicional**

**P6.** *(cálculo)* Con $p = V$, $q = F$ y $r = V$, halle el valor de (a) $p \to q$; (b) $q \to r$; (c) $(p \land r) \leftrightarrow q$; (d) $\neg p \to q$.

**P7.** *(modelado)* Traduzca con su diccionario: (a) «El pedido se cancela si el pago es rechazado.» (b) «Este entero es par si y solo si es igual al doble de algún entero.» (c) «Ya que el pago fue aprobado, el pedido salió de bodega.»

**P8.** *(justificación)* La regla «La cuenta se bloquea si hay tres intentos fallidos» se cumple, y la cuenta de Eva está bloqueada. ¿Se puede concluir que hubo tres intentos fallidos? Justifique con los valores.

**Parte IV — Jerarquía, evaluación y deducción**

**P9.** *(cálculo)* Con $p = F$, $q = V$ y $r = F$, ponga los paréntesis que dicta la jerarquía y halle el valor de (a) $p \lor q \land \neg r \to p$; (b) $p \to q \to r$; (c) $q \oplus r \lor q$.

**P10.** *(justificación)* Se sabe que $(Q \to R) \to P \lor Q \lor R$ es falsa. Halle $P$, $Q$ y $R$, y diga si alguno queda indeterminado.

**P11.** *(modelado)* Traduzca «Si el pianista toca el concierto, entonces la gente vendrá si los precios no son demasiado altos». Luego escriba la fórmula con el menor número de paréntesis que permite la convención del curso.

**P12.** *(justificación · reto)* Ponga los paréntesis de $Q \to R \to P \land Q \lor R$ y demuestre que es verdadera con cualquier valor de $P$, $Q$ y $R$. ¿Por qué no es la misma fórmula de P10 ni la del último Su turno?

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** (a) Compuesta: «12 es divisible entre 3» y «12 es divisible entre 4»; la «y» se reparte. (b) Simple: ser paralelas es una relación entre las dos rectas; «la recta $r$ es paralela» no dice lo mismo. (c) No es proposición: es un enunciado abierto, su valor depende de $y$. (d) Compuesta: se forma con «9 es primo» y el «no».

**P2.** Con $p$: «el servidor responde» y $q$: «la base de datos responde»: (a) $p \land \neg q$; (b) $\neg p \land \neg q$.

**P3.** (a) $\neg p \lor r = F \lor F = F$. (b) $p \oplus \neg q = V \oplus V = F$. (c) $\neg (q \lor r) \land p = \neg F \land V = V \land V = V$.

**P4.** No es correcta. Un pedido pendiente no está aprobado ni rechazado: para él, las dos proposiciones son falsas, y la negación de una proposición falsa tiene que ser verdadera. La negación es «El pedido no está aprobado».

**P5.** (a) Con $c$: «entra con contraseña» y $\ell$: «entra con llave de seguridad», $c \lor \ell$; con las dos verdaderas, vale V. (b) Con $v$: «se exporta en CSV» y $j$: «se exporta en JSON», $v \oplus j$; con las dos verdaderas, vale F.

**P6.** (a) $V \to F = F$. (b) $F \to V = V$. (c) $(V \land V) \leftrightarrow F = V \leftrightarrow F = F$. (d) $\neg p \to q = F \to F = V$.

**P7.** (a) Con $c$: «el pedido se cancela» y $r$: «el pago es rechazado», $r \to c$. (b) Con $p$: «el entero es par» y $q$: «es igual al doble de algún entero», $p \leftrightarrow q$. (c) Con $a$: «el pago fue aprobado» y $b$: «el pedido salió de bodega», $a \land b$: «ya que» afirma las dos partes.

**P8.** No. Con $t$: «hay tres intentos fallidos» y $b$: «la cuenta se bloquea», la regla es $t \to b$. Con $b = V$, $t \to V$ es verdadera con $t = V$ y con $t = F$: la cuenta pudo bloquearse por otra razón. Concluir $t$ sería leer el condicional al revés, como $b \to t$.

**P9.** (a) $(p \lor (q \land \neg r)) \to p = (F \lor (V \land V)) \to F$, es decir, $V \to F = F$. (b) $p \to (q \to r) = F \to (V \to F) = V$, porque el antecedente es falso. (c) $\lor$ va antes que $\oplus$: $q \oplus (r \lor q) = V \oplus V = F$. Leída de izquierda a derecha, $(q \oplus r) \lor q = V \lor V = V$, que es otro valor.

**P10.** Por la jerarquía, la fórmula es $(Q \to R) \to (P \lor Q \lor R)$. Para que sea falsa, $Q \to R = V$ y $P \lor Q \lor R = F$. La disyunción es falsa solo si las tres son falsas: $P = Q = R = F$. Comprobación: $Q \to R = F \to F = V$. Ninguna queda indeterminada: la solución es única.

**P11.** Con $p$: «el pianista toca el concierto», $q$: «la gente vendrá» y $r$: «los precios son demasiado altos». La cláusula interna, «la gente vendrá si los precios no son demasiado altos», es $\neg r \to q$, y la frase completa, $p \to (\neg r \to q)$. Como $\to$ se agrupa de derecha a izquierda, se puede escribir $p \to \neg r \to q$.

**P12.** Por la jerarquía, primero $\land$, luego $\lor$, y los $\to$ de derecha a izquierda: $Q \to (R \to ((P \land Q) \lor R))$. Para que fuera falsa, el antecedente $Q$ tendría que ser V y el consecuente, $R \to ((P \land Q) \lor R)$, F. Ese consecuente es falso solo si $R = V$ y $(P \land Q) \lor R = F$; pero con $R = V$, $(P \land Q) \lor R = V$. Es imposible: la fórmula es verdadera con cualquier valor. No es la de P10, $(Q \to R) \to (P \lor Q \lor R)$, ni la del Su turno, $(Q \to R) \to ((P \land Q) \lor R)$: en las dos, los paréntesis de $(Q \to R)$ cambian la agrupación, y sin ellos el $\to$ se agrupa a la derecha. De P10 difiere, además, en $P \lor Q$ por $P \land Q$.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 1, sección 1.1: *"Propositional Logic"*, apartados *"Propositions"* (proposición, enunciados que no lo son, negación, conjunción, disyunción y disyunción exclusiva), *"Conditional Statements"* (condicional, sus lecturas, entre ellas *"p only if q"*, y bicondicional), *"Precedence of Logical Operators"* (la tabla de prioridad, sin $\oplus$) y *"Logic and Bit Operations"* (1 por verdadero y 0 por falso). Los ejercicios de la sección incluyen la paradoja del mentiroso.

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
