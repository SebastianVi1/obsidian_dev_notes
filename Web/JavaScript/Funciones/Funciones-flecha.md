---
title: "Funciones Flecha (Arrow Functions)"
categoria: JavaScript
subcategoria: Funciones
nivel: basico
fecha: 2026-06-03
tags: [arrow-functions, ES6, funciones-flecha, this, sintaxis]
---

# Funciones Flecha (Arrow Functions)

## ¿Qué es?

Las funciones flecha, introducidas en ES6, ofrecen una sintaxis concisa para escribir funciones anonimas. Se definen con la sintaxis `(parametros) => expresion` o `(parametros) => { bloque }`. A diferencia de las funciones tradicionales, no tienen su propio `this`, `arguments`, `super` o `new.target`; heredan el `this` del scope lexico que las contiene.

La ausencia de `this` propio es su caracteristica mas importante: dentro de una arrow function, `this` se resuelve como en cualquier variable normal, buscando hacia arriba en el scope lexico. Esto las hace ideales para callbacks donde necesitas preservar el `this` del contexto externo (como en manejadores de eventos de clase React o en metodos de array).

Las arrow functions tampoco pueden usarse como constructores (no tienen `[[Construct]]` interno), no tienen propiedad `prototype`, y no soportan `yield` (no pueden ser generadoras). Para funciones de una sola expresion, el `return` es implicito si se omiten las llaves.

## Sintaxis

```javascript
// Sintaxis completa
const sumar = (a, b) => {
    return a + b;
};

// Retorno implicito (sin llaves)
const multiplicar = (a, b) => a * b;

// Un solo parametro (parentesis opcionales)
const cuadrado = x => x * x;

// Sin parametros
const aleatorio = () => Math.random();

// Retornar un objeto literal (requiere parentesis)
const crearPersona = (nombre, edad) => ({ nombre, edad });

// this lexico
const obj = {
    nombre: "Timer",
    iniciar() {
        setInterval(() => {
            console.log(this.nombre); // "Timer" — this lexico
        }, 1000);
    }
};
```

## Ejemplo práctico

Transformar un array de precios con IVA: `const conIVA = precios.map(precio => precio * 1.21);`. Mucho mas limpio que `function(p) { return p * 1.21; }`. En clases ES6, arrow functions en propiedades de clase evitan tener que hacer `.bind(this)` en el constructor.

## Errores comunes

- Usar arrow function como metodo de objeto esperando que `this` apunte al objeto. Como no tiene `this` propio, apuntara al scope padre (generalmente `window` o `undefined` en strict mode).
- Intentar usar `new` con una arrow function produce `TypeError: function is not a constructor`.
- Usar arrow function cuando necesitas acceder a `arguments` —no existe en arrow functions; usa rest parameters (`...args`) en su lugar.

## Recursos
- [MDN - Funciones flecha](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [JavaScript.info - Arrow functions](https://javascript.info/arrow-functions-basics)
