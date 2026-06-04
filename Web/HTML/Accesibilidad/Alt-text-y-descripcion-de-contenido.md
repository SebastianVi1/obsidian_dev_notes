---
title: "Alt Text y Descripción de Contenido"
categoria: HTML
subcategoria: Accesibilidad
nivel: intermedio
fecha: 2026-06-03
tags: [html, accesibilidad, alt, texto-alternativo, img, wcag]
---

# Alt Text y Descripción de Contenido

## ¿Qué es?

El texto alternativo (atributo `alt` en `<img>`) es una descripción textual que sustituye a una imagen cuando esta no puede verse: ya sea por un lector de pantalla, una conexión lenta, un error de carga, o un navegador de solo texto. Es el pilar más básico y a la vez más mal implementado de la accesibilidad web.

Escribir buen texto alternativo no es simplemente describir la imagen, sino transmitir su propósito y función en el contexto de la página. La misma imagen puede requerir textos alternativos distintos según dónde y para qué se use. Por ejemplo, una foto de un perro en un artículo sobre razas caninas necesita un `alt` descriptivo; en un botón de búsqueda, simplemente "Buscar"; y como decoración en un banner, debe usar `alt=""` para que el lector de pantalla la ignore.

La especificación WCAG 2.1 (criterio 1.1.1) exige que todo contenido no textual tenga una alternativa textual equivalente. Esto incluye imágenes, iconos, gráficos, mapas de imagen, CAPTCHAs, y contenido multimedia. Para contenido complejo como gráficos o infografías, a menudo se requiere una descripción larga complementaria, que puede proporcionarse con `aria-describedby`, la página vinculada con `longdesc`, o texto visible adyacente.

## Sintaxis

```html
<!-- Imagen informativa: alt descriptivo y contextual -->
<img src="grafico-ventas.png"
     alt="Gráfico de barras: las ventas crecieron un 25% en 2025 y un 40% en 2026">

<!-- Imagen decorativa: alt vacío para que el lector de pantalla la ignore -->
<img src="decoracion-fondo.jpg" alt="">

<!-- Icono dentro de un botón: alt descriptivo de la acción -->
<button>
    <img src="icono-buscar.svg" alt="Buscar">
</button>

<!-- Mejor aún: SVG inline con aria-label en el botón -->
<button aria-label="Buscar">
    <svg aria-hidden="true" focusable="false" width="20" height="20">
        <use href="#icono-buscar"></use>
    </svg>
</button>

<!-- Imagen compleja con descripción larga vinculada -->
<img src="diagrama-arquitectura.png"
     alt="Diagrama de arquitectura del sistema: frontend React, API Node.js, base de datos PostgreSQL"
     aria-describedby="desc-diagrama">
<p id="desc-diagrama">Descripción detallada: El sistema consta de tres capas. La capa de presentación usa React con componentes funcionales y hooks. La capa de negocio expone una API REST mediante Node.js y Express. La capa de persistencia utiliza PostgreSQL con réplicas de lectura para balanceo de carga.</p>

<!-- Enlace que contiene una imagen -->
<a href="/productos/auriculares">
    <img src="auriculares-thumb.jpg"
         alt="Auriculares inalámbricos modelo X200 — $149.99">
</a>
```

## Ejemplo práctico

Diferentes contextos para una misma imagen:

```html
<!-- Contexto 1: Galería de arte — descripción objetiva -->
<figure>
    <img src="noche-estrellada.jpg"
         alt="La noche estrellada de Van Gogh: cielo nocturno con remolinos azules y amarillos sobre un pueblo con cipreses oscuros en primer plano">
    <figcaption>La noche estrellada — Vincent van Gogh, 1889</figcaption>
</figure>

<!-- Contexto 2: Botón de acción — propósito funcional -->
<button>
    <img src="noche-estrellada.jpg" alt="Comprar reproducción de La noche estrellada">
</button>

<!-- Contexto 3: Imagen decorativa de fondo — ignorar -->
<div style="background-image: url('noche-estrellada.jpg')" aria-hidden="true">
    <!-- Contenido principal aquí -->
</div>
```

## Buenas prácticas

- El `alt` debe ser conciso: entre pocas palabras y 150 caracteres como máximo. Si se necesita más detalle, usar `aria-describedby` o texto visible.
- No empezar el `alt` con "Imagen de..." o "Foto de..."; el lector de pantalla ya anuncia que es una imagen.
- Para imágenes decorativas, usar `alt=""` (cadena vacía), no omitir el atributo `alt`. Omitirlo hace que el lector de pantalla lea el nombre del archivo.
- Incluir el texto que aparece en la imagen si es relevante (logotipos, banners con texto, capturas de UI).
- Los iconos SVG decorativos deben tener `aria-hidden="true"`; si son interactivos, el contenedor debe tener un `aria-label` o texto visible.
- Proporcionar alternativas textuales para infografías y gráficos complejos, ya sea mediante un enlace a una página de descripción o un `<details>`/`<summary>` adyacente.

## Recursos
- [MDN - Atributo alt](https://developer.mozilla.org/es/docs/Web/HTML/Element/img#attr-alt)
- [MDN - Texto alternativo para imágenes](https://developer.mozilla.org/es/docs/Learn/Accessibility/HTML#alternativas_textuales)
- [WCAG 2.1 - Criterio 1.1.1 Contenido no textual](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html)
- [WAI - Tutorial de imágenes accesibles](https://www.w3.org/WAI/tutorials/images/)
