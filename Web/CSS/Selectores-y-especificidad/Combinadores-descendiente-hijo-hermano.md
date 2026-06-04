---
title: "Combinadores: descendiente, hijo, hermano"
categoria: CSS
subcategoria: Selectores-y-especificidad
nivel: intermedio
fecha: 2026-06-03
tags: [css, selectores, combinadores, especificidad]
---

# Combinadores: descendiente, hijo, hermano

## ¿Qué es?

Los combinadores definen relaciones entre selectores para apuntar a elementos según su posición en el árbol del DOM. Permiten escribir reglas más precisas sin necesidad de agregar clases a cada elemento, aprovechando la estructura natural del HTML.

Existen cuatro combinadores principales:

- **Descendiente (espacio ` `)**: selecciona todos los elementos que están dentro de otro, sin importar la profundidad. Es el más común pero también el más «caro» en rendimiento si se anida demasiado.
- **Hijo directo (`>`)**: selecciona solo los elementos que son hijos directos (un nivel abajo) del padre. Más restrictivo y eficiente que el descendiente.
- **Hermano adyacente (`+`)**: selecciona el primer elemento que aparece inmediatamente después de otro, al mismo nivel jerárquico.
- **Hermanos generales (`~`)**: selecciona todos los elementos hermanos que aparecen después de otro, al mismo nivel.

## Sintaxis

```css
/* Descendiente: cualquier <p> dentro de <article> */
article p {
  margin-bottom: 1rem;
}

/* Hijo directo: solo <li> que son hijos directos de <ul> */
ul > li {
  list-style: none;
  padding: 0.5rem 0;
}

/* Hermano adyacente: el primer <p> justo después de un <h2> */
h2 + p {
  font-weight: bold;
  color: #555;
}

/* Hermanos generales: todos los <div> después de .activado */
.activado ~ div {
  opacity: 0.5;
}
```

## Ejemplo práctico

```html
<ul class="menu">
  <li>Inicio</li>
  <li>Servicios
    <ul>
      <li>Diseño</li>
      <li>Desarrollo</li>
    </ul>
  </li>
  <li>Contacto</li>
</ul>

<label>
  <input type="checkbox" class="toggle">
  <span>Mostrar detalles</span>
</label>
<div class="detalle">Contenido oculto</div>
<div class="detalle">Más contenido</div>
```

```css
/* Solo los <li> del primer nivel (hijos directos del ul.menu) */
.menu > li {
  font-weight: bold;
  color: #2c3e50;
}

/* El <span> justo después del checkbox se vuelve rojo si está marcado */
.toggle:checked + span {
  color: #e74c3c;
}

/* Todos los .detalle hermanos del checkbox se muestran al marcar */
.toggle:checked ~ .detalle {
  display: block;
}

.detalle { display: none; }
```

## Buenas practicas

- Prefiere el combinador hijo (`>`) sobre el descendiente (espacio) cuando sepas exactamente la profundidad. Evitas sobrescrituras accidentales y mejoras el rendimiento del navegador al reducir el alcance de la búsqueda.
- El combinador `+` y `~` son muy útiles para crear interacciones sin JavaScript, como menús desplegables o acordeones solo con CSS usando checkboxes ocultos.
- Evita cadenas largas de combinadores como `div > ul > li > a > span`. Si necesitas tanta especificidad, considera agregar una clase al elemento objetivo.

## Recursos
- [MDN - Combinadores CSS](https://developer.mozilla.org/es/docs/Web/CSS/CSS_selectors/Selectors_and_combinators)
- [CSS-Tricks - Child and Sibling Selectors](https://css-tricks.com/child-and-sibling-selectors/)
