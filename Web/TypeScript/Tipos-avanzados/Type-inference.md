---
title: "Type Inference"
categoria: TypeScript
subcategoria: Tipos-avanzados
nivel: basico
fecha: 2026-06-03
tags: [typescript, type-inference, inferencia, tipos-automaticos]
---

# Type Inference

## ¿Qué es?

La inferencia de tipos es la capacidad de TypeScript para deducir automáticamente el tipo de una variable, parámetro o valor de retorno sin necesidad de anotaciones explícitas. Esto reduce la verbosidad del código manteniendo toda la seguridad de tipos, ya que el compilador "sigue" el flujo de valores a través de asignaciones, retornos y llamadas a funciones.

El algoritmo de inferencia funciona en varias direcciones: hacia adelante (desde la declaración hacia el uso), hacia atrás (desde el uso contextual hacia la declaración), y bidireccional. Por ejemplo, en `let x = 5`, la inferencia va del valor `5` hacia `x` (hacia adelante). En un callback `array.map(x => x.toFixed())`, el tipo de `x` se infiere del contexto: TypeScript sabe que `array` es `number[]`, por lo que `x` debe ser `number` (inferencia contextual).

TypeScript también aplica "best common type" (mejor tipo común) cuando infiere tipos de arrays con múltiples elementos de tipos diferentes. Si escribes `[1, "hola"]`, el compilador calcula el tipo común más específico posible: `(string | number)[]`. En objetos, cada propiedad se infiere independientemente y el objeto recibe un tipo estructural anónimo.

## Sintaxis

```typescript
// Inferencia básica — el tipo se deduce del valor asignado
let nombre = "Carlos";           // string
let edad = 28;                   // number
let activo = true;               // boolean
let arreglo = [1, 2, 3];         // number[]

// Inferencia contextual en callbacks
const numeros = [1, 2, 3];
numeros.forEach(n => {
  // n es number — inferido del contexto del array
  console.log(n.toFixed(2));
});

// Inferencia de retorno en funciones
function sumar(a: number, b: number) {
  return a + b; // Tipo de retorno inferido: number
}

// Best common type
const mixto = [0, "cero", true]; // (string | number | boolean)[]

// Inferencia en funciones genéricas
function identidad<T>(valor: T): T {
  return valor;
}
const resultado = identidad("hola"); // T inferido como string
```

## Ejemplo práctico

```typescript
// Sistema de eventos con inferencia contextual y genéricos
type EventoMapa = {
  click: { x: number; y: number };
  tecla: { codigo: string; alt: boolean };
  scroll: { deltaY: number };
};

class EmisorEventos<T extends Record<string, unknown>> {
  private manejadores = new Map<keyof T, Set<(datos: unknown) => void>>();

  on<K extends keyof T>(evento: K, callback: (datos: T[K]) => void): void {
    if (!this.manejadores.has(evento)) {
      this.manejadores.set(evento, new Set());
    }
    this.manejadores.get(evento)!.add(callback as (datos: unknown) => void);
  }

  emit<K extends keyof T>(evento: K, datos: T[K]): void {
    this.manejadores.get(evento)?.forEach(cb => cb(datos));
  }
}

const emisor = new EmisorEventos<EventoMapa>();

// TypeScript infiere que 'e' es { x: number; y: number }
emisor.on("click", (e) => {
  console.log(`Click en ${e.x}, ${e.y}`);
});

// Error — TypeScript sabe que falta la propiedad 'alt'
// emisor.on("tecla", (e) => console.log(e.shift)); // Error de compilación
```

## Errores comunes (si aplica)

- **Confiar ciegamente en la inferencia**: En APIs públicas, anota los tipos de retorno explícitamente. Si cambias la implementación accidentalmente, el tipo de retorno inferido podría cambiar y romper consumidores.
- **No anotar parámetros de funciones**: Los parámetros de funciones declaradas (no callbacks) no infieren su tipo. Siempre deben anotarse explícitamente o tener un valor por defecto.
- **Inferencia circular**: Evita patrones donde dos tipos dependan mutuamente sin anotación; TypeScript puede inferir `any` como fallback.

## Recursos
- [TypeScript Handbook - Type Inference](https://www.typescriptlang.org/docs/handbook/type-inference.html)
- [TypeScript Handbook - Contextual Typing](https://www.typescriptlang.org/docs/handbook/type-inference.html#contextual-typing)
