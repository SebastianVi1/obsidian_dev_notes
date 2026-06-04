---
title: "Hoisting"
categoria: JavaScript
subcategoria: Funciones
nivel: intermedio
fecha: 2026-06-03
tags: [hoisting, elevacion, var, let, const, function, TDZ]
---

# Hoisting

## ¿Qué es?

El hoisting (elevacion) es el comportamiento del motor de JavaScript mediante el cual las declaraciones de variables y funciones son movidas al inicio de su scope durante la fase de compilacion, antes de la ejecucion del codigo. Esto no significa que el codigo se reescriba fisicamente, sino que el motor reserva espacio en memoria para esas declaraciones durante la fase de creacion del contexto de ejecucion.

Las declaraciones de funcion (`function nombre() {}`) se elevan completamente: tanto el nombre como el cuerpo estan disponibles desde el inicio del scope. Las declaraciones con `var` elevan el nombre inicializado a `undefined`. Las declaraciones con `let` y `const` tambien se elevan, pero entran en la "zona muerta temporal" (TDZ) y lanzan `ReferenceError` si se accede antes de la linea de declaracion.

Entender el hoisting es clave para evitar bugs como "undefined is not a function" o variables que parecen tener valores incorrectos en orden no intuitivo del codigo.

## Sintaxis

```javascript
// Hoisting de declaracion de funcion
saludar(); // "Hola" — funciona perfectamente
function saludar() {
    console.log("Hola");
}

// Hoisting de var
console.log(nombre); // undefined (no ReferenceError)
var nombre = "Pedro";
console.log(nombre); // "Pedro"

// Como realmente se interpreta:
// var nombre;          // hoisted a undefined
// console.log(nombre); // undefined
// nombre = "Pedro";    // asignacion en su lugar original

// Hoisting de let/const (TDZ)
// console.log(edad); // ReferenceError
let edad = 30;

// Hoisting de expresion de funcion
// fn(); // TypeError: fn is not a function
var fn = function() { console.log("ok"); };
// Solo se eleva var fn = undefined, no la asignacion
```

## Ejemplo práctico

Un caso comun: defines una funcion auxiliar al final del archivo pero la usas al principio. Con declaracion de funcion funciona, con expresion de funcion no. Saber esto evita tener que reordenar codigo por razones equivocadas.

## Errores comunes

- Asumir que `let` y `const` no tienen hoisting. Si lo tienen, pero la TDZ impide acceder antes de la declaracion.
- Usar `var` dentro de un bloque `if` y esperar que no se eleve fuera. Se eleva al function scope completo.
- Declarar funciones dentro de bloques condicionales: el comportamiento de hoisting es inconsistente entre motores. Usa expresiones de funcion en su lugar.

## Recursos
- [MDN - Hoisting](https://developer.mozilla.org/es/docs/Glossary/Hoisting)
- [JavaScript.info - Hoisting](https://javascript.info/var#var-hoisting)
