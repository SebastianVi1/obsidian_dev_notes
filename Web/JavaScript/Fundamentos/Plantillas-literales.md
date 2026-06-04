---
title: "Plantillas Literales"
categoria: JavaScript
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [template-strings, tagged-templates, string, ES6, interpolacion]
---

# Plantillas Literales

## ¿Qué es?

Las plantillas literales (template literals), introducidas en ES6, son una forma moderna de trabajar con strings en JavaScript. Se delimitan con backticks (`` ` ``) en lugar de comillas simples o dobles, y ofrecen tres ventajas principales: interpolacion de expresiones con `${}`, strings multilinea sin necesidad de `\n`, y la capacidad de usar funciones de etiquetado (tagged templates) para procesar la plantilla antes de generar el string final.

La interpolacion permite embeber cualquier expresion JavaScript dentro de un string, evaluandola y convirtiendo su resultado a texto automaticamente. Esto reemplaza la tediosa concatenacion con `+` y hace el codigo mucho mas legible.

Los tagged templates invocan una funcion con los segmentos literales y las expresiones como argumentos separados, permitiendo transformaciones como internacionalizacion, sanitizacion HTML, o creacion de DSLs (styled-components en React usa este patron).

## Sintaxis

```javascript
const nombre = "Carlos";
const edad = 25;

// Interpolacion
const saludo = `Hola, me llamo ${nombre} y tengo ${edad} años`;

// Multilinea
const html = `
  <div>
    <h1>${nombre}</h1>
    <p>Edad: ${edad}</p>
  </div>
`;

// Expresiones dentro de ${}
const mensaje = `El doble de tu edad es ${edad * 2}`;
const condicional = `Estado: ${edad >= 18 ? "Mayor" : "Menor"}`;

// Tagged template
function resaltar(strings, ...valores) {
    return strings.reduce((acc, str, i) =>
        `${acc}${str}<strong>${valores[i] || ""}</strong>`, "");
}
console.log(resaltar`Hola ${nombre}, tienes ${edad}`);
```

## Ejemplo práctico

Generar HTML dinamico para una lista de productos: `const html = productos.map(p => \`<li>${p.nombre} - $${p.precio}</li>\`).join("");`. Es mucho mas mantenible que concatenar con `+` y `\n`.

## Errores comunes

- Usar comillas incorrectas (`` ` `` vs `'` o `"`). Solo las backticks habilitan la interpolacion y multilinea.
- Intentar anidar template literals dentro de `${}`: es posible, pero puede volverse ilegible; considera extraer a una variable.
- Olvidar que los espacios y saltos de linea dentro de una plantilla literal se preservan tal cual en el string resultante.

## Recursos
- [MDN - Plantillas de texto](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Template_literals)
- [JavaScript.info - Strings](https://javascript.info/string)
