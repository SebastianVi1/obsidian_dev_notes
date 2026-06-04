---
title: "Preferencias del usuario"
categoria: CSS
subcategoria: Media-queries
nivel: intermedio
fecha: 2026-06-03
tags: [css, media-queries, accesibilidad, prefers-color-scheme, prefers-reduced-motion]
---

# Preferencias del usuario

## ¿Qué es?

Las media queries de preferencias del usuario permiten adaptar el diseño a las configuraciones de accesibilidad y personalización del sistema operativo. En lugar de forzar un tema claro u oscuro, el sitio respeta lo que el usuario ya configuró en su dispositivo, mejorando la experiencia y la accesibilidad.

Las principales media features de preferencias son:

- **`prefers-color-scheme`**: detecta si el sistema usa tema claro (`light`) u oscuro (`dark`). Es la base del «dark mode» moderno. No reemplaza un toggle manual (el usuario debe poder sobrescribirlo), pero define un default respetuoso.
- **`prefers-reduced-motion`**: detecta si el usuario prefiere reducir animaciones (`reduce`). Personas con trastornos vestibulares pueden experimentar mareos con animaciones excesivas. Respetar esta preferencia es un requisito de accesibilidad WCAG 2.3.3.
- **`prefers-contrast`**: indica si el usuario prefiere alto contraste (`high`), bajo contraste (`low`), o el ajuste personalizado (`custom`).
- **`prefers-reduced-data`**: sugiere que el usuario prefiere ahorrar datos (imágenes más ligeras, menos fuentes externas).
- **`forced-colors`**: detecta si está activo el modo de alto contraste de Windows (`active`), que fuerza una paleta de colores limitada.
- **`prefers-color-scheme` + `light-dark()`**: la función CSS `light-dark(light-color, dark-color)` elige automáticamente el color según el esquema, sin necesidad de duplicar reglas en media queries.

## Sintaxis

```css
:root {
  --bg-color: #ffffff;
  --text-color: #1a1a2e;
  --primary: #2563eb;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-color: #0f172a;
    --text-color: #e2e8f0;
    --primary: #60a5fa;
  }
}

body {
  background: var(--bg-color);
  color: var(--text-color);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Ejemplo práctico

```html
<!-- Toggle manual que respeta preferencia inicial del SO -->
<button class="theme-toggle" aria-label="Cambiar tema">
  <span class="icon-sun">☀️</span>
  <span class="icon-moon">🌙</span>
</button>

<div class="content">
  <h1>Título principal</h1>
  <p>Este sitio respeta tu preferencia de tema del sistema.</p>
  <div class="animated-box">Caja con animación respetuosa</div>
</div>
```

```css
:root {
  --bg: #ffffff;
  --text: #1a1a2e;
  --surface: #f8fafc;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f172a;
    --text: #e2e8f0;
    --surface: #1e293b;
  }
}

body {
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, sans-serif;
}

.content { max-width: 600px; margin: 2rem auto; padding: 2rem; }

.animated-box {
  padding: 2rem;
  background: var(--surface);
  border-radius: 8px;
  animation: fadeInUp 0.6s ease-out;
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Respetar preferencia de reducción de movimiento */
@media (prefers-reduced-motion: reduce) {
  .animated-box { animation: none; }
}

/* Toggle de tema manual con JS: agrega clase [data-theme="dark"] */
[data-theme="dark"] {
  --bg: #0f172a;
  --text: #e2e8f0;
  --surface: #1e293b;
}

.theme-toggle .icon-sun { display: none; }
.theme-toggle .icon-moon { display: inline; }

[data-theme="dark"] .theme-toggle .icon-sun { display: inline; }
[data-theme="dark"] .theme-toggle .icon-moon { display: none; }
```

## Buenas practicas

- Implementa siempre el toggle de tema manual además de respetar `prefers-color-scheme`. El usuario debe poder sobrescribir la preferencia del SO para tu sitio específico. Guarda la elección en `localStorage`.
- La regla `prefers-reduced-motion: reduce` no debe eliminar todas las animaciones, sino reducirlas a lo esencial. Las animaciones funcionales (feedback de clic, indicadores de carga) pueden mantenerse si son sutiles y breves.
- Prueba `forced-colors: active` en Windows (Modo de alto contraste). Muchos diseños se rompen completamente. Usa `currentColor` y propiedades del sistema como `Canvas` y `CanvasText` para degradar elegantemente.

## Recursos
- [MDN - prefers-color-scheme](https://developer.mozilla.org/es/docs/Web/CSS/@media/prefers-color-scheme)
- [MDN - prefers-reduced-motion](https://developer.mozilla.org/es/docs/Web/CSS/@media/prefers-reduced-motion)
- [CSS-Tricks - A Complete Guide to Dark Mode on the Web](https://css-tricks.com/a-complete-guide-to-dark-mode-on-the-web/)
- [web.dev - prefers-reduced-motion](https://web.dev/articles/prefers-reduced-motion)
