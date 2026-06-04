---
title: "@Input() y @Output()"
categoria: Angular
subcategoria: Componentes
nivel: basico
fecha: 2026-06-03
tags: [angular, input, output, eventemitter, comunicacion, componentes]
---

# @Input() y @Output()

## ¿Qué es?

`@Input()` y `@Output()` son los decoradores fundamentales para la comunicación entre componentes en Angular. `@Input()` permite a un componente hijo recibir datos desde su componente padre, creando un flujo de datos unidireccional de arriba hacia abajo. Es decir, el padre pasa valores al hijo mediante property binding en el template.

`@Output()`, combinado con `EventEmitter`, permite al componente hijo emitir eventos hacia el padre. Esto completa el ciclo de comunicación: el padre envía datos al hijo con `@Input()` y el hijo notifica cambios o acciones al padre con `@Output()`. Este patrón mantiene el principio de single source of truth y evita el acoplamiento fuerte entre componentes.

Desde Angular 16+, se introduce la alternativa basada en signals con `input()` y `model()`, que ofrecen reactividad fina sin depender de Zone.js. Sin embargo, `@Input()` y `@Output()` con EventEmitter siguen siendo el estándar más extendido en el ecosistema.

## Sintaxis

```typescript
// Componente hijo
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-hijo',
  standalone: true,
  template: `
    <p>Mensaje recibido: {{ mensaje }}</p>
    <button (click)="emitirEvento()">Notificar padre</button>
  `
})
export class HijoComponent {
  @Input() mensaje = '';
  @Output() notificar = new EventEmitter<string>();

  emitirEvento() {
    this.notificar.emit('Evento desde el hijo');
  }
}

// Componente padre
import { Component } from '@angular/core';
import { HijoComponent } from './hijo.component';

@Component({
  selector: 'app-padre',
  standalone: true,
  imports: [HijoComponent],
  template: `
    <app-hijo
      [mensaje]="textoPadre"
      (notificar)="onNotificar($event)"
    />
    <p>Respuesta: {{ respuesta }}</p>
  `
})
export class PadreComponent {
  textoPadre = 'Hola desde el padre';
  respuesta = '';

  onNotificar(msg: string) {
    this.respuesta = msg;
  }
}
```

## Ejemplo práctico

```typescript
// Selector personalizado que emite la opción elegida
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-selector',
  standalone: true,
  template: `
    <select (change)="seleccionar($event)">
      @for (opcion of opciones; track opcion) {
        <option [value]="opcion">{{ opcion }}</option>
      }
    </select>
  `
})
export class SelectorComponent {
  @Input({ required: true }) opciones: string[] = [];
  @Output() seleccion = new EventEmitter<string>();

  seleccionar(event: Event) {
    const valor = (event.target as HTMLSelectElement).value;
    this.seleccion.emit(valor);
  }
}
```

## Errores comunes

- **Mutación directa de inputs**: Modificar un `@Input()` desde el hijo rompe el flujo unidireccional. Si se necesita, emitir un `@Output()` para que el padre haga el cambio.
- **Olvidar `required: true` en inputs obligatorios**: Omisión que puede causar bugs silenciosos con valores `undefined`.
- **Confundir nombres en property binding**: `[mensaje]` (propiedad del hijo) no es lo mismo que `mensaje` (atributo HTML estático).

## Recursos
- [Angular Docs — Inputs](https://angular.dev/guide/components/inputs)
- [Angular Docs — Outputs](https://angular.dev/guide/components/outputs)
