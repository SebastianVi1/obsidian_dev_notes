---
title: "Router Outlet y Routes"
categoria: Angular
subcategoria: Routing
nivel: basico
fecha: 2026-06-03
tags: [angular, routing, router-outlet, routes, provideRouter]
---

# Router Outlet y Routes

## ¿Qué es?

El enrutamiento en Angular permite navegar entre diferentes vistas o páginas sin recargar la aplicación completa, manteniendo la experiencia SPA. El componente `<router-outlet>` actúa como marcador de posición donde Angular renderiza el componente correspondiente a la ruta activa. La configuración de rutas se define en un array de objetos `Route` que mapean paths a componentes.

Para configurar el routing en una aplicación standalone, se usa `provideRouter(routes)` en `app.config.ts`. Cada ruta especifica un `path` (string o vacío para la ruta raíz), un `component` (o `loadComponent` para lazy loading), y opcionalmente `redirectTo`, `children` (rutas anidadas), `pathMatch` y `title`.

`RouterOutlet` soporta múltiples outlets nombrados además del primario (sin nombre), lo que permite layouts complejos con múltiples regiones de contenido intercambiable. Los eventos del router (`NavigationStart`, `NavigationEnd`, `NavigationError`) permiten suscribirse al ciclo de navegación para implementar loading bars, analytics o guards globales.

## Sintaxis

```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: '/inicio', pathMatch: 'full' },
  {
    path: 'inicio',
    title: 'Inicio',
    component: InicioComponent
  },
  {
    path: 'productos',
    loadComponent: () =>
      import('./productos/productos.component').then(m => m.ProductosComponent)
  },
  { path: '**', component: NotFoundComponent }
];

// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)]
};

// app.component.ts
@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet],
  template: `
    <nav>
      <a routerLink="/inicio">Inicio</a>
      <a routerLink="/productos">Productos</a>
    </nav>
    <main>
      <router-outlet />
    </main>
  `
})
export class AppComponent {}
```

## Ejemplo práctico

```typescript
// Rutas anidadas con children y router outlet secundario
export const adminRoutes: Routes = [
  {
    path: 'admin',
    component: AdminLayoutComponent,
    children: [
      { path: '', component: DashboardComponent },
      { path: 'usuarios', component: UsuariosComponent },
      { path: 'reportes', component: ReportesComponent }
    ]
  }
];

// AdminLayoutComponent
@Component({
  selector: 'app-admin-layout',
  standalone: true,
  imports: [RouterOutlet, RouterLink],
  template: `
    <aside>
      <a routerLink="usuarios">Usuarios</a>
      <a routerLink="reportes">Reportes</a>
    </aside>
    <section>
      <router-outlet />
    </section>
  `
})
export class AdminLayoutComponent {}
```

## Errores comunes

- **Olvidar `pathMatch: 'full'` en el redirect de ruta raíz**: Sin esta opción, la ruta vacía `''` hace match con todas las rutas y causa un loop infinito de redirecciones.
- **No importar `RouterOutlet` ni `RouterLink`**: En standalone, cada componente debe importar lo que usa explícitamente.
- **Rutas con `component` que deberían ser lazy**: Usar `component` en lugar de `loadComponent` incluye el componente en el bundle principal, penalizando el rendimiento inicial.

## Recursos
- [Angular Docs — Router Tutorial](https://angular.dev/guide/routing)
- [Angular Docs — RouterOutlet](https://angular.dev/api/router/RouterOutlet)
