---
title: "Overflow y scroll"
categoria: CSS
subcategoria: Modelo-de-caja
nivel: basico
fecha: 2026-06-03
tags: [css, overflow, scroll, layout]
---

# Overflow y scroll

## ¿Qué es?

`overflow` controla qué sucede cuando el contenido de un elemento es más grande que su caja contenedora. Es una de las propiedades más importantes para manejar layouts robustos y prevenir desbordamientos que rompan el diseño.

Los valores principales son:
- **`visible`** (por defecto): el contenido sobresale de la caja. Es el comportamiento estándar y puede causar solapamientos visuales.
- **`hidden`**: recorta el contenido que excede la caja. Útil para efectos decorativos y para contener floats con el antiguo clearfix.
- **`scroll`**: muestra barras de desplazamiento siempre, incluso si el contenido no desborda (las barras aparecen deshabilitadas).
- **`auto`**: muestra barras de desplazamiento solo cuando el contenido realmente desborda. Es casi siempre preferible a `scroll`.
- **`clip`**: similar a `hidden` pero además deshabilita cualquier scroll programático. Nuevo en CSS moderno.

Existen sub-propiedades `overflow-x` y `overflow-y` para controlar cada eje por separado.

## Sintaxis

```css
.contenedor-scroll {
  width: 400px;
  height: 250px;
  overflow-y: auto;   /* scroll vertical si es necesario */
  overflow-x: hidden;  /* nunca scroll horizontal */
  padding: 1rem;
  border: 1px solid #e2e8f0;
}

.tarjeta-recortada {
  width: 300px;
  height: 150px;
  overflow: hidden;
  /* Contenido que exceda será invisible */
}

.texto-elipsis {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 250px;
}
```

## Ejemplo práctico

```html
<div class="chat">
  <div class="mensaje">Hola, ¿cómo estás?</div>
  <div class="mensaje">Muy bien, gracias. ¿Has visto el nuevo diseño del panel de control? Tiene muchas funcionalidades interesantes que permiten gestionar los datos de forma más eficiente.</div>
  <div class="mensaje">Sí, está genial. Especialmente la sección de reportes que ahora carga mucho más rápido y tiene filtros avanzados para segmentar la información por fecha y categoría.</div>
  <div class="mensaje">Totalmente de acuerdo. Además la interfaz es mucho más limpia.</div>
</div>

<p class="truncado">
  Texto muy largo que se corta con puntos suspensivos al llegar al límite del contenedor padre
</p>
```

```css
.chat {
  width: 350px;
  height: 250px;
  overflow-y: auto;
  background: #f8fafc;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
}

.mensaje {
  background: white;
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  border-radius: 6px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.truncado {
  width: 300px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## Buenas practicas

- Prefiere `overflow: auto` sobre `overflow: scroll` para evitar barras innecesarias en sistemas operativos que siempre las renderizan visibles (Windows). La barra solo debe aparecer cuando sea funcional.
- Usa `overflow-x: hidden` en el `<body>` (con precaución) para evitar scroll horizontal accidental causado por elementos que desbordan el viewport. Siempre investiga la causa raíz en lugar de solo ocultarla.
- La combinación `white-space: nowrap; overflow: hidden; text-overflow: ellipsis` es el patrón estándar para truncar texto en una sola línea. Para múltiples líneas usa `line-clamp` (con prefijos).

## Recursos
- [MDN - overflow](https://developer.mozilla.org/es/docs/Web/CSS/overflow)
- [CSS-Tricks - Guide to Overflow](https://css-tricks.com/almanac/properties/o/overflow/)
