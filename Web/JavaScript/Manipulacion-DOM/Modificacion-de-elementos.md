---
title: "Modificacion de Elementos del DOM"
categoria: JavaScript
subcategoria: Manipulacion-DOM
nivel: basico
fecha: 2026-06-03
tags: [DOM, innerHTML, textContent, classList, style, atributos]
---

# Modificacion de Elementos del DOM

## ¿Qué es?

Una vez seleccionado un elemento del DOM, JavaScript permite modificar su contenido, atributos, clases y estilos. Las propiedades mas usadas son `textContent` (texto plano, seguro, ignora HTML), `innerHTML` (parsea e inserta HTML, riesgo XSS si el contenido no es de confianza), e `innerText` (similar a textContent pero considera estilos CSS visibles, menos eficiente).

Para modificar clases CSS, la propiedad `classList` ofrece metodos como `add()`, `remove()`, `toggle()` y `contains()`, mucho mas limpios que manipular la cadena `className`. Para estilos inline, la propiedad `style` accede a propiedades CSS individuales en camelCase (ej. `element.style.backgroundColor = "red"`).

Los atributos HTML se manejan con `getAttribute()`, `setAttribute()`, `removeAttribute()` y `hasAttribute()`, aunque atributos comunes como `id`, `src`, `href` y `value` tienen propiedades directas en el elemento. Para atributos `data-*`, la propiedad `dataset` ofrece acceso via camelCase: `element.dataset.userId` para `data-user-id`.

## Sintaxis

```javascript
const div = document.querySelector(".contenedor");

// Contenido de texto
div.textContent = "Texto seguro, no interpreta <b>HTML</b>";
div.innerHTML = "<p>Texto <strong>con HTML</strong> parseado</p>";

// classList
div.classList.add("activo", "visible");
div.classList.remove("oculto");
div.classList.toggle("expandido");        // agrega o quita
div.classList.replace("vieja", "nueva");   // reemplaza una clase
if (div.classList.contains("activo")) { /* ... */ }

// Estilos inline
div.style.color = "white";
div.style.backgroundColor = "#333";
div.style.padding = "1rem";
div.style.display = "none";

// Atributos
div.setAttribute("role", "alert");
div.setAttribute("aria-hidden", "true");
const rol = div.getAttribute("role"); // "alert"
div.removeAttribute("data-temp");

// Propiedades directas
const img = document.querySelector("img");
img.src = "nueva-imagen.jpg";
img.alt = "Descripcion de la imagen";

const input = document.querySelector("input");
input.value = "nuevo valor";
input.disabled = true;

// dataset (data-*)
const tarjeta = document.querySelector(".tarjeta");
tarjeta.dataset.userId = "42";       // data-user-id="42"
tarjeta.dataset.estado = "activo";    // data-estado="activo"
console.log(tarjeta.dataset.userId);  // "42"
```

## Ejemplo práctico

Actualizar un modal de confirmacion: cambiar titulo, mensaje, clases de botones y visibilidad segun la accion seleccionada. Usar `textContent` para mensajes (sin HTML), y `classList.toggle` para mostrar/ocultar con transiciones CSS.

## Errores comunes

- Usar `innerHTML` con contenido proveniente del usuario sin sanitizar puede causar vulnerabilidades XSS. Prefiere `textContent` o sanitiza con `DOMPurify`.
- Asignar estilos con `element.style.cssText = "..."` borra todos los estilos inline existentes. Usa propiedades individuales o `classList`.
- `innerText` es mas lento que `textContent` porque fuerza un reflow para considerar CSS. Usa `textContent` a menos que necesites texto "visible" para el usuario.

## Recursos
- [MDN - Node.textContent](https://developer.mozilla.org/es/docs/Web/API/Node/textContent)
- [MDN - Element.innerHTML](https://developer.mozilla.org/es/docs/Web/API/Element/innerHTML)
- [MDN - Element.classList](https://developer.mozilla.org/es/docs/Web/API/Element/classList)
- [JavaScript.info - Modificando el DOM](https://javascript.info/modifying-document)
