---
title: "Closures"
categoria: JavaScript
subcategoria: Funciones
nivel: intermedio
fecha: 2026-06-03
tags: [closures, lexical-scope, funciones, encapsulacion, privacidad]
---

# Closures

## ¿Qué es?

Un closure es la combinacion de una funcion y el entorno lexico (las variables disponibles) en el que fue creada. En terminos practicos: una funcion definida dentro de otra funcion que "recuerda" y tiene acceso a las variables de la funcion externa, incluso despues de que esta haya terminado de ejecutarse.

Este mecanismo es posible porque JavaScript usa lexical scoping: el alcance de una variable esta determinado por su posicion en el codigo fuente, no por el momento de ejecucion. Cuando una funcion interna es retornada o pasada como callback, se lleva consigo una referencia al scope de la funcion externa.

Los closures son la base de muchos patrones en JavaScript: modulos, funciones factory, parcialmente aplicadas (currying), manejo de eventos con estado, y encapsulacion de datos privados (antes de que existieran los campos privados de clase). Entenderlos es fundamental para cualquier desarrollo JavaScript no trivial.

## Sintaxis

```javascript
function crearContador() {
    let count = 0; // variable privada en el closure
    return {
        incrementar() { return ++count; },
        decrementar() { return --count; },
        valor()       { return count; }
    };
}

const contador = crearContador();
console.log(contador.incrementar()); // 1
console.log(contador.incrementar()); // 2
console.log(contador.valor());       // 2
// count no es accesible directamente
console.log(contador.count);         // undefined

// Closure en loops (cuidado con var)
function crearFunciones() {
    const funciones = [];
    for (let i = 0; i < 3; i++) {
        funciones.push(() => i);
    }
    return funciones;
}
const fns = crearFunciones();
console.log(fns[0]()); // 0 (con let)
console.log(fns[1]()); // 1
console.log(fns[2]()); // 2
```

## Ejemplo práctico

Un debounce para busqueda en tiempo real: cada vez que el usuario escribe, cancelas el timeout anterior y creas uno nuevo. El closure mantiene el ID del timeout entre invocaciones.

```javascript
function debounce(fn, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => fn.apply(this, args), delay);
    };
}
```

## Errores comunes

- El clasico bug del closure en un loop con `var`: todas las funciones internas comparten la misma variable `i` (que termina valiendo el maximo). Solucion: usar `let` (block-scoped) o una IIFE.
- Fugas de memoria: closures que retienen referencias a objetos grandes innecesariamente. Si ya no necesitas el closure, elimina la referencia.
- Asumir que cada invocacion de la funcion externa comparte variables. Cada invocacion crea un scope nuevo e independiente.

## Recursos
- [MDN - Closures](https://developer.mozilla.org/es/docs/Web/JavaScript/Closures)
- [JavaScript.info - Variable scope, closure](https://javascript.info/closure)
