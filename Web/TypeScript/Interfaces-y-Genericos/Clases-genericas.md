---
title: "Clases Genéricas"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, genericos, clases, poo]
---

# Clases Genéricas

## ¿Qué es?

Las clases genéricas son clases que operan sobre un tipo parametrizado, permitiendo crear estructuras de datos y servicios que funcionan con cualquier tipo manteniendo la seguridad. Al igual que las funciones genéricas, las clases genéricas capturan el tipo en el momento de la instanciación y lo aplican consistentemente en todas sus propiedades y métodos.

Los parámetros de tipo en clases pueden tener restricciones (`extends`) y valores por defecto. A diferencia de las funciones, TypeScript no puede inferir los parámetros de tipo de una clase a partir del constructor; debes especificarlos explícitamente al instanciar (`new MiClase<Tipo>()`) o confiar en que el constructor reciba argumentos que permitan la inferencia.

Las clases genéricas pueden extender otras clases genéricas, implementar interfaces genéricas, y tener métodos estáticos (aunque los métodos estáticos no pueden acceder al parámetro de tipo de la instancia). Son la base de patrones como repositorios, colecciones tipadas, builders, y sistemas de eventos con tipos seguros.

## Sintaxis

```typescript
// Clase genérica básica
class Caja<T> {
  private contenido: T;

  constructor(valor: T) {
    this.contenido = valor;
  }

  obtener(): T {
    return this.contenido;
  }

  guardar(valor: T): void {
    this.contenido = valor;
  }
}

const cajaTexto = new Caja("hola");   // Caja<string>
const cajaNumero = new Caja(42);      // Caja<number>

// Clase genérica con restricción
class RepositorioRemoto<T extends { id: string }> {
  private cache = new Map<string, T>();

  async obtener(id: string): Promise<T | null> {
    if (this.cache.has(id)) return this.cache.get(id)!;
    // Simulación de fetch remoto
    await new Promise(r => setTimeout(r, 100));
    return null;
  }

  guardarLocal(item: T): void {
    this.cache.set(item.id, item);
  }
}

// Herencia genérica
class ColeccionContada<T> extends Caja<T[]> {
  contar(): number {
    return this.obtener().length;
  }
}
```

## Ejemplo práctico

```typescript
// Sistema de eventos tipado con clase genérica
type Oyente<T> = (datos: T) => void;

class BusEventos<Eventos extends Record<string, unknown>> {
  private oyentes = new Map<keyof Eventos, Set<Oyente<unknown>>>();

  suscribir<E extends keyof Eventos>(
    evento: E,
    callback: Oyente<Eventos[E]>
  ): () => void {
    if (!this.oyentes.has(evento)) {
      this.oyentes.set(evento, new Set());
    }
    this.oyentes.get(evento)!.add(callback as Oyente<unknown>);

    // Retorna función para cancelar suscripción
    return () => this.oyentes.get(evento)?.delete(callback as Oyente<unknown>);
  }

  emitir<E extends keyof Eventos>(evento: E, datos: Eventos[E]): void {
    this.oyentes.get(evento)?.forEach(cb => cb(datos));
  }
}

// Definición de eventos
type EventosApp = {
  usuarioLogin: { email: string; timestamp: number };
  usuarioLogout: { email: string };
  notificacion: { titulo: string; mensaje: string; tipo: "info" | "error" };
};

const bus = new BusEventos<EventosApp>();

// Suscripción con tipos completamente inferidos
const cancelar = bus.suscribir("usuarioLogin", (datos) => {
  console.log(`Login: ${datos.email} a las ${new Date(datos.timestamp)}`);
  // datos es { email: string; timestamp: number }
});

bus.emitir("usuarioLogin", { email: "ana@test.com", timestamp: Date.now() });
```

## Errores comunes (si aplica)

- **Métodos estáticos intentando usar `T` de la instancia**: Los métodos estáticos pertenecen a la clase, no a la instancia. Si necesitas un tipo genérico en un método estático, decláralo en el propio método: `static crear<T>(...): MiClase<T>`.
- **Instanciar sin especificar el tipo cuando el constructor no recibe argumentos**: `new Caja()` sin inferencia infiere `unknown`. Si tienes un constructor sin parámetros, proporciona un valor por defecto: `class Caja<T = string>`.
- **Genéricos en propiedades de clase que mutan**: Si una propiedad es `items: T[]` y expones métodos que mutan ese array, los consumidores pueden introducir valores incorrectos. Usa `readonly` o métodos controlados.

## Recursos
- [TypeScript Handbook - Generic Classes](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-classes)
- [TypeScript Handbook - Class Members](https://www.typescriptlang.org/docs/handbook/2/classes.html)
