---
title: "Destructuring"
categoria: JavaScript
subcategoria: Objetos-y-Arrays
nivel: intermedio
fecha: 2026-06-03
tags: [destructuring, desestructuracion, arrays, objetos, ES6]
---

# Destructuring

## ¿Qué es?

El destructuring (desestructuracion), introducido en ES6, es una sintaxis que permite extraer valores de arrays u objetos y asignarlos a variables de forma declarativa y concisa. En lugar de acceder a cada propiedad una por una, se "desempaqueta" la estructura en variables con nombre.

El destructuring de objetos usa llaves `{}` y extrae por nombre de propiedad. Soporta alias (`propiedad: nuevoNombre`), valores por defecto (`propiedad = valorDefault`) y patrones anidados. El destructuring de arrays usa corchetes `[]` y extrae por posicion; tambien soporta omitir elementos (dejando huecos) y agrupar el resto con el operador rest (`...rest`).

El destructuring brilla en parametros de funciones, donde permite recibir solo las propiedades necesarias de un objeto de opciones, y en la importacion de modulos cuando solo necesitas exports especificos. Tambien hace posible intercambiar variables sin variable temporal: `[a, b] = [b, a]`.

## Sintaxis

```javascript
// Destructuring de objetos
const usuario = { nombre: "Mario", edad: 30, ciudad: "Madrid" };
const { nombre, edad, pais = "España" } = usuario;
console.log(nombre); // "Mario"
console.log(pais);   // "España" (valor por defecto)

// Alias
const { nombre: userName, edad: age } = usuario;
console.log(userName, age); // "Mario" 30

// Destructuring anidado
const empresa = { 
    nombre: "Acme", 
    direccion: { calle: "Gran Via", numero: 42 } 
};
const { direccion: { calle } } = empresa;
console.log(calle); // "Gran Via"

// Destructuring de arrays
const colores = ["rojo", "verde", "azul", "amarillo"];
const [primero, , tercero] = colores;
console.log(primero, tercero); // "rojo" "azul"

// Rest en arrays
const [cabeza, ...resto] = colores;
console.log(resto); // ["verde", "azul", "amarillo"]

// Destructuring en parametros
function pintar({ color, tamaño = "normal" }) {
    console.log(`Pintando en ${color}, tamaño ${tamaño}`);
}
pintar({ color: "rojo" }); // "Pintando en rojo, tamaño normal"
```

## Ejemplo práctico

Al consumir una API REST, extraes solo los campos que necesitas: `const { data: { user: { name, email } } } = response;`. En React, destructuring de props hace el codigo mucho mas legible que `props.nombre`, `props.edad`.

## Errores comunes

- Intentar destructuring de `null` o `undefined` lanza `TypeError`. Siempre asegura que el valor existe o usa valores por defecto.
- En arrays, olvidar las comas para omitir elementos: `const [, segundo] = arr;` — la primera coma omite el indice 0.
- En objetos, al usar destructuring sin declaracion (reasignacion), se necesita parentesis: `({ nombre, edad } = usuario);` porque `{}` al inicio se interpreta como bloque.

## Recursos
- [MDN - Destructuring assignment](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [JavaScript.info - Destructuring](https://javascript.info/destructuring-assignment)
