---
title: "this y Binding"
categoria: JavaScript
subcategoria: Funciones
nivel: intermedio
fecha: 2026-06-03
tags: [this, binding, contexto, funciones, reglas-de-this]
---

# this y Binding

## ¿Qué es?

`this` es una palabra clave en JavaScript que hace referencia al contexto de ejecucion actual. A diferencia de otros lenguajes, el valor de `this` no se determina por donde se define la funcion (lexical), sino por como se invoca (dinamico). Existen cuatro reglas fundamentales que determinan el valor de `this`:

1. **Default binding**: en modo no estricto, `this` es el objeto global (`window` en navegadores, `globalThis`). En strict mode, es `undefined`.
2. **Implicit binding**: cuando una funcion se llama como metodo de un objeto (`obj.metodo()`), `this` apunta al objeto antes del punto.
3. **Explicit binding**: con `.call()`, `.apply()` o `.bind()`, se asigna explicitamente el valor de `this`.
4. **New binding**: cuando se usa `new` con una funcion constructora, `this` apunta al nuevo objeto creado.

Las arrow functions rompen estas reglas: no tienen `this` propio, lo heredan lexicalmente del scope padre.

## Sintaxis

```javascript
// Regla 1: default binding
function mostrarThis() {
    "use strict";
    console.log(this); // undefined (strict mode)
}

// Regla 2: implicit binding
const persona = {
    nombre: "Lucia",
    saludar() {
        console.log(`Hola, soy ${this.nombre}`);
    }
};
persona.saludar(); // "Hola, soy Lucia"

// Perdida de implicit binding
const fn = persona.saludar;
fn(); // "Hola, soy undefined" (this es global o undefined)

// Regla 3: explicit binding
function presentar(saludo) {
    console.log(`${saludo}, soy ${this.nombre}`);
}
const admin = { nombre: "Admin" };
presentar.call(admin, "Hola");   // "Hola, soy Admin"
presentar.apply(admin, ["Hey"]); // "Hey, soy Admin"

// Regla 4: new binding
function Usuario(nombre) {
    this.nombre = nombre;
}
const user = new Usuario("Pedro");
console.log(user.nombre); // "Pedro"
```

## Ejemplo práctico

En manejadores de eventos del DOM, `this` apunta al elemento que disparo el evento. En clases React con metodos propios, necesitas `.bind(this)` en el constructor o usar arrow functions para preservar el contexto del componente.

## Errores comunes

- Extraer un metodo de un objeto y pasarlo como callback pierde el implicit binding. Arreglo: usa `.bind()` o arrow function envolvente.
- Asumir que `this` dentro de una funcion anidada (no arrow) apunta al objeto externo. Cada funcion regular tiene su propio `this` determinado por como se invoca.
- Usar arrow function como metodo de objeto esperando que `this` sea el objeto: en su lugar hereda el `this` del scope padre (posiblemente `window`).

## Recursos
- [MDN - this](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/this)
- [JavaScript.info - this](https://javascript.info/object-methods)
