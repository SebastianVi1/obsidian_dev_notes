---
title: "Literal Types"
categoria: TypeScript
subcategoria: Tipos-avanzados
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, literal-types, string-literals, numeric-literals, as-const]
---

# Literal Types

## ¿Qué es?

Los literal types permiten usar valores específicos como tipos. En lugar de tipar una variable como `string`, puedes tiparla como un string concreto: `"admin"` o `"usuario"`. Esto es extremadamente útil para modelar estados finitos, opciones de configuración, y crear APIs que rechacen valores inválidos en tiempo de compilación.

Existen tres categorías de literal types: string literals (`"rojo" | "verde"`), numeric literals (`1 | 2 | 3`), y boolean literals (`true | false`, aunque este último es esencialmente el tipo `boolean`). Cuando se combinan con union types, forman lo que se conoce como "union de literales", uno de los patrones más poderosos y usados en TypeScript.

Las `const assertions` (`as const`) llevan los literal types al siguiente nivel: transforman objetos y arrays enteros en versiones de solo lectura con los tipos más específicos posibles. Un array `as const` se convierte en una tupla readonly de literales, y un objeto `as const` tiene todas sus propiedades como readonly con sus tipos literales inferidos.

## Sintaxis

```typescript
// String literal types
type MetodoHTTP = "GET" | "POST" | "PUT" | "DELETE";
function peticion(url: string, metodo: MetodoHTTP): void {
  // Solo acepta los 4 métodos definidos
}

// Numeric literal types
type Dado = 1 | 2 | 3 | 4 | 5 | 6;
function tirarDado(): Dado {
  return Math.ceil(Math.random() * 6) as Dado;
}

// Boolean literal type (poco común, equivale a boolean)
type Verdadero = true;

// const assertion — todo se vuelve literal y readonly
const config = {
  entorno: "produccion",
  puerto: 443,
  features: ["auth", "cache"],
} as const;
// Tipo inferido:
// { readonly entorno: "produccion"; readonly puerto: 443;
//   readonly features: readonly ["auth", "cache"] }
```

## Ejemplo práctico

```typescript
// Sistema de permisos con string literal types
type Rol = "admin" | "editor" | "lector";
type Accion = "crear" | "leer" | "actualizar" | "eliminar";

const PERMISOS: Record<Rol, readonly Accion[]> = {
  admin:    ["crear", "leer", "actualizar", "eliminar"],
  editor:   ["crear", "leer", "actualizar"],
  lector:   ["leer"],
} as const; // as const preserva los literales en los arrays anidados

function puedeEjecutar(rol: Rol, accion: Accion): boolean {
  return PERMISOS[rol].includes(accion);
}

console.log(puedeEjecutar("lector", "eliminar")); // false
console.log(puedeEjecutar("admin", "crear"));      // true
// puedeEjecutar("supervisor", "crear"); // Error: "supervisor" no es Rol
```

## Errores comunes (si aplica)

- **Olvidar `as const` en objetos de configuración**: Sin `as const`, TypeScript infiere `string` en vez del literal. Las propiedades se vuelven mutables y menos precisas.
- **Usar literales con `let` en lugar de `const`**: `let x = "hola"` infiere `string`. Usa `const` o anotación explícita para obtener el literal.
- **Combinar union de literales con `string` sin querer**: `"a" | "b" | string` colapsa a simplemente `string`. Si quieres autocompletado con apertura a otros strings, usa `"a" | "b" | (string & {})`.

## Recursos
- [TypeScript Handbook - Literal Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types)
- [TypeScript Handbook - const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)
