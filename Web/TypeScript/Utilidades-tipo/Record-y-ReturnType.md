---
title: "Record y ReturnType"
categoria: TypeScript
subcategoria: Utilidades-tipo
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, record, returntype, utility-types]
---

# Record y ReturnType

## ¿Qué es?

`Record<K, V>` es un tipo utilitario que construye un objeto cuyas claves son del tipo `K` y cuyos valores son del tipo `V`. Es una alternativa concisa a `{ [key: string]: V }` pero con claves tipadas explícitamente, lo que permite crear mapas, diccionarios, y tablas de búsqueda con claves de unión de literales. Su implementación es `{ [P in K]: V }`.

`Record` es especialmente potente cuando `K` es una unión de string literals, ya que obliga a que todas las claves estén presentes, proporcionando verificación exhaustiva. Por ejemplo, `Record<"rojo" | "verde" | "azul", string>` requiere que el objeto tenga exactamente esas tres propiedades.

`ReturnType<T>` extrae el tipo de retorno de una función. Es útil para obtener el tipo de una función sin necesidad de duplicar manualmente su interfaz de retorno, especialmente con funciones de terceros cuyo tipo de retorno puede cambiar. Internamente usa `infer`: `T extends (...args: any[]) => infer R ? R : never`.

Ambos tipos se complementan bien: `Record` para definir la forma de datos estructurados, y `ReturnType` para capturar y reutilizar tipos de retorno inferidos de funciones existentes, manteniendo una sola fuente de verdad.

## Sintaxis

```typescript
// Record — diccionario tipado
type Frutas = "manzana" | "pera" | "uva";
type PreciosFrutas = Record<Frutas, number>;
// { manzana: number; pera: number; uva: number }

const precios: PreciosFrutas = {
  manzana: 2.5,
  pera: 3.0,
  uva: 4.0,
};

// Record con unión de claves de otro tipo
type Rol = "admin" | "editor" | "lector";
type PermisosPorRol = Record<Rol, string[]>;

// ReturnType — capturar tipo de retorno
function crearUsuario(nombre: string, email: string) {
  return { id: crypto.randomUUID(), nombre, email, fecha: new Date() };
}

type Usuario = ReturnType<typeof crearUsuario>;
// { id: string; nombre: string; email: string; fecha: Date }

// ReturnType con funciones genéricas
function obtenerDato<T>(): T | null {
  return null;
}
type Resultado = ReturnType<typeof obtenerDato<number>>;
// number | null
```

## Ejemplo práctico

```typescript
// Sistema de internacionalización con Record
type Idioma = "es" | "en" | "pt";
type ClaveMensaje = "saludo" | "despedida" | "error";

type Traducciones = Record<Idioma, Record<ClaveMensaje, string>>;

const TRADUCCIONES: Traducciones = {
  es: {
    saludo: "¡Hola!",
    despedida: "¡Adiós!",
    error: "Ha ocurrido un error",
  },
  en: {
    saludo: "Hello!",
    despedida: "Goodbye!",
    error: "An error occurred",
  },
  pt: {
    saludo: "Olá!",
    despedida: "Tchau!",
    error: "Ocorreu um erro",
  },
};

function traducir(idioma: Idioma, clave: ClaveMensaje): string {
  return TRADUCCIONES[idioma][clave];
}

// Uso de ReturnType con factory functions
function crearConexion(config: { host: string; puerto: number }) {
  return {
    host: config.host,
    puerto: config.puerto,
    conectado: false,
    conectar() { this.conectado = true; },
    desconectar() { this.conectado = false; },
    consultar(sql: string): unknown[] {
      return [];
    },
  };
}

// Extraemos el tipo sin duplicarlo
type Conexion = ReturnType<typeof crearConexion>;

class PoolConexiones {
  private conexiones: Conexion[] = [];

  agregar(config: { host: string; puerto: number }): Conexion {
    const conn = crearConexion(config);
    this.conexiones.push(conn);
    return conn;
  }

  obtenerConectadas(): Conexion[] {
    return this.conexiones.filter(c => c.conectado);
  }
}
```

## Errores comunes (si aplica)

- **Usar `string` como clave en `Record<string, T>`**: No hay error, pero pierdes el autocompletado y la verificación exhaustiva. Prefiere uniones de literales cuando sea posible.
- **`ReturnType` sobre sobrecargas**: `ReturnType` solo captura el tipo de retorno de la última firma de sobrecarga (la de implementación, normalmente menos específica). Para obtener el tipo de una sobrecarga concreta, usa `ReturnType<typeof fn>` con cuidado.
- **Crear `Record` con claves opcionales**: `Record` siempre requiere todas las claves. Si necesitas un subconjunto opcional, usa `Partial<Record<K, V>>` o un mapped type manual.

## Recursos
- [TypeScript Handbook - Utility Types - Record](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)
- [TypeScript Handbook - Utility Types - ReturnType](https://www.typescriptlang.org/docs/handbook/utility-types.html#returntypetype)
- [TypeScript Handbook - Conditional Types - infer](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#inferring-within-conditional-types)
