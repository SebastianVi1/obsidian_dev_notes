---
title: "Template Literal Types"
categoria: TypeScript
subcategoria: Utilidades-tipo
nivel: avanzado
fecha: 2026-06-03
tags: [typescript, template-literal-types, string-manipulation, avanzado]
---

# Template Literal Types

## ¿Qué es?

Los template literal types, introducidos en TypeScript 4.1, aplican la sintaxis de template literals de JavaScript (`\`texto ${variable}\``) al sistema de tipos. Permiten construir tipos de string complejos a partir de uniones de literales, creando combinaciones como `${string}-${string}`, `${Mayusculas}${Minusculas}`, y patrones con `string` o `number`.

Son especialmente poderosos cuando se combinan con tipos de manipulación de strings incorporados: `Uppercase<T>`, `Lowercase<T>`, `Capitalize<T>`, y `Uncapitalize<T>`. Estas utilidades permiten transformar uniones de string literals sin escribir todas las variantes manualmente.

La verdadera potencia surge al combinarlos con mapped types y key remapping (`as`). Permiten generar nombres de propiedades a partir de patrones: getters (`getPropiedad`), setters (`setPropiedad`), eventos (`onEvento`), prefijos/sufijos, y conversiones de formato (camelCase, snake_case). También son la base de tipos avanzados como parsers de SQL, routers tipados, y validadores de formato de string en tiempo de compilación.

## Sintaxis

```typescript
// Template literal type básico
type Saludo = `¡${string}!`;
let a: Saludo = "¡Hola!";     // OK
// let b: Saludo = "Hola";     // Error: falta "¡" y "!"

// Unión de literales — producto cartesiano
type Direccion = "Norte" | "Sur";
type Eje = "Este" | "Oeste";
type Combinada = `${Direccion}-${Eje}`;
// "Norte-Este" | "Norte-Oeste" | "Sur-Este" | "Sur-Oeste"

// Manipulación de strings
type Mayusculas<T extends string> = Uppercase<T>;
type Gritando = Mayusculas<"hola">; // "HOLA"

// Capitalize y Uncapitalize
type Titulo = Capitalize<"hola mundo">;    // "Hola mundo"
type Minuscula = Uncapitalize<"Hola">;      // "hola"

// Template literal con number
type Tamano = `${number}px` | `${number}rem`;
let ancho: Tamano = "16px";   // OK
// let ancho: Tamano = "auto"; // Error
```

## Ejemplo práctico

```typescript
// Sistema de eventos tipado con template literal types
type EventoBase = "click" | "hover" | "focus" | "blur" | "input";

type EventosConPrefijo = `on${Capitalize<EventoBase>}`;
// "onClick" | "onHover" | "onFocus" | "onBlur" | "onInput"

type EventosSinPrefijo<T extends string> = T extends `on${infer E}`
  ? Uncapitalize<E>
  : never;

type Recuperados = EventosSinPrefijo<"onClick" | "onFocus">;
// "click" | "focus"

// Conversión de formato: snake_case a camelCase
type SnakeToCamel<S extends string> =
  S extends `${infer P}_${infer R}`
    ? `${P}${Capitalize<SnakeToCamel<R>>}`
    : S;

type UsuarioAPI = {
  id: string;
  nombre_completo: string;
  fecha_creacion: Date;
  rol_usuario: string;
};

type ConvertirClavesCamel<T> = {
  [K in keyof T as SnakeToCamel<string & K>]: T[K];
};

type UsuarioCamel = ConvertirClavesCamel<UsuarioAPI>;
// { id: string; nombreCompleto: string; fechaCreacion: Date; rolUsuario: string }

// Rutas tipadas con parámetros dinámicos
type MetodoHTTP = "GET" | "POST" | "PUT" | "DELETE";
type Ruta = `/api/${string}`;
type RutaParametrizada = `/api/usuarios/${string}` | `/api/productos/${number}`;

function peticion<R extends Ruta>(url: R): void {
  console.log(`Solicitando ${url}`);
}

peticion("/api/usuarios/123");     // OK
peticion("/api/productos/42");     // OK
// peticion("/otra/ruta");          // Error: no coincide con el patrón
```

## Errores comunes (si aplica)

- **Uniones grandes causan explosión combinatoria**: `${A}-${B}-${C}` con 10 miembros cada una produce 1000 combinaciones. TypeScript tiene límites (~100K miembros); si los superas, el tipo colapsa a `string`.
- **Template literal con `string` en lugar de unión de literales**: `${string}-${string}` es útil para validación de formato pero no proporciona autocompletado. Prefiere uniones de literales cuando los valores son conocidos.
- **Recursión infinita en tipos condicionales con template literals**: `SnakeToCamel` sin caso base (como `S extends string` al final) puede causar errores de profundidad de recursión.

## Recursos
- [TypeScript Handbook - Template Literal Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)
- [TypeScript Handbook - Intrinsic String Manipulation Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html#intrinsic-string-manipulation-types)
- [TypeScript 4.1 Release Notes - Template Literal Types](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-1.html#template-literal-types)
