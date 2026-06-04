---
title: "Content Projection con ng-content"
categoria: Angular
subcategoria: Componentes
nivel: intermedio
fecha: 2026-06-03
tags: [angular, content-projection, ng-content, slots, select, ngprojectas]
---

# Content Projection con ng-content

## ¿Qué es?

Content Projection es el patrón que permite a un componente Angular recibir y mostrar contenido HTML que es pasado desde su componente padre. Funciona de manera análoga a los `children` en React o los `slots` en Vue. El elemento `<ng-content>` actúa como un marcador de posición que Angular reemplaza con el contenido proyectado durante el renderizado.

Existen tres tipos de proyección: **single slot** (un solo `<ng-content>` sin selector, el más simple), **multi slot** (múltiples `<ng-content>` con selectores CSS para distribuir contenido en regiones específicas), y **conditional projection** (combinando `@if` con múltiples `<ng-content>`). Además, la directiva `ngProjectAs` permite que contenido envuelto en un contenedor se proyecte como si perteneciera a un selector específico.

La proyección de contenido es fundamental para crear componentes reutilizables como cards, modals, tabs y layouts, donde la estructura la define el componente hijo pero el contenido lo proporciona quien lo consume.

## Sintaxis

```typescript
@Component({
  selector: 'app-card',
  standalone: true,
  template: `
    <div class="card">
      <div class="card-header">
        <ng-content select="[cabecera]" />
      </div>
      <div class="card-body">
        <ng-content />
      </div>
      <div class="card-footer">
        <ng-content select="[pie]" />
      </div>
    </div>
  `
})
export class CardComponent {}
```

## Ejemplo práctico

```typescript
// Uso del componente con multi-slot projection
import { Component } from '@angular/core';
import { CardComponent } from './card.component';

@Component({
  selector: 'app-padre',
  standalone: true,
  imports: [CardComponent],
  template: `
    <app-card>
      <h3 cabecera>Titulo de la tarjeta</h3>
      <p>Este es el cuerpo, proyectado en el slot por defecto.</p>
      <button pie>Acción</button>
    </app-card>

    <!-- ngProjectAs: proyectar un grupo con un selector específico -->
    <app-card>
      <h3 cabecera>Otra tarjeta</h3>
      <p>Cuerpo</p>
      <ng-container ngProjectAs="[pie]">
        <button>Cancelar</button>
        <button>Aceptar</button>
      </ng-container>
    </app-card>
  `
})
export class PadreComponent {}
```

## Errores comunes

- **Selectores de ng-content en el elemento incorrecto**: `<ng-content select=".clase">` proyecta contenido con esa clase, pero solo selecciona elementos directos, no descendientes anidados.
- **No vaciar selectores previos**: Si usas multi-slot, `<ng-content>` sin `select` captura todo lo que no fue capturado por los selectores específicos.
- **Proyección de contenido dinámico**: El contenido proyectado se evalúa en el contexto del padre, no del hijo. Las variables del hijo no están disponibles en el contenido proyectado.

## Recursos
- [Angular Docs — Content Projection](https://angular.dev/guide/components/content-projection)
- [Angular Docs — Multi-slot content projection](https://angular.dev/guide/components/content-projection#multi-slot-content-projection)
