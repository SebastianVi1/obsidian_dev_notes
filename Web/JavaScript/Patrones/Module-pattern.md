---
title: "Module Pattern"
categoria: JavaScript
subcategoria: Patrones
nivel: intermedio
fecha: 2026-06-03
tags: [module-pattern, IIFE, ES-modules, encapsulacion, export, import]
---

# Module Pattern

## ¿Qué es?

El Module Pattern (patron modulo) es una estrategia de encapsulacion que permite crear codigo con API publica y estado privado en JavaScript. Antes de ES6, se implementaba mediante IIFE (Immediately Invoked Function Expression) que retorna un objeto con los metodos y propiedades publicas, mientras que las variables y funciones dentro del scope de la IIFE permanecen privadas.

Con ES6, los modulos nativos (`import`/`export`) proporcionan encapsulacion a nivel de archivo: todo lo declarado en un modulo es privado por defecto a menos que se exporte explicitamente. Los modulos ES6 son de carga estatica (no pueden importarse condicionalmente en tiempo de ejecucion con `import`, pero si con `import()` dinamico) y ofrecen live bindings (el importador ve actualizaciones de valores exportados).

El patron modulo sigue siendo relevante para entender como funcionaba la encapsulacion antes de ES6 y en escenarios donde los modulos nativos no estan disponibles. El Revealing Module Pattern es una variante popular que retorna explicitamente las referencias a los metodos publicos, haciendo mas claro que esta expuesto al exterior.

## Sintaxis

```javascript
// Module Pattern clasico con IIFE
const Calculadora = (function() {
    // Variables y funciones privadas
    let _resultado = 0;
    const _validar = (n) => typeof n === "number" && !isNaN(n);

    function _formatear(valor) {
        return Number(valor.toFixed(2));
    }

    // API publica
    return {
        sumar(n) {
            if (!_validar(n)) throw new Error("Numero invalido");
            _resultado += n;
            return this.obtenerResultado();
        },
        restar(n) {
            if (!_validar(n)) throw new Error("Numero invalido");
            _resultado -= n;
            return this.obtenerResultado();
        },
        obtenerResultado() {
            return _formatear(_resultado);
        },
        reiniciar() {
            _resultado = 0;
        }
    };
})();

console.log(Calculadora.sumar(5));  // 5
console.log(Calculadora.sumar(3));  // 8
console.log(Calculadora.restar(2)); // 6
// Calculadora._resultado = undefined (privado)

// ES Modules
// ──── modulo.js ────
const PI = 3.1416; // No exportado = privado
export function areaCirculo(radio) { return PI * radio ** 2; }
export const nombre = "MateModulo";
export default class Matematica { /* ... */ }

// ──── app.js ────
import Mate, { areaCirculo, nombre } from "./modulo.js";
import * as MateModulo from "./modulo.js";
console.log(areaCirculo(5));       // 78.54
console.log(MateModulo.nombre);    // "MateModulo"

// Import dinamico (retorna promesa)
async function cargarModulo() {
    const { areaCirculo } = await import("./modulo.js");
    return areaCirculo(10);
}
```

## Ejemplo práctico

Un modulo `Auth` que encapsula token, metodos `login`, `logout`, `isAuthenticated`. Solo expone los metodos necesarios; el token nunca es accesible directamente desde fuera. Con ES modules, simplemente no exportas la variable `token`.

## Errores comunes

- En IIFE, olvidar los parentesis de ejecucion `()`. La IIFE debe ser `(function(){}())` o `(function(){})()` pero nunca `function(){}()`.
- Intentar usar `import` condicional con la sintaxis estatica: `if (cond) import ...` es invalido. Usa `import()` dinamico.
- En modulos ES6, usar variables exportadas como reemplazo de estado global mutable. Si varios modulos importan la misma variable, comparten el binding.

## Recursos
- [MDN - Modulos JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Modules)
- [MDN - IIFE](https://developer.mozilla.org/es/docs/Glossary/IIFE)
- [JavaScript.info - Modulos](https://javascript.info/modules-intro)
