---
title: "HttpClient y peticiones HTTP"
categoria: Angular
subcategoria: Servicios-y-DI
nivel: basico
fecha: 2026-06-03
tags: [angular, httpclient, http, get, post, put, delete, providehttpclient]
---

# HttpClient y peticiones HTTP

## ¿Qué es?

`HttpClient` es el servicio integrado de Angular para realizar peticiones HTTP a APIs REST. Proporciona métodos tipados para los verbos principales: `get()`, `post()`, `put()`, `patch()`, `delete()` y `head()`. Todas las peticiones retornan `Observable`, lo que permite componerlas con operadores RxJS para manejar transformaciones, reintentos, caché y cancelación.

Para usar `HttpClient`, es necesario configurar `provideHttpClient()` en los providers de la aplicación (reemplazando al antiguo `HttpClientModule`). La API soporta tipado genérico fuerte: `this.http.get<User[]>(url)` retorna `Observable<User[]>`, permitiendo type safety en toda la cadena de datos.

`HttpClient` también admite opciones avanzadas por petición: `params` (query parameters tipados con `HttpParams`), `headers` (con `HttpHeaders`), `observe: 'response'` para obtener la respuesta completa (con status, headers), y `responseType: 'blob'` para descargar archivos binarios. Internamente, las peticiones pasan por una cadena de interceptores que permiten modificar requests y responses globalmente.

## Sintaxis

```typescript
// Configuración standalone con provideHttpClient
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor])
    )
  ]
};

// Servicio HTTP completo
@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);
  private baseUrl = 'https://api.ejemplo.com';

  get<T>(endpoint: string, params?: HttpParams): Observable<T> {
    return this.http.get<T>(`${this.baseUrl}/${endpoint}`, { params });
  }

  post<T>(endpoint: string, body: unknown): Observable<T> {
    return this.http.post<T>(`${this.baseUrl}/${endpoint}`, body);
  }

  put<T>(endpoint: string, body: unknown): Observable<T> {
    return this.http.put<T>(`${this.baseUrl}/${endpoint}`, body);
  }

  delete<T>(endpoint: string): Observable<T> {
    return this.http.delete<T>(`${this.baseUrl}/${endpoint}`);
  }
}
```

## Ejemplo práctico

```typescript
// Componente que consume el servicio con señales
@Component({
  selector: 'app-usuarios',
  standalone: true,
  template: `
    @if (cargando()) {
      <p>Cargando...</p>
    }
    @for (user of usuarios(); track user.id) {
      <div>{{ user.nombre }}</div>
    }
    @if (error()) {
      <p class="error">{{ error() }}</p>
    }
  `
})
export class UsuariosComponent implements OnInit {
  private api = inject(ApiService);

  usuarios = signal<Usuario[]>([]);
  cargando = signal(true);
  error = signal<string | null>(null);

  ngOnInit(): void {
    this.api.get<Usuario[]>('usuarios').subscribe({
      next: (data) => {
        this.usuarios.set(data);
        this.cargando.set(false);
      },
      error: (err) => {
        this.error.set(err.message);
        this.cargando.set(false);
      }
    });
  }
}
```

## Errores comunes

- **No suscribirse al Observable**: `HttpClient` devuelve Observables fríos (lazy). La petición solo se ejecuta cuando alguien se suscribe.
- **Olvidar `provideHttpClient()`**: Sin el provider, Angular lanza `NullInjectorError: No provider for HttpClient`.
- **Suscribirse en el servicio en lugar del componente**: Rompe la cadena de operadores RxJS e impide composición adicional (retry, caching, transformación).

## Recursos
- [Angular Docs — HttpClient](https://angular.dev/guide/http)
- [Angular Docs — Making requests](https://angular.dev/guide/http/making-requests)
