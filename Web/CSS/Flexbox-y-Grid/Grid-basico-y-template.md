---
title: "Grid básico y template"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, grid, layout, grid-template, bidimensional]
---

# Grid básico y template

## ¿Qué es?

CSS Grid Layout es un sistema bidimensional de maquetación que permite definir filas y columnas simultáneamente. A diferencia de Flexbox (unidimensional), Grid está diseñado para layouts de página completos donde necesitas control sobre ambos ejes al mismo tiempo.

El contenedor grid se activa con `display: grid`. Los hijos directos se convierten automáticamente en grid items. Las propiedades fundamentales para definir la estructura son:

- **`grid-template-columns`**: define el número, tamaño y comportamiento de las columnas.
- **`grid-template-rows`**: define el número, tamaño y comportamiento de las filas.
- **`grid-template-areas`**: permite nombrar áreas de la cuadrícula con nombres semánticos.

Para dimensionar columnas y filas se usan valores como:
- Medidas fijas: `200px`, `10rem`
- Medidas flexibles: `1fr`, `2fr` (fracciones del espacio disponible)
- Contenido: `auto`, `min-content`, `max-content`
- Repetición: `repeat(3, 1fr)` — tres columnas iguales
- Mínimo/máximo: `minmax(200px, 1fr)` — mínimo 200px, máximo 1fr
- Patrón: `repeat(auto-fill, minmax(250px, 1fr))` — columnas responsivas

## Sintaxis

```css
.contenedor {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;  /* 3 columnas */
  grid-template-rows: auto 1fr auto;    /* 3 filas */
  gap: 1rem;
}

.layout-pagina {
  display: grid;
  grid-template-areas:
    "header header header"
    "sidebar main aside"
    "footer footer footer";
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
```

## Ejemplo práctico

```html
<div class="galeria-grid">
  <div class="foto">1</div>
  <div class="foto">2</div>
  <div class="foto">3</div>
  <div class="foto">4</div>
  <div class="foto">5</div>
  <div class="foto">6</div>
</div>

<div class="pagina">
  <header>Header</header>
  <nav>Sidebar</nav>
  <main>Contenido principal</main>
  <footer>Footer</footer>
</div>
```

```css
.galeria-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
}

.foto {
  background: #2563eb;
  color: white;
  padding: 3rem;
  text-align: center;
  border-radius: 8px;
  font-size: 1.5rem;
}

.pagina {
  display: grid;
  grid-template-areas:
    "header header"
    "nav    main"
    "footer footer";
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 300px;
  gap: 0.5rem;
}

.pagina header { grid-area: header; background: #1e293b; color: white; padding: 1rem; }
.pagina nav    { grid-area: nav;    background: #e2e8f0; padding: 1rem; }
.pagina main   { grid-area: main;   background: #f8fafc; padding: 1rem; }
.pagina footer { grid-area: footer; background: #1e293b; color: white; padding: 1rem; text-align: center; }
```

## Buenas practicas

- Usa `fr` (fracciones) en lugar de porcentajes para distribuir espacio. Las fracciones se calculan después de restar los gaps y medidas fijas, mientras que los porcentajes pueden causar overflow al combinarse con `gap`.
- Para layouts responsivos sin media queries, el patrón `repeat(auto-fill, minmax(250px, 1fr))` crea automáticamente tantas columnas como quepan sin desbordar. Es una de las features más potentes de Grid.
- Usa `grid-template-areas` para layouts de página semánticos. El código es auto-documentado (leer las áreas es leer el layout) y facilita reorganizar secciones en media queries con solo redefinir el mapa de áreas.

## Recursos
- [MDN - CSS Grid Layout](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout/Basic_concepts_of_grid_layout)
- [CSS-Tricks - A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
