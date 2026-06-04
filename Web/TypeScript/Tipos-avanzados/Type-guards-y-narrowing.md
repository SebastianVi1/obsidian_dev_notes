---
title: "Type Guards y Narrowing"
categoria: TypeScript
subcategoria: Tipos-avanzados
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, type-guards, narrowing, typeof, instanceof, in]
---

# Type Guards y Narrowing

## ¿Qué es?

Type narrowing (acotación de tipos) es el proceso mediante el cual TypeScript reduce el tipo de una variable a uno más específico basándose en el flujo de control del programa. Cada vez que se evalúa una condición (`if`, `switch`, `typeof`, etc.), el compilador "aprende" información sobre el tipo y la aplica en las ramas subsiguientes.

Los type guards son expresiones que realizan comprobaciones en tiempo de ejecución y garantizan que un valor pertenece a un tipo específico dentro de un bloque de código. Los type guards integrados incluyen `typeof` (para primitivos), `instanceof` (para clases), el operador `in` (para propiedades de objetos), y comprobaciones de igualdad/desigualdad.

TypeScript también soporta type guards personalizados mediante funciones que usan el predicado de tipo `valor is Tipo` como tipo de retorno. Estas funciones permiten encapsular lógica de validación compleja y hacerla reutilizable, enseñando al compilador información de tipos que no podría inferir por sí solo.

## Sintaxis

```typescript
// typeof — para primitivos
function procesar(valor: string | number): string {
  if (typeof valor === "string") {
    return valor.toUpperCase(); // valor es string aquí
  }
  return valor.toFixed(2); // valor es number aquí
}

// instanceof — para clases
class Perro { ladrar() { return "guau"; } }
class Gato { maullar() { return "miau"; } }

function hacerSonido(animal: Perro | Gato): string {
  if (animal instanceof Perro) {
    return animal.ladrar(); // animal es Perro
  }
  return animal.maullar(); // animal es Gato
}

// in — para propiedades de objetos
type Cuadrado = { tipo: "cuadrado"; lado: number };
type Circulo = { tipo: "circulo"; radio: number };

function area(figura: Cuadrado | Circulo): number {
  if ("lado" in figura) {
    return figura.lado ** 2;
  }
  return Math.PI * figura.radio ** 2;
}

// Type guard personalizado con predicado
function esString(valor: unknown): valor is string {
  return typeof valor === "string";
}
```

## Ejemplo práctico

```typescript
// Validador de datos de formulario con type guards personalizados
type DatoFormulario =
  | { tipo: "texto"; valor: string; maxLongitud: number }
  | { tipo: "numero"; valor: number; min: number; max: number }
  | { tipo: "email"; valor: string };

function esEmailValido(email: string): email is `${string}@${string}` {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

function validarCampo(dato: DatoFormulario): string | null {
  switch (dato.tipo) {
    case "texto":
      if (dato.valor.length === 0) return "El texto no puede estar vacío";
      if (dato.valor.length > dato.maxLongitud) return `Máximo ${dato.maxLongitud} caracteres`;
      break;
    case "numero":
      if (dato.valor < dato.min) return `Mínimo: ${dato.min}`;
      if (dato.valor > dato.max) return `Máximo: ${dato.max}`;
      break;
    case "email":
      if (!esEmailValido(dato.valor)) return "Email inválido";
      break;
  }
  return null; // Sin errores
}
```

## Errores comunes (si aplica)

- **Usar `typeof` para objetos**: `typeof {}` devuelve `"object"`, lo que no discrimina entre tipos de objetos. Usa `instanceof`, `in`, o discriminated unions.
- **Type guard personalizado sin validación real**: Si `valor is Tipo` retorna `true` sin haber validado realmente, generas falsa seguridad. El predicado es una promesa al compilador.
- **Olvidar que `typeof null === "object"`**: Siempre verifica `valor !== null` antes de asumir que `typeof valor === "object"` implica un objeto real.

## Recursos
- [TypeScript Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook - Type Guards](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates)
