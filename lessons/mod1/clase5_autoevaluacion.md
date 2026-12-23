---
layout: default
title: Autoevaluación 05 - 1.5 Argumentación lógica
parent: 1.5 Argumentación lógica
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Argumentación lógica
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 1: Lógica Proposicional
{: .no_toc }

*Complemento de práctica de: [1.5 Argumentación lógica]({{ '/lessons/mod1/clase5/' | relative_url }})*

Las reglas son las nueve de la tabla de la Parte IV y las demostraciones van en el formato afirmación–razón de la Parte V. Las tablas de verdad usan 1 y 0, con las filas en orden binario ascendente. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) Clasifique cada enunciado como una afirmación sobre **verdad** (de una proposición) o sobre **validez** (de un argumento): (i) «Medellín es la capital de Colombia»; (ii) «De las premisas se sigue necesariamente la conclusión»; (iii) «El argumento tiene la forma del Modus Ponens».
- (b) En «Dado que el proceso no terminó, y considerando que si un proceso no termina el sistema queda bloqueado, se sigue que el sistema quedó bloqueado», ¿cuáles enunciados son premisas y cuál es la conclusión?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (i) Verdad (y es falsa: la capital es Bogotá). (ii) Validez. (iii) Validez.

(b) Premisas: «el proceso no terminó» y «si un proceso no termina, el sistema queda bloqueado» (indicadores «dado que» y «considerando que»). Conclusión: «el sistema quedó bloqueado» (indicador «se sigue que»).

*Si falló (a) o (b): 1.5, Parte I.*

</details>

---

**Ítem 2**

- (a) Escriba el argumento $p \rightarrow q,\ p \vdash q$ en sus otras dos formas: estándar y condicional.
- (b) ¿De qué argumento es forma condicional $((p \lor q) \land \neg p) \rightarrow q$? Escríbalo en forma simbólica.
- (c) *(con la 1.2: tautología)* Escriba la forma condicional de $p \rightarrow q,\ p \vdash q$ y clasifíquela como tautología, contradicción o contingencia. ¿Qué dice eso de la validez del argumento?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Estándar: $p \rightarrow q$ y $p$, una sobre otra; debajo de la línea, $\therefore\ q$. Condicional: $((p \rightarrow q) \land p) \rightarrow q$.

(b) De $p \lor q,\ \neg p \vdash q$: las premisas son los términos de la conjunción del antecedente, y la conclusión es el consecuente.

(c) $((p \rightarrow q) \land p) \rightarrow q$ es una **tautología**: vale 1 en las cuatro filas. Por eso el argumento es válido: un argumento es válido exactamente cuando su forma condicional es una tautología.

*Si falló (a) o (b): 1.5, Parte I. Si falló (c): 1.5, Parte I (la forma condicional y su Duda frecuente), y [1.2]({{ '/lessons/mod1/clase2/' | relative_url }}), Parte IV (tautología).*

</details>

---

## Serie 1 — Repeticiones básicas

**Ítem 3**

Con una tabla de verdad, decida si cada argumento es válido. Señale los renglones críticos y, si no es válido, el que lo refuta.

- (a) $p \rightarrow q,\ p \vdash q$.
- (b) $p \rightarrow q,\ \neg p \vdash \neg q$.
- (c) $p \rightarrow (q \lor r),\ \neg q \vdash p \rightarrow r$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) **Válido.** El único renglón crítico es $p = 1$, $q = 1$, y ahí la conclusión vale 1.

(b) **No válido.** Los renglones críticos son $p = 0$, $q = 0$ y $p = 0$, $q = 1$; el segundo lo refuta: las dos premisas valen 1 y $\neg q$ vale 0.

(c) **Válido.** Los renglones críticos (en el orden $p\,q\,r$) son $000$, $001$ y $101$, y en los tres $p \rightarrow r$ vale 1. La fila $100$ tiene conclusión 0, pero no es crítica: ahí $p \rightarrow (q \lor r)$ vale 0, así que no refuta nada.

*Si falló: 1.5, Parte II (en (b), también la Parte III; en (c), el Error común de la fila no crítica).*

</details>

---

**Ítem 4**

- (a) a (c) Nombre la regla de cada esquema: (a) $p \rightarrow q,\ \neg q \vdash \neg p$; (b) $p \land q \vdash p$; (c) $p \lor q,\ \neg p \vdash q$.
- (d) ¿Es $p \rightarrow q,\ q \vdash p$ una regla de inferencia o una falacia? Si es falacia, diga cuál y dé el renglón que la refuta.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Modus Tollens. (b) Simplificación. (c) Silogismo disyuntivo (Eliminación).

(d) Falacia: **afirmar el consecuente**. Con $p = 0$, $q = 1$, las dos premisas valen 1 y la conclusión vale 0. No es Modus Tollens: Modus Tollens parte de la negación del consecuente, no del consecuente.

*Si falló (a) a (c): 1.5, Parte IV. Si falló (d): 1.5, Parte III.*

</details>

---

**Ítem 5**

- (a) Compruebe con una tabla de verdad que el Modus Tollens es válido: $p \rightarrow q,\ \neg q \vdash \neg p$.
- (b) Compruebe con una tabla de verdad que la Eliminación es válida: $p \lor q,\ \neg p \vdash q$.
- (c) Complete la tabla afirmación–razón de $p \rightarrow q,\ p \vdash q$:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $p \rightarrow q$ | ________ |
| 2 | ________ | Premisa (b) |
| 3 | $q$ | ________ |
{: .tabla-razon }

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) El único renglón crítico es $p = 0$, $q = 0$, y ahí $\neg p$ vale 1: válido.

(b) El único renglón crítico es $p = 0$, $q = 1$, y ahí $q$ vale 1: válido.

(c) Fila 1: Premisa (a). Fila 2: $p$. Fila 3: Modus Ponens en (1) y (2).

*Si falló (a) o (b): 1.5, Parte IV. Si falló (c): 1.5, Parte V.*

</details>

---

## Serie 2 — Aplicación combinada

**Ítem 6**

Demuestre con el formato afirmación–razón.

- (a) $p \rightarrow q,\ q \rightarrow r,\ r \rightarrow s,\ p \vdash s$.
- (b) $p \lor q,\ p \rightarrow r,\ q \rightarrow s,\ \neg r \vdash s$.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (1) a (4), las premisas. (5) $q$, Modus Ponens en (1) y (4). (6) $r$, Modus Ponens en (2) y (5). (7) $s$, Modus Ponens en (3) y (6). También sirve: (5) $p \rightarrow r$, Silogismo hipotético en (1) y (2); (6) $p \rightarrow s$, Silogismo hipotético en (5) y (3); (7) $s$, Modus Ponens en (6) y (4).

(b) (1) a (4), las premisas. (5) $\neg p$, Modus Tollens en (2) y (4). (6) $q$, Eliminación en (1) y (5). (7) $s$, Modus Ponens en (3) y (6).

*Si falló: 1.5, Parte V.*

</details>

---

**Ítem 7**

Demuestre con el formato afirmación–razón. Cada una necesita, en algún paso, una ley de la [1.4]({{ '/lessons/mod1/clase4/' | relative_url }}), Parte II.

- (a) $\neg(p \lor q),\ r \rightarrow p \vdash \neg r$.
- (b) $(p \land q) \rightarrow r,\ \neg r,\ p \vdash \neg q$.
- (c) $\neg p \lor q,\ p \vdash q$: la primera premisa no es un condicional; use la ley que la convierte en uno.

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (1) y (2), las premisas. (3) $\neg p \land \neg q$, De Morgan para el $\lor$ en (1). (4) $\neg p$, Simplificación en (3). (5) $\neg r$, Modus Tollens en (2) y (4).

(b) (1) a (3), las premisas. (4) $\neg(p \land q)$, Modus Tollens en (1) y (2). (5) $\neg p \lor \neg q$, De Morgan para el $\land$ en (4). (6) $\neg(\neg p)$, Doble negación (D→I) en (3). (7) $\neg q$, Eliminación en (5) y (6).

(c) (1) y (2), las premisas. (3) $p \rightarrow q$, Implicación (D→I: de $\neg p \lor q$ a $p \rightarrow q$) en (1). (4) $q$, Modus Ponens en (3) y (2).

*Si falló: 1.5, Parte VI.*

</details>

---

**Ítem 8**

Cada demostración tiene una fila mal justificada. Diga cuál es, por qué falla y corríjala.

- (a) Premisa: $(\neg p \land r) \rightarrow \neg s$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $(\neg p \land r) \rightarrow \neg s$ | Premisa (a) |
| 2 | $(\neg p \land r) \lor \neg s$ | Implicación en (1) |
{: .tabla-razon }

- (b) Premisas: (a) $p \lor q$, (b) $\neg q \lor s$, (c) $\neg p \lor r$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $p \lor q$ | Premisa (a) |
| 2 | $\neg q \lor s$ | Premisa (b) |
| 3 | $\neg p \lor r$ | Premisa (c) |
| 4 | $q \lor r$ | Resolución en (2) y (3) |
| 5 | $r \lor s$ | Resolución en (2) y (4) |
{: .tabla-razon }

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Falla la fila 2: la Implicación niega **todo** el antecedente. Lo correcto es $\neg(\neg p \land r) \lor \neg s$. Con $p = 1$, $r = 1$, $s = 1$, la premisa vale 1 y la fila mal escrita vale 0.

(b) Falla la fila 4: (2) y (3) no tienen una fórmula afirmada en una y negada en la otra, así que la Resolución no se aplica. La fila $q \lor r$ sale de (1) y (3), que cancelan $p$: «Resolución en (1) y (3)». La fila 5 queda bien.

*Si falló: 1.5, Parte VI (los dos Errores comunes).*

</details>

---

## Serie 3 — Entrenamiento cruzado

**Ítem 9**

- (a) Traduzca y demuestre: «Si el *backup* se ejecutó, los datos están a salvo. Los datos no están a salvo. O el *backup* se ejecutó o se activó el modo de solo lectura. Si se activó el modo de solo lectura, se notificó al administrador. Por lo tanto, se notificó al administrador.»
- (b) *(con la 1.1: forma simbólica)* Defina las proposiciones simples, escriba en forma simbólica y demuestre: «Si el usuario se autentica, se crea un *token*. Si se crea un *token*, se registra en la auditoría. El usuario se autenticó. Por lo tanto, se registra en la auditoría.»

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $b$: el *backup* se ejecutó; $d$: los datos están a salvo; $m$: se activó el modo de solo lectura; $n$: se notificó al administrador. $b \rightarrow d,\ \neg d,\ b \lor m,\ m \rightarrow n \vdash n$. (1) a (4): las premisas, en el orden del enunciado. (5) $\neg b$, Modus Tollens en (1) y (2). (6) $m$, Eliminación en (3) y (5). (7) $n$, Modus Ponens en (4) y (6).

(b) $s$: el usuario se autentica; $t$: se crea un *token*; $a$: se registra en la auditoría. $s \rightarrow t,\ t \rightarrow a,\ s \vdash a$. (1) a (3): las premisas, en el orden del enunciado. (4) $t$, Modus Ponens en (1) y (3). (5) $a$, Modus Ponens en (2) y (4).

*Si falló (a): 1.5, Parte VII. Si falló (b): [1.1]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte I (proposiciones simples), y 1.5, Parte VII.*

</details>

---

## Reto Final — Depuración en producción

Dos incidentes de producción. La historia es solo el envoltorio: cada uno se resuelve con las herramientas de la lección. Formalice, demuestre y responda.

**Ítem 10**

- (a) Un equipo investiga por qué una página no carga. Los *logs* confirman: «Si el CDN respondió, la página cargó.» «La página no cargó.» «O respondió el CDN o se sirvió desde el origen.» «Si se sirvió desde el origen, se registró una petición al servidor central.» «Si se registró una petición al servidor central, aumentó la latencia.» ¿Qué se puede concluir con certeza sobre la latencia?
- (b) Otro incidente. Se sabe: «El despliegue se completó.» «Si el despliegue se completó, la versión nueva quedó activa.» «O se limpió la caché o falló el *healthcheck*.» «Si falló el *healthcheck*, la versión nueva no quedó activa.» ¿Se puede concluir que se limpió la caché?

> ✍️ *Antes de ver la respuesta: resuelva el procedimiento completo a mano y escriba aquí su resultado final, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $c$: el CDN respondió; $g$: la página cargó; $o$: se sirvió desde el origen; $s$: se registró una petición al servidor central; $l$: aumentó la latencia. $c \rightarrow g,\ \neg g,\ c \lor o,\ o \rightarrow s,\ s \rightarrow l \vdash l$: **aumentó la latencia**. (1) a (5): las premisas, en el orden del enunciado. (6) $\neg c$, Modus Tollens en (1) y (2). (7) $o$, Eliminación en (3) y (6). (8) $s$, Modus Ponens en (4) y (7). (9) $l$, Modus Ponens en (5) y (8).

(b) $d$: el despliegue se completó; $v$: la versión nueva quedó activa; $c$: se limpió la caché; $h$: falló el *healthcheck*. $d,\ d \rightarrow v,\ c \lor h,\ h \rightarrow \neg v \vdash c$: **sí, se limpió la caché**. (1) $d$, Premisa (a). (2) $d \rightarrow v$, Premisa (b). (3) $v$, Modus Ponens en (1) y (2). (4) $h \rightarrow \neg v$, Premisa (d). (5) $\neg(\neg v)$, Doble negación (D→I) en (3). (6) $\neg h$, Modus Tollens en (4) y (5). (7) $c \lor h$, Premisa (c). (8) $c$, Eliminación en (6) y (7).

*Si falló: 1.5, Parte VII y el Expediente del Bug de la Polilla; en (b), la Doble negación antes del Modus Tollens (Parte V, el formato y su Duda frecuente).*

</details>

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (argumentos, validez y formas) | 1, 2: ___ de 2 | |
| Serie 1 (tablas, falacias, reglas y un primer formato) | 3, 4, 5: ___ de 3 | |
| Serie 2 (demostrar y auditar) | 6, 7, 8: ___ de 3 | |
| Serie 3 (traducir, con la lección 1.1) | 9: ___ de 1 | |
| Reto Final (formalizar un caso y demostrar) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem.

---

## Hoja de fórmulas y conceptos clave

**Criterio de validez**: un argumento es válido exactamente cuando en todo renglón crítico (premisas todas en 1) la conclusión vale 1; equivale a que su forma condicional $(P_1 \land \cdots \land P_n) \rightarrow Q$ sea una tautología.

**Las nueve reglas de inferencia**:

| Regla | Forma simbólica |
|:---|:---|
| Modus Ponens | $p \rightarrow q,\ p \;\vdash\; q$ |
| Modus Tollens | $p \rightarrow q,\ \neg q \;\vdash\; \neg p$ |
| Silogismo hipotético | $p \rightarrow q,\ q \rightarrow r \;\vdash\; p \rightarrow r$ |
| Silogismo disyuntivo (Eliminación) | $p \lor q,\ \neg p \;\vdash\; q$ |
| Simplificación | $p \land q \;\vdash\; p$ |
| Adición | $p \;\vdash\; p \lor q$ |
| Conjunción | $p,\ q \;\vdash\; p \land q$ |
| Prueba de división por casos | $p \lor q,\ p \rightarrow r,\ q \rightarrow r \;\vdash\; r$ |
| Resolución | $p \lor q,\ \neg p \lor r \;\vdash\; q \lor r$ |

**Dos falacias (no son reglas)**: afirmar el consecuente (de «si $p$, entonces $q$» y «$q$» no se sigue «$p$») y negar el antecedente (de «si $p$, entonces $q$» y «no $p$» no se sigue «no $q$»). Las dos fallan con $p = 0$, $q = 1$.

**Formato afirmación–razón**: cada premisa con su letra, todas al principio o cuando se necesita; cada fila que no es premisa, con una regla o una ley, citando sus pasos. La Doble negación va en fila propia.

**Leyes de la 1.4 útiles en una demostración**: Implicación ($P \rightarrow Q \equiv \neg P \lor Q$), De Morgan, Doble negación y Contrarrecíproco. Preparan una premisa para que una regla se pueda aplicar.

**Complemento — de la lección 1.1 (para la Serie 3):** una proposición simple no tiene conectivos; las negaciones se escriben con $\neg$ sobre una letra definida en forma afirmativa.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
