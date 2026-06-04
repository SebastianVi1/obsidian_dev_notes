---
title: "Async pipe y unsubscribe"
categoria: Angular
subcategoria: HTTP-y-Observables
nivel: basico
fecha: 2026-06-03
tags: [angular, async-pipe, unsubscribe, takeuntildestroyed, memory-leaks, rxjs]
---

# Async pipe y unsubscribe

## ¿Qué es?

El `async` pipe de Angular (`| async`) es una herramienta integrada que se suscribe automáticamente a un Observable o Promise en el template y se desuscribe cuando el componente se destruye. Esto elimina la necesidad de gestionar suscripciones manualmente en la clase TypeScript y previene memory leaks, uno de los errores más comunes en aplicaciones Angular.

El `async` pipe no solo se suscribe: también marca el componente para change detection cuando llega un nuevo valor. Con la llegada de zoneless change detection y signals, su rol sigue siendo relevante para Observables. Sin embargo, cuando no es posible usar el `async` pipe (en lógica TypeScript que no se refleja directamente en el template), se debe usar estrategias como `takeUntilDestroyed()`, `takeUntil()` con un `Subject`, o el clásico `unsubscribe()` en `ngOnDestroy`.

`takeUntilDestroyed()` (Angular 16+) es la forma moderna y recomendada de desuscribirse: es un operador que automáticamente completa la suscripción cuando el componente o servicio se destruye. Funciona con la API `DestroyRef`, que proporciona un hook de destrucción sin necesidad de implementar `OnDestroy`.

## Sintaxis

```typescript
// Uso del async pipe en template
@Component({
  selector: 'app-usuarios',
  standalone: true,
  template: `
    @if (usuarios$ | async; as usuarios) {
      <ul>
        @for (user of usuarios; track user.id) {
          <li>{{ user.nombre }}</li>
        }
      </ul>
    } @else {
      <p>Cargando usuarios...</p>
    }
  `
})
export class UsuariosComponent {
  private api = inject(ApiService);
  usuarios$ = this.api.get<Usuario[]>('/api/usuarios');
}

// takeUntilDestroyed en lógica TypeScript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class DashboardComponent {
  constructor() {
    const dataService = inject(DataService);

    dataService.datos$.pipe(
      takeUntilDestroyed() // Auto-unsubscribe on destroy
    ).subscribe(data => this.procesarDatos(data));
  }
}
```

## Ejemplo práctico

```typescript
// Múltiples suscripciones con takeUntilDestroyed
@Component({
  selector: 'app-notificaciones',
  standalone: true,
  template: `
    <p>Última notificación: {{ ultimaNotif() }}</p>
    <p>No leídas: {{ noLeidas() }}</p>
  `
})
export class NotificacionesComponent {
  private ws = inject(WebSocketService);
  ultimaNotif = signal('');
  noLeidas = signal(0);

  constructor() {
    // Suscripción 1: web socket
    this.ws.mensajes$.pipe(
      takeUntilDestroyed()
    ).subscribe(msg => this.ultimaNotif.set(msg));

    // Suscripción 2: contador
    this.ws.noLeidas$.pipe(
      takeUntilDestroyed()
    ).subscribe(count => this.noLeidas.set(count));
  }
}
```

## Errores comunes

- **Usar `async` pipe con Observables que emiten objetos complejos**: El pipe llama `markForCheck()` en cada emisión, lo que puede causar detección de cambios innecesaria. Usar `distinctUntilChanged()` o convertir a signal con `toSignal()`.
- **Olvidar que el async pipe devuelve `null` hasta la primera emisión**: Usar `@if (obs$ | async; as data)` para evitar errores de tipo.
- **Mezclar suscripciones manuales y async pipe para el mismo Observable**: Puede causar suscripciones duplicadas y comportamientos inesperados.

## Recursos
- [Angular Docs — Async Pipe](https://angular.dev/api/common/AsyncPipe)
- [Angular Docs — takeUntilDestroyed](https://angular.dev/api/core/rxjs-interop/takeUntilDestroyed)
