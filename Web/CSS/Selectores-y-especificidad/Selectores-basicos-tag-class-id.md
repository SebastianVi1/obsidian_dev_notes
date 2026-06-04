---
title: "Selectores básicos: tag, class, id"
categoria: CSS
subcategoria: Selectores-y-especificidad
nivel: basico
fecha: 2026-06-03
tags: [css, selectores, fundamentos, html]
---

# Selectores básicos: tag, class, id

## ¿Qué es?

Los selectores son patrones que le indican al navegador qué elementos HTML deben recibir los estilos definidos en un bloque CSS. Son el puente entre tu HTML y tu CSS, y entenderlos es el primer paso para dominar el diseño web.

Existen tres tipos fundamentales de selectores: por etiqueta (tag), por clase (class) y por ID (id). Cada uno tiene un nivel de especificidad distinto que determina qué estilo prevalece cuando múltiples reglas apuntan al mismo elemento.

- **Selector de etiqueta**: aplica estilos a todos los elementos de un tipo (ej. `p`, `h1`, `div`).
- **Selector de clase**: aplica estilos a cualquier elemento que tenga ese valor en el atributo `class`. Es el más usado en proyectos reales por su reusabilidad.
- **Selector de ID**: aplica estilos a un único elemento con ese `id`. En CSS moderno se evita usar IDs para estilos por su alta especificidad y falta de reusabilidad.

## Sintaxis

```css
/* Selector de etiqueta */
p {
  color: #333;
  line-height: 1.6;
}

/* Selector de clase — prefijo punto (.) */
.card {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

/* Selector de ID — prefijo numeral (#) */
#main-header {
  background: #1a1a2e;
  color: white;
  padding: 1rem 2rem;
}
```

## Ejemplo práctico

```html
<header id="main-header">
  <h1>Mi Sitio</h1>
</header>

<section>
  <div class="card">
    <h2>Tarjeta 1</h2>
    <p>Contenido de ejemplo dentro de una tarjeta con clase.</p>
  </div>
  <div class="card">
    <h2>Tarjeta 2</h2>
    <p>Misma clase, otro elemento — reusabilidad real.</p>
  </div>
</section>
```

```css
h2 { color: #16213e; }

.card {
  max-width: 300px;
  margin: 1rem auto;
  border: 1px solid #e0e0e0;
}

#main-header { text-align: center; }
```

## Buenas practicas

- Prefiere selectores de clase sobre selectores de ID para estilos: las clases son reutilizables y mantienen la especificidad baja y predecible.
- Usa selectores de etiqueta solo para estilos globales base (reset, tipografía) y evita anidarlos profundamente porque reduce la mantenibilidad.
- Nombra las clases con significado semántico (`.btn-primary`, `.nav__link`), no con descripciones visuales (`.red-text`, `.margin-20`) que quedan obsoletas si el diseño cambia.

## Recursos
- [MDN - Selectores CSS](https://developer.mozilla.org/es/docs/Web/CSS/CSS_selectors)
- [CSS-Tricks - Selectores CSS](https://css-tricks.com/how-css-selectors-work/)
