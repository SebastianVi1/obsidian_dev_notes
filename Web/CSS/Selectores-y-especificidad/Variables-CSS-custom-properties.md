---
title: "Variables CSS (Custom Properties)"
categoria: CSS
subcategoria: Selectores-y-especificidad
nivel: intermedio
fecha: 2026-06-03
tags: [css, variables, custom-properties, theming]
---

# Variables CSS (Custom Properties)

## ¿Qué es?

Las variables CSS, formalmente llamadas Custom Properties, permiten almacenar valores reutilizables en hojas de estilo. Se definen con un nombre que comienza con doble guion (`--nombre`) y se acceden con la función `var()`. A diferencia de las variables de preprocesadores como Sass, las de CSS son dinámicas: se heredan, se actualizan en tiempo real y responden a media queries y al contexto del DOM.

El scope se determina por el selector donde se declaran:
- `:root` (el elemento `<html>`) las hace globales.
- Cualquier otro selector las limita a ese elemento y sus descendientes (herencia).
- Se pueden redefinir dentro de media queries o selectores más específicos.

La función `var()` acepta un segundo parámetro como fallback: `var(--color, black)` devuelve `black` si `--color` no está definida. También se pueden anidar fallbacks: `var(--primario, var(--secundario, #000))`.

## Sintaxis

```css
:root {
  --color-primary: #2563eb;
  --color-bg: #f8fafc;
  --spacing-unit: 0.5rem;
  --border-radius: 8px;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.12);
}

.card {
  background: var(--color-bg);
  padding: calc(var(--spacing-unit) * 3);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-sm);
  color: var(--color-primary, blue); /* fallback */
}

/* Redefinición contextual */
.dark-theme {
  --color-primary: #60a5fa;
  --color-bg: #1e293b;
}
```

## Ejemplo práctico

```html
<div class="card">
  <h2>Título de tarjeta</h2>
  <p>Contenido que usa variables globales.</p>
</div>

<div class="card dark-theme">
  <h2>Tarjeta oscura</h2>
  <p>Mismas clases, distinto tema.</p>
</div>

<button class="btn btn-primary">Aceptar</button>
<button class="btn btn-secondary">Cancelar</button>
```

```css
:root {
  --btn-padding: 0.75rem 1.5rem;
  --btn-radius: 6px;
  --primary: #2563eb;
  --secondary: #64748b;
}

.btn {
  padding: var(--btn-padding);
  border-radius: var(--btn-radius);
  border: none;
  cursor: pointer;
  font-weight: 600;
}

.btn-primary { background: var(--primary); color: white; }
.btn-secondary { background: var(--secondary); color: white; }

/* Variables en media queries */
@media (max-width: 600px) {
  :root {
    --btn-padding: 0.5rem 1rem;
  }
}
```

## Buenas practicas

- Nombra las variables con un prefijo de categoría: `--color-*`, `--spacing-*`, `--font-*`. Esto facilita el autocompletado en el editor y hace el sistema auto-documentado.
- Usa `calc()` con variables para crear escalas derivadas: `padding: calc(var(--spacing-unit) * 2)` en lugar de definir variables para cada valor.
- Diseña temas (claro/oscuro) intercambiando variables en la raíz de un contenedor. Las variables CSS brillan aquí porque con solo cambiar una clase se propaga el tema a todos los descendientes sin re-calcular selectores.
- No abuses de variables para valores de un solo uso. Si un valor solo aparece una vez y no cambia con el contexto, no necesita ser variable.

## Recursos
- [MDN - Custom Properties](https://developer.mozilla.org/es/docs/Web/CSS/--*)
- [MDN - var()](https://developer.mozilla.org/es/docs/Web/CSS/var)
- [CSS-Tricks - A Guide to CSS Custom Properties](https://css-tricks.com/a-complete-guide-to-custom-properties/)
