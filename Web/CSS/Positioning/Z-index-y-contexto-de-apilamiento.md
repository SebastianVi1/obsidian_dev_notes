---
title: "Z-index y contexto de apilamiento"
categoria: CSS
subcategoria: Positioning
nivel: intermedio
fecha: 2026-06-03
tags: [css, z-index, stacking-context, posicionamiento]
---

# Z-index y contexto de apilamiento

## ¿Qué es?

`z-index` controla el orden de apilamiento en el eje Z (profundidad) cuando los elementos se superponen. Solo funciona en elementos con `position` distinto de `static` (o en flex/grid items). Un valor mayor coloca el elemento «más cerca del ojo», por encima de otros.

Sin embargo, `z-index` no es un valor global. Cada **contexto de apilamiento** (stacking context) es un ámbito aislado donde los `z-index` compiten solo entre elementos del mismo contexto. Un elemento con `z-index: 999999` dentro de un contexto con `z-index: 1` nunca superará a un elemento con `z-index: 2` en el contexto padre.

Se crea un nuevo contexto de apilamiento cuando un elemento cumple cualquiera de estas condiciones:
- `position` distinto de `static` + `z-index` distinto de `auto`
- `opacity` menor a 1
- `transform`, `filter`, `perspective`, `clip-path` distintos de `none`
- `will-change: transform` (u otras propiedades que crean stacking context)
- `isolation: isolate` (explícitamente)
- Elemento raíz (`<html>`) — siempre hay un contexto inicial

El orden dentro de un contexto sigue esta jerarquía (de atrás hacia adelante): fondo y bordes del elemento → `z-index` negativo → elementos en flujo (block) → floats → elementos inline → `z-index: auto` / `z-index: 0` → `z-index` positivo.

## Sintaxis

```css
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  z-index: 1000;
}

.modal-content {
  position: fixed;
  z-index: 1100;
}

.dropdown {
  position: absolute;
  z-index: 50;
}

.tooltip {
  position: absolute;
  z-index: 100;
}
```

## Ejemplo práctico

```html
<div class="container">
  <div class="box box1">Caja 1 — z-index: 2</div>
  <div class="box box2">
    Caja 2 — z-index: 1 (pero crea stacking context)
    <div class="inner">Inner — z-index: 999</div>
  </div>
  <div class="box box3">Caja 3 — z-index: 3</div>
</div>
```

```css
.container { position: relative; }

.box {
  position: absolute;
  width: 200px;
  height: 150px;
  padding: 1rem;
  border-radius: 8px;
}

.box1 {
  background: #dbeafe;
  top: 20px;
  left: 20px;
  z-index: 2;
}

.box2 {
  background: #fef3c7;
  top: 60px;
  left: 60px;
  z-index: 1;
  opacity: 0.99; /* ¡Crea nuevo stacking context! */
}

.box3 {
  background: #d1fae5;
  top: 100px;
  left: 100px;
  z-index: 3; /* Se muestra encima de box1 y box2 */
}

.inner {
  background: #ef4444;
  color: white;
  padding: 0.5rem;
  position: absolute;
  z-index: 999; /* Atrapado en el contexto de box2 — no supera a box3 */
}
```

## Buenas practicas

- Define una escala de `z-index` con variables CSS y documenta los rangos: `--z-dropdown: 100; --z-sticky: 200; --z-modal-backdrop: 500; --z-modal: 600; --z-tooltip: 700`. Así evitas la guerra de `z-index: 99999`.
- Si un elemento con `z-index` alto no se muestra encima, busca si algún ancestro crea un contexto de apilamiento. El culpable suele ser `opacity < 1` o `transform` en un padre intermedio.
- Usa `isolation: isolate` para crear un contexto de apilamiento explícito sin efectos secundarios. Es más semántico que `opacity: 0.99` u otros trucos.

## Recursos
- [MDN - z-index](https://developer.mozilla.org/es/docs/Web/CSS/z-index)
- [MDN - Stacking context](https://developer.mozilla.org/es/docs/Web/CSS/CSS_positioned_layout/Understanding_z-index/Stacking_context)
- [CSS-Tricks - What the heck, z-index?](https://www.joshwcomeau.com/css/stacking-contexts/)
