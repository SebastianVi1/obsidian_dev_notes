---
title: "Pipes integrados de Angular"
categoria: Angular
subcategoria: Pipes
nivel: basico
fecha: 2026-06-03
tags: [angular, pipes, date, uppercase, currency, json, async, slice, percent, i18n]
---

# Pipes integrados de Angular

## ¿Qué es?

Los pipes en Angular son funciones que transforman datos para su visualización en el template sin modificar el valor original. Se aplican con el operador `|` (pipe) y pueden encadenarse para aplicar múltiples transformaciones secuencialmente. Angular incluye un conjunto de pipes integrados que cubren las necesidades más comunes de formateo.

Los pipes integrados más usados son: `DatePipe` (formatea fechas con soporte de locale, ej. `{{ fecha | date:'dd/MM/yyyy' }}`), `UpperCasePipe`/`LowerCasePipe`/`TitleCasePipe` (transformación de texto), `CurrencyPipe` (formatea montos con símbolo de moneda y locale, ej. `{{ precio | currency:'EUR' }}`), `DecimalPipe`/`PercentPipe` (formateo numérico), `JsonPipe` (muestra objetos como JSON, ideal para debugging), `SlicePipe` (recorta arrays o strings), y `AsyncPipe` (se suscribe a Observables/Promises automáticamente).

Los pipes pueden aceptar parámetros separados por `:` y pueden ser puros (se ejecutan solo si la referencia del valor cambia) o impuros (se ejecutan en cada ciclo de detección de cambios). Los pipes integrados como `DatePipe` y `CurrencyPipe` dependen del locale configurado en la aplicación para el formato regional correcto.

## Sintaxis

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-pipes-demo',
  standalone: true,
  imports: [CommonModule],
  template: `
    <!-- Fecha con formato -->
    <p>Hoy: {{ hoy | date:'fullDate' }}</p>

    <!-- Moneda con locale -->
    <p>Precio: {{ precio | currency:'USD':'symbol':'1.2-2' }}</p>

    <!-- Porcentaje -->
    <p>Progreso: {{ 0.847 | percent:'1.0-2' }}</p>

    <!-- Texto -->
    <p>{{ 'angular es genial' | titlecase }}</p>

    <!-- JSON para debugging -->
    <pre>{{ usuario | json }}</pre>

    <!-- Slice: recorta array -->
    <p>Primeros 3: {{ items | slice:0:3 | json }}</p>

    <!-- Chaining: múltiples pipes -->
    <p>{{ fecha | date:'yyyy-MM-dd' | uppercase }}</p>
  `
})
export class PipesDemoComponent {
  hoy = new Date();
  precio = 2999.99;
  usuario = { nombre: 'Ana', rol: 'admin', activo: true };
  items = ['a', 'b', 'c', 'd', 'e'];
  fecha = new Date();
}
```

## Ejemplo práctico

```typescript
// Configuración de locale global (app.config.ts)
import { LOCALE_ID } from '@angular/core';
import localeEs from '@angular/common/locales/es';

registerLocaleData(localeEs);

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: LOCALE_ID, useValue: 'es' }
  ]
};

// Uso con locale español
// {{ precio | currency }} → "2.999,99 €"
// {{ hoy | date:'fullDate' }} → "martes, 3 de junio de 2026"
```

## Errores comunes

- **Confundir `slice` de pipe con `slice` de array**: `array.slice(0,3)` es JS, `array | slice:0:3` es el pipe en template. El pipe no muta el array original.
- **No configurar LOCALE_ID para formatos regionales**: Sin locale, DatePipe y CurrencyPipe usan `en-US` por defecto.
- **Usar pipes en lógica TypeScript sin inyectarlos**: Los pipes no son solo para templates; se pueden inyectar con `inject(DatePipe)` y usar `pipe.transform(value, args)` en la clase.

## Recursos
- [Angular Docs — Pipes](https://angular.dev/guide/pipes)
- [Angular Docs — CommonModule](https://angular.dev/api/common#commonmodule)
