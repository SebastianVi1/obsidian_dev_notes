---
title: "Listas Ordenadas y Desordenadas"
categoria: HTML
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [html, listas, ul, ol, li, dl, dt, dd]
---

# Listas Ordenadas y Desordenadas

## ¿Qué es?

HTML ofrece tres tipos principales de listas: las desordenadas (`<ul>`), que muestran elementos con viñetas; las ordenadas (`<ol>`), que numeran secuencialmente cada ítem; y las listas de definición (`<dl>`), que emparejan términos con sus descripciones. Cada tipo responde a una necesidad semántica distinta.

Las listas son uno de los elementos más versátiles de HTML. Más allá de su uso obvio para enumerar ítems, se emplean en menús de navegación, galerías, líneas de tiempo, y cualquier colección de elementos relacionados. Los lectores de pantalla anuncian el tipo de lista y la cantidad de elementos, lo que mejora significativamente la experiencia de usuarios con discapacidad visual.

Es importante elegir el tipo de lista según el significado del contenido, no según su apariencia visual. El estilo (viñetas, números, iconos) se controla con CSS mediante `list-style-type`.

## Sintaxis

```html
<!-- Lista desordenada — cuando el orden no importa -->
<ul>
    <li>Manzanas</li>
    <li>Peras</li>
    <li>Naranjas</li>
</ul>

<!-- Lista ordenada — cuando la secuencia es relevante -->
<ol>
    <li>Precalentar el horno a 180°C</li>
    <li>Mezclar harina y azúcar</li>
    <li>Hornear durante 30 minutos</li>
</ol>

<!-- Lista de definición — términos y descripciones -->
<dl>
    <dt>HTML</dt>
    <dd>Lenguaje de marcado para estructurar páginas web.</dd>
    <dt>CSS</dt>
    <dd>Lenguaje de estilos para el diseño visual de páginas web.</dd>
</dl>
```

## Ejemplo práctico

Un menú de navegación típico se construye con una lista desordenada:

```html
<nav>
    <ul>
        <li><a href="/">Inicio</a></li>
        <li><a href="/servicios">Servicios</a></li>
        <li><a href="/blog">Blog</a></li>
        <li><a href="/contacto">Contacto</a></li>
    </ul>
</nav>
```

Y un ranking o top se representa naturalmente con `<ol>`:

```html
<ol>
    <li>Barcelona — 92 puntos</li>
    <li>Madrid — 88 puntos</li>
    <li>Valencia — 75 puntos</li>
</ol>
```

## Buenas prácticas

- Usar `<ul>` cuando el orden de los elementos no sea significativo (menús, características, ingredientes).
- Usar `<ol>` cuando la secuencia importe (pasos de un tutorial, rankings, instrucciones cronológicas).
- Siempre anidar los ítems dentro de `<li>`; no colocar texto suelto dentro de `<ul>` u `<ol>`.
- Para menús de navegación, envolver la lista dentro de un elemento `<nav>` para aportar semántica adicional.

## Recursos
- [MDN - Elemento ul](https://developer.mozilla.org/es/docs/Web/HTML/Element/ul)
- [MDN - Elemento ol](https://developer.mozilla.org/es/docs/Web/HTML/Element/ol)
- [MDN - Elemento dl](https://developer.mozilla.org/es/docs/Web/HTML/Element/dl)
- [MDN - Elemento li](https://developer.mozilla.org/es/docs/Web/HTML/Element/li)
