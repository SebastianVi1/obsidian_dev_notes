---
title: "Signals vs Observables"
categoria: Angular
subcategoria: Signals
nivel: intermedio
fecha: 2026-06-03
tags: [angular, signals, rxjs, observables, tosignal, toobservable, comparativa]
---

# Signals vs Observables

## ¿Qué es?

Signals y Observables son dos mecanismos de reactividad en Angular que resuelven problemas distintos y se complementan. Las **signals** son contenedores síncronos de estado con reactividad fina (siempre tienen un valor actual, son glitch-free y se integran con el sistema de templates). Los **observables** son flujos asíncronos de eventos a lo largo del tiempo, con cancelación, composición avanzada y operadores para transformación temporal.

La decisión de cuándo usar cada uno depende del caso de uso. Usar **signals** para: estado del componente (flags, formularios, contadores), datos derivados (computed), y binding en templates. Usar **observables** para: peticiones HTTP, websockets, eventos del DOM, streams de valores a lo largo del tiempo (typeahead, debounce), y composición multi-stream compleja (combineLatest, forkJoin, merge).

Angular proporciona interoperabilidad entre ambos mundos mediante las funciones `toSignal()` y `toObservable()`. `toSignal(observable$)` convierte un Observable en una signal de solo lectura (requiere `initialValue` o configuración para casos síncronos). `toObservable(signal)` convierte una signal en un Observable que emite cada vez que la signal cambia. Esto permite usar signals en el template (más eficiente) y Observables en la lógica (más flexible para casos asíncronos).

## Sintaxis

```typescript
// toSignal: Observable → Signal
import { toSignal } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class MiComponent {
  private api = inject(ApiService);

  // Observable del servicio → signal para el template
  usuarios = toSignal(
    this.api.get<Usuario[]>('/api/usuarios'),
    { initialValue: [] }
  );

  // Con manejo de errores
  productos = toSignal(
    this.api.get<Producto[]>('/api/productos').pipe(
      catchError(() => of([]))
    ),
    { initialValue: [] }
  );
}

// toObservable: Signal → Observable
import { toObservable } from '@angular/core/rxjs-interop';

export class MiComponent {
  filtro = signal('');

  constructor() {
    const filtro$ = toObservable(this.filtro);

    filtro$.pipe(
      debounceTime(300),
      switchMap(term => this.api.buscar(term))
    ).subscribe(resultados => this.resultados.set(resultados));
  }
}
```

## Ejemplo práctico

```typescript
// Caso híbrido: signal para estado UI, Observable para datos remotos
@Component({
  selector: 'app-dashboard',
  standalone: true,
  template: `
    <input [ngModel]="busqueda()" (ngModelChange)="busqueda.set($event)" />

    @if (cargando()) { <p>Cargando...</p> }
    @for (item of datosFiltrados(); track item.id) {
      <div>{{ item.titulo }}</div>
    }
  `
})
export class DashboardComponent {
  // Estado UI con signals
  busqueda = signal('');
  cargando = signal(false);

  // Datos remotos convertidos a signal
  datos = toSignal(this.api.get<Item[]>('/api/datos'), { initialValue: [] });

  // Dato derivado puramente con signals (sin operadores RxJS)
  datosFiltrados = computed(() =>
    this.datos().filter(item =>
      item.titulo.toLowerCase().includes(this.busqueda().toLowerCase())
    )
  );
}
```

## Errores comunes

- **Convertir todo a signals innecesariamente**: Si un flujo requiere `debounceTime`, `switchMap` y manejo de errores complejo, mantenerlo como Observable y usar `toSignal` al final para el template.
- **No proveer `initialValue` en `toSignal()`**: Para Observables que emiten asíncronamente, `toSignal` retorna `undefined` hasta la primera emisión. Usar `initialValue` para evitar errores de tipo.
- **Olvidar que las signals son síncronas**: No se puede `await` una signal ni esperar una emisión futura. Para lógica asíncrona, mantener el Observable y convertir al final.

## Recursos
- [Angular Docs — RxJS Interop](https://angular.dev/guide/signals/rxjs-interop)
- [Angular Docs — toSignal](https://angular.dev/api/core/rxjs-interop/toSignal)
