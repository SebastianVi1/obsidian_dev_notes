---
title: "Gap y espaciado en Grid y Flexbox"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: basico
fecha: 2026-06-03
tags: [css, grid, flexbox, gap, espaciado]
---

# Gap y espaciado en Grid y Flexbox

## ¿Qué es?

`gap` (anteriormente `grid-gap`) es la propiedad que define el espacio entre filas y columnas en un contenedor grid o flex. Es una de las adiciones más prácticas al CSS moderno porque elimina los trucos de márgenes negativos o `:last-child` para espaciar elementos.

La especificación moderna unificó los gaps para Grid, Flexbox y Multicolumn layout bajo las mismas propiedades:
- **`row-gap`** (antes `grid-row-gap`): espacio entre filas.
- **`column-gap`** (antes `grid-column-gap`): espacio entre columnas.
- **`gap`**: shorthand que acepta uno o dos valores. `gap: 1rem` aplica ambos ejes igual; `gap: 1rem 2rem` aplica row=1rem, column=2rem.

Ventajas sobre usar `margin`:
- Solo se aplica entre elementos, no en los bordes exteriores del contenedor.
- Se suma al espacio entre tracks, no al tamaño de los elementos.
- Funciona consistentemente sin importar si los items se envuelven (`wrap`), sin necesidad de márgenes negativos en el contenedor.
- Responde a `calc()` y unidades relativas.

## Sintaxis

```css
.grid-con-gap {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.flex-con-gap {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem 2rem;  /* row-gap: 1rem, column-gap: 2rem */
}

/* Separado */
.grid-explicito {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  row-gap: 1rem;
  column-gap: 2rem;
}
```

## Ejemplo práctico

```html
<div class="etiquetas">
  <span class="tag">CSS</span>
  <span class="tag">HTML</span>
  <span class="tag">JavaScript</span>
  <span class="tag">React</span>
  <span class="tag">Node.js</span>
  <span class="tag">Python</span>
</div>

<div class="cards">
  <div class="card">Tarjeta 1</div>
  <div class="card">Tarjeta 2</div>
  <div class="card">Tarjeta 3</div>
  <div class="card">Tarjeta 4</div>
</div>
```

```css
.etiquetas {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  padding: 1rem;
  background: #f1f5f9;
  border-radius: 12px;
}

.tag {
  padding: 0.25rem 0.75rem;
  background: #2563eb;
  color: white;
  border-radius: 999px;
  font-size: 0.875rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1.25rem;
}

.card {
  background: white;
  padding: 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
```

## Buenas practicas

- Usa `gap` en lugar de `margin` para espaciar items dentro de un contenedor flex o grid. El código es más limpio, no necesitas ajustar márgenes del primer/último elemento, y el espaciado es consistente incluso cuando los items se envuelven.
- Define una escala de espaciado con variables CSS: `--gap-xs: 0.25rem; --gap-sm: 0.5rem; --gap-md: 1rem; --gap-lg: 1.5rem; --gap-xl: 2rem;` y úsalas consistentemente. Aporta ritmo visual uniforme a todo el diseño.
- `gap` acepta `calc()`: `gap: calc(var(--spacing) * 2)` te permite derivar valores sin hardcodearlos.

## Recursos
- [MDN - gap](https://developer.mozilla.org/es/docs/Web/CSS/gap)
- [MDN - row-gap](https://developer.mozilla.org/es/docs/Web/CSS/row-gap)
- [CSS-Tricks - gap property](https://css-tricks.com/almanac/properties/g/gap/)
