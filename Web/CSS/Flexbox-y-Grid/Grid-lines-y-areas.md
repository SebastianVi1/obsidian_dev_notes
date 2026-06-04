---
title: "Grid lines y áreas"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, grid, grid-lines, grid-areas, posicionamiento]
---

# Grid lines y áreas

## ¿Qué es?

En CSS Grid, cada track (columna o fila) está delimitado por líneas virtuales numeradas. Puedes posicionar items haciendo referencia a estas líneas, lo que da un control granular sobre la ubicación exacta de cada elemento.

Las líneas se numeran empezando desde 1 en el borde inicial (izquierda para columnas, arriba para filas). También existen líneas negativas que empiezan desde el borde final (-1 es la última línea). Si nombras tus áreas con `grid-template-areas`, el navegador automáticamente genera nombres de línea basados en esos nombres (ej. `main-start`, `main-end`).

Propiedades de posicionamiento por líneas:
- **`grid-column-start`** y **`grid-column-end`**: delimitan qué columnas ocupa el item.
- **`grid-row-start`** y **`grid-row-end`**: delimitan qué filas ocupa el item.
- Shorthands: `grid-column: 1 / 3` (de línea 1 a línea 3, ocupa 2 columnas), `grid-row: 2 / 4`.
- **`grid-area`**: puede referenciar un área nombrada o combinar las 4 líneas: `grid-area: row-start / col-start / row-end / col-end`.
- **`span`**: palabra clave para indicar cuántas celdas ocupar: `grid-column: 1 / span 2` (desde línea 1, ocupa 2 columnas).

## Sintaxis

```css
.contenedor {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(3, 100px);
  gap: 1rem;
}

.item-normal {
  grid-column: 2 / 3;  /* solo en la columna 2 */
  grid-row: 1 / 2;     /* solo en la fila 1 */
}

.item-grande {
  grid-column: 1 / span 2;  /* ocupa 2 columnas */
  grid-row: 2 / 4;           /* ocupa 2 filas */
}

.item-esquina {
  grid-area: 3 / 3 / 4 / 5;  /* fila 3, col 3 a fila 4, col 5 */
}
```

## Ejemplo práctico

```html
<div class="magazine">
  <div class="feature">Artículo destacado — ocupa 2 columnas</div>
  <div class="article">Noticia 1</div>
  <div class="article">Noticia 2</div>
  <div class="article">Noticia 3</div>
  <div class="article">Noticia 4</div>
  <div class="tall">Noticia vertical — ocupa 2 filas</div>
</div>
```

```css
.magazine {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 120px);
  gap: 1rem;
}

.feature {
  grid-column: 1 / span 2;   /* ocupa columnas 1 y 2 */
  grid-row: 1 / 2;
  background: #2563eb;
  color: white;
  padding: 1rem;
  border-radius: 8px;
}

.article {
  background: #f1f5f9;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
}

.tall {
  grid-column: 3 / 4;
  grid-row: 1 / span 2;     /* ocupa filas 1 y 2 */
  background: #7c3aed;
  color: white;
  padding: 1rem;
  border-radius: 8px;
}
```

## Buenas practicas

- Usa `span` en lugar de números de línea absolutos siempre que sea posible: `grid-column: span 2` es más mantenible que `grid-column: 1 / 3` porque si reordenas las columnas el `span` sigue siendo correcto.
- Nombra las líneas al definir el grid con la sintaxis `[nombre-linea]`: `grid-template-columns: [col-start] 1fr [col-main] 2fr [col-end]`. Luego puedes referenciarlas por nombre en lugar de números, haciendo el código más legible.
- El inspector de Grid en Firefox y Chrome DevTools muestra los números de línea superpuestos sobre el grid. Actívalo para depurar posicionamientos complejos sin tener que contar visualmente.

## Recursos
- [MDN - Grid lines](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout/Grid_layout_using_line-based_placement)
- [MDN - Grid template areas](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout/Grid_template_areas)
- [CSS-Tricks - A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
