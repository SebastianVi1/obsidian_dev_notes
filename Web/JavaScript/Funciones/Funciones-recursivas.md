---
title: "Funciones Recursivas"
categoria: JavaScript
subcategoria: Funciones
nivel: intermedio
fecha: 2026-06-03
tags: [recursion, funciones-recursivas, caso-base, stack-overflow, tail-recursion]
---

# Funciones Recursivas

## ¿Qué es?

Una funcion recursiva es aquella que se invoca a si misma para resolver un problema dividiendolo en subproblemas mas pequeños. Toda recursion requiere dos elementos: un caso base (condicion que detiene la recursion) y un caso recursivo (donde la funcion se llama a si misma con argumentos modificados que convergen hacia el caso base).

La recursion es especialmente elegante para problemas con estructuras de datos recursivas (arboles, grafos), algoritmos de divide y venceras (merge sort, quick sort), y operaciones matematicas como factorial y Fibonacci. Sin embargo, cada llamada recursiva consume espacio en la pila de llamadas (call stack); si la recursion es demasiado profunda, se produce un stack overflow.

JavaScript (en la mayoria de motores) no tiene optimizacion de tail recursion (TCO) de forma generalizada, por lo que recursiones muy profundas pueden ser problematicas. En esos casos, se puede convertir la recursion en iteracion o usar tecnicas como trampolines.

## Sintaxis

```javascript
// Factorial recursivo
function factorial(n) {
    if (n <= 1) return 1;           // caso base
    return n * factorial(n - 1);    // caso recursivo
}

console.log(factorial(5)); // 120
// 5 * factorial(4) * factorial(3) * factorial(2) * factorial(1)

// Recorrido recursivo de objeto anidado
function buscarClave(obj, clave) {
    if (obj.hasOwnProperty(clave)) return obj[clave];
    for (const k in obj) {
        if (typeof obj[k] === "object" && obj[k] !== null) {
            const resultado = buscarClave(obj[k], clave);
            if (resultado !== undefined) return resultado;
        }
    }
    return undefined;
}

// Fibonacci (ineficiente, solo ilustrativo)
function fib(n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

## Ejemplo práctico

Procesar un menu de navegacion con submenus anidados: una funcion recursiva recorre cada nivel y renderiza la estructura HTML. Es mas natural que intentar aplanar la jerarquia con bucles. Tambien es util para `JSON.parse` con revivers personalizados que necesiten recorrer el arbol completo.

## Errores comunes

- Olvidar el caso base o definirlo incorrectamente, causando recursion infinita y eventual stack overflow.
- Usar recursion para problemas lineales simples donde un bucle es mas claro y eficiente (ej. sumar un array).
- No considerar la profundidad maxima del call stack (~10,000 llamadas en la mayoria de motores JS).

## Recursos
- [MDN - Recursion](https://developer.mozilla.org/es/docs/Glossary/Recursion)
- [JavaScript.info - Recursion y pila](https://javascript.info/recursion)
