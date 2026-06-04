---
title: "Spread y Rest"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: intermedio
fecha: 2026-06-03
tags: [spread, rest, propagacion, ES6, arrays, objetos]
---

# Spread y Rest

## ¿Qué es?

El operador spread (`...`) y el operador rest (`...`) comparten la misma sintaxis (tres puntos) pero cumplen roles opuestos segun el contexto. Ambos fueron introducidos en ES6 (spread en arrays) y extendidos en ES2018 (spread en objetos).

**Spread** "expande" un iterable (array, string) o un objeto en elementos individuales. En arrays, sirve para clonar, concatenar o pasar elementos como argumentos. En objetos, permite hacer copias superficiales y fusionar objetos de forma inmutable, reemplazando `Object.assign`.

**Rest** "agrupa" elementos sobrantes en un array. Se usa en parametros de funcion (`function(...args)`) para capturar argumentos variables, y en destructuring de arrays u objetos para recoger el resto de elementos no extraidos explicitamente. Debe ser el ultimo en su posicion.

Ambos promueven un estilo de programacion funcional e inmutable, evitando mutaciones directas y reduciendo la necesidad de metodos como `concat`, `slice` o `Object.assign`.

## Sintaxis

```javascript
// SPREAD en arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combinado = [...arr1, ...arr2];        // [1, 2, 3, 4, 5, 6]
const clon = [...arr1];                       // copia superficial

// SPREAD en objetos
const base = { a: 1, b: 2 };
const extendido = { ...base, c: 3, b: 99 };  // { a: 1, b: 99, c: 3 }
const clonObj = { ...base };

// SPREAD como argumentos
const nums = [3, 8, 1, 5];
console.log(Math.max(...nums));               // 8

// REST en parametros
function sumar(multiplicador, ...valores) {
    return valores.reduce((t, v) => t + v, 0) * multiplicador;
}
console.log(sumar(2, 1, 2, 3));              // 12

// REST en destructuring
const [primero, segundo, ...restantes] = [10, 20, 30, 40, 50];
console.log(restantes);                       // [30, 40, 50]

const { a, ...resto } = { a: 1, b: 2, c: 3 };
console.log(resto);                           // { b: 2, c: 3 }
```

## Ejemplo práctico

Actualizar el estado de un componente de forma inmutable: `setUsuario({ ...usuario, nombre: nuevoNombre })`. Fusionar configuraciones por defecto con las del usuario: `const config = { ...defaults, ...userConfig };` donde las propiedades de `userConfig` sobrescriben las de `defaults`.

## Errores comunes

- Spread hace copia superficial (shallow copy). Objetos anidados mantienen la referencia original.
- Confundir spread (en asignacion) con rest (en la firma de funcion). Spread expande, rest agrupa.
- Usar spread en objetos que no son iterables: `{ ...obj }` funciona, `[...obj]` no (a menos que implemente `Symbol.iterator`).

## Recursos
- [MDN - Sintaxis Spread](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [MDN - Rest parameters](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/rest_parameters)
- [JavaScript.info - Rest y spread](https://javascript.info/rest-parameters-spread)
