---
title: "Type Assertions"
categoria: TypeScript
subcategoria: Tipos-avanzados
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, type-assertions, as, const-assertions]
---

# Type Assertions

## ¿Qué es?

Las type assertions (aserciones de tipo) le indican al compilador de TypeScript que trate un valor como un tipo específico, sin realizar verificación en tiempo de ejecución. Es equivalente a un "casting" en otros lenguajes, pero crucialmente no modifica el valor ni lo convierte — solo cambia cómo el compilador lo percibe.

Existen dos sintaxis: `valor as Tipo` (recomendada, especialmente en JSX) y `<Tipo>valor` (evitar en JSX porque colisiona con la sintaxis XML). Las aserciones no son seguras por sí mismas: si mientes al compilador sobre el tipo, los errores aparecerán en tiempo de ejecución. Por eso TypeScript requiere que la aserción sea al menos plausible (debe haber solapamiento entre el tipo original y el destino).

Las `const assertions` (`as const`) son un caso especial que transforma un valor en su versión más específica y de solo lectura. Se aplican a objetos, arrays, y literales. A diferencia de las aserciones regulares, las const assertions son completamente seguras porque solo hacen el tipo más restrictivo, nunca más permisivo.

## Sintaxis

```typescript
// Sintaxis 'as' (preferida)
const elemento = document.getElementById("app") as HTMLDivElement;

// Sintaxis angle-bracket (evitar en JSX/TSX)
const otro = <HTMLDivElement>document.getElementById("app");

// Doble aserción (peligrosa — evitar)
const valor = "123" as unknown as number; // falsea el tipo

// Const assertion
const colores = ["rojo", "verde"] as const;
// Tipo: readonly ["rojo", "verde"]
// Sin as const sería: string[]

const config = {
  api: "https://api.com",
  version: 1,
} as const;
// Tipo: { readonly api: "https://api.com"; readonly version: 1 }

// Aserción en retorno de función
function obtenerUsuario(id: string) {
  return { nombre: "Ana", edad: 30 } as const;
}
```

## Ejemplo práctico

```typescript
// Lectura segura de elementos del DOM con type assertion
interface ElementosFormulario {
  inputNombre: HTMLInputElement;
  inputEmail: HTMLInputElement;
  botonEnviar: HTMLButtonElement;
  contenedorError: HTMLDivElement;
}

function inicializarFormulario(): ElementosFormulario | null {
  const nombre = document.querySelector<HTMLInputElement>("#nombre");
  const email = document.querySelector<HTMLInputElement>("#email");
  const enviar = document.querySelector<HTMLButtonElement>("#enviar");
  const error = document.querySelector<HTMLDivElement>("#errores");

  // Validación real en runtime, no solo aserción
  if (!nombre || !email || !enviar || !error) {
    console.error("Elementos del formulario no encontrados");
    return null;
  }

  return {
    inputNombre: nombre,
    inputEmail: email,
    botonEnviar: enviar,
    contenedorError: error,
  };
}

// Uso con const assertion para literales de estatus
const ESTADOS = {
  PENDIENTE: "pending",
  ACTIVO: "active",
  COMPLETADO: "completed",
} as const;

type Estado = typeof ESTADOS[keyof typeof ESTADOS];
// Estado = "pending" | "active" | "completed"
```

## Errores comunes (si aplica)

- **Usar `as` en lugar de type guards**: `as` no valida nada en runtime. Si necesitas verificar el tipo, escribe un type guard con predicado `valor is Tipo`.
- **Doble aserción `as unknown as Tipo`**: Es un escape hatch que bypassea toda verificación. Solo debe usarse en casos extremos, como al tipar respuestas de APIs externas tras validación manual.
- **Confundir `as const` con aserción regular**: `as const` afecta a todo el árbol del valor (anidado), mientras que `as Tipo` solo afecta al nivel superficial.

## Recursos
- [TypeScript Handbook - Type Assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)
- [TypeScript Handbook - const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)
