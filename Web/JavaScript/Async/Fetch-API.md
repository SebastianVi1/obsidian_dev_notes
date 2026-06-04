---
title: "Fetch API"
categoria: JavaScript
subcategoria: Async
nivel: intermedio
fecha: 2026-06-03
tags: [fetch, API, HTTP, headers, response, peticiones]
---

# Fetch API

## ¿Qué es?

La Fetch API es la interfaz moderna para realizar peticiones HTTP desde JavaScript, reemplazando al antiguo `XMLHttpRequest`. Provee el metodo global `fetch()` que toma una URL y un objeto opcional de configuracion, y retorna una Promise que se resuelve en un objeto `Response` — incluso si el servidor responde con un status de error HTTP (como 404 o 500).

`fetch()` no rechaza la promesa ante errores HTTP, solo ante fallos de red. Para detectar errores HTTP, debes verificar `response.ok` (status 200-299) o `response.status` manualmente. Esto sorprende a quienes vienen de axios u otras librerias que si rechazan ante codigos de error.

El objeto `Response` expone metodos para leer el cuerpo: `.json()` (parsear JSON), `.text()` (texto plano), `.blob()` (datos binarios), `.formData()` y `.arrayBuffer()`. Estas funciones tambien retornan promesas. Ademas, permite inspeccionar headers (`response.headers`), status, URL final y si hubo redireccion (`response.redirected`).

## Sintaxis

```javascript
// GET basico
fetch("https://jsonplaceholder.typicode.com/posts/1")
    .then(response => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json();
    })
    .then(data => console.log(data))
    .catch(err => console.error("Error de red o parseo:", err));

// POST con headers y body
const nuevoPost = {
    title: "Mi post",
    body: "Contenido del post",
    userId: 1
};

fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer token123"
    },
    body: JSON.stringify(nuevoPost)
})
    .then(res => res.json())
    .then(data => console.log("Creado con ID:", data.id));

// Con async/await
async function obtenerPosts() {
    try {
        const res = await fetch("/api/posts");
        if (!res.ok) throw new Error(`Error: ${res.status}`);
        const posts = await res.json();
        return posts;
    } catch (err) {
        console.error("Fetch fallo:", err);
        return []; // fallback
    }
}

// Abortar peticion con AbortController
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);

fetch("/api/datos-lentos", { signal: controller.signal })
    .then(res => res.json())
    .then(data => console.log(data))
    .catch(err => {
        if (err.name === "AbortError") console.log("Peticion abortada por timeout");
    });
```

## Ejemplo práctico

Subir una imagen con `FormData`: `const formData = new FormData(); formData.append("imagen", fileInput.files[0]); fetch("/upload", { method: "POST", body: formData });`

## Errores comunes

- Asumir que `fetch` rechaza ante 404 o 500. Revisa siempre `response.ok` o `response.status`.
- Olvidar llamar a `.json()` (o el metodo de cuerpo correspondiente) — `response` no es el cuerpo, es el objeto de respuesta.
- No manejar `AbortError` al usar `AbortController` para timeouts.

## Recursos
- [MDN - Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API)
- [MDN - Usando Fetch](https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch)
- [JavaScript.info - Fetch](https://javascript.info/fetch)
