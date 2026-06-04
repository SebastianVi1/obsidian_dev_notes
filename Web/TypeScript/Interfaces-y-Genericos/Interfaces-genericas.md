---
title: "Interfaces Genéricas"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, genericos, interfaces, contratos]
---

# Interfaces Genéricas

## ¿Qué es?

Las interfaces genéricas definen contratos que incluyen parámetros de tipo, permitiendo que una misma interfaz describa múltiples formas según el tipo concreto que se le proporcione. Son fundamentales para tipar APIs de bibliotecas, estructuras de datos, y patrones como repositorios o estrategias.

A diferencia de las funciones genéricas, donde el parámetro de tipo suele inferirse, las interfaces genéricas normalmente requieren que el tipo se especifique al declarar una variable o al implementar la interfaz en una clase. Sin embargo, en contextos como parámetros de funciones o retornos, TypeScript puede inferir el tipo de la interfaz genérica a partir del uso.

Las interfaces genéricas pueden extender otras interfaces genéricas, preservando o refinando los parámetros de tipo. También pueden combinarse con `keyof` y tipos indexados (`T[K]`) para crear contratos altamente expresivos que describan relaciones precisas entre tipos, como "un objeto que tiene un método para obtener un valor por clave".

## Sintaxis

```typescript
// Interfaz genérica básica
interface Par<T, U> {
  primero: T;
  segundo: U;
}

const parNumerico: Par<number, string> = { primero: 1, segundo: "uno" };

// Interfaz genérica con restricción
interface Comparable<T> {
  comparar(otro: T): number;
}

// Interfaz genérica para repositorio
interface Repositorio<T> {
  obtenerPorId(id: string): Promise<T | null>;
  listar(): Promise<T[]>;
  guardar(item: T): Promise<T>;
  eliminar(id: string): Promise<boolean>;
}

// Herencia de interfaz genérica
interface RepositorioConCache<T> extends Repositorio<T> {
  invalidarCache(): void;
  estaEnCache(id: string): boolean;
}

// Interfaz con método genérico (el tipo se infiere por llamada)
interface Serializador {
  serializar<T>(valor: T): string;
  deserializar<T>(texto: string): T;
}
```

## Ejemplo práctico

```typescript
// Sistema de tablas tipado con interfaces genéricas
interface Columna<T> {
  nombre: string;
  tipo: string;
  valorPorDefecto?: T;
  validar(valor: T): string | null;
}

interface EsquemaTabla<T> {
  nombre: string;
  columnas: { [K in keyof T]: Columna<T[K]> };
}

class Tabla<T extends Record<string, unknown>> {
  constructor(private esquema: EsquemaTabla<T>) {}

  validarFila(fila: T): Partial<Record<keyof T, string>> {
    const errores: Partial<Record<keyof T, string>> = {};

    for (const clave in this.esquema.columnas) {
      const columna = this.esquema.columnas[clave];
      const error = columna.validar(fila[clave]);
      if (error) errores[clave] = error;
    }

    return errores;
  }

  obtenerColumnas(): (keyof T)[] {
    return Object.keys(this.esquema.columnas) as (keyof T)[];
  }
}

// Definición de esquema concreto
interface FilaUsuario {
  nombre: string;
  edad: number;
  email: string;
}

const esquemaUsuarios: EsquemaTabla<FilaUsuario> = {
  nombre: "usuarios",
  columnas: {
    nombre: {
      nombre: "nombre",
      tipo: "VARCHAR",
      validar: (v) => v.length > 0 ? null : "Nombre requerido",
    },
    edad: {
      nombre: "edad",
      tipo: "INTEGER",
      validar: (v) => v >= 0 ? null : "Edad no puede ser negativa",
    },
    email: {
      nombre: "email",
      tipo: "VARCHAR",
      validar: (v) => v.includes("@") ? null : "Email inválido",
    },
  },
};

const tablaUsuarios = new Tabla(esquemaUsuarios);
const errores = tablaUsuarios.validarFila({
  nombre: "",
  edad: -5,
  email: "invalido",
});
// { nombre: "Nombre requerido", edad: "Edad no puede ser negativa", email: "Email inválido" }
```

## Errores comunes (si aplica)

- **Declarar una variable con interfaz genérica sin especificar el tipo**: `let repo: Repositorio` sin `<T>` infiere `unknown` o causa error. Siempre especifica el tipo: `Repositorio<Usuario>`.
- **Confundir interfaz genérica con método genérico**: `interface Foo<T> { bar(): T }` — `T` pertenece a la interfaz, se fija al declarar la variable. `interface Foo { bar<T>(): T }` — `T` pertenece al método, se infiere en cada llamada. Son conceptos distintos.
- **Sobrecarga de parámetros de tipo en interfaces**: Demasiados parámetros de tipo (>3) hacen la interfaz difícil de usar. Considera dividir en interfaces más pequeñas o usar tipos utilitarios derivados.

## Recursos
- [TypeScript Handbook - Generic Interfaces](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-interfaces)
- [TypeScript Handbook - Indexed Access Types](https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html)
