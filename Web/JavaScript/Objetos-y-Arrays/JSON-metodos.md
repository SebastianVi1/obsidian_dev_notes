---
title: "JSON: Metodos stringify y parse"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: basico
fecha: 2026-06-03
tags: [JSON, stringify, parse, serializacion, intercambio-datos]
---

# JSON: Metodos stringify y parse

## ¿Qué es?

JSON (JavaScript Object Notation) es un formato ligero de intercambio de datos, derivado de la sintaxis de objetos de JavaScript pero independiente del lenguaje. JavaScript provee el objeto global `JSON` con dos metodos fundamentales: `JSON.stringify()` convierte un valor JavaScript a una cadena JSON; `JSON.parse()` convierte una cadena JSON a un valor JavaScript.

`JSON.stringify` acepta un segundo argumento opcional llamado `replacer`: puede ser un array de claves a incluir (filtro de lista blanca) o una funcion de transformacion que recibe clave y valor. Un tercer argumento `space` controla la indentacion para legibilidad. Los valores `undefined`, `Function` y `Symbol` se omiten en la serializacion (o se convierten a `null` en arrays).

`JSON.parse` acepta un segundo argumento `reviver`, una funcion que transforma cada valor durante el parseo. Esto permite reconstruir objetos mas ricos desde JSON: por ejemplo, convertir strings ISO a objetos `Date` o restaurar referencias circulares.

## Sintaxis

```javascript
// stringify basico
const usuario = {
    nombre: "Sofia",
    edad: 29,
    activo: true,
    hobbies: ["lectura", "música"],
    password: "secreto"
};

const jsonStr = JSON.stringify(usuario);
console.log(jsonStr);
// '{"nombre":"Sofia","edad":29,"activo":true,"hobbies":["lectura","música"],"password":"secreto"}'

// stringify con replacer (lista blanca)
const seguro = JSON.stringify(usuario, ["nombre", "edad", "activo"]);
console.log(seguro);
// '{"nombre":"Sofia","edad":29,"activo":true}'

// stringify con replacer (funcion)
const ofuscado = JSON.stringify(usuario, (key, value) => {
    return key === "password" ? "****" : value;
});

// stringify con indentacion
const bonito = JSON.stringify(usuario, null, 2);

// parse basico
const objeto = JSON.parse(jsonStr);
console.log(objeto.nombre); // "Sofia"

// parse con reviver (convertir fechas)
const datosAPI = '{"nombre":"Evento","fecha":"2026-06-03T10:00:00.000Z"}';
const evento = JSON.parse(datosAPI, (key, value) => {
    return key === "fecha" ? new Date(value) : value;
});
console.log(evento.fecha instanceof Date); // true
console.log(evento.fecha.getFullYear());    // 2026
```

## Ejemplo práctico

Guardar configuracion de usuario en `localStorage`: `localStorage.setItem("config", JSON.stringify(config));` y recuperarla con `const config = JSON.parse(localStorage.getItem("config") || "{}");`. Al enviar datos a una API REST, `fetch("/api", { body: JSON.stringify(data) })`.

## Errores comunes

- Intentar serializar objetos con referencias circulares — `JSON.stringify` lanza `TypeError: Converting circular structure to JSON`.
- Asumir que `JSON.parse` manejara formatos invalidos. Usa siempre `try/catch` para atrapar `SyntaxError`.
- Olvidar que `JSON.stringify` por defecto omite `undefined`, `Function` y `Symbol`. Si necesitas preservarlos, usa un `replacer` personalizado.

## Recursos
- [MDN - JSON.stringify()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)
- [MDN - JSON.parse()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
- [JavaScript.info - JSON](https://javascript.info/json)
