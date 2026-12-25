---
layout: default
title: Autoevaluación 9 - 2.4 Demostraciones en lógica cuantificacional
parent: 2.4 Demostraciones en lógica cuantificacional
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Demostraciones en lógica cuantificacional
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional
{: .no_toc }

*Complemento de práctica de: [2.4 Demostraciones en lógica cuantificacional]({{ '/lessons/mod2/clase9/' | relative_url }})*

Ningún ítem repite los ejemplos de la lección: todos usan escenarios distintos, aunque ejerciten los mismos patrones de razonamiento. Cada demostración se escribe en la tabla Paso · Afirmación · Razón de la lección. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

Clasifique cada enunciado según su forma (A, E, I u O) y formalícelo.

- (a) *"Todo servidor de respaldo enciende automáticamente ante una falla."* Use $servidorRespaldo(x)$ y $enciendeAutomatico(x)$.
- (b) *"Algún dispositivo IoT del laboratorio está fuera de línea."* Use $dispositivoIoT(x)$ y $fueraDeLinea(x)$.
- (c) *"Ningún archivo sin respaldo puede eliminarse de forma segura."* Use $archivo(x)$, $tieneRespaldo(x)$ y $eliminableSeguro(x)$.
- (d) *"Algún proceso en segundo plano no libera memoria correctamente."* Use $proceso(x)$ y $liberaMemoria(x)$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Forma **A**:

$$\begin{aligned}\forall x\ \bigl(&servidorRespaldo(x)\\ &\rightarrow enciendeAutomatico(x)\bigr)\end{aligned}$$

(b) Forma **I**:

$$\exists x\ \bigl(dispositivoIoT(x)\land fueraDeLinea(x)\bigr)$$

(c) Forma **E**, sobre el sujeto compuesto «archivo sin respaldo»:

$$\begin{aligned}\forall x\ \Bigl(&\bigl(archivo(x)\land\neg tieneRespaldo(x)\bigr)\\ &\rightarrow\neg eliminableSeguro(x)\Bigr)\end{aligned}$$

(d) Forma **O**:

$$\exists x\ \bigl(proceso(x)\land\neg liberaMemoria(x)\bigr)$$

*Si falló: 2.4, Parte I (y la 2.1, Parte VI).*

</details>

---

## Serie 1 — Una regla a la vez

**Ítem 2**

- (a) Dada la premisa $\forall x\ \bigl(app(x)\rightarrow requierePermiso(x)\bigr)$, aplique la UI con la constante $\text{Calendario}$.
- (b) Dado el hecho $seguro(\text{Nodo7})$, aplique la EG.
- (c) En una demostración, el paso 3 ya escribió $error(bugA)$ por EI desde la premisa $\exists x\ error(x)$. Ahora quiere aplicar la EI a otra premisa, $\exists x\ critico(x)$. ¿Puede llamar $bugA$ al nuevo testigo? Si no, ¿cómo debe llamarlo, y qué no sabe de él?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a)

$$\begin{aligned}&app(\text{Calendario})\\ &\rightarrow requierePermiso(\text{Calendario})\end{aligned}$$

(b) $\exists x\ seguro(x)$.

(c) No. La EI exige una constante nueva, y $bugA$ ya apareció en el paso 3. El testigo nuevo necesita otro nombre, por ejemplo $bugB$: $critico(bugB)$. De $bugB$ no se sabe si es el mismo objeto que $bugA$ o uno distinto: las premisas no lo dicen.

*Si falló (a): 2.4, Parte III. Si falló (b) o (c): 2.4, Parte IV.*

</details>

**Ítem 3**

¿Es válido cada argumento? Justifique.

- (a)

  $$\begin{aligned}&1.\ \ rindeBien(\text{EquipoA}) &&\text{Premisa (a)}\\ &2.\ \ \forall x\ rindeBien(x) &&\text{UG en (1)}\end{aligned}$$

- (b)

  $$\begin{aligned}&1.\ \ \exists x\ sospechoso(x) &&\text{Premisa (a)}\\ &2.\ \ sospechoso(t) &&\text{EI en (1)}\\ &3.\ \ \forall x\ sospechoso(x) &&\text{UG en (2)}\end{aligned}$$

- (c) De $certificado(\text{Orión})$, donde Orión es un servidor, ¿se sigue $\exists x\ certificado(x)$? ¿Y $\forall x\ certificado(x)$?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Inválido. EquipoA es una constante nombrada en la premisa (a), no un individuo arbitrario; la UG exige una constante que no aparezca en ninguna premisa.

(b) Inválido. El paso 2 es correcto: $t$ es una constante nueva. El paso 3 no: $t$ salió de una EI, así que es un objeto concreto, aunque no se sepa cuál, y no un individuo arbitrario. Que exista un sospechoso no hace sospechosos a todos.

(c) $\exists x\ certificado(x)$ sí se sigue, por EG, que no tiene restricción. $\forall x\ certificado(x)$ no: Orión es una constante nombrada en una premisa, y la UG no se puede aplicar.

*Si falló: 2.4, Parte V (el Error común). Si falló (b), también la Parte IV.*

</details>

---

## Serie 2 — Demostrar

**Ítem 4**

Universo: los endpoints de una API. Predicados: *"x está documentado"*, $documentado(x)$, y *"x pasa la revisión de API"*, $revision(x)$. De *"Todo endpoint documentado pasa la revisión de API"* y *"El endpoint `/checkout` no pasa la revisión de API"*, demuestre que *"el endpoint `/checkout` no está documentado"*.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Premisas: (a) $\forall x\ \bigl(documentado(x)\rightarrow revision(x)\bigr)$ y (b) $\neg revision(\text{/checkout})$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(documentado(x)\rightarrow revision(x)\bigr)$ | Premisa (a) |
| 2 | $documentado(\text{/checkout})\rightarrow revision(\text{/checkout})$ | UI en (1), con $x=\text{/checkout}$ |
| 3 | $\neg revision(\text{/checkout})$ | Premisa (b) |
| 4 | $\neg documentado(\text{/checkout})$ | Modus Tollens en (2) y (3) |
{: .tabla-razon }

$$\therefore\; \neg documentado(\text{/checkout})$$

*Si falló: 2.4, Parte III (y la 1.5, Parte IV, para el Modus Tollens).*

</details>

**Ítem 5**

Universo: los empleados de una empresa, con $soporte(x)$: *"x está en el equipo de soporte"*, $kubernetes(x)$: *"x domina Kubernetes"* y $nivel3(x)$: *"x puede resolver incidentes de nivel 3"*. De *"Alguien en el equipo de soporte domina Kubernetes"* y *"Todo el que domina Kubernetes puede resolver incidentes de nivel 3"*, demuestre que *"alguien en el equipo de soporte puede resolver incidentes de nivel 3"*.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Premisas: (a) $\exists x\ \bigl(soporte(x)\land kubernetes(x)\bigr)$ y (b) $\forall x\ \bigl(kubernetes(x)\rightarrow nivel3(x)\bigr)$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\exists x\ \bigl(soporte(x)\land kubernetes(x)\bigr)$ | Premisa (a) |
| 2 | $soporte(a)\land kubernetes(a)$ | EI en (1), con $a$ nueva |
| 3 | $\forall x\ \bigl(kubernetes(x)\rightarrow nivel3(x)\bigr)$ | Premisa (b) |
| 4 | $kubernetes(a)\rightarrow nivel3(a)$ | UI en (3), con $x=a$ |
| 5 | $kubernetes(a)$ | Simplificación en (2) |
| 6 | $nivel3(a)$ | Modus Ponens en (4) y (5) |
| 7 | $soporte(a)$ | Simplificación en (2) |
| 8 | $soporte(a)\land nivel3(a)$ | Conjunción en (7) y (6) |
| 9 | $\exists x\ \bigl(soporte(x)\land nivel3(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(soporte(x)\land nivel3(x)\bigr)$$

*Si falló: 2.4, Parte IV.*

</details>

**Ítem 6**

Universo: los paquetes de una red, con $llega(x)$, $pierde(x)$: *"x se pierde"* y $retransmite(x)$: *"x se retransmite"*. Premisas: (a) *"Todo paquete llega, se pierde o se retransmite"*; (b) *"el paquete $p_7$ no se pierde"*; (c) *"el paquete $p_7$ no se retransmite"*. Deduzca *"el paquete $p_7$ llega"*.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(llega(x)\lor pierde(x)\lor retransmite(x)\bigr)$ | Premisa (a) |
| 2 | $llega(p_7)\lor pierde(p_7)\lor retransmite(p_7)$ | UI en (1), con $x=p_7$ |
| 3 | $\neg pierde(p_7)$ | Premisa (b) |
| 4 | $llega(p_7)\lor retransmite(p_7)$ | Eliminación en (2) y (3) |
| 5 | $\neg retransmite(p_7)$ | Premisa (c) |
| 6 | $llega(p_7)$ | Eliminación en (4) y (5) |
{: .tabla-razon }

$$\therefore\; llega(p_7)$$

*Si falló: 2.4, Parte III (el ejemplo del 4 positivo).*

</details>

---

## Serie 3 — Encontrar y reparar

**Ítem 7**

Universo: los equipos de un invernadero, con $sensor(x)$: *"x es un sensor"*, $calibrado(x)$: *"x está calibrado"* y $alerta(x)$: *"x emitió una alerta"*. De (a) $\forall x\ \bigl(sensor(x)\rightarrow calibrado(x)\bigr)$ y (b) $\exists x\ \bigl(sensor(x)\land alerta(x)\bigr)$, un compañero «demuestra» $\exists x\ \bigl(calibrado(x)\land alerta(x)\bigr)$ así:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(sensor(x)\rightarrow calibrado(x)\bigr)$ | Premisa (a) |
| 2 | $\exists x\ \bigl(sensor(x)\land alerta(x)\bigr)$ | Premisa (b) |
| 3 | $sensor(s)\rightarrow calibrado(s)$ | UI en (1), con $x=s$ |
| 4 | $sensor(s)\land alerta(s)$ | EI en (2), con $x=s$ |
| 5 | $sensor(s)$ | Simplificación en (4) |
| 6 | $alerta(s)$ | Simplificación en (4) |
| 7 | $calibrado(s)$ | Modus Ponens en (3) y (5) |
| 8 | $calibrado(s)\land alerta(s)$ | Conjunción en (7) y (6) |
| 9 | $\exists x\ \bigl(calibrado(x)\land alerta(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

- (a) ¿Qué paso es inválido y por qué?
- (b) Repare la demostración cambiando el orden de las instanciaciones.
- (c) ¿Por qué conviene hacer primero la EI? ¿Qué regla se viola si se hace primero la UI con $s$ y después la EI con la misma $s$?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) El paso 4. La EI exige una constante nueva, y $s$ ya apareció en el paso 3. La premisa (b) solo dice que *algún* sensor emitió una alerta, no que sea el $s$ que ya se estaba usando.

(b) Primero la EI, después la UI:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(sensor(x)\rightarrow calibrado(x)\bigr)$ | Premisa (a) |
| 2 | $\exists x\ \bigl(sensor(x)\land alerta(x)\bigr)$ | Premisa (b) |
| 3 | $sensor(s)\land alerta(s)$ | EI en (2), con $s$ nueva |
| 4 | $sensor(s)\rightarrow calibrado(s)$ | UI en (1), con $x=s$ |
| 5 | $sensor(s)$ | Simplificación en (3) |
| 6 | $alerta(s)$ | Simplificación en (3) |
| 7 | $calibrado(s)$ | Modus Ponens en (4) y (5) |
| 8 | $calibrado(s)\land alerta(s)$ | Conjunción en (7) y (6) |
| 9 | $\exists x\ \bigl(calibrado(x)\land alerta(x)\bigr)$ | EG en (8) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(calibrado(x)\land alerta(x)\bigr)$$

(c) Porque la EI exige una constante nueva y la UI admite cualquiera: si la EI va primero, su constante es nueva y la UI puede usarla después. Si se hace primero la UI con $s$, la EI con la misma $s$ viola la condición de la EI (la constante ya apareció en un paso anterior).

*Si falló: 2.4, Parte IV (el Error común).*

</details>

**Ítem 8**

Universo: los servidores de una empresa, con $A(x)$: *"x tiene acceso al repositorio"*, $V(x)$: *"x está activo"* y $C(x)$: *"x está certificado"*. Premisas: (a) $\forall x\ \bigl(A(x)\leftrightarrow(V(x)\land C(x))\bigr)$ y (b) $A(\text{Atlas})$, donde Atlas es un servidor.

- (a) Demuestre $C(\text{Atlas})$.
- (b) La Equivalencia del bicondicional da dos implicaciones. ¿Cuál usó y por qué la otra no sirve?
- (c) Un compañero agrega la premisa (c) $\forall x\ \neg V(x)$. ¿Pueden ser verdaderas a la vez (a), (b) y (c)? ¿Qué pasa entonces con cualquier conclusión?

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con $s$ por Atlas, para que la tabla quepa:

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(A(x)\leftrightarrow(V(x)\land C(x))\bigr)$ | Premisa (a) |
| 2 | $A(s)$ | Premisa (b) |
| 3 | $A(s)\leftrightarrow(V(s)\land C(s))$ | UI en (1), con $x=s$ |
| 4 | $\bigl(A(s)\rightarrow(V(s)\land C(s))\bigr)\land$ $\bigl((V(s)\land C(s))\rightarrow A(s)\bigr)$ | Equivalencia del bicondicional en (3) |
| 5 | $A(s)\rightarrow(V(s)\land C(s))$ | Simplificación en (4) |
| 6 | $V(s)\land C(s)$ | Modus Ponens en (5) y (2) |
| 7 | $C(s)$ | Simplificación en (6) |
{: .tabla-razon }

$$\therefore\; C(\text{Atlas})$$

(b) La implicación $A(s)\rightarrow(V(s)\land C(s))$, porque la premisa (b) da su antecedente, $A(s)$, y el Modus Ponens entrega $V(s)\land C(s)$. La otra, $(V(s)\land C(s))\rightarrow A(s)$, tiene a $A(s)$ como consecuente: para usarla haría falta saber ya $V(s)\land C(s)$, que contiene justo lo que se quiere demostrar.

(c) No. De (a) y (b) sale $V(s)$ (Simplificación en el paso 6), y de (c), por UI con $x=s$, sale $\neg V(s)$: las premisas se contradicen. De premisas que se contradicen se deduce cualquier conclusión (por Adición y Eliminación), así que una demostración con ellas no prueba nada: el problema está en el enunciado.

*Si falló (a) o (b): 2.4, Parte VI (las desigualdades). Si falló (c): 2.4, Parte VI (el Error común).*

</details>

---

## Serie 4 — Entrenamiento cruzado: equivalencias antes de las reglas

**Ítem 9**

- (a) Universo: los agentes de un centro de atención, con $disponible(x)$ y $puedeAtender(x)$. Premisas: (a) $\neg\exists x\ \neg disponible(x)$; (b) $\forall x\ \bigl(disponible(x)\rightarrow puedeAtender(x)\bigr)$. Demuestre $puedeAtender(\text{Marco})$, donde Marco es un agente. (Ayuda: el primer paso no es una de las cuatro reglas, sino una equivalencia de la Parte I.)
- (b) Reescriba $\neg\exists x\ \bigl(seguro(x)\land estable(x)\bigr)$ aplicando primero la negación de cuantificadores y luego las Leyes de De Morgan.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a)

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\neg\exists x\ \neg disponible(x)$ | Premisa (a) |
| 2 | $\forall x\ \neg(\neg disponible(x))$ | Negación de cuantificadores en (1) |
| 3 | $\forall x\ disponible(x)$ | Doble negación en (2) |
| 4 | $disponible(\text{Marco})$ | UI en (3), con $x=\text{Marco}$ |
| 5 | $\forall x\ \bigl(disponible(x)\rightarrow puedeAtender(x)\bigr)$ | Premisa (b) |
| 6 | $disponible(\text{Marco})\rightarrow puedeAtender(\text{Marco})$ | UI en (5), con $x=\text{Marco}$ |
| 7 | $puedeAtender(\text{Marco})$ | Modus Ponens en (6) y (4) |
{: .tabla-razon }

$$\therefore\; puedeAtender(\text{Marco})$$

(b)

$$\begin{aligned}&\neg\exists x\ \bigl(seguro(x)\land estable(x)\bigr)\\ \equiv\;&\forall x\ \neg\bigl(seguro(x)\land estable(x)\bigr)\\ \equiv\;&\forall x\ \bigl(\neg seguro(x)\lor\neg estable(x)\bigr)\end{aligned}$$

*Si falló: 2.4, Parte I (la tabla de equivalencias con cuantificadores), y la 2.2, Parte IV.*

</details>

---

## Reto Final — El Enigma del Bosque Blorpiter

Un caso aplicado, en formato de acertijo lógico al estilo de los que escribía Lewis Carroll (autor de *Alicia en el país de las maravillas*, y también de libros de silogismos con premisas disparatadas). La historia es solo el envoltorio: se resuelve con las herramientas formales de la lección, sin pistas escondidas en el texto.

En el Bosque Blorpiter viven toda clase de criaturas imaginarias. Se sabe que:

- Todos los grifomorsos que maúllan de noche son luminiscentes.
- Ningún ser luminiscente teme a la niebla.
- Existe un grifomorso en el Bosque Blorpiter que maúlla de noche.

**Ítem 10**

Use el universo de todas las criaturas, $grifomorso(x)$, $maullaDeNoche(x)$, $luminiscente(x)$, $temeNiebla(x)$ y $enBosque(x)$.

- (a) *(Traducir)* Escriba las tres premisas y la conclusión *"existe un ser en el Bosque Blorpiter que no teme a la niebla"*.
- (b) *(Demostrar)* Demuestre la conclusión, con la tabla completa.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Premisa (a), una forma A con sujeto compuesto:

$$\begin{aligned}\forall x\ \bigl(&grifomorso(x)\land maullaDeNoche(x)\\ &\rightarrow luminiscente(x)\bigr)\end{aligned}$$

Premisa (b), una forma E: $\forall x\ \bigl(luminiscente(x)\rightarrow\neg temeNiebla(x)\bigr)$. Premisa (c), una forma I:

$$\begin{aligned}\exists x\ \bigl(&grifomorso(x)\land enBosque(x)\\ &\land maullaDeNoche(x)\bigr)\end{aligned}$$

Conclusión, una forma O: $\exists x\ \bigl(enBosque(x)\land\neg temeNiebla(x)\bigr)$.

(b) Para que la tabla quepa, se abrevia $G$ por $grifomorso$, $M$ por $maullaDeNoche$, $L$ por $luminiscente$, $T$ por $temeNiebla$ y $B$ por $enBosque$.

| Paso | Afirmación | Razón |
|:---:|:---|:---|
| 1 | $\forall x\ \bigl(G(x)\land M(x)\rightarrow L(x)\bigr)$ | Premisa (a) |
| 2 | $\forall x\ \bigl(L(x)\rightarrow\neg T(x)\bigr)$ | Premisa (b) |
| 3 | $\exists x\ \bigl(G(x)\land B(x)\land M(x)\bigr)$ | Premisa (c) |
| 4 | $G(g)\land B(g)\land M(g)$ | EI en (3), con $g$ nueva |
| 5 | $G(g)$ | Simplificación en (4) |
| 6 | $B(g)$ | Simplificación en (4) |
| 7 | $M(g)$ | Simplificación en (4) |
| 8 | $G(g)\land M(g)$ | Conjunción en (5) y (7) |
| 9 | $G(g)\land M(g)\rightarrow L(g)$ | UI en (1), con $x=g$ |
| 10 | $L(g)$ | Modus Ponens en (9) y (8) |
| 11 | $L(g)\rightarrow\neg T(g)$ | UI en (2), con $x=g$ |
| 12 | $\neg T(g)$ | Modus Ponens en (11) y (10) |
| 13 | $B(g)\land\neg T(g)$ | Conjunción en (6) y (12) |
| 14 | $\exists x\ \bigl(B(x)\land\neg T(x)\bigr)$ | EG en (13) |
{: .tabla-razon }

$$\therefore\; \exists x\ \bigl(enBosque(x)\land\neg temeNiebla(x)\bigr)$$

*Si falló (a): 2.4, Parte I. Si falló (b) en el orden de las instanciaciones o en el cierre con EG: 2.4, Parte IV.*

</details>

**Moraleja.** Las premisas hablan de criaturas que no existen y la demostración funciona igual: la validez depende de la forma del argumento, no de que hable de cosas que existen. Por eso un argumento con premisas disparatadas puede ser válido, y uno con premisas sensatas puede no serlo.

---

## Cierre — Autodiagnóstico

Compare cada respuesta escrita con la revelada y anote cuántos ítems de cada serie resolvió bien. Marque también si falló alguno en el que había declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---|:---:|
| Calentamiento (traducir con las formas) | 1: ___ de 1 | |
| Serie 1 (aplicar cada regla con su condición) | 2, 3: ___ de 2 | |
| Serie 2 (construir una demostración completa) | 4, 5, 6: ___ de 3 | |
| Serie 3 (encontrar el paso inválido y repararlo; reconocer premisas que no pueden ser verdaderas a la vez) | 7, 8: ___ de 2 | |
| Serie 4 (usar equivalencias antes de las reglas) | 9: ___ de 1 | |
| Reto Final (traducir y demostrar sobre un mismo caso) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en el orden de las instanciaciones o en una generalización universal.

---

## Hoja de fórmulas y conceptos clave

*Referencia compacta. Extiende el Resumen de bolsillo de la 2.4 con lo que usan los ítems.*

**De la 2.4 (Partes I a V):**

| Concepto | Forma | Restricción |
|:---|:---|:---|
| Formas aristotélicas | A: $\forall(S\rightarrow P)$ · E: $\forall(S\rightarrow\neg P)$ · I: $\exists(S\land P)$ · O: $\exists(S\land\neg P)$ | $\forall$ con $\rightarrow$, $\exists$ con $\land$ — nunca al revés |
| Instanciación universal (UI) | $\forall x\ P(x)\ \therefore P(c)$ | Ninguna |
| Generalización universal (UG) | $P(c)\ \therefore \forall x\ P(x)$ | $c$ es un individuo arbitrario: no aparece en ninguna premisa ni en ninguna fila que salió de una EI |
| Instanciación existencial (EI) | $\exists x\ P(x)\ \therefore P(c)$ | $c$ es una constante nueva: no aparece en las premisas, la conclusión ni un paso anterior |
| Generalización existencial (EG) | $P(c)\ \therefore \exists x\ P(x)$ | Ninguna |
| Orden típico | EI primero → UI en el mismo testigo → EG si la conclusión es existencial; la UG solo sobre un individuo arbitrario, nunca sobre el testigo de una EI | — |

**De la 1.4 y la 1.5:**

| Nombre | Equivalencia / Regla |
|:---|:---|
| Leyes de De Morgan | $\neg(P\land Q)\equiv\neg P\lor\neg Q$ &nbsp;&nbsp; $\neg(P\lor Q)\equiv\neg P\land\neg Q$ |
| Doble negación | $\neg(\neg P)\equiv P$ |
| Implicación | $P\rightarrow Q\equiv\neg P\lor Q$ |
| Contrarrecíproco | $P\rightarrow Q\equiv\neg Q\rightarrow\neg P$ |
| Equivalencia del bicondicional | $P\leftrightarrow Q\equiv(P\rightarrow Q)\land(Q\rightarrow P)$ |
| Silogismo disyuntivo (Eliminación) | $p\lor q,\ \neg p\ \therefore q$ |
| Resolución | $\neg p\lor r,\ p\lor q\ \therefore q\lor r$ |
| Modus Ponens / Modus Tollens | $p\rightarrow q, p\ \therefore q$ &nbsp;&nbsp; $p\rightarrow q,\neg q\ \therefore \neg p$ |

**De la 2.2:**

| Nombre | Equivalencia |
|:---|:---|
| De Morgan para cuantificadores | $\neg\forall x\ P(x)\equiv\exists x\ \neg P(x)$ &nbsp;&nbsp; $\neg\exists x\ P(x)\equiv\forall x\ \neg P(x)$ |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
