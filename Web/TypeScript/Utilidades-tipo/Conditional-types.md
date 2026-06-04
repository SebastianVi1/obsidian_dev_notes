---
title: "Conditional Types"
categoria: TypeScript
subcategoria: Utilidades-tipo
nivel: avanzado
fecha: 2026-06-03
tags: [typescript, conditional-types, tipos-condicionales, extends, infer]
---

# Conditional Types

## ¿Qué es?

Los conditional types (tipos condicionales) permiten crear tipos que dependen de una condición evaluada en tiempo de compilación. Su sintaxis es `T extends U ? X : Y`, similar a un operador ternario pero a nivel de tipos. Cuando `T` es una unión, el tipo condicional se distribuye sobre cada miembro de la unión, permitiendo transformaciones poderosas como filtrar, mapear, o reemplazar miembros individuales.

La distribución es una de las características más importantes: `T extends U ? X : Y` con `T = A | B` se evalúa como `(A extends U ? X : Y) | (B extends U ? X : Y)`. Esto permite que tipos como `Exclude<T, U>` funcionen: `Exclude<"a" | "b" | "c", "a">` se distribuye sobre cada miembro y elimina solo `"a"`.

La palabra clave `infer` permite extraer partes de un tipo dentro de un conditional type. Por ejemplo, `T extends Promise<infer R> ? R : never` extrae el tipo resuelto de una promesa. `infer` puede usarse para extraer tipos de retorno de funciones, elementos de arrays, parámetros de constructores, y patrones complejos dentro de template literal types.

Los conditional types son la base de tipos utilitarios avanzados como `ReturnType<T>`, `Parameters<T>`, `Awaited<T>`, y permiten crear tipos que se adaptan automáticamente según el tipo de entrada.

## Sintaxis

```typescript
// Conditional type básico
type EsString<T> = T extends string ? "es string" : "no es string";

type A = EsString<"hola">;   // "es string"
type B = EsString<42>;       // "no es string"

// Distribución sobre uniones
type C = EsString<"hola" | 42>; // "es string" | "no es string"

// Uso con infer
type DesempaquetarArray<T> = T extends (infer U)[] ? U : T;

type D = DesempaquetarArray<string[]>;    // string
type E = DesempaquetarArray<number>;      // number (no es array)

// Extraer tipo de promesa
type Awaited<T> = T extends Promise<infer U> ? U : T;

type F = Awaited<Promise<string>>;  // string
type G = Awaited<number>;          // number

// Extraer parámetros de función
type PrimerParametro<T> = T extends (first: infer P, ...args: any[]) => any ? P : never;

type H = PrimerParametro<(x: number, y: string) => void>; // number
```

## Ejemplo práctico

```typescript
// Sistema de mensajes con tipos condicionales
type Mensaje =
  | { tipo: "texto"; contenido: string }
  | { tipo: "imagen"; url: string; alt: string }
  | { tipo: "archivo"; nombre: string; tamaño: number; url: string }
  | { tipo: "evento"; titulo: string; fecha: Date; ubicacion: string };

// Extraer el tipo de datos según el discriminante
type DatosMensaje<T extends Mensaje["tipo"]> =
  Extract<Mensaje, { tipo: T }> extends infer M
    ? M extends { tipo: T }
      ? Omit<M, "tipo">
      : never
    : never;

type DatosTexto = DatosMensaje<"texto">;    // { contenido: string }
type DatosImagen = DatosMensaje<"imagen">;   // { url: string; alt: string }

// Tipo condicional distribuido para crear DTOs de respuesta
type RespuestaAPI<T> = T extends { id: string }
  ? { ok: true; datos: T; timestamp: number }
  : { ok: false; error: string; timestamp: number };

// Función wrapper segura
async function peticionSegura<T>(promise: Promise<T>): Promise<RespuestaAPI<T>> {
  try {
    const datos = await promise;
    return { ok: true, datos, timestamp: Date.now() } as RespuestaAPI<T>;
  } catch (err) {
    return {
      ok: false,
      error: err instanceof Error ? err.message : "Error desconocido",
      timestamp: Date.now(),
    } as RespuestaAPI<T>;
  }
}

// Inferencia anidada para aplanar tipos complejos
type Aplanar<T> = T extends Array<infer U>
  ? Aplanar<U>
  : T extends Promise<infer U>
    ? Aplanar<U>
    : T;

type Profundo = Aplanar<Promise<string[][]>>; // string
```

## Errores comunes (si aplica)

- **Evitar la distribución no deseada**: Si no quieres que `T extends U ? X : Y` se distribuya, envuelve `T` en una tupla: `[T] extends [U] ? X : Y`. Esto evalúa la unión completa, no cada miembro.
- **Condiciones circulares**: `type Foo<T> = T extends Foo<T> ? ...` puede causar recursión infinita. TypeScript tiene un límite de profundidad (~50 niveles), pero es mejor evitarlo.
- **`infer` en posiciones equivocadas**: `infer` solo funciona en la cláusula `extends` de un conditional type. No puede usarse en mapped types ni en otras posiciones.

## Recursos
- [TypeScript Handbook - Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
- [TypeScript Handbook - Distributive Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#distributive-conditional-types)
- [TypeScript Handbook - Inferring Within Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#inferring-within-conditional-types)
