---
title: "Tipos Básicos: number, string, boolean"
categoria: TypeScript
subcategoria: Tipos-basicos
nivel: basico
fecha: 2026-06-03
tags: [typescript, tipos-basicos, primitivos, number, string, boolean]
---

# Tipos Básicos: number, string, boolean

## ¿Qué es?

Los tipos primitivos en TypeScript son la base del sistema de tipos. `number`, `string` y `boolean` son los tres pilares fundamentales que cubren valores numéricos, cadenas de texto y valores verdadero/falso respectivamente. A diferencia de JavaScript, TypeScript permite anotar explícitamente estos tipos para evitar errores en tiempo de compilación.

TypeScript trata `number` como un tipo unificado: no distingue entre enteros, flotantes o valores especiales como `NaN` e `Infinity` — todos son `number`. Para `string`, cualquier texto delimitado por comillas simples, dobles o template literals es válido. El tipo `boolean` solo acepta `true` o `false`, no valores "truthy" o "falsy" como en JavaScript puro.

La inferencia de tipos de TypeScript es lo suficientemente inteligente para detectar automáticamente estos primitivos cuando se asigna un valor, por lo que no siempre es necesario anotarlos explícitamente. Sin embargo, declarar los tipos explícitamente mejora la legibilidad y previene asignaciones accidentales.

## Sintaxis

```typescript
// Anotaciones explícitas
let edad: number = 25;
let nombre: string = "María";
let activo: boolean = true;

// Inferencia de tipos
let precio = 99.99;       // TypeScript infiere number
let mensaje = "Hola";     // TypeScript infiere string
let completado = false;   // TypeScript infiere boolean

// Template literals con string
let saludo: string = `Hola ${nombre}, tienes ${edad} años`;

// Number también incluye NaN e Infinity
let resultado: number = NaN;
let infinito: number = Infinity;
```

## Ejemplo práctico

```typescript
// Función con parámetros tipados que retorna un string formateado
function crearPerfil(nombre: string, edad: number, premium: boolean): string {
  const tipoCuenta = premium ? "Premium" : "Básica";
  if (edad < 0) {
    return "Error: La edad no puede ser negativa";
  }
  return `${nombre} (${edad} años) - Cuenta ${tipoCuenta}`;
}

// Uso correcto
console.log(crearPerfil("Ana", 30, true));  // "Ana (30 años) - Cuenta Premium"

// Uso incorrecto — TypeScript marca error
// crearPerfil("Ana", "treinta", true);  // Error: 'string' no es asignable a 'number'
```

## Errores comunes (si aplica)

- **Asignar valores "truthy/falsy" a boolean**: En TypeScript, `let activo: boolean = 1` es un error. Solo `true` y `false` son válidos.
- **Confundir `number` con valores numéricos válidos**: `NaN` es de tipo `number`. Siempre valida si un cálculo puede producir `NaN` antes de usarlo.
- **Usar `Number`, `String` o `Boolean` (mayúscula)**: Estos son objetos contenedores, no los tipos primitivos. Usa siempre minúsculas.

## Recursos
- [TypeScript Handbook - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Handbook - The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
