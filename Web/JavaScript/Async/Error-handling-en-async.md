---
title: "Error Handling en Async"
categoria: JavaScript
subcategoria: Async
nivel: intermedio
fecha: 2026-06-03
tags: [errores, async, try-catch, manejo-errores, promesas]
---

# Error Handling en Async

## ¿Qué es?

El manejo de errores en codigo asincrono requiere estrategias especificas porque las excepciones lanzadas dentro de callbacks, timers o Promises no se capturan con un `try/catch` externo normal. En el modelo de callbacks, el patron "error-first" (Node.js) pasa el error como primer argumento. Con Promises, los errores se propagan a traves de la cadena hasta un `.catch()`. Con `async/await`, se usa `try/catch` directamente.

Las Promises rechazadas que no tienen `.catch()` producen `UnhandledPromiseRejection`, que en versiones modernas de Node.js termina el proceso. En navegadores, se emite el evento `unhandledrejection`. Para evitarlo, toda cadena de Promises debe terminar con `.catch()` o estar dentro de un `try/catch` con `await`.

Es importante distinguir entre errores operacionales (red caida, timeout, archivo no encontrado -> se esperan y se manejan) y errores de programacion (bugs como llamar a `.map()` en null -> deben arreglarse en el codigo). Los primeros se manejan con recuperacion o degradacion graciosa; los segundos idealmente se registran y notifican.

## Sintaxis

```javascript
// Con Promises: catch al final
function fetchData(url) {
    return fetch(url)
        .then(res => {
            if (!res.ok) throw new Error(`HTTP ${res.status}`);
            return res.json();
        });
}

fetchData("/api/usuarios")
    .then(usuarios => console.table(usuarios))
    .catch(error => {
        console.error("Fallo al cargar usuarios:", error);
        // UI: mostrar mensaje de error al usuario
    });

// Con async/await: try/catch
async function cargarPerfil() {
    try {
        const usuario = await fetchData("/api/usuario");
        const posts = await fetchData(`/api/posts/${usuario.id}`);
        return { usuario, posts };
    } catch (error) {
        console.error("Error en carga de perfil:", error);
        // Degradacion graciosa: datos por defecto
        return { usuario: null, posts: [] };
    }
}

// Manejo global (navegador)
window.addEventListener("unhandledrejection", event => {
    console.error("Promise no manejada:", event.reason);
    // Enviar a servicio de monitoreo (Sentry, etc.)
    event.preventDefault(); // evita el error en consola
});

// Patron seguro: wrapper para async/await
function asyncHandler(fn) {
    return function(req, res, next) {
        Promise.resolve(fn(req, res, next)).catch(next);
    };
}
// Express: app.get("/ruta", asyncHandler(async (req, res) => { ... }));
```

## Ejemplo práctico

En un carrito de compras: al guardar el pedido, si la API falla, guardas localmente en localStorage y reintentas luego. El `catch` define la estrategia de recuperacion.

## Errores comunes

- `try/catch` fuera de una funcion `async` no captura errores de Promises. Debe estar dentro de la funcion `async` donde se hace `await`.
- Olvidar `return` dentro de bloques `try/catch` rompe el flujo de datos: los consumidores reciben `undefined`.
- Silenciar errores con `catch(err => {})` vacio. Al menos registralos para depuracion.

## Recursos
- [MDN - try...catch](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/try...catch)
- [MDN - Promise.prototype.catch()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch)
- [JavaScript.info - Error handling con promesas](https://javascript.info/promise-error-handling)
