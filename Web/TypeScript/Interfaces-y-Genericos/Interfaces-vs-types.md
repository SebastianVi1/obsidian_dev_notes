---
title: "Interfaces vs Types"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, interfaces, type-aliases, comparativa]
---

# Interfaces vs Types

## ¿Qué es?

Tanto `interface` como `type` permiten definir formas de objetos en TypeScript, pero tienen diferencias fundamentales en su comportamiento y capacidades. Las interfaces definen contratos que pueden ser implementados por clases y extendidos por otras interfaces, mientras que los type aliases son más flexibles y pueden representar uniones, intersecciones, tuplas y tipos primitivos.

La diferencia más significativa es el declaration merging (fusión de declaraciones): si declaras dos interfaces con el mismo nombre en el mismo ámbito, TypeScript las fusiona automáticamente. Esto es útil para extender tipos de terceros o APIs globales. Los type aliases, en cambio, producen un error de duplicado si se declaran dos veces con el mismo nombre.

En términos de rendimiento, las interfaces son generalmente más rápidas para el compilador porque se verifican por nombre y pueden cachearse mejor. Los types se evalúan por estructura cada vez. Como regla práctica: usa `interface` para objetos que representan entidades o contratos públicos, y usa `type` para uniones, intersecciones, tipos utilitarios, y cuando necesites características que las interfaces no soportan (como union types).

## Sintaxis

```typescript
// Interface — extensible, enfocada en objetos
interface Usuario {
  id: string;
  nombre: string;
}

interface Usuario {
  email: string; // Declaration merging — se fusiona con la anterior
}

interface Admin extends Usuario {
  permisos: string[];
}

// Type — más flexible, soporta uniones y primitivos
type ID = string | number;
type Punto = { x: number; y: number };
type Punto3D = Punto & { z: number }; // Intersección

// Type puede mapear sobre uniones (interface no puede)
type Eventos = "click" | "keydown" | "scroll";
type ManejadoresEventos = {
  [K in Eventos]: (e: Event) => void;
};
```

## Ejemplo práctico

```typescript
// Interfaces para un sistema extensible de plugins
interface Plugin {
  nombre: string;
  version: string;
  inicializar(): void;
}

// Declaration merging para añadir metadatos sin modificar la interfaz original
interface Plugin {
  autor?: string;
  descripcion?: string;
}

// Type alias para estados de ciclo de vida (unión de literales)
type EstadoPlugin = "inactivo" | "cargando" | "activo" | "error";

// Combinación: tipo para el estado, interfaz para la entidad gestionada
interface PluginRegistrado extends Plugin {
  id: string;
  estado: EstadoPlugin;
  fechaRegistro: Date;
}

const miPlugin: PluginRegistrado = {
  id: "p-001",
  nombre: "AnalyticsPlugin",
  version: "1.0.0",
  autor: "Equipo Core",
  descripcion: "Plugin de analíticas web",
  estado: "activo",
  fechaRegistro: new Date(),
  inicializar() { console.log("Analytics iniciado"); },
};
```

## Errores comunes (si aplica)

- **Intentar declaration merging con `type`**: Produce el error "Duplicate identifier". Si necesitas merging, usa `interface`.
- **Usar `type` para todo por costumbre**: Las interfaces ofrecen mejores mensajes de error (se muestran por nombre en lugar de expandir toda la estructura) y son preferibles para APIs públicas.
- **No aprovechar la extensibilidad de interfaces**: Si estás creando una librería, expón interfaces para que los consumidores puedan aumentarlas vía declaration merging.

## Recursos
- [TypeScript Handbook - Differences Between Type Aliases and Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)
- [TypeScript Handbook - Extending Interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html#extending-types)
