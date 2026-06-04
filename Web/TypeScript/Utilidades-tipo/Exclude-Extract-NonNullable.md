---
title: "Exclude, Extract y NonNullable"
categoria: TypeScript
subcategoria: Utilidades-tipo
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, exclude, extract, nonnullable, utility-types]
---

# Exclude, Extract y NonNullable

## ¿Qué es?

`Exclude<T, U>`, `Extract<T, U>` y `NonNullable<T>` son tipos utilitarios que operan sobre uniones de tipos, filtrando miembros según criterios de compatibilidad. A diferencia de `Partial`/`Pick`/`Omit` que trabajan sobre propiedades de objetos, estos tres trabajan directamente sobre los miembros de una unión.

`Exclude<T, U>` elimina de la unión `T` todos los miembros que son asignables a `U`. Es útil para crear versiones restringidas de uniones, como "todos los eventos menos los del sistema" o "todos los roles excepto admin". Internamente se implementa como un tipo condicional distribuido: `T extends U ? never : T`.

`Extract<T, U>` hace lo opuesto: conserva solo los miembros de `T` que son asignables a `U`. Es ideal para filtrar uniones y quedarse con un subconjunto específico, como "solo los eventos de teclado" o "solo los tipos que tienen cierta propiedad". Su implementación es `T extends U ? T : never`.

`NonNullable<T>` es un atajo para `Exclude<T, null | undefined>`. Elimina `null` y `undefined` de la unión, dejando solo valores "reales". Es muy usado al procesar arrays filtrados o valores que vienen de APIs donde sabes que ya no son nulos tras una validación previa.

## Sintaxis

```typescript
type TodosLosEventos = "click" | "keydown" | "scroll" | "resize" | "load";

// Exclude — quita miembros
type EventosUsuario = Exclude<TodosLosEventos, "load" | "resize">;
// "click" | "keydown" | "scroll"

// Extract — conserva solo ciertos miembros
type EventosTeclado = Extract<TodosLosEventos, "keydown" | "keyup">;
// "keydown"

// NonNullable — elimina null y undefined
type ValoresReales = NonNullable<string | number | null | undefined>;
// string | number

// Exclude con tipos de objeto (por estructura, no por nombre)
type A = { tipo: "a"; x: number };
type B = { tipo: "b"; y: string };
type C = { tipo: "c"; z: boolean };
type SoloA = Exclude<A | B | C, { tipo: "b" | "c" }>;
// A (porque B y C son asignables a { tipo: "b" | "c" })

// Extract con tipos de objeto
type ConY = Extract<A | B | C, { y: unknown }>;
// B
```

## Ejemplo práctico

```typescript
// Sistema de permisos con uniones y Exclude/Extract
type Accion =
  | "usuarios.crear"
  | "usuarios.leer"
  | "usuarios.actualizar"
  | "usuarios.eliminar"
  | "reportes.generar"
  | "reportes.exportar"
  | "sistema.configurar"
  | "sistema.auditar";

// Acciones que NO requieren confirmación de administrador
type AccionesSeguras = Exclude<Accion, "usuarios.eliminar" | "sistema.configurar">;

// Acciones que pertenecen al módulo de usuarios
type AccionesUsuarios = Extract<Accion, `usuarios.${string}`>;
// "usuarios.crear" | "usuarios.leer" | "usuarios.actualizar" | "usuarios.eliminar"

// Sistema de roles
type Rol = "admin" | "editor" | "lector";

const PERMISOS: Record<Rol, readonly Accion[]> = {
  admin:    ["usuarios.crear","usuarios.leer","usuarios.actualizar","usuarios.eliminar",
             "reportes.generar","reportes.exportar","sistema.configurar","sistema.auditar"],
  editor:   ["usuarios.leer","usuarios.actualizar","reportes.generar","reportes.exportar"],
  lector:   ["usuarios.leer","reportes.generar"],
} as const;

// Acciones que el lector NO puede hacer
type AccionesRestringidasLector = Exclude<Accion, typeof PERMISOS.lector[number]>;
// "usuarios.crear" | "usuarios.actualizar" | "usuarios.eliminar" |
// "reportes.exportar" | "sistema.configurar" | "sistema.auditar"
```

## Errores comunes (si aplica)

- **Esperar que `Exclude` funcione por nombre**: `Exclude<{a:1} | {b:2}, {a:1}>` no elimina `{a:1}` por nombre, sino por compatibilidad estructural. Si otro miembro tiene la misma estructura, también se elimina.
- **`NonNullable` sobre propiedades de objeto**: `NonNullable<Usuario["edad"]>` funciona sobre el tipo de la propiedad, no sobre la propiedad misma. Para eliminar `null` de un objeto completo, usa mapped types.
- **Confundir `Extract` con `Pick`**: `Extract` opera sobre uniones de tipos, `Pick` opera sobre propiedades de un tipo objeto. No son intercambiables.

## Recursos
- [TypeScript Handbook - Utility Types - Exclude](https://www.typescriptlang.org/docs/handbook/utility-types.html#excludetype-excludedunion)
- [TypeScript Handbook - Utility Types - Extract](https://www.typescriptlang.org/docs/handbook/utility-types.html#extracttype-union)
- [TypeScript Handbook - Utility Types - NonNullable](https://www.typescriptlang.org/docs/handbook/utility-types.html#nonnullabletype)
