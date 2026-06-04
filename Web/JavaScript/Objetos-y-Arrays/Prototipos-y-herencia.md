---
title: "Prototipos y Herencia"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: avanzado
fecha: 2026-06-03
tags: [prototipos, herencia, prototype, prototypal-inheritance, __proto__, Object.create]
---

# Prototipos y Herencia

## ¿Qué es?

JavaScript es un lenguaje basado en prototipos, no en clases (aunque ES6 introdujo la sintaxis `class`, esta es solo azucar sintactico sobre el sistema de prototipos). Cada objeto en JavaScript tiene una propiedad interna `[[Prototype]]` (accesible con `Object.getPrototypeOf()` o el getter historico `__proto__`) que enlaza a otro objeto, su prototipo.

Cuando se accede a una propiedad que no existe directamente en un objeto, el motor busca recursivamente en su cadena de prototipos hasta encontrarla o llegar al final de la cadena (cuyo prototipo es `null`). Esto permite compartir metodos y propiedades entre objetos sin duplicarlos: la herencia prototipal.

Las funciones en JavaScript tienen una propiedad `prototype` (diferente de `[[Prototype]]`). Cuando se usa `new` con una funcion constructora, el nuevo objeto creado tiene su `[[Prototype]]` apuntando a `Funcion.prototype`. Los metodos definidos en `Funcion.prototype` son compartidos por todas las instancias, ahorrando memoria. `Object.create(proto)` crea un objeto cuyo prototipo es directamente `proto`, ofreciendo una alternativa mas pura a `new`.

## Sintaxis

```javascript
// Funcion constructora
function Animal(nombre) {
    this.nombre = nombre;
}
Animal.prototype.hablar = function() {
    return `${this.nombre} hace un sonido`;
};

const perro = new Animal("Firulais");
console.log(perro.hablar());          // "Firulais hace un sonido"
console.log(perro.hasOwnProperty("nombre")); // true
console.log(perro.hasOwnProperty("hablar")); // false (esta en el prototipo)
console.log(Object.getPrototypeOf(perro) === Animal.prototype); // true

// Herencia prototipal con Object.create
const gato = Object.create(Animal.prototype);
gato.nombre = "Michi";
console.log(gato.hablar()); // "Michi hace un sonido"

// Cadena de prototipos
function Perro(nombre, raza) {
    Animal.call(this, nombre);
    this.raza = raza;
}
Perro.prototype = Object.create(Animal.prototype);
Perro.prototype.constructor = Perro;
Perro.prototype.ladrar = function() { return "¡Guau!"; };

const max = new Perro("Max", "Labrador");
console.log(max.hablar()); // "Max hace un sonido"
console.log(max.ladrar()); // "¡Guau!"
console.log(max instanceof Perro);  // true
console.log(max instanceof Animal); // true
console.log(max instanceof Object); // true
```

## Ejemplo práctico

Imagina componentes UI: un componente base `Component` con metodos `render()` y `mount()`. Componentes especificos como `Button` y `Modal` heredan de `Component` via prototipos, compartiendo la logica comun y anadiendo metodos propios como `onClick()`.

## Errores comunes

- Confundir `prototype` (propiedad de las funciones constructoras) con `[[Prototype]]` (enlace interno de cada objeto).
- Modificar `__proto__` directamente (es lento y obsoleto). Usa `Object.getPrototypeOf()` y `Object.setPrototypeOf()`.
- Al crear herencia con `Perro.prototype = Object.create(Animal.prototype)`, olvidar restaurar `Perro.prototype.constructor = Perro`.

## Recursos
- [MDN - Herencia y cadena de prototipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [MDN - Object prototypes](https://developer.mozilla.org/es/docs/Learn/JavaScript/Objects/Object_prototypes)
- [JavaScript.info - Prototipos](https://javascript.info/prototypes)
