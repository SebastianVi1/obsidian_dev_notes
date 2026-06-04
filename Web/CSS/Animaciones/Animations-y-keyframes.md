---
title: "Animations y @keyframes"
categoria: CSS
subcategoria: Animaciones
nivel: intermedio
fecha: 2026-06-03
tags: [css, animations, keyframes, animaciones]
---

# Animations y @keyframes

## ¿Qué es?

Mientras que las transiciones solo interpolan entre dos estados (A → B), las `@keyframes` permiten definir animaciones multi-etapa con control total sobre cada fotograma. Puedes crear secuencias complejas con múltiples paradas, repeticiones, alternancia de dirección y pausas, todo sin JavaScript.

Una animación CSS se compone de dos partes:
1. **`@keyframes`**: define la línea de tiempo de la animación con reglas de porcentaje (`0%`, `50%`, `100%` o `from`/`to`). En cada parada especificas qué propiedades deben tener los valores correspondientes.
2. **Propiedades de animación** en el elemento:
   - `animation-name`: nombre del `@keyframes`.
   - `animation-duration`: duración (`s` o `ms`).
   - `animation-timing-function`: curva de aceleración (puede ser distinta para toda la animación).
   - `animation-delay`: retraso antes de empezar.
   - `animation-iteration-count`: número de repeticiones (`infinite` para bucle).
   - `animation-direction`: `normal`, `reverse`, `alternate` (ida y vuelta), `alternate-reverse`.
   - `animation-fill-mode`: estado antes/después de la animación — `none`, `forwards` (mantiene último frame), `backwards` (aplica primer frame durante delay), `both`.
   - `animation-play-state`: `running` o `paused` (para pausar con JS o hover).
   - Shorthand: `animation: name duration timing-function delay iteration-count direction fill-mode play-state`.

## Sintaxis

```css
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-100px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes pulse {
  0%   { transform: scale(1); }
  50%  { transform: scale(1.05); }
  100% { transform: scale(1); }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.elemento {
  animation: slideIn 0.5s ease-out both;
}

.cargando {
  animation: spin 1s linear infinite;
}

.boton-pulso {
  animation: pulse 2s ease-in-out infinite;
}
```

## Ejemplo práctico

```html
<div class="skeleton-loader">
  <div class="skeleton-avatar"></div>
  <div class="skeleton-lines">
    <div class="skeleton-line"></div>
    <div class="skeleton-line short"></div>
  </div>
</div>

<div class="notification">
  <span class="notification-badge">3</span>
  Notificaciones
</div>
```

```css
/* Skeleton loader con animación shimmer */
@keyframes shimmer {
  0%   { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.skeleton-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(90deg, #e2e8f0 25%, #f1f5f9 50%, #e2e8f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}

.skeleton-line {
  height: 14px;
  border-radius: 4px;
  background: linear-gradient(90deg, #e2e8f0 25%, #f1f5f9 50%, #e2e8f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  margin-bottom: 0.5rem;
}

.skeleton-line.short { width: 60%; }

/* Badge de notificación con bounce */
@keyframes bounce {
  0%, 100% { transform: scale(1); }
  50%      { transform: scale(1.3); }
}

.notification-badge {
  animation: bounce 0.6s ease-in-out 3; /* solo 3 veces */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  background: #ef4444;
  color: white;
  font-size: 0.7rem;
  border-radius: 50%;
}
```

## Buenas practicas

- Usa `animation-fill-mode: both` como default para la mayoría de animaciones de entrada. Garantiza que el elemento empiece invisible (si `from` tiene `opacity: 0`) incluso durante el `animation-delay`, y que mantenga el estado final al terminar.
- Respeta `prefers-reduced-motion`: envuelve tus animaciones en `@media (prefers-reduced-motion: no-preference)`. Los usuarios que prefieren menos movimiento no deberían ver animaciones decorativas.
- Evita animar `width`, `height`, `margin`, `padding` y `top/left`. Como con las transiciones, solo `transform` y `opacity` se ejecutan en la etapa de composición. Animar `box-shadow` o `filter: blur()` es caro en GPU.

## Recursos
- [MDN - @keyframes](https://developer.mozilla.org/es/docs/Web/CSS/@keyframes)
- [MDN - animation](https://developer.mozilla.org/es/docs/Web/CSS/animation)
- [CSS-Tricks - animation](https://css-tricks.com/almanac/properties/a/animation/)
