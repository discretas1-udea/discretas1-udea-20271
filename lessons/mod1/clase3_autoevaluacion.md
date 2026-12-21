---
layout: default
title: Autoevaluación 03 - 1.3 Equivalencia lógica y variantes del condicional
parent: 1.3 Equivalencia lógica y variantes del condicional
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Equivalencia lógica y variantes del condicional
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional
{: .no_toc }

*Complemento de práctica de: [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }})*

Todas las tablas van en la convención del curso: 1 para Verdadero, 0 para Falso, y las filas en orden binario ascendente (00, 01, 10, 11). Cada ítem tiene un espacio para que escriba su intento completo **antes** de revelar la respuesta, y una escala de confianza. No omita ese paso: es la parte que realmente entrena la memoria, no un adorno.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) Según la definición de equivalencia lógica, ¿qué debe cumplir la proposición $p \leftrightarrow q$ para poder afirmar que $p \equiv q$?
- (b) Para comprobar $p \equiv q$ con una tabla de verdad, ¿qué columnas deben coincidir fila por fila?
- (c) Un compañero escribe «con $p$ falsa, $p \equiv 0$». ¿Qué signo corresponde y por qué?
- (d) Dado el condicional «Si el archivo está corrupto, entonces la descarga falla» ($c \rightarrow f$), escriba únicamente su recíproco.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Debe ser una tautología: verdadera para toda combinación de valores de las variables que aparecen en $p$ y en $q$.

(b) Las columnas de las dos fórmulas, $p$ y $q$. Las columnas de las variables son las mismas en las dos fórmulas y no dicen nada.

(c) $p = 0$. Un valor se escribe con $=$; $\equiv$ relaciona dos fórmulas y afirma que coinciden en todas las filas.

(d) $f \rightarrow c$: «Si la descarga falla, entonces el archivo está corrupto».

*Si falló (a), (b) o (c): 1.3, Parte I. Si falló (d): 1.3, Parte III.*

</details>

---

## Serie 1 — Repeticiones básicas

*Demostrar equivalencias y construir variantes.*

**Ítem 2**

- (a) Demuestre con la Estrategia (columna ③ $=$ ① $\leftrightarrow$ ②) que $\neg(p \lor \neg q) \equiv \neg p \land q$.
- (b) Traduzca «No es cierto que el pedido esté completo y haya sido pagado» y reescríbalo sin la negación externa.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) En las filas 00, 01, 10 y 11: ① $= \neg(p \lor \neg q)$ vale 0, 1, 0, 0; ② $= \neg p \land q$ vale 0, 1, 0, 0, y ③ vale 1, 1, 1, 1. Son equivalentes.

(b) Con $c$: «el pedido está completo» y $g$: «ha sido pagado», $\neg(c \land g)$. Por la primera ley de De Morgan, $\neg c \lor \neg g$.

*Si falló (a): 1.3, Parte I (la Estrategia). Si falló (b): 1.3, Parte II.*

</details>

**Ítem 3**

- (a) Dado «Si el motor arranca, entonces la batería está cargada» ($m \rightarrow b$), escriba el recíproco, el inverso y el contrarrecíproco, e indique cuál es lógicamente equivalente al original.
- (b) Con $t$: «el termostato detecta temperatura alta» y $r$: «se activa el ventilador», traduzca $\neg t \rightarrow \neg r$ y diga qué variante es de $t \rightarrow r$ y si es equivalente al original.
- (c) Dé una fila que muestre que $\neg t \rightarrow \neg r$ y $t \rightarrow r$ no son equivalentes.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Recíproco: $b \rightarrow m$. Inverso: $\neg m \rightarrow \neg b$. Contrarrecíproco: $\neg b \rightarrow \neg m$. El equivalente al original es el **contrarrecíproco**.

(b) «Si el termostato no detecta temperatura alta, entonces el ventilador no se activa.» Es el **inverso** de $t \rightarrow r$, y no es equivalente al original (equivale al recíproco).

(c) $t = 0$, $r = 1$: $t \rightarrow r = 1$ y $\neg t \rightarrow \neg r = 1 \rightarrow 0 = 0$. También sirve $t = 1$, $r = 0$.

*Si falló: 1.3, Parte III.*

</details>

---

## Serie 2 — Aplicación combinada

*Refutar con una fila, clasificar condiciones y traducir.*

**Ítem 4**

- (a) Un compañero escribe $\neg(a \lor b) \equiv \neg a \lor \neg b$. Refútelo con una fila testigo y escriba la equivalencia correcta.
- (b) Otro afirma: «$p \rightarrow q$ y $q \rightarrow p$ coinciden en las filas 00 y 11; luego son equivalentes». Explique el error con una fila.
- (c) Un resumen dice: «Contrarrecíproco: $\neg p \rightarrow \neg q \equiv \neg q \rightarrow \neg p$». ¿Es correcta? Justifique con una fila y escriba la equivalencia correcta.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con $a = 0$, $b = 1$: $\neg(a \lor b) = \neg 1 = 0$ y $\neg a \lor \neg b = 1 \lor 0 = 1$. Difieren: no son equivalentes (también difieren en $a = 1$, $b = 0$). Lo correcto, por la segunda ley de De Morgan: $\neg(a \lor b) \equiv \neg a \land \neg b$.

(b) Coincidir en algunas filas no basta: la equivalencia exige todas. Con $p = 0$, $q = 1$: $p \rightarrow q = 1$ y $q \rightarrow p = 0$.

(c) No. Con $p = 0$, $q = 1$: $\neg p \rightarrow \neg q = 1 \rightarrow 0 = 0$ y $\neg q \rightarrow \neg p = 0 \rightarrow 1 = 1$. La fórmula de la izquierda es el inverso, no el original. Lo correcto: $p \rightarrow q \equiv \neg q \rightarrow \neg p$.

*Si falló (a): 1.3, Parte II, la falsa distributiva. Si falló (b) o (c): 1.3, Parte III, y la Estrategia de la Parte I.*

</details>

**Ítem 5**

Clasifique cada condición como necesaria, suficiente o ambas, y justifique cada «no» con un caso; si el enunciado no lo determina, dígalo.

- (a) «Ser ciudadano es necesario para votar.»
- (b) «Tener más de 10 años de experiencia es suficiente para ser promovido a director.»
- (c) Con $p$: «el número es múltiplo de 15» y $q$: «el número es múltiplo de 3», ¿es $p$ suficiente para $q$? ¿Es necesaria?
- (d) «Para entrar al sistema, solo tienes que escribir la contraseña.» Clasifique «escribir la contraseña» respecto de «entrar al sistema».

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Necesaria, no suficiente: la frase permite el caso de un ciudadano que no vota porque no está inscrito o es menor de edad.

(b) Suficiente, no necesaria: la frase permite el caso de alguien con menos experiencia promovido por otra vía (por ejemplo, desempeño excepcional).

(c) Suficiente: no hay caso en contra, porque todo múltiplo de 15 es múltiplo de 3. No necesaria: el 6 es múltiplo de 3 y no de 15.

(d) Suficiente: «solo tienes que» quiere decir «basta con»; escribir la contraseña alcanza para entrar. Si es necesaria, el enunciado no lo determina: «tienes que» suena a requisito, pero la frase no dice si hay otra forma de entrar.

*Si falló: 1.3, Parte IV (la prueba del contraejemplo y su criterio). Si invirtió necesaria y suficiente: 1.3, Parte IV, la definición. Si falló (d): 1.3, Parte IV, la Duda frecuente sobre «solo» y el ejemplo «solo tienes que» de Más ejemplos resueltos.*

</details>

**Ítem 6**

- (a) «El préstamo se aprueba si el solicitante tiene historial crediticio limpio y garantía suficiente.» Traduzca y clasifique «tener historial limpio y garantía suficiente» respecto de «el préstamo se aprueba».
- (b) «El estudiante puede presentar el examen final solo si aprobó los talleres.» Traduzca, escriba el contrarrecíproco y diga qué es necesario para qué.
- (c) Aplique la receta de «a menos que» a «No podré terminar el proyecto a tiempo, a menos que trabaje el fin de semana», y escriba la disyunción equivalente.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con $h$: historial limpio, $g$: garantía suficiente y $a$: se aprueba, $(h \land g) \rightarrow a$. Suficiente, no necesaria: la frase permite una aprobación por otra vía, por ejemplo con un codeudor.

(b) Con $p$: presenta el examen final y $q$: aprobó los talleres, $p \rightarrow q$. Contrarrecíproco: $\neg q \rightarrow \neg p$, «si no aprobó los talleres, no puede presentar el examen final». Aprobar los talleres es necesario para presentar el examen.

(c) Con $p$: «termino el proyecto a tiempo» y $s$: «trabajo el fin de semana». Lo que sigue a «a menos que» es el consecuente, $s$; el resto negado, «termino a tiempo», es el antecedente: $p \rightarrow s$. Disyunción equivalente: $\neg p \lor s$.

*Si falló (a): 1.3, Parte IV. Si falló (b): 1.3, Parte IV (cómo se dice en español) y Parte III. Si falló (c): 1.3, Parte I, el ejemplo de «a menos que».*

</details>

---

## Serie 3 — Entrenamiento cruzado

*Mezcla esta lección con [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}) y [1.2 Tablas de verdad y clasificación de proposiciones]({{ '/lessons/mod1/clase2/' | relative_url }}).*

**Ítem 7**

Construya la tabla para decidir si $\neg(p \rightarrow q) \equiv p \land \neg q$, y clasifique la columna del bicondicional entre las dos como tautología, contradicción o contingencia.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

En las filas 00, 01, 10 y 11: ① $= \neg(p \rightarrow q)$ vale 0, 0, 1, 0; ② $= p \land \neg q$ vale 0, 0, 1, 0. La columna ① $\leftrightarrow$ ② vale 1, 1, 1, 1: es una **tautología**, así que $\neg(p \rightarrow q) \equiv p \land \neg q$.

*Si falló: 1.3, Parte I; la clasificación, 1.2, Parte IV.*

</details>

**Ítem 8**

- (a) Con la regla de oro del condicional (lección 1.1, Parte III), decida si «Si $2 + 2 = 5$, entonces hoy es lunes» es verdadera. Luego escriba su contrarrecíproco y verifique que tiene el mismo valor de verdad.
- (b) Si $(a \land b) \rightarrow \neg c$ es falsa, halle los valores de $a$, $b$ y $c$. ¿Qué papel le asigna la regla a $a \land b$ respecto de $\neg c$ (necesaria o suficiente)? ¿Qué es, para ese papel, el caso que halló?
- (c) Traduzca «El sistema falla si y solo si no es cierto que el sistema no falla», construya su tabla y clasifíquela.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Verdadera: el antecedente, $2 + 2 = 5$, es falso, y un condicional con antecedente falso es verdadero. Contrarrecíproco: «Si hoy no es lunes, entonces $2 + 2 \neq 5$», también verdadero, porque su consecuente es verdadero.

(b) Un condicional es falso solo con antecedente 1 y consecuente 0: $a \land b = 1$ y $\neg c = 0$, así que $a = 1$, $b = 1$, $c = 1$. La regla afirma que $a \land b$ es **suficiente** para $\neg c$. El caso hallado, con $a \land b = 1$ y $\neg c = 0$, es justo el contraejemplo de esa suficiencia: por eso la regla es falsa en él.

(c) Con $f$: «el sistema falla», $f \leftrightarrow \neg(\neg f)$. Por la doble negación es $f \leftrightarrow f$: la columna vale 1, 1. Es una **tautología**.

*Si falló (a): 1.1, Parte III, y 1.3, Parte III. Si falló (b): 1.3, Parte IV, y 1.1, Parte III. Si falló (c): 1.3, Parte I (la doble negación), y 1.2, Parte IV.*

</details>

---

## Reto Final — Bletchley Park, 1941

**Contexto histórico.** Durante la Segunda Guerra Mundial, los analistas de Bletchley Park (Reino Unido) trabajaron para descifrar los mensajes de la máquina alemana Enigma. Dos hechos son la base de este reto: por el diseño de la máquina, el Enigma nunca cifraba una letra como sí misma, y la Bombe, la máquina que se usó para atacar el cifrado, partía del supuesto de que un *crib* (un fragmento de texto plano conocido o adivinado) aparecía en cierta posición del mensaje (Crypto Museum, «How does an Enigma machine work?» y «Turing Bombe»; ver Fuente). El reto formaliza, con las herramientas de esta lección, una consecuencia lógica de esos dos hechos; no atribuye palabras a ninguna persona real.

**Ítem 9**

- (a) Se sospecha que un *crib* aparece en el mensaje, pero no se sabe en qué posición. Sea $v$: «el *crib* va en esta posición» y $a$: «en esta posición, alguna letra del *crib* coincide con la letra cifrada que queda debajo». Como el Enigma nunca cifra una letra como sí misma, vale la regla $v \rightarrow \neg a$. En una posición candidata, una letra coincide ($a$ es verdadera). Usando el contrarrecíproco de la regla, ¿puede ser esa la posición correcta?
- (b) Dos analistas revisan el mismo mensaje. El primero propone: «El mensaje comienza con un parte meteorológico y termina con la firma estándar» ($m \land f$). El segundo concluye: «El mensaje no comienza con un parte meteorológico, o no termina con la firma estándar» ($\neg m \lor \neg f$). Usando las leyes de De Morgan, ¿pueden ser ciertas las dos conclusiones a la vez?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) El contrarrecíproco de $v \rightarrow \neg a$ es $a \rightarrow \neg v$. Como $a$ es verdadera, se concluye $\neg v$: esa **no** puede ser la posición del *crib*, y se descarta.

(b) No. Por la primera ley de De Morgan, $\neg(m \land f) \equiv \neg m \lor \neg f$: la conclusión del segundo es exactamente la negación de la del primero. En cada fila, una es verdadera y la otra falsa; hace falta más evidencia para saber cuál es la correcta.

*Si falló (a): 1.3, Parte III. Si falló (b): 1.3, Parte II.*

</details>

**Fuente.** Crypto Museum: «How does an Enigma machine work?», [cryptomuseum.com/crypto/enigma/working.htm](https://www.cryptomuseum.com/crypto/enigma/working.htm), y «Turing Bombe», [cryptomuseum.com/crypto/bombe/index.htm](https://www.cryptomuseum.com/crypto/bombe/index.htm). En inglés.

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (definir y nombrar) | 1 | |
| Serie 1 (demostrar y construir variantes) | 2, 3 | |
| Serie 2 (refutar, clasificar condiciones y traducir) | 4, 5, 6 | |
| Serie 3 (combinar con las lecciones 1.1 y 1.2) | 7, 8 | |
| Reto Final (contrarrecíproco y De Morgan) | 9 | |

> **Cómo leer esta tabla.** El dato más importante no es el conteo de aciertos, sino el cruce entre confianza declarada y resultado real. Preste especial atención a:
>
> - **Confianza alta + respuesta incorrecta**: es la señal más importante de esta autoevaluación. Indica un vacío conceptual que usted no percibía como tal. Repase la parte indicada en la respuesta antes de seguir.
> - **Confianza baja + respuesta correcta**: indica que acertó sin estar seguro de por qué; con práctica, debería ganar seguridad ahí.
> - Si varios ítems de confianza alta e incorrectos se concentraron en una sola serie, priorice repasar esa serie antes del parcial.

---

## Hoja de fórmulas y conceptos clave

**Equivalencia**: $p \equiv q$ exactamente cuando $p \leftrightarrow q$ es tautología. La más usada: $p \rightarrow q \equiv \neg p \lor q$. Doble negación: $\neg(\neg p) \equiv p$.

**Leyes de De Morgan**: $\neg(p \land q) \equiv \neg p \lor \neg q$ y $\neg(p \lor q) \equiv \neg p \land \neg q$ (siempre cambian el conector). La falsa distributiva, $\neg(p \land q) \equiv \neg p \land \neg q$, es falsa: testigo $p = 0$, $q = 1$.

**Variantes del condicional**: original $p \rightarrow q$ $\equiv$ contrarrecíproco $\neg q \rightarrow \neg p$; recíproco $q \rightarrow p$ $\equiv$ inverso $\neg p \rightarrow \neg q$. En general, el original no equivale ni a su recíproco ni a su inverso.

**Necesaria y suficiente**: $p$ es suficiente para $q$ exactamente cuando no hay ningún caso con $p$ verdadero y $q$ falso; necesaria, exactamente cuando no hay ningún caso con $q$ verdadero y $p$ falso. «No suficiente» y «no necesaria» se justifican mostrando ese caso.

**Traducción**: «$p$ solo si $q$» es $p \rightarrow q$ ($q$ es lo necesario). En «solo tienes que $p$», $p$ es suficiente; si es necesaria, depende del enunciado. «$p$, a menos que $s$» es $p \lor s \equiv \neg p \rightarrow s$.

**Complemento — de las lecciones 1.1 y 1.2 (para la Serie 3):** el condicional $p \rightarrow q$ vale 0 exactamente cuando $p = 1$ y $q = 0$ (regla de oro). Clasificación: columna final toda 1, tautología; toda 0, contradicción; con 1 y 0, contingencia.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
