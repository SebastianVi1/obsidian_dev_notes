---
title: "Pseudo-clases"
categoria: CSS
subcategoria: Selectores-y-especificidad
nivel: intermedio
fecha: 2026-06-03
tags: [css, pseudo-clases, selectores, interactividad]
---

# Pseudo-clases

## ¿Qué es?

Las pseudo-clases son palabras clave que se añaden a un selector para definir un estado especial del elemento. Permiten aplicar estilos basados en condiciones que no pueden expresarse con selectores simples: interacción del usuario, posición en el DOM, estado de formularios, etc.

Se escriben con dos puntos (`:`) seguidos del nombre de la pseudo-clase. No existen como elementos en el HTML, sino que el navegador las evalúa dinámicamente en tiempo de ejecución.

Las pseudo-clases se agrupan en varias categorías:
- **Interacción**: `:hover`, `:focus`, `:active`, `:focus-visible`
- **Estructurales**: `:first-child`, `:last-child`, `:nth-child(n)`, `:nth-of-type(n)`
- **Negación y coincidencia**: `:not()`, `:is()`, `:where()`, `:has()` (el «parent selector»)
- **Formularios**: `:checked`, `:disabled`, `:enabled`, `:valid`, `:invalid`, `:required`
- **UI**: `:empty`, `:target`, `:root`

## Sintaxis

```css
/* Interacción */
a:hover { text-decoration: underline; }
input:focus { outline: 2px solid #4a90d9; }

/* Estructurales */
li:first-child { font-weight: bold; }
tr:nth-child(even) { background-color: #f9f9f9; }
li:nth-child(3n+1) { color: #e74c3c; }

/* Negación */
p:not(.excluido) { line-height: 1.8; }

/* Formularios */
input:checked + label { color: green; }
input:invalid { border-color: #e74c3c; }

/* Parent selector (CSS moderno) */
.card:has(img) { padding: 0; }
```

## Ejemplo práctico

```html
<table>
  <thead>
    <tr><th>Nombre</th><th>Edad</th></tr>
  </thead>
  <tbody>
    <tr><td>Ana</td><td>28</td></tr>
    <tr><td>Carlos</td><td>34</td></tr>
    <tr><td>Beatriz</td><td>22</td></tr>
    <tr><td>Diego</td><td>45</td></tr>
  </tbody>
</table>

<form>
  <label><input type="checkbox" class="acepto"> Acepto los términos</label>
  <button type="submit" class="btn">Enviar</button>
</form>
```

```css
/* Zebra striping */
tbody tr:nth-child(odd)  { background: #fff; }
tbody tr:nth-child(even) { background: #f0f4f8; }

/* Hover en filas */
tbody tr:hover { background: #dbeafe; }

/* Botón deshabilitado hasta aceptar */
.btn { background: #ccc; pointer-events: none; }
.acepto:checked ~ .btn {
  background: #2563eb;
  pointer-events: auto;
}
```

## Buenas practicas

- Usa `:focus-visible` en lugar de `:focus` para elementos interactivos. Así el indicador de foco solo aparece cuando el usuario navega con teclado, no al hacer clic con ratón, mejorando la estética sin sacrificar accesibilidad.
- `:has()` es potente pero aún relativamente nuevo. Úsalo como mejora progresiva y verifica el soporte en tu audiencia objetivo con `@supports selector(:has(*))`.
- Las pseudo-clases estructurales como `:nth-child` son excelentes para estilos de listas, tablas y grids sin necesidad de clases adicionales en el HTML.

## Recursos
- [MDN - Pseudo-clases](https://developer.mozilla.org/es/docs/Web/CSS/Pseudo-classes)
- [CSS-Tricks - :has() Guide](https://css-tricks.com/the-css-has-selector/)
- [CSS-Tricks - nth-child Tester](https://css-tricks.com/examples/nth-child-tester/)
