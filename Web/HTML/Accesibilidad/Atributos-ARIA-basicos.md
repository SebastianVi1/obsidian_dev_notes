---
title: "Atributos ARIA Básicos"
categoria: HTML
subcategoria: Accesibilidad
nivel: intermedio
fecha: 2026-06-03
tags: [html, accesibilidad, aria, aria-label, aria-hidden, role, wai-aria]
---

# Atributos ARIA Básicos

## ¿Qué es?

WAI-ARIA (Web Accessibility Initiative — Accessible Rich Internet Applications) es un conjunto de atributos que complementan HTML para mejorar la accesibilidad de contenido dinámico y componentes de interfaz complejos. ARIA no modifica el comportamiento ni la apariencia visual de los elementos; su función es comunicar información semántica adicional a las tecnologías asistivas (lectores de pantalla, principalmente) que el HTML por sí solo no puede transmitir.

La primera regla de ARIA es: si puedes usar un elemento HTML nativo que ya proporcione la semántica y el comportamiento que necesitas, no uses ARIA. Por ejemplo, usar `<button>` en lugar de un `<div role="button">` con JavaScript personalizado. Los elementos nativos ya incluyen roles implícitos, manejo de teclado y estados que ARIA solo puede describir pero no implementar.

Los atributos ARIA más comunes son: `role` (define el tipo de componente, como `button`, `navigation`, `alert`, `dialog`), `aria-label` (proporciona una etiqueta textual accesible cuando no hay texto visible), `aria-labelledby` (referencia a un elemento existente que actúa como etiqueta), `aria-describedby` (referencia a un elemento que contiene una descripción adicional), `aria-hidden` (oculta un elemento del árbol de accesibilidad), `aria-expanded` (indica si un componente desplegable está expandido), y `aria-live` (define regiones dinámicas cuyo contenido se anuncia automáticamente al cambiar).

## Sintaxis

```html
<!-- aria-label: etiqueta accesible cuando no hay texto visible -->
<button aria-label="Cerrar ventana de diálogo">
    <svg aria-hidden="true" focusable="false">
        <!-- icono de X -->
    </svg>
</button>

<!-- aria-labelledby: usa el texto de otro elemento como etiqueta -->
<h2 id="titulo-modal">Confirmar eliminación</h2>
<div role="dialog" aria-labelledby="titulo-modal" aria-describedby="desc-modal">
    <p id="desc-modal">Esta acción no se puede deshacer. ¿Deseas continuar?</p>
    <button>Aceptar</button>
    <button>Cancelar</button>
</div>

<!-- aria-describedby: vincula una descripción o mensaje de error -->
<label for="password">Contraseña</label>
<input type="password" id="password"
       aria-describedby="requisitos-pass">
<p id="requisitos-pass">Mínimo 8 caracteres, una mayúscula y un número.</p>

<!-- aria-hidden: oculta contenido decorativo del lector de pantalla -->
<span aria-hidden="true">🔍</span>
<input type="search" aria-label="Buscar en el sitio" placeholder="Buscar...">

<!-- aria-live: región dinámica que anuncia cambios -->
<div aria-live="polite" aria-atomic="true" id="resultados-busqueda">
    <!-- El contenido aquí se anunciará al actualizarse -->
</div>

<!-- navegación con role complementario si no se usa <nav> -->
<div role="navigation" aria-label="Navegación de breadcrumb">
    <a href="/">Inicio</a> &gt;
    <a href="/blog">Blog</a> &gt;
    <span aria-current="page">Artículo actual</span>
</div>
```

## Ejemplo práctico

Un accordion accesible usando ARIA para comunicar el estado expandido/colapsado:

```html
<div>
    <h3>
        <button aria-expanded="false" aria-controls="panel-1" id="tab-1">
            ¿Cuáles son los requisitos?
            <span aria-hidden="true">+</span>
        </button>
    </h3>
    <div id="panel-1" role="region" aria-labelledby="tab-1" hidden>
        <p>Debes ser mayor de 18 años, tener identificación oficial vigente y residir en el país.</p>
    </div>
</div>

<script>
document.getElementById('tab-1').addEventListener('click', function() {
    const expanded = this.getAttribute('aria-expanded') === 'true';
    this.setAttribute('aria-expanded', !expanded);
    document.getElementById('panel-1').hidden = expanded;
    this.querySelector('span').textContent = expanded ? '+' : '−';
});
</script>
```

## Buenas prácticas

- No usar ARIA si existe un elemento HTML nativo equivalente: `<button>` sobre `<div role="button">`, `<nav>` sobre `<div role="navigation">`.
- `aria-label` debe ser conciso y descriptivo; piensa en lo que un usuario de lector de pantalla necesita saber en ese momento.
- Usar `aria-hidden="true"` solo en contenido puramente decorativo o redundante, nunca en contenido interactivo o informativo.
- Todos los atributos ARIA deben mantener sus valores actualizados dinámicamente; `aria-expanded`, `aria-selected`, `aria-current` deben reflejar el estado real en cada momento.
- Probar con lectores de pantalla reales (NVDA, JAWS, VoiceOver) para verificar que los atributos ARIA se interpretan como se espera.

## Recursos
- [MDN - ARIA: Conceptos básicos](https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA)
- [MDN - Atributo aria-label](https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Attributes/aria-label)
- [MDN - Atributo aria-hidden](https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Attributes/aria-hidden)
- [MDN - Atributo role](https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Roles)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
