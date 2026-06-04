---
title: "Parametros y Valores por Defecto"
categoria: JavaScript
subcategoria: Funciones
nivel: basico
fecha: 2026-06-03
tags: [parametros, default-params, rest-params, spread, ES6]
---

# Parametros y Valores por Defecto

## ¿Qué es?

Los parametros por defecto (ES6) permiten asignar un valor a un parametro cuando no se proporciona argumento o se pasa `undefined`. Se definen con `parametro = valorDefault` en la firma de la funcion. Esto reemplaza el antiguo patron `param = param || valorDefault`, que fallaba con valores falsy como `0` o `""`.

El operador rest (`...`) en la firma de una funcion agrupa un numero indefinido de argumentos en un array. Se escribe como `function(...args)`. Debe ser el ultimo parametro y es preferible al uso del pseudo-array `arguments` (que no es un array real y no tiene metodos como `map` o `filter`).

Los parametros por defecto se evaluan en cada invocacion, no en la definicion, y pueden usar parametros previos como parte de su expresion (`(a, b = a * 2)`). Esto permite patrones flexibles como configuracion parcial o parametros calculados.

## Sintaxis

```javascript
// Parametros por defecto
function saludar(nombre = "Invitado", saludo = "Hola") {
    return `${saludo}, ${nombre}!`;
}
console.log(saludar());              // "Hola, Invitado!"
console.log(saludar("Ana"));         // "Hola, Ana!"
console.log(saludar("Ana", "Buenas")); // "Buenas, Ana!"

// Defecto usando parametro previo
function areaRectangulo(base, altura = base) {
    return base * altura; // si solo se da base, se asume cuadrado
}

// Rest parameters
function sumar(...numeros) {
    return numeros.reduce((total, n) => total + n, 0);
}
console.log(sumar(1, 2, 3, 4)); // 10

// Combinacion
function registrar(usuario, ...roles) {
    console.log(`${usuario} tiene roles: ${roles.join(", ")}`);
}
registrar("sebas", "admin", "editor", "viewer");
```

## Ejemplo práctico

Una funcion `configurarGrafico(titulo, ancho = 600, alto = 400, ...datasets)` permite crear un grafico con dimensiones por defecto pero flexibles, y aceptar cualquier cantidad de conjuntos de datos. Es mas expresivo que un objeto de opciones en casos simples.

## Errores comunes

- Pasar `null` no dispara el valor por defecto (solo `undefined` lo hace). Si quieres que `null` use el default, haz la comprobacion manualmente.
- Colocar el parametro rest en medio de la firma: `function(a, ...rest, b)` es invalido. `...rest` debe ser el ultimo.
- Usar `arguments` en lugar de rest params en funciones flecha: `arguments` no existe en arrow functions.

## Recursos
- [MDN - Parametros por defecto](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Default_parameters)
- [MDN - Parametros rest](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/rest_parameters)
- [JavaScript.info - Parametros](https://javascript.info/function-basics#default-values)
