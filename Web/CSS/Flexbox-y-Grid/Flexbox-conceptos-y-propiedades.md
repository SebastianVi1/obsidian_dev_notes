---
title: "Flexbox: conceptos y propiedades"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, flexbox, layout, flex-container]
---

# Flexbox: conceptos y propiedades

## ¿Qué es?

Flexbox (Flexible Box Layout) es un modelo de layout unidimensional diseñado para distribuir espacio entre items dentro de un contenedor y alinearlos eficientemente, incluso cuando su tamaño es dinámico o desconocido. Fue introducido en CSS3 y hoy es el sistema principal para layouts de componentes y alineación.

La idea central es que un contenedor `flex` pueda alterar el ancho, alto y orden de sus hijos para llenar el espacio disponible — expandiéndose para ocupar áreas libres o encogiéndose para evitar overflow.

Conceptos clave:
- **Flex container**: el elemento con `display: flex` o `display: inline-flex`.
- **Flex items**: los hijos directos del contenedor flex.
- **Eje principal (main axis)**: definido por `flex-direction` (horizontal por defecto con `row`).
- **Eje transversal (cross axis)**: perpendicular al eje principal.
- Las propiedades se dividen en dos grupos: las que van en el contenedor (`justify-content`, `align-items`, `flex-wrap`, `gap`) y las que van en los items (`flex-grow`, `flex-shrink`, `flex-basis`, `align-self`, `order`).

## Sintaxis

```css
.contenedor {
  display: flex;
  flex-direction: row;          /* row | row-reverse | column | column-reverse */
  flex-wrap: wrap;              /* nowrap | wrap | wrap-reverse */
  justify-content: space-between; /* alineación en eje principal */
  align-items: center;          /* alineación en eje transversal */
  gap: 1rem;                    /* espacio entre items */
}

.item {
  flex: 1 1 200px;  /* grow shrink basis */
}
```

## Ejemplo práctico

```html
<div class="galeria">
  <div class="foto">🌄</div>
  <div class="foto">🏖️</div>
  <div class="foto">🏔️</div>
  <div class="foto">🌃</div>
  <div class="foto">🏜️</div>
</div>
```

```css
.galeria {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1rem;
  background: #f1f5f9;
  border-radius: 12px;
}

.foto {
  flex: 1 1 150px;
  min-width: 120px;
  height: 150px;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

## Buenas practicas

- Usa el shorthand `flex: 1` (equivalente a `flex-grow: 1; flex-shrink: 1; flex-basis: 0%`) para items que deben repartirse el espacio equitativamente. Es más legible y evita errores de sintaxis.
- Siempre define un `min-width` o `min-height` en los flex items cuando uses `flex-wrap: wrap` para evitar que se encojan hasta desaparecer en viewports pequeños.
- Para layouts de página completos (header, sidebar, main, footer), prefiere Grid. Flexbox es ideal para componentes unidimensionales: barras de navegación, listas de tarjetas, centrado de contenido, alineación de formularios.

## Recursos
- [MDN - Flexbox](https://developer.mozilla.org/es/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox)
- [CSS-Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
