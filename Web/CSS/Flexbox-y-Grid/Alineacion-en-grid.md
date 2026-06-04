---
title: "Alineación en Grid"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, grid, alineacion, justify-items, align-items]
---

# Alineación en Grid

## ¿Qué es?

CSS Grid ofrece un conjunto completo de propiedades de alineación que operan en dos niveles: a nivel de contenedor (afectan a todos los items) y a nivel de item (sobrescriben la alineación para un elemento específico). Estas propiedades usan el sistema de alineación de cajas (Box Alignment) compartido con Flexbox.

### Propiedades del contenedor:
- **`justify-items`**: alineación horizontal de los items dentro de sus celdas. Valores: `start`, `end`, `center`, `stretch` (default).
- **`align-items`**: alineación vertical de los items dentro de sus celdas. Valores: `start`, `end`, `center`, `stretch` (default).
- **`justify-content`**: alineación horizontal de todo el grid dentro del contenedor (si el grid es más pequeño que el contenedor).
- **`align-content`**: alineación vertical de todo el grid dentro del contenedor.
- **`place-items`**: shorthand para `align-items` y `justify-items`.
- **`place-content`**: shorthand para `align-content` y `justify-content`.

### Propiedades de los items (sobrescriben al contenedor):
- **`justify-self`**: alineación horizontal del item en su celda.
- **`align-self`**: alineación vertical del item en su celda.
- **`place-self`**: shorthand para ambas.

## Sintaxis

```css
.contenedor {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  height: 400px;

  /* Centrar items dentro de sus celdas */
  align-items: center;
  justify-items: center;

  /* Equivalente con shorthand */
  place-items: center;
}

.item-esquina {
  align-self: end;
  justify-self: start;
}
```

## Ejemplo práctico

```html
<div class="dashboard">
  <div class="widget">Widget 1</div>
  <div class="widget">Widget 2</div>
  <div class="widget centrado">Widget centrado</div>
  <div class="widget">Widget 4</div>
  <div class="widget">Widget 5</div>
  <div class="widget">Widget 6</div>
</div>
```

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 150px);
  gap: 1rem;

  /* Todos los widgets centran su contenido */
  place-items: center;
}

.widget {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 1rem;
  width: 100%;
  height: 100%;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

/* Sobrescribe la alineación solo para este widget */
.centrado {
  place-self: center;
  background: #dbeafe;
  border-color: #2563eb;
}
```

## Buenas practicas

- Usa `place-items: center` en el contenedor grid cuando necesites que todos los items estén centrados en sus celdas. Es mucho más limpio que aplicar márgenes o padding individuales.
- La diferencia entre `*-items` y `*-content` es crucial: `-items` alinea los items dentro de sus celdas; `-content` alinea el grid completo dentro del contenedor (solo tiene efecto si el grid no llena todo el espacio del contenedor).
- Recuerda que `stretch` es el valor por defecto. Si tus items no se estiran como esperas, verifica que no tengan un `width` o `height` fijo (en Grid, `stretch` solo funciona si el tamaño no está explícitamente definido).

## Recursos
- [MDN - Box alignment in Grid](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout/Box_alignment_in_grid_layout)
- [CSS-Tricks - A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
