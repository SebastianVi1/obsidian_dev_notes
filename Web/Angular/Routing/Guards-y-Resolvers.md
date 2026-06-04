---
title: "Guards y Resolvers"
categoria: Angular
subcategoria: Routing
nivel: intermedio
fecha: 2026-06-03
tags: [angular, routing, guards, resolvers, canactivate, candeactivate, resolvefn]
---

# Guards y Resolvers

## ¿Qué es?

Los Guards y Resolvers son funciones que controlan el acceso a rutas y la precarga de datos antes de activar un componente. Los **Guards** determinan si una ruta puede activarse (`canActivate`), si puede desactivarse (`canDeactivate`), si sus hijos pueden cargarse (`canActivateChild`), o si un módulo puede cargarse lazy (`canLoad`). Los **Resolvers** precargan datos necesarios para la vista antes de que el componente se renderice, evitando pantallas de carga parpadeantes.

Desde Angular 15+, los guards y resolvers se definen como funciones (`CanActivateFn`, `CanDeactivateFn`, `ResolveFn`) en lugar de clases. Esto elimina la necesidad de `@Injectable()` y permite usar `inject()` para acceder a servicios. Se registran directamente en el objeto `Route`.

Los guards retornan un valor booleano, una `Promise<boolean>`, un `Observable<boolean>` o un `UrlTree` (para redirecciones). Si retornan `false`, la navegación se cancela. Los resolvers retornan los datos precargados, que luego están disponibles en el componente mediante el observable `ActivatedRoute.data`.

## Sintaxis

```typescript
// Guard funcional de autenticación
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) {
    return true;
  }
  return router.parseUrl('/login');
};

// Resolver funcional
import { ResolveFn } from '@angular/router';

export const productoResolver: ResolveFn<Producto> = (route, state) => {
  const api = inject(ApiService);
  const id = route.paramMap.get('id')!;
  return api.get<Producto>(`productos/${id}`);
};

// Rutas con guards y resolvers
export const routes: Routes = [
  {
    path: 'admin',
    canActivate: [authGuard],
    loadComponent: () => import('./admin/admin.component')
      .then(m => m.AdminComponent)
  },
  {
    path: 'productos/:id',
    resolve: { producto: productoResolver },
    loadComponent: () => import('./producto/producto.component')
      .then(m => m.ProductoComponent)
  }
];
```

## Ejemplo práctico

```typescript
// CanDeactivate para formularios con cambios sin guardar
import { CanDeactivateFn } from '@angular/router';

export interface CanComponentDeactivate {
  hasUnsavedChanges: () => boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<CanComponentDeactivate> = (
  component, route, state, nextState
) => {
  if (component.hasUnsavedChanges()) {
    return confirm('Tienes cambios sin guardar. ¿Salir?');
  }
  return true;
};

// Componente que implementa la interfaz
@Component({ /* ... */ })
export class FormularioComponent implements CanComponentDeactivate {
  formDirty = false;

  hasUnsavedChanges(): boolean {
    return this.formDirty;
  }
}
```

## Errores comunes

- **Retornar siempre `true` en un guard de autenticación sin validar el token**: Verificar expiración del token, no solo existencia. Un token expirado produce errores 401 en cascada.
- **No retornar un valor en todas las ramas del guard**: Si una rama condicional no retorna, la navegación puede quedar colgada para siempre.
- **Confundir `canActivate` con `canActivateChild`**: El primero protege la ruta misma; el segundo protege las rutas hijas. Si una ruta padre no tiene guard, pero se configura solo `canActivateChild`, la ruta padre es accesible.

## Recursos
- [Angular Docs — Router security](https://angular.dev/guide/routing/router-tutorial#preventing-unauthorized-access)
- [Angular Docs — ResolveFn](https://angular.dev/api/router/ResolveFn)
