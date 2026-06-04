---
title: "Pseudo-elementos"
categoria: CSS
subcategoria: Selectores-y-especificidad
nivel: intermedio
fecha: 2026-06-03
tags: [css, pseudo-elementos, before, after, placeholder]
---

# Pseudo-elementos

## ¿Qué es?

Los pseudo-elementos actúan como elementos virtuales que no existen en el HTML pero pueden estilizarse con CSS. Se escriben con doble dos puntos (`::`) para distinguirlos de las pseudo-clases, aunque por retrocompatibilidad algunos también funcionan con un solo `:`.

A diferencia de las pseudo-clases (que representan estados), los pseudo-elementos representan partes específicas de un elemento o permiten insertar contenido generado en la página. Los más importantes son:

- **`::before` y `::after`**: crean un hijo virtual al inicio o final del contenido del elemento. Requieren la propiedad `content` para ser visibles. Son la base de muchos patrones decorativos sin modificar el HTML.
- **`::first-line` y `::first-letter`**: aplican estilos a la primera línea o primera letra de un bloque de texto, útiles para capitulares o leads.
- **`::placeholder`**: estiliza el texto de placeholder de `input` y `textarea`.
- **`::selection`**: estiliza el texto seleccionado por el usuario.
- **`::marker`**: estiliza los marcadores de listas (`<li>`).

## Sintaxis

```css
/* Contenido generado */
.alert::before {
  content: "⚠️ ";
  margin-right: 0.5rem;
}

.citation::after {
  content: " (" attr(data-source) ")";
  font-size: 0.85em;
  color: #666;
}

/* Texto */
p::first-letter {
  font-size: 3em;
  font-weight: bold;
  float: left;
  line-height: 0.8;
  margin-right: 0.1em;
}

::selection {
  background: #fde68a;
  color: #1e293b;
}

/* Placeholder */
input::placeholder {
  color: #94a3b8;
  font-style: italic;
}
```

## Ejemplo práctico

```html
<blockquote class="quote" data-author="Albert Einstein">
  La imaginación es más importante que el conocimiento.
</blockquote>

<input type="email" placeholder="tu@email.com" required>

<ol class="pasos">
  <li>Mezclar ingredientes secos</li>
  <li>Añadir huevos y leche</li>
  <li>Hornear 30 minutos</li>
</ol>
```

```css
.quote { position: relative; padding: 1rem 2rem; }

.quote::before {
  content: "\201C";
  font-size: 4rem;
  color: #cbd5e1;
  position: absolute;
  left: 0;
  top: -0.5rem;
}

.quote::after { content: " — " attr(data-author); }

input:invalid::placeholder { color: #ef4444; }

.pasos li::marker {
  color: #2563eb;
  font-weight: bold;
}
```

## Buenas practicas

- Usa `::before` y `::after` para decoración, no para contenido esencial. El contenido generado con CSS no es accesible para lectores de pantalla ni se copia al seleccionar texto; no pongas información crítica allí.
- La propiedad `content` acepta `attr(nombre-atributo)` para mostrar valores de atributos HTML dinámicamente. Muy útil para tooltips, breadcrumbs, o citas como en el ejemplo.
- `::placeholder` debe usarse con moderación: no repliques la etiqueta del campo, el placeholder es una ayuda secundaria. El color debe tener suficiente contraste (mínimo 4.5:1) para ser legible.

## Recursos
- [MDN - Pseudo-elementos](https://developer.mozilla.org/es/docs/Web/CSS/Pseudo-elements)
- [CSS-Tricks - ::before and ::after](https://css-tricks.com/almanac/selectors/a/after-and-before/)
