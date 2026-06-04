---
title: "Flex-direction y flex-wrap"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, flexbox, flex-direction, flex-wrap, layout]
---

# Flex-direction y flex-wrap

## ¿Qué es?

`flex-direction` define la dirección del eje principal dentro de un contenedor flex, determinando cómo se colocan los flex items. Es la propiedad que decide si tus items fluyen horizontal o verticalmente.

Valores disponibles:
- **`row`** (por defecto): eje principal horizontal, items de izquierda a derecha (en LTR).
- **`row-reverse`**: eje principal horizontal, items de derecha a izquierda.
- **`column`**: eje principal vertical, items de arriba hacia abajo.
- **`column-reverse`**: eje principal vertical, items de abajo hacia arriba.

`flex-wrap` controla si los items deben permanecer en una sola línea o pueden fluir a múltiples líneas cuando no caben en el contenedor. Por defecto (`nowrap`) todos los items se comprimen para caber en una línea, lo que puede causar overflow o encogimiento excesivo.

- **`nowrap`**: todos en una línea (puede causar overflow).
- **`wrap`**: los items fluyen a la siguiente línea cuando no caben.
- **`wrap-reverse`**: igual que wrap pero las líneas se apilan en orden inverso.

El shorthand `flex-flow` combina ambas: `flex-flow: row wrap`.

## Sintaxis

```css
.menu-horizontal {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  /* Equivalente: flex-flow: row wrap; */
  gap: 1rem;
}

.tarjetas-verticales {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.masonry-simple {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

## Ejemplo práctico

```html
<!-- Navegación horizontal responsive -->
<nav class="nav">
  <a href="#">Inicio</a>
  <a href="#">Servicios</a>
  <a href="#">Portafolio</a>
  <a href="#">Blog</a>
  <a href="#">Contacto</a>
</nav>

<!-- Stack vertical -->
<div class="stack">
  <div class="mensaje">Mensaje 1</div>
  <div class="mensaje">Mensaje 2</div>
  <div class="mensaje">Mensaje 3</div>
</div>
```

```css
.nav {
  display: flex;
  flex-flow: row wrap;
  gap: 0.5rem;
  padding: 1rem;
  background: #1e293b;
}

.nav a {
  color: white;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
}

.nav a:hover { background: #334155; }

.stack {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 400px;
}

.mensaje {
  padding: 1rem;
  background: #f1f5f9;
  border-radius: 8px;
  border-left: 4px solid #2563eb;
}
```

## Buenas practicas

- Usa `flex-direction: column` para stacks verticales en lugar de solo `display: block`. Obtienes la ventaja de `gap` (sin trucos de margin) y puedes usar `align-items` para controlar la alineación horizontal de cada item.
- Cuando uses `row-reverse` o `column-reverse`, recuerda que el orden visual cambia pero no el orden del DOM. Esto afecta la navegación por teclado y lectores de pantalla. Úsalo solo para efectos puramente decorativos.
- Siempre acompaña una dirección con `wrap` si el contenedor puede ser más pequeño que la suma de sus items. Sin `wrap`, los items se encogerán hasta `min-content` o desbordarán.

## Recursos
- [MDN - flex-direction](https://developer.mozilla.org/es/docs/Web/CSS/flex-direction)
- [MDN - flex-wrap](https://developer.mozilla.org/es/docs/Web/CSS/flex-wrap)
- [CSS-Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
