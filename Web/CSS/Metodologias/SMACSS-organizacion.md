---
title: "SMACSS: organización de CSS"
categoria: CSS
subcategoria: Metodologias
nivel: intermedio
fecha: 2026-06-03
tags: [css, metodologias, smacss, arquitectura, organizacion]
---

# SMACSS: organización de CSS

## ¿Qué es?

SMACSS (Scalable and Modular Architecture for CSS) es una guía de arquitectura creada por Jonathan Snook (Snook.ca) que propone organizar el CSS en cinco categorías según el propósito de las reglas, en lugar de seguir la estructura del HTML o una convención de nombres estricta.

Las cinco categorías son:

1. **Base**: estilos de elementos HTML sin clases. Resets, normalizaciones, tipografía base del documento. Ej: `body { font-family: sans-serif; }`, `a { color: blue; }`. Solo selectores de tipo y atributos, nunca `!important`.
2. **Layout**: elementos que organizan la página en regiones estructurales: header, footer, sidebar, main, grid principal. Se recomienda prefijarlos con `l-` o `layout-` para distinguirlos visualmente. Ej: `.l-header`, `.l-sidebar`, `.l-grid`.
3. **Module**: componentes reutilizables e independientes. Es la mayor parte del CSS. Botones, tarjetas, formularios, modales, carruseles. Los módulos están diseñados para existir como componentes autónomos y no deben depender de un contexto específico. Se recomienda evitar selectores de ID y usar clases.
4. **State**: estilos que indican un estado del módulo o layout. Se aplican y remueven dinámicamente con JS (o pseudo-clases). Se prefijan con `is-` o `has-`. Ej: `.is-active`, `.is-collapsed`, `.has-error`, `.is-loading`. Pueden usar `!important` legítimamente porque un estado debe siempre prevalecer.
5. **Theme**: variaciones visuales que pueden cambiar sin afectar la estructura. Colores, tipografías, bordes. Útiles para sitios con múltiples temas. Se prefijan con `theme-`. Ej: `.theme-dark`, `.theme-christmas`. Separar el tema permite cambiarlo globalmente tocando pocas reglas.

Principios adicionales de SMACSS:
- Minimizar la profundidad de los selectores (máximo 3 niveles recomendados).
- Los módulos deben funcionar en cualquier contexto: no asumas que un módulo estará dentro de otro específico.
- Usa categorías como estructura mental y de archivos, no como regla estricta. El objetivo es la previsibilidad, no el dogmatismo.

## Sintaxis

```css
/* ===== BASE ===== */
html { box-sizing: border-box; }
*, *::before, *::after { box-sizing: inherit; }
body { font-family: system-ui, sans-serif; line-height: 1.6; }
a { color: #2563eb; }
img { max-width: 100%; height: auto; }

/* ===== LAYOUT ===== */
.l-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.l-header {
  background: #1e293b;
  color: white;
  padding: 1rem;
}

.l-main {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: 2rem;
}

.l-footer {
  text-align: center;
  padding: 2rem;
  background: #f1f5f9;
}

/* ===== MODULE ===== */
.btn {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  border: none;
  cursor: pointer;
  font-weight: 600;
}

.btn-primary {
  background: #2563eb;
  color: white;
}

.media {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.media__image { width: 80px; height: 80px; border-radius: 8px; }
.media__body { flex: 1; }

/* ===== STATE ===== */
.is-active {
  display: block;
}

.is-collapsed {
  display: none;
}

.has-error {
  border-color: #ef4444;
}

.is-loading {
  opacity: 0.6;
  pointer-events: none;
}

/* ===== THEME ===== */
.theme-dark {
  --bg: #0f172a;
  --text: #e2e8f0;
  --primary: #60a5fa;
}

.theme-dark .l-header {
  background: #020617;
}

.theme-dark .btn-primary {
  background: #60a5fa;
  color: #0f172a;
}
```

## Ejemplo práctico

```html
<!-- Layout completo con SMACSS -->
<div class="l-container theme-dark">
  <header class="l-header">
    <h1>Mi Sitio</h1>
  </header>

  <main class="l-main">
    <aside class="l-sidebar">
      <div class="media">
        <img class="media__image" src="avatar.jpg" alt="">
        <div class="media__body">
          <p>Perfil de usuario con módulo media.</p>
        </div>
      </div>
    </aside>

    <section class="l-content">
      <button class="btn btn-primary is-loading">
        Guardando...
      </button>

      <div class="alert is-active has-error">
        Error en el formulario.
      </div>
    </section>
  </main>

  <footer class="l-footer">Todos los derechos reservados.</footer>
</div>
```

## Buenas practicas

- Separa físicamente las categorías en archivos (`base.css`, `layout.css`, `modules.css`, `state.css`, `theme.css`) o en carpetas con un preprocesador/postCSS que las combine. Esto fuerza la disciplina mental de qué va dónde.
- Los prefijos de estado (`is-`, `has-`) son el mayor aporte de SMACSS que sobrevive en otras metodologías. Úsalos aunque no adoptes SMACSS completo: comunican intención claramente y facilitan el testing.
- SMACSS es más una filosofía que un conjunto estricto de reglas. Puedes combinarlo con BEM para nombrar módulos (`media__body`) mientras usas la categorización SMACSS para organizar archivos.

## Recursos
- [SMACSS - Official site](http://smacss.com/)
- [SMACSS - Categorizing CSS Rules](http://smacss.com/book/categorizing)
- [CSS-Tricks - SMACSS](https://css-tricks.com/methods-organize-css/)
