---
title: "Eventos y Delegacion"
categoria: JavaScript
subcategoria: Manipulacion-DOM
nivel: intermedio
fecha: 2026-06-03
tags: [eventos, addEventListener, delegacion, event-bubbling, event-capturing]
---

# Eventos y Delegacion

## ¿Qué es?

Los eventos son acciones que ocurren en el navegador: clicks, teclas, movimiento del mouse, cambios en inputs, carga de recursos, etc. JavaScript permite escuchar estos eventos con `addEventListener( tipo, handler [, options/capture ] )`. El handler recibe un objeto `Event` que contiene informacion sobre el evento y metodos para controlarlo.

El flujo de un evento en el DOM tiene tres fases: captura (baja desde `window` hasta el target), target (llega al elemento donde ocurrio), y bubbling (sube de vuelta hacia `window`). `addEventListener` escucha por defecto en la fase de bubbling. Pasar `true` como tercer argumento o `{ capture: true }` hace que escuche en fase de captura.

La delegacion de eventos es un patron que aprovecha el bubbling: en lugar de poner listeners en cada hijo, pones un solo listener en el ancestro comun y usas `event.target` para identificar que hijo disparo el evento. Esto es mas eficiente (menos listeners) y maneja automaticamente elementos anadidos dinamicamente. `event.stopPropagation()` detiene el bubbling, y `event.preventDefault()` cancela el comportamiento por defecto del navegador (ej. navegar al hacer click en un enlace).

## Sintaxis

```javascript
// addEventListener basico
const boton = document.querySelector("#btn");
boton.addEventListener("click", function(event) {
    console.log("Clickeado en:", event.target);
    console.log("Coordenadas:", event.clientX, event.clientY);
});

// Remover listener (debe ser la misma funcion)
function handler() { console.log("click"); }
boton.addEventListener("click", handler);
boton.removeEventListener("click", handler);

// Opciones: once, passive, capture
boton.addEventListener("click", handler, { once: true }); // se auto-elimina
document.addEventListener("touchstart", handler, { passive: true }); // mejora scroll

// Delegacion de eventos
const lista = document.querySelector("#lista-tareas");
lista.addEventListener("click", (event) => {
    const item = event.target.closest(".tarea");
    if (!item) return; // el click no fue en un item

    if (event.target.matches(".btn-eliminar")) {
        item.remove(); // eliminar tarea
    } else if (event.target.matches(".btn-editar")) {
        editarTarea(item);
    }
});

// Event bubbling y stopPropagation
document.querySelector(".padre").addEventListener("click", () => {
    console.log("Click en padre (bubbling)");
});

document.querySelector(".hijo").addEventListener("click", (event) => {
    event.stopPropagation(); // evita que suba al padre
    console.log("Click en hijo");
});

// Eventos de teclado
document.addEventListener("keydown", (event) => {
    if (event.key === "Escape") cerrarModal();
    if (event.ctrlKey && event.key === "s") {
        event.preventDefault();
        guardar();
    }
});
```

## Ejemplo práctico

Una tabla con 1000 filas: en lugar de 1000 listeners, un solo listener en `<tbody>` usa delegacion para manejar clicks en botones de editar/eliminar de cada fila. Si agregas filas dinamicamente con JS, el listener las cubre automaticamente.

## Errores comunes

- Usar `event.target` directamente sin `closest()`: si el click fue en un hijo del elemento deseado (ej. un `<span>` dentro de un `<button>`), `event.target` sera el `<span>`. `closest(selector)` busca hacia arriba.
- `stopPropagation()` impide que otros listeners en ancestros se ejecuten, lo que puede romper analiticas o delegacion global. Usalo con cuidado y prefiere condicionales.
- Olvidar remover listeners al destruir elementos (especialmente en SPAs) causa memory leaks.

## Recursos
- [MDN - addEventListener](https://developer.mozilla.org/es/docs/Web/API/EventTarget/addEventListener)
- [MDN - Introduccion a los eventos](https://developer.mozilla.org/es/docs/Learn/JavaScript/Building_blocks/Events)
- [JavaScript.info - Introduccion a los eventos](https://javascript.info/introduction-browser-events)
- [JavaScript.info - Delegacion de eventos](https://javascript.info/event-delegation)
