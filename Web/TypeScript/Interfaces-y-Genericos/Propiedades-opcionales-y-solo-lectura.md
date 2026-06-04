---
title: "Propiedades Opcionales y Solo Lectura"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: basico
fecha: 2026-06-03
tags: [typescript, optional, readonly, propiedades, interfaces]
---

# Propiedades Opcionales y Solo Lectura

## ¿Qué es?

Las propiedades opcionales se marcan con `?` y permiten que un objeto no incluya ese campo sin generar un error de tipo. Internamente, TypeScript trata una propiedad opcional como `tipo | undefined`, lo que significa que al acceder a ella debes verificar su existencia antes de usarla. Son ideales para modelar configuraciones parciales, objetos de actualización (donde solo se envían los campos modificados), y formularios con campos no obligatorios.

Las propiedades de solo lectura se marcan con la palabra clave `readonly` y previenen que la propiedad sea reasignada después de su inicialización. Esto no hace que el objeto sea inmutable (si la propiedad es un array u objeto, su interior puede modificarse), pero sí impide la reasignación directa. El modificador `readonly` existe en interfaces, types, y clases, y su versión para arrays es `ReadonlyArray<T>`.

Ambos modificadores pueden combinarse: `readonly propiedad?: Tipo` crea una propiedad que, si existe, no puede ser reasignada. Esto es común en configuraciones inmutables y tipos de solo lectura. El tipo utilitario `Readonly<T>` convierte todas las propiedades de un tipo en `readonly`, y `Partial<T>` las convierte todas en opcionales.

## Sintaxis

```typescript
// Propiedades opcionales
interface Configuracion {
  tema: string;
  idioma?: string;              // Opcional
  notificaciones?: boolean;      // Opcional
}

// Propiedades readonly
interface Usuario {
  readonly id: string;
  nombre: string;
  readonly fechaCreacion: Date;
}

// Combinación: opcional y readonly
interface Articulo {
  readonly id: string;
  titulo: string;
  readonly fechaPublicacion?: Date; // Si se asigna, no se puede cambiar
}

// Readonly array
const numeros: readonly number[] = [1, 2, 3];
// numeros.push(4); // Error: propiedad 'push' no existe en 'readonly number[]'
```

## Ejemplo práctico

```typescript
// Sistema de actualización parcial con propiedades opcionales
interface PerfilUsuario {
  readonly id: string;
  nombre: string;
  email: string;
  biografia?: string;
  readonly fechaRegistro: Date;
}

// Solo necesitas enviar los campos que cambian
type ActualizacionPerfil = Partial<Omit<PerfilUsuario, "id" | "fechaRegistro">>;

function actualizarPerfil(id: string, cambios: ActualizacionPerfil): PerfilUsuario {
  const perfilActual = obtenerPerfil(id); // Simulación de BD
  const actualizado: PerfilUsuario = {
    ...perfilActual,
    ...cambios,
    // id y fechaRegistro se preservan del original gracias a readonly + Omit
  };
  return actualizado;
}

// Uso — solo envías lo que cambia
actualizarPerfil("user-1", { biografia: "Desarrolladora full-stack" });
actualizarPerfil("user-1", { nombre: "Ana Martínez", email: "ana@nuevo.com" });
// Error: no puedes modificar id ni fechaRegistro
// actualizarPerfil("user-1", { id: "otro" }); // Error de tipo
```

## Errores comunes (si aplica)

- **Asumir que `readonly` hace el objeto inmutable**: `readonly` solo impide la reasignación. Si la propiedad es un objeto, sus propiedades internas siguen siendo mutables. Para inmutabilidad profunda, usa `as const` o librerías como Immutable.js.
- **No verificar opcionales antes de usar**: Acceder a `objeto.propiedadOpcional?.subpropiedad` sin optional chaining causa error si la propiedad es `undefined`. Usa `?.` y `??` para acceso seguro.
- **Olvidar que `readonly` arrays no tienen métodos mutables**: Métodos como `push`, `pop`, `splice` no existen en `readonly T[]`. Usa métodos que retornan nuevos arrays (`map`, `filter`, `concat`).

## Recursos
- [TypeScript Handbook - Optional Properties](https://www.typescriptlang.org/docs/handbook/2/objects.html#optional-properties)
- [TypeScript Handbook - readonly Properties](https://www.typescriptlang.org/docs/handbook/2/objects.html#readonly-properties)
- [TypeScript Handbook - ReadonlyArray](https://www.typescriptlang.org/docs/handbook/2/objects.html#the-readonlyarray-type)
