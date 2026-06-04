---
title: "Componentes: creación y configuración"
categoria: Angular
subcategoria: Componentes
nivel: basico
fecha: 2026-06-03
tags: [angular, componentes, component, selector, template, standalone]
---

# Componentes: creación y configuración

## ¿Qué es?

Un componente en Angular es el bloque fundamental de construcción de la interfaz de usuario. Cada componente encapsula una parte de la UI, su lógica asociada (clase TypeScript) y sus estilos. Las aplicaciones Angular modernas se construyen como un árbol de componentes, donde el componente raíz (`AppComponent`) contiene otros componentes anidados.

La configuración de un componente se realiza mediante el decorador `@Component`, que define metadatos como `selector` (el nombre del elemento HTML personalizado), `template` o `templateUrl` (la plantilla HTML), `styleUrls` o `styles` (los estilos), y `standalone: true` (desde Angular 15, indica que el componente no necesita un NgModule para funcionar). También se pueden definir `imports` para declarar dependencias directas.

Los componentes standalone representan el enfoque moderno recomendado. Eliminan la sobrecarga de los NgModules, permiten imports explícitos y finos, y mejoran el tree-shaking durante el build. Todo componente nuevo debería ser standalone a menos que exista una razón específica para usar módulos.

## Sintaxis

```typescript
// Componente standalone básico
import { Component } from '@angular/core';

@Component({
  selector: 'app-tarjeta',
  standalone: true,
  template: `
    <div class="tarjeta">
      <h3>{{ titulo }}</h3>
      <ng-content />
    </div>
  `,
  styles: [`
    .tarjeta {
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 16px;
    }
  `]
})
export class TarjetaComponent {
  titulo = 'Mi Tarjeta';
}
```

## Ejemplo práctico

```typescript
// Componente padre que usa el standalone
import { Component } from '@angular/core';
import { TarjetaComponent } from './tarjeta.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [TarjetaComponent],
  template: `
    <app-tarjeta>
      <p>Contenido proyectado dentro de la tarjeta</p>
    </app-tarjeta>
  `
})
export class AppComponent {}

// main.ts — Bootstrap de la aplicación standalone
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';

bootstrapApplication(AppComponent).catch(err => console.error(err));
```

## Errores comunes

- **Olvidar `standalone: true`**: El componente no será reconocido si no está declarado en ningún NgModule.
- **Selector duplicado**: Dos componentes con el mismo selector causan errores de compilación difíciles de rastrear.
- **No importar dependencias en standalone**: Cada componente debe declarar en `imports` los pipes, directivas y otros componentes que usa directamente.

## Recursos
- [Angular Docs — Components](https://angular.dev/essentials/components)
- [Angular Docs — Standalone Components](https://angular.dev/guide/standalone-components)
