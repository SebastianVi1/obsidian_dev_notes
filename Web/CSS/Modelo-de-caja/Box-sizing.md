---
title: "Box-sizing: content-box vs border-box"
categoria: CSS
subcategoria: Modelo-de-caja
nivel: basico
fecha: 2026-06-03
tags: [css, box-sizing, box-model, reset]
---

# Box-sizing: content-box vs border-box

## ¿Qué es?

`box-sizing` define cómo el navegador calcula `width` y `height`: si incluyen o no el padding y el border. Existen dos modos:

- **`content-box`** (valor por defecto): `width` y `height` definen solo el tamaño del contenido. El padding y el border se suman por fuera, haciendo que el elemento sea más grande de lo declarado. Esto causa que un elemento con `width: 400px` más `padding: 2rem` y `border: 4px` ocupe más de 400px en pantalla.
- **`border-box`**: `width` y `height` definen el tamaño total visible incluyendo contenido, padding y border. El contenido interno se encoge para acomodar el padding y el borde, manteniendo las dimensiones exactas que declaraste.

La diferencia es enorme en la práctica diaria: con `content-box` necesitas cálculos constantes; con `border-box` diseñas con la medida que ves. Por eso el reset universal con `border-box` es una de las primeras reglas en casi todos los proyectos modernos.

## Sintaxis

```css
/* Reset universal recomendado */
*,
*::before,
*::after {
  box-sizing: border-box;
}

/* Comportamiento por defecto (NO recomendado para layouts) */
.content-box-demo {
  box-sizing: content-box;
  width: 300px;
  padding: 20px;
  border: 5px solid red;
  /* Ancho total real: 300 + 40 + 10 = 350px */
}

/* Comportamiento intuitivo (RECOMENDADO) */
.border-box-demo {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 5px solid blue;
  /* Ancho total real: 300px (el contenido se reduce a 250px) */
}
```

## Ejemplo práctico

```html
<div class="layout">
  <div class="col">Columna 1</div>
  <div class="col">Columna 2</div>
</div>
```

```css
/* SIN border-box: las columnas desbordan al 50% + padding */
* { box-sizing: content-box; } /* ¡Problemático! */

.layout { display: flex; }

.col {
  width: 50%;
  padding: 1rem;
  border: 2px solid #ccc;
  /* Cada columna es 50% + 2rem + 4px → overflow */
}

/* CON border-box: columnas perfectas */
* { box-sizing: border-box; } /* ¡Solución! */

.col {
  width: 50%;
  padding: 1rem;
  border: 2px solid #ccc;
  /* Cada columna ocupa exactamente el 50% */
}
```

## Buenas practicas

- Incluye siempre el reset `*, *::before, *::after { box-sizing: border-box; }` al inicio de tu hoja de estilos. Es el estándar de la industria desde hace más de una década.
- Si trabajas con una librería o framework que espera `content-box`, aplica `border-box` solo a componentes propios mediante una clase o contenedor. Nunca mezcles ambos modos en el mismo layout o tendrás dolores de cabeza con las alineaciones.
- Recuerda que `box-sizing` no afecta al margin. El margin siempre es externo y nunca se incluye en el cálculo de `width` o `height`.

## Recursos
- [MDN - box-sizing](https://developer.mozilla.org/es/docs/Web/CSS/box-sizing)
- [CSS-Tricks - Box Sizing](https://css-tricks.com/box-sizing/)
