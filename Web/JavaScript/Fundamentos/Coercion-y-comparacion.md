---
title: "Coercion y Comparacion"
categoria: JavaScript
subcategoria: Fundamentos
nivel: intermedio
fecha: 2026-06-03
tags: [coercion, comparacion, igualdad-estricta, type-coercion, truthy, falsy]
---

# Coercion y Comparacion

## ¿Qué es?

La coerción (type coercion) es la conversion automatica o explicita de un valor de un tipo a otro. JavaScript realiza coercion implicita en operaciones con tipos mezclados, como al usar `+` con un string y un numero, o al evaluar condiciones en `if`. Esto hace que entender las reglas de coercion sea esencial para evitar bugs.

La comparacion con `==` (igualdad abstracta) aplica coercion antes de comparar, mientras que `===` (igualdad estricta) compara sin convertir tipos. La regla general es: usa siempre `===` y `!==` a menos que tengas una razon muy especifica para usar `==`. Los valores "falsy" en JavaScript son: `false`, `0`, `""`, `null`, `undefined`, `NaN`. Todo lo demas es "truthy".

La coercion explicita se logra con constructores `String()`, `Number()`, `Boolean()` o con operadores como `+` unario para convertir a numero.

## Sintaxis

```javascript
// Coercion implicita
console.log("5" + 3);        // "53" (string concatenation)
console.log("5" - 3);        // 2    (conversion a numero)
console.log("5" == 5);       // true (coercion + comparacion)
console.log("5" === 5);      // false (sin coercion)

// Valores falsy
if (0) {}        // no ejecuta
if ("") {}       // no ejecuta
if (null) {}     // no ejecuta
if ("0") {}      // SI ejecuta (string no vacio es truthy)

// Coercion explicita
Number("42");         // 42
String(42);           // "42"
Boolean(1);           // true
+"99";                // 99 (unario +)
!!"texto";            // true (doble negacion)
```

## Ejemplo práctico

Al recibir datos de un formulario HTML, todos los valores son strings. Para sumar dos campos numericos debes convertirlos explicitamente: `Number(form.a.value) + Number(form.b.value)`. Usar `+` directamente concatenaria los strings.

## Errores comunes

- Asumir que `==` es mas "flexible" o "seguro". La tabla de igualdad abstracta tiene comportamientos sorprendentes (`[] == ![]` es `true`). Siempre prefiere `===`.
- Creer que `0` y `""` y `null` son lo mismo. No lo son; `null == undefined` es `true`, pero `null === undefined` es `false`.
- Olvidar que `NaN` no es igual a nada, ni a si mismo: `NaN === NaN` es `false`. Usa `Number.isNaN()` para verificarlo.

## Recursos
- [MDN - Igualdad y similitud](https://developer.mozilla.org/es/docs/Web/JavaScript/Equality_comparisons_and_sameness)
- [JavaScript.info - Conversiones de tipos](https://javascript.info/type-conversions)
