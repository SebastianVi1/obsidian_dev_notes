---
title: "Scope: var, let y const"
categoria: JavaScript
subcategoria: Funciones
nivel: intermedio
fecha: 2026-06-03
tags: [scope, var, let, const, block-scope, function-scope, lexical-scope]
---

# Scope: var, let y const

## ¿Qué es?

El scope (alcance o ambito) define donde una variable es accesible dentro del codigo. JavaScript tiene tres tipos de scope principales: global scope, function scope (con `var`) y block scope (con `let` y `const`). El lexical scope significa que las funciones acceden a variables definidas en su scope externo, no donde son invocadas.

`var` ignora los bloques `{}` (if, for, while) porque solo respeta los limites de funcion. Una variable `var` declarada dentro de un bloque `if` es accesible en toda la funcion contenedora, y su declaracion se eleva al inicio de la funcion con valor `undefined`. Esto puede causar bugs sutiles.

`let` y `const` (ES6) introdujeron el block scope: viven dentro del bloque `{}` mas cercano. Ademas, estan sujetos a la "zona muerta temporal" (TDZ): no pueden accederse antes de su declaracion, a diferencia de `var` que devuelve `undefined`. Dentro de un mismo scope, `let` y `const` no pueden redeclararse.

## Sintaxis

```javascript
// Function scope (var)
function testVar() {
    if (true) {
        var x = 10;
    }
    console.log(x); // 10 — var ignora el bloque if
}

// Block scope (let/const)
function testLet() {
    if (true) {
        let y = 20;
        const z = 30;
    }
    // console.log(y); // ReferenceError: y is not defined
}

// TDZ (zona muerta temporal)
function testTDZ() {
    // console.log(a); // ReferenceError (no undefined como var)
    let a = 5;
}

// Loop con var vs let
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log("var:", i), 0); // 3, 3, 3
}
for (let j = 0; j < 3; j++) {
    setTimeout(() => console.log("let:", j), 0); // 0, 1, 2
}
```

## Ejemplo práctico

En un evento click dentro de un loop, si usas `var` para el indice, todos los handlers veran el valor final. Con `let`, cada iteracion crea un nuevo binding, capturando el valor correcto. Esta es la razon por la que el patron IIFE `(function(i){...})(i)` ya no es necesario con `let`.

## Errores comunes

- Declarar `var` dentro de un bloque y esperar que no sea visible fuera. Siempre usa `let` o `const` para block-scoping.
- Intentar acceder a una variable `let`/`const` antes de su declaracion (TDZ).
- Usar `const` para objetos y luego intentar reasignar la variable. `const` protege la referencia, no el contenido: `obj.prop = 5` es valido, `obj = {}` no.

## Recursos
- [MDN - var](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/var)
- [MDN - let](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/let)
- [MDN - const](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/const)
- [JavaScript.info - Scope](https://javascript.info/closure)
