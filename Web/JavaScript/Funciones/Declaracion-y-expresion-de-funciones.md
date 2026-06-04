---
title: "Declaracion y Expresion de Funciones"
categoria: JavaScript
subcategoria: Funciones
nivel: basico
fecha: 2026-06-03
tags: [funciones, declaracion, expresion, function, first-class]
---

# Declaracion y Expresion de Funciones

## ¿Qué es?

En JavaScript, las funciones son objetos de primera clase (first-class objects): pueden asignarse a variables, pasarse como argumentos y retornarse desde otras funciones. Hay dos formas principales de definir una funcion: la declaracion de funcion (`function nombre() {}`) y la expresion de funcion (`const nombre = function() {}`).

La diferencia clave es el hoisting: las declaraciones de funcion se elevan completamente al inicio de su scope, por lo que pueden invocarse antes de su definicion en el codigo. Las expresiones de funcion, al estar asignadas a una variable, solo elevan la declaracion de la variable (con valor `undefined` si es `var`, o en la "zona muerta temporal" si es `let`/`const`), no la asignacion.

Las funciones tambien pueden ser anonimas (sin nombre) o nombradas. Una expresion de funcion nombrada (Named Function Expression, NFE) permite que la funcion se referencie a si misma internamente para recursion, incluso si la variable externa cambia.

## Sintaxis

```javascript
// Declaracion de funcion (hoisted)
saludar("Ana"); // Funciona

function saludar(nombre) {
    return `Hola, ${nombre}!`;
}

// Expresion de funcion (no hoisted)
// despedir("Ana"); // Error: Cannot access before initialization
const despedir = function(nombre) {
    return `Adios, ${nombre}!`;
};

// Expresion de funcion nombrada (NFE)
const factorial = function fact(n) {
    if (n <= 1) return 1;
    return n * fact(n - 1);
};

console.log(factorial(5)); // 120
```

## Ejemplo práctico

Usa declaracion de funcion cuando la funcion es un concepto central del modulo y quieres libertad de orden en el codigo. Usa expresion de funcion cuando quieras pasar la funcion como callback o asignarla condicionalmente: `const operacion = activo ? sumar : restar;`

## Errores comunes

- Invocar una expresion de funcion antes de su definicion produce `ReferenceError` o `TypeError` (segun si usas `let`/`const` o `var`).
- Asignar una declaracion de funcion dentro de un bloque `if` tiene comportamiento inconsistente entre motores; prefiere siempre expresiones de funcion en esos casos.
- Olvidar que una NFE crea un nombre interno inmutable, util para recursion segura.

## Recursos
- [MDN - Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Functions)
- [MDN - Expresiones de funcion](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/function)
- [JavaScript.info - Funciones](https://javascript.info/function-basics)
