---
title: "Box Model: margin, padding, border"
categoria: CSS
subcategoria: Modelo-de-caja
nivel: basico
fecha: 2026-06-03
tags: [css, box-model, margin, padding, border]
---

# Box Model: margin, padding, border

## ¿Qué es?

El Box Model (modelo de caja) es el concepto fundamental del layout en CSS. Cada elemento HTML se representa como una caja rectangular compuesta por cuatro capas concéntricas, desde el interior hacia el exterior:

1. **Content (contenido)**: el área donde se muestra el texto, imágenes u otros elementos hijos. Sus dimensiones se definen con `width` y `height`.
2. **Padding (relleno)**: espacio interior entre el contenido y el borde. Es transparente y hereda el color de fondo del elemento.
3. **Border (borde)**: línea que rodea el padding. Tiene grosor, estilo y color propios.
4. **Margin (margen)**: espacio exterior que separa el elemento de sus vecinos. Es transparente y no tiene color de fondo.

El tamaño total de un elemento en pantalla es la suma de `content + padding + border + margin`. Entender esta relación es crítico para alinear elementos, calcular espacios y evitar desbordamientos inesperados.

## Sintaxis

```css
.caja {
  /* Tamaño del contenido */
  width: 300px;
  height: 200px;

  /* Padding: shorthand TRouBLe (Top, Right, Bottom, Left) */
  padding: 1rem 1.5rem 1rem 1.5rem;
  /* Equivalente a: padding-top, padding-right, padding-bottom, padding-left */

  /* Border: grosor estilo color */
  border: 2px solid #333;
  border-radius: 8px;

  /* Margin */
  margin: 2rem auto; /* vertical horizontal — auto centra horizontalmente */
}
```

## Ejemplo práctico

```html
<div class="caja-exterior">
  <div class="caja-interior">
    Soy una caja con padding interno y margen externo.
  </div>
</div>

<style>
.caja-exterior {
  background: #e2e8f0;
  padding: 2rem;
  margin: 1rem;
  border: 1px dashed #94a3b8;
}

.caja-interior {
  background: white;
  width: 250px;
  padding: 1.5rem;
  margin: 1rem auto;
  border: 3px solid #2563eb;
  border-radius: 12px;
  text-align: center;
}
</style>
```

Abre DevTools (F12) y selecciona `.caja-interior`: verás el diagrama del box model con colores para cada capa: azul (contenido), verde (padding), negro/marrón (border), naranja (margin).

## Buenas practicas

- Usa `margin: 0 auto` en elementos de bloque con ancho definido para centrarlos horizontalmente. No funciona con `display: inline`.
- Prefiere padding sobre margin para espacio interno del componente. El padding mantiene el espacio dentro del área interactiva (clic, hover), mientras que el margin deja huecos «muertos».
- Aplica `margin-bottom` en lugar de `margin-top` para espaciar elementos en flujo vertical. Sigue el principio de «un solo sentido» (single-direction margin) para evitar colapso de márgenes confuso.

## Recursos
- [MDN - Box Model](https://developer.mozilla.org/es/docs/Web/CSS/CSS_box_model)
- [CSS-Tricks - The CSS Box Model](https://css-tricks.com/the-css-box-model/)
