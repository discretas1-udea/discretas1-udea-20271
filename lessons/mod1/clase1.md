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

---

## El caso — El Incidente del Discovery One

**Contexto de apoyo.** A lo largo del módulo se emplea, como hilo narrativo de aplicación, un caso inspirado en la película **2001: Una Odisea del Espacio** (Stanley Kubrick, 1968). No es necesario haber visto la película para seguir la lección; a continuación se ofrece el contexto mínimo necesario.

Para ampliar: [2001: A Space Odyssey — Wikipedia](https://es.wikipedia.org/wiki/2001:_A_Space_Odyssey_(pel%C3%ADcula)) · [HAL 9000 — Wikipedia](https://es.wikipedia.org/wiki/HAL_9000) · [Tráiler oficial (2-3 min)](https://www.youtube.com/watch?v=UgGCScAV7qU)

**Dossier de la misión**:

| | |
|---|---|
| **Nave** | *Discovery One* |
| **Destino** | Júpiter |
| **Tripulación despierta** | David Bowman y Frank Poole (los demás tripulantes viajan hibernados) |
| **Sistema de a bordo** | **HAL 9000**, una computadora con capacidad de tomar decisiones sin consultar a los humanos, encargada de controlar los sistemas vitales de la nave |

Semanas después de partir, HAL reporta un fallo inminente en la unidad AE-35, el componente que mantiene la antena de la nave alineada con la Tierra. Bowman inspecciona la unidad físicamente y no encuentra ningún fallo. Cuando Tierra analiza el mismo problema con un HAL gemelo, tampoco encuentra ningún error, lo cual resulta extraño, dado que la serie 9000 tiene un historial operativo perfecto.

Queda entonces una pregunta abierta: **¿HAL evaluó incorrectamente una condición lógica, o el error está en otra parte?**

Esta lección presenta las herramientas para empezar a responder ese tipo de preguntas de forma rigurosa: qué es una proposición, cómo se traduce el lenguaje natural a fórmulas, qué establecen los axiomas de verdad de cada operador y cómo se resuelve una expresión con varios operadores mediante la jerarquía. Al final, un **Expediente** retoma el caso del Discovery One y aplica lo aprendido para avanzar en su resolución.

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Oración | Tiene sujeto y predicado, y puede afirmar, preguntar, ordenar o exclamar | Lengua castellana, bachillerato |
| Desigualdades entre números | «7 > 10» es falso y «−8 > −16» es verdadero | Aritmética, bachillerato |
| Orden de las operaciones | En $2 \cdot 3 + 5$ se multiplica antes de sumar | Aritmética, bachillerato |

**Al terminar esta lección, usted podrá:**

- **Clasificar** un enunciado como proposición simple, proposición compuesta o enunciado que no es proposición, y justificarlo con la definición.
- **Traducir** un enunciado del español al lenguaje formal con los tres pasos: conectores, variables y fórmula con sus paréntesis.
- **Evaluar** una fórmula de los seis operadores con valores dados, agrupando según la jerarquía y la asociatividad del curso.
- **Deducir** los valores que fija un dato, separar lo indeterminado y justificarlo con la regla de oro del condicional, sin leerlo como una causa ni al revés.

Los ejemplos resueltos dicen entre paréntesis si piden **calcular**, **justificar** o **modelar** una situación.

*Ruta corta para leer antes de la clase (unos 19 minutos): el caso; la Parte I hasta la Estrategia y su figura; las tablas y las reglas de la Parte II; la Regla de oro y el ejemplo de la guerra de la Parte III; la tabla de jerarquía y la Estrategia de evaluar de la Parte IV, y las Piezas 1 a 4 del Expediente. Lo demás puede esperar a después de la clase.*

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Proposición, lenguaje formal y traducción

*Lectura: unos 6 minutos.*

Para saber si HAL evaluó bien una condición, primero hay que poder escribirla sin ambigüedad. Eso pide dos cosas: enunciados que tengan un solo valor, verdadero o falso, y un lenguaje en el que cada fórmula se lea de una sola manera.

Los seres humanos nos comunicamos mediante oraciones. Como recordará del colegio, toda oración se compone de un **sujeto** y un **predicado**. Sin embargo, no todas las oraciones cumplen la misma función comunicativa:

| Tipo | Intención comunicativa | Ejemplo |
|:---|:---|:---|
| Declarativo | Informar o afirmar un hecho | «Pedro es el esposo de Vilma.» |
| Interrogativo | Preguntar o solicitar información | «¿Dino es el perro de los Mármol?» |
| Imperativo | Ordenar o solicitar una acción | «¡Estudie para el examen!» |
| Exclamativo | Expresar emoción o sorpresa | «¡Qué día tan caluroso!» |

En lógica solo interesan los enunciados **declarativos**: son los únicos a los que se les puede asignar, sin ambigüedad, un valor de verdad.

> **Proposición.** Una **proposición** es todo enunciado declarativo al cual se le puede asignar, sin ambigüedad, un único **valor de verdad**: verdadero (V) o falso (F).
>
> **Axioma de bivalencia**: una proposición es verdadera o falsa, pero nunca ambas a la vez ni ninguna de las dos.
>
> Una **proposición simple** (o atómica) expresa un único hecho y no se puede separar en proposiciones más pequeñas. Una **proposición compuesta** (o molecular) se forma a partir de una o más proposiciones con conectores como «no», «y», «o», «si…, entonces…» o «si y solo si». Basta un «no»: «El guasón no es un superhéroe» ya es compuesta, porque se forma con la proposición «El guasón es un superhéroe».
{: .important }

**Ejemplo resuelto (justificación) — simple, compuesta o ninguna.** Clasifique cada enunciado y justifique.

- «René Higuita es delantero.» **Simple.** Afirma un único hecho, y tiene valor de verdad: es falsa, porque Higuita fue arquero.
- «Jacob y Esaú son hijos de Isaac.» **Compuesta.** Afirma dos cosas: «Jacob es hijo de Isaac» y «Esaú es hijo de Isaac». La «y» se puede repartir: el predicado vale para cada sujeto por separado.
- «Jacob y Esaú son hermanos.» **Simple.** Afirma una relación entre los dos. Repartirla da «Jacob es hermano» y «Esaú es hermano», que no dicen lo mismo: ¿hermano de quién? La «y» une los sujetos de una sola relación.
- «Como Jacob le dio un plato de cabrito a su padre, obtuvo la bendición.» **Compuesta.** Afirma dos hechos: que Jacob le dio el plato y que obtuvo la bendición.
- «¿Ya estudió para el parcial?» **No es proposición.** Es una pregunta: no afirma nada.

> **Error común — contar las «y» en lugar de las proposiciones.** Decir que «Jacob y Esaú son hermanos» es compuesta porque lleva «y» confunde la palabra con lo que afirma. Y decir que «Jacob y Esaú son hijos de Isaac» es simple porque habla «de un solo hecho» pierde que se puede afirmar de cada uno por separado. Pregunte qué afirma la frase de cada sujeto.
{: .warning }

No todo enunciado declarativo cumple el axioma de bivalencia. Considere *«Esta oración es falsa»*. Si se denota como $Q$ y se supone $Q=V$, lo que afirma es cierto, así que $Q$ debería ser falsa: contradicción. Si se supone $Q=F$, lo que afirma es falso, así que $Q$ debería ser verdadera: otra contradicción. $Q$ no admite un valor de verdad fijo: es una **paradoja** (la del mentiroso), no una proposición.

Tampoco es proposición un **enunciado abierto**, aquel que contiene variables sin un valor fijo asignado: «$x + y = z$» no es verdadera ni falsa mientras $x$, $y$ y $z$ no tengan valores concretos.

**Su turno.** ¿La oración «Esta afirmación no puede probarse ni refutarse» presenta el mismo problema que la paradoja del mentiroso? Justifique.

<details markdown="1">
<summary>Ver la respuesta</summary>

No. También habla de sí misma, pero suponerla verdadera no lleva, por sí sola, a una contradicción: diría que no se puede probar ni refutar, y eso no choca con que sea verdadera, porque ser verdadera y poder probarse son cosas distintas. A diferencia de la paradoja del mentiroso, no viola el axioma de bivalencia. Si de verdad se puede probar o refutar depende de las reglas de demostración con que se trabaje, un tema que va más allá de este curso.

</details>

**El lenguaje formal.** El lenguaje natural es flexible, pero ambiguo: una misma frase puede leerse de varias maneras. Una situación típica: a Juan le gusta María, pero no la conoce, y le pide ayuda a su amigo José. José le dice a María «Juan te quiere conocer» y después le lleva los mensajes «¡Cómo eres de linda!» y «Te invito a un cono». ¿Quién la invita, Juan o José? Cada mensaje admite dos lecturas: tiene doble sentido. Para eliminar esa ambigüedad, la lógica traduce cada proposición a un **lenguaje formal**, construido con un conjunto pequeño de símbolos de significado fijo:

| Elemento | Símbolo | Función |
|:---|:---:|:---|
| Variables | $p, q, r, \ldots$ | Representan proposiciones simples |
| Operadores | $\neg, \land, \lor, \oplus, \rightarrow, \leftrightarrow$ | Combinan proposiciones en proposiciones compuestas |
| Signos de agrupación | $(\,)$, $[\,]$ | Indican qué se agrupa con qué |

> **Variable proposicional y operador lógico.** Una **variable proposicional** es una letra ($p$, $q$, $r$…) que representa una proposición. Un **operador lógico** es un símbolo que forma una proposición compuesta a partir de una o más proposiciones. En una fórmula con varios operadores, el **conector principal** es el que se aplica de último: en $\neg h \land \neg s$ es $\land$, y en $\neg (h \land s)$ es $\neg$.
{: .important }

Los símbolos se combinan con **reglas de formación**, que dicen si una fórmula es una **expresión bien formada**. Una variable sola ($p$) lo es; un operador binario aplicado a dos expresiones bien formadas ($p \land q$) también. En cambio, $p \land \square$ (un operador sin su segundo operando) no lo es: no hay forma de asignarle un valor de verdad.

Cada operador traduce varias palabras del español:

| Palabras en español | Se escribe |
|:---|:---|
| «no», «no es cierto que» | $\neg p$ |
| «$p$ y $q$», «pero», «aunque», «sin embargo», «además», «no obstante» | $p \land q$ |
| «$p$ o $q$», «$p$, a menos que $q$», «al menos uno de $p$ y $q$» | $p \lor q$ |
| «$p$ o $q$, pero no ambos», «exactamente uno de $p$ y $q$» | $p \oplus q$ |
| «si $p$, entonces $q$», «$q$ si $p$», «$p$ solo si $q$», «es suficiente $p$ para $q$», «para $p$ es necesario $q$», «$q$ siempre que $p$» | $p \rightarrow q$ |
| «$p$ si y solo si $q$», «$p$ es necesario y suficiente para $q$» | $p \leftrightarrow q$ |

Dos tips de traducción. Muchas palabras que no son «y» también se traducen $\land$ (pero, aunque, sin embargo, además): todas afirman que las dos proposiciones son verdaderas; solo cambia el matiz. Y «como», «ya que» o «porque» afirman que los dos hechos ocurrieron: se traducen $\land$, no $\rightarrow$, aunque a veces se confundan con un condicional.

El proceso de traducir una oración al lenguaje formal se resume en tres pasos:

> **Estrategia — Traducir en tres pasos.**
>
> 1. **Identificar conectores**: subraye las palabras que indican relación lógica («no», «y», «o», «si… entonces…», «si y solo si»…) y determine cuál es el conector principal.
> 2. **Definir variables**: separe la oración en proposiciones atómicas (sin conectores internos) y asígneles una letra. Es el diccionario de la traducción.
> 3. **Ensamblar la fórmula**: sustituya cada proposición atómica por su variable y cada conector por su símbolo, verificando que los paréntesis reflejen la agrupación correcta. Una negación no necesita paréntesis alrededor: $p \land \neg q$ ya se lee $p \land (\neg q)$; para negar toda una conjunción, el paréntesis va adentro: $\neg (p \land q)$. Si la frase admite dos agrupaciones, escriba las dos.
{: .tip }

![Diagrama de flujo de la traducción. Del enunciado en español se pasa, en orden, a: 1, identificar conectores, subrayar «no», «y», «o», «si» y elegir el conector principal; 2, definir variables, una letra por proposición simple, que forman el diccionario; 3, ensamblar la fórmula con letras, símbolos y paréntesis que reflejen la agrupación. El resultado es la fórmula en lenguaje formal.]({{ '/assets/images/lessons/mod1/clase1/f1-traduccion.svg' | relative_url }})

*Figura 1. Los tres pasos de la traducción, de arriba abajo.*

La Figura 1 resume la Estrategia: cada ejemplo de abajo marca sus tres pasos.

**Ejemplo resuelto (modelado) — «pero» y «ni… ni».** Traduzca «Juan es estudiante de matemáticas, pero no de ciencias de la computación» y «Ni hace calor ni está soleado».

**Paso 1 — Identificar el conector principal.** En la primera, «pero» cumple la misma función lógica que «y»: afirma dos cosas sobre Juan, que sí estudia matemáticas y que no estudia ciencias de la computación. Es una conjunción. En la segunda, «ni… ni…» niega las dos proposiciones y las une: dice «no hace calor y no está soleado».

**Paso 2 — Definir variables.** $p$: «Juan es estudiante de matemáticas»; $q$: «Juan es estudiante de ciencias de la computación»; $h$: «hace calor»; $s$: «está soleado».

**Paso 3 — Ensamblar la fórmula.** La segunda proposición de la primera frase aparece negada:

$$
p \land \neg q \qquad\qquad \neg h \land \neg s
$$

**Ejemplo resuelto (modelado) — «si», «solo si» y «si y solo si».** Traduzca cada enunciado.

- «Si tiene una contraseña vigente, entonces puede iniciar sesión en la red.» **Paso 1:** «Si… entonces…» es la forma más directa del condicional: lo que sigue a «si» es el antecedente, y lo que sigue a «entonces», el consecuente. **Paso 2:** $c$: «tiene una contraseña vigente»; $i$: «puede iniciar sesión en la red». **Paso 3:** $c \rightarrow i$.
- «John batirá el récord mundial de la milla solo si corre la milla en menos de cuatro minutos.» **Paso 1:** «solo si» introduce la condición **necesaria**, es decir, el consecuente. **Paso 2:** $r$: «John batirá el récord»; $m$: «corre la milla en menos de cuatro minutos». **Paso 3:** $r \rightarrow m$, y no $m \rightarrow r$: correr en menos de cuatro minutos es necesario, no suficiente. La frase prohíbe un solo caso: que John bata el récord sin correr en menos de cuatro minutos ($r = V$, $m = F$). Ese es el único caso que hace falso a $r \rightarrow m$, como mostrará la tabla del condicional en la Parte III. En cambio, $m \rightarrow r$ prohibiría correr en menos de cuatro minutos sin batir el récord, algo que la frase permite. Aunque correr la milla venga antes en el tiempo, sigue siendo el consecuente.
- «Este entero es par si, y solo si, es igual al doble de algún entero.» **Paso 1:** «si, y solo si» es la marca del bicondicional. **Paso 2:** $p$: «el entero es par»; $q$: «es igual al doble de algún entero». **Paso 3:** $p \leftrightarrow q$.

**Ejemplo resuelto (modelado) — dos condicionales anidados.** Traduzca «Si el pianista toca el concierto, entonces la gente vendrá si los precios no son demasiado altos».

**Paso 1 — Identificar la estructura.** Hay dos condicionales. El «Si… entonces…» externo tiene como antecedente «el pianista toca el concierto» y como consecuente toda la cláusula «la gente vendrá si los precios no son demasiado altos», que es, a su vez, otro condicional.

**Paso 2 — Definir variables.** $p$: «el pianista toca el concierto»; $q$: «la gente vendrá»; $r$: «los precios son demasiado altos».

**Paso 3 — Ensamblar la fórmula.**

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 3a | «La gente vendrá si los precios no son demasiado altos» es $\neg r \rightarrow q$ | «$q$ si $\neg r$»: lo que sigue a «si» es el antecedente |
| 3b | La frase completa es $p \rightarrow (\neg r \rightarrow q)$ | El consecuente del externo es la cláusula 3a |

**Antes de continuar, pregúntese**: ¿por qué la cláusula interna se tradujo como $\neg r \rightarrow q$ y no como $r \rightarrow q$?

<details markdown="1">
<summary>Ver respuesta</summary>

Porque el enunciado dice «si los precios **no** son demasiado altos»: la condición que activa «la gente vendrá» es la negación de $r$, no $r$.

</details>

**Su turno.** (a) Clasifique «El número 7 es primo» y «Llueve y hace frío» como simples o compuestas. (b) Traduzca con su diccionario: «El estudiante aprueba el curso si entrega el proyecto final y asiste al menos al 80 % de las clases»; «No es cierto que el servidor esté apagado y el respaldo esté activo»; «Puede matricular la materia si y solo si cumple los prerrequisitos».

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) «El número 7 es primo» es simple: un único hecho. «Llueve y hace frío» es compuesta: dos hechos unidos por «y».

(b) Con $p$: «entrega el proyecto final», $q$: «asiste al menos al 80 % de las clases» y $r$: «aprueba el curso», la primera es $(p \land q) \rightarrow r$: el conector principal es «si», con un «y» dentro del antecedente. Con $a$: «el servidor está apagado» y $b$: «el respaldo está activo», la segunda es $\neg (a \land b)$: el «no es cierto que» se aplica a toda la conjunción. Con $m$: «puede matricular la materia» y $c$: «cumple los prerrequisitos», la tercera es $m \leftrightarrow c$.

</details>

Traducir así es leer con precisión un requisito escrito en español (un correo de un cliente, una especificación) antes de programarlo: un conector principal mal identificado, una negación omitida o un paréntesis mal puesto se vuelven un `if` mal construido. En Lógica y Representación I, cada condición `if`/`elif`/`else` repite estos tres pasos.

---

# Parte II — Negación, conjunción y disyunciones

*Lectura: unos 6 minutos.*

Traducir dice cómo se escribe una proposición compuesta; falta saber qué valor toma a partir de los valores de sus partes. Eso lo fija, para cada operador, un axioma.

> **Axioma de verdad.** El **axioma de verdad** de un operador dice qué valor toma la proposición compuesta para cada combinación de valores de sus partes.
>
> - La **negación** de $p$, $\neg p$ («no $p$»), invierte el valor de verdad: es verdadera cuando $p$ es falsa, y falsa cuando $p$ es verdadera.
> - La **conjunción** $p \land q$ («$p$ y $q$») es verdadera solo cuando $p$ y $q$ son verdaderas.
> - La **disyunción** $p \lor q$ («$p$ o $q$») es falsa solo cuando $p$ y $q$ son falsas. En lógica, «o» es inclusivo: $p \lor q$ también es verdadera cuando las dos lo son.
> - La **disyunción exclusiva** $p \oplus q$ («$p$ o $q$, pero no ambos») es verdadera cuando las dos tienen valores diferentes.
{: .important }

Las tablas muestran cada combinación. Las filas van en el orden FF, FV, VF, VV. En computación se escribe 1 por V y 0 por F; con esa notación, las filas son 00, 01, 10 y 11, como al contar en binario. La lección [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}) usa esa notación.

| $p$ | $\neg p$ |
|:---:|:---:|
| F | V |
| V | F |
{: .tabla-verdad }

| $p$ | $q$ | $p \land q$ |
|:---:|:---:|:---:|
| F | F | F |
| F | V | F |
| V | F | F |
| V | V | V |
{: .tabla-verdad }

**Regla corta** de la conjunción: es V exactamente cuando las dos partes son V; basta una falsedad para que sea F.

| $p$ | $q$ | $p \lor q$ |
|:---:|:---:|:---:|
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | V |
{: .tabla-verdad }

**Regla corta** de la disyunción: es F exactamente cuando las dos partes son F; basta una verdad para que sea V.

| $p$ | $q$ | $p \oplus q$ |
|:---:|:---:|:---:|
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | F |
{: .tabla-verdad }

**Regla corta** de la disyunción exclusiva: es V exactamente cuando los valores son diferentes.

La negación se aplica solo a lo que tiene inmediatamente a su derecha: $\neg p \land q$ es $(\neg p) \land q$. Para negar toda la conjunción se escribe $\neg (p \land q)$.

**Ejemplo resuelto (cálculo) — la negación de una negación.** Sea $L$: «hoy es lunes», en un día que es martes ($L = F$). Traduzca y evalúe «No es cierto que hoy es lunes» y «No es cierto que hoy no es lunes».

- «No es cierto que hoy es lunes» es $\neg L = \neg F = V$.
- «No es cierto que hoy no es lunes» es $\neg (\neg L) = \neg V = F$: dice lo mismo que «hoy es lunes». Negar dos veces devuelve el valor de $L$.

**Ejemplo resuelto (cálculo) — conjunciones con valores conocidos.** Sean $P$: «Zidane jugó en el Real Madrid» (V), $Q$: «Zidane es francés» (V) y $R$: «Zidane es colombiano» (F).

- «Zidane jugó en el Real Madrid y es francés»: $P \land Q = V \land V = V$.
- «Zidane jugó en el Real Madrid y es colombiano»: $P \land R = V \land F = F$. Basta una parte falsa.
- ¿Qué habría que cambiar para que la segunda fuera verdadera? Negar la parte falsa: $P \land \neg R$, «… y no es colombiano». Primero $\neg R = V$; luego $V \land V = V$.

**Ejemplo resuelto (modelado) — «o» frente a «o…, pero no ambos».** Sean $e$: «Anselmo estudia» y $t$: «Anselmo trabaja». «Anselmo estudia o trabaja» se traduce $e \lor t$, y solo es falsa si Anselmo no estudia ni trabaja. «Me gusta el pan o la torta, pero no ambos» se traduce $P \oplus T$, con $P$: «me gusta el pan» y $T$: «me gusta la torta». Las dos fórmulas difieren en un solo caso: cuando las dos partes son verdaderas. Si Anselmo estudia y trabaja, $e \lor t = V \lor V = V$: la frase es verdadera. Si me gustan los dos, $P \oplus T = V \oplus V = F$: la frase es falsa, porque dijo «pero no ambos». Ese caso es el testigo de que no son el mismo operador.

> **Error común — negar con un contrario.** Con $B$: «Batman es un villano» (F), su negación no es «Batman es un héroe», sino «Batman no es un villano». Un personaje que no es héroe ni villano lo muestra: para él, «es un villano» y «es un héroe» son falsas las dos, y la negación de una proposición falsa tiene que ser verdadera. «Héroe» es un contrario de «villano»: no pueden ser verdaderas a la vez, pero sí falsas a la vez.
{: .warning }

> **Duda frecuente — ¿«el número es par o impar» se traduce con $\lor$ o con $\oplus$?** Las dos traducciones son correctas. Un entero no puede ser par e impar a la vez, así que el único caso en que $\lor$ y $\oplus$ difieren, las dos partes verdaderas, no ocurre: en todos los casos posibles dan el mismo valor. Como regla de traducción, el curso escribe $\oplus$ cuando la frase dice «pero no ambos» o «exactamente uno», y $\lor$ en los demás casos.
{: .note }

**Su turno.** (a) Sea $h$ una proposición verdadera («hace calor») y $s$ una falsa («el día está soleado»). Determine $\neg h \land s$ y $\neg h \land \neg s$. (b) Sean $p = V$ y $q = F$. Evalúe $\neg p \lor q$ y $p \oplus \neg q$.

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) Primero las negaciones: $\neg h = F$ y $\neg s = V$. Luego $\neg h \land s = F \land F = F$ y $\neg h \land \neg s = F \land V = F$. Las dos son falsas, porque en las dos la primera parte, $\neg h$, es falsa.

(b) $\neg p \lor q = F \lor F = F$. $\;\; p \oplus \neg q = V \oplus V = F$.

</details>

---

# Parte III — Condicional y bicondicional

*Lectura: unos 6 minutos.*

Las reglas de una nave, como las de un programa, se escriben casi siempre con «si»: «si el fallo es confirmado, se notifica a Tierra». Falta saber qué afirma una regla así cuando la condición no se cumple, y en qué se diferencia de «si y solo si».

> **Condicional y bicondicional.**
>
> - El **condicional** (o implicación) $p \rightarrow q$ («si $p$, entonces $q$») es falso solo cuando $p$ es verdadera y $q$ es falsa. $p$ es el **antecedente** y $q$ el **consecuente**. Según el contexto, también se habla de Hipótesis $\rightarrow$ Tesis (en demostraciones) o de Premisa $\rightarrow$ Conclusión (en argumentos).
> - El **bicondicional** $p \leftrightarrow q$ («$p$ si y solo si $q$») es verdadero cuando $p$ y $q$ tienen el mismo valor de verdad.
{: .important }

| $p$ | $q$ | $p \rightarrow q$ |
|:---:|:---:|:---:|
| F | F | V |
| F | V | V |
| V | F | **F** |
| V | V | V |
{: .tabla-verdad }

| $p$ | $q$ | $p \leftrightarrow q$ |
|:---:|:---:|:---:|
| F | F | V |
| F | V | F |
| V | F | F |
| V | V | V |
{: .tabla-verdad }

> **Regla de oro del condicional.** El condicional es falso exactamente cuando el antecedente es verdadero y el consecuente es falso ($V \rightarrow F = F$). En cualquier otro caso es verdadero, incluso cuando el antecedente es falso.
>
> **Dicho en palabras**: una implicación es verdadera exactamente cuando el antecedente es falso o el consecuente es verdadero.
{: .important }

**Ejemplo resuelto (modelado) — la guerra.** Traduzca «Si la guerra termina, entonces viviremos mejor» y evalúela en dos escenarios.

Con $G$: «la guerra termina» y $M$: «viviremos mejor», la frase es $G \rightarrow M$.

- La guerra termina ($G = V$) y no vivimos mejor ($M = F$): $G \rightarrow M = V \rightarrow F = F$. La promesa se incumplió.
- La guerra no termina ($G = F$) y no vivimos mejor ($M = F$): $G \rightarrow M = F \rightarrow F = V$. Nunca se activó la condición que haría exigible la promesa, así que no se incumplió.

**Ejemplo resuelto (cálculo) — con números y con el sol.** Sean $P$: «$7 > 10$» (F), $Q$: «$-8 > -16$» (V), $S$: «el sol es amarillo» (V) y $M$: «$10 > 9$» (V).

- «$7 > 10$ si y solo si $-8 > -16$»: $P \leftrightarrow Q = F \leftrightarrow V = F$.
- «El sol es amarillo si y solo si $10 > 9$»: $S \leftrightarrow M = V \leftrightarrow V = V$. El bicondicional compara valores de verdad: no hace falta que las dos partes hablen de lo mismo.
- «Si $7 > 10$, entonces $-8 > -16$»: $P \rightarrow Q = F \rightarrow V = V$. Y «Si $-8 > -16$, entonces $7 > 10$»: $Q \rightarrow P = V \rightarrow F = F$. Invertir un condicional cambia lo que afirma.

> **Error común — leer el condicional al revés o como una causa.** El **recíproco** de $p \rightarrow q$ es $q \rightarrow p$, el condicional con antecedente y consecuente intercambiados. Tres formas del mismo error:
>
> 1. Tomar $p \rightarrow q$ por su recíproco. «Si $7 > 10$, entonces $-8 > -16$» es verdadera, y su recíproco es falso.
> 2. Traducir «$p$ solo si $q$» como $q \rightarrow p$. «Solo si» presenta el consecuente: lo necesario.
> 3. Leer $p \rightarrow q$ como «$p$ causa $q$». Con $p$: «llueve» y $q$: «la calle está mojada», $p \rightarrow q$ no dice que la lluvia moje la calle: solo compara valores de verdad. Si no llovió y la calle está mojada por un carro tanque, $p \rightarrow q = F \rightarrow V = V$, y su recíproco, «si la calle está mojada, entonces llovió», da $V \rightarrow F = F$.
{: .warning }

> **Error común — traducir «como» por $\rightarrow$.** «Como Jacob le dio un plato de cabrito a su padre, obtuvo la bendición» afirma las dos cosas. Con $L$: «Jacob le dio un plato de cabrito a su padre» y $B$: «Jacob obtuvo la bendición», si ninguna fuera cierta ($L = F$, $B = F$), la frase sería falsa: $L \land B = F \land F = F$. Pero $L \rightarrow B = F \rightarrow F = V$: el condicional diría que la frase es verdadera. Se escribe $L \land B$.
{: .warning }

> **Duda frecuente — ¿por qué $p \rightarrow q$ es verdadero si el antecedente es falso?** Porque el contrato solo obliga cuando se cumple la condición. «Si hay una falla, se envía un aviso» no se incumple cuando no hay falla, se envíe o no un aviso. Lo único que la incumple es una falla sin aviso: $V \rightarrow F$.
{: .note }

> **Duda frecuente — ¿el bicondicional es lo mismo que la equivalencia?** No. $p \leftrightarrow q$ es una proposición compuesta: con unos valores es verdadera y con otros, falsa. La equivalencia, que se define en [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}), compara dos fórmulas y dice que tienen el mismo valor en todas las combinaciones. Que $p \leftrightarrow q$ sea verdadera con $p = F$, $q = F$ no dice nada de las otras combinaciones. Por eso, en esta lección un valor se escribe «$V \land F = F$», nunca con el signo de equivalencia. La tabla de [Notación del curso]({{ '/resources/notacion/' | relative_url }}) separa los dos signos.
{: .note }

**Su turno.** (a) Sean $p=F$, $q=V$, $r=F$. Evalúe $(p \rightarrow q) \leftrightarrow r$. (b) La regla es «Un estudiante se gradúa solo si aprueba el trabajo de grado». Tradúzcala. La regla se cumple y Eva se graduó: ¿aprobó el trabajo de grado? La regla se cumple y Luis aprobó el trabajo de grado: ¿se graduó?

<details markdown="1">
<summary>Ver la respuesta</summary>

(a) $p \rightarrow q = F \rightarrow V = V$. $\;\; V \leftrightarrow r = V \leftrightarrow F = F$.

(b) Con $g$: «el estudiante se gradúa» y $t$: «aprueba el trabajo de grado», la regla es $g \rightarrow t$. Eva: sí. Con $g = V$, la regla es $V \rightarrow t$, que solo es verdadera con $t = V$. Luis: no se puede saber. Con $t = V$, la regla es $g \rightarrow V$, que es verdadera con $g = V$ y con $g = F$: aprobar el trabajo de grado es necesario, pero la regla no dice que baste.

</details>

---

# Parte IV — Jerarquía, evaluación y deducción

*Lectura: unos 6 minutos.*

En aritmética, $2 \cdot 3 + 5$ vale $6 + 5 = 11$, porque se multiplica antes de sumar; con paréntesis, $2 \cdot (3 + 5) = 2 \cdot 8 = 16$. Y $2 + 3 + 5$ se resuelve de izquierda a derecha: $(2 + 3) + 5$. Una fórmula lógica sin todos sus paréntesis necesita una convención igual.

> **Jerarquía y asociatividad.** La **jerarquía** es el orden en que se aplican los operadores cuando faltan paréntesis: primero $\neg$, luego $\land$, $\lor$, $\oplus$, $\rightarrow$ y, de último, $\leftrightarrow$. La **asociatividad** dice cómo se agrupa una cadena del mismo operador: $\land$, $\lor$ y $\oplus$ se agrupan de izquierda a derecha; $\rightarrow$ y $\leftrightarrow$, de derecha a izquierda. Es la convención de este curso, y los paréntesis siempre mandan sobre ella.
{: .important }

| Prioridad | Operador | Ejemplo |
|:---|:---|:---|
| 1 (la más alta) | $\neg$ (unitario) | $\neg p \land q$ se agrupa como $(\neg p) \land q$ |
| 2 | $\land$, de izquierda a derecha | $p \land q \land r$ se agrupa como $(p \land q) \land r$ |
| 3 | $\lor$, de izquierda a derecha | $p \lor q \lor r$ se agrupa como $(p \lor q) \lor r$ |
| 4 | $\oplus$, de izquierda a derecha | $p \oplus q \oplus r$ se agrupa como $(p \oplus q) \oplus r$ |
| 5 | $\rightarrow$, de derecha a izquierda | $p \rightarrow q \rightarrow r$ se agrupa como $p \rightarrow (q \rightarrow r)$ |
| 6 (la más baja) | $\leftrightarrow$, de derecha a izquierda | $p \leftrightarrow q \leftrightarrow r$ se agrupa como $p \leftrightarrow (q \leftrightarrow r)$ |

Rosen ordena $\neg$, $\land$, $\lor$, $\rightarrow$ y $\leftrightarrow$ como este curso, pero no ubica $\oplus$ ni fija la asociatividad, y recomienda escribir los paréntesis: si una fórmula va a salir del curso, escríbalos. Agrupar una cadena a la izquierda o a la derecha da el mismo valor con $\land$, $\lor$, $\oplus$ y $\leftrightarrow$; con $\rightarrow$ no (primer Error común de esta Parte).

> **Estrategia — Evaluar una expresión.**
>
> 1. Ponga los paréntesis que dicta la jerarquía.
> 2. Sustituya cada variable por su valor.
> 3. Resuelva primero las negaciones.
> 4. Continúe de adentro hacia afuera, hasta el conector principal.
{: .tip }

Por ejemplo, con $p=V$, $q=F$, $r=V$, la fórmula $\neg p \lor q \rightarrow r$ se agrupa como $(\neg p \lor q) \rightarrow r$: $\neg p = F$; $F \lor F = F$; $F \rightarrow V = V$.

**Ejemplo resuelto (cálculo) — los paréntesis cambian el valor.** Determine el valor de $(p \lor q) \land \neg(p \land q)$ con $p=V, q=V$ y con $p=V, q=F$, y compárelo con el de la misma fórmula sin los primeros paréntesis.

**Caso 1: $p = V$, $q = V$.**

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | $p \lor q = V \lor V = V$ | Paréntesis izquierdo; basta una V |
| 2 | $p \land q = V \land V = V$ | Paréntesis de la derecha |
| 3 | $\neg(p \land q) = \neg V = F$ | Negación |
| 4 | $V \land F = F$ | Conector principal, $\land$ |
| 5 | La fórmula vale **F** | Las dos partes son V: «pero no ambos» |

**Caso 2: $p = V$, $q = F$.** Mismo procedimiento: $p \lor q = V$; $\neg (p \land q) = \neg F = V$; $V \land V = \mathbf{V}$.

**Sin los primeros paréntesis**, $p \lor q \land \neg(p \land q)$ se agrupa como $p \lor \big(q \land \neg(p \land q)\big)$, porque $\land$ va antes que $\lor$. En el caso 1 da $V \lor (V \land F) = V \lor F = V$: otro valor. La fórmula del ejemplo dice «$p$ o $q$, pero no ambos»; quitarle los paréntesis la convierte en otra.

> **Error común — agrupar el condicional de izquierda a derecha.** Con $p = F$ y $r = F$, y cualquier valor de $q$: $p \rightarrow (q \rightarrow r) = F \rightarrow (q \rightarrow F) = V$, porque el antecedente es falso; en cambio, $(p \rightarrow q) \rightarrow r = V \rightarrow F = F$. Una cadena de $\rightarrow$ se agrupa de derecha a izquierda. Tampoco se lee la fórmula de izquierda a derecha sin mirar la jerarquía: en $p \lor q \land r$, la $\land$ va primero aunque esté a la derecha.
{: .warning }

**Su turno.** Agregue los paréntesis que dicta la jerarquía a $p \lor q \land \neg r \rightarrow s$.

<details markdown="1">
<summary>Ver la respuesta</summary>

Primero $\neg r$; luego $\land$: $q \land \neg r$; luego $\lor$: $p \lor (q \land \neg r)$; luego $\rightarrow$, el conector principal: $\big(p \lor (q \land \neg r)\big) \rightarrow s$. La Figura 2 muestra esa agrupación como un árbol.

![Árbol de agrupación de p o q y no r implica s. La raíz es el condicional, marcado 4, el conector principal. Su rama izquierda es la disyunción, marcada 3, con las ramas p y la conjunción, marcada 2; la conjunción tiene las ramas q y la negación, marcada 1, que se aplica a r. La rama derecha de la raíz es s.]({{ '/assets/images/lessons/mod1/clase1/f2-arbol-jerarquia.svg' | relative_url }})

*Figura 2. El árbol de la fórmula: se resuelve de las hojas a la raíz, en el orden ①, ②, ③, ④.*

</details>

Evaluar es ir de los valores de las variables al valor de la fórmula. Deducir es el camino inverso: se sabe el valor de la fórmula y se buscan los de las variables.

> **Estrategia — Deducir valores.**
>
> 1. Ponga los paréntesis que dicta la jerarquía y ubique el conector principal.
> 2. Traduzca el dato a lo que exige ese conector: un $\rightarrow$ falso exige antecedente V y consecuente F; un $\lor$ falso, las dos partes F; un $\land$ verdadero, las dos partes V.
> 3. Propague lo que obtuvo hacia adentro, parte por parte.
> 4. Para cada variable que no quedó fijada, pruebe los dos valores: si los dos cumplen todos los datos, queda **indeterminada**, y se muestra con dos testigos.
{: .tip }

**Ejemplo resuelto (justificación) — deducir con un valor indeterminado.** Sean $P, Q, R$ proposiciones. (a) Si $R \lor P$ y $Q \land P$ son falsas, y $P$ es falsa, ¿qué puede afirmarse de $Q$ y $R$? (b) Si $(Q \rightarrow R) \rightarrow [P \land Q \lor R]$ es falsa, ¿qué puede afirmarse de $P$, $Q$ y $R$?

**(a)** Con $P = F$, $R \lor P = R \lor F$, que vale lo mismo que $R$. Como debe ser falsa, $\mathbf{R=F}$. En cambio, $Q \land P = Q \land F = F$ sin importar el valor de $Q$: una F hace falsa la conjunción, y este dato no aporta información. Conclusión: $R=F$; **el valor de $Q$ queda indeterminado.** Testigos: $(P, Q, R) = (F, V, F)$ y $(F, F, F)$ hacen falsas las tres proposiciones.

**(b)** El conector principal es el $\rightarrow$ de afuera, y un condicional es falso solo si $Q \rightarrow R = V$ y $(P \land Q) \lor R = F$.

| Paso | Afirmación | Razón |
|:---|:---|:---|
| 1 | $R = F$ y $P \land Q = F$ | Un $\lor$ falso tiene sus dos partes F |
| 2 | $Q \rightarrow F = V$, así que $Q = F$ | Regla de oro: con $Q = V$ daría $V \rightarrow F = F$ |
| 3 | $P \land F = F$ con $P = V$ y con $P = F$ | Una F hace falsa la conjunción |
| 4 | $Q = F$, $R = F$; $P$ **queda indeterminada** | Testigos: $(V, F, F)$ y $(F, F, F)$ |

**Antes de continuar, pregúntese**: sin los paréntesis, la fórmula $Q \rightarrow R \rightarrow P \land Q \lor R$ se agrupa como $Q \rightarrow \big(R \rightarrow ((P \land Q) \lor R)\big)$. ¿Puede ser falsa?

<details markdown="1">
<summary>Ver respuesta</summary>

No. Para que fuera falsa, $Q$ tendría que ser V y $R \rightarrow ((P \land Q) \lor R)$, F; eso exige $R = V$ y $(P \land Q) \lor R = F$. Pero con $R = V$, $(P \land Q) \lor R = V$: es imposible. La fórmula es verdadera con cualquier valor de $P$, $Q$ y $R$. Para afirmarlo no basta probar un caso: evaluar un caso solo muestra que la fórmula *puede* ser verdadera; hay que mostrar que **ninguna** combinación la hace falsa, como se hizo aquí.

</details>

> **Error común — deducir de más.** Si los datos se cumplen con $Q = V$ y con $Q = F$, $Q$ queda indeterminado: no es falsa porque «nada obligó a que fuera verdadera». Antes de dar un valor, compruebe el otro: si también cumple todos los datos, la respuesta es «no se puede saber», con sus dos testigos.
{: .warning }

**Problema guiado.** Complete los pasos que faltan. Sean $p=V$, $q=F$. Evalúe $(p \lor q) \rightarrow \neg p$.

**Paso 1 — Resolver el lado izquierdo del condicional.** $p \lor q = V \lor F = V$.

**Paso 2 — Resolver el lado derecho.** $\neg p = \square$.

**Paso 3 — Resolver el condicional completo.** $(p \lor q) \rightarrow \neg p = V \rightarrow \square = \square$.

<details markdown="1">
<summary>Ver la respuesta</summary>

$\neg p = F$, y $V \rightarrow F = \mathbf{F}$: antecedente verdadero y consecuente falso.

</details>

---

# 🗂️ Expediente El Incidente del Discovery One — Fase 1

*Se retoma el caso planteado al inicio de la lección, aplicando los conceptos de las Partes II a IV.*

**Datos disponibles**:
- $H$: «HAL reporta un fallo en la unidad AE-35» (dato del caso: $H=V$, HAL efectivamente emitió este reporte).
- $D$: «La inspección física detecta un fallo real en la unidad» (dato del caso: $D=F$, Bowman no encontró ningún fallo).

**Pieza 1 — Negación**. La inspección de Bowman establece que $D$ es falsa. Aplicando negación, $\neg D$ = «la inspección no detecta ningún fallo» es verdadera ($\neg D = V$).

**Pieza 2 — Conjunción**. Suponga que el protocolo de la misión establece: *«El fallo se declara confirmado exactamente cuando HAL lo reporta y la inspección lo detecta»*, es decir, $C = H \land D$. Así, $C$ es el **fallo confirmado por el protocolo**. Evaluando: $C = V \land F = \mathbf{F}$. Según el protocolo, el fallo **no** queda confirmado.

**Pieza 3 — Condicional**. Suponga además la regla de seguridad: *«Si el fallo es confirmado, entonces se notifica a Tierra con prioridad alta»*, es decir, $C \rightarrow N$. Dado que $C = F$ (Pieza 2), el condicional $C \rightarrow N$ es verdadero sin importar el valor de $N$, por la regla de oro del condicional (antecedente falso, condicional verdadero). La regla de seguridad no fue violada, independientemente de si la notificación se envió o no.

**Pieza 4 — Expresión compuesta y jerarquía**. Se define la condición de anomalía como $A = H \land \neg D \land \neg C$ (HAL reporta el fallo, la inspección no lo detecta, y el fallo no está confirmado por el protocolo). Evaluando con los datos disponibles: $A = V \land V \land \neg F = V \land V \land V = \mathbf{V}$.

La condición de anomalía se cumple: HAL reporta un fallo que la inspección no detecta ($H = V$, $D = F$). A esa situación la llamamos aquí *discrepancia*. El caso contrario, una falla que la inspección detecta y HAL no reporta ($H = F$, $D = V$), también es un desacuerdo, pero $A$ no lo marca: allí $A = F$.

Pero esto deja una pregunta sin responder: **¿qué tan robusto es este resultado?** La condición $A$ se evaluó únicamente **para el caso observado**. Axiomas y jerarquía permiten evaluar la expresión con una asignación de valores a la vez. Para saber qué ocurre si $H$ o $D$ toman otros valores (si en otro momento de la misión HAL *no* hubiera reportado el fallo, o si la inspección *sí* lo hubiera detectado) habría que repetir la evaluación con cada combinación, y falta una manera sistemática de hacerlo sin omitir ninguna.

> **Conexión con computación — la anomalía en Python.** En Python, la conjunción se escribe `and`, la disyunción `or` y la negación `not`. El condicional no existe como operador: $C \rightarrow N$ se escribe `(not C) or N`. El código evalúa las Piezas 2 a 4 y comprueba la Pieza 3 con los dos valores de $N$.
>
> ```python
> # H: HAL reporta el fallo
> # D: la inspeccion lo detecta
> H, D = True, False
> C = H and D               # fallo confirmado
> A = H and not D and not C
> assert C == False
> assert A == True          # hay discrepancia
>
> # Pieza 3: C -> N se escribe (not C) or N
> for N in (True, False):
>     assert ((not C) or N) == True
>
> # ^ es la exclusiva; Python la aplica
> # antes que not, and y or
> p, q, r = True, True, True
> assert (p or q ^ r) == True    # p or (q ^ r)
> assert ((p or q) ^ r) == False
> ```
>
> Cuidado con `^`: `p or q ^ r` es `p or (q ^ r)`, al revés que la convención del curso, que agrupa $p \lor q \oplus r$ como $(p \lor q) \oplus r$; con estos valores, las dos lecturas dan resultados distintos. Tampoco `p == q == r` es una cadena de $\leftrightarrow$: Python la lee como `p == q and q == r`. Con `^` y `==`, escriba los paréntesis.
{: .tip }

**Cierre parcial**: por ahora, se puede afirmar que el caso puntual reportado sí constituye, formalmente, una anomalía. Queda pendiente el análisis exhaustivo: la herramienta para resolverlo, las **tablas de verdad**, es el tema de la lección siguiente, [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}), donde se retoma este mismo caso hasta llegar a un veredicto.

---

## Resumen de bolsillo

| Concepto | Cuándo se usa | Criterio o fórmula |
|:---|:---|:---|
| Proposición | Enunciado declarativo con un solo valor | Verdadera o falsa, nunca las dos; una pregunta, una paradoja o un enunciado abierto no lo es |
| Traducción | De una frase a una fórmula | Identificar conectores, definir variables y ensamblar la fórmula |
| Negación | «no», «no es cierto que» | $\neg p$ es V exactamente cuando $p$ es F |
| Conjunción | «y», «pero», «aunque», «como» | $p \land q$ es V exactamente cuando las dos son V |
| Disyunción | «o»; incluye el caso en que las dos son V | $p \lor q$ es F exactamente cuando las dos son F |
| Disyunción exclusiva | «o…, pero no ambos» | $p \oplus q$ es V exactamente cuando los valores difieren |
| Condicional | «si $p$, entonces $q$», «$q$ si $p$», «$p$ solo si $q$» | $p \rightarrow q$ es F exactamente cuando $p = V$ y $q = F$ |
| Bicondicional | «si y solo si» | $p \leftrightarrow q$ es V exactamente cuando $p$ y $q$ tienen el mismo valor |
| Jerarquía | Fórmulas sin todos sus paréntesis | $\neg$, $\land$, $\lor$, $\oplus$, $\rightarrow$, $\leftrightarrow$; los tres primeros binarios, de izquierda a derecha; $\rightarrow$ y $\leftrightarrow$, de derecha a izquierda |
| Deducción | Hallar valores a partir de datos | Si los dos valores cumplen los datos, la variable queda indeterminada |

## Ejercicios propuestos

Los ejercicios van agrupados por la Parte que practican, y cada uno dice si pide un cálculo, una justificación o un modelado; los marcados «reto» son más exigentes. La autoevaluación de esta lección está en [Autoevaluación 01 - 1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1_autoevaluacion/' | relative_url }}).

**Parte I — Proposición, lenguaje formal y traducción**

**P1.** *(justificación)* Diga si cada enunciado es una proposición simple, una compuesta o no es proposición, y justifique: (a) «12 es divisible entre 3 y entre 4.» (b) «Las rectas $r$ y $s$ son paralelas.» (c) «$y - 3 > 0$.» (d) «No es cierto que 9 sea primo.»

**P2.** *(modelado)* Traduzca con su diccionario: «El motor se apaga si la temperatura supera los 90 grados.»

**P3.** *(modelado)* Traduzca con su diccionario: «No es cierto que el escudo esté activo y la energía esté baja.»

**P4.** *(modelado)* Traduzca con su diccionario: «El piloto automático se activa si y solo si no hay entrada manual.»

Resuélvalos con lápiz y papel antes de abrir.

<details markdown="1">
<summary>Solucionario de la Parte I</summary>

**P1.** (a) Compuesta: «12 es divisible entre 3» y «12 es divisible entre 4»; la «y» se reparte. (b) Simple: ser paralelas es una relación entre las dos rectas. (c) No es proposición: es un enunciado abierto, su valor depende de $y$. (d) Compuesta: se forma con «9 es primo» y el «no».

**P2.** $t \rightarrow m$, con $t$: «la temperatura supera los 90 grados» y $m$: «el motor se apaga».

**P3.** $\neg(e \land b)$, con $e$: «el escudo está activo» y $b$: «la energía está baja».

**P4.** $a \leftrightarrow \neg m$, con $a$: «el piloto automático se activa» y $m$: «hay entrada manual».

</details>

**Parte II — Negación, conjunción y disyunciones**

**P5.** *(cálculo)* Sean $p=V, q=F, r=V$. Evalúe $(p\land q)\lor\neg r$.

**P6.** *(justificación)* Alguien propone «El pedido está rechazado» como la negación de «El pedido está aprobado». ¿Es correcta? Si no, dé un caso que lo muestre y escriba la negación.

<details markdown="1">
<summary>Solucionario de la Parte II</summary>

**P5.** $(V\land F)\lor\neg V = F\lor F = \mathbf{F}$.

**P6.** No es correcta. Un pedido pendiente no está aprobado ni rechazado: para él, las dos proposiciones son falsas, y la negación de una proposición falsa tiene que ser verdadera. La negación es «El pedido no está aprobado».

</details>

**Parte III — Condicional y bicondicional**

**P7.** *(cálculo)* Sean $p=F, q=V, r=F$. Evalúe $p\rightarrow(q\leftrightarrow r)$.

**P8.** *(justificación)* La regla «La cuenta se bloquea si hay tres intentos fallidos» se cumple, y la cuenta de Eva está bloqueada. ¿Se puede concluir que hubo tres intentos fallidos? Justifique con los valores.

<details markdown="1">
<summary>Solucionario de la Parte III</summary>

**P7.** $F \rightarrow (V\leftrightarrow F) = F\rightarrow F = \mathbf{V}$.

**P8.** No. Con $t$: «hay tres intentos fallidos» y $b$: «la cuenta se bloquea», la regla es $t \rightarrow b$. Con $b = V$, $t \rightarrow V$ es verdadera con $t = V$ y con $t = F$: la cuenta pudo bloquearse por otra razón. Concluir $t$ sería leer el condicional al revés, como $b \rightarrow t$.

</details>

**Parte IV — Jerarquía, evaluación y deducción**

**P9.** *(cálculo)* Ponga los paréntesis que dicta la jerarquía y evalúe: (a) $\neg A \lor B \land C \rightarrow A$, con $A=V, B=V, C=F$; (b) $p \rightarrow q \rightarrow r$, con $p = F$, $q = V$, $r = F$.

**P10.** *(modelado)* «El acceso a la sala de máquinas se concede si el usuario es un oficial autorizado, o si hay una emergencia declarada y el usuario tiene entrenamiento básico.» Formalice la regla ($o$: es oficial autorizado; $e$: hay emergencia declarada; $t$: tiene entrenamiento básico; $a$: se concede el acceso). Suponga que la regla se cumple y evalúe el caso: el usuario no es oficial, sí hay emergencia declarada y no tiene entrenamiento básico. ¿Se concede el acceso?

**P11.** *(modelado)* «El sistema entra en modo seguro si y solo si detecta una falla crítica y no está en modo de mantenimiento.» Formalice la regla ($s$: entra en modo seguro; $f$: detecta falla crítica; $m$: está en modo de mantenimiento). Suponga que la regla se cumple y evalúe el caso: sí detecta falla crítica y sí está en modo de mantenimiento. ¿Entra en modo seguro?

**P12.** *(justificación)* Se sabe que $(Q \rightarrow R) \rightarrow P \lor Q \lor R$ es falsa. Halle $P$, $Q$ y $R$, y diga si alguno queda indeterminado.

**P13.** *(modelado · reto)* Un cliente pide: «Un usuario puede aprobar un pedido si es administrador o supervisor y el pedido no supera el tope». Con $a$: «es administrador», $s$: «es supervisor» y $t$: «el pedido supera el tope», escriba con paréntesis las dos lecturas de la condición y dé un caso en que den valores distintos.

<details markdown="1">
<summary>Solucionario de la Parte IV</summary>

**P9.** (a) $(\neg A \lor (B\land C))\rightarrow A$: $\neg A=F$; $B\land C = V\land F=F$; $F\lor F=F$; $F\rightarrow V = \mathbf{V}$. (b) $p \rightarrow (q \rightarrow r) = F \rightarrow (V \rightarrow F) = \mathbf{V}$, porque el antecedente es falso.

**P10.** La regla es $(o \lor (e\land t)) \rightarrow a$. Con $o=F, e=V, t=F$, la condición vale $F\lor(V\land F) = F\lor F = F$, y $F \rightarrow a$ es verdadera con $a = V$ y con $a = F$. **No se puede saber**: con «si», la regla no dice qué pasa cuando la condición falla. Testigos: la regla se cumple tanto si se concede el acceso como si no.

**P11.** La regla es $s \leftrightarrow (f \land \neg m)$. Con $f=V, m=V$, la condición vale $V\land\neg V = V\land F = F$, y $s \leftrightarrow F$ solo es verdadera con $s = F$. **No entra en modo seguro.**

**P12.** Por la jerarquía, la fórmula es $(Q \rightarrow R) \rightarrow (P \lor Q \lor R)$. Para que sea falsa, $Q \rightarrow R = V$ y $P \lor Q \lor R = F$. La disyunción es falsa solo si las tres son falsas: $P = Q = R = F$. Comprobación: $Q \rightarrow R = F \rightarrow F = V$. Ninguna queda indeterminada: la solución es única.

**P13.** Si el conector principal es el «o»: $a \lor (s \land \neg t)$; si es la «y»: $(a \lor s) \land \neg t$. Con un administrador que no es supervisor y un pedido que supera el tope ($a = V$, $s = F$, $t = V$), la primera da $V \lor (F \land F) = V$ y la segunda, $(V \lor F) \land F = F$. La lógica no dice cuál quiso el cliente: eso se le pregunta.

</details>

**Anote su duda para la clase:** ¿en cuál de los tres pasos de la traducción se le complicó el ejemplo del pianista, y por qué?

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. §1.1, «Propositional Logic»: proposiciones, operadores, condicional y bicondicional (con sus lecturas, entre ellas *«p only if q»*) y la tabla de prioridad de §1.1.5, sin $\oplus$. Los ejercicios de la sección incluyen la paradoja del mentiroso.
- MIT OpenCourseWare. *6.042J Mathematics for Computer Science*: [ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/). En inglés.
- Stanford CS103. *Mathematical Foundations of Computing*, lección 3, «Propositional Logic»: [web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03](https://web.stanford.edu/class/archive/cs/cs103/cs103.1234/lectures/03/). En inglés.
- Universidad EAFIT. *Lógica proposicional* (documento en español): [repository.eafit.edu.co](https://repository.eafit.edu.co/server/api/core/bitstreams/80f3bcca-f425-4529-befa-f3942c57f902/content).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
