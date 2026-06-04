---
title: "Restricciones en Genéricos"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, genericos, extends, keyof, restricciones]
---

# Restricciones en Genéricos

## ¿Qué es?

Las restricciones en genéricos (`extends`) limitan qué tipos pueden usarse como argumento de tipo, permitiendo acceder a propiedades y métodos específicos dentro de la función o clase genérica. Sin restricciones, `T` podría ser cualquier tipo y no podrías hacer nada con él salvo pasarlo como valor opaco.

La palabra clave `keyof` es complementaria a `extends` y produce una unión de todas las claves (propiedades) de un tipo dado. Combinada con restricciones, permite expresar relaciones entre tipos: `K extends keyof T` significa que `K` solo puede ser una de las propiedades válidas de `T`. Esto es la base de funciones seguras como `getProperty(obj, key)` y de tipos utilitarios como `Pick<T, K>`.

Las restricciones también pueden usar el propio parámetro de tipo como fuente: `T extends U` exige que `T` sea un subtipo de `U`. Esto es útil para funciones que comparan o combinan tipos relacionados, como al implementar herencia genérica o al asegurar que dos colecciones contienen tipos compatibles.

## Sintaxis

```typescript
// Restricción básica — T debe tener propiedad 'length'
function longitud<T extends { length: number }>(valor: T): number {
  return valor.length;
}

longitud("hola");          // OK, string tiene length
longitud([1, 2, 3]);       // OK, array tiene length
// longitud(123);           // Error: number no tiene length

// keyof — obtener claves de un tipo
interface Persona {
  nombre: string;
  edad: number;
  email: string;
}

type ClavesPersona = keyof Persona; // "nombre" | "edad" | "email"

// Restricción con keyof — acceso seguro a propiedades
function obtenerPropiedad<T, K extends keyof T>(obj: T, clave: K): T[K] {
  return obj[clave];
}

const persona: Persona = { nombre: "Ana", edad: 30, email: "ana@test.com" };
const nombre = obtenerPropiedad(persona, "nombre"); // string
// obtenerPropiedad(persona, "direccion"); // Error: "direccion" no es clave de Persona
```

## Ejemplo práctico

```typescript
// Sistema de validación con restricciones genéricas
type Validadores<T> = {
  [K in keyof T]?: (valor: T[K]) => string | null;
};

function crearValidador<T extends Record<string, unknown>>(
  esquema: Validadores<T>
) {
  return function validar(datos: T): Partial<Record<keyof T, string>> {
    const errores: Partial<Record<keyof T, string>> = {};

    for (const campo in esquema) {
      const validador = esquema[campo];
      if (validador) {
        const error = validador(datos[campo]);
        if (error) {
          errores[campo] = error;
        }
      }
    }

    return errores;
  };
}

interface FormularioRegistro {
  nombre: string;
  edad: number;
  email: string;
}

const validarRegistro = crearValidador<FormularioRegistro>({
  nombre: (v) => v.length < 2 ? "Nombre muy corto" : null,
  edad: (v) => v < 18 ? "Debes ser mayor de edad" : null,
  email: (v) => v.includes("@") ? null : "Email inválido",
});

const errores = validarRegistro({ nombre: "A", edad: 16, email: "invalido" });
// { nombre: "Nombre muy corto", edad: "Debes ser mayor de edad", email: "Email inválido" }
```

## Errores comunes (si aplica)

- **Usar `keyof` en tipos primitivos**: `keyof string` produce todas las propiedades del prototipo de String. Esto rara vez es lo que quieres; usa `string` directamente.
- **Restricción circular**: `T extends Something<T>` puede causar recursión infinita en el compilador si no tiene caso base. Añade límites o usa tipos condicionales con cuidado.
- **Olvidar que `extends` en genéricos no es herencia de clases**: `T extends U` significa "T es asignable a U", no que T herede de U en el sentido de POO. Un literal `"hola"` extiende `string`.

## Recursos
- [TypeScript Handbook - Generic Constraints](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-constraints)
- [TypeScript Handbook - keyof Type Operator](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html)
