---
title: "Transitions"
categoria: CSS
subcategoria: Animaciones
nivel: intermedio
fecha: 2026-06-03
tags: [css, transitions, animaciones, transiciones]
---

# Transitions

## ¿Qué es?

Las transiciones CSS permiten suavizar el cambio entre dos estados de un elemento. Cuando una propiedad CSS cambia de valor (por hover, focus, clases añadidas con JS, etc.), la transición interpola gradualmente los valores intermedios en lugar de aplicar el cambio instantáneamente.

Las transiciones se definen con cuatro propiedades, o con el shorthand `transition`:

- **`transition-property`**: qué propiedad(es) animar. Puede ser una propiedad específica (`opacity`, `transform`, `background-color`), `all` (todas, pero cuidado con el rendimiento), o `none`.
- **`transition-duration`**: cuánto dura la animación. En segundos (`s`) o milisegundos (`ms`). Valores típicos: `0.2s` a `0.5s` para micro-interacciones; `0.5s` a `1s` para cambios mayores.
- **`transition-timing-function`**: la curva de aceleración. Controla cómo progresa la interpolación en el tiempo.
  - `ease` (default): inicio y final suaves.
  - `linear`: velocidad constante.
  - `ease-in`: empieza lento, acelera al final.
  - `ease-out`: empieza rápido, desacelera al final.
  - `ease-in-out`: lento al inicio y al final.
  - `cubic-bezier()`: curva personalizada.
- **`transition-delay`**: tiempo de espera antes de iniciar la transición.

El shorthand: `transition: property duration timing-function delay`.

## Sintaxis

```css
.btn {
  background: #2563eb;
  color: white;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  cursor: pointer;

  transition:
    background 0.2s ease,
    transform 0.15s ease,
    box-shadow 0.2s ease;
}

.btn:hover {
  background: #1d4ed8;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.4);
}

.btn:active {
  transform: translateY(0);
}

/* Transición con cubic-bezier personalizado */
.card {
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.card:hover {
  transform: scale(1.05);
}
```

## Ejemplo práctico

```html
<button class="btn-primary">Hover me</button>

<div class="panel">
  <div class="panel-header">Haz clic para expandir</div>
  <div class="panel-body">
    Contenido oculto que se revela con transición suave de altura y opacidad.
  </div>
</div>

<nav class="nav-links">
  <a href="#">Inicio</a>
  <a href="#">Servicios</a>
  <a href="#">Contacto</a>
</nav>
```

```css
.panel-header {
  background: #1e293b;
  color: white;
  padding: 1rem;
  cursor: pointer;
  border-radius: 8px;
}

.panel-body {
  max-height: 0;
  overflow: hidden;
  opacity: 0;
  padding: 0 1rem;
  transition:
    max-height 0.4s ease,
    opacity 0.3s ease,
    padding 0.3s ease;
}

.panel.open .panel-body {
  max-height: 200px;
  opacity: 1;
  padding: 1rem;
}

.nav-links a {
  text-decoration: none;
  color: #475569;
  padding: 0.5rem 0;
  position: relative;
  transition: color 0.2s ease;
}

.nav-links a::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: #2563eb;
  transition: width 0.3s ease;
}

.nav-links a:hover { color: #2563eb; }
.nav-links a:hover::after { width: 100%; }
```

## Buenas practicas

- Anima solo `transform` y `opacity` siempre que sea posible. Estas dos propiedades son las más eficientes porque solo activan la etapa de composición (composite) del pipeline de renderizado, sin disparar layout ni paint. Evita animar `width`, `height`, `top`, `left` y `margin`.
- Usa `transition` en el estado base del elemento, no en el `:hover`. Así la transición se aplica tanto al entrar (hover on) como al salir (hover off). Si la pones solo en `:hover`, la animación de salida será instantánea.
- No uses `transition: all`. Especifica cada propiedad individualmente. `all` hace que cualquier cambio futuro active transiciones, incluyendo propiedades que no deberían animarse, con costo de rendimiento.

## Recursos
- [MDN - transition](https://developer.mozilla.org/es/docs/Web/CSS/transition)
- [MDN - Using CSS transitions](https://developer.mozilla.org/es/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
- [CSS-Tricks - transition](https://css-tricks.com/almanac/properties/t/transition/)
