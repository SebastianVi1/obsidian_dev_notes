---
title: "Call, Apply y Bind"
categoria: JavaScript
subcategoria: Funciones
nivel: intermedio
fecha: 2026-06-03
tags: [call, apply, bind, this, contexto, prestamo-de-metodos]
---

# Call, Apply y Bind

## ¿Qué es?

`call`, `apply` y `bind` son metodos disponibles en todas las funciones de JavaScript que permiten controlar explicitamente el valor de `this` durante la invocacion. Pertenecen a la regla de explicit binding.

`call(thisArg, arg1, arg2, ...)` invoca la funcion inmediatamente con el `this` especificado y los argumentos pasados de forma individual. `apply(thisArg, [args])` hace lo mismo, pero los argumentos se pasan como un array (o array-like). `bind(thisArg, arg1, arg2, ...)` no invoca la funcion, sino que retorna una nueva funcion con el `this` permanentemente enlazado (y opcionalmente argumentos parciales preestablecidos, lo que se conoce como aplicacion parcial o currying).

Estos metodos son utiles para "prestamo de metodos" (usar un metodo de un objeto en otro), para fijar el contexto en callbacks, y para crear funciones con argumentos preconfigurados.

## Sintaxis

```javascript
function sumar(a, b, c) {
    return this.prefijo + (a + b + c);
}

const ctx = { prefijo: "Total: " };

// call: argumentos individuales
console.log(sumar.call(ctx, 1, 2, 3)); // "Total: 6"

// apply: argumentos como array
console.log(sumar.apply(ctx, [1, 2, 3])); // "Total: 6"

// bind: retorna nueva funcion
const sumarConPrefijo = sumar.bind(ctx, 10);
console.log(sumarConPrefijo(5, 5)); // "Total: 20" (10 ya esta prefijado)

// Prestamo de metodos
const obj = { 0: "a", 1: "b", 2: "c", length: 3 };
const resultado = Array.prototype.slice.call(obj);
console.log(resultado); // ["a", "b", "c"]

// Math.max con apply
const numeros = [5, 12, 3, 8, 1];
console.log(Math.max.apply(null, numeros)); // 12
// Hoy se prefiere spread: Math.max(...numeros)
```

## Ejemplo práctico

Convertir `arguments` (array-like) en un array real: `const args = Array.prototype.slice.call(arguments);` (hoy se prefiere `[...arguments]` o rest params). `bind` es indispensable para pasar metodos de objeto como callbacks: `setTimeout(obj.metodo.bind(obj), 1000);`

## Errores comunes

- Usar `call` o `apply` cuando solo necesitas spread: `Math.max.apply(null, arr)` es equivalente a `Math.max(...arr)` pero menos legible.
- Pensar que `bind` cambia el `this` de la funcion original. Retorna una nueva funcion; la original no se modifica.
- Una vez que una funcion ha sido enlazada con `bind`, no se puede re-enlazar: `fn.bind(a).bind(b)` mantiene el `this` de `a`.

## Recursos
- [MDN - Function.prototype.call()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
- [MDN - Function.prototype.apply()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
- [MDN - Function.prototype.bind()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
- [JavaScript.info - call/apply](https://javascript.info/call-apply-decorators)
