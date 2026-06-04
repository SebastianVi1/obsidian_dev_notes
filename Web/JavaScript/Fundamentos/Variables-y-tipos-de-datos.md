---
title: "Variables y Tipos de Datos"
categoria: JavaScript
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [variables, var, let, const, tipos-datos, primitivos]
---

# Variables y Tipos de Datos

## ¿Qué es?

En JavaScript, las variables son contenedores que almacenan valores y permiten referenciarlos a lo largo del programa. Se declaran con `var`, `let` o `const`. Cada una tiene reglas de scope y mutabilidad distintas: `var` tiene function scope y permite redeclaracion; `let` y `const` (ES6) tienen block scope, y `const` no permite reasignacion.

JavaScript es un lenguaje de tipado dinamico: una variable puede contener cualquier tipo de dato y cambiar de tipo en tiempo de ejecucion. Los tipos primitivos son `string`, `number`, `boolean`, `null`, `undefined`, `symbol` (ES6) y `bigint` (ES2020). Todo lo demas —arrays, funciones, objetos— es de tipo `object`.

El operador `typeof` permite inspeccionar el tipo de un valor en tiempo de ejecucion, aunque tiene algunas peculiaridades conocidas como `typeof null === "object"`.

## Sintaxis

```javascript
// Declaracion de variables
var nombre = "Sebastian";    // function-scoped, redeclarable
let edad = 28;               // block-scoped, reasignable
const PI = 3.1416;           // block-scoped, no reasignable

// Tipos primitivos
let texto = "Hola";                          // string
let numero = 42;                             // number
let esValido = true;                         // boolean
let vacio = null;                            // null (ausencia intencional)
let indefinido;                              // undefined
let simbolo = Symbol("id");                  // symbol
let grande = 9007199254740993n;              // bigint

// typeof
console.log(typeof texto);        // "string"
console.log(typeof numero);       // "number"
console.log(typeof esValido);     // "boolean"
console.log(typeof vacio);        // "object" (bug historico)
console.log(typeof indefinido);   // "undefined"
console.log(typeof simbolo);      // "symbol"
console.log(typeof grande);       // "bigint"
```

## Ejemplo práctico

Imagina un carrito de compras donde necesitas rastrear el total (`number`), el nombre del cliente (`string`), si el envio es gratis (`boolean`), y un descuento que podria no existir (`null`). Usar `const` para valores que no cambian previene bugs y comunica intencion a otros desarrolladores.

## Errores comunes

- Usar `var` sin entender su hoisting y function scope puede causar variables que "escapan" de bloques `if` o `for`.
- Declarar con `const` y luego intentar reasignar produce `TypeError`. Si el valor debe cambiar, usa `let`.
- Confundir `null` (asignado explicitamente) con `undefined` (valor por defecto de variables no inicializadas).

## Recursos
- [MDN - Gramatica y tipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Data_structures)
- [JavaScript.info - Variables](https://javascript.info/variables)
