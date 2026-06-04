---
title: "Header, Nav y Footer"
categoria: HTML
subcategoria: Semantica
nivel: intermedio
fecha: 2026-06-03
tags: [html, semantica, header, nav, footer, html5]
---

# Header, Nav y Footer

## ¿Qué es?

`<header>`, `<nav>` y `<footer>` son elementos de seccionamiento de HTML5 que definen zonas con roles específicos dentro de una página o sección. A diferencia de `<div>`, estos elementos comunican su propósito tanto al navegador como a tecnologías asistivas y motores de búsqueda.

`<header>` representa contenido introductorio o de navegación para su ancestro más cercano. Puede usarse a nivel de página (con el logo, título del sitio y navegación principal) o dentro de un `<article>` o `<section>` (con el título y metadatos de esa sección). No debe confundirse con `<head>`, que es el contenedor invisible de metadatos del documento.

`<nav>` delimita bloques de enlaces de navegación principales. No todos los grupos de enlaces necesitan `<nav>`; su uso está reservado para la navegación primaria, la tabla de contenidos, breadcrumbs, o paginación. Los lectores de pantalla pueden saltar directamente a los bloques `<nav>`, agilizando la experiencia de navegación.

`<footer>` representa el pie de página o de sección. Típicamente contiene información de autoría, copyright, enlaces a documentos legales, información de contacto, y enlaces de navegación secundarios.

## Sintaxis

```html
<body>
    <header>
        <a href="/">
            <img src="logo.svg" alt="Mi Sitio Web">
        </a>
        <nav aria-label="Navegación principal">
            <ul>
                <li><a href="/">Inicio</a></li>
                <li><a href="/servicios">Servicios</a></li>
                <li><a href="/blog">Blog</a></li>
                <li><a href="/contacto">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <header>
                <h1>Título del Artículo</h1>
                <p>Por <a href="/autores/maria">María López</a></p>
                <time datetime="2026-06-03">3 de junio de 2026</time>
            </header>
            <p>Contenido del artículo...</p>
        </article>
    </main>

    <footer>
        <p>&copy; 2026 Mi Sitio Web. Todos los derechos reservados.</p>
        <nav aria-label="Enlaces legales">
            <a href="/privacidad">Política de privacidad</a>
            <a href="/terminos">Términos de uso</a>
        </nav>
    </footer>
</body>
```

## Ejemplo práctico

Un `header` de sitio con navegación y un `footer` completo:

```html
<header>
    <strong>TechBlog</strong>
    <nav aria-label="Principal">
        <a href="/">Inicio</a>
        <a href="/articulos">Artículos</a>
        <a href="/tutoriales">Tutoriales</a>
    </nav>
</header>

<footer>
    <section>
        <h2>Contacto</h2>
        <p>Email: info@techblog.com</p>
    </section>
    <section>
        <h2>Redes Sociales</h2>
        <a href="https://twitter.com/techblog">Twitter</a>
        <a href="https://github.com/techblog">GitHub</a>
    </section>
    <p><small>&copy; 2026 TechBlog</small></p>
</footer>
```

## Buenas prácticas

- El `<header>` y `<footer>` principales deben ser hijos directos de `<body>`, no de otros elementos de seccionamiento, para mantener claridad estructural.
- Usar `aria-label` en `<nav>` cuando hay múltiples bloques de navegación en la misma página (navegación principal, breadcrumbs, footer legal, etc.).
- No abusar de `<header>` y `<footer>` dentro de cada `<section>`; solo incluirlos si realmente aportan información introductoria o de cierre significativa.
- El `<footer>` a nivel de página debe contener información que aplique a todo el sitio, no solo a una sección concreta.

## Recursos
- [MDN - Elemento header](https://developer.mozilla.org/es/docs/Web/HTML/Element/header)
- [MDN - Elemento nav](https://developer.mozilla.org/es/docs/Web/HTML/Element/nav)
- [MDN - Elemento footer](https://developer.mozilla.org/es/docs/Web/HTML/Element/footer)
