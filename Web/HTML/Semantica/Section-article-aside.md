---
title: "Section, Article y Aside"
categoria: HTML
subcategoria: Semantica
nivel: intermedio
fecha: 2026-06-03
tags: [html, semantica, section, article, aside, html5]
---

# Section, Article y Aside

## ¿Qué es?

`<section>`, `<article>` y `<aside>` son elementos semánticos introducidos en HTML5 que reemplazan el uso genérico de `<div>` para estructurar el contenido de forma significativa. Aunque visualmente pueden comportarse igual por defecto, su valor reside en la información que transmiten a buscadores y tecnologías asistivas.

`<section>` agrupa contenido temáticamente relacionado dentro de una página. Se recomienda que incluya un encabezado (`<h2>`-`<h6>`) que describa la sección. No debe usarse como contenedor genérico de estilo; si solo necesitas un wrapper para CSS, usa un `<div>`.

`<article>` representa una pieza de contenido independiente y autocontenida, que podría distribuirse o republicarse por sí sola sin perder sentido: una entrada de blog, un comentario, una noticia, un producto en un catálogo. Puede contener sus propias `<section>` internas.

`<aside>` contiene contenido tangencial o complementario al contenido principal, como barras laterales, biografías de autor, enlaces relacionados, o publicidad. El contenido dentro de `<aside>` debe estar relacionado con el contenido circundante, pero no ser esencial para su comprensión.

## Sintaxis

```html
<main>
    <article>
        <header>
            <h1>Cómo Aprender HTML Semántico</h1>
            <p>Publicado el <time datetime="2026-06-03">3 de junio de 2026</time></p>
        </header>

        <section>
            <h2>¿Por qué usar HTML semántico?</h2>
            <p>El HTML semántico mejora la accesibilidad, el SEO y la mantenibilidad del código...</p>
        </section>

        <section>
            <h2>Casos de uso comunes</h2>
            <p>Veamos ejemplos prácticos donde los elementos semánticos marcan la diferencia...</p>
        </section>
    </article>

    <aside>
        <h3>Sobre el autor</h3>
        <p>María López es desarrolladora frontend con 10 años de experiencia...</p>

        <h3>Artículos relacionados</h3>
        <ul>
            <li><a href="/accesibilidad-web">Guía de Accesibilidad Web</a></li>
            <li><a href="/html5-novedades">Novedades de HTML5</a></li>
        </ul>
    </aside>
</main>
```

## Ejemplo práctico

Un blog con múltiples artículos, cada uno con sus secciones:

```html
<article>
    <h1>Guía de CSS Grid</h1>
    <p>Publicado por Ana García</p>

    <section>
        <h2>Conceptos básicos</h2>
        <p>CSS Grid Layout es un sistema bidimensional...</p>
    </section>

    <section>
        <h2>Propiedades del contenedor</h2>
        <p>Las propiedades principales son <code>grid-template-columns</code>...</p>
    </section>
</article>

<article>
    <h1>Introducción a Flexbox</h1>
    <p>Publicado por Carlos Ruiz</p>

    <section>
        <h2>Eje principal y eje cruzado</h2>
        <p>Flexbox trabaja en una dimensión a la vez...</p>
    </section>
</article>
```

## Buenas prácticas

- Usar `<section>` solo cuando el contenido tenga un tema o propósito cohesionado, y siempre acompañarlo de un encabezado.
- Usar `<article>` para contenido que tenga sentido por sí mismo fuera del contexto de la página.
- No anidar `<aside>` dentro de contenido con el que no tenga relación directa.
- Evitar usar `<section>` como sustituto de `<div>`; si el agrupamiento es meramente visual, `<div>` sigue siendo la opción correcta.

## Recursos
- [MDN - Elemento section](https://developer.mozilla.org/es/docs/Web/HTML/Element/section)
- [MDN - Elemento article](https://developer.mozilla.org/es/docs/Web/HTML/Element/article)
- [MDN - Elemento aside](https://developer.mozilla.org/es/docs/Web/HTML/Element/aside)
