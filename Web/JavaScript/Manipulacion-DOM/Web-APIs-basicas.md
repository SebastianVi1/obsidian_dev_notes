---
title: "Web APIs Basicas"
categoria: JavaScript
subcategoria: Manipulacion-DOM
nivel: intermedio
fecha: 2026-06-03
tags: [Web-API, localStorage, sessionStorage, geolocation, navigator, history]
---

# Web APIs Basicas

## ¿Qué es?

Los navegadores modernos exponen decenas de APIs que permiten a JavaScript interactuar con funcionalidades mas alla del DOM. Entre las mas utiles estan Web Storage (`localStorage` y `sessionStorage`), Geolocation API, History API, Notifications API y la Clipboard API.

**Web Storage** ofrece dos mecanismos clave-valor: `localStorage` persiste datos entre sesiones (sin fecha de expiracion), mientras `sessionStorage` los mantiene solo durante la sesion de la pestana (se pierde al cerrar). Ambos almacenan solo strings (serializa con `JSON.stringify`/`parse`), tienen un limite de ~5MB, y son sincronos (no aptos para grandes volumenes).

**Geolocation API** (`navigator.geolocation`) permite obtener la ubicacion del usuario con su permiso. `getCurrentPosition()` obtiene una sola vez; `watchPosition()` monitorea cambios. Ambos reciben callbacks de exito y error. La precision depende del dispositivo (GPS, WiFi, IP).

**History API** (`window.history`) permite manipular el historial del navegador sin recargar: `pushState()` y `replaceState()` para SPAs, `back()`, `forward()`, `go()`. El evento `popstate` detecta navegacion hacia atras/adelante.

## Sintaxis

```javascript
// ====== LOCAL STORAGE ======
// Guardar
localStorage.setItem("tema", "oscuro");
localStorage.setItem("config", JSON.stringify({ fontSize: 16, idioma: "es" }));
// Leer
const tema = localStorage.getItem("tema"); // "oscuro"
const config = JSON.parse(localStorage.getItem("config") || "{}");
// Eliminar
localStorage.removeItem("tema");
localStorage.clear(); // elimina todo

// ====== SESSION STORAGE ======
sessionStorage.setItem("token", "abc123xyz");
// Se pierde al cerrar la pestana

// ====== GEOLOCATION ======
if ("geolocation" in navigator) {
    navigator.geolocation.getCurrentPosition(
        (position) => {
            const { latitude, longitude } = position.coords;
            console.log(`Lat: ${latitude}, Lon: ${longitude}`);
            console.log(`Precision: ${position.coords.accuracy}m`);
        },
        (error) => {
            switch (error.code) {
                case error.PERMISSION_DENIED: console.log("Permiso denegado"); break;
                case error.POSITION_UNAVAILABLE: console.log("No disponible"); break;
                case error.TIMEOUT: console.log("Timeout"); break;
            }
        },
        { enableHighAccuracy: true, timeout: 10000, maximumAge: 60000 }
    );

    // Monitorear cambios
    const watchId = navigator.geolocation.watchPosition(
        (pos) => console.log("Nueva pos:", pos.coords),
        (err) => console.error(err)
    );
    // navigator.geolocation.clearWatch(watchId);
}

// ====== HISTORY API (SPA) ======
// Navegar sin recargar
history.pushState({ pagina: "perfil" }, "", "/perfil");
// Reemplazar entrada actual
history.replaceState({ pagina: "login" }, "", "/login");

// Escuchar navegacion (botones atras/adelante)
window.addEventListener("popstate", (event) => {
    console.log("popstate - state:", event.state);
    cargarPagina(location.pathname);
});
```

## Ejemplo práctico

SPA con rutas: al hacer click en enlaces internos, usar `pushState` y cargar contenido via `fetch`. El evento `popstate` maneja los botones de navegacion. `localStorage` guarda preferencias del usuario (tema oscuro, idioma) y token de sesion.

## Errores comunes

- `localStorage` solo guarda strings. Guardar un objeto sin `JSON.stringify` guarda `"[object Object]"`.
- `localStorage` lanza `QuotaExceededError` si se excede el limite (~5MB). Usa `try/catch`.
- `getCurrentPosition` no funciona sin HTTPS (excepto en localhost). Siempre verifica disponibilidad y maneja errores de permiso.
- No uses `localStorage` para datos sensibles (tokens, passwords) por su falta de cifrado y susceptibilidad a XSS.

## Recursos
- [MDN - Web Storage API](https://developer.mozilla.org/es/docs/Web/API/Web_Storage_API)
- [MDN - Geolocation API](https://developer.mozilla.org/es/docs/Web/API/Geolocation_API)
- [MDN - History API](https://developer.mozilla.org/es/docs/Web/API/History_API)
- [JavaScript.info - LocalStorage](https://javascript.info/localstorage)
