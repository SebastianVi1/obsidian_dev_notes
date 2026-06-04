---
title: "Seleccion de Elementos del DOM"
categoria: JavaScript
subcategoria: Manipulacion-DOM
nivel: basico
fecha: 2026-06-03
tags: [DOM, querySelector, getElementById, seleccion, elementos]
---

# Seleccion de Elementos del DOM

## ¿Qué es?

El DOM (Document Object Model) es la representacion estructurada de un documento HTML en forma de arbol de nodos. Para manipularlo, primero hay que seleccionar los elementos. JavaScript ofrece varios metodos de seleccion a traves del objeto `document`.

Los metodos tradicionales son `getElementById()` (retorna un unico elemento o `null`), `getElementsByClassName()` y `getElementsByTagName()` (retornan HTMLCollection "viva", que se actualiza automaticamente si el DOM cambia). El metodo moderno y mas potente es `querySelector()` (retorna el primer elemento que coincide con un selector CSS) y `querySelectorAll()` (retorna una NodeList estatica con todas las coincidencias).

`querySelector` y `querySelectorAll` aceptan cualquier selector CSS valido, incluyendo selectores de atributo, pseudo-clases y combinadores complejos. `querySelectorAll` retorna una NodeList que, a diferencia de HTMLCollection, no se actualiza automaticamente cuando el DOM cambia, lo cual es mas predecible. Ambos pueden ser llamados desde un elemento (no solo `document`) para limitar la busqueda a su subarbol.

## Sintaxis

```javascript
// Por ID (el mas rapido)
const header = document.getElementById("main-header");

// Por clase (retorna coleccion viva)
const items = document.getElementsByClassName("item");
// items se actualiza si se anaden/quitan elementos con clase "item"

// Por etiqueta
const parrafos = document.getElementsByTagName("p");

// querySelector: primer match
const primerBoton = document.querySelector(".btn-primary");
const inputEmail = document.querySelector('input[type="email"]');
const enlaceActivo = document.querySelector("nav a.active");

// querySelectorAll: todos los matches (NodeList estatica)
const botones = document.querySelectorAll("button");
const filasPares = document.querySelectorAll("tr:nth-child(even)");
const cards = document.querySelectorAll(".card");

// Iterar NodeList
botones.forEach(boton => console.log(boton.textContent));
// Tambien: Array.from(botones).map(...) o [...botones].filter(...)

// querySelector desde un elemento (no solo document)
const nav = document.querySelector("nav");
const navLinks = nav.querySelectorAll("a");
```

## Ejemplo práctico

Seleccionar todos los checkboxes de un formulario y marcar/desmarcar con un checkbox maestro: `const checkboxes = document.querySelectorAll('input[type="checkbox"].item'); checkboxes.forEach(cb => cb.checked = maestro.checked);`

## Errores comunes

- `querySelector` retorna `null` si no encuentra match. Siempre verifica antes de acceder a propiedades.
- `getElementsByClassName` retorna una coleccion viva; iterarla y modificar clases al mismo tiempo puede causar comportamientos extranos.
- Olvidar que `querySelectorAll` retorna una NodeList, no un array. Aunque tiene `.forEach`, no tiene `.map` o `.filter`. Convierte con `[...nodeList]` o `Array.from(nodeList)`.

## Recursos
- [MDN - Document.querySelector()](https://developer.mozilla.org/es/docs/Web/API/Document/querySelector)
- [MDN - Document.querySelectorAll()](https://developer.mozilla.org/es/docs/Web/API/Document/querySelectorAll)
- [MDN - Localizando elementos DOM](https://developer.mozilla.org/es/docs/Web/API/Document_Object_Model/Locating_DOM_elements_using_selectors)
- [JavaScript.info - Buscando elementos](https://javascript.info/searching-elements-dom)
