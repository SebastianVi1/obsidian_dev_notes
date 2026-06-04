---
title: "Any, Unknown, Null y Undefined"
categoria: TypeScript
subcategoria: Tipos-basicos
nivel: basico
fecha: 2026-06-03
tags: [typescript, any, unknown, null, undefined, seguridad]
---

# Any, Unknown, Null y Undefined

## ¿Qué es?

`any` es un tipo especial que desactiva completamente la verificación de tipos para una variable. Cualquier valor puede asignarse a `any`, y `any` puede asignarse a cualquier otro tipo sin generar errores. Es un mecanismo de escape del sistema de tipos que debe usarse con moderación, típicamente durante migraciones de JavaScript a TypeScript o al interactuar con APIs dinámicas.

`unknown` es la alternativa segura a `any`, introducida en TypeScript 3.0. Representa un valor cuyo tipo es desconocido en tiempo de compilación. A diferencia de `any`, no puedes realizar operaciones directamente sobre un valor `unknown` sin antes verificar o acotar su tipo mediante type narrowing. Esto obliga a validar los datos antes de usarlos.

`null` y `undefined` son tipos que representan la ausencia de valor. Por defecto (con `strictNullChecks` activado), `null` y `undefined` no son asignables a otros tipos, lo que previene los clásicos errores "cannot read property of null". Sin strictNullChecks, ambos son subtipos de todos los demás tipos, un comportamiento más permisivo similar a JavaScript puro.

## Sintaxis

```typescript
// any — sin restricciones (evitar en lo posible)
let dinamico: any = 42;
dinamico = "texto";        // OK
dinamico.metodo();          // OK en compilación, error en runtime
const num: number = dinamico; // OK — any se asigna a cualquier tipo

// unknown — seguro, requiere validación
let desconocido: unknown = "hola";
// desconocido.toUpperCase(); // Error: 'unknown' no tiene 'toUpperCase'
if (typeof desconocido === "string") {
  console.log(desconocido.toUpperCase()); // OK dentro del narrowing
}

// null y undefined con strictNullChecks
let nombre: string | null = null;    // Permitido explícitamente
let edad: number | undefined = undefined;
// let x: string = null;  // Error con strictNullChecks activado
```

## Ejemplo práctico

```typescript
// Parseo seguro de JSON desde una API externa
async function obtenerUsuario(id: string): Promise<{ nombre: string; email: string }> {
  const respuesta: unknown = await fetch(`/api/usuarios/${id}`).then(r => r.json());

  // Validamos la estructura antes de usarla
  if (
    typeof respuesta === "object" &&
    respuesta !== null &&
    "nombre" in respuesta &&
    "email" in respuesta &&
    typeof (respuesta as Record<string, unknown>).nombre === "string" &&
    typeof (respuesta as Record<string, unknown>).email === "string"
  ) {
    return {
      nombre: (respuesta as Record<string, string>).nombre,
      email: (respuesta as Record<string, string>).email,
    };
  }

  throw new Error("Respuesta de API con formato inesperado");
}
```

## Errores comunes (si aplica)

- **Abusar de `any`**: Cada `any` elimina la seguridad de tipos. Prefiere `unknown` y valida el tipo antes de usar el valor.
- **No verificar `null` con strictNullChecks**: Acceder a propiedades de un valor que puede ser `null` causa errores. Usa optional chaining (`?.`) o narrowing condicional.
- **Asumir que `unknown` es igual a `any`**: `unknown` requiere type narrowing explícito; `any` no. Usa `unknown` para datos externos.

## Recursos
- [TypeScript Handbook - any](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)
- [TypeScript Handbook - unknown](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown)
- [TypeScript Handbook - Null and Undefined](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#null-and-undefined)
