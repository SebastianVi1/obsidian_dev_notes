---
title: "Pipes personalizados"
categoria: Angular
subcategoria: Pipes
nivel: intermedio
fecha: 2026-06-03
tags: [angular, pipes, pipetransform, pure, impure, personalizados]
---

# Pipes personalizados

## ¿Qué es?

Angular permite crear pipes personalizados para encapsular lógica de transformación reutilizable que no está cubierta por los pipes integrados. Un pipe se define como una clase decorada con `@Pipe` que implementa la interfaz `PipeTransform` con su método `transform(value: T, ...args: unknown[])`. El pipe se registra con `standalone: true` para ser importado directamente en componentes standalone.

La propiedad `pure` del decorador `@Pipe` determina el comportamiento de detección de cambios: los **pipes puros** (`pure: true`, por defecto) solo se ejecutan cuando cambia la referencia del valor de entrada (inmutabilidad), lo que los hace eficientes. Los **pipes impuros** (`pure: false`) se ejecutan en cada ciclo de detección de cambios, lo cual es necesario para datos que mutan internamente (arrays modificados con `.push()` sin cambiar la referencia) pero penaliza el rendimiento.

Desde Angular 16+, se recomienda preferir funciones puras o `computed()` signals para transformaciones simples en lugar de pipes impuros. Los pipes siguen siendo ideales para formateo reutilizable (monedas, fechas, filtros de texto) y para proveer consistencia visual a través de la aplicación.

## Sintaxis

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'truncate',
  standalone: true
})
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 50, suffix = '...'): string {
    if (!value) return '';
    if (value.length <= limit) return value;
    return value.substring(0, limit).trimEnd() + suffix;
  }
}

// Uso en template: {{ textoLargo | truncate:30:'…' }}
```

## Ejemplo práctico

```typescript
// Pipe que filtra arrays por término de búsqueda (impuro)
@Pipe({
  name: 'filtrar',
  standalone: true,
  pure: false // Necesario porque el array puede mutar sin cambiar referencia
})
export class FiltrarPipe implements PipeTransform {
  transform<T extends Record<string, unknown>>(
    items: T[] | null,
    campo: keyof T,
    termino: string
  ): T[] {
    if (!items || !termino) return items ?? [];
    const lower = termino.toLowerCase();
    return items.filter(item =>
      String(item[campo]).toLowerCase().includes(lower)
    );
  }
}

// Uso: *ngFor="let user of usuarios | filtrar:'nombre':searchInput"

// Pipe de duración relativa (puro)
@Pipe({
  name: 'tiempoRelativo',
  standalone: true
})
export class TiempoRelativoPipe implements PipeTransform {
  transform(fecha: Date | string): string {
    const ahora = Date.now();
    const entonces = new Date(fecha).getTime();
    const diff = Math.floor((ahora - entonces) / 1000);

    if (diff < 60) return 'Ahora mismo';
    if (diff < 3600) return `Hace ${Math.floor(diff / 60)} min`;
    if (diff < 86400) return `Hace ${Math.floor(diff / 3600)} h`;
    if (diff < 604800) return `Hace ${Math.floor(diff / 86400)} días`;
    return new Date(fecha).toLocaleDateString();
  }
}

// Uso: {{ ultimoLogin | tiempoRelativo }}
```

## Errores comunes

- **Usar pipes impuros sin necesidad**: Un pipe impuro se ejecuta en cada ciclo de change detection. Si el dato no muta sino que se reasigna, usar `pure: true` (por defecto) es más eficiente.
- **Pipe que muta el valor de entrada**: Un pipe debe transformar, no mutar. Si modifica el objeto o array original, puede causar efectos colaterales difíciles de rastrear.
- **Comparaciones pesadas en pipes impuros**: Si la transformación es costosa (ordenamiento, filtrado sobre listas grandes) y se ejecuta en cada frame, la UI se vuelve lenta. Cachear resultados o mover la lógica al componente.

## Recursos
- [Angular Docs — Custom pipes](https://angular.dev/guide/pipes/transform-data)
- [Angular Docs — PipeTransform](https://angular.dev/api/core/PipeTransform)
