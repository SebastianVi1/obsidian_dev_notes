---
title: "Binding de datos en Angular"
categoria: Angular
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [angular, binding, interpolation, property-binding, event-binding, two-way-binding]
---

# Binding de datos en Angular

## ¿Qué es?

El binding de datos es el mecanismo que permite sincronizar el modelo (la clase TypeScript del componente) con la vista (el template HTML). Angular proporciona cuatro tipos principales de data binding: interpolación (`{{ }}`), property binding (`[]`), event binding (`()`) y two-way binding (`[()]`). Estos bindings permiten que los datos fluyan en una o ambas direcciones entre el componente y el DOM.

La interpolación y el property binding envían datos desde el componente hacia la vista (one-way), mientras que el event binding envía datos desde la vista hacia el componente. El two-way binding combina ambos para mantener sincronizados un valor en ambas direcciones, comúnmente usado con `ngModel` en formularios.

Angular realiza change detection automática para actualizar la vista cuando cambian los datos del componente. Con Zone.js, cualquier evento asíncrono dispara la detección de cambios. Desde Angular 17, con zoneless change detection y signals, el cambio es más fino y eficiente.

## Sintaxis

```typescript
@Component({
  selector: 'app-binding-demo',
  standalone: true,
  template: `
    <!-- Interpolación: componente → vista -->
    <h2>{{ titulo }}</h2>

    <!-- Property binding: componente → vista (atributo) -->
    <img [src]="urlImagen" [alt]="descripcion" />

    <!-- Event binding: vista → componente -->
    <button (click)="onClick()">Clic aquí</button>

    <!-- Two-way binding: bidireccional -->
    <input [(ngModel)]="nombre" />
    <p>Nombre: {{ nombre }}</p>
  `
})
export class BindingDemoComponent {
  titulo = 'Data Binding en Angular';
  urlImagen = '/assets/logo.png';
  descripcion = 'Logo de Angular';
  nombre = '';

  onClick() { this.titulo = '¡Clic recibido!'; }
}
```

## Ejemplo práctico

```typescript
// Componente con signals y event binding moderno
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-contador',
  standalone: true,
  template: `
    <p>Contador: {{ contador() }}</p>
    <button (click)="incrementar()">+</button>
    <button (click)="decrementar()">-</button>
  `
})
export class ContadorComponent {
  contador = signal(0);

  incrementar() { this.contador.update(c => c + 1); }
  decrementar() { this.contador.update(c => c - 1); }
}
```

## Errores comunes

- **Confundir atributo con propiedad**: `[attr.href]` asigna el atributo HTML, mientras que `[href]` asigna la propiedad del elemento.
- **Olvidar el `$event` en event binding**: `(input)="procesar($event)"` es necesario si se necesita acceder al objeto del evento.
- **Usar two-way binding sin FormsModule**: `[(ngModel)]` requiere importar `FormsModule`.

## Recursos
- [Angular Docs — Binding Syntax](https://angular.dev/guide/templates/binding)
- [Angular Docs — Two-way binding](https://angular.dev/guide/templates/two-way-binding)
