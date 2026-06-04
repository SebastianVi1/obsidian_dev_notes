---
title: "Revealing Module Pattern"
categoria: JavaScript
subcategoria: Patrones
nivel: intermedio
fecha: 2026-06-03
tags: [revealing-module, IIFE, encapsulacion, patron, revelacion]
---

# Revealing Module Pattern

## ¿Qué es?

El Revealing Module Pattern (patron de modulo revelador) es una evolucion del Module Pattern clasico. Mientras que el Module Pattern puede mezclar definiciones de funciones con la exposicion publica, el Revealing Module Pattern define todas las funciones y variables al mismo nivel y luego, al final, retorna explicitamente un objeto que referencia solo lo que debe ser publico.

Esto mejora la legibilidad porque toda la API publica esta en un solo lugar (el `return` al final), y facilita ver que funciones son privadas (no aparecen en el `return`) versus publicas. Es como una tabla de contenidos que "revela" al exterior lo que debe ser accesible.

El patron sigue basandose en closures para la encapsulacion y sigue siendo util donde los modulos ES6 no estan disponibles, o cuando se necesita una encapsulacion mas granular que la del archivo (ej. multiples "modulos" dentro de un mismo script, o en entornos legacy). Hoy en dia, los modulos ES6 son la opcion preferida, pero conocer el Revealing Module Pattern ayuda a leer y mantener codigo legacy.

## Sintaxis

```javascript
const GestorTareas = (function() {
    // ──── Datos privados ────
    const tareas = [];
    let contadorId = 1;

    // ──── Funciones privadas ────
    function _generarId() {
        return contadorId++;
    }

    function _buscarIndice(id) {
        return tareas.findIndex(t => t.id === id);
    }

    function _validarTexto(texto) {
        return texto && texto.trim().length > 0;
    }

    function _formatearFecha(fecha) {
        return new Intl.DateTimeFormat("es").format(fecha);
    }

    // ──── Funciones publicas ────
    function agregar(texto) {
        if (!_validarTexto(texto)) throw new Error("Texto requerido");
        const tarea = {
            id: _generarId(),
            texto: texto.trim(),
            completada: false,
            creada: new Date()
        };
        tareas.push(tarea);
        return tarea.id;
    }

    function completar(id) {
        const idx = _buscarIndice(id);
        if (idx === -1) throw new Error(`Tarea ${id} no encontrada`);
        tareas[idx].completada = true;
    }

    function obtenerTodas() {
        return tareas.map(t => ({
            ...t,
            creada: _formatearFecha(t.creada)
        }));
    }

    function pendientes() {
        return tareas.filter(t => !t.completada);
    }

    function eliminar(id) {
        const idx = _buscarIndice(id);
        if (idx === -1) return false;
        tareas.splice(idx, 1);
        return true;
    }

    function reiniciar() {
        tareas.length = 0;
        contadorId = 1;
    }

    // ──── Revelacion: solo lo necesario ────
    return {
        agregar,
        completar,
        obtenerTodas,
        pendientes,
        eliminar,
        reiniciar
    };
})();

// Uso
const id = GestorTareas.agregar("Comprar pan");
GestorTareas.agregar("Estudiar JavaScript");
GestorTareas.completar(id);
console.log(GestorTareas.pendientes().length); // 1
console.log(GestorTareas.obtenerTodas());
// GestorTareas._buscarIndice = undefined (privado)
// GestorTareas.tareas = undefined (privado)
```

## Ejemplo práctico

Un sistema de carrito de compras encapsulado donde metodos como `agregarProducto`, `eliminarProducto`, `calcularTotal` son publicos, pero la validacion de stock, el formateo de precios y la estructura interna de datos son privados. El `return` al final actua como documentacion de la API.

## Errores comunes

- Intentar acceder a metodos privados desde fuera (no expuestos en el `return`). Son inaccesibles; esa es la intencion del patron.
- Si un metodo publico referencia a otro metodo publico via `this`, puede romperse si se extrae la funcion (`const fn = modulo.metodo; fn();`). El Revealing Module Pattern evita esto usando referencias directas a las funciones locales.
- Modificar la API publica en runtime: `GestorTareas.eliminar = function() {}` funciona porque son referencias. Si quieres inmutabilidad, usa `Object.freeze()` sobre el objeto retornado.

## Recursos
- [MDN - IIFE](https://developer.mozilla.org/es/docs/Glossary/IIFE)
- [MDN - Closures](https://developer.mozilla.org/es/docs/Web/JavaScript/Closures)
- [JavaScript.info - Closures](https://javascript.info/closure)
