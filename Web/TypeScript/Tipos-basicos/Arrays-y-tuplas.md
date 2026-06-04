---
title: "Arrays y Tuplas"
categoria: TypeScript
subcategoria: Tipos-basicos
nivel: basico
fecha: 2026-06-03
tags: [typescript, arrays, tuplas, tipado, colecciones]
---

# Arrays y Tuplas

## ¿Qué es?

Los arrays en TypeScript son colecciones ordenadas de elementos del mismo tipo. Se pueden declarar de dos formas: usando la sintaxis `T[]` o la sintaxis genérica `Array<T>`. Ambas son equivalentes, aunque `T[]` es la forma más común en la comunidad. TypeScript asegura que todos los elementos añadidos al array coincidan con el tipo declarado.

Las tuplas son arrays con una longitud fija y tipos específicos para cada posición. A diferencia de los arrays regulares donde todos los elementos comparten el mismo tipo, una tupla permite definir exactamente qué tipo va en cada índice. Son ideales para representar pares clave-valor, coordenadas, o respuestas de funciones que devuelven múltiples valores con tipos distintos.

TypeScript 4.0 introdujo las tuplas etiquetadas (labeled tuples), que permiten nombrar cada posición para mejorar la legibilidad sin afectar el comportamiento en tiempo de ejecución. También existen las tuplas variádicas que permiten spreads en posiciones específicas.

## Sintaxis

```typescript
// Arrays — dos sintaxis equivalentes
let numeros: number[] = [1, 2, 3];
let frutas: Array<string> = ["manzana", "pera"];

// Array de union types
let mixto: (string | number)[] = ["edad", 25];

// Tupla básica — orden y tipos fijos
let par: [string, number] = ["x", 10];

// Tupla etiquetada (TypeScript 4.0+)
let coordenada: [x: number, y: number] = [5, 10];

// Tupla con elementos opcionales
let trio: [string, number, boolean?] = ["a", 1];

// Array readonly
let soloLectura: readonly number[] = [1, 2, 3];
```

## Ejemplo práctico

```typescript
// CSV parser que usa tuplas para representar filas con tipos conocidos
type FilaUsuario = [id: number, nombre: string, email: string, activo: boolean];

function parsearCSV(lineas: string[]): FilaUsuario[] {
  return lineas.map(linea => {
    const [id, nombre, email, activo] = linea.split(",");
    return [Number(id), nombre, email, activo === "true"] as FilaUsuario;
  });
}

const datos = parsearCSV([
  "1,Ana,ana@email.com,true",
  "2,Carlos,carlos@email.com,false"
]);

// Acceso tipado — TypeScript sabe el tipo de cada posición
console.log(datos[0][1].toUpperCase()); // "ANA"
```

## Errores comunes (si aplica)

- **Tuplas no verifican longitud en tiempo de ejecución**: `push` y otros métodos pueden modificar la longitud de una tupla. Usa `readonly` para prevenirlo: `const par: readonly [string, number]`.
- **Acceder a índices fuera de rango**: TypeScript no siempre advierte sobre índices inexistentes en tuplas. Usa tuplas etiquetadas para mayor claridad.
- **Confundir `[number]` con `number[]`**: La primera es una tupla con un solo número, la segunda es un array de números.

## Recursos
- [TypeScript Handbook - Objects and Arrays](https://www.typescriptlang.org/docs/handbook/2/objects.html#the-array-type)
- [TypeScript Handbook - Tuple Types](https://www.typescriptlang.org/docs/handbook/2/objects.html#tuple-types)
- [TypeScript 4.0 - Labeled Tuple Elements](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-0.html#labeled-tuple-elements)
