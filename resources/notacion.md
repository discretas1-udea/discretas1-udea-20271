---
layout: default
title: Notación del curso
parent: Recursos
nav_order: 4
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# Notación del curso
{: .no_toc }

*Matemáticas Discretas 1 · Recursos*

Esta página reúne los símbolos del curso: qué significa cada uno, en qué lección y parte se define y qué confusión evita. Todas las lecciones usan esta misma notación. Si un libro o una página de internet escribe algo distinto, aquí está la equivalencia.

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Lógica proposicional

| Significado | Dónde se define | Notación |
|:---|:---|:---|
| Proposiciones en la teoría; al traducir un texto se usan letras propias, con su diccionario | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte I, «El lenguaje formal» | $p, q, r, s$ |
| Negación, conjunción y disyunción | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Parte II | $\neg p,\ p \land q,\ p \lor q$ |
| Disyunción exclusiva, condicional y bicondicional | [1.1 Proposiciones, lenguaje formal y jerarquía de operadores]({{ '/lessons/mod1/clase1/' | relative_url }}), Partes II (la exclusiva) y III | $p \oplus q,\ p \rightarrow q,\ p \leftrightarrow q$ |
| Equivalencia lógica: las dos fórmulas tienen el mismo valor de verdad en todas las asignaciones | [1.3 Equivalencia lógica y variantes del condicional]({{ '/lessons/mod1/clase3/' | relative_url }}), Parte I | $P \equiv Q$ |
| «Por lo tanto»: la conclusión de un argumento | [Validez e inferencia (tablas vs reglas)]({{ '/lessons/mod1/clase5/' | relative_url }}), Parte I | $\therefore$ |

**Errores que evita esta notación**

- **$\leftrightarrow$ no es $\equiv$.** $p \leftrightarrow q$ es una fórmula: un conectivo dentro del lenguaje, que puede ser verdadera o falsa. $P \equiv Q$ es una afirmación **sobre** dos fórmulas: dice que $P \leftrightarrow Q$ es una tautología. No se intercambian.
- **$\oplus$ tiene dos usos.** En lógica es la disyunción exclusiva; en conjuntos, la diferencia simétrica (abajo). Se corresponden: $x \in A \oplus B$ si y solo si $(x \in A) \oplus (x \in B)$. El contexto dice cuál es.

## Lógica cuantificacional

| Significado | Dónde se define | Notación |
|:---|:---|:---|
| Universo de discurso: el conjunto sobre el que varían las variables. Se declara antes de traducir | [Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte II | $x \in U$ |
| Cuantificador universal y existencial | [Introducción a la lógica cuantificacional]({{ '/lessons/mod2/clase6/' | relative_url }}), Parte III | $\forall x\ P(x),\ \exists x\ P(x)$ |

**Errores que evita esta notación**

- **Sin universo, la fórmula no dice nada preciso.** $\forall x\ (x > 0)$ es verdadera si $U$ son los enteros positivos y falsa si $U$ son los enteros.
- **La negación cambia el cuantificador** (leyes de De Morgan para cuantificadores): $\neg \forall x\ P(x) \equiv \exists x\ \neg P(x)$ y $\neg \exists x\ P(x) \equiv \forall x\ \neg P(x)$.

## Conjuntos

| Significado | Dónde se define | Notación |
|:---|:---|:---|
| Pertenencia y no pertenencia | [Conjuntos: noción y representación]({{ '/lessons/mod3/clase10/' | relative_url }}), Parte II | $a \in A,\ a \notin A$ |
| Conjunto por comprensión: «los $x$ tales que $P(x)$» | [Conjuntos: noción y representación]({{ '/lessons/mod3/clase10/' | relative_url }}), Parte III | $\lbrace x \mid P(x)\rbrace $ |
| Subconjunto | [Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte II | $A \subseteq B$ |
| Subconjunto propio: $A \subseteq B$ y $A \neq B$ | [Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte III | $A \subset B$ |
| Conjunto vacío | [Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte V | $\varnothing = \lbrace \, \rbrace $ |
| Cardinalidad: el número de elementos distintos de un conjunto finito | [Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VII | $\lvert A \rvert$ |
| Conjunto potencia: todos los subconjuntos de $A$ | [Relaciones entre conjuntos y conjunto potencia]({{ '/lessons/mod3/clase11/' | relative_url }}), Parte VIII | $\mathcal{P}(A)$ |
| Unión e intersección | [Operaciones entre conjuntos e identidades]({{ '/lessons/mod3/clase12/' | relative_url }}), Parte I | $A \cup B,\ A \cap B$ |
| Diferencia y complemento respecto del universo $U$ | [Operaciones entre conjuntos e identidades]({{ '/lessons/mod3/clase12/' | relative_url }}), Parte II | $A - B,\ A'$ |
| Diferencia simétrica: lo que está en uno de los dos, pero no en ambos | [Operaciones entre conjuntos e identidades]({{ '/lessons/mod3/clase12/' | relative_url }}), Parte III | $A \oplus B$ |

**Errores que evita esta notación**

- **$\in$ no es $\subseteq$.** $a \in A$ habla de un elemento; $\lbrace a\rbrace \subseteq A$, de un conjunto. Con $A = \lbrace 1, 2\rbrace $: $1 \in A$ y $\lbrace 1\rbrace \subseteq A$, pero $\lbrace 1\rbrace \notin A$.
- **$\subset$ es estricto.** En este curso $A \subset B$ excluye $A = B$. Algunos textos usan $\subset$ con el sentido de $\subseteq$: revise la convención antes de leerlos.
- **$\varnothing$ no es $\lbrace \varnothing\rbrace $.** $\lvert \varnothing \rvert = 0$ y $\lvert \lbrace \varnothing\rbrace  \rvert = 1$. Además, $\varnothing$ es un conjunto: para decir que un elemento no existe se escribe «no existe», no $\varnothing$.
- **El complemento se escribe $A'$.** Otros textos escriben $A^c$ o $\overline{A}$; es lo mismo. $A - B$ también aparece como $A \setminus B$.
- **La barra vertical tiene dos lecturas.** En $\lbrace x \mid P(x)\rbrace $ se lee «tal que»; en $a \mid b$ (abajo), «divide a». Y las barras de $\lvert A \rvert$ son otra cosa: la cardinalidad.

## Relaciones y órdenes

| Significado | Dónde se define | Notación |
|:---|:---|:---|
| Par ordenado y producto cartesiano | [N-tuplas y producto cartesiano]({{ '/lessons/mod3/clase14/' | relative_url }}), Parte I (par) y Parte III (producto) | $(a, b),\ A \times B$ |
| Relación de $A$ en $B$: un subconjunto de $A \times B$, que suele darse por una propiedad $P(x, y)$ | [Relaciones: definición, representaciones y conteo]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte I | $R \subseteq A \times B$ |
| Matriz de una relación | [Relaciones: definición, representaciones y conteo]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte II | $M_R$ |
| «$a$ divide a $b$»: $b$ es múltiplo de $a$, con $a \neq 0$ | La relación, en [Relaciones: definición, representaciones y conteo]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III; el símbolo, desde [Relaciones de orden parcial y total]({{ '/lessons/mod3/clase19/' | relative_url }}) | $a \mid b,\ a \nmid b$ |
| Relación inversa y relación identidad | [Dominio, rango, inversa y funciones]({{ '/lessons/mod3/clase16/' | relative_url }}), Parte II | $R^{-1},\ I_A$ |
| Función de $A$ en $B$ | [Dominio, rango, inversa y funciones]({{ '/lessons/mod3/clase16/' | relative_url }}), Parte III | $f : A \to B$ |
| Orden parcial: «$x$ precede a $y$»; orden estricto; poset | [Relaciones de orden parcial y total]({{ '/lessons/mod3/clase19/' | relative_url }}), Parte II | $x \preceq y,\ x \prec y,\ (A, \preceq)$ |
| Supremo e ínfimo de un subconjunto $B$ | [Elementos extremos y cotas]({{ '/lessons/mod3/clase21/' | relative_url }}), Parte IV | $\sup B,\ \inf B$ |

**Errores que evita esta notación**

- **$(a, b)$ no es $\lbrace a, b\rbrace $.** En el par importa el orden: $(1, 2) \neq (2, 1)$, mientras que $\lbrace 1, 2\rbrace  = \lbrace 2, 1\rbrace $.
- **Al invertir los pares se invierten también los conjuntos.** Si $R \subseteq A \times B$, entonces $R^{-1} \subseteq B \times A$: $(x, y) \in R$ si y solo si $(y, x) \in R^{-1}$.
- **$\preceq$ no es $\leq$.** $\preceq$ es un orden parcial cualquiera: en $(\lbrace 2, 3\rbrace , \mid)$ ni $2 \preceq 3$ ni $3 \preceq 2$. Y $x \prec y$ quiere decir $x \preceq y$ y $x \neq y$.
- **$\sup B$ puede no estar en $B$.** Se busca entre las cotas superiores, en todo el conjunto ordenado. Lo mismo vale para $\inf B$, entre las cotas inferiores.

## Referencias
{: .no_toc }

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill. Notación de lógica (cap. 1), conjuntos (cap. 2) y relaciones (cap. 9).

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
