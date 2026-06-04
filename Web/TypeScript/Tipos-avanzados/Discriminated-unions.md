---
title: "Discriminated Unions"
categoria: TypeScript
subcategoria: Tipos-avanzados
nivel: avanzado
fecha: 2026-06-03
tags: [typescript, discriminated-unions, unions-discriminadas, patrones-avanzados]
---

# Discriminated Unions

## ¿Qué es?

Las discriminated unions (uniones discriminadas) son un patrón de TypeScript donde cada miembro de una unión comparte una propiedad literal común — llamada discriminante o "tag" — que permite al compilador identificar inequívocamente qué variante está en uso. Es una de las características más poderosas para modelar estados en aplicaciones TypeScript.

El discriminante suele ser una propiedad con nombre como `kind`, `type`, `status`, o `tag` con un literal type específico para cada variante. Cuando se evalúa esta propiedad (típicamente en un `switch`), TypeScript aplica narrowing automáticamente y revela las propiedades exclusivas de esa variante, proporcionando autocompletado preciso y verificación exhaustiva.

Este patrón es la base de bibliotecas de state management como Redux Toolkit y XState, y es fundamental para modelar operaciones asíncronas (loading/success/error), estados de UI, resultados de validación, y tipos de eventos en sistemas reactivos. La verificación exhaustiva con `never` en el `default` del switch garantiza que todas las variantes estén cubiertas.

## Sintaxis

```typescript
// Unión discriminada con 'kind' como discriminante
type Forma =
  | { kind: "circulo"; radio: number }
  | { kind: "rectangulo"; ancho: number; alto: number }
  | { kind: "triangulo"; base: number; altura: number };

function area(forma: Forma): number {
  switch (forma.kind) {
    case "circulo":
      return Math.PI * forma.radio ** 2; // forma es Circulo
    case "rectangulo":
      return forma.ancho * forma.alto;   // forma es Rectangulo
    case "triangulo":
      return (forma.base * forma.altura) / 2;
    default:
      // Verificación exhaustiva
      const _exhaustivo: never = forma;
      throw new Error(`Forma no manejada: ${_exhaustivo}`);
  }
}
```

## Ejemplo práctico

```typescript
// Patrón de estado de carga con discriminated union
type EstadoAsync<T> =
  | { estado: "idle" }
  | { estado: "cargando"; progreso: number }
  | { estado: "exito"; datos: T }
  | { estado: "error"; mensaje: string; codigo: number };

function renderizarEstado<T>(estado: EstadoAsync<T>): string {
  switch (estado.estado) {
    case "idle":
      return "Esperando...";
    case "cargando":
      return `Cargando... ${estado.progreso}%`;
    case "exito":
      return `Datos: ${JSON.stringify(estado.datos)}`;
    case "error":
      return `Error ${estado.codigo}: ${estado.mensaje}`;
    default: {
      const _check: never = estado;
      throw new Error(`Estado desconocido: ${JSON.stringify(_check)}`);
    }
  }
}

// Simulación de fetch con discriminated union
async function obtenerDatos<T>(url: string): Promise<EstadoAsync<T>> {
  try {
    const respuesta = await fetch(url);
    if (!respuesta.ok) {
      return { estado: "error", mensaje: respuesta.statusText, codigo: respuesta.status };
    }
    const datos: T = await respuesta.json();
    return { estado: "exito", datos };
  } catch (err) {
    return { estado: "error", mensaje: (err as Error).message, codigo: 0 };
  }
}
```

## Errores comunes (si aplica)

- **Olvidar el `default` con verificación exhaustiva**: Si no incluyes la verificación con `never`, añadir una nueva variante a la unión no generará error de compilación en los lugares que falte cubrir.
- **Usar discriminante opcional**: Si el discriminante es `kind?: Tipo`, pierde su capacidad de discriminar porque puede ser `undefined` en todas las variantes. El discriminante debe ser obligatorio.
- **No alinear el nombre del discriminante en toda la unión**: Si una variante usa `tipo` y otra usa `kind`, no se forma una verdadera discriminated union y el narrowing no funciona.

## Recursos
- [TypeScript Handbook - Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)
- [TypeScript Handbook - Exhaustiveness Checking](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking)
