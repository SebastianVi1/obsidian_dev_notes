---
title: "Observer Pattern"
categoria: JavaScript
subcategoria: Patrones
nivel: avanzado
fecha: 2026-06-03
tags: [observer, patron-observador, EventEmitter, pub-sub, eventos]
---

# Observer Pattern

## ¿Qué es?

El Observer Pattern (patron observador) es un patron de diseno de comportamiento donde un objeto (el sujeto, subject) mantiene una lista de dependientes (observadores) y los notifica automaticamente de cualquier cambio de estado. Es la base de la programacion reactiva y de sistemas de eventos y notificaciones.

En JavaScript, este patron se implementa tipicamente como un EventEmitter: un objeto que expone metodos `on(event, handler)` para suscribirse, `off(event, handler)` para cancelar suscripcion, y `emit(event, ...data)` para notificar. Node.js incluye el modulo `events` con esta implementacion. En el navegador, `addEventListener` y `dispatchEvent` siguen esencialmente el mismo patron con el DOM como medio de comunicacion.

El patron desacopla el emisor de los receptores: el sujeto no conoce detalles de los observadores, solo que tienen un metodo para ser notificados. Esto facilita extensiones, testing e independencia de modulos. Se diferencia de Pub/Sub (Publicacion/Suscripcion) en que en Observer el sujeto conoce a sus observadores, mientras que Pub/Sub usa un canal/topico como intermediario que desacopla completamente emisor y receptor.

## Sintaxis

```javascript
// Implementacion de EventEmitter
class EventEmitter {
    constructor() {
        this._listeners = new Map();
    }

    on(event, callback) {
        if (!this._listeners.has(event)) {
            this._listeners.set(event, new Set());
        }
        this._listeners.get(event).add(callback);
        return () => this.off(event, callback); // retorna unsubscribe
    }

    off(event, callback) {
        this._listeners.get(event)?.delete(callback);
    }

    emit(event, ...args) {
        this._listeners.get(event)?.forEach(cb => cb(...args));
    }

    once(event, callback) {
        const wrapper = (...args) => {
            callback(...args);
            this.off(event, wrapper);
        };
        this.on(event, wrapper);
    }
}

// Uso del Observer Pattern
const store = new EventEmitter();

// Observadores se suscriben
const unsub1 = store.on("cambio", (data) => {
    console.log("Observer 1:", data);
});

store.on("cambio", (data) => {
    console.log("Observer 2:", data.nuevoValor);
});

store.once("inicio", () => console.log("Solo una vez"));

// Sujeto emite eventos
store.emit("inicio");                          // "Solo una vez"
store.emit("cambio", { nuevoValor: 42 });      // Observer 1 y 2
unsub1();                                       // Observer 1 se desuscribe
store.emit("cambio", { nuevoValor: 100 });      // Solo Observer 2

// Ejemplo practico: carrito de compras
class Carrito {
    constructor() {
        this.items = [];
        this.eventos = new EventEmitter();
    }

    agregar(producto) {
        this.items.push(producto);
        this.eventos.emit("productoAgregado", producto);
        this.eventos.emit("carritoActualizado", this.items);
    }

    eliminar(id) {
        this.items = this.items.filter(i => i.id !== id);
        this.eventos.emit("productoEliminado", id);
        this.eventos.emit("carritoActualizado", this.items);
    }

    onCarritoActualizado(callback) {
        return this.eventos.on("carritoActualizado", callback);
    }
}

const carrito = new Carrito();
carrito.onCarritoActualizado((items) => {
    console.log(`Carrito tiene ${items.length} productos`);
    document.querySelector("#contador").textContent = items.length;
});

carrito.agregar({ id: 1, nombre: "Laptop" });
// "Carrito tiene 1 productos"
```

## Ejemplo práctico

Un gestor de estado tipo Redux simplificado: el store notifica a los componentes suscritos cuando el estado cambia para que re-rendericen. Alternativamente, un sistema de logs donde modulos se suscriben a niveles de severidad (info, warn, error) y reaccionan enviando a consola, API externa o archivo segun corresponda.

## Errores comunes

- Olvidar cancelar suscripciones: si un observador se destruye pero sigue suscrito, el EventEmitter mantiene la referencia y produce memory leaks. Retorna siempre la funcion de limpieza.
- Emitir eventos muy frecuentes (ej. en cada frame de animacion o cada tecla en input). Considera throttle/debounce o una capa de batching.
- Depender del orden de ejecucion de los observadores. Por diseno, los observadores no deben asumir un orden especifico.

## Recursos
- [MDN - EventTarget](https://developer.mozilla.org/es/docs/Web/API/EventTarget)
- [Node.js - Events](https://nodejs.org/api/events.html)
- [JavaScript.info - Eventos personalizados](https://javascript.info/dispatch-events)
