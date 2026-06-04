---
title: "Symbol y Iterator"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: avanzado
fecha: 2026-06-03
tags: [symbol, iterator, iterable, Symbol.iterator, generadores, ES6]
---

# Symbol y Iterator

## ¿Qué es?

**Symbol** es un tipo primitivo introducido en ES6 que representa un identificador unico e inmutable. Cada valor `Symbol()` es garantizadamente distinto de cualquier otro. Los Symbols se usan como claves de propiedades de objetos que no deben colisionar accidentalmente con otras, y como "well-known symbols" que definen comportamientos internos del lenguaje (como `Symbol.iterator`, `Symbol.toPrimitive`, `Symbol.toStringTag`).

El protocolo **Iterable** permite que un objeto defina su comportamiento de iteracion. Un objeto es iterable si implementa el metodo `[Symbol.iterator]`, que debe retornar un iterador. Un iterador es un objeto con un metodo `next()` que retorna `{ value, done }`. Esto permite que el objeto sea usado con `for...of`, spread (`...`), destructuring y `Array.from()`.

Tipos nativos como Array, String, Map, Set y NodeList ya implementan `Symbol.iterator`. Los generadores (`function*`) son una forma sencilla de crear iteradores, y los generadores delegados (`yield*`) permiten componer iterables.

## Sintaxis

```javascript
// Crear Symbols
const sym1 = Symbol("id");
const sym2 = Symbol("id");
console.log(sym1 === sym2); // false (cada Symbol es unico)

// Symbol como clave de propiedad
const usuario = {
    [sym1]: 12345,
    nombre: "Pedro"
};
console.log(usuario[sym1]); // 12345
// Las claves Symbol no aparecen en Object.keys() o for...in
console.log(Object.keys(usuario)); // ["nombre"]

// Protocolo Iterable: crear un rango iterable
const rango = {
    inicio: 1,
    fin: 5,
    [Symbol.iterator]() {
        let actual = this.inicio;
        const fin = this.fin;
        return {
            next() {
                if (actual <= fin) {
                    return { value: actual++, done: false };
                }
                return { value: undefined, done: true };
            }
        };
    }
};

for (const n of rango) {
    console.log(n); // 1, 2, 3, 4, 5
}
console.log([...rango]); // [1, 2, 3, 4, 5]

// Well-known symbols
const obj = {
    [Symbol.toPrimitive](hint) {
        return hint === "string" ? "soy un objeto" : 42;
    }
};
console.log(`${obj}`); // "soy un objeto"
console.log(+obj);      // 42
```

## Ejemplo práctico

Crear una estructura de datos tipo `LinkedList` que implemente `Symbol.iterator` permite usar `for...of` sobre los nodos. Symbols como claves privadas (antes de `#private` en ES2022) protegen propiedades de colisiones en librerias y plugins.

## Errores comunes

- Intentar usar `new Symbol()` — `Symbol` no es constructor, debe usarse sin `new`.
- Olvidar que las propiedades con clave Symbol no se serializan con `JSON.stringify()` y no aparecen en `Object.keys()`.
- Confundir iterable (tiene `Symbol.iterator`) con iterador (tiene `next()`). Un iterador puede ser iterable si `[Symbol.iterator]` retorna `this`.

## Recursos
- [MDN - Symbol](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Symbol)
- [MDN - Protocolos de iteracion](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Iteration_protocols)
- [JavaScript.info - Symbol](https://javascript.info/symbol)
