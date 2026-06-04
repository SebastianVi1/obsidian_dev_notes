---
title: "¿Qué es Angular?"
categoria: Angular
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [angular, typescript, spa, framework, opinionated, frontend]
---

# ¿Qué es Angular?

## ¿Qué es?

Angular es un framework de desarrollo web mantenido por Google, escrito en TypeScript, que permite construir aplicaciones de una sola página (SPA) de forma estructurada y escalable. A diferencia de bibliotecas como React (que se enfoca solo en la vista), Angular es un framework "opinionated" que provee soluciones integradas para routing, formularios, peticiones HTTP, animaciones y testing, todo dentro de una arquitectura basada en componentes.

La principal diferencia con React radica en que Angular impone una estructura y convenciones claras desde el inicio: usa TypeScript por defecto, tiene un sistema de inyección de dependencias incorporado, y ofrece two-way data binding nativo. Comparado con Vue, Angular es más pesado y complejo, pero ofrece mayores herramientas out-of-the-box para proyectos empresariales de gran escala.

Desde la versión 15, Angular promueve el uso de standalone components, eliminando la obligatoriedad de los NgModules tradicionales. Esto simplifica la configuración y hace que Angular sea más accesible para nuevos desarrolladores. La versión 17+ introduce signals y zoneless change detection, modernizando aún más el framework.

## Sintaxis

```typescript
// Componente standalone moderno (Angular 15+)
import { Component } from '@angular/core';

@Component({
  selector: 'app-saludo',
  standalone: true,
  template: `<h1>¡Hola, {{ nombre }}!</h1>`,
  styles: [`h1 { color: #1976d2; }`]
})
export class SaludoComponent {
  nombre = 'Angular';
}
```

## Ejemplo práctico

```typescript
// app.component.ts — Componente raíz con standalone y signals
import { Component, signal } from '@angular/core';
import { SaludoComponent } from './saludo.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [SaludoComponent],
  template: `
    <app-saludo />
    <button (click)="cambiarNombre()">Cambiar nombre</button>
  `
})
export class AppComponent {
  readonly contador = signal(0);

  cambiarNombre() {
    this.contador.update(c => c + 1);
  }
}
```

## Errores comunes

- **Confundir Angular con AngularJS**: AngularJS (v1.x) es un framework completamente distinto. Angular (v2+) es una reescritura total incompatible.
- **Declarar componentes sin standalone ni NgModule**: Si `standalone: true` no está presente y tampoco se declara en un NgModule, el componente no funcionará.

## Recursos
- [Angular Docs — ¿Qué es Angular?](https://angular.dev/overview)
- [Angular Docs — Conceptos básicos](https://angular.dev/essentials)
