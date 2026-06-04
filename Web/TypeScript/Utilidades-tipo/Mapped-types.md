---
title: "Mapped Types"
categoria: TypeScript
subcategoria: Utilidades-tipo
nivel: avanzado
fecha: 2026-06-03
tags: [typescript, mapped-types, tipos-mapeados, transformacion]
---

# Mapped Types

## ¿Qué es?

Los mapped types (tipos mapeados) permiten crear nuevos tipos transformando las propiedades de un tipo existente. Usan la sintaxis `{ [K in keyof T]: ... }` donde `K` itera sobre cada clave de `T`, aplicando una transformación al tipo del valor. Son la base de los tipos utilitarios como `Partial<T>`, `Readonly<T>`, `Pick<T, K>` y muchos otros.

La sintaxis completa de un mapped type es: `{ [K in clave]: NuevoTipo }`. La `clave` puede ser `keyof T`, una unión de literales, o `string | number | symbol`. El `NuevoTipo` puede hacer referencia a `T[K]` (el tipo original de la propiedad) y puede modificarse con operadores como `?` (opcional), `readonly`, `+`, `-` (añadir o quitar modificadores).

Los mapped types avanzados pueden usar `as` para renombrar claves (key remapping en TypeScript 4.1+), crear propiedades a partir de patrones, y combinarse con template literal types para generar tipos complejos como getters (`getNombre` → `nombre`), tipos de eventos (`onClick` → `click`), o prefijos/sufijos automáticos.

## Sintaxis

```typescript
interface Persona {
  nombre: string;
  edad: number;
  email: string;
}

// Mapped type básico — convierte todo a opcional
type PersonaParcial = { [K in keyof Persona]?: Persona[K] };

// Con readonly
type PersonaSoloLectura = { readonly [K in keyof Persona]: Persona[K] };

// Quitar modificadores con '-'
type PersonaMutable = { -readonly [K in keyof Persona]: Persona[K] };
type PersonaRequerida = { [K in keyof Persona]-?: Persona[K] };

// Key remapping con 'as' (TypeScript 4.1+)
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type PersonaGetters = Getters<Persona>;
// { getNombre: () => string; getEdad: () => number; getEmail: () => string; }

// Mapped type sobre unión de literales (no keyof)
type Eventos = "click" | "hover" | "focus";
type Manejadores = { [K in Eventos]: (e: Event) => void };
```

## Ejemplo práctico

```typescript
// Sistema de validación con mapped types
type Validacion<T> = {
  [K in keyof T]: (valor: T[K]) => string | null;
};

type ErroresValidacion<T> = {
  [K in keyof T]?: string;
};

function crearValidador<T extends Record<string, unknown>>(
  validaciones: Validacion<T>
) {
  return function validar(datos: T): ErroresValidacion<T> {
    const errores: ErroresValidacion<T> = {};

    for (const campo in validaciones) {
      const error = validaciones[campo](datos[campo]);
      if (error) errores[campo] = error;
    }

    return errores;
  };
}

// Uso
interface DatosProducto {
  nombre: string;
  precio: number;
  categoria: string;
}

const validarProducto = crearValidador<DatosProducto>({
  nombre: (v) => v.length > 0 ? null : "Nombre requerido",
  precio: (v) => v > 0 ? null : "Precio debe ser positivo",
  categoria: (v) => v.length > 0 ? null : "Categoría requerida",
});

// Key remapping con prefijos para API de eventos
type EventosElemento = {
  click: { x: number; y: number };
  input: { valor: string };
  submit: { valido: boolean };
};

type ManejadoresEventos<T> = {
  [K in keyof T as `on${Capitalize<string & K>}`]: (datos: T[K]) => void;
};

type Manejadores = ManejadoresEventos<EventosElemento>;
// { onClick: (datos: { x: number; y: number }) => void;
//   onInput: (datos: { valor: string }) => void;
//   onSubmit: (datos: { valido: boolean }) => void; }
```

## Errores comunes (si aplica)

- **Mapped type sobre un tipo que no es objeto**: `keyof string` produce todas las propiedades de String.prototype. Asegúrate de que `T` sea un tipo objeto o usa una restricción `T extends Record<string, unknown>`.
- **Olvidar el modificador `-` al crear versiones mutables**: `{ [K in keyof T]: T[K] }` sobre un tipo `readonly` preserva el readonly. Usa `-readonly` para eliminarlo explícitamente.
- **Key remapping con `Capitalize<string & K>` sin el `string &`**: Si `K` puede ser `number | symbol`, `Capitalize<K>` falla. Usa `string & K` para filtrar solo claves string antes de aplicar `Capitalize`.

## Recursos
- [TypeScript Handbook - Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)
- [TypeScript Handbook - Key Remapping via as](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html#key-remapping-via-as)
