---
title: "Performance y aceleración por hardware"
categoria: CSS
subcategoria: Animaciones
nivel: avanzado
fecha: 2026-06-03
tags: [css, rendimiento, will-change, gpu, compositing, performance]
---

# Performance y aceleración por hardware

## ¿Qué es?

La aceleración por hardware (GPU acceleration) es el proceso por el cual ciertas operaciones gráficas se delegan a la GPU en lugar de ejecutarse en la CPU. En CSS, esto ocurre cuando el navegador promueve un elemento a su propia capa de composición (compositor layer), permitiendo que transformaciones y cambios de opacidad se procesen directamente en la GPU sin disparar recálculos de layout o repintado.

El pipeline de renderizado del navegador tiene cinco etapas (en orden de costo):
1. **JavaScript**: ejecución de scripts y cambios de estilo.
2. **Style**: recálculo de reglas CSS aplicables.
3. **Layout**: cálculo de geometría (posiciones, tamaños).
4. **Paint**: dibujar píxeles (colores, fondos, sombras, bordes).
5. **Composite**: unir capas y enviar a pantalla.

Cada propiedad CSS dispara diferentes etapas:
- **Solo composite** (más barato): `transform`, `opacity`.
- **Paint + composite**: `color`, `background-color`, `box-shadow`, `border-color`, `outline`.
- **Layout + paint + composite** (más caro): `width`, `height`, `margin`, `padding`, `top`, `left`, `right`, `bottom`, `font-size`, `display`.

Para animaciones fluidas a 60fps, cada frame debe completarse en ~16ms. Animar propiedades que disparan layout o paint hace casi imposible mantener esa tasa.

**`will-change`** es una propiedad que le avisa al navegador qué propiedades van a cambiar, permitiéndole preparar capas de composición por adelantado. Debe usarse con moderación: cada capa consume memoria GPU (~3-4 MB en móviles), y crear demasiadas puede saturar la memoria y causar el efecto contrario (jank).

## Sintaxis

```css
/* Bueno: avisar antes de una animación */
.elemento-animable {
  will-change: transform;
}

/* Mejor: aplicar solo cuando se necesita (con JS) */
/* En CSS solo para animaciones que SIEMPRE van a ocurrir */
.card-draggable {
  will-change: transform, opacity;
}

/* Promover a capa con fallback (truco legacy) */
.gpu-layer {
  transform: translateZ(0);
  /* o transform: translate3d(0, 0, 0) */
  /* o backface-visibility: hidden */
}

/* Evitar: no usar will-change en cientos de elementos */
/* .item { will-change: transform; } — ¡MAL! */
```

## Ejemplo práctico

```html
<div class="perf-demo">
  <h3>Mala práctica vs Buena práctica</h3>

  <!-- MAL: animando "left" dispara layout en cada frame -->
  <div class="box bad-animation">Animando left</div>

  <!-- BIEN: animando "transform" solo composite -->
  <div class="box good-animation">Animando transform</div>
</div>

<div class="scroll-container">
  <div class="scroll-item">Contenido con optimización de scroll</div>
</div>
```

```css
@keyframes moveBad {
  to { left: 300px; }  /* dispara layout */
}

@keyframes moveGood {
  to { transform: translateX(300px); }  /* solo composite */
}

.bad-animation {
  position: relative;
  animation: moveBad 2s infinite alternate;
  background: #ef4444;
  color: white;
}

.good-animation {
  animation: moveGood 2s infinite alternate;
  background: #22c55e;
  color: white;
}

.box {
  width: 100px;
  height: 50px;
  padding: 0.5rem;
  margin: 0.5rem 0;
  border-radius: 6px;
  display: grid;
  place-items: center;
  font-size: 0.7rem;
}

/* Optimizar scroll con containment */
.scroll-container {
  overflow-y: auto;
  height: 200px;
  contain: strict;       /* aislamiento completo de layout */
  content-visibility: auto; /* renderizado bajo demanda */
}

.scroll-item {
  height: 60px;
  padding: 1rem;
  border-bottom: 1px solid #e2e8f0;
}
```

Medición práctica: abre DevTools → Performance → graba mientras se ejecutan ambas animaciones. En el flame chart, la animación `bad` mostrará picos morados (layout) y verdes (paint) constantes; la animación `good` mostrará solo capas verdes de composite, mucho más cortas y estables.

## Buenas practicas

- Anima solo `transform` y `opacity`. Es la regla de oro del rendimiento CSS. Si necesitas animar otra propiedad (como `width`), replantea el diseño para usar `transform: scaleX()` o `clip-path` en su lugar.
- No uses `will-change` como propiedad estática en muchos elementos. Aplícala dinámicamente con JS justo antes de la animación y remuévela al terminar: `element.addEventListener('mouseenter', () => el.style.willChange = 'transform'); el.addEventListener('animationend', () => el.style.willChange = 'auto');`
- Para optimizar scroll en listas largas, usa `content-visibility: auto` y `contain: strict` en contenedores de scroll. El navegador omitirá el renderizado de elementos fuera del viewport, reduciendo drásticamente el trabajo de layout y paint.
- Monitorea con DevTools: el panel «Layers» (en Chrome) te muestra qué elementos están en su propia capa y cuánta memoria consumen. Si ves docenas de capas innecesarias, revisa tu uso de `will-change` y `transform: translateZ(0)`.

## Recursos
- [MDN - will-change](https://developer.mozilla.org/es/docs/Web/CSS/will-change)
- [MDN - CSS Containment](https://developer.mozilla.org/es/docs/Web/CSS/CSS_containment)
- [web.dev - Rendering performance](https://web.dev/articles/rendering-performance)
- [CSS-Tricks - will-change](https://css-tricks.com/almanac/properties/w/will-change/)
