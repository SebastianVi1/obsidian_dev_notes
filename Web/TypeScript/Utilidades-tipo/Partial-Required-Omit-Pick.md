---
title: "Partial, Required, Omit y Pick"
categoria: TypeScript
subcategoria: Utilidades-tipo
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, partial, required, omit, pick, utility-types]
---

# Partial, Required, Omit y Pick

## ¿Qué es?

Estos cuatro tipos utilitarios son los más usados para transformar interfaces y type aliases sin reescribir sus definiciones. Vienen incluidos en TypeScript (no requieren importación) y son fundamentales para operaciones CRUD, formularios, y APIs donde necesitas versiones modificadas de tipos existentes.

`Partial<T>` convierte todas las propiedades de `T` en opcionales. Es ideal para funciones de actualización donde solo se envían los campos modificados. Internamente se implementa como un mapped type: `{ [K in keyof T]?: T[K] }`.

`Required<T>` es el opuesto de `Partial`: convierte todas las propiedades opcionales en obligatorias. Útil cuando necesitas la versión completa de un tipo que tiene campos opcionales, como al serializar una entidad para guardarla en base de datos.

`Pick<T, K>` crea un nuevo tipo seleccionando solo las propiedades `K` de `T`. Permite extraer subconjuntos de un tipo grande, útil para DTOs, respuestas de API recortadas, o permisos de acceso por rol.

`Omit<T, K>` es el complemento de `Pick`: crea un tipo excluyendo las propiedades `K` de `T`. Es más legible que `Pick<T, Exclude<keyof T, K>>` y es útil cuando es más fácil listar lo que quieres quitar que lo que quieres mantener.

## Sintaxis

```typescript
interface Usuario {
  id: string;
  nombre: string;
  email: string;
  edad?: number;
  bio?: string;
}

// Partial — todas las propiedades se vuelven opcionales
type ActualizacionUsuario = Partial<Usuario>;
// { id?: string; nombre?: string; email?: string; edad?: number; bio?: string }

// Required — todas las propiedades se vuelven obligatorias
type UsuarioCompleto = Required<Usuario>;
// { id: string; nombre: string; email: string; edad: number; bio: string }

// Pick — selecciona solo ciertas propiedades
type PerfilPublico = Pick<Usuario, "nombre" | "bio">;
// { nombre: string; bio?: string }

// Omit — excluye ciertas propiedades
type UsuarioSinID = Omit<Usuario, "id">;
// { nombre: string; email: string; edad?: number; bio?: string }
```

## Ejemplo práctico

```typescript
// API de actualización con Partial y Pick
interface Producto {
  id: string;
  nombre: string;
  precio: number;
  descripcion: string;
  categoria: string;
  stock: number;
  fechaCreacion: Date;
  fechaActualizacion: Date;
}

// Lo que el cliente puede enviar al crear (sin id ni fechas)
type CrearProductoDTO = Omit<Producto, "id" | "fechaCreacion" | "fechaActualizacion">;

// Lo que el cliente puede enviar al actualizar (todo opcional, sin id ni fechas)
type ActualizarProductoDTO = Partial<Omit<Producto, "id" | "fechaCreacion" | "fechaActualizacion">>;

// Lo que se devuelve en el listado (datos resumidos)
type ProductoResumen = Pick<Producto, "id" | "nombre" | "precio" | "categoria">;

// Lo que se necesita para el inventario (todo obligatorio)
type ProductoInventario = Required<Pick<Producto, "id" | "stock">>;

class ServicioProductos {
  crear(dto: CrearProductoDTO): Producto {
    const ahora = new Date();
    return {
      id: crypto.randomUUID(),
      ...dto,
      fechaCreacion: ahora,
      fechaActualizacion: ahora,
    };
  }

  actualizar(id: string, dto: ActualizarProductoDTO): Producto | null {
    const producto = this.obtenerPorId(id);
    if (!producto) return null;
    return { ...producto, ...dto, fechaActualizacion: new Date() };
  }

  listarResumen(): ProductoResumen[] {
    return this.productos.map(({ id, nombre, precio, categoria }) => ({
      id, nombre, precio, categoria,
    }));
  }

  private productos: Producto[] = [];
  private obtenerPorId(id: string): Producto | undefined {
    return this.productos.find(p => p.id === id);
  }
}
```

## Errores comunes (si aplica)

- **Usar `Partial<T>` en respuestas de API**: No sabes qué campos vienen realmente. Usa `Partial<T>` solo para los datos que envías al servidor; para lo que recibes, valida en runtime.
- **`Omit<T, K>` donde `K` no es clave de `T`**: TypeScript no da error, simplemente ignora las claves no existentes. Verifica que `K` sea una clave válida para evitar omisiones silenciosas.
- **Combinar `Pick` y `Omit` innecesariamente**: `Omit<T, "a" | "b">` es más legible que `Pick<T, Exclude<keyof T, "a" | "b">>`.

## Recursos
- [TypeScript Handbook - Utility Types - Partial](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)
- [TypeScript Handbook - Utility Types - Required](https://www.typescriptlang.org/docs/handbook/utility-types.html#requiredtype)
- [TypeScript Handbook - Utility Types - Pick](https://www.typescriptlang.org/docs/handbook/utility-types.html#picktype-keys)
- [TypeScript Handbook - Utility Types - Omit](https://www.typescriptlang.org/docs/handbook/utility-types.html#omittype-keys)
