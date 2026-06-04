---
title: "Loops: for, while, do-while, for...of, for...in"
categoria: JavaScript
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [loops, for, while, do-while, for-of, for-in, iteracion]
---

# Loops: for, while, do-while, for...of, for...in

## ¿Qué es?

Los bucles (loops) permiten ejecutar un bloque de codigo repetidamente mientras una condicion sea verdadera o hasta recorrer todos los elementos de una coleccion. `for` es el bucle clasico con inicializacion, condicion y expresion final. `while` evalua la condicion antes de cada iteracion; `do-while` la evalua despues, garantizando al menos una ejecucion.

Para iterar elementos iterables (arrays, strings, Maps, Sets) el bucle `for...of` (ES6) es la opcion moderna y mas legible —devuelve los valores directamente. En cambio `for...in` itera sobre las claves enumerables de un objeto, incluyendo las de su cadena de prototipos, por lo que suele necesitar `hasOwnProperty()` para filtrar. Usa `for...in` solo para objetos planos y `for...of` para iterables.

## Sintaxis

```javascript
// for clasico
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// while
let contador = 0;
while (contador < 3) {
    console.log(contador++); // 0, 1, 2
}

// do-while (ejecuta al menos una vez)
let x = 5;
do {
    console.log(x); // 5
} while (x < 3);

// for...of (arrays, strings, iterables)
const frutas = ["manzana", "pera", "uva"];
for (const fruta of frutas) {
    console.log(fruta);
}

// for...in (objetos)
const persona = { nombre: "Ana", edad: 30 };
for (const clave in persona) {
    console.log(`${clave}: ${persona[clave]}`);
}
```

## Ejemplo práctico

Procesar un array de tareas pendientes: con `for...of` recorres cada tarea y ejecutas una accion. Para un contador regresivo tipo "3, 2, 1, ¡despegue!" usas un `for` clasico. Si esperas datos de un servidor y reintentas hasta que lleguen, `while` es natural.

## Errores comunes

- Condicion mal definida que causa un bucle infinito (ej. olvidar el incremento en `for` o el cambio de condicion en `while`).
- Usar `for...in` en arrays: itera indices como strings e incluye propiedades heredadas. Usa `for...of` o `forEach` en su lugar.
- Modificar un array mientras se itera con `for...of` puede saltar elementos o causar comportamientos impredecibles.

## Recursos
- [MDN - Bucles e iteracion](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [MDN - for...of](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/for...of)
- [JavaScript.info - Bucles](https://javascript.info/while-for)
