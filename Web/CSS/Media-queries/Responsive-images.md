---
title: "Imágenes responsive"
categoria: CSS
subcategoria: Media-queries
nivel: intermedio
fecha: 2026-06-03
tags: [css, responsive, imagenes, picture, srcset, object-fit]
---

# Imágenes responsive

## ¿Qué es?

Las imágenes responsive son aquellas que se adaptan al viewport y la densidad de píxeles del dispositivo. El objetivo es servir la imagen óptima: ni demasiado grande (desperdicio de ancho de banda en móviles) ni demasiado pequeña (se ve pixelada en pantallas de alta densidad).

CSS ofrece varias herramientas para lograrlo:

- **`max-width: 100%`**: la regla más básica. Hace que la imagen nunca exceda el ancho de su contenedor. Combínala con `height: auto` para mantener la proporción.
- **`object-fit`**: controla cómo una imagen (o video) se ajusta a su contenedor cuando sus dimensiones naturales no coinciden. Valores: `cover` (recorta para llenar), `contain` (escala para caber entera), `fill` (deforma), `none` (no escala), `scale-down` (el menor entre `none` y `contain`).
- **`<picture>` y `srcset`**: permiten al navegador elegir entre múltiples fuentes de imagen según el viewport (media queries) o la densidad de píxeles. Reducen drásticamente el peso de página en móviles.
- **`aspect-ratio`**: define una relación de aspecto fija para evitar layout shift mientras la imagen carga.
- **`image-set()`**: función CSS para imágenes de fondo responsive según la densidad de píxeles.

## Sintaxis

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}

.hero-img {
  width: 100%;
  height: 400px;
  object-fit: cover;
  object-position: center;
}

.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  object-fit: cover;
}

.contenedor-imagen {
  aspect-ratio: 16 / 9;
  background: #e2e8f0;
}

.contenedor-imagen img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

## Ejemplo práctico

```html
<!-- Picture: diferentes fuentes según viewport -->
<picture>
  <source media="(min-width: 1024px)" srcset="hero-desktop.webp">
  <source media="(min-width: 640px)" srcset="hero-tablet.webp">
  <img
    src="hero-mobile.webp"
    alt="Paisaje"
    style="width: 100%; aspect-ratio: 16/9; object-fit: cover;"
    loading="lazy"
  >
</picture>

<!-- Art Direction: diferente encuadre según pantalla -->
<picture>
  <source media="(min-width: 768px)" srcset="banner-horizontal.jpg">
  <img src="banner-vertical.jpg" alt="Banner promocional">
</picture>

<!-- srcset + sizes: misma imagen, distinta resolución -->
<img
  src="foto-800w.jpg"
  srcset="foto-400w.jpg 400w, foto-800w.jpg 800w, foto-1200w.jpg 1200w"
  sizes="(max-width: 600px) 100vw, (max-width: 1024px) 50vw, 33vw"
  alt="Galería"
>
```

```css
.background-responsive {
  background-image: image-set(
    url("bg-mobile.webp") 1x,
    url("bg-desktop.webp") 2x
  );
  background-size: cover;
  background-position: center;
}
```

## Buenas practicas

- Usa siempre `max-width: 100%` y `height: auto` en un reset global de imágenes. Previene que cualquier imagen desborde su contenedor en móviles.
- Prefiere `<picture>` con `srcset` y `sizes` para imágenes de contenido, y `image-set()` para imágenes decorativas de fondo. No uses imágenes de 4000px en móviles: es el mayor lastre de rendimiento en la web.
- Define `aspect-ratio` en el contenedor o la imagen directa para reservar espacio antes de que cargue. Elimina el molesto layout shift que penaliza el Core Web Vitals (CLS).
- Agrega `loading="lazy"` a imágenes fuera del viewport inicial (below the fold). Las imágenes del hero y LCP deben cargar con `loading="eager"` (o sin atributo, que es el default).

## Recursos
- [MDN - Responsive images](https://developer.mozilla.org/es/docs/Web/HTML/Responsive_images)
- [MDN - object-fit](https://developer.mozilla.org/es/docs/Web/CSS/object-fit)
- [CSS-Tricks - A Guide to Responsive Images](https://css-tricks.com/responsive-images-css/)
