---
title: "Creacion y Manipulacion de Objetos"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: basico
fecha: 2026-06-03
tags: [objetos, object-literal, propiedades, metodos, ES6]
---

# Creacion y Manipulacion de Objetos

## ¿Qué es?

En JavaScript, un objeto es una coleccion desordenada de pares clave-valor (propiedades). Las claves son strings (o Symbols), y los valores pueden ser cualquier tipo de dato, incluyendo funciones (metodos). Los objetos son la estructura de datos fundamental del lenguaje: casi todo en JavaScript es un objeto o se comporta como tal.

Hay varias formas de crear objetos. La mas comun es la sintaxis literal `{}` (object literal), limpia y preferida para objetos puntuales. El constructor `new Object()` existe pero rara vez se usa. Para creacion multiple con forma comun estan las funciones constructoras y las clases (ES6). Tambien `Object.create()` permite crear un objeto con un prototipo especifico.

Las propiedades se acceden con notacion de punto (`obj.prop`) o de corchetes (`obj["prop"]`). La notacion de corchetes es necesaria cuando la clave es dinamica, contiene caracteres especiales, o viene de una variable. ES6 introdujo shorthand properties y metodos concisos.

## Sintaxis

```javascript
// Object literal
const persona = {
    nombre: "Elena",
    edad: 28,
    saludar() { // metodo conciso (ES6)
        return `Hola, soy ${this.nombre}`;
    },
    "direccion completa": "Calle 123" // clave con espacio
};

// Acceso
console.log(persona.nombre);                    // "Elena"
console.log(persona["direccion completa"]);     // "Calle 123"
const clave = "edad";
console.log(persona[clave]);                    // 28

// Propiedades dinamicas (ES6 computed properties)
const campo = "color";
const item = {
    [campo]: "rojo",
    [`${campo}Secundario`]: "azul"
};
console.log(item.color);           // "rojo"
console.log(item.colorSecundario); // "azul"

// Metodos: Object.keys, values, entries
console.log(Object.keys(persona));    // ["nombre", "edad", "saludar", ...]
console.log(Object.values(persona));  // ["Elena", 28, f, ...]
console.log(Object.entries(persona)); // [["nombre","Elena"], ...]
```

## Ejemplo práctico

Representar un producto en un e-commerce: `{ id, nombre, precio, stock, calcularTotal(cantidad) { return this.precio * cantidad } }`. El shorthand `{ id, nombre }` cuando la variable tiene el mismo nombre que la propiedad es muy conveniente.

## Errores comunes

- Usar `for...in` sin `hasOwnProperty()` puede iterar propiedades heredadas del prototipo.
- Intentar acceder a una propiedad inexistente devuelve `undefined`, no lanza error. Usa el operador `in` (`"prop" in obj`) o `hasOwnProperty` para verificar existencia.
- Mutar objetos que se suponian constantes. `const obj = {}; obj.x = 5;` es valido: `const` solo protege la referencia.

## Recursos
- [MDN - Trabajando con objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Working_with_objects)
- [JavaScript.info - Objetos](https://javascript.info/object)
