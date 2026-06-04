---
title: "Creacion y Eliminacion de Elementos"
categoria: JavaScript
subcategoria: Manipulacion-DOM
nivel: basico
fecha: 2026-06-03
tags: [DOM, createElement, appendChild, remove, insertAdjacentHTML, fragment]
---

# Creacion y Eliminacion de Elementos

## ¿Qué es?

Crear y eliminar elementos del DOM dinamicamente es esencial para interfaces interactivas. El metodo `document.createElement(tag)` crea un nodo de elemento vacio que luego se configura con propiedades, atributos, estilos y contenido antes de insertarlo en el arbol con metodos como `appendChild`, `insertBefore`, `append` (ES6) o `insertAdjacentElement`.

Para eliminaciones, `element.remove()` (ES6) es la forma mas directa. El metodo antiguo `parentNode.removeChild(child)` requiere acceso al padre. Para vaciar un contenedor, `container.replaceChildren()` o `container.innerHTML = ""` son opciones.

Para insercion de HTML desde strings, `insertAdjacentHTML(posicion, html)` es hasta 2x mas rapido que `innerHTML += ...` porque no serializa y re-parsea todo el contenido existente. Las posiciones son: `"beforebegin"`, `"afterbegin"`, `"beforeend"`, `"afterend"`. Para crear muchos elementos, `DocumentFragment` permite construir un subarbol en memoria y anadirlo al DOM en una sola operacion, mejorando rendimiento al minimizar reflows.

## Sintaxis

```javascript
// Crear elemento
const card = document.createElement("div");
card.className = "card";
card.setAttribute("data-id", "123");
card.textContent = "Texto inicial";

// Crear con innerHTML (no recomendado para contenido de usuario)
card.innerHTML = `
    <h3>Titulo</h3>
    <p>Descripcion</p>
    <button class="btn-eliminar">X</button>
`;

// Insertar en el DOM
const container = document.querySelector("#container");
container.appendChild(card);              // al final
container.prepend(card);                   // al inicio (ES6)
container.append(card, otroElemento);      // al final, multiples (ES6)

// insertAdjacentHTML (eficiente, no serializa existentes)
container.insertAdjacentHTML("beforeend", "<p>Nuevo parrafo</p>");

// insertAdjacentElement
const referencia = document.querySelector(".item:nth-child(3)");
referencia.insertAdjacentElement("afterend", card);

// Eliminar elementos
card.remove();                              // ES6: directo
// Alternativa: card.parentNode.removeChild(card);

// Vaciar contenedor
container.replaceChildren();                // mas moderno
// container.innerHTML = "";                // alternativo, cuidado con XSS

// DocumentFragment para operaciones masivas
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const item = document.createElement("li");
    item.textContent = `Item ${i}`;
    fragment.appendChild(item);
}
document.querySelector("ul").appendChild(fragment); // un solo reflow

// Clonar elementos
const clon = card.cloneNode(true);          // true = profundo (hijos incluidos)
document.body.appendChild(clon);
```

## Ejemplo práctico

Renderizar resultados de busqueda: limpiar contenedor con `replaceChildren()`, crear items via `document.createElement`, configurar texto y clases, y anadir con `append()`. Si hay 500 resultados, usar `DocumentFragment` para una sola operacion de DOM.

## Errores comunes

- `innerHTML += "nuevo"` destruye listeners existentes y es ineficiente. Usa `insertAdjacentHTML` o `appendChild`.
- Intentar `remove()` en IE (no soportado). Usa polyfill o `parentNode.removeChild(this)`.
- Crear elementos con HTML no sanitizado: `div.innerHTML = userInput` es peligroso (XSS). Usa `textContent` cuando sea posible.

## Recursos
- [MDN - document.createElement()](https://developer.mozilla.org/es/docs/Web/API/Document/createElement)
- [MDN - Node.appendChild()](https://developer.mozilla.org/es/docs/Web/API/Node/appendChild)
- [MDN - Child.remove()](https://developer.mozilla.org/es/docs/Web/API/ChildNode/remove)
- [JavaScript.info - Modificar el documento](https://javascript.info/modifying-document)
