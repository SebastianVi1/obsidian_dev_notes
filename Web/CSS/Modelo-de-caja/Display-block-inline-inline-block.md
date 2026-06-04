---
title: "Display: block, inline, inline-block"
categoria: CSS
subcategoria: Modelo-de-caja
nivel: basico
fecha: 2026-06-03
tags: [css, display, layout, bloque, linea]
---

# Display: block, inline, inline-block

## ¿Qué es?

La propiedad `display` determina el tipo de caja que genera un elemento y, por tanto, cómo se comporta en el flujo del documento. Los tres valores fundamentales (excluyendo flex y grid) definen el comportamiento externo del elemento respecto a sus vecinos:

- **`block`**: el elemento ocupa todo el ancho disponible de su contenedor y provoca un salto de línea antes y después. Acepta `width`, `height`, `margin` y `padding` completos. Ejemplos nativos: `<div>`, `<p>`, `<h1>`-`<h6>`, `<section>`.
- **`inline`**: el elemento fluye en la misma línea que el texto y solo ocupa el espacio de su contenido. Ignora `width` y `height` explícitos. El padding y margin vertical no empujan a otros elementos. Ejemplos nativos: `<span>`, `<a>`, `<strong>`, `<em>`.
- **`inline-block`**: híbrido que fluye en línea (como `inline`) pero acepta `width`, `height`, `margin` y `padding` completos (como `block`). Ideal para botones, badges, o items de navegación horizontal sin usar flexbox.

## Sintaxis

```css
.bloque {
  display: block;
  width: 80%;
  height: 100px;
  margin: 1rem auto;
}

.en-linea {
  display: inline;
  /* width y height serán ignorados */
  padding: 0.25rem 0.5rem;
  background: #dbeafe;
}

.en-linea-bloque {
  display: inline-block;
  width: 120px;
  height: 60px;
  padding: 0.5rem;
  margin: 0.25rem;
  text-align: center;
  vertical-align: middle;
}
```

## Ejemplo práctico

```html
<nav>
  <a href="/" class="nav-link">Inicio</a>
  <a href="/servicios" class="nav-link">Servicios</a>
  <a href="/contacto" class="nav-link">Contacto</a>
</nav>

<div class="tarjetas">
  <div class="tarjeta">Tarjeta 1</div>
  <div class="tarjeta">Tarjeta 2</div>
  <div class="tarjeta">Tarjeta 3</div>
</div>
```

```css
.nav-link {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  margin: 0 0.5rem;
  background: #2563eb;
  color: white;
  text-decoration: none;
  border-radius: 6px;
}

.tarjeta {
  display: inline-block;
  width: 200px;
  height: 120px;
  padding: 1rem;
  margin: 1rem;
  background: #f1f5f9;
  border: 1px solid #cbd5e1;
  vertical-align: top;
}
```

## Buenas practicas

- Usa `inline-block` con moderación. Para layouts de componentes usa flexbox o grid, que ofrecen control de alineación y espaciado mucho más preciso. `inline-block` tiene el problema del espacio fantasma entre elementos (el whitespace del HTML se renderiza como un espacio), que requiere trucos como `font-size: 0` en el padre.
- Cambiar el `display` de un elemento no cambia su semántica. Un `<a>` sigue siendo un enlace aunque lo muestres como `block`. Mantén la semántica HTML y usa CSS solo para presentación.
- `display: none` elimina el elemento del flujo (no ocupa espacio). Para ocultar manteniendo el espacio, usa `visibility: hidden`. Para ocultar visualmente pero mantener accesibilidad, usa el patrón `.sr-only`.

## Recursos
- [MDN - display](https://developer.mozilla.org/es/docs/Web/CSS/display)
- [CSS-Tricks - display](https://css-tricks.com/almanac/properties/d/display/)
