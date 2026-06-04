---
title: "Void y Never"
categoria: TypeScript
subcategoria: Tipos-basicos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, void, never, funciones, control-de-flujo]
---

# Void y Never

## ¿Qué es?

`void` representa la ausencia de un valor de retorno en funciones. Es el tipo de retorno para funciones que no devuelven nada explícitamente o que devuelven `undefined`. A diferencia de otros lenguajes donde `void` es un tipo especial, en TypeScript una función con retorno `void` técnicamente devuelve `undefined`, pero el tipo `void` indica que el valor de retorno no debe usarse.

`never` es un tipo más radical: representa valores que nunca ocurren. Se usa en funciones que nunca retornan (lanzan excepciones o entran en bucles infinitos) y en variables que nunca pueden tener un valor debido a restricciones de tipo. Es el tipo de retorno de `process.exit()` en Node.js o de funciones que siempre lanzan errores.

La diferencia clave: una función `void` termina su ejecución normalmente (aunque no devuelva nada útil), mientras que una función `never` no completa su ejecución de forma normal — o lanza un error, o nunca termina. `never` también aparece en el análisis de flujo de control cuando TypeScript determina que una rama de código es inalcanzable.

## Sintaxis

```typescript
// void — la función se ejecuta pero no debe usarse su retorno
function registrar(mensaje: string): void {
  console.log(mensaje);
  // No hay return, o return sin valor
}

// never — lanza excepción, nunca retorna normalmente
function lanzarError(mensaje: string): never {
  throw new Error(mensaje);
}

// never — bucle infinito
function bucleInfinito(): never {
  while (true) {
    // Nunca sale
  }
}

// never en narrowing exhaustivo
type Animal = "perro" | "gato";
function hacerSonido(animal: Animal): string {
  switch (animal) {
    case "perro": return "Guau";
    case "gato": return "Miau";
    default:
      // animal es never aquí — todas las opciones están cubiertas
      const _exhaustivo: never = animal;
      return _exhaustivo;
  }
}
```

## Ejemplo práctico

```typescript
// API que combina void y never para manejo de errores
function conectarBaseDeDatos(url: string): void {
  if (!url.startsWith("postgres://")) {
    lanzarError(`URL inválida: ${url}`);
    // El código después de lanzarError es inalcanzable (never)
  }
  console.log(`Conectando a ${url}...`);
}

// Uso de never para validación exhaustiva de uniones discriminadas
type EstadoSesion =
  | { tipo: "anonimo" }
  | { tipo: "autenticado"; usuario: string }
  | { tipo: "expirado"; motivo: string };

function obtenerMensaje(estado: EstadoSesion): string {
  switch (estado.tipo) {
    case "anonimo":
      return "Inicia sesión para continuar";
    case "autenticado":
      return `Bienvenido, ${estado.usuario}`;
    case "expirado":
      return `Sesión expirada: ${estado.motivo}`;
    default:
      // Si se añade un nuevo tipo a EstadoSesion, esto da error de compilación
      const _verificar: never = estado;
      throw new Error(`Estado no manejado: ${_verificar}`);
  }
}
```

## Errores comunes (si aplica)

- **Usar `void` como tipo de variable**: `let x: void` solo acepta `undefined` o `null` (sin strictNullChecks). No tiene utilidad práctica.
- **Asignar una función `void` a un callback que espera retorno**: Si un callback declara retornar `number`, una función `void` no es directamente asignable.
- **Olvidar que `never` es subtipo de todos los tipos**: Puedes asignar `never` a cualquier tipo, lo cual es útil en narrowing exhaustivo pero puede sorprender si no se espera.

## Recursos
- [TypeScript Handbook - void](https://www.typescriptlang.org/docs/handbook/2/functions.html#void)
- [TypeScript Handbook - never](https://www.typescriptlang.org/docs/handbook/2/functions.html#never)
- [TypeScript Handbook - Narrowing - Exhaustiveness Checking](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking)
