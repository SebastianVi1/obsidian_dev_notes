---
title: "Metodos de Array: forEach, map, filter, reduce"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: intermedio
fecha: 2026-06-03
tags: [arrays, forEach, map, filter, reduce, metodos-array, programacion-funcional]
---

# Metodos de Array: forEach, map, filter, reduce

## ¿Qué es?

JavaScript ofrece una coleccion de metodos funcionales para trabajar con arrays de forma declarativa. Los cuatro fundamentales son `forEach`, `map`, `filter` y `reduce`. Todos iteran sobre cada elemento del array y ejecutan un callback, pero difieren en lo que retornan y su proposito:

- **`forEach`**: ejecuta una funcion por cada elemento. No retorna nada (`undefined`). Se usa para efectos secundarios (side effects) como logging o modificaciones directas al DOM.
- **`map`**: transforma cada elemento y retorna un nuevo array con los resultados. Ideal para aplicar una transformacion a todos los elementos sin mutar el original.
- **`filter`**: retorna un nuevo array con solo los elementos que cumplen una condicion (el callback retorna `true`). Perfecto para extraer subconjuntos.
- **`reduce`**: reduce el array a un unico valor (numero, string, objeto, array...) aplicando una funcion acumuladora. Es el mas versatil y puede emular a los demas.

Estos metodos no mutan el array original y fomentan un estilo de programacion funcional con datos inmutables.

## Sintaxis

```javascript
const numeros = [1, 2, 3, 4, 5, 6];
const personas = [
    { nombre: "Ana", edad: 25 },
    { nombre: "Luis", edad: 17 },
    { nombre: "Marta", edad: 30 }
];

// forEach: efectos secundarios
numeros.forEach((n, i) => console.log(`Indice ${i}: ${n}`));

// map: transformar
const dobles = numeros.map(n => n * 2);           // [2, 4, 6, 8, 10, 12]
const nombres = personas.map(p => p.nombre);       // ["Ana", "Luis", "Marta"]

// filter: filtrar
const pares = numeros.filter(n => n % 2 === 0);    // [2, 4, 6]
const mayores = personas.filter(p => p.edad >= 18); // Ana y Marta

// reduce: acumular
const suma = numeros.reduce((acc, n) => acc + n, 0); // 21
const agrupado = personas.reduce((acc, p) => {
    const key = p.edad >= 18 ? "adultos" : "menores";
    acc[key].push(p.nombre);
    return acc;
}, { adultos: [], menores: [] });

// Encadenamiento
const resultado = numeros
    .filter(n => n % 2 === 0) // [2, 4, 6]
    .map(n => n * 10)         // [20, 40, 60]
    .reduce((a, b) => a + b); // 120
```

## Ejemplo práctico

Procesar datos de una API: `fetch(...).then(r => r.json()).then(data => data.filter(item => item.activo).map(({id, nombre}) => ({id, nombre})))`. Reduce para calcular totales de un carrito: `carrito.reduce((total, item) => total + item.precio * item.cantidad, 0)`.

## Errores comunes

- Usar `forEach` para transformar datos y esperar que retorne un array. `forEach` siempre retorna `undefined`. Usa `map`.
- No pasar el valor inicial a `reduce` cuando el array puede estar vacio, lo que resulta en `TypeError`.
- Usar `filter().map()` cuando podrias hacerlo en un solo `reduce` para mayor eficiencia (aunque a veces es menos legible).

## Recursos
- [MDN - Array.prototype.forEach()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [MDN - Array.prototype.map()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN - Array.prototype.filter()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN - Array.prototype.reduce()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [JavaScript.info - Metodos de array](https://javascript.info/array-methods)
