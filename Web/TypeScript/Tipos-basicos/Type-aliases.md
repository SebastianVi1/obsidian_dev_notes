---
title: "Type Aliases"
categoria: TypeScript
subcategoria: Tipos-basicos
nivel: basico
fecha: 2026-06-03
tags: [typescript, type-aliases, type-vs-interface, tipos-personalizados]
---

# Type Aliases

## ¿Qué es?

Un type alias es un nombre que se le asigna a un tipo existente o a una combinación de tipos. Se define con la palabra clave `type` y permite crear tipos reutilizables sin repetir definiciones complejas. Los type aliases pueden representar tipos primitivos, uniones, intersecciones, objetos, funciones, tuplas y más.

A diferencia de las interfaces, los type aliases no pueden ser extendidos mediante declaración merging (aunque sí pueden componerse con intersecciones `&`). Los type aliases son más flexibles para definiciones únicas y complejas, mientras que las interfaces brillan en patrones de extensión y en la definición de contratos para clases.

Una diferencia práctica importante: los type aliases se resuelven en tiempo de compilación y no generan código JavaScript. Pueden ser genéricos, lo que los hace extremadamente potentes para crear tipos utilitarios y patrones avanzados sin introducir complejidad en tiempo de ejecución.

## Sintaxis

```typescript
// Alias para un tipo primitivo
type ID = string;

// Alias para un objeto
type Usuario = {
  id: ID;
  nombre: string;
  email: string;
};

// Alias para una unión
type Estado = "activo" | "inactivo" | "pendiente";

// Alias para una tupla
type Coordenada = [number, number];

// Alias para una función
type Callback = (resultado: string) => void;

// Alias con genérico
type Respuesta<T> = {
  datos: T;
  error?: string;
  timestamp: number;
};
```

## Ejemplo práctico

```typescript
// Sistema de configuración con type aliases anidados
type Entorno = "desarrollo" | "produccion" | "testing";

type ConfiguracionBD = {
  host: string;
  puerto: number;
  usuario: string;
  contraseña: string;
};

type ConfiguracionApp = {
  entorno: Entorno;
  baseDeDatos: ConfiguracionBD;
  logs: boolean;
  puerto: number;
};

function cargarConfiguracion(entorno: Entorno): ConfiguracionApp {
  if (entorno === "produccion") {
    return {
      entorno: "produccion",
      baseDeDatos: { host: "db.prod.com", puerto: 5432, usuario: "admin", contraseña: "***" },
      logs: false,
      puerto: 80,
    };
  }
  return {
    entorno: "desarrollo",
    baseDeDatos: { host: "localhost", puerto: 5432, usuario: "dev", contraseña: "dev" },
    logs: true,
    puerto: 3000,
  };
}
```

## Errores comunes (si aplica)

- **Intentar hacer declaration merging con `type`**: Solo las interfaces soportan merging. Si necesitas que un tipo se pueda extender en múltiples declaraciones, usa interface.
- **Usar `type` cuando una `interface` es más apropiada**: Para objetos que representan entidades y pueden necesitar herencia, prefiere interfaces. TypeScript las maneja mejor en mensajes de error y rendimiento de compilación.
- **Anidar excesivamente type aliases**: Un alias demasiado profundo puede hacer los mensajes de error ilegibles. Extrae sub-tipos nombrados en lugar de anidar inline.

## Recursos
- [TypeScript Handbook - Type Aliases](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases)
- [TypeScript Handbook - Interfaces vs Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)
