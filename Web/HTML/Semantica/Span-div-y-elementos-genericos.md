---
title: "Span, Div y Elementos Genéricos"
categoria: HTML
subcategoria: Semantica
nivel: basico
fecha: 2026-06-03
tags: [html, span, div, elementos genericos, html5]
---

# Span, Div y Elementos Genéricos

## ¿Qué es?

`<div>` y `<span>` son los contenedores genéricos de HTML. Carecen de significado semántico por sí mismos: no transmiten información sobre el tipo de contenido que contienen, a diferencia de `<article>`, `<nav>` o `<header>`. Su propósito es puramente estructural: agrupar otros elementos para aplicar estilos con CSS o manipularlos con JavaScript.

La diferencia fundamental entre ambos es su comportamiento de display: `<div>` es un elemento de bloque (ocupa todo el ancho disponible y genera un salto de línea antes y después), mientras que `<span>` es un elemento en línea (se integra en el flujo del texto sin interrumpirlo). Esta distinción los hace complementarios: `<div>` para agrupar secciones completas, `<span>` para marcar fragmentos dentro de un párrafo o línea de texto.

Con la llegada de HTML5 y sus elementos semánticos (`<section>`, `<article>`, `<nav>`, `<header>`, `<footer>`, `<main>`, `<aside>`), el uso de `<div>` debe reservarse exclusivamente para casos donde ningún otro elemento semántico encaje. Un uso excesivo de `<div>` (conocido como "divitis") perjudica la accesibilidad y el SEO.

## Sintaxis

```html
<!-- div como contenedor de bloque para un grupo de elementos -->
<div class="tarjeta">
    <h3>Título de la tarjeta</h3>
    <p>Descripción del contenido de la tarjeta.</p>
    <button>Acción</button>
</div>

<!-- div usado exclusivamente como wrapper de estilo (sin alternativa semántica) -->
<div class="wrapper">
    <main>...</main>
    <aside>...</aside>
</div>

<!-- span para marcar texto en línea -->
<p>La palabra <span class="destacado" lang="en">accessibility</span> es clave en desarrollo web.</p>

<!-- span para aplicar estilo a un fragmento sin romper la línea -->
<p>Precio: <span class="precio-original tachado">$99.99</span> <span class="precio-oferta">$49.99</span></p>
```

## Ejemplo práctico

Un layout de tarjetas donde `<div>` se usa solo cuando no hay alternativa semántica:

```html
<!-- Correcto: div para layout grid sin semántica específica -->
<div class="grid-tarjetas">
    <article class="tarjeta">
        <h2>Noticia 1</h2>
        <p>Contenido de la noticia...</p>
    </article>

    <article class="tarjeta">
        <h2>Noticia 2</h2>
        <p>Contenido de la noticia...</p>
    </article>
</div>

<!-- Span para destacar texto -->
<p>Estado del servidor: <span class="estado estado-activo">Operativo</span></p>
<p>Última actualización: <span class="fecha">2026-06-03 14:30 UTC</span></p>
```

## Buenas prácticas

- Antes de usar `<div>`, preguntarse si existe un elemento semántico más adecuado (`<section>`, `<article>`, `<nav>`, `<header>`, `<footer>`, `<main>`, `<aside>`).
- Usar `<span>` exclusivamente para marcar porciones de texto en línea con fines de estilo o manipulación JS, nunca para estructura.
- Evitar el abuso de `<div>` anidados sin propósito semántico claro (la "divitis").
- No usar `<div>` para crear botones o enlaces interactivos; usar `<button>` o `<a>` que ya proporcionan accesibilidad nativa (focus, teclado, roles ARIA implícitos).

## Recursos
- [MDN - Elemento div](https://developer.mozilla.org/es/docs/Web/HTML/Element/div)
- [MDN - Elemento span](https://developer.mozilla.org/es/docs/Web/HTML/Element/span)
- [MDN - Elementos en bloque vs en línea](https://developer.mozilla.org/es/docs/Web/HTML/Inline_elements)
