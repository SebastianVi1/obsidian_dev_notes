---
title: "Async / Await"
categoria: JavaScript
subcategoria: Async
nivel: intermedio
fecha: 2026-06-03
tags: [async, await, asincronia, ES2017, promesas, try-catch]
---

# Async / Await

## ¿Qué es?

`async` y `await` (ES2017 / ES8) son azucar sintactico sobre Promises que permite escribir codigo asincrono con una sintaxis similar al codigo sincrono. Una funcion declarada con `async` siempre retorna una Promise, y dentro de ella se puede usar `await` para "pausar" la ejecucion hasta que una Promise se resuelva.

La ventaja principal es la legibilidad: el codigo se lee de arriba a abajo, sin callbacks anidados ni cadenas de `.then()`. El manejo de errores se hace con `try/catch` convencional, lo que unifica el tratamiento de errores sincronos y asincronos. Ademas, los stack traces en errores async/await suelen ser mas claros que con Promises encadenadas.

`await` solo funciona dentro de funciones `async`. Puedes usar `await` con cualquier "thenable" (objeto con metodo `.then`). Para operaciones en paralelo, usa `Promise.all()` en lugar de `await` secuenciales para no perder rendimiento.

## Sintaxis

```javascript
// Funcion async basica
async function obtenerDatos() {
    return "datos"; // equivale a Promise.resolve("datos")
}
obtenerDatos().then(d => console.log(d)); // "datos"

// await pausa hasta que la promesa se resuelva
function delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function flujo() {
    console.log("Inicio");
    await delay(1000);         // pausa 1 segundo
    console.log("Despues de 1s");
    const resultado = await delay(500).then(() => "listo");
    console.log(resultado);    // "listo"
}

// Manejo de errores con try/catch
async function obtenerUsuario(id) {
    try {
        const response = await fetch(`/api/usuarios/${id}`);
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        const usuario = await response.json();
        return usuario;
    } catch (error) {
        console.error("Error al obtener usuario:", error.message);
        return null; // valor de fallback
    }
}

// Ejecutar en paralelo vs secuencial
async function procesarDatos() {
    // Secuencial (mas lento si son independientes)
    // const a = await fetchA();
    // const b = await fetchB();

    // Paralelo (mejor si son independientes)
    const [a, b] = await Promise.all([fetchA(), fetchB()]);
    return { a, b };
}
```

## Ejemplo práctico

Carga de dashboard: obtener usuario, notificaciones y estadisticas en paralelo, manejar el estado de carga con un spinner, y mostrar mensaje de error si algo falla. Todo en una funcion `async` con `try/catch`.

## Errores comunes

- Usar `await` fuera de una funcion `async`. En modulos ES6 (top-level await) funciona, pero en scripts normales no.
- Esperar que `await` convierta codigo sincrono en asincrono. Si no hay Promise creada, `await` no agrega asincronia real.
- Olvidar `await` al llamar una funcion `async` hace que la variable reciba una Promise en lugar del valor resuelto.

## Recursos
- [MDN - async function](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN - await](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/await)
- [JavaScript.info - Async/await](https://javascript.info/async-await)
