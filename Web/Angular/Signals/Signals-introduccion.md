---
title: "Signals: introducción"
categoria: Angular
subcategoria: Signals
nivel: intermedio
fecha: 2026-06-03
tags: [angular, signals, signal, computed, effect, reactividad, zoneless]
---

# Signals: introducción

## ¿Qué es?

Signals es el nuevo sistema de reactividad fina introducido en Angular 16+ que permite rastrear cambios de estado a nivel granular, sin depender de Zone.js para la detección de cambios. Una `signal` es un contenedor reactivo que notifica a los consumidores (templates, computed signals, effects) cuando su valor cambia, permitiendo actualizaciones precisas y eficientes.

Las tres primitivas principales son: `signal(initialValue)` — crea un valor reactivo escribible con métodos `.set()`, `.update()` y `.mutate()` (este último para mutación interna de objetos/arrays); `computed(() => derived)` — deriva un valor reactivo que se recalcula automáticamente cuando sus dependencias cambian (es lazy y memoizado); `effect(() => { ... })` — ejecuta efectos secundarios (logs, sincronización con localStorage, llamadas a APIs) cada vez que las signals leídas dentro cambian.

Las signals ofrecen varias ventajas sobre la detección de cambios tradicional con Zone.js: actualizaciones más rápidas y predecibles (solo se re-evalúan los templates que dependen de signals que cambiaron), mejor integración con programación funcional, y la base para el futuro zoneless change detection. En Angular 17+, las signals son estables y se recomiendan para nuevo código.

## Sintaxis

```typescript
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-contador',
  standalone: true,
  template: `
    <p>Contador: {{ contador() }}</p>
    <p>Doble: {{ doble() }}</p>
    <button (click)="incrementar()">+</button>
  `
})
export class ContadorComponent {
  // Signal escribible
  contador = signal(0);

  // Signal computada (derivada, solo lectura, memoizada)
  doble = computed(() => this.contador() * 2);

  constructor() {
    // Effect: efecto secundario reactivo
    effect(() => {
      console.log(`Contador cambió a: ${this.contador()}`);
      // Se ejecuta cada vez que contador() cambia
    });
  }

  incrementar(): void {
    this.contador.update(c => c + 1);
  }
}
```

## Ejemplo práctico

```typescript
// Carrito de compras con signals
@Component({
  selector: 'app-carrito',
  standalone: true,
  template: `
    @for (item of items(); track item.id) {
      <div>
        <span>{{ item.nombre }} - {{ item.precio | currency }}</span>
        <button (click)="remover(item.id)">Quitar</button>
      </div>
    }
    <strong>Total: {{ total() | currency }}</strong>
    <p>Items: {{ cantidad() }}</p>
  `
})
export class CarritoComponent {
  items = signal<CartItem[]>([
    { id: 1, nombre: 'Laptop', precio: 999 },
    { id: 2, nombre: 'Mouse', precio: 49 }
  ]);

  // Computed: cantidad derivada de items
  cantidad = computed(() => this.items().length);

  // Computed: total derivado de items
  total = computed(() =>
    this.items().reduce((sum, item) => sum + item.precio, 0)
  );

  constructor() {
    // Persistencia automática con effect
    effect(() => {
      localStorage.setItem('carrito', JSON.stringify(this.items()));
    });
  }

  remover(id: number): void {
    this.items.update(items => items.filter(i => i.id !== id));
  }
}
```

## Errores comunes

- **Usar signals en lugares inapropiados**: Las signals no deben usarse como reemplazo de todos los Observables. Para flujos asíncronos complejos (websockets, eventos multi-valor), RxJS sigue siendo más adecuado.
- **Mutaciones no detectadas con `.set()` en lugar de `.mutate()`**: `signal([1,2,3]).set(arr => arr.push(4))` no funciona porque `.set()` espera un nuevo valor. Usar `.mutate(arr => arr.push(4))` para mutación in-place o `.update(arr => [...arr, 4])` para inmutabilidad.
- **Leer signals dentro de computed sin que Angular las rastree**: Dentro de `computed()`, Angular rastrea automáticamente las dependencias. Fuera de ese contexto, usar `untracked()` para lecturas que no deben generar dependencias.

## Recursos
- [Angular Docs — Signals](https://angular.dev/guide/signals)
- [Angular Docs — computed()](https://angular.dev/api/core/computed)
