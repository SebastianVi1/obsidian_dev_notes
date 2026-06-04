---
title: "Promises: Creacion y Encadenamiento"
categoria: JavaScript
subcategoria: Async
nivel: intermedio
fecha: 2026-06-03
tags: [promises, then, catch, finally, promesas, asincronia, ES6]
---

# Promises: Creacion y Encadenamiento

## ¿Qué es?

Una Promise (promesa) es un objeto que representa la eventual finalizacion (o fallo) de una operacion asincrona y su valor resultante. Introducidas en ES6, resuelven el callback hell al permitir encadenar operaciones de forma plana mediante `.then()`, `.catch()` y `.finally()`.

Una Promise tiene tres estados: **pending** (pendiente), **fulfilled** (resuelta con un valor) y **rejected** (rechazada con una razon). Una vez que pasa a fulfilled o rejected, la promesa se "resuelve" (settled) y no cambia mas. Se crea con `new Promise((resolve, reject) => { ... })`, donde `resolve` y `reject` son funciones que transicionan el estado.

El verdadero poder esta en el encadenamiento: cada `.then()` retorna una nueva Promise, permitiendo transformar valores y manejar errores al final con un solo `.catch()`. Si un `.then()` lanza error o retorna una Promise rechazada, el control salta al `.catch()` mas cercano. `.finally()` se ejecuta siempre, sin importar el resultado, ideal para limpiar recursos o detener spinners.

## Sintaxis

```javascript
// Creacion
const promesa = new Promise((resolve, reject) => {
    setTimeout(() => {
        const exito = Math.random() > 0.3;
        if (exito) {
            resolve({ id: 1, data: "Resultado exitoso" });
        } else {
            reject(new Error("Fallo la operacion"));
        }
    }, 1000);
});

// Consumo con encadenamiento
promesa
    .then(resultado => {
        console.log("Exito:", resultado);
        return resultado.data.toUpperCase();
    })
    .then(dataMayus => {
        console.log("Transformado:", dataMayus);
        // Se puede retornar otra promesa
        return new Promise(resolve => setTimeout(() => resolve("Final"), 500));
    })
    .catch(error => {
        console.error("Error capturado:", error.message);
        return "valor de respaldo"; // el flujo continua
    })
    .then(valor => console.log("Continua con:", valor))
    .finally(() => console.log("Operacion terminada (exito o fallo)"));

// Metodos estaticos utiles
const promesas = [
    Promise.resolve(10),
    Promise.resolve(20),
    Promise.reject("Error en paralelo")
];

Promise.all(promesas)
    .then(v => console.log(v))      // no se ejecuta si alguna falla
    .catch(e => console.error(e));

Promise.allSettled(promesas)
    .then(resultados => console.log(resultados)); // siempre ejecuta

Promise.race([fetch1, fetch2, timeout(5000)])
    .then(result => console.log("El mas rapido gano"));
```

## Ejemplo práctico

Encadenar peticiones a una API: primero autenticar, luego obtener perfil, luego obtener preferencias.

```javascript
fetch("/api/login", { method: "POST", body: credenciales })
    .then(res => res.json())
    .then(token => fetch("/api/perfil", { headers: { Authorization: `Bearer ${token}` } }))
    .then(res => res.json())
    .then(perfil => fetch(`/api/preferencias/${perfil.id}`))
    .then(res => res.json())
    .then(prefs => console.log(prefs))
    .catch(err => console.error("Fallo en la cadena:", err));
```

## Errores comunes

- Olvidar `return` dentro de un `.then()` hace que el siguiente `.then()` reciba `undefined`.
- Anidar `.then()` dentro de otro `.then()` en lugar de encadenarlos. La gracia es aplanarlos.
- No poner `.catch()` al final: una promesa rechazada sin manejar produce `UnhandledPromiseRejection`.

## Recursos
- [MDN - Promise](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [JavaScript.info - Promesas](https://javascript.info/promise-basics)
