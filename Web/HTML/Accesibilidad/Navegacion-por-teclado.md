---
title: "Navegación por Teclado"
categoria: HTML
subcategoria: Accesibilidad
nivel: intermedio
fecha: 2026-06-03
tags: [html, accesibilidad, teclado, tabindex, focus, focus-visible]
---

# Navegación por Teclado

## ¿Qué es?

La navegación por teclado es la capacidad de interactuar con una página web usando exclusivamente el teclado, sin ratón ni pantalla táctil. Es un requisito fundamental de accesibilidad (WCAG 2.1, criterio 2.1.1) y es esencial para usuarios con discapacidad motriz, personas que usan lectores de pantalla, y usuarios avanzados que prefieren la eficiencia del teclado.

El atributo `tabindex` controla si un elemento puede recibir foco y en qué orden dentro de la secuencia de tabulación. Sus valores principales son: `0` (incluye el elemento en el orden natural de tabulación, según su posición en el DOM), `-1` (el elemento no es alcanzable con Tab pero sí puede recibir foco programáticamente con JavaScript), y valores positivos (`1`, `2`, `3`...) que definen un orden de tabulación explícito (fuertemente desaconsejado por la complejidad de mantenimiento que genera).

Los elementos interactivos nativos (`<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`) son focusables por defecto y no necesitan `tabindex`. La gestión del foco (`focus`) es especialmente importante en aplicaciones de una sola página (SPA) y componentes dinámicos como modales, menús desplegables y pestañas, donde JavaScript debe mover el foco activamente al contenido relevante.

## Sintaxis

```html
<!-- Elemento interactivo nativo: enfocable sin tabindex -->
<a href="/perfil">Mi perfil</a>
<button>Enviar</button>
<input type="text" placeholder="Buscar">

<!-- Elemento no interactivo hecho enfocable con tabindex="0" -->
<div tabindex="0" role="button" aria-pressed="false"
     onclick="toggle(this)" onkeydown="handleKey(event)">
    Alternar opción
</div>

<!-- Elemento enfocable solo por JavaScript (tabindex="-1") -->
<div id="mensaje-error" tabindex="-1" role="alert">
    Ocurrió un error al enviar el formulario.
</div>

<!-- Diálogo modal con gestión de foco -->
<div role="dialog" aria-labelledby="titulo-modal" aria-modal="true" hidden>
    <h2 id="titulo-modal">Confirmación</h2>
    <p>¿Estás seguro de que deseas eliminar este elemento?</p>
    <button class="btn-confirmar">Eliminar</button>
    <button class="btn-cancelar" autofocus>Cancelar</button>
</div>
```

## Ejemplo práctico

Un modal accesible con gestión del foco y trampa de tabulación:

```html
<button id="abrir-modal">Eliminar cuenta</button>

<div id="modal" role="dialog" aria-labelledby="modal-titulo"
     aria-describedby="modal-desc" aria-modal="true" hidden>
    <h2 id="modal-titulo">Eliminar cuenta</h2>
    <p id="modal-desc">Esta acción es permanente. Todos tus datos se perderán.</p>
    <button id="confirmar">Sí, eliminar</button>
    <button id="cancelar">Cancelar</button>
</div>

<script>
const modal = document.getElementById('modal');
const abrir = document.getElementById('abrir-modal');
const cancelar = document.getElementById('cancelar');
const confirmar = document.getElementById('confirmar');
const focusables = () => modal.querySelectorAll('button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])');

abrir.addEventListener('click', () => {
    modal.hidden = false;
    cancelar.focus();
});

cancelar.addEventListener('click', () => {
    modal.hidden = true;
    abrir.focus();
});

// Trampa de foco dentro del modal
modal.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
        modal.hidden = true;
        abrir.focus();
    }
    if (e.key === 'Tab') {
        const f = [...focusables()];
        const first = f[0];
        const last = f[f.length - 1];
        if (e.shiftKey && document.activeElement === first) {
            e.preventDefault();
            last.focus();
        } else if (!e.shiftKey && document.activeElement === last) {
            e.preventDefault();
            first.focus();
        }
    }
});
</script>
```

## Buenas prácticas

- No usar `tabindex` con valores positivos; mantener el orden natural del DOM y usar `tabindex="0"` o `tabindex="-1"` únicamente.
- Todo elemento interactivo debe ser operable con teclado, incluyendo los que se crean con JavaScript y elementos personalizados.
- Al abrir un modal, mover el foco al primer elemento interactivo dentro de él y atrapar la tabulación para que no escape al contenido de fondo.
- Usar `:focus-visible` en CSS en lugar de `:focus` para mostrar indicadores de foco solo a usuarios de teclado, no a usuarios de ratón.
- Proporcionar un enlace de "saltar al contenido principal" (skip link) al inicio de la página para evitar la navegación repetitiva.

## Recursos
- [MDN - Atributo tabindex](https://developer.mozilla.org/es/docs/Web/HTML/Global_attributes/tabindex)
- [MDN - Accesibilidad de teclado](https://developer.mozilla.org/es/docs/Web/Accessibility/Keyboard-navigable_JavaScript_widgets)
- [MDN - pseudo-clase :focus-visible](https://developer.mozilla.org/es/docs/Web/CSS/:focus-visible)
- [WCAG 2.1 - Criterio 2.1.1 Teclado](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html)
