---
title: "Mobile-first y breakpoints"
categoria: CSS
subcategoria: Media-queries
nivel: intermedio
fecha: 2026-06-03
tags: [css, responsive, mobile-first, media-queries, breakpoints]
---

# Mobile-first y breakpoints

## ¿Qué es?

Mobile-first es una estrategia de diseño responsive que consiste en escribir los estilos base para pantallas pequeñas (móviles) y luego agregar complejidad con `min-width` media queries a medida que la pantalla crece. Es lo opuesto al enfoque tradicional de «desktop-first» que usaba `max-width` para ir deshaciendo el diseño de escritorio.

Ventajas del mobile-first:
- Obliga a priorizar el contenido esencial (no hay espacio para elementos superfluos en móvil).
- Los móviles son el dispositivo más común para navegar — tiene sentido empezar por ahí.
- El CSS resultante es más mantenible: añades complejidad progresivamente en lugar de sobrescribir y deshacer estilos.
- Mejor rendimiento en móviles: cargan solo los estilos base, sin las reglas de escritorio que luego serían sobrescritas.
- Las media queries con `min-width` son más intuitivas de leer: «a partir de 768px, haz esto».

**Breakpoints** son los anchos de viewport donde el diseño cambia. En lugar de atarlos a dispositivos específicos, se definen según el contenido: cuando tu diseño «se rompe», agregas un breakpoint. Valores comunes de referencia (no dogmáticos): 480px, 640px, 768px, 1024px, 1280px.

## Sintaxis

```css
/* Estilos base = MÓVIL (mobile-first) */
.grid {
  display: grid;
  grid-template-columns: 1fr; /* 1 columna en móvil */
  gap: 1rem;
  padding: 1rem;
}

/* Tablet: a partir de 640px */
@media (min-width: 640px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop: a partir de 1024px */
@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

## Ejemplo práctico

```html
<header class="header">
  <div class="logo">LOGO</div>
  <nav class="nav">
    <a href="#">Inicio</a>
    <a href="#">Servicios</a>
    <a href="#">Portafolio</a>
    <a href="#">Contacto</a>
  </nav>
  <button class="menu-toggle">☰</button>
</header>

<section class="cards">
  <div class="card">Tarjeta 1</div>
  <div class="card">Tarjeta 2</div>
  <div class="card">Tarjeta 3</div>
  <div class="card">Tarjeta 4</div>
</section>
```

```css
/* MÓVIL: base */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
}

.nav { display: none; }  /* menú oculto en móvil */
.menu-toggle { display: block; }

.cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  padding: 1rem;
}

/* TABLET: 640px+ */
@media (min-width: 640px) {
  .cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* DESKTOP: 1024px+ */
@media (min-width: 1024px) {
  .nav {
    display: flex;
    gap: 2rem;
  }
  .menu-toggle { display: none; }

  .cards {
    grid-template-columns: repeat(4, 1fr);
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

## Buenas practicas

- Define breakpoints con variables CSS o preprocesadores para mantenerlos consistentes: `--bp-sm: 640px; --bp-md: 768px; --bp-lg: 1024px;`. Aunque no puedas usarlas directamente en `@media`, sirven como referencia documentada.
- Usa breakpoints basados en el contenido (content-based), no en dispositivos específicos. «iPhone 15» no es un buen breakpoint; «el layout se rompe a 720px» sí lo es. Redimensiona el navegador y agrega el breakpoint justo donde el diseño deja de funcionar.
- Combina media queries con técnicas de layout intrínsecas: `repeat(auto-fill, minmax(250px, 1fr))` en Grid y `clamp()` para tipografía reducen la cantidad de breakpoints necesarios.

## Recursos
- [MDN - Media queries](https://developer.mozilla.org/es/docs/Web/CSS/CSS_media_queries/Using_media_queries)
- [MDN - Mobile first](https://developer.mozilla.org/es/docs/Web/Progressive_web_apps/Responsive/Mobile_first)
- [CSS-Tricks - A Complete Guide to CSS Media Queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)
