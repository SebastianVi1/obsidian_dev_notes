---
title: "Control de Flujo: if-else y switch"
categoria: JavaScript
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [control-flujo, if, else, switch, condicionales]
---

# Control de Flujo: if-else y switch

## ¿Qué es?

Las estructuras de control de flujo permiten que el programa tome decisiones y ejecute diferentes bloques de codigo segun condiciones. La mas fundamental es `if`, que evalua una expresion booleana: si es `true`, ejecuta el bloque asociado. Se puede extender con `else if` para condiciones multiples y `else` como caso por defecto.

Para escenarios donde se compara una misma variable contra multiples valores concretos, `switch` ofrece una sintaxis mas limpia que multiples `if-else if`. Evaluando una expresion una sola vez, compara el resultado con cada `case` usando comparacion estricta (`===`). La palabra `break` evita la "caida" (fall-through) al siguiente caso, y `default` actua como el `else` final.

## Sintaxis

```javascript
// if / else if / else
let hora = 14;

if (hora < 12) {
    console.log("Buenos dias");
} else if (hora < 19) {
    console.log("Buenas tardes");
} else {
    console.log("Buenas noches");
}

// switch
let fruta = "manzana";

switch (fruta) {
    case "banana":
        console.log("Amarillo");
        break;
    case "manzana":
        console.log("Rojo o verde");
        break;
    case "naranja":
        console.log("Naranja");
        break;
    default:
        console.log("Color desconocido");
}
```

## Ejemplo práctico

Un sistema de semaforo: dependiendo del color (`"rojo"`, `"amarillo"`, `"verde"`), ejecutas una accion distinta. `switch` es ideal porque comparas un solo valor contra varios literales. Para rangos (ej. calificaciones: A >= 90, B >= 80) usa `if-else if`.

## Errores comunes

- Olvidar `break` en `switch` provoca fall-through: el codigo sigue ejecutando todos los casos siguientes hasta encontrar un `break` o el final del bloque.
- No incluir `default` puede dejar casos no contemplados sin manejo.
- Usar `=` (asignacion) en lugar de `===` (comparacion) en la condicion del `if`.

## Recursos
- [MDN - if...else](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/if...else)
- [MDN - switch](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/switch)
- [JavaScript.info - Condicionales](https://javascript.info/ifelse)
