---
title: "Imágenes y Multimedia"
categoria: HTML
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [html, img, srcset, figure, video, audio, multimedia]
---

# Imágenes y Multimedia

## ¿Qué es?

HTML5 ofrece elementos nativos para incrustar imágenes, video y audio sin necesidad de plugins externos como Flash. `<img>` es el elemento básico para imágenes, que siempre requiere el atributo `src` (ruta de la imagen) y se recomienda acompañarlo de `alt` (texto alternativo para accesibilidad). `<video>` y `<audio>` permiten reproducir contenido multimedia con controles nativos del navegador.

El atributo `srcset` en `<img>` habilita imágenes responsivas: el navegador elige automáticamente la resolución más adecuada según el dispositivo y el ancho de pantalla. Por su parte, `<figure>` y `<figcaption>` proporcionan un contenedor semántico para imágenes, gráficos o fragmentos de código, asociándolos con una leyenda descriptiva.

El soporte de formatos varía entre navegadores, por lo que es recomendable ofrecer múltiples fuentes mediante el elemento `<source>` dentro de `<video>` y `<audio>`.

## Sintaxis

```html
<!-- Imagen básica con texto alternativo -->
<img src="foto.jpg" alt="Atardecer sobre la playa" width="600" height="400">

<!-- Imagen responsiva con srcset -->
<img src="foto-400.jpg"
     srcset="foto-400.jpg 400w, foto-800.jpg 800w, foto-1200.jpg 1200w"
     sizes="(max-width: 600px) 100vw, 50vw"
     alt="Atardecer sobre la playa">

<!-- Imagen con leyenda semántica -->
<figure>
    <img src="grafico-ventas.png" alt="Gráfico de ventas 2025-2026">
    <figcaption>Fig. 1 — Ventas trimestrales del último año fiscal.</figcaption>
</figure>

<!-- Video con múltiples formatos -->
<video controls width="640" poster="preview.jpg">
    <source src="presentacion.mp4" type="video/mp4">
    <source src="presentacion.webm" type="video/webm">
    Tu navegador no soporta el elemento de video.
</video>

<!-- Audio con fuente alternativa -->
<audio controls>
    <source src="podcast.mp3" type="audio/mpeg">
    <source src="podcast.ogg" type="audio/ogg">
    Tu navegador no soporta el elemento de audio.
</audio>
```

## Ejemplo práctico

Una galería de imágenes con leyendas usando `<figure>`:

```html
<section>
    <h2>Galería de Proyectos</h2>
    <figure>
        <img src="proyecto1.jpg" alt="Dashboard de analíticas con gráficos interactivos" loading="lazy">
        <figcaption>Dashboard de analíticas — Proyecto A</figcaption>
    </figure>
    <figure>
        <img src="proyecto2.jpg" alt="Aplicación móvil de reservas de restaurante" loading="lazy">
        <figcaption>App de reservas — Proyecto B</figcaption>
    </figure>
</section>
```

## Buenas prácticas

- Proporcionar siempre un atributo `alt` descriptivo en cada `<img>`. Si la imagen es decorativa, usar `alt=""` (cadena vacía).
- Usar `loading="lazy"` para diferir la carga de imágenes que no están inicialmente en el viewport y mejorar el rendimiento.
- Especificar `width` y `height` para evitar saltos de layout mientras las imágenes se cargan (CLS — Cumulative Layout Shift).
- Ofrecer formatos modernos como WebP o AVIF con el elemento `<picture>` para reducir el peso de las imágenes.
- Incluir subtítulos en video con `<track>` para mejorar la accesibilidad de contenido multimedia.

## Recursos
- [MDN - Elemento img](https://developer.mozilla.org/es/docs/Web/HTML/Element/img)
- [MDN - Imágenes responsivas](https://developer.mozilla.org/es/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [MDN - Elemento video](https://developer.mozilla.org/es/docs/Web/HTML/Element/video)
- [MDN - Elemento audio](https://developer.mozilla.org/es/docs/Web/HTML/Element/audio)
- [MDN - Elemento figure](https://developer.mozilla.org/es/docs/Web/HTML/Element/figure)
