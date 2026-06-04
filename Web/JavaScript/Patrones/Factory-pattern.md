---
title: "Factory Pattern"
categoria: JavaScript
subcategoria: Patrones
nivel: intermedio
fecha: 2026-06-03
tags: [factory, patron-fabrica, creacion-objetos, factory-function]
---

# Factory Pattern

## ¿Qué es?

El Factory Pattern (patron fabrica) es un patron de diseno creacional que delega la creacion de objetos a una funcion especializada (la "fabrica"), en lugar de usar `new` directamente con una clase o constructor. La fabrica recibe parametros y retorna un objeto nuevo, potencialmente de diferentes tipos, segun las condiciones.

En JavaScript, las factory functions son funciones puras que retornan objetos. A diferencia de las clases y constructores, no requieren `new` (eliminando el riesgo de olvidarlo), pueden aprovechar closures para datos verdaderamente privados (sin necesidad de `#private` o `Symbol`), y permiten composicion flexible sobre herencia rigida.

El patron es especialmente util cuando la logica de creacion es compleja o cuando necesitas crear objetos de diferentes subtipos basados en condiciones. Tambien facilita el testing y la inyeccion de dependencias: la fabrica puede recibir dependencias y pasarlas a los objetos creados, aislando el codigo del entorno real.

## Sintaxis

```javascript
// Factory function basica
function crearUsuario(nombre, email, rol) {
    // Datos privados via closure
    let _id = Math.random().toString(36).substr(2, 9);
    let _fechaCreacion = new Date();

    return {
        nombre,
        email,
        rol,
        getId() { return _id; },
        getAntiguedad() {
            return Math.floor((new Date() - _fechaCreacion) / 86400000);
        },
        esAdmin() { return rol === "admin"; }
    };
}

const user1 = crearUsuario("Ana", "ana@mail.com", "user");
const user2 = crearUsuario("Admin", "admin@mail.com", "admin");
console.log(user1.getId());     // id privado, solo accesible via getter
console.log(user1.nombre);      // "Ana" (publico)
// user1._id es undefined (privado en el closure)
console.log(user2.esAdmin());   // true

// Factory con multiples tipos
function crearVehiculo(tipo, marca, modelo) {
    const base = {
        marca, modelo,
        encender() { return `${this.marca} ${this.modelo} encendido`; },
        obtenerInfo() { return `${this.marca} ${this.modelo}`; }
    };

    switch (tipo) {
        case "auto":
            return Object.assign(base, {
                tipo: "auto",
                acelerar() { return "Acelerando a 120km/h"; }
            });
        case "moto":
            return Object.assign(base, {
                tipo: "moto",
                acelerar() { return "Acelerando a 80km/h"; },
                hacerCaballito() { return "Haciendo caballito"; }
            });
        default:
            throw new Error(`Tipo de vehiculo desconocido: ${tipo}`);
    }
}

const auto = crearVehiculo("auto", "Toyota", "Corolla");
console.log(auto.acelerar());     // "Acelerando a 120km/h"
console.log(auto.hacerCaballito); // undefined (solo para moto)

const moto = crearVehiculo("moto", "Honda", "CBR");
console.log(moto.hacerCaballito()); // "Haciendo caballito"

// Factory con composicion (mixins)
const conTimestamp = () => ({ createdAt: new Date().toISOString() });
const conLogging = (nombre) => ({
    log(mensaje) { console.log(`[${nombre}] ${mensaje}`); }
});

function crearServicio(nombre) {
    return {
        nombre,
        ...conTimestamp(),
        ...conLogging(nombre)
    };
}
```

## Ejemplo práctico

Un sistema de notificaciones donde la fabrica `crearNotificacion(tipo, mensaje)` retorna objetos con diferentes metodos segun el tipo (email, SMS, push), pero todos comparten una interfaz comun (metodo `enviar()`).

## Errores comunes

- Crear una fabrica por cada objeto individual cuando una clase o constructor es mas simple y adecuado. Usa fabricas cuando necesites logica condicional o encapsulacion fuerte.
- Olvidar que cada objeto creado tiene su propia copia de los metodos (las factories no comparten metodos via prototipo como las clases). Para pocos objetos no importa; para miles, considera clases o Object.create.
- No documentar la interfaz publica de los objetos que retorna la fabrica, dificultando su uso.

## Recursos
- [MDN - Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions)
- [JavaScript.info - Constructor, operador new](https://javascript.info/constructor-new)
