---
title: "Event Loop y Microtareas"
categoria: JavaScript
subcategoria: Async
nivel: avanzado
fecha: 2026-06-03
tags: [event-loop, microtareas, macrotareas, call-stack, task-queue, asincronia]
---

# Event Loop y Microtareas

## ¿Qué es?

El Event Loop (bucle de eventos) es el mecanismo central que permite a JavaScript ejecutar codigo asincrono a pesar de ser single-threaded. Coordina el Call Stack, el Task Queue (o MacroTask Queue) y la MicroTask Queue para decidir que codigo se ejecuta en cada momento.

El flujo basico es: (1) Ejecuta todo el codigo sincrono en el Call Stack hasta vaciarlo. (2) Procesa TODAS las microtareas pendientes (Promises `.then`/`.catch`, `queueMicrotask`, `MutationObserver`). (3) Toma UNA macrotarea del Task Queue (setTimeout, setInterval, I/O, eventos de usuario) y la ejecuta. (4) Vuelve al paso 2. Esto implica que las microtareas tienen prioridad sobre las macrotareas y pueden insertar mas microtareas en el mismo ciclo, mientras que las macrotareas esperan una por ciclo.

Entender este orden es critico para predecir el comportamiento de `setTimeout(fn, 0)`, `Promise.resolve().then(fn)`, y entender por que ciertas operaciones (como el renderizado del navegador) ocurren entre macrotareas. Las herramientas `queueMicrotask()` (ES2020) y `requestAnimationFrame()` (navegador, antes del repaint) permiten programar codigo en momentos especificos del ciclo.

## Sintaxis

```javascript
console.log("1: sincrono");

setTimeout(() => console.log("2: macrotarea (setTimeout)"), 0);

Promise.resolve().then(() => console.log("3: microtarea (Promise)"));

queueMicrotask(() => console.log("4: microtarea (queueMicrotask)"));

console.log("5: sincrono");

// Orden de salida:
// 1: sincrono
// 5: sincrono
// 3: microtarea (Promise)
// 4: microtarea (queueMicrotask)
// 2: macrotarea (setTimeout)

// Microtareas pueden encolar mas microtareas en el mismo ciclo
Promise.resolve().then(() => {
    console.log("A");
    Promise.resolve().then(() => console.log("B"));
});
// Salida: A, B (ambas en el mismo ciclo de microtareas)

// setTimeout anidado vs microtareas
setTimeout(() => {
    console.log("timeout 1");
    setTimeout(() => console.log("timeout 2"), 0);
}, 0);

Promise.resolve().then(() => {
    console.log("promise 1");
    Promise.resolve().then(() => console.log("promise 2"));
});

// Orden:
// promise 1, promise 2 (microtareas vaciadas)
// timeout 1 (siguiente macrotarea)
// promise ... (si timeout 1 encolo microtareas, se procesan)
// timeout 2 (siguiente macrotarea)
```

## Ejemplo práctico

Al hacer `elemento.click()`, el navegador procesa los event listeners sincronos, pero las actualizaciones de DOM se aplican entre macrotareas. Si necesitas medir un elemento despues de un cambio de estilo, usa `requestAnimationFrame` (garantiza que el layout se haya recalculado) o un doble `requestAnimationFrame` para el repaint completo.

## Errores comunes

- `setTimeout(fn, 0)` no ejecuta `fn` inmediatamente. La funcion espera al menos un ciclo completo de microtareas y a que la macrotarea actual termine.
- Asumir que microtareas y macrotareas se intercalan 1-a-1. El event loop vacia TODAS las microtareas antes de tomar una sola macrotarea.
- Crear recursion infinita de microtareas (una microtarea que encola otra microtarea sin condicion de parada) bloquea el event loop y congela la pagina.

## Recursos
- [MDN - Event Loop](https://developer.mozilla.org/es/docs/Web/JavaScript/Event_loop)
- [MDN - Microtask guide](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide)
- [JavaScript.info - Event Loop](https://javascript.info/event-loop)
