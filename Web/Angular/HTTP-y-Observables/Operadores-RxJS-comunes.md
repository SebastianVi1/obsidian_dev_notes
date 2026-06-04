---
title: "Operadores RxJS comunes"
categoria: Angular
subcategoria: HTTP-y-Observables
nivel: intermedio
fecha: 2026-06-03
tags: [angular, rxjs, operadores, map, filter, switchmap, mergemap, catcherror, debouncetime]
---

# Operadores RxJS comunes

## ¿Qué es?

Los operadores de RxJS son funciones puras que permiten transformar, filtrar, combinar y controlar flujos de datos de manera declarativa dentro de un `pipe()`. Se dividen en dos categorías: **pipeable operators** (se usan dentro de `pipe()`, como `map`, `filter`, `switchMap`) y **creation operators** (crean Observables, como `of`, `from`, `interval`). Los operadores no modifican el Observable original, sino que retornan uno nuevo con la transformación aplicada.

Entre los más utilizados en Angular destacan: `map` (transforma cada valor), `filter` (descarta valores que no cumplen una condición), `switchMap` (cancela el Observable anterior y se suscribe al nuevo — ideal para búsquedas en tiempo real), `mergeMap` (ejecuta múltiples Observables en paralelo sin cancelar), `catchError` (captura errores y provee un fallback), `debounceTime` (retrasa emisiones hasta que pase un tiempo sin nuevas) y `takeUntilDestroyed` (desuscribe automáticamente al destruir el componente).

La elección entre `switchMap`, `mergeMap`, `concatMap` y `exhaustMap` es crucial: `switchMap` para búsquedas (solo interesa el último valor), `mergeMap` para operaciones paralelas (como guardar múltiples ítems), `concatMap` para operaciones secuenciales que deben respetar el orden, y `exhaustMap` para ignorar nuevas peticiones mientras una está en curso (como un botón de submit).

## Sintaxis

```typescript
import { Observable, of } from 'rxjs';
import {
  map, filter, switchMap, catchError,
  debounceTime, distinctUntilChanged, tap
} from 'rxjs/operators';

// SwitchMap: cancela petición anterior, útil para typeahead
searchInput$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  filter(term => term.length >= 2),
  switchMap(term => this.http.get(`/api/search?q=${term}`))
);

// MergeMap: ejecuta en paralelo, útil para múltiples guardados
saveItems$.pipe(
  mergeMap(item => this.http.post('/api/items', item), 2) // máximo 2 concurrentes
);

// catchError: manejo de errores con valor de fallback
this.http.get<User[]>('/api/users').pipe(
  map(users => users.filter(u => u.active)),
  catchError(err => {
    console.error(err);
    return of([]); // Valor por defecto en caso de error
  })
);
```

## Ejemplo práctico

```typescript
// Búsqueda completa con estado de carga
@Component({
  selector: 'app-buscador',
  standalone: true,
  template: `
    <input #input (input)="buscar(input.value)" />
    @if (loading()) { <p>Cargando...</p> }
    @if (error()) { <p>{{ error() }}</p> }
    @for (r of resultados(); track r.id) { <div>{{ r.nombre }}</div> }
  `
})
export class BuscadorComponent {
  private http = inject(HttpClient);
  private searchSubject = new Subject<string>();

  resultados = signal<Item[]>([]);
  loading = signal(false);
  error = signal<string | null>(null);

  constructor() {
    this.searchSubject.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      tap(() => this.loading.set(true)),
      switchMap(term =>
        this.http.get<Item[]>(`/api/search?q=${term}`).pipe(
          catchError(err => {
            this.error.set(err.message);
            return of([]);
          })
        )
      ),
      tap(() => this.loading.set(false))
    ).subscribe(data => this.resultados.set(data));
  }

  buscar(term: string): void {
    this.error.set(null);
    this.searchSubject.next(term);
  }
}
```

## Errores comunes

- **Usar `mergeMap` para búsquedas typeahead**: Puede mostrar resultados de una búsqueda anterior que llega después de la actual (race condition). Usar `switchMap` para cancelar la anterior.
- **No manejar errores en operadores de alto orden**: Un error en un Observable dentro de `switchMap` completa todo el flujo externo. Capturar dentro con `catchError`.
- **Olvidar `distinctUntilChanged` antes de `switchMap`**: Sin este operador, llamados repetidos con el mismo valor generan peticiones duplicadas innecesarias.

## Recursos
- [RxJS Docs — Operators](https://rxjs.dev/guide/operators)
- [RxJS Docs — switchMap](https://rxjs.dev/api/operators/switchMap)
