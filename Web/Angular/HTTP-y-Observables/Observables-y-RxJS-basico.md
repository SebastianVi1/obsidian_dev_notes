---
title: "Observables y RxJS básico"
categoria: Angular
subcategoria: HTTP-y-Observables
nivel: intermedio
fecha: 2026-06-03
tags: [angular, rxjs, observables, observer, subscribe, unsubscribe]
---

# Observables y RxJS básico

## ¿Qué es?

RxJS (Reactive Extensions for JavaScript) es una librería para programación reactiva basada en el patrón Observer. Un `Observable` representa un flujo de datos que emite valores a lo largo del tiempo, al cual los `Observer` se suscriben para reaccionar a esos valores, errores o la señal de completado. Angular utiliza RxJS de forma nativa en `HttpClient`, `ActivatedRoute`, `FormControl.valueChanges` y el sistema de eventos.

Un Observable se crea con el constructor `new Observable()` o con funciones de creación como `of()`, `from()`, `interval()`. La suscripción (`subscribe`) acepta tres callbacks opcionales: `next` (cada valor emitido), `error` (cuando ocurre un fallo), y `complete` (cuando el flujo termina). Es crucial desuscribirse cuando el Observable ya no es necesario para evitar memory leaks, usando `unsubscribe()`, el operador `takeUntil` o `takeUntilDestroyed()`.

A diferencia de las Promises, los Observables son **lazy** (no se ejecutan hasta que hay una suscripción), pueden emitir **múltiples valores** a lo largo del tiempo, y son **cancelables** (la suscripción se puede desechar). Los operadores (`pipe`) permiten transformar, filtrar y combinar flujos de datos de forma declarativa y componible.

## Sintaxis

```typescript
import { Observable, of, from, interval } from 'rxjs';
import { map, filter, take } from 'rxjs/operators';

// Creación de Observables
const obs1 = of(1, 2, 3, 4, 5);           // Emite valores estáticos
const obs2 = from([10, 20, 30]);            // Desde un array
const obs3 = interval(1000);                // Cada segundo

// Suscripción y operadores
obs1.pipe(
  filter(x => x % 2 === 0),
  map(x => x * 10)
).subscribe({
  next: valor => console.log('Valor:', valor),   // 20, 40
  error: err => console.error('Error:', err),
  complete: () => console.log('Flujo completado')
});

// Custom Observable
const custom$ = new Observable<number>(observer => {
  observer.next(1);
  observer.next(2);
  observer.complete();
  // Teardown: se ejecuta al desuscribir
  return () => console.log('Limpieza');
});
```

## Ejemplo práctico

```typescript
// Servicio con búsqueda tipada usando Observables
@Injectable({ providedIn: 'root' })
export class BusquedaService {
  private http = inject(HttpClient);

  buscar(termino$: Observable<string>): Observable<Resultado[]> {
    return termino$.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      filter(term => term.length >= 2),
      switchMap(term =>
        this.http.get<Resultado[]>(`/api/buscar?q=${term}`)
      )
    );
  }
}

// Componente consumidor
export class BusquedaComponent implements OnInit {
  private busqueda = inject(BusquedaService);
  resultados = signal<Resultado[]>([]);

  ngOnInit(): void {
    const terminos$ = new Subject<string>();
    this.busqueda.buscar(terminos$).subscribe(
      res => this.resultados.set(res)
    );
    // Emitir términos desde el input del usuario...
  }
}
```

## Errores comunes

- **No desuscribirse de suscripciones manuales**: `HttpClient` y `async pipe` se desuscriben automáticamente, pero suscripciones manuales en `ngOnInit` requieren `unsubscribe()` en `ngOnDestroy`.
- **Nested subscribes (subscribe dentro de subscribe)**: Es un anti-patrón que debería resolverse con operadores como `switchMap`, `mergeMap` o `concatMap`.
- **Confundir Promises con Observables**: Los Observables no se ejecutan al definirlos (lazy). Si necesitas un valor único inmediato, considera si una Promise o una signal es más adecuada.

## Recursos
- [RxJS Docs — Observables](https://rxjs.dev/guide/observable)
- [Angular Docs — Observables overview](https://angular.dev/guide/observables)
