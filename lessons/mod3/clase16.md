---
layout: default
title: Dominio, rango, inversa y funciones
parent: Conjuntos y Relaciones
nav_order: 7
math: mathjax
has_children: true
---

![Built with AI](https://img.shields.io/badge/Built%20with-AI-blue.svg)

# 🗂️ Expediente Registro — Quién no ha comprado
{: .no_toc }
### Dominio y rango de una relación; relación inversa; relación identidad; funciones
{: .no_toc }

*Notas de clase — Matemáticas Discretas 1 · Módulo 3: Conjuntos y Relaciones*
*Universidad de Antioquia · Ingeniería de Sistemas*

---

## Cerrando el caso anterior

En la [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}) el equipo guardó el historial de compras como una relación $C \subseteq U \times K$ y lo mostró en un tablero, la matriz $M_C$:

$$C = \lbrace (\text{ana}, \text{termo}), (\text{ana}, \text{cuaderno}), (\text{carla}, \text{lápiz}), (\text{eva}, \text{termo}), (\text{frank}, \text{cuaderno})\rbrace $$

## El caso — tres preguntas sobre el historial

Con $U = \lbrace \text{ana}, \text{beto}, \text{carla}, \text{diego}, \text{eva}, \text{frank}\rbrace $ y $K = \lbrace \text{cuaderno}, \text{lápiz}, \text{mochila}, \text{termo}\rbrace $, llegan tres pedidos:

1. Mercadeo quiere escribirles a los usuarios que **no** han comprado nada, y saber qué producto no se ha vendido.
2. Bodega necesita la lista al revés: para cada producto, quién lo compró.
3. Cada usuario tiene además un plan de suscripción. Un analista propone tratar el historial de compras «como el plan»: un producto por usuario. ¿Se puede?

---

## Antes de comenzar — lo que ya debería saber

| Concepto | En una frase | De dónde viene |
|:---|:---|:---|
| Relación | Cualquier $R \subseteq A \times B$; $x \mathrel{R} y$ significa $(x, y) \in R$ | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte I |
| Matriz de una relación | Filas: elementos de $A$; columnas: elementos de $B$; 1 si el par está | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte II |
| Relación sobre $A$ | Un subconjunto de $A \times A$ | [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}), Parte III |
| Diferencia | $A - B$: los elementos de $A$ que no están en $B$ | [Clase 12]({{ '/lessons/mod3/clase12/' | relative_url }}), Parte II |
| Cuantificador de unicidad | $\exists!\, x\ P(x)$: existe **exactamente un** $x$ que cumple $P(x)$ | [Clase 07]({{ '/lessons/mod2/clase7/' | relative_url }}), Parte I |

**Al terminar esta clase, usted podrá:**

- **Calcular** el dominio, el rango y la inversa de una relación finita, y la relación identidad de un conjunto, y **comprobar** que la inversa intercambia el dominio y el rango.
- **Decidir** si una relación es una función, revisando la existencia y la unicidad y dando un testigo cuando falla (un elemento concreto de $A$ en el que falla la condición), **distinguir** el codominio del rango, y **decidir** si la inversa de una función es una función.

Las diapositivas de esta clase son las de [Relaciones (parte 1)]({{ '/assets/slides/clase15.pdf' | relative_url }}) (PDF), desde el dominio y el rango, y la definición de función de las de [Producto cartesiano y funciones]({{ '/assets/slides/clase14.pdf' | relative_url }}).

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Parte I — Dominio y rango de una relación

En una relación $R \subseteq A \times B$ puede haber elementos de $A$ de los que no sale ninguna flecha, y elementos de $B$ a los que no llega ninguna. El dominio y el rango dicen cuáles elementos **sí** participan.

> **Dominio y rango de una relación.** Sea $R \subseteq A \times B$.
>
> - El **dominio** de $R$ es el conjunto de las primeras componentes de sus pares:
>
>   $$\operatorname{dom}(R) = \lbrace x \in A \mid \exists y \in B,\ (x, y) \in R\rbrace $$
>
> - El **rango** de $R$ es el conjunto de las segundas componentes de sus pares:
>
>   $$\operatorname{ran}(R) = \lbrace y \in B \mid \exists x \in A,\ (x, y) \in R\rbrace $$
>
> Siempre $\operatorname{dom}(R) \subseteq A$ y $\operatorname{ran}(R) \subseteq B$.
{: .important }

**Ejemplo resuelto.** Sean $A = \lbrace 1, 2, 3, 4\rbrace $ (el conjunto de partida), $B = \lbrace a, b, c, d\rbrace $ (el de llegada) y $R = \lbrace (1, a), (1, c), (2, b), (4, b)\rbrace $. Con las filas $1, 2, 3, 4$ y las columnas $a, b, c, d$:

$$M_R = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \end{bmatrix}$$

1. $\operatorname{dom}(R) = \lbrace 1, 2, 4\rbrace $: son las filas con algún 1. La fila del 3 es toda ceros: del 3 no sale ninguna flecha.
2. $\operatorname{ran}(R) = \lbrace a, b, c\rbrace $: son las columnas con algún 1. La columna de la $d$ es toda ceros.
3. El 1 aparece en dos pares, pero en el dominio se escribe una sola vez: es un conjunto.

> **Error común — creer que el dominio de una relación es siempre todo $A$.** $A$ es el conjunto de **partida**; el dominio es solo la parte de $A$ que aparece en algún par. Aquí $A = \lbrace 1, 2, 3, 4\rbrace $, pero $\operatorname{dom}(R) = \lbrace 1, 2, 4\rbrace $. Los elementos que quedan por fuera son $A - \operatorname{dom}(R) = \lbrace 3\rbrace $.
{: .warning }

**Verifique usted mismo antes de seguir:** para la relación de la Clase 15 dada por $a + b = 4$, con $A = \lbrace 0, 1, 2, 3, 4\rbrace $ y $B = \lbrace 0, 1, 2, 3\rbrace $, halle el dominio y el rango.

<details markdown="1">
<summary>Ver respuesta</summary>

$R = \lbrace (1, 3), (2, 2), (3, 1), (4, 0)\rbrace $, así que $\operatorname{dom}(R) = \lbrace 1, 2, 3, 4\rbrace $ (el 0 no tiene pareja en $B$) y $\operatorname{ran}(R) = \lbrace 0, 1, 2, 3\rbrace = B$.

</details>

---

# Parte II — Relación inversa e identidad

> **Relación inversa.** Sea $R \subseteq A \times B$. La **inversa** de $R$ es la relación de $B$ en $A$ que se obtiene invirtiendo cada par:
>
> $$R^{-1} = \lbrace (y, x) \in B \times A \mid (x, y) \in R\rbrace $$
>
{: .important }

En el diagrama de flechas, la inversa voltea todas las flechas; en la matriz, las filas pasan a ser columnas (es la matriz traspuesta).

**Ejemplo resuelto.** Con la $R$ de la Parte I, se invierte cada par:

$$R^{-1} = \lbrace (a, 1), (c, 1), (b, 2), (b, 4)\rbrace \subseteq B \times A$$

<img src="{{ '/assets/images/lessons/mod3/clase16/inversa.svg' | relative_url }}" alt="Dos paneles. Izquierda, R de A = {1, 2, 3, 4} en B = {a, b, c, d}: flechas 1 a a, 1 a c, 2 a b y 4 a b; del 3 no sale ninguna y a la d no llega ninguna. Derecha, la inversa de B en A: las mismas flechas al revés, a a 1, c a 1, b a 2 y b a 4; de la d no sale ninguna y al 3 no llega ninguna." width="540" style="display: block; margin: 0 auto;">

| | Dominio | Rango |
|:---|:---|:---|
| $R$ | $\lbrace 1, 2, 4\rbrace $ | $\lbrace a, b, c\rbrace $ |
| $R^{-1}$ | $\lbrace a, b, c\rbrace $ | $\lbrace 1, 2, 4\rbrace $ |

El dominio y el rango se intercambiaron. Esa es una de cuatro propiedades que se cumplen siempre:

1. $(R^{-1})^{-1} = R$: invertir dos veces deja cada par como estaba.
2. $\operatorname{dom}(R^{-1}) = \operatorname{ran}(R)$ y $\operatorname{ran}(R^{-1}) = \operatorname{dom}(R)$.
3. Si $R$ es una relación sobre $A$, también $R^{-1}$ es una relación sobre $A$.
4. $(A \times B)^{-1} = B \times A$: al invertir todas las flechas posibles de $A$ en $B$ se obtienen todas las de $B$ en $A$.

**Verifique usted mismo antes de seguir:** sean $A = \lbrace 2, 3, 4\rbrace $, $B = \lbrace 2, 6, 8\rbrace $ y $R$ la relación de $A$ en $B$ dada por $(x, y) \in R$ si y solo si $x$ divide a $y$. Liste $R$ y $R^{-1}$, y describa $R^{-1}$ con palabras.

<details markdown="1">
<summary>Ver respuesta</summary>

$R = \lbrace (2, 2), (2, 6), (2, 8), (3, 6), (4, 8)\rbrace $ y $R^{-1} = \lbrace (2, 2), (6, 2), (8, 2), (6, 3), (8, 4)\rbrace $. En palabras: $(y, x) \in R^{-1}$ si y solo si $y$ es múltiplo de $x$. «Divide a», leído al revés, es «es múltiplo de».

</details>

> **Relación identidad.** La **identidad** sobre un conjunto $A$ relaciona cada elemento consigo mismo y con ningún otro:
>
> $$I_A = \lbrace (x, x) \mid x \in A\rbrace \subseteq A \times A$$
>
{: .important }

Para $A = \lbrace a, b, c\rbrace $, de los 9 pares de $A \times A$ se toman los que repiten el elemento: $I_A = \lbrace (a, a), (b, b), (c, c)\rbrace $. Su matriz tiene unos solo en la diagonal:

$$M_{I_A} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

Al invertir cada par $(x, x)$ queda el mismo par, así que $I_A^{-1} = I_A$. (Rosen la llama también *relación diagonal*.)

---

# Parte III — Funciones: exactamente una flecha por elemento

En algunas relaciones, de **cada** elemento de $A$ sale **exactamente una** flecha. Esas relaciones son las funciones.

> **Función.** Sean $A$ y $B$ conjuntos no vacíos. Una **función** $f$ de $A$ en $B$, que se escribe $f \colon A \to B$, es una relación $f \subseteq A \times B$ en la que cada elemento de $A$ está relacionado con exactamente un elemento de $B$:
>
> $$\forall a \in A\ \exists!\, b \in B,\ (a, b) \in f$$
>
> Ese único $b$ se escribe $f(a)$, la **imagen** de $a$. La condición tiene dos partes:
>
> - **Existencia:** de cada elemento de $A$ sale al menos una flecha. Es decir, $\operatorname{dom}(f) = A$.
> - **Unicidad:** de ningún elemento de $A$ salen dos flechas.
{: .important }

Para una función, $\operatorname{dom}(f) = A$ **es** la condición de existencia: a diferencia de una relación cualquiera, una función no deja elementos de $A$ sin imagen.

**Cómo decidirlo en cada escritura.** En el diagrama de flechas, de cada elemento de $A$ sale exactamente una flecha. En la matriz, cada **fila** tiene exactamente un 1. En la lista de pares, cada elemento de $A$ aparece exactamente una vez como primera componente.

**Ejemplo resuelto.** Sean $A = \lbrace p, q, r\rbrace $, $B = \lbrace 1, 2, 3, 4\rbrace $ y $f$ dada por $f(p) = 2$, $f(q) = 4$ y $f(r) = 2$. En $M_f$, las filas son $p, q, r$ y las columnas, $1, 2, 3, 4$:

$$f = \lbrace (p, 2), (q, 4), (r, 2)\rbrace \qquad M_f = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 1 & 0 & 0 \end{bmatrix}$$

1. **Existencia:** $p$, $q$ y $r$ tienen imagen. Cada fila de $M_f$ tiene algún 1.
2. **Unicidad:** ninguno tiene dos imágenes. Ninguna fila tiene dos unos.
3. Que $p$ y $r$ tengan la misma imagen, 2, está permitido: la unicidad mira las flechas que **salen** de cada elemento, no las que llegan.

De los $3 \cdot 4 = 12$ pares de $A \times B$, la función elige 3, uno por cada elemento de $A$.

**¿Cuál es función?** Con las relaciones de la Clase 15:

| Relación | ¿Función? | Por qué |
|:---|:---:|:---|
| $R_4 = \lbrace (0, a), (1, a)\rbrace $, de $\lbrace 0, 1\rbrace $ en $\lbrace a\rbrace $ | Sí | Cada elemento tiene exactamente una imagen |
| $R_2 = \lbrace (0, a)\rbrace $, de $\lbrace 0, 1\rbrace $ en $\lbrace a\rbrace $ | No | Falla la existencia: el 1 no tiene imagen |
| $\lbrace (0, a), (0, b), (1, a), (2, b)\rbrace $, de $\lbrace 0, 1, 2\rbrace $ en $\lbrace a, b\rbrace $ | No | Falla la unicidad: el 0 tiene dos imágenes, $a$ y $b$ |
| $a + b = 4$, de $\lbrace 0, \dots, 4\rbrace $ en $\lbrace 0, \dots, 3\rbrace $ | No | Falla solo la existencia: el 0 no tiene imagen. La unicidad sí se cumple |
| Divisibilidad sobre $\lbrace 1, 2, 3, 4\rbrace $ | No | Falla la unicidad: el 1 divide a los cuatro números |
| La hora siguiente, sobre $\lbrace 1, \dots, 12\rbrace $ | Sí | Cada hora tiene exactamente una hora siguiente |

> **Error común — revisar solo la unicidad.** Una definición que circula dice: «una función es una relación en la que ningún par tiene el mismo primer elemento». Eso garantiza la unicidad, pero no la existencia. Con $A = \lbrace p, q, r\rbrace $, la relación $\lbrace (p, 2), (q, 4)\rbrace $ no repite primeros elementos y **no** es una función de $A$ en $B$: $r$ no tiene imagen.
{: .warning }

> **Error común — exigir imágenes distintas.** Que dos elementos tengan la misma imagen, como $f(p) = f(r) = 2$, no rompe la unicidad. Lo que está prohibido es que **un** elemento tenga **dos** imágenes.
{: .warning }

> **Duda frecuente — ¿«dominio» significa siempre lo mismo?** No; depende de dónde se use:
>
> - en la lógica de predicados ([Clase 07]({{ '/lessons/mod2/clase7/' | relative_url }})), el **dominio de discurso** es el conjunto donde toman valores las variables de $\forall x$ y $\exists x$;
> - en una relación $R \subseteq A \times B$, $\operatorname{dom}(R)$ es la parte de $A$ que aparece en algún par, y puede ser más pequeña que $A$;
> - en una función $f \colon A \to B$, el dominio es todo $A$, porque eso exige la existencia.
>
> Por eso, en una relación conviene llamar a $A$ el **conjunto de partida**: en una función, conjunto de partida y dominio coinciden.
{: .note }

---

# Parte IV — Codominio, rango e inversa de una función

> **Codominio y rango de una función.** Sea $f \colon A \to B$. El conjunto $B$ es el **codominio** de $f$: donde deben estar las imágenes. El **rango** de $f$ es el conjunto de las imágenes que efectivamente toma:
>
> $$\operatorname{ran}(f) = \lbrace f(a) \mid a \in A\rbrace \subseteq B$$
>
{: .important }

En el ejemplo de la Parte III, el codominio es $B = \lbrace 1, 2, 3, 4\rbrace $ y el rango es $\operatorname{ran}(f) = \lbrace 2, 4\rbrace $: a 1 y a 3 no llega ninguna flecha.

> **Error común — confundir el codominio con el rango.** El codominio es todo el conjunto de llegada; el rango es solo la parte a la que efectivamente llega la función. El rango siempre es un subconjunto del codominio, pero no tiene por qué ser igual a él.
{: .warning }

**Ejemplo resuelto — municipios y departamentos.** Sean $M = \lbrace \text{Medellín}, \text{Envigado}, \text{Cali}, \text{Yumbo}\rbrace $, $D = \lbrace \text{Antioquia}, \text{Valle del Cauca}, \text{Santander}\rbrace $ y $f \colon M \to D$ la función que asigna a cada municipio su departamento.

<img src="{{ '/assets/images/lessons/mod3/clase16/municipios.svg' | relative_url }}" alt="Dos paneles. Izquierda, f de los municipios M en los departamentos D: Medellín y Envigado van a Antioquia, Cali y Yumbo van a Valle del Cauca; de cada municipio sale exactamente una flecha y a Santander no llega ninguna. Derecha, la inversa de D en M: de Antioquia salen dos flechas, a Medellín y a Envigado; de Valle del Cauca otras dos, a Cali y a Yumbo; y de Santander ninguna." width="700" style="display: block; margin: 0 auto;">

1. $f$ es una función: cada municipio pertenece a exactamente un departamento.
2. Su codominio es $D$ y su rango, $\operatorname{ran}(f) = \lbrace \text{Antioquia}, \text{Valle del Cauca}\rbrace $: a Santander no llega ninguna flecha.
3. La inversa $f^{-1} \subseteq D \times M$ es una relación, pero **no** es una función de $D$ en $M$. Falla la unicidad, porque Antioquia tiene dos imágenes, y falla la existencia, porque Santander no tiene ninguna.

Los elementos de $M$ son **municipios**, no nombres. Si fueran nombres, dos municipios que se llamen igual en departamentos distintos le darían dos imágenes al mismo nombre, y la relación dejaría de ser una función. Rosen trae un ejemplo de este tipo, con dos ciudades de Estados Unidos que se llaman igual.

**Ejemplo resuelto — una inversa que falla dos veces.** Sean $A = \lbrace -2, -1, 0, 1, 2\rbrace $, $B = \lbrace 0, 1, 2, 3, 4\rbrace $ y $g \colon A \to B$ dada por $g(x) = 2\lvert x \rvert$:

$$g = \lbrace (-2, 4), (-1, 2), (0, 0), (1, 2), (2, 4)\rbrace $$

$g$ es una función, con rango $\lbrace 0, 2, 4\rbrace $. Su inversa, $g^{-1} = \lbrace (4, -2), (2, -1), (0, 0), (2, 1), (4, 2)\rbrace $, no es una función de $B$ en $A$: el 2 tiene dos imágenes, $-1$ y $1$, y el 1 y el 3 no tienen ninguna. Con la misma regla sobre los números reales pasa lo mismo: la gráfica de $y = 2\lvert x \rvert$ es una «V», y la de la inversa, una «V» acostada que pasa por $(2, 1)$ y $(2, -1)$.

La inversa de una función **puede** ser una función, pero hay que comprobarlo de nuevo. La relación «hora siguiente» de la Clase 15 sí la tiene: su inversa, «hora anterior», le da a cada hora exactamente una imagen. La identidad $I_A$ también: es una función de $A$ en $A$ y es su propia inversa.

> **Error común — suponer que la inversa de una función es una función.** Invertir las flechas no conserva la existencia ni la unicidad: en $f^{-1}$, un departamento puede tener varios municipios o ninguno. Siempre hay que revisar las dos condiciones en la inversa.
{: .warning }

**Verifique usted mismo antes de seguir:** sean $A = \lbrace 1, 2, 3\rbrace $, $B = \lbrace x, y\rbrace $ y $h = \lbrace (1, x), (2, y), (3, x)\rbrace $. ¿Es $h$ una función de $A$ en $B$? ¿Cuál es su rango? ¿Es $h^{-1}$ una función de $B$ en $A$?

<details markdown="1">
<summary>Ver respuesta</summary>

$h$ sí es una función: cada elemento de $A$ aparece exactamente una vez como primera componente. Su rango es $\lbrace x, y\rbrace = B$. $h^{-1} = \lbrace (x, 1), (y, 2), (x, 3)\rbrace $ no es una función de $B$ en $A$: falla la unicidad, porque $x$ tiene dos imágenes, 1 y 3.

</details>

---

# 🗂️ Expediente Registro — quién no ha comprado

*Este bloque aplica —no explica— lo visto en la clase.*

**Pedido 1: quiénes no han comprado y qué no se ha vendido.** $\operatorname{dom}(C) = \lbrace \text{ana}, \text{carla}, \text{eva}, \text{frank}\rbrace $, así que mercadeo les escribe a $U - \operatorname{dom}(C) = \lbrace \text{beto}, \text{diego}\rbrace $. $\operatorname{ran}(C) = \lbrace \text{cuaderno}, \text{lápiz}, \text{termo}\rbrace $, así que el producto sin vender es $K - \operatorname{ran}(C) = \lbrace \text{mochila}\rbrace $. Son las filas y la columna de ceros del tablero.

**Pedido 2: la lista de bodega.** Es la inversa, de $K$ en $U$:

$$C^{-1} = \lbrace (\text{termo}, \text{ana}), (\text{cuaderno}, \text{ana}), (\text{lápiz}, \text{carla}), (\text{termo}, \text{eva}), (\text{cuaderno}, \text{frank})\rbrace $$

El termo lo compraron ana y eva; el cuaderno, ana y frank.

**Pedido 3: ¿el historial es «como el plan»?** El plan de suscripción es una relación de $U$ en $N = \lbrace \text{básico}, \text{plus}, \text{pro}\rbrace $:

$$P = \lbrace (\text{ana}, \text{plus}), (\text{beto}, \text{básico}), (\text{carla}, \text{plus}), (\text{diego}, \text{básico}), (\text{eva}, \text{plus}), (\text{frank}, \text{básico})\rbrace $$

- $P$ **es** una función de $U$ en $N$: cada usuario tiene exactamente un plan. Su rango, $\lbrace \text{básico}, \text{plus}\rbrace $, no es todo el codominio: nadie tiene el plan pro. Y $P^{-1}$ no es una función: el plan plus tiene tres usuarios y el pro, ninguno.
- $C$ **no** es una función de $U$ en $K$. Falla la unicidad, porque ana compró dos productos, y falla la existencia, porque beto y diego no compraron ninguno. El analista no puede guardar el historial con un producto por usuario.

> **Conexión con computación — un diccionario es una función.** En Python, un `dict` asigna a cada clave exactamente un valor: es una función del conjunto de sus claves en el de sus valores. Cada entrada `clave: valor` guarda el par $(\text{clave}, \text{valor})$, y para que el diccionario sea una función de $A$ en $B$ sus claves deben ser todo $A$. Por eso el plan cabe en un diccionario y el historial no; para el historial hace falta un diccionario de listas (cada usuario con la lista de lo que compró) o un conjunto de pares.
>
> ```python
> U = ["ana", "beto", "carla", "diego", "eva", "frank"]
> C = {("ana", "termo"), ("ana", "cuaderno"),
>      ("carla", "lapiz"), ("eva", "termo"),
>      ("frank", "cuaderno")}
>
> dom = lambda R: {x for x, _ in R}
> ran = lambda R: {y for _, y in R}
> inv = lambda R: {(y, x) for x, y in R}
>
> def es_funcion(R, A):
>     # existencia y unicidad: cada a de A aparece
>     # exactamente una vez como primera componente
>     return all(sum(1 for x, _ in R if x == a) == 1
>                for a in A)
>
> assert set(U) - dom(C) == {"beto", "diego"}
> termo = {u for k, u in inv(C) if k == "termo"}
> assert termo == {"ana", "eva"}
> assert dom(inv(C)) == ran(C)
> assert not es_funcion(C, U)
>
> plan = {"ana": "plus", "beto": "basico",
>         "carla": "plus", "diego": "basico",
>         "eva": "plus", "frank": "basico"}
> P = set(plan.items())
> assert es_funcion(P, U)
> assert ran(P) == {"basico", "plus"}  # nadie: "pro"
> assert not es_funcion(inv(P), ["basico", "plus", "pro"])
> ```
>
{: .note }

Queda una relación más en el caso: quién sigue a quién en la tienda, una relación sobre $U$. ¿Alguien se sigue a sí mismo? Si ana sigue a beto, ¿beto sigue a ana? Si ana sigue a beto y beto a carla, ¿ana sigue a carla? Esas preguntas son las **propiedades** de las relaciones, el tema de la [próxima clase]({{ '/lessons/mod3/clase17/' | relative_url }}).

---

## Resumen de bolsillo

| Concepto | Regla | Cuidado con |
|:---|:---|:---|
| Dominio y rango de $R \subseteq A \times B$ | Primeras y segundas componentes de los pares | $\operatorname{dom}(R)$ puede ser más pequeño que $A$ |
| Inversa | $R^{-1} = \lbrace (y, x) \mid (x, y) \in R\rbrace \subseteq B \times A$ | Intercambia dominio y rango; la matriz se traspone |
| Identidad | $I_A = \lbrace (x, x) \mid x \in A\rbrace $ | Unos solo en la diagonal; $I_A^{-1} = I_A$ |
| Función $f \colon A \to B$ | $\forall a \in A\ \exists!\, b \in B,\ (a, b) \in f$: existencia y unicidad | Revisar las dos; dos elementos con la misma imagen está permitido |
| Codominio y rango de $f$ | Codominio: $B$; rango: $\lbrace f(a) \mid a \in A\rbrace $ | El rango puede ser más pequeño que el codominio |
| Inversa de una función | Es una relación; puede no ser función | Revisar de nuevo existencia y unicidad |

## Ejercicios propuestos

Las respuestas están en el solucionario, justo debajo. Cuando termine, pase a la [Autoevaluación]({{ '/lessons/mod3/clase16_autoevaluacion/' | relative_url }}), que cubre esta clase y la [Clase 15]({{ '/lessons/mod3/clase15/' | relative_url }}).

**P1.** Sean $A = \lbrace 1, 2, 3, 4, 5\rbrace $, $B = \lbrace x, y, z\rbrace $ y $R = \lbrace (2, x), (2, z), (5, x)\rbrace $. Halle $\operatorname{dom}(R)$, $\operatorname{ran}(R)$, $A - \operatorname{dom}(R)$ y $R^{-1}$.

**P2.** Con $A = \lbrace 1, 2, 3\rbrace $, escriba $I_A$ y $A \times A - I_A$. ¿Cuántos pares tiene cada uno?

**P3.** Sea $A = \lbrace 1, 2, 3\rbrace $. Diga si cada relación sobre $A$ es una función de $A$ en $A$; si no lo es, diga qué condición falla y dé un testigo. (a) $\lbrace (1, 2), (2, 3), (3, 1)\rbrace $; (b) $\lbrace (1, 1), (2, 1)\rbrace $; (c) $\lbrace (1, 1), (1, 2), (2, 2), (3, 3)\rbrace $; (d) $\lbrace (1, 3), (2, 3), (3, 3)\rbrace $.

**P4.** En las funciones de P3, halle el rango y diga si la inversa es una función.

<details markdown="1">
<summary><b>Solucionario — presione aquí para ver las respuestas</b></summary>
<br>

**P1.** $\operatorname{dom}(R) = \lbrace 2, 5\rbrace $, $\operatorname{ran}(R) = \lbrace x, z\rbrace $, $A - \operatorname{dom}(R) = \lbrace 1, 3, 4\rbrace $ y $R^{-1} = \lbrace (x, 2), (z, 2), (x, 5)\rbrace $.

**P2.** $I_A = \lbrace (1, 1), (2, 2), (3, 3)\rbrace $, con 3 pares, y $A \times A - I_A = \lbrace (1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)\rbrace $, con $9 - 3 = 6$ pares.

**P3.** (a) Sí. (b) No: falla la existencia, el 3 no tiene imagen. (c) No: falla la unicidad, el 1 tiene dos imágenes, 1 y 2. (d) Sí: que los tres tengan la misma imagen está permitido.

**P4.** (a) Rango $\lbrace 1, 2, 3\rbrace $; su inversa, $\lbrace (2, 1), (3, 2), (1, 3)\rbrace $, sí es una función. (d) Rango $\lbrace 3\rbrace $; su inversa, $\lbrace (3, 1), (3, 2), (3, 3)\rbrace $, no es una función: el 3 tiene tres imágenes, y el 1 y el 2 no tienen ninguna.

</details>

## Referencias
{: .no_toc }

- **Rosen, K. H.** *Discrete Mathematics and Its Applications* (8.ª ed.). McGraw-Hill, 2018. Capítulo 2, sección 2.3: *"Functions"* (definiciones 1 y 2: función, *domain*, *codomain*, *range* o *image*); capítulo 9, sección 9.1: *"Relations and Their Properties"* (ejemplo 2, una relación que no es función; la relación inversa aparece en los ejercicios) y sección 9.4 (relación diagonal). Rosen no usa una notación propia para el dominio y el rango de una relación; otros textos escriben el rango de una función como $\operatorname{Im}(f)$ o $f(A)$.
- Las [diapositivas de la Clase 15]({{ '/assets/slides/clase15.pdf' | relative_url }}) (dominio, rango, inversa e identidad) y las de la [Clase 14]({{ '/assets/slides/clase14.pdf' | relative_url }}) (definición de función).

Si el acceso a internet es limitado, no necesita consultar estas fuentes: el contenido de este documento es suficiente.

---

*Declaración de uso de IA: este documento se elaboró con asistencia de modelos de IA (Claude y Gemini) a partir de las notas de clase del curso. La revisión del profesor está pendiente y se hará al completar los cuatro módulos. Los resultados matemáticos se verificaron con scripts de Python.*
