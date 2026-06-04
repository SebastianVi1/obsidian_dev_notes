---
title: "Manejo de errores HTTP"
categoria: Angular
subcategoria: HTTP-y-Observables
nivel: intermedio
fecha: 2026-06-03
tags: [angular, http, errores, catcherror, retry, httperrorresponse, manejo-centralizado]
---

# Manejo de errores HTTP

## ¿Qué es?

El manejo de errores HTTP en Angular se realiza mediante el operador `catchError` de RxJS y el tipo `HttpErrorResponse`. Toda petición HTTP puede fallar por múltiples razones: errores de red (el servidor no responde), errores del lado del servidor (5xx), errores de cliente (4xx como 401, 403, 404), o timeouts. Cada uno requiere una estrategia de manejo diferente para ofrecer una buena experiencia de usuario.

`HttpErrorResponse` proporciona información detallada del error: `status` (código HTTP), `statusText`, `message`, `error` (cuerpo de la respuesta con detalles del backend), y `ok` (siempre `false`). También permite distinguir entre errores de cliente (`error instanceof HttpErrorResponse`) y errores de red (`error.error instanceof ErrorEvent`).

Existen dos niveles de manejo: **local** (dentro del servicio o componente para manejo específico) y **global** (mediante un interceptor HTTP que captura todos los errores). Lo ideal es combinar ambos: el interceptor maneja casos comunes (401 redirige a login, toasts de error) mientras que el componente maneja lógica específica de UI (mostrar un mensaje contextual, activar un fallback).

## Sintaxis

```typescript
import { catchError, retry, throwError } from 'rxjs';
import { HttpErrorResponse } from '@angular/common/http';

// Manejo local en un servicio
@Injectable({ providedIn: 'root' })
export class ProductoService {
  private http = inject(HttpClient);

  getProducto(id: number): Observable<Producto> {
    return this.http.get<Producto>(`/api/productos/${id}`).pipe(
      retry(2), // Reintentar hasta 2 veces
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse): Observable<never> {
    let mensaje = 'Error desconocido';

    if (error.status === 0) {
      mensaje = 'Error de conexión. Verifica tu red.';
    } else if (error.status === 404) {
      mensaje = `Producto no encontrado (ID: ${error.url?.split('/').pop()})`;
    } else if (error.status === 500) {
      mensaje = 'Error interno del servidor. Intenta más tarde.';
    }

    console.error('HTTP Error:', mensaje, error);
    return throwError(() => new Error(mensaje));
  }
}
```

## Ejemplo práctico

```typescript
// Interceptor global de errores con notificaciones Toast
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { ToastService } from './toast.service';
import { Router } from '@angular/router';
import { catchError, throwError } from 'rxjs';

export const globalErrorInterceptor: HttpInterceptorFn = (req, next) => {
  const toast = inject(ToastService);
  const router = inject(Router);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      switch (error.status) {
        case 401:
          toast.error('Sesión expirada. Inicia sesión nuevamente.');
          router.navigate(['/login']);
          break;
        case 403:
          toast.error('No tienes permisos para esta acción.');
          break;
        case 404:
          toast.error('Recurso no encontrado.');
          break;
        case 0:
          toast.error('Error de conexión. Sin respuesta del servidor.');
          break;
        default:
          if (error.status >= 500) {
            toast.error('Error del servidor. Intenta nuevamente.');
          } else {
            toast.error(error.error?.message || 'Error inesperado.');
          }
      }
      return throwError(() => error);
    })
  );
};
```

## Errores comunes

- **No propagar el error después de un `catchError` con notificación**: Si reemplazas el error con un Observable vacío `of([])`, el componente no sabe que falló. Considerar retornar tanto el fallback como una notificación.
- **`retry()` sin limitación en peticiones POST**: Reintentar un POST puede duplicar registros. Usar `retry` solo en GET o añadir idempotency keys.
- **No distinguir error de red vs error HTTP**: `error.status === 0` indica que el servidor no respondió (CORS, red caída), no es un status HTTP real.

## Recursos
- [Angular Docs — Handling HTTP errors](https://angular.dev/guide/http/making-requests#handling-request-errors)
- [RxJS Docs — catchError](https://rxjs.dev/api/operators/catchError)
