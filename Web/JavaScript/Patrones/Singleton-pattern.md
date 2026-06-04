---
title: "Singleton Pattern"
categoria: JavaScript
subcategoria: Patrones
nivel: intermedio
fecha: 2026-06-03
tags: [singleton, patron-unicidad, instancia-unica, patron-creacional]
---

# Singleton Pattern

## ¿Qué es?

El Singleton Pattern (patron singleton) es un patron creacional que garantiza que una clase tenga una sola instancia y proporciona un punto de acceso global a ella. Es util cuando exactamente un objeto debe coordinar acciones en el sistema: configuracion global, pool de conexiones a base de datos, registro de logs, cache centralizada o gestor de estado.

En JavaScript puro, el patron se simplifica porque los modulos ES6 ya son singletons por naturaleza: la primera vez que se importa un modulo, este se evalua y su resultado se cachea; importaciones posteriores reciben la misma referencia. Para implementarlo manualmente, se puede usar un closure que almacene la instancia y retorne una funcion getter, o una clase con metodo estatico `getInstance()`.

Una alternativa moderna y mas simple es simplemente exportar una instancia desde un modulo: `export default new Servicio()`. Los criticos senalan que los singletons introducen estado global acoplado y dificultan el testing, por lo que debe usarse con moderacion. Para testing, se puede exponer un metodo `reset()` o usar inyeccion de dependencias en su lugar.

## Sintaxis

```javascript
// Singleton con clase
class Configuracion {
    static #instancia = null;

    constructor() {
        if (Configuracion.#instancia) {
            return Configuracion.#instancia;
        }
        this.config = {};
        this.cargado = false;
        Configuracion.#instancia = this;
    }

    static getInstance() {
        if (!Configuracion.#instancia) {
            Configuracion.#instancia = new Configuracion();
        }
        return Configuracion.#instancia;
    }

    cargar(datos) {
        this.config = { ...this.config, ...datos };
        this.cargado = true;
    }

    obtener(clave) {
        return this.config[clave];
    }
}

const config1 = new Configuracion();
const config2 = new Configuracion();
console.log(config1 === config2); // true

// Singleton con closure + IIFE
const Logger = (function() {
    let instancia;
    let logs = [];

    function crear() {
        return {
            info(msg)  { logs.push(`[INFO] ${msg}`); console.log(msg); },
            error(msg) { logs.push(`[ERROR] ${msg}`); console.error(msg); },
            obtenerLogs() { return [...logs]; },
            limpiar() { logs = []; }
        };
    }

    return {
        getInstance() {
            if (!instancia) instancia = crear();
            return instancia;
        }
    };
})();

const log1 = Logger.getInstance();
const log2 = Logger.getInstance();
log1.info("Mensaje");
console.log(log2.obtenerLogs()); // ["[INFO] Mensaje"]
console.log(log1 === log2);      // true

// Singleton via modulo ES6 (la forma mas simple)
// ──── database.js ────
let conexion = null;

function conectar(url) {
    if (conexion) return conexion;
    conexion = { url, conectado: true, queries: 0 };
    return conexion;
}

function getConexion() { return conexion; }

export { conectar, getConexion };
// Cada modulo que importe database.js comparte la misma variable conexion
```

## Ejemplo práctico

Un servicio de analytics que debe existir una sola vez en toda la aplicacion. El singleton garantiza que todas las secciones de la app reporten al mismo tracker sin inicializarlo multiples veces, evitando eventos duplicados.

## Errores comunes

- Singleton mutable compartido entre tests: un test modifica el estado y contamina al siguiente. Expon un metodo `reset()` para tests o usa inyeccion de dependencias.
- Crear singleton para todo por comodidad. Si no necesitas garantizar una sola instancia, exportar un objeto plano o usar modulos normales es suficiente.
- Asumir que `new Clase()` con el truco del constructor solo funciona con `new`. Si alguien llama `Clase()` sin `new`, crea una instancia nueva saltando el chequeo.

## Recursos
- [MDN - Classes](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Classes)
- [JavaScript.info - Static properties and methods](https://javascript.info/static-properties-methods)
