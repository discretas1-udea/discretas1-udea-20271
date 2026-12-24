---
layout: default
title: Autoevaluación 7 - 2.2 Sobre los cuantificadores
parent: 2.2 Sobre los cuantificadores
nav_order: 1
math: mathjax
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Autoevaluación — Sobre los cuantificadores
{: .no_toc }
### Matemáticas Discretas 1 · Módulo 2: Lógica Cuantificacional
{: .no_toc }

*Complemento de práctica de: [2.2 Sobre los cuantificadores]({{ '/lessons/mod2/clase7/' | relative_url }})*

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

- (a) Dada la afirmación «Hay exactamente un servidor caído en la red», ¿cuál cuantificador es el adecuado para formalizarla: $\exists$, $\forall$ o $\exists!$? Justifique en una frase.
- (b) En un dominio finito, ¿el cuantificador $\forall$ se comporta como una conjunción gigante o como una disyunción gigante? ¿Y el $\exists$?
- (c) En un dominio no vacío, ¿es posible que $\forall x\ P(x)$ sea verdadera y $\exists x\ P(x)$ sea falsa? Responda «posible» o «nunca».

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\exists!$: la afirmación exige existencia **y** unicidad, no solo «al menos uno».

(b) $\forall$ se comporta como una conjunción ($\land$) gigante; $\exists$, como una disyunción ($\lor$) gigante.

(c) Nunca: en un dominio no vacío, $\forall x\ P(x)\Rightarrow\exists x\ P(x)$.

*Si falló (a): 2.2, Parte I. Si falló (b): 2.2, Parte III. Si falló (c): 2.2, Parte II.*

</details>

---

## Serie 1 — El cuantificador de unicidad

**Ítem 2**

- (a) Sea el dominio $D=\lbrace 10,11,12,\dots,20\rbrace $ y $R(x)$: «x es múltiplo de 9». ¿Es verdadera $\exists!\ x\ R(x)$? Justifique verificando existencia y unicidad.
- (b) Sea el dominio $\lbrace 1,2,\dots,15\rbrace $ y $Q(x)$: «x es múltiplo de 4». ¿Es verdadera $\exists!\ x\ Q(x)$? Si es falsa, exhiba dos testigos distintos que rompan la unicidad.
- (c) Sea el dominio $U=\lbrace E1,E2,E3,E4,E5\rbrace $ (cinco estudiantes) y $perfecto(x)$: «x obtuvo la nota máxima en el examen». La tabla de resultados muestra: $E1$: no, $E2$: sí, $E3$: no, $E4$: no, $E5$: no. Determine si $\exists!\ x\ perfecto(x)$ es verdadera, verificando existencia y unicidad.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Verdadera. Existencia: $18$ es múltiplo de $9$. Unicidad: es el único en el rango ($9$ y $27$ quedan fuera).

(b) Falsa. Hay tres testigos ($4$, $8$ y $12$); basta exhibir dos, por ejemplo $4$ y $8$, para romper la unicidad.

(c) Verdadera. Existencia: $E2$ cumple. Unicidad: ningún otro estudiante cumple. Testigo: $E2$.

*Si falló (a), (b) o (c): 2.2, Parte I (en (b), el Error común: un testigo no basta).*

</details>

---

**Ítem 3**

Depuración. Considere el enunciado «Exactamente un administrador tiene acceso root al servidor», con dominio los usuarios del servidor, $admin(x)$: «x es administrador» y $root(x)$: «x tiene acceso root». Se proponen tres formalizaciones; solo una es correcta.

(A) $\exists x\ \bigl(admin(x)\land root(x)\bigr)$

(B)

$$\begin{array}{l}
\exists x\Bigl(admin(x)\land root(x) \\
\quad\land\forall y\bigl((admin(y)\land root(y))\rightarrow y=x\bigr)\Bigr)
\end{array}$$

(C) $\forall x\ \bigl(admin(x)\rightarrow root(x)\bigr)$

- (a) a (c): para cada una, (A), (B) y (C), explique por qué es correcta o cuál es el error exacto que contiene.
- (d) Un sistema de reservas exige que, para cada franja horaria, $\exists!\ x\ reservada(x)$, con dominio las salas del edificio. Explique qué garantiza esta política y qué consecuencia operacional tendría relajarla a $\exists x\ reservada(x)$.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (A) es incorrecta: solo garantiza la existencia, no la unicidad; es el error de confundir $\exists$ con $\exists!$.

(b) (B) es correcta: es la forma desarrollada de $\exists!\ x\ \bigl(admin(x)\land root(x)\bigr)$ de la Parte I.

(c) (C) es incorrecta: es una forma A («todo administrador tiene root»), otra afirmación; no dice nada de unicidad ni exige que exista alguno.

(d) $\exists!$ garantiza que exactamente una sala queda reservada por franja: ni cero (siempre hay un lugar asignado) ni más de una. Relajarla a $\exists x\ reservada(x)$ permitiría asignar la misma franja a dos o más salas a la vez, sin saber cuál es la vigente.

*Si falló (a) a (d): 2.2, Parte I (la forma desarrollada y el Error común).*

</details>

---

## Serie 2 — El dominio decide el valor de verdad

**Ítem 4**

- (a) Proponga un contraejemplo que demuestre que $\forall x\in\mathbb{R},\ 2x\geq x+1$ es falsa.
- (b) Sea $P(x)$: «$x^2 \leq 9$». Determine el valor de verdad de $\forall x\ P(x)$ en el dominio $\lbrace -3,-2,-1,0,1,2,3\rbrace $ y en el dominio $\mathbb{Z}$. Explique el cambio.
- (c) Sea el dominio $\lbrace 5,6,7,8,9\rbrace $ y $P(x)$: «x es mayor que 5». Determine el valor de verdad de $\forall x\ P(x)$, de $\exists x\ P(x)$ y de $\exists!\ x\ P(x)$. ¿Su resultado es consistente con que nunca se dan $\forall$ verdadera y $\exists$ falsa?
- (d) Un compañero afirma: «$\forall x\in\mathbb{R},\ 2x>x$ es verdadera, porque con $x=3$ da $6>3$». ¿Tiene razón? Justifique.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $x_0=0$ (o cualquier $x<1$): $2\cdot 0=0$ y $0+1=1$; $0\geq 1$ es falso.

(b) En $\lbrace -3,\dots,3\rbrace $: verdadera (los siete elementos cumplen). En $\mathbb{Z}$: falsa, con contraejemplo $x=4$ ($16\leq 9$ es falso). El predicado no cambió: el dominio $\mathbb{Z}$ trae elementos mayores que $3$ o menores que $-3$, que el primer dominio no tenía. Un dominio finito como $\lbrace -4,\dots,4\rbrace $ también la haría falsa.

(c) $\forall x\ P(x)$ es falsa ($5$ no es mayor que $5$). $\exists x\ P(x)$ es verdadera ($6$, $7$, $8$ y $9$ lo cumplen). La combinación (F, V) es posible: es consistente. $\exists!\ x\ P(x)$ es falsa: hay cuatro testigos, falla la unicidad.

(d) No. Un caso que cumple solo confirma un $\exists$; para el $\forall$ hace falta un argumento que valga para cualquier real. Y no lo hay: con $x_0=0$, $0>0$ es falso (sirve cualquier $x\leq 0$). La afirmación es **falsa**.

*Si falló (a) o (b): 2.2, Parte II. Si falló (c): 2.2, Partes I y II. Si falló (d): 2.2, Parte V (la Duda de $P(2)$ y la Estrategia).*

</details>

---

**Ítem 5**

- (a) Proponga dos dominios distintos, cada uno con al menos 3 elementos, y un predicado $V(x)$ de su elección, tales que en el primero $\forall x\ V(x)$ y $\exists x\ V(x)$ sean ambas verdaderas, y en el segundo $\exists x\ V(x)$ sea verdadera y $\forall x\ V(x)$ sea falsa. Justifique con la tabla de combinaciones de la Parte II.
- (b) Sea $P(x)$: «$x^2 \leq 4$». Encuentre un contraejemplo en $\mathbb{R}$ que refute $\forall x\in\mathbb{R},\ P(x)$. Luego proponga un dominio finito de al menos cuatro elementos donde $\forall x\ P(x)$ sea verdadera, y escríbala como conjunción sin cuantificadores.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Respuesta de referencia (otras propuestas que cumplan las condiciones también son correctas): dominio 1 $=\lbrace 2,4,6\rbrace $, $V(x)$: «x es par»; los tres son pares, así que $\forall$ y $\exists$ son ambas V. Dominio 2 $=\lbrace 2,3,5\rbrace $, el mismo $V(x)$; solo el $2$ es par: $\exists$ es V (testigo $2$) y $\forall$ es F (falla en $3$ y en $5$).

(b) $x_0=3$: $9\leq 4$ es falso (sirve cualquier $x>2$ o $x<-2$). Dominio $\lbrace -2,-1,0,1,2\rbrace $: $P(-2)\land P(-1)\land P(0)\land P(1)\land P(2)$; los cinco términos son verdaderos.

*Si falló (a): 2.2, Parte II. Si falló (b): 2.2, Partes II y III.*

</details>

---

## Serie 3 — Conjunción, disyunción y negación

**Ítem 6**

- (a) Sea el dominio $U=\lbrace S1,S2,S3,S4\rbrace $ (cuatro servidores) y $disponible(x)$: «x está disponible». Escriba $\forall x\ disponible(x)$ y $\exists x\ disponible(x)$ como conjunción y disyunción, sin cuantificadores.
- (b) Sea el dominio $U=\lbrace a,b\rbrace $ y $R(x)$: «x cumple la política de seguridad». Escriba $\forall x\ R(x)$ como conjunción, niegue esa conjunción con De Morgan proposicional ([1.3]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte II) y verifique que el resultado coincide con $\exists x\ \neg R(x)$.
- (c) Sea el dominio $U=\lbrace L1,L2,L3\rbrace $ (tres enlaces de red) y $activo(x)$: «el enlace x está activo». Traduzca «todos los enlaces están activos», exprésela como conjunción, y niegue la fórmula con De Morgan cuantificacional; verifique que el resultado equivale a negar la conjunción con De Morgan proposicional.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a)

$$\begin{array}{l}
\forall x\ disponible(x) \equiv \\
\quad disponible(S1)\land disponible(S2) \\
\quad\land disponible(S3)\land disponible(S4)
\end{array}$$

$$\begin{array}{l}
\exists x\ disponible(x) \equiv \\
\quad disponible(S1)\lor disponible(S2) \\
\quad\lor disponible(S3)\lor disponible(S4)
\end{array}$$

(b) $\forall x\ R(x)\equiv R(a)\land R(b)$. Su negación es $\neg R(a)\lor\neg R(b)$. Por la Parte III aplicada al predicado $\neg R$, esa disyunción es exactamente $\exists x\ \neg R(x)$.

(c) $\forall x\ activo(x)$, que es $activo(L1)\land activo(L2)\land activo(L3)$. Su negación es $\exists x\ \neg activo(x)$, que coincide con $\neg activo(L1)\lor\neg activo(L2)\lor\neg activo(L3)$, obtenido al negar la conjunción.

*Si falló (a): 2.2, Parte III. Si falló (b) o (c): 2.2, Partes III y IV.*

</details>

---

**Ítem 7**

- (a) Niegue $\forall x\ \bigl(H(x) \rightarrow \neg K(x)\bigr)$, simplificando hasta que el $\neg$ quede pegado al predicado.
- (b) Niegue $\exists x\in\mathbb{Z}\ (x^2=5)$ y $\forall x\in\mathbb{R}\ (x^2\geq 0)$, hasta que el $\neg$ desaparezca dentro del operador de relación. Diga el valor de verdad de cada negación.
- (c) Con el dominio de los sensores de temperatura de una planta, $D(x)$: «x está defectuoso» y $F(x)$: «x genera una alerta falsa», traduzca «Todo sensor de temperatura defectuoso genera una alerta falsa» e identifique la forma aristotélica. Luego niegue la fórmula y tradúzcala de vuelta a lenguaje natural.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) $\exists x\ \bigl(H(x) \land K(x)\bigr)$.

(b) $\neg\ \exists x\in\mathbb{Z}\ (x^2=5)\equiv\forall x\in\mathbb{Z}\ (x^2\neq 5)$: **verdadera**, porque ningún entero tiene cuadrado $5$ ($2^2=4$ y $3^2=9$). $\neg\ \forall x\in\mathbb{R}\ (x^2\geq 0)\equiv\exists x\in\mathbb{R}\ (x^2<0)$: **falsa**, porque el cuadrado de un real nunca es negativo.

(c) Forma A: $\forall x\ (D(x)\rightarrow F(x))$. Negación: $\exists x\ (D(x)\land\neg F(x))$, «existe un sensor de temperatura defectuoso que no genera una alerta falsa».

*Si falló (a) o (b): 2.2, Parte IV (en (b), la Duda de «mayor que»). Si falló (c): 2.2, Partes IV y VI.*

</details>

---

**Ítem 8**

Con el dominio de los estudiantes de la facultad, $R(x)$: «x tomó Lógica y Representación I» y $F(x)$: «x reprobó el examen de admisión a prácticas», niegue el enunciado «Algún estudiante que tomó Lógica y Representación I reprobó el examen de admisión a prácticas». Muestre la traducción, la aplicación de las leyes de De Morgan cuantificacionales y el reconocimiento final como un condicional universal.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

Traducción: $\exists x\ (R(x)\land F(x))$. Negación:

$$\begin{array}{l}
\forall x\ \neg(R(x)\land F(x)) \equiv \forall x\ (\neg R(x)\lor\neg F(x)) \\
\quad\equiv \forall x\ (R(x)\rightarrow\neg F(x))
\end{array}$$

Es decir: «ningún estudiante que tomó Lógica y Representación I reprobó el examen de admisión a prácticas».

*Si falló: 2.2, Parte IV (el ejemplo del político).*

</details>

---

## Serie 4 — Traducir

**Ítem 9**

- (a) Traduzca «Todos los sensores del laboratorio están calibrados» con dos universos: (i) los sensores del laboratorio; (ii) todos los dispositivos del laboratorio. Use $S(x)$: «x es un sensor» y $C(x)$: «x está calibrado».
- (b) Con el universo de todos los dispositivos del laboratorio, $S(x)$: «x es un sensor», $D(x)$: «x está defectuoso» y $A(x)$: «x genera una alerta», se proponen dos traducciones de «Cualquier sensor que esté defectuoso genera una alerta»: $\forall x\ \bigl(S(x)\land D(x)\land A(x)\bigr)$ y $\exists x\ \bigl((S(x)\land D(x))\rightarrow A(x)\bigr)$. Diga por qué falla cada una y escriba la correcta.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) (i) $\forall x\ C(x)$: el universo ya dice «sensor». (ii) $\forall x\ \bigl(S(x)\rightarrow C(x)\bigr)$: el predicado que filtra vuelve, con $\rightarrow$ bajo $\forall$.

(b) $\forall x\ (S\land D\land A)$ exige que **todo** dispositivo sea un sensor defectuoso con alerta: es falsa apenas haya, por ejemplo, una cámara. $\exists x\ ((S\land D)\rightarrow A)$ es verdadera con cualquier dispositivo que no sea un sensor defectuoso, aunque ningún sensor defectuoso genere alerta. La correcta es una regla universal: $\forall x\ \bigl((S(x)\land D(x))\rightarrow A(x)\bigr)$.

*Si falló (a): 2.2, Parte VI. Si falló (b): 2.2, Parte VII (el Error común de los cachivaches).*

</details>

---

## Reto Final — El Pastorcito Mentiroso

Un caso aplicado. La historia es solo el envoltorio: se resuelve con las herramientas formales de la lección, sin anidar cuantificadores.

El pastorcito gritó «¡Lobo!» dos veces sin que fuera cierto, y los cinco aldeanos del pueblo, $U=\lbrace A1,A2,A3,A4,A5\rbrace $, corrieron ambas veces a ayudar. A la tercera, el lobo apareció de verdad. Esta vez, la tabla de quién acudió fue distinta:

| Aldeano | ¿Acudió a la alarma real? |
|:---:|:---:|
| A1 | No |
| A2 | No |
| A3 | No |
| A4 | Sí |
| A5 | No |

**Ítem 10**

- (a) *(Unicidad)* Sea $acudio(x)$: «x acudió a la alarma real». Con la tabla, determine si $\exists!\ x\ acudio(x)$ es verdadera, verificando existencia y unicidad.
- (b) *(Dependencia del dominio)* El pueblo se divide en dos barrios: Barrio Alto $=\lbrace A1,A4\rbrace $ y Barrio Bajo $=\lbrace A2,A3,A5\rbrace $. Con la misma tabla, evalúe $\exists x\ acudio(x)$ tomando como universo solo el Barrio Alto, y luego solo el Barrio Bajo. ¿Cambia el valor de verdad de la misma fórmula según el barrio? Explique por qué.
- (c) *(Construcción, modificación mínima)* El jefe del pueblo quiere que, en la próxima alarma, deje de cumplirse $\exists!\ x\ acudio(x)$. Retomando la tabla, modifique el valor de un **solo** aldeano para lograrlo. Indique cuál aldeano cambia, a qué valor, y explique en una frase por qué ese cambio mínimo basta.

> ✍️ *Antes de ver la respuesta: escriba su resultado, aunque no esté seguro.*
>
> _______________________

> 🎯 *Nivel de confianza antes de revelar*: Alto / Medio / Bajo

<details markdown="1">
<summary>Ver respuesta final</summary>

(a) Verdadera. Existencia: $A4$ acudió. Unicidad: ningún otro aldeano acudió. Testigo: $A4$.

(b) Barrio Alto: verdadera (testigo $A4$). Barrio Bajo: falsa (ninguno de $A2$, $A3$, $A5$ acudió). El predicado y sus valores por aldeano no cambiaron: cambió el universo sobre el que se cuantifica.

(c) Sirve cualquiera de los cinco cambios: $A4$ de «Sí» a «No» (cero testigos: falla la existencia), o cualquier otro aldeano de «No» a «Sí» (segundo testigo: falla la unicidad). En los cinco casos, $\exists!\ x\ acudio(x)$ pasa de V a F.

*Si falló (a) o (c): 2.2, Parte I. Si falló (b): 2.2, Parte II.*

</details>

**Moraleja.** Solo un aldeano de cinco le creyó a tiempo la última vez: una soledad que el propio $\exists!$ deja ver con precisión. Y si alguien pregunta «¿acudió alguien?», la respuesta correcta depende por completo de a qué barrio se le pregunte: la credibilidad perdida no se reparte de manera uniforme.

---

## Cierre — Autodiagnóstico

Para cada serie, cuente cuántos ítems resolvió bien y marque si falló alguno habiendo declarado confianza alta.

| Serie (objetivo de la lección) | Ítems y aciertos | ¿Falló alguno con confianza alta? |
|:---|:---:|:---:|
| Calentamiento (reconocer los cuantificadores) | 1: ___ de 1 | |
| Serie 1 (unicidad: existencia y unicidad) | 2, 3: ___ de 2 | |
| Serie 2 (decidir el valor de verdad según el dominio) | 4, 5: ___ de 2 | |
| Serie 3 (conjunción, disyunción y negación) | 6, 7, 8: ___ de 3 | |
| Serie 4 (traducir con un universo restringido o amplio) | 9: ___ de 1 | |
| Reto Final (unicidad y dominio sobre un mismo caso) | 10: ___ de 1 | |

**Señal de alerta útil.** Si en algún ítem declaró confianza **alta** y la respuesta no coincidió, ese es el punto más importante para repasar: no es que no sepa el tema, es que cree saberlo, y ese es el error que más cuesta en un parcial. Repase la Parte que indica el «Si falló» de ese ítem, sobre todo si fue en dar por verdadera una $\exists!$ con un solo testigo o un $\forall$ con un solo caso.

---

## Hoja de fórmulas y conceptos clave

| Concepto | Símbolo / fórmula | Lectura |
|:---|:---|:---|
| Unicidad | $\exists!\ x\ P(x) \equiv \exists x\bigl(P(x)\land\forall y(P(y)\rightarrow y=x)\bigr)$ | "Existe exactamente un x que cumple P" |
| Método del contraejemplo | Encontrar $x_0$ tal que $P(x_0)$ es falso | Refuta $\forall x\ P(x)$ con un solo caso |
| Método del testigo | Encontrar $x_0$ tal que $P(x_0)$ es verdadero | Confirma $\exists x\ P(x)$ con un solo caso |
| $\forall$ como $\land$ (dominio finito) | $\forall x\ P(x) \equiv P(x_1)\land\cdots\land P(x_n)$ | Todos a la vez |
| $\exists$ como $\lor$ (dominio finito) | $\exists x\ P(x) \equiv P(x_1)\lor\cdots\lor P(x_n)$ | Al menos uno |
| Negación de cuantificadores | $\neg\forall x\ P(x)\equiv\exists x\ \neg P(x)$ ; $\neg\exists x\ P(x)\equiv\forall x\ \neg P(x)$ | Cambia el cuantificador, niega el interior |
| Combinación imposible | $\forall x\ P(x)=V$ y $\exists x\ P(x)=F$ **nunca ocurre** (dominio no vacío) | $\forall x\ P(x)\Rightarrow\exists x\ P(x)$ |

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*

*Las referencias a obras y personajes de la cultura popular se usan con fines pedagógicos; sus derechos pertenecen a sus titulares.*
