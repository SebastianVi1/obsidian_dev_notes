---
title: "Flex-grow, flex-shrink, flex-basis"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, flexbox, flex-grow, flex-shrink, flex-basis]
---

# Flex-grow, flex-shrink, flex-basis

## ¿Qué es?

Estas tres propiedades controlan cómo los flex items se expanden, se encogen y cuál es su tamaño inicial. Son el corazón del algoritmo de distribución de espacio en Flexbox y se usan en los items (hijos), no en el contenedor.

- **`flex-basis`**: tamaño inicial del item antes de que se distribuya el espacio sobrante o faltante. Puede ser un valor fijo (`200px`, `10rem`), un porcentaje, o `auto` (usa el `width`/`height` del elemento). El valor `0` (o `0%`) significa que el item no tiene tamaño intrínseco y su tamaño se calculará puramente por grow/shrink.
- **`flex-grow`**: factor de crecimiento. Un número sin unidad que indica cuánto crece el item en relación a los demás cuando hay espacio sobrante. `flex-grow: 2` crece el doble que `flex-grow: 1`.
- **`flex-shrink`**: factor de encogimiento. Similar a grow pero para cuando falta espacio. `flex-shrink: 0` impide que el item se encoja; `flex-shrink: 2` se encoge el doble que `flex-shrink: 1`.

El shorthand `flex` es la forma recomendada de escribir estas tres propiedades: `flex: <grow> <shrink> <basis>`.

## Sintaxis

```css
.item {
  flex: 1 1 200px;
  /* flex-grow: 1; flex-shrink: 1; flex-basis: 200px */
}

.item-fijo {
  flex: 0 0 300px; /* no crece, no se encoge, siempre 300px */
}

.item-doble {
  flex: 2 1 0%;   /* crece el doble, tamaño inicial cero */
}

.item-fluido {
  flex: 1;        /* atajo: grow=1 shrink=1 basis=0% */
}

.item-auto {
  flex: auto;     /* atajo: grow=1 shrink=1 basis=auto */
}
```

## Ejemplo práctico

```html
<div class="layout">
  <aside class="sidebar">Sidebar</aside>
  <main class="contenido">Contenido principal que ocupa el doble de espacio</main>
  <aside class="anuncios">Anuncios</aside>
</div>
```

```css
.layout {
  display: flex;
  gap: 1rem;
  height: 300px;
}

.sidebar {
  flex: 0 0 200px;
  background: #e2e8f0;
  padding: 1rem;
  border-radius: 8px;
}

.contenido {
  flex: 2 1 0%;
  background: #f8fafc;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
}

.anuncios {
  flex: 1 1 0%;
  background: #e2e8f0;
  padding: 1rem;
  border-radius: 8px;
}
```

## Buenas practicas

- Usa `flex: 1` en lugar de `flex-grow: 1` solo. La diferencia es sutil pero importante: `flex: 1` establece `flex-basis: 0%` mientras que `flex-grow: 1` mantiene el basis en `auto`. Con `basis: 0%` el espacio se reparte equitativamente desde cero; con `basis: auto` se reparte proporcionalmente al contenido.
- Para sidebars con ancho fijo usa `flex: 0 0 <ancho>`. El `0 0` significa que no crece ni se encoge, manteniendo siempre su medida exacta.
- Evita usar `flex-shrink: 0` en items con contenido largo — causará overflow. Si necesitas un ancho mínimo, usa `min-width` en lugar de bloquear el shrink completamente.

## Recursos
- [MDN - flex](https://developer.mozilla.org/es/docs/Web/CSS/flex)
- [MDN - flex-grow](https://developer.mozilla.org/es/docs/Web/CSS/flex-grow)
- [CSS-Tricks - flex-grow is weird](https://css-tricks.com/flex-grow-is-weird/)
