---
title: "Módulos NgModules"
categoria: Angular
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [angular, ngmodule, standalone, declarations, imports, providers]
---

# Módulos NgModules

## ¿Qué es?

Los NgModules son la forma tradicional de organizar una aplicación Angular en bloques funcionales cohesivos. Un NgModule es una clase decorada con `@NgModule` que declara qué componentes, directivas y pipes pertenecen al módulo, qué otros módulos se necesitan (imports), y qué servicios se proveen (providers). El módulo raíz (`AppModule`) se encarga de arrancar la aplicación mediante la propiedad `bootstrap`.

Desde Angular 15, los **standalone components** representan una alternativa moderna que elimina la necesidad de declarar componentes dentro de NgModules. Un componente standalone puede importar directamente otros componentes, directivas y pipes sin pasar por un módulo intermediario. Esta evolución simplifica el árbol de dependencias y facilita el tree-shaking.

Aunque `standalone: true` es el enfoque recomendado para nuevas aplicaciones, los NgModules siguen siendo relevantes para organizar conjuntos relacionados (como `FormsModule` o `HttpClientModule`), lazy loading, y para aplicaciones legacy que migran progresivamente.

## Sintaxis

```typescript
// NgModule tradicional
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

@NgModule({
  declarations: [MiComponente, MiDirectiva, MiPipe],
  imports: [CommonModule, FormsModule],
  providers: [MiServicio],
  exports: [MiComponente],
  bootstrap: [AppComponent]
})
export class MiModule {}

// Standalone component (alternativa moderna)
import { Component } from '@angular/core';

@Component({
  selector: 'app-mi-componente',
  standalone: true,
  imports: [CommonModule, FormsModule],
  template: `<p>Componente standalone</p>`
})
export class MiComponente {}
```

## Ejemplo práctico

```typescript
// app.config.ts — Configuración standalone sin AppModule
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes)
  ]
};

// main.ts — Bootstrap sin AppModule
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig)
  .catch(err => console.error(err));
```

## Errores comunes

- **Olvidar declarar componentes**: Si un componente no está en `declarations` de un NgModule ni es standalone, Angular lanza `is not a known element`.
- **Importar módulos en lugar de standalone components**: En standalone, cada componente importa solo lo que necesita; no se heredan imports del módulo padre.
- **Exportar servicios innecesariamente**: Los servicios se proveen con `providedIn: 'root'`, no necesitan estar en exports.

## Recursos
- [Angular Docs — NgModules](https://angular.dev/guide/ngmodules)
- [Angular Docs — Standalone Components](https://angular.dev/guide/standalone-components)
