---
title: "Map, Set, WeakMap y WeakSet"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: intermedio
fecha: 2026-06-03
tags: [Map, Set, WeakMap, WeakSet, colecciones, ES6]
---

# Map, Set, WeakMap y WeakSet

## ¿Qué es?

ES6 introdujo cuatro nuevas estructuras de datos como alternativa a los objetos planos y arrays para casos de uso especificos.

**Map** es una coleccion de pares clave-valor donde las claves pueden ser cualquier tipo (objetos, funciones, primitivos), a diferencia de los objetos que solo aceptan strings y Symbols. Mantiene el orden de insercion y tiene metodos como `set`, `get`, `has`, `delete` y `clear`, ademas de ser iterable. Ideal para diccionarios, caches y asociaciones no triviales.

**Set** es una coleccion de valores unicos (sin duplicados), tambien iterable y con metodos similares: `add`, `has`, `delete`, `clear`. Perfecto para eliminar duplicados de un array o rastrear membresia.

**WeakMap** es similar a Map pero solo acepta objetos como claves, y esas claves son referencias debiles: si no hay otra referencia al objeto clave, el garbage collector puede eliminarlo y la entrada desaparece del WeakMap. No es iterable y no tiene `.size`. Su caso estrella son datos privados asociados a objetos sin riesgo de memory leaks.

**WeakSet** es similar a Set pero solo para objetos, con referencias debiles. Se usa para marcar objetos (ej. saber si un objeto ya fue procesado) sin prevenir su recoleccion de basura.

## Sintaxis

```javascript
// Map
const mapa = new Map();
const objClave = { id: 1 };
mapa.set(objClave, "valor asociado");
mapa.set("string", 42);
mapa.set(123, true);

console.log(mapa.get(objClave)); // "valor asociado"
console.log(mapa.has("string")); // true
console.log(mapa.size);          // 3

for (const [clave, valor] of mapa) {
    console.log(`${clave} => ${valor}`);
}

// Set
const set = new Set([1, 2, 2, 3, 3, 3, 4]);
console.log([...set]); // [1, 2, 3, 4]
set.add(5);
console.log(set.has(5)); // true
console.log(set.delete(1)); // true

// WeakMap
const weakMapa = new WeakMap();
let usuario = { nombre: "Juan" };
weakMapa.set(usuario, { visitas: 0, ultimaAccion: Date.now() });
console.log(weakMapa.get(usuario).visitas); // 0
// Si usuario se pierde, la entrada en weakMapa se elimina automaticamente
usuario = null; // ahora la entrada es candidata a garbage collection

// WeakSet
const visitados = new WeakSet();
function procesar(nodo) {
    if (visitados.has(nodo)) return;
    visitados.add(nodo);
    // ... procesar nodo
}
```

## Ejemplo práctico

Map para un cache de resultados de operaciones costosas con clave compuesta: `cache.set(clave, resultado)`. Set para rastrear usuarios online sin duplicados. WeakMap para almacenar metadatos de objetos DOM sin causar memory leaks si el nodo se elimina del arbol.

## Errores comunes

- Usar WeakMap con claves primitivas: solo acepta objetos como claves.
- Esperar poder iterar un WeakMap o WeakSet: no son iterables y no exponen `.size` porque la coleccion "viva" depende del GC.
- Asumir que Map usa `===` para igualdad de claves (como objetos). Lo hace, pero con una excepcion: `NaN` se trata como igual a `NaN` en Map (a diferencia de `NaN === NaN`).

## Recursos
- [MDN - Map](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [MDN - Set](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [MDN - WeakMap](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
- [MDN - WeakSet](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/WeakSet)
- [JavaScript.info - Map y Set](https://javascript.info/map-set)
