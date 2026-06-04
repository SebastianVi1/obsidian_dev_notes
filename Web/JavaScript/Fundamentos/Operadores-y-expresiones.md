---
title: "Operadores y Expresiones"
categoria: JavaScript
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [operadores, aritmeticos, logicos, comparacion, ternario, expresiones]
---

# Operadores y Expresiones

## ¿Qué es?

Los operadores son simbolos que le dicen al motor de JavaScript que realice una operacion sobre uno o mas operandos. Una expresion es cualquier fragmento de codigo que produce un valor. Los operadores se agrupan por categoria: aritmeticos (`+`, `-`, `*`, `/`, `%`, `**`), de asignacion (`=`, `+=`, `-=`), de comparacion (`>`, `<`, `>=`, `<=`, `==`, `===`, `!=`, `!==`), logicos (`&&`, `||`, `!`, `??`) y el operador ternario (`condicion ? valorSi : valorNo`).

Cada operador tiene una precedencia que determina el orden en que se evaluan las expresiones compuestas. Los parentesis `()` permiten controlar explicitamente ese orden.

El operador ternario es una alternativa concisa a `if-else` para asignaciones condicionales, mientras que el operador de coalescencia nula `??` devuelve el lado derecho solo cuando el izquierdo es `null` o `undefined` (a diferencia de `||`, que lo hace con cualquier valor falsy).

## Sintaxis

```javascript
// Aritmeticos
let suma = 5 + 3;          // 8
let resto = 10 % 3;        // 1
let potencia = 2 ** 4;     // 16

// Comparacion
console.log(5 === "5");    // false (estricto)
console.log(5 == "5");     // true  (coercion)

// Logicos
console.log(true && false); // false
console.log(true || false); // true
console.log(!true);         // false

// Coalescencia nula
let nombre = null ?? "Invitado";  // "Invitado"
let edad = 0 ?? 18;               // 0 (0 no es null/undefined)

// Ternario
let acceso = edad >= 18 ? "Permitido" : "Denegado";
```

## Ejemplo práctico

En un formulario de configuracion, puedes usar `??` para valores por defecto que respeten `0` y `""` como validos, y el ternario para alternar texto en la UI segun estado: `const mensaje = cargando ? "Cargando..." : "Listo";`

## Errores comunes

- Usar `==` en lugar de `===` puede causar comparaciones inesperadas por coercion implicita (`0 == ""` es `true`).
- Confundir `||` con `??`: `0 || 10` devuelve `10`, pero `0 ?? 10` devuelve `0`.
- Olvidar la precedencia y escribir `5 + 3 * 2` esperando `16` cuando en realidad da `11`.

## Recursos
- [MDN - Expresiones y operadores](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators)
- [JavaScript.info - Operadores](https://javascript.info/operators)
