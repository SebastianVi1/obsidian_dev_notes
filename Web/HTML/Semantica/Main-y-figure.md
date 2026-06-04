---
title: "Main y Figure"
categoria: HTML
subcategoria: Semantica
nivel: intermedio
fecha: 2026-06-03
tags: [html, semantica, main, figure, figcaption, html5]
---

# Main y Figure

## ¿Qué es?

`<main>` es el contenedor semántico que representa el contenido principal y único del documento. Solo debe existir un `<main>` por página (salvo que se oculte el resto con el atributo `hidden`), y no debe contener elementos que se repitan en otras páginas como barras laterales, navegación global, o pies de página. Su uso permite a los lectores de pantalla saltar directamente al contenido relevante, evitando la navegación repetitiva.

`<figure>` y su hijo opcional `<figcaption>` proporcionan un contenedor autónomo para contenido ilustrativo: imágenes, gráficos, fragmentos de código, diagramas, citas visuales o tablas. La gran ventaja semántica de `<figure>` es que su contenido puede moverse a otra parte del documento (por ejemplo, un anexo o una galería) sin afectar el flujo principal del texto. `<figcaption>` ofrece una leyenda o descripción directamente asociada al contenido del `<figure>`.

Ambos elementos son piezas clave en la construcción de documentos HTML bien estructurados, donde cada bloque comunica su propósito de forma explícita.

## Sintaxis

```html
<body>
    <header>
        <h1>Guía de Accesibilidad Web</h1>
    </header>

    <main>
        <h2>Principios fundamentales</h2>
        <p>El contenido principal, único de esta página, se encuentra dentro de <code>&lt;main&gt;</code>.</p>

        <figure>
            <img src="diagrama-accesibilidad.png"
                 alt="Diagrama con los 4 principios WCAG: Perceptible, Operable, Comprensible y Robusto">
            <figcaption>Fig. 1 — Los cuatro principios fundamentales de las WCAG 2.1.</figcaption>
        </figure>

        <h2>Ejemplo de código accesible</h2>

        <figure>
            <pre><code>&lt;button aria-label="Cerrar ventana"&gt;
    &lt;svg aria-hidden="true"&gt;...&lt;/svg&gt;
&lt;/button&gt;</code></pre>
            <figcaption>Ejemplo 1 — Botón de cierre con icono SVG y etiqueta ARIA.</figcaption>
        </figure>
    </main>

    <footer>
        <p>&copy; 2026 Guías de Desarrollo Web</p>
    </footer>
</body>
```

## Ejemplo práctico

Una página de documentación con fragmentos de código dentro de `<figure>`:

```html
<main>
    <h1>Flexbox: Guía Completa</h1>

    <p>Flexbox permite distribuir elementos de forma flexible en un contenedor...</p>

    <figure>
        <img src="flexbox-ejes.png"
             alt="Ilustración que muestra el eje principal horizontal y el eje cruzado vertical de un contenedor flex"
             width="600">
        <figcaption>Los dos ejes de Flexbox: principal (main axis) y cruzado (cross axis).</figcaption>
    </figure>

    <p>Para activar Flexbox, se usa <code>display: flex</code> en el contenedor padre:</p>

    <figure>
        <pre><code>.contenedor {
    display: flex;
    justify-content: space-between;
    align-items: center;
}</code></pre>
        <figcaption>Código 1 — Configuración básica de un contenedor flex.</figcaption>
    </figure>
</main>
```

## Buenas prácticas

- Usar un único `<main>` por página para el contenido principal. Si existen varios, el resto debe tener `hidden` hasta que se activen.
- El contenido de `<main>` debe ser exclusivo de esa página; no incluir navegación global, sidebars genéricos ni publicidad común.
- Dentro de `<figure>`, `<figcaption>` debe ser el primer o último hijo directo, no intercalado entre otros elementos.
- No usar `<figure>` exclusivamente por estilo; su valor es semántico y debe reflejar una relación real de "figura con leyenda".

## Recursos
- [MDN - Elemento main](https://developer.mozilla.org/es/docs/Web/HTML/Element/main)
- [MDN - Elemento figure](https://developer.mozilla.org/es/docs/Web/HTML/Element/figure)
- [MDN - Elemento figcaption](https://developer.mozilla.org/es/docs/Web/HTML/Element/figcaption)
