---
title: "Lazy Loading"
categoria: Angular
subcategoria: Routing
nivel: intermedio
fecha: 2026-06-03
tags: [angular, lazy-loading, loadcomponent, loadchildren, preloading, standalone]
---

# Lazy Loading

## ¿Qué es?

Lazy Loading es una estrategia de optimización que consiste en cargar los módulos o componentes solo cuando el usuario navega a ellos, en lugar de incluirlos en el bundle inicial. Esto reduce el tiempo de carga inicial (First Contentful Paint), disminuye el tamaño del bundle principal y mejora la experiencia de usuario, especialmente en aplicaciones grandes con muchas vistas.

En Angular, el lazy loading se implementa usando `loadComponent` (para componentes standalone) o `loadChildren` (para módulos con rutas hijas). Ambos usan sintaxis de importación dinámica `() => import('...').then(m => m.Componente)`, que le indica al bundler (esbuild o webpack) que genere un chunk separado para ese código.

Las **preloading strategies** permiten cargar módulos lazy en segundo plano después de que la aplicación se ha cargado. Angular incluye `PreloadAllModules` (carga todos los módulos lazy en background) y permite implementar estrategias personalizadas que priorizan ciertas rutas según lógica de negocio o condiciones de red.

## Sintaxis

```typescript
// app.routes.ts — Lazy loading de componentes standalone
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./dashboard/dashboard.component').then(
        m => m.DashboardComponent
      )
  },
  {
    path: 'reportes',
    loadChildren: () =>
      import('./reportes/reportes.routes').then(
        m => m.REPORTES_ROUTES
      )
  }
];

// reportes.routes.ts — Rutas hijas lazy
export const REPORTES_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./reportes.component').then(m => m.ReportesComponent),
    children: [
      {
        path: 'ventas',
        loadComponent: () =>
          import('./ventas/ventas.component').then(m => m.VentasComponent)
      }
    ]
  }
];

// app.config.ts — Con preloading strategy
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withPreloading(PreloadAllModules))
  ]
};
```

## Ejemplo práctico

```typescript
// Estrategia de preloading personalizada
import { PreloadingStrategy, Route } from '@angular/router';
import { Observable, of } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class SelectivePreloadingStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<unknown>): Observable<unknown> {
    // Solo precarga rutas con data: { preload: true }
    if (route.data?.['preload']) {
      return load();
    }
    return of(null);
  }
}

// Uso en rutas
export const routes: Routes = [
  {
    path: 'admin',
    data: { preload: true },
    loadComponent: () => import('./admin/admin.component')
      .then(m => m.AdminComponent)
  },
  {
    path: 'config',
    data: { preload: false },
    loadComponent: () => import('./config/config.component')
      .then(m => m.ConfigComponent)
  }
];
```

## Errores comunes

- **Importar el componente importándolo estáticamente antes de usarlo en `loadComponent`**: Si el componente se importa en otro archivo, el bundler lo incluye en el bundle principal, anulando el lazy loading.
- **No manejar errores de carga lazy**: Una importación dinámica puede fallar por problemas de red o archivos no encontrados. Wrap con `.catch()` para mostrar un fallback.
- **Sobre-lazy-loadear rutas pequeñas**: Cada lazy chunk tiene overhead de HTTP. Componentes que siempre se visitan o son muy ligeros pueden ser eager.

## Recursos
- [Angular Docs — Lazy Loading](https://angular.dev/guide/ngmodules/lazy-loading)
- [Angular Docs — Standalone lazy loading](https://angular.dev/guide/standalone-components#lazy-loading-standalone-components)
