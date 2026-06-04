---
title: "Position: static, relative, absolute, fixed, sticky"
categoria: CSS
subcategoria: Positioning
nivel: intermedio
fecha: 2026-06-03
tags: [css, position, layout, posicionamiento]
---

# Position: static, relative, absolute, fixed, sticky

## ¿Qué es?

La propiedad `position` determina cómo un elemento se ubica en el documento y qué sistema de coordenadas usa para las propiedades de desplazamiento (`top`, `right`, `bottom`, `left`). Es fundamental para layouts que requieren superposición o posicionamiento fuera del flujo normal.

Los cinco valores principales son:

- **`static`** (por defecto): el elemento sigue el flujo normal del documento. Las propiedades `top/right/bottom/left` y `z-index` no tienen efecto. Es el comportamiento natural de todos los elementos HTML.
- **`relative`**: el elemento se posiciona respecto a su posición original en el flujo. Ocupa su espacio original (los demás elementos no se mueven). Las coordenadas lo desplazan visualmente sin afectar el layout. También crea un nuevo contexto de posicionamiento para hijos con `absolute`.
- **`absolute`**: el elemento se retira del flujo normal (no ocupa espacio). Se posiciona respecto al ancestro posicionado más cercano (con `position` distinto de `static`). Si no hay ancestro posicionado, usa el viewport.
- **`fixed`**: similar a `absolute` pero siempre se posiciona respecto al viewport. No se mueve al hacer scroll. Ideal para headers fijos, botones flotantes y modales.
- **`sticky`**: híbrido entre `relative` y `fixed`. Se comporta como `relative` hasta que el scroll alcanza un umbral definido con `top/right/bottom/left`, momento en que se «pega» y se comporta como `fixed` dentro de su contenedor.

## Sintaxis

```css
.ancestro {
  position: relative;  /* crea contexto para hijos absolute */
}

.hijo-absoluto {
  position: absolute;
  top: 0;
  right: 0;
}

.menu-fijo {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

.encabezado-sticky {
  position: sticky;
  top: 0;
  background: white;
}
```

## Ejemplo práctico

```html
<div class="card">
  <span class="badge">Nuevo</span>
  <h3>Producto XYZ</h3>
  <p>Descripción del producto con badge posicionado absolutamente en la esquina.</p>
</div>

<header class="navbar">Barra de navegación fija</header>

<div class="seccion">
  <h2 class="titulo-sticky">Sección 1</h2>
  <p>Mucho contenido scrollable...</p>
</div>
```

```css
.card {
  position: relative;
  padding: 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  max-width: 400px;
  margin: 2rem auto;
}

.badge {
  position: absolute;
  top: -10px;
  right: -10px;
  background: #ef4444;
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: bold;
}

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: #1e293b;
  color: white;
  padding: 1rem;
  z-index: 100;
}

.titulo-sticky {
  position: sticky;
  top: 60px;  /* debajo de la navbar fija */
  background: #f8fafc;
  padding: 0.5rem 0;
}
```

## Buenas practicas

- Siempre que uses `position: absolute` en un hijo, asegúrate de que el ancestro tenga `position: relative`. Sin esto, el hijo se posicionará respecto al `<body>` o al viewport, lo que rara vez es deseable.
- `position: sticky` requiere que el contenedor padre tenga altura suficiente para que el scroll active el «pegado». Si el padre es tan alto como el contenido, sticky nunca se activará porque no hay espacio para desplazar.
- Evita abusar de `position: fixed` en móviles. Los teclados virtuales, las barras de herramientas del navegador y el viewport dinámico pueden causar comportamientos erráticos con elementos fijos. Usa `position: sticky` o consulta APIs como `visualViewport`.

## Recursos
- [MDN - position](https://developer.mozilla.org/es/docs/Web/CSS/position)
- [CSS-Tricks - position](https://css-tricks.com/almanac/properties/p/position/)
- [MDN - position sticky](https://developer.mozilla.org/es/docs/Web/CSS/position#sticky_positioning)
