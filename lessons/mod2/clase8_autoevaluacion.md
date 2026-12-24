---
layout: default
title: Autoevaluación 8 - 2.3 Cuantificadores anidados
parent: 2.3 Cuantificadores anidados
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Cuantificadores anidados
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional
{: .no_toc }

*Complemento de práctica de: [2.3 Cuantificadores anidados]({{ '/lessons/mod2/clase8/' | relative_url }})*

Cada ítem que lo necesita declara su dominio, y los valores de verdad se escriben V y F. Escriba su resultado y declare su nivel de confianza; solo entonces revele la respuesta para comparar, como haría con el apéndice de respuestas de un libro de texto.

> **Resuélvala con lápiz y papel, sin IA.** Esta autoevaluación mide lo que usted puede hacer por su cuenta. Si copia los ítems en un chat de IA quizá obtenga respuestas, correctas o no, pero las lagunas seguirán ahí. Si quiere usar la IA, úsela después: para que le explique por qué falló un ítem que ya intentó.
{: .warning }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Calentamiento

**Ítem 1**

- (a) En la fórmula $\exists x\ \bigl(P(x) \land R(x,y)\bigr)$, clasifique cada ocurrencia de $x$ y de $y$ como libre o ligada.
- (b) Sin resolver ningún ejemplo: enuncie la condición exacta que deben cumplir dos fórmulas cuantificadas $S$ y $T$ para poder afirmar $S\equiv T$.
- (c) ¿Se puede intercambiar el orden de los cuantificadores en $\exists x\ \exists y\ P(x,y)$? ¿Y en $\forall x\ \exists y\ P(x,y)$? Responda «siempre» o «no en general» para cada una.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Las dos ocurrencias de $x$ (en $P(x)$ y en $R(x,y)$) son ligadas: están dentro del alcance de $\exists x$. La ocurrencia de $y$ en $R(x,y)$ es libre: ningún cuantificador la introduce.

(b) Deben tener el mismo valor de verdad para cualquier predicado que se sustituya en ellas y para cualquier dominio que se elija. No basta con que coincidan en un ejemplo.

(c) En $\exists x\ \exists y$, siempre: los dos cuantificadores son del mismo tipo. En $\forall x\ \exists y$, no en general: $\exists y\ \forall x$ dice otra cosa y puede tener otro valor.

*Si falló (a): 2.3, Parte I. Si falló (b): 2.3, Parte IV. Si falló (c): 2.3, Parte II.*

</details>

---

## Serie 1 — Alcance y precedencia

**Ítem 2**

- (a) Con el dominio de los estudiantes, $inscrito(x)$ y $activo(x)$, compare $\forall x\ inscrito(x)\rightarrow activo(x)$ (sin paréntesis) con $\forall x\ \bigl(inscrito(x) \rightarrow activo(x)\bigr)$ (con paréntesis). Indique el alcance de $\forall x$ en cada una y diga cuál deja una ocurrencia libre de $x$.
- (b) Un letrero de la biblioteca quedó formalizado como

  $$\begin{array}{l}
  \forall x\ entregoCarnet(x) \lor pagoMulta(x) \\
  \quad\rightarrow puedeRetirar(x)
  \end{array}$$

  Con la precedencia de la Parte I, diga hasta dónde llega el alcance de $\forall x$ tal como está escrita la fórmula, y qué ocurrencias de $x$ quedan libres.
- (c) Reescriba el letrero con paréntesis para que diga «para todo estudiante, si entregó el carnet o pagó la multa, entonces puede retirar un libro».

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) En la primera, el alcance de $\forall x$ es solo $inscrito(x)$: la $x$ de $activo(x)$ queda libre, y la fórmula no es una proposición. En la segunda, el alcance es todo el paréntesis, y las dos ocurrencias de $x$ son ligadas.

(b) Sin paréntesis, $\forall x$ gobierna solo la fórmula más pequeña que lo sigue, aquí solo $entregoCarnet(x)$. La fórmula se lee

$$\begin{array}{l}
\bigl((\forall x\ entregoCarnet(x)) \lor pagoMulta(x)\bigr) \\
\quad\rightarrow puedeRetirar(x)
\end{array}$$

Las ocurrencias de $x$ en $pagoMulta(x)$ y en $puedeRetirar(x)$ quedan libres.

(c)

$$\begin{array}{l}
\forall x\ \Bigl(\bigl(entregoCarnet(x) \lor pagoMulta(x)\bigr) \\
\quad\rightarrow puedeRetirar(x)\Bigr)
\end{array}$$

*Si falló: 2.3, Parte I (el Error común y su Regla de oro).*

</details>

---

## Serie 2 — El orden de los cuantificadores y el valor de verdad

**Ítem 3**

- (a) Sea $U=\lbrace D1,D2,D3,D4\rbrace$, cuatro dispositivos, y $sincroniza(x,y)$: «el dispositivo x sincroniza sus datos con el dispositivo y». Según los registros, $D1$ sincroniza con $D2$; $D2$ con $D3$; $D3$ consigo mismo, y $D4$ con $D3$. Evalúe $\forall x\ \exists y\ sincroniza(x,y)$ y $\exists y\ \forall x\ sincroniza(x,y)$.
- (b) Sean los sensores $\lbrace S1,S2,S3\rbrace$, los servidores $\lbrace V1,V2\rbrace$ y $reporta(x,y)$: «el sensor x reporta datos al servidor y». La configuración es $S1\to V1$, $S2\to V1$ y $S3\to V2$. Con $x$ en los sensores y $y$ en los servidores, evalúe $\forall x\ \exists y\ reporta(x,y)$ y $\exists y\ \forall x\ reporta(x,y)$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\forall x\ \exists y\ sincroniza(x,y)$ es **V**: los cuatro tienen testigo ($D1\to D2$, $D2\to D3$, $D3\to D3$, $D4\to D3$). $\exists y\ \forall x\ sincroniza(x,y)$ es **F**: $y=D3$ sirve para $D2$, $D3$ y $D4$, pero $D1$ solo sincroniza con $D2$; y $D2$ solo recibe de $D1$.

(b) $\forall x\ \exists y\ reporta(x,y)$ es **V**: cada sensor reporta a algún servidor. $\exists y\ \forall x\ reporta(x,y)$ es **F**: $V1$ recibe solo de $S1$ y $S2$, y $V2$ solo de $S3$.

*Si falló (a): 2.3, Parte II. Si falló (b): 2.3, Parte VI.*

</details>

**Ítem 4**

- (a) En $\mathbb{R}$, con $P(x,y)$: $x\cdot y=x$, decida el valor de $\forall x\ \exists y\ P(x,y)$, de $\exists y\ \forall x\ P(x,y)$ y de $\exists x\ \forall y\ P(x,y)$, con su testigo o su contraejemplo.
- (b) En $\mathbb{Z}$, con $Q(x,y)$: $x+y=1$, decida el valor de $\forall x\ \exists y\ Q(x,y)$ y de $\exists y\ \forall x\ Q(x,y)$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Las tres son **V**. $\forall x\ \exists y$: para cada $x$, el testigo $y=1$ cumple $x\cdot 1=x$. $\exists y\ \forall x$: el mismo $y=1$ sirve para todos los $x$ a la vez. $\exists x\ \forall y$: el testigo $x=0$ cumple $0\cdot y=0$ para todo $y$. Un $\exists\forall$ no es falso por ser $\exists\forall$: hay que comprobarlo.

(b) $\forall x\ \exists y\ Q(x,y)$ es **V**: para cada $x$, el testigo $y=1-x$ es un entero y cumple $x+(1-x)=1$. $\exists y\ \forall x\ Q(x,y)$ es **F**: si $y$ sirve para $x=0$, es $y=1$, y entonces falla con $x=1$, porque $1+1\neq 1$.

*Si falló: 2.3, Parte VI (la Estrategia).*

</details>

**Ítem 5**

- (a) Al traducir «cada empleado tiene un supervisor», con $supervisa(y,x)$: «y supervisa a x», alguien escribió $\exists y\ \forall x\ supervisa(y,x)$. Diga qué error común cometió y corrija la traducción.
- (b) Alguien escribió $\forall x\ \exists x\ conoce(x,x)$ para decir «todos conocen a alguien». ¿Qué dice en realidad esa fórmula, con un universo no vacío? Corríjala.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Invertir el orden sin darse cuenta: la traducción dada dice «hay un supervisor común a todos los empleados», una afirmación mucho más fuerte. Corrección: $\forall x\ \exists y\ supervisa(y,x)$, cada empleado con el suyo, no necesariamente el mismo.

(b) Reutiliza la variable: el $\exists x$ liga las dos $x$ de $conoce(x,x)$, y el $\forall x$ de afuera no tiene nada que ligar. Con un universo no vacío dice lo mismo que $\exists x\ conoce(x,x)$, «alguien se conoce a sí mismo». Corrección: $\forall x\ \exists y\ conoce(x,y)$.

*Si falló: 2.3, Parte II (los dos Errores comunes).*

</details>

---

## Serie 3 — Equivalencias

**Ítem 6**

- (a) Sea el dominio $\lbrace -1,2,3\rbrace$, $P(x)$: «x es positivo» y $Q(x)$: «x es entero». Evaluando los dos lados por separado, verifique si $\forall x\ (P(x)\land Q(x)) \equiv \forall x\ P(x) \land \forall x\ Q(x)$ se cumple en este caso.
- (b) Proponga un contraejemplo propio, con un dominio y unos predicados distintos de los de la lección, que muestre que $\forall x\ (P(x)\lor Q(x)) \not\equiv \forall x\ P(x) \lor \forall x\ Q(x)$.
- (c) Dominio (no vacío): los estudiantes becados de este semestre. Sea $responsable(x)$: «x cumplió los compromisos de su beca», y $vigente$ una proposición **sin variable**: «el programa de becas está vigente este semestre». Simplifique $\forall x\ (responsable(x)\land vigente)$ con la regla de la Parte IV.3 para una fórmula que no contiene la variable cuantificada.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Izquierda: en $x=-1$, $P(-1)\land Q(-1)$ es $F\land V=F$, así que $\forall x\ (P(x)\land Q(x))$ es **F**. Derecha: $\forall x\ P(x)$ es F (falla en $-1$) y $\forall x\ Q(x)$ es V; $F\land V=$ **F**. Los dos lados coinciden: la equivalencia se cumple también aquí, como debe ser.

(b) Una respuesta posible: dominio $\lbrace 6,7\rbrace$, $P(x)$: «x es divisible entre 2», $Q(x)$: «x es divisible entre 7». $P(6)\lor Q(6)$ y $P(7)\lor Q(7)$ son V, así que $\forall x\ (P(x)\lor Q(x))$ es V. Pero $\forall x\ P(x)$ es F (falla en 7) y $\forall x\ Q(x)$ es F (falla en 6), así que $\forall x\ P(x)\lor\forall x\ Q(x)$ es F.

(c) Como $vigente$ no contiene la variable $x$, en un dominio no vacío:

$$\begin{array}{l}
\forall x\ (responsable(x)\land vigente) \\
\quad\equiv \forall x\ responsable(x) \land vigente
\end{array}$$

El cuantificador no tiene nada que hacer sobre $vigente$, así que esta sale de su alcance sin cambiar el significado.

*Si falló: 2.3, Parte IV (en (b), el Error común de la IV.4).*

</details>

---

## Serie 4 — Traducir

**Ítem 7**

- (a) Con la Estrategia de la Parte III, traduzca «Todo cliente de la tienda ha comprado al menos un producto en oferta», con $cliente(x)$, $producto(y)$, $oferta(y)$ y $comprado(x,y)$.
- (b) Dominio: los proyectos de un semillero de investigación; $colaboraCon(x,y)$: «x colabora con y». Traduzca, con una condición de distinción, «existe un proyecto cuyos colaboradores no colaboran entre sí». Luego explique bajo qué condición la fórmula resulta verdadera por vacuidad.
- (c) La especificación de una red dice «Cada nodo está conectado a un servidor». Escriba sus dos lecturas con $nodo(x)$, $servidor(y)$ y $conectado(x,y)$, y diga qué tipo de ambigüedad tiene la frase.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a)

$$\begin{array}{l}
\forall x\ \Bigl(cliente(x) \rightarrow \exists y\ \bigl(producto(y) \\
\quad\land oferta(y)\land comprado(x,y)\bigr)\Bigr)
\end{array}$$

Dentro del $\exists y$ va $\land$, no $\rightarrow$.

(b)

$$\begin{array}{l}
\exists x\ \forall y\ \forall z\ \bigl(colaboraCon(x,y) \\
\quad\land colaboraCon(x,z)\land y\neq z \\
\quad\rightarrow \neg colaboraCon(y,z)\bigr)
\end{array}$$

Si el proyecto $x$ tiene menos de dos colaboradores distintos (ninguno o uno solo), el antecedente nunca se cumple y la fórmula es verdadera por vacuidad.

(c) Cada nodo con su servidor, quizá distinto:

$$\begin{array}{l}
\forall x\ \Bigl(nodo(x)\rightarrow\exists y\ \bigl(servidor(y) \\
\quad\land conectado(x,y)\bigr)\Bigr)
\end{array}$$

Un mismo servidor para todos los nodos:

$$\begin{array}{l}
\exists y\ \Bigl(servidor(y)\land\forall x\ \bigl(nodo(x) \\
\quad\rightarrow conectado(x,y)\bigr)\Bigr)
\end{array}$$

Es una ambigüedad **de alcance**: la frase no dice cuál cuantificador va afuera.

*Si falló (a): 2.3, Parte III. Si falló (b): 2.3, Parte VII (el caso límite). Si falló (c): 2.3, Parte V.*

</details>

**Ítem 8**

- (a) Dominio: las personas; $primerContacto(x,y)$: «y es la persona que primero le responde a x». Formalice «cada persona tiene una única persona que le responde primero» con $\exists!$ dentro del alcance de $\forall x$, y luego sin el símbolo $\exists!$.
- (b) Sean las mesas $\lbrace Mesa1,Mesa2,Mesa3\rbrace$, los meseros $\lbrace MeseroA,MeseroB\rbrace$ y $atiende(y,x)$: «el mesero y atendió la mesa x en algún momento del turno». La bitácora (puede haber más de un registro por mesa) dice: $MeseroA$ atendió $Mesa1$, $Mesa2$ y $Mesa3$, y $MeseroB$ atendió $Mesa2$. Con $x$ en las mesas y $y$ en los meseros, evalúe $\forall x\ \exists!\ y\ atiende(y,x)$, mesa por mesa.
- (c) Justifique si la fórmula siguiente expresa «cada persona tiene una única persona que le responde primero»:

  $$\begin{array}{l}
  \forall x\ \exists y\ \exists z\ \bigl(primerContacto(x,y) \\
  \quad\land primerContacto(x,z)\land z=y\bigr)
  \end{array}$$

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Con el atajo: $\forall x\ \exists!\ y\ primerContacto(x,y)$. Sin él:

$$\begin{array}{l}
\forall x\ \exists y\ \Bigl(primerContacto(x,y) \\
\quad\land \forall z\ \bigl(z\neq y \rightarrow \neg primerContacto(x,z)\bigr)\Bigr)
\end{array}$$

(b) **F**. $Mesa1$ y $Mesa3$ cumplen existencia y unicidad (solo $MeseroA$). $Mesa2$ cumple la existencia, pero **no la unicidad**: la atendieron $MeseroA$ y $MeseroB$. Una mesa que falla basta para refutar el $\forall x$.

(c) No. Basta que $x$ tenga una persona $y_0$ que le responde primero para cumplirla con $y=z=y_0$, y la fórmula nunca compara a $y_0$ con un segundo candidato distinto. No descarta que haya dos.

*Si falló (a) o (c): 2.3, Parte VIII (la unicidad anidada y su Error común). Si falló (b): 2.2, Parte I.*

</details>

---

## Serie 5 — Entrenamiento cruzado: negación anidada

*Mezcla con la [2.2]({{ '/lessons/mod2/clase7/' | relative_url }}) (negación de cuantificadores) y la [1.3]({{ '/lessons/mod1/clase3/' | relative_url }}) (leyes de De Morgan).*

**Ítem 9**

Niegue cada fórmula hasta que el $\neg$ quede pegado a cada predicado, con la negación de cuantificadores dos veces y la ley de De Morgan una vez.

- (a) $\forall x\ \exists y\ \bigl(reporta(x,y)\land activo(y)\bigr)$.
- (b)

  $$\begin{array}{l}
  \exists x\ \forall y\ \bigl(disponible(x,y) \\
  \quad\lor enMantenimiento(x,y)\bigr)
  \end{array}$$

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\exists x\ \forall y\ \bigl(\neg reporta(x,y)\lor\neg activo(y)\bigr)$.

(b)

$$\begin{array}{l}
\forall x\ \exists y\ \bigl(\neg disponible(x,y) \\
\quad\land\neg enMantenimiento(x,y)\bigr)
\end{array}$$

*Si falló: 2.2, Parte IV, y 2.3, Parte IV (la tabla de equivalencias).*

</details>

---

## Reto Final — La ruta del domiciliario

Un caso aplicado. La historia es solo el envoltorio: se resuelve con las herramientas formales de la lección.

Un domiciliario reparte pedidos en un barrio. Los clientes son $U_{cliente}=\lbrace C1,C2,C3,C4\rbrace$ y los repartidores, $U_{repartidor}=\lbrace R1,R2\rbrace$; $asignado(y,x)$: «el repartidor y tiene asignada la entrega al cliente x». La bitácora del día es $C1\to R1$, $C2\to R1$, $C3\to R2$ y $C4\to R1$.

**Ítem 10**

- (a) *(Traducir)* Formalice «cada cliente tiene un repartidor asignado» y «hay un repartidor que cubre a todos los clientes», y explique en una frase la diferencia.
- (b) *(Decidir el valor)* Evalúe las dos fórmulas con la bitácora.
- (c) *(Negar)* Niegue la que resultó falsa, hasta dejar el $\neg$ pegado a $asignado$, y diga la negación en palabras.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) «Cada cliente tiene un repartidor asignado»: $\forall x\in U_{cliente}\ \exists y\in U_{repartidor}\ asignado(y,x)$; el repartidor puede cambiar con el cliente. «Hay un repartidor que cubre a todos los clientes»: $\exists y\in U_{repartidor}\ \forall x\in U_{cliente}\ asignado(y,x)$; un mismo repartidor para todos. La segunda es mucho más exigente.

(b) La primera es **V**: los cuatro clientes tienen repartidor. La segunda es **F**: $R1$ cubre a $C1$, $C2$ y $C4$, pero no a $C3$; $R2$ solo cubre a $C3$.

(c)

$$\begin{array}{l}
\neg\exists y\in U_{repartidor} \\
\quad\forall x\in U_{cliente}\ asignado(y,x) \\
\equiv \forall y\in U_{repartidor} \\
\quad\exists x\in U_{cliente}\ \neg asignado(y,x)
\end{array}$$

«para cada repartidor hay al menos un cliente que no tiene asignado».

*Si falló (a): 2.3, Partes II y III. Si falló (b): 2.3, Parte VI. Si falló (c): 2.3, Parte IV, y 2.2, Parte IV.*

</details>

**Moraleja.** La diferencia entre «cada cliente atendido» y «un mismo repartidor que atiende a todos» no es un tecnicismo: es la diferencia entre un servicio que funciona, aunque repartido entre varios, y uno que dependería de una sola persona disponible siempre.

---

## Cierre — Autodiagnóstico

Compare cada respuesta escrita con la revelada y anote cuántos ítems de cada serie resolvió bien. Marque también si falló alguno en el que había declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---|:---|
| Calentamiento (alcance, equivalencia y orden) | 1: ___ de 1 | |
| Serie 1 (determinar el alcance) | 2: ___ de 1 | |
| Serie 2 (decidir el valor con cuantificadores anidados) | 3, 4, 5: ___ de 3 | |
| Serie 3 (aplicar y refutar equivalencias) | 6: ___ de 1 | |
| Serie 4 (traducir y distinguir ambigüedades) | 7, 8: ___ de 2 | |
| Serie 5 (negar con cuantificadores anidados) | 9: ___ de 1 | |
| Reto Final (traducir, decidir y negar sobre un mismo caso) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en el orden de $\forall$ y $\exists$ o en distribuir un cuantificador donde no se puede.

---

## Hoja de fórmulas y conceptos clave

| Concepto | Símbolo / fórmula | Lectura |
|:---|:---|:---|
| Alcance | Lo encerrado por el paréntesis o, sin paréntesis, la fórmula más pequeña que sigue al cuantificador | "Hasta dónde llega" el cuantificador |
| Libre vs. ligada | Ligada: dentro del alcance de un cuantificador de su misma variable. Libre: fuera del alcance de todo cuantificador de su variable | Solo se sustituye lo libre |
| Orden importa (tipos mixtos) | $\forall x\exists y\ P(x,y) \not\equiv \exists y\forall x\ P(x,y)$ | "Cada uno el suyo" vs. "al menos uno, común a todos" |
| Orden no importa (mismo tipo) | $\forall x\forall y\ P \equiv \forall y\forall x\ P$ ; $\exists x\exists y\ P\equiv\exists y\exists x\ P$ | Se puede reordenar libremente |
| Distribución válida | $\forall x\bigl(P(x)\land Q(x)\bigr)\equiv\forall xP(x)\land\forall xQ(x)$ ; $\exists x\bigl(P(x)\lor Q(x)\bigr)\equiv\exists xP(x)\lor\exists xQ(x)$ | $\forall$ con $\land$, $\exists$ con $\lor$ |
| Distribución inválida | $\forall x\bigl(P(x)\lor Q(x)\bigr)\not\equiv\forall xP(x)\lor\forall xQ(x)$ ; $\exists x\bigl(P(x)\land Q(x)\bigr)\not\equiv\exists xP(x)\land\exists xQ(x)$ | Requiere contraejemplo, no demostración |
| Tres ambigüedades | Sintáctica / de alcance / semántica | Agrupación / orden de cuantificadores / interpretación del mundo |
| Unicidad anidada (2.2 + 2.3) | $\forall x\ \exists!\ y\ P(x,y)$ | "Cada x tiene exactamente un y" |
| Negación anidada + De Morgan (1.3 + 2.2) | $\neg\forall x\exists y(P\land Q)\equiv\exists x\forall y(\neg P\lor\neg Q)$ | Negar cada cuantificador, luego De Morgan proposicional sobre lo interno |
| Un solo sentido | $\forall xP(x)\lor\forall xQ(x)\Rightarrow\forall x\bigl(P(x)\lor Q(x)\bigr)$ ; $\exists x\bigl(P(x)\land Q(x)\bigr)\Rightarrow\exists xP(x)\land\exists xQ(x)$ ; $\exists y\forall xP(x,y)\Rightarrow\forall x\exists yP(x,y)$ | La otra dirección no vale en general |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
