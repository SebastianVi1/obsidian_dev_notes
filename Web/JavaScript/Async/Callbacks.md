---
title: "Callbacks"
categoria: JavaScript
subcategoria: Async
nivel: basico
fecha: 2026-06-03
tags: [callbacks, asincronia, callback-hell, patron-callback]
---

# Callbacks

## ¿Qué es?

Un callback es una funcion que se pasa como argumento a otra funcion y se ejecuta despues de que ocurra un evento o se complete una operacion. Es el mecanismo mas basico para manejar asincronia en JavaScript. Operaciones como lectura de archivos (Node.js), peticiones HTTP (`XMLHttpRequest`) o temporizadores (`setTimeout`) dependen de callbacks.

El patron es simple: "cuando termines esta operacion, llama a esta funcion con el resultado". Sin embargo, cuando se necesita encadenar multiples operaciones asincronas secuenciales, los callbacks anidados crean el temido "callback hell" o "piramide de la perdicion": codigo profundamente indentado, dificil de leer, mantener y depurar.

Para mitigar esto se recomienda: nombrar las funciones en lugar de usar anonimas (mejor trace de errores), modularizar manteniendo codigo plano (early return, extraer funciones), y usar Promises o async/await que resuelven el problema de raiz. Aun asi, entender callbacks es esencial porque son la base sobre la que se construyen Promises y otros patrones asincronos.

## Sintaxis

```javascript
// Callback sincrono
const nombres = ["Ana", "Luis", "Marta"];
nombres.forEach(function(nombre) { // callback anonimo
    console.log(nombre);
});
// forEach es sincrono, pero usa el patron callback

// Callback asincrono: setTimeout
function fetchData(callback) {
    setTimeout(() => {
        const datos = { id: 1, nombre: "Producto" };
        callback(null, datos); // primer argumento: error (patron Node)
    }, 1000);
}

fetchData((error, datos) => {
    if (error) {
        console.error("Error:", error);
        return;
    }
    console.log("Datos recibidos:", datos);
});

// Callback Hell (ejemplo de lo que NO hacer)
// obtenerUsuario(userId, (err, usuario) => {
//     if (err) return console.error(err);
//     obtenerPedidos(usuario.id, (err, pedidos) => {
//         if (err) return console.error(err);
//         obtenerDetalle(pedidos[0].id, (err, detalle) => {
//             if (err) return console.error(err);
//             console.log(detalle);
//         });
//     });
// });
```

## Ejemplo práctico

El patron "error-first callback" de Node.js: `fs.readFile("archivo.txt", (err, data) => { if (err) throw err; console.log(data); })`. Este patron estandariza el manejo de errores pasando el error como primer argumento del callback.

## Errores comunes

- No manejar errores en el callback, asumiendo que siempre habra exito. Las operaciones asincronas pueden fallar por red, permisos, etc.
- Callback hell: anidar mas de 2-3 niveles. Refactoriza a funciones nombradas o actualiza a Promises.
- Ejecutar el callback mas de una vez. Un callback debe invocarse exactamente una vez. Protege con un flag o usa `once`.

## Recursos
- [MDN - Callback function](https://developer.mozilla.org/es/docs/Glossary/Callback_function)
- [JavaScript.info - Callbacks](https://javascript.info/callbacks)
