---
title: "Interceptors HTTP"
categoria: Angular
subcategoria: Servicios-y-DI
nivel: intermedio
fecha: 2026-06-03
tags: [angular, interceptors, http, auth, headers, errores, httpinterceptorfn]
---

# Interceptors HTTP

## ¿Qué es?

Los interceptores HTTP son funciones que permiten interceptar y modificar las peticiones HTTP salientes y las respuestas entrantes de forma centralizada. Se conectan en una cadena (pipeline) por la que pasan todas las peticiones realizadas con `HttpClient`. Son el lugar ideal para agregar headers de autenticación, logging, manejo global de errores y transformación de datos.

Desde Angular 15+, los interceptores se definen como funciones en lugar de clases: `HttpInterceptorFn` reemplaza a la interfaz `HttpInterceptor`. Esto los hace más concisos, compatibles con `inject()` y sin necesidad de `@Injectable()`. Se registran mediante `withInterceptors()` al configurar `provideHttpClient()`.

Los interceptores funcionales reciben dos argumentos: la request (`HttpRequest`) y `next` (`HttpHandlerFn`), y deben devolver `Observable<HttpEvent<unknown>>`. Para modificar la request se usa `request.clone()`, ya que las `HttpRequest` son inmutables. El orden de registro de interceptores determina su orden de ejecución: el primero registrado es el primero en interceptar la request y el último en interceptar la response.

## Sintaxis

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

// Interceptor de autenticación
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.token();

  const authReq = token
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : req;

  return next(authReq);
};

// Interceptor de manejo de errores
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      console.error(`Error ${error.status}: ${error.message}`);
      return throwError(() => new Error(error.message));
    })
  );
};

// Registro en app.config.ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, errorInterceptor])
    )
  ]
};
```

## Ejemplo práctico

```typescript
// Interceptor que agrega loading state global
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { LoaderService } from './loader.service';
import { finalize } from 'rxjs';

export const loaderInterceptor: HttpInterceptorFn = (req, next) => {
  const loader = inject(LoaderService);
  loader.mostrar();

  return next(req).pipe(
    finalize(() => loader.ocultar())
  );
};

// Interceptor que agrega base URL y Content-Type
export const baseUrlInterceptor: HttpInterceptorFn = (req, next) => {
  const apiUrl = inject(APP_CONFIG).apiUrl;

  if (!req.url.startsWith('http')) {
    const apiReq = req.clone({
      url: `${apiUrl}/${req.url}`,
      setHeaders: { 'Content-Type': 'application/json' }
    });
    return next(apiReq);
  }

  return next(req);
};
```

## Errores comunes

- **Modificar la request sin clonar**: `req.headers.set(...)` no modifica la request original (es inmutable); debe usarse `req.clone()`.
- **No retornar `next(authReq)`**: Si el interceptor no llama a `next()`, la petición nunca llega al servidor.
- **Procesar la response fuera del `pipe()`**: Los operadores como `catchError` o `tap` deben estar en el flujo de `next()` para afectar la respuesta.

## Recursos
- [Angular Docs — Interceptors](https://angular.dev/guide/http/interceptors)
- [Angular Docs — HttpInterceptorFn](https://angular.dev/api/common/http/HttpInterceptorFn)
