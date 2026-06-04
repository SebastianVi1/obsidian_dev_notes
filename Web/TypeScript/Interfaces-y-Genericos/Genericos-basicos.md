---
title: "Genéricos Básicos"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, genericos, reutilizacion, type-safety]
---

# Genéricos Básicos

## ¿Qué es?

Los genéricos son una forma de escribir código que funciona con cualquier tipo, manteniendo la seguridad de tipos. En lugar de usar `any` (que pierde toda la información de tipos), los genéricos capturan el tipo en el momento de uso y lo propagan a través del código, permitiendo que TypeScript verifique las operaciones correctamente.

La sintaxis usa `<>` para declarar parámetros de tipo. Por convención, se usan letras mayúsculas como `T` (Type), `U`, `V` para tipos genéricos, o nombres descriptivos como `TElemento` o `TClave`. Los genéricos funcionan a nivel de funciones, clases, interfaces y type aliases, y TypeScript puede inferirlos automáticamente en la mayoría de los casos sin necesidad de especificarlos explícitamente.

El poder real de los genéricos se manifiesta al crear estructuras de datos reutilizables (pilas, colas, árboles), funciones utilitarias (identidad, mapeo, filtrado), y wrappers para APIs donde el tipo de dato subyacente varía pero la lógica de manejo es idéntica.

## Sintaxis

```typescript
// Función genérica — T se infiere del argumento
function identidad<T>(valor: T): T {
  return valor;
}

// Uso con inferencia automática
const texto = identidad("hola");      // T = string
const numero = identidad(42);         // T = number

// Uso con tipo explícito
const explicito = identidad<boolean>(true);

// Función genérica con array
function primerElemento<T>(arr: T[]): T | undefined {
  return arr[0];
}

const primero = primerElemento([1, 2, 3]); // number | undefined

// Múltiples parámetros de tipo
function emparejar<A, B>(a: A, b: B): [A, B] {
  return [a, b];
}

const par = emparejar("edad", 30); // [string, number]
```

## Ejemplo práctico

```typescript
// Repositorio genérico para operaciones CRUD
interface Entidad {
  id: string;
}

class Repositorio<T extends Entidad> {
  private items: Map<string, T> = new Map();

  crear(item: T): T {
    this.items.set(item.id, item);
    return item;
  }

  obtener(id: string): T | undefined {
    return this.items.get(id);
  }

  actualizar(id: string, cambios: Partial<T>): T | undefined {
    const existente = this.items.get(id);
    if (!existente) return undefined;
    const actualizado = { ...existente, ...cambios };
    this.items.set(id, actualizado);
    return actualizado;
  }

  eliminar(id: string): boolean {
    return this.items.delete(id);
  }

  listar(): T[] {
    return Array.from(this.items.values());
  }
}

// Uso con tipos concretos
interface Producto extends Entidad {
  nombre: string;
  precio: number;
}

const repoProductos = new Repositorio<Producto>();
repoProductos.crear({ id: "p-1", nombre: "Laptop", precio: 999 });
const producto = repoProductos.obtener("p-1"); // Producto | undefined
```

## Errores comunes (si aplica)

- **Abusar de genéricos donde no se necesitan**: Si una función siempre trabaja con `string`, no la hagas genérica. Los genéricos añaden complejidad solo justificada cuando hay reutilización real.
- **Olvidar restricciones en genéricos**: Sin `extends`, no puedes acceder a propiedades del tipo. Si necesitas `T.nombre`, añade `T extends { nombre: string }`.
- **Confundir genéricos con `any`**: `any` desactiva el sistema de tipos; los genéricos lo preservan. Una función genérica te obliga a tratar `T` de forma segura.

## Recursos
- [TypeScript Handbook - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook - Hello World of Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html#hello-world-of-generics)
