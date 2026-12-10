---
layout: home
title: Matemáticas Discretas I
nav_order: 1
nav_exclude: true
permalink: /:path/
seo:
  type: Course
  name: Matematicas Discretas I
---

<div class="alert alert-info" role="alert">
  <strong>📢 Próximo Evento:</strong> Inicio de clases la semana del [Fecha]. Revisar el <a href="schedule">Cronograma</a>.
</div>

# Bienvenidos al curso

Este es el sitio oficial del curso **Matemáticas Discretas I** para Ingeniería de Sistemas de la Universidad de Antioquia ({{ site.semester }}). Aquí encontrarán el material de clase, talleres, fechas de evaluación y lecturas recomendadas.

Las matemáticas discretas son la base de la computación: desde la lógica que ejecuta un procesador hasta los grafos que estructuran las redes sociales.

<div style="display: flex; gap: 10px; margin: 20px 0;">
  <a href="about" class="btn btn-primary">📄 Ver Syllabus y Notas</a>
  <a href="calendar" class="btn btn-success">📅 Ver Cronograma Semanal</a>
  <a href="lessons" class="btn btn-outline-primary">📚 Lecciones</a>
</div>

---

## ¿Por dónde empezar?

1) Ve a **[Lessons](lessons/)** y abre la **Clase 1**.  
2) Revisa el **[Cronograma Semanal](calendar)** para ubicarte por semanas.  
3) Antes de cada sesión: lee la guía, intenta los ejercicios y llega con preguntas.

{: .highlight }
**Regla de oro del curso:** no buscamos "respuestas rápidas", buscamos **razonamientos verificables**.

## Para arrancar con energía: ansiedad matemática

{: .highlight }
Este video de **TED-Ed** se titula **“Why do people get so anxious about math?”** (*¿Por qué la gente se pone tan ansiosa con las matemáticas?*), presentado por **Orly Rubinsten**.

Verás que:
- La **ansiedad matemática** es real y puede afectar el rendimiento.
- No significa que "seas malo": la ansiedad consume tu **memoria de trabajo**.
- Influyen experiencias previas y la **presión por responder rápido**.
- Hay estrategias concretas: **respiración**, **escribir preocupaciones**, **actividad física** y **mentalidad de crecimiento**.

<div style="max-width: 900px; margin: 1rem auto;">
  <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; border-radius: 12px;">
    <iframe
      src="https://www.youtube-nocookie.com/embed/7snnRaC4t5c"
      title="TED-Ed: Why do people get so anxious about math? — Orly Rubinsten"
      style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe>
  </div>
</div>

{: .note }
**Mini-reto (opcional):** escribe en 3 líneas:  
1) ¿Qué situación te genera más ansiedad? 
2) ¿Qué estrategia vas a probar esta semana? 
3) ¿Qué evidencia te dirá que funcionó?


## Qué vas a aprender

- Formalizar oraciones y argumentos con **lógica proposicional** y **cuantificacional**.
- Diferenciar **verdad** de **validez** y comprobar validez por modelos/reglas.
- Demostrar resultados con técnicas clásicas (directa, contradicción, casos, etc.).
- Trabajar con **conjuntos, relaciones, orden parcial** y **diagramas de Hasse**.
- Simplificar con **álgebra booleana**, formas normales y tablas de verificación.
- Conectar lógica con **circuitos** y **sistemas numéricos** (sumadores).

## Contenido del curso

A continuación encontrarás las clases organizadas por módulos.

### Módulo 1 — Lógica (Semanas 1–8)

- Empieza en **[Lessons](lessons/)**

### Módulo 2 — Conjuntos y relaciones (Semanas 9–11)

- Se habilitará en el calendario del curso a medida que avancemos.

### Módulo 3 — Álgebra booleana y sistemas numéricos (Semanas 12–14)

- Se habilitará en el calendario del curso a medida que avancemos.

---

## ¿Necesitas el programa oficial?
- **About / Syllabus:** [ver aquí](about/)
- **Microcurrículo (PDF):** [descargar aquí]({{ '/assets/pdf/2508207_matematicas_discretas_i.pdf' | relative_url }})


<!--
# Just the Class

Just the Class is a GitHub Pages template developed for the purpose of quickly deploying course websites. In addition to serving plain web pages and files, it provides a boilerplate for:

- [announcements](announcements.md),
- a [course calendar](calendar.md),
- a [staff](staff.md) page,
- and a weekly [schedule](schedule.md).

Just the Class is a template that extends the popular [Just the Docs](https://github.com/just-the-docs/just-the-docs) theme, which provides a robust and thoroughly-tested foundation for your website. Just the Docs include features such as:

- automatic [navigation structure](https://just-the-docs.github.io/just-the-docs/docs/navigation-structure/),
- instant, full-text [search](https://just-the-docs.github.io/just-the-docs/docs/search/) and page indexing,
- and a set of [UI components](https://just-the-docs.github.io/just-the-docs/docs/ui-components) and authoring [utilities](https://just-the-docs.github.io/just-the-docs/docs/utilities).

## Getting Started

Getting started with Just the Class is simple.

1. Create a [new repository based on Just the Class](https://github.com/kevinlin1/just-the-class/generate).
1. Update `_config.yml` and `README.md` with your course information. [Be sure to update the url and baseurl](https://mademistakes.com/mastering-jekyll/site-url-baseurl/).
1. Configure a [publishing source for GitHub Pages](https://help.github.com/en/articles/configuring-a-publishing-source-for-github-pages). Your course website is now live!
1. Edit and create `.md` [Markdown files](https://guides.github.com/features/mastering-markdown/) to add more content pages.

Just the Class has been used by instructors at Stanford University ([CS 161](https://stanford-cs161.github.io/winter2021/)), UC Berkeley ([Data 100](https://ds100.org/fa21/)), UC Santa Barbara ([CSW8](https://ucsb-csw8.github.io/s22/)), Northeastern University ([CS4530/5500](https://neu-se.github.io/CS4530-CS5500-Spring-2021/)), and Carnegie Mellon University ([17-450/17-950](https://cmu-crafting-software.github.io/)). Share your course website and find more examples in the [show and tell discussion](https://github.com/kevinlin1/just-the-class/discussions/categories/show-and-tell)!

### Local development environment

Just the Class requires no special Jekyll plugins and can run on GitHub Pages' standard Jekyll compiler. To setup a local development environment, clone your template repository and follow the GitHub Docs on [Testing your GitHub Pages site locally with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll).
-->