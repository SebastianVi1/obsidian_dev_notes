---
title: "Input y Model signals"
categoria: Angular
subcategoria: Signals
nivel: intermedio
fecha: 2026-06-03
tags: [angular, signals, input-signal, model-signal, two-way-binding, zoneless]
---

# Input y Model signals

## ¿Qué es?

Angular 17.2+ introduce una nueva forma de declarar inputs y two-way binding mediante signals, ofreciendo una alternativa más reactiva y type-safe a los decoradores `@Input()` y `@Output()`. Las funciones `input()` y `model()` permiten que los componentes reciban y emitan datos usando signals, integrándose con el sistema de reactividad fina y preparando el camino para zoneless change detection.

`input()` es una función que declara un input de solo lectura como signal. Soporta `input.required()`, `input(initialValue)` y opciones como `alias` y `transform`. La ventaja principal es que el valor se puede usar en `computed()` y `effect()` sin necesidad de `ngOnChanges`. `model()` es una signal escribible bidireccional que reemplaza el patrón `@Input() + @Output()` para two-way binding, permitiendo que el hijo modifique el valor y el padre reciba los cambios automáticamente con sintaxis `[(modelName)]`.

Estas APIs funcionan sin Zone.js: cuando un `input()` cambia, Angular sabe exactamente qué componentes deben re-evaluarse. Además, `input.required()` hace que el binding sea obligatorio en tiempo de compilación (TypeScript exige que el padre lo provea), detectando errores más temprano que `@Input({ required: true })`.

## Sintaxis

```typescript
// Input signals (solo lectura)
import { Component, input, computed } from '@angular/core';

@Component({
  selector: 'app-saludo',
  standalone: true,
  template: `
    <h2>Hola, {{ nombre() }}</h2>
    <p>Nombre en mayúsculas: {{ nombreMayus() }}</p>
  `
})
export class SaludoComponent {
  // Input requerido
  readonly nombre = input.required<string>();

  // Input con valor por defecto
  readonly color = input('blue');

  // Input con transform
  readonly edad = input(0, { transform: (v: number | string) => Number(v) });

  // Computed que usa el input signal
  readonly nombreMayus = computed(() => this.nombre().toUpperCase());
}

// Uso padre: <app-saludo [nombre]="'Ana'" [color]="'red'" [edad]="30" />

// Model signal (two-way binding)
@Component({
  selector: 'app-contador',
  standalone: true,
  template: `
    <p>Valor: {{ valor() }}</p>
    <button (click)="incrementar()">Incrementar</button>
  `
})
export class ContadorComponent {
  readonly valor = model(0);

  incrementar(): void {
    this.valor.update(v => v + 1);
    // El padre recibe el cambio automáticamente
  }
}

// Uso padre con two-way binding:
// <app-contador [(valor)]="contadorPadre" />
```

## Ejemplo práctico

```typescript
// Componente Rating con model signal
@Component({
  selector: 'app-rating',
  standalone: true,
  template: `
    <div>
      @for (estrella of estrellas; track $index; let i = $index) {
        <span
          (click)="seleccionar(i + 1)"
          [style.color]="(i + 1) <= valor() ? 'gold' : 'gray'"
          style="cursor: pointer; font-size: 24px;"
        >
          ★
        </span>
      }
    </div>
  `
})
export class RatingComponent {
  readonly valor = model(0);
  readonly estrellas = Array(5).fill(0);

  seleccionar(n: number): void {
    this.valor.set(n);
  }
}

// Uso: <app-rating [(valor)]="rating" />
// El padre puede leer y escribir rating directamente

// Componente con input alias y computed
@Component({
  selector: 'app-tarjeta',
  standalone: true,
  template: `
    <div [class.destacada]="esDestacada()">
      <h3>{{ titulo() }}</h3>
      <p>{{ descripcion() }}</p>
    </div>
  `
})
export class TarjetaComponent {
  readonly titulo = input.required<string>();
  readonly descripcion = input('');
  readonly destacada = input(false, { alias: 'esDestacada' });
}
```

## Errores comunes

- **Confundir `input()` con `model()`**: `input()` es de solo lectura (el hijo no puede modificar el valor recibido). Si el hijo necesita modificar y notificar al padre, usar `model()`.
- **Olvidar que `input()` retorna una signal**: En el template se usa `{{ nombre() }}` (con paréntesis), no `{{ nombre }}`.
- **Usar `input.required()` sin proveer el binding**: TypeScript dará error en tiempo de compilación, lo cual es deseable. Asegurarse de que todos los padres pasen el input requerido.

## Recursos
- [Angular Docs — Input signals](https://angular.dev/guide/signals/inputs)
- [Angular Docs — Model signals](https://angular.dev/guide/signals/model)
