---
title: "Directivas estructurales: *ngIf, *ngFor, ngSwitch"
categoria: Angular
subcategoria: Directivas
nivel: basico
fecha: 2026-06-03
tags: [angular, directivas, ngif, ngfor, ngswitch, trackby, control-flow]
---

# Directivas estructurales: *ngIf, *ngFor, ngSwitch

## ¿Qué es?

Las directivas estructurales modifican la estructura del DOM añadiendo, removiendo o manipulando elementos. Las tres más comunes son `*ngIf` (renderizado condicional), `*ngFor` (iteración sobre colecciones) y `[ngSwitch]` (condicional múltiple con casos). Se reconocen por el prefijo asterisco `*`, que es una sintaxis abreviada (syntactic sugar) que Angular expande internamente a un `<ng-template>`.

Desde Angular 17, se introduce el nuevo **control flow syntax** con `@if`, `@for` y `@switch` como alternativa moderna a las directivas estructurales tradicionales. Esta nueva sintaxis no requiere imports, es más legible y tiene mejor rendimiento. Sin embargo, las directivas clásicas siguen vigentes y son ampliamente usadas en proyectos existentes.

La directiva `*ngFor` tiene una función asociada crucial: `trackBy`. Sin ella, Angular destruye y recrea todos los elementos de la lista cuando esta cambia, lo cual es ineficiente. Con `trackBy`, Angular identifica qué elementos cambiaron y solo actualiza esos nodos del DOM.

## Sintaxis

```typescript
@Component({
  selector: 'app-estructurales',
  standalone: true,
  imports: [CommonModule], // Necesario para *ngIf, *ngFor, ngSwitch
  template: `
    <!-- *ngIf clásico -->
    <p *ngIf="visible; else vacio">El contenido es visible</p>
    <ng-template #vacio><p>No hay contenido</p></ng-template>

    <!-- *ngFor con trackBy -->
    <ul>
      <li *ngFor="let item of items; trackBy: trackById">
        {{ item.nombre }}
      </li>
    </ul>

    <!-- ngSwitch -->
    <div [ngSwitch]="estado">
      <p *ngSwitchCase="'cargando'">Cargando...</p>
      <p *ngSwitchCase="'error'">Error al cargar</p>
      <p *ngSwitchDefault>Datos listos</p>
    </div>
  `
})
export class EstructuralesComponent {
  visible = true;
  items = [{ id: 1, nombre: 'A' }, { id: 2, nombre: 'B' }];
  estado = 'cargando';

  trackById(index: number, item: { id: number }) {
    return item.id;
  }
}
```

## Ejemplo práctico

```typescript
// Control flow moderno (Angular 17+) — No necesita imports
@Component({
  selector: 'app-moderno',
  standalone: true,
  template: `
    @if (visible) {
      <p>Renderizado condicional moderno</p>
    } @else {
      <p>Contenido alternativo</p>
    }

    @for (item of items; track item.id) {
      <li>{{ item.nombre }}</li>
    } @empty {
      <li>La lista está vacía</li>
    }

    @switch (estado) {
      @case ('cargando') { <p>Cargando...</p> }
      @case ('error') { <p>Error</p> }
      @default { <p>Datos listos</p> }
    }
  `
})
export class ModernoComponent {
  visible = true;
  items = [{ id: 1, nombre: 'Angular' }];
  estado = 'ok';
}
```

## Errores comunes

- **Olvidar `trackBy` en `*ngFor`**: Sin trackBy, al modificar la lista se recrean todos los nodos, afectando el rendimiento.
- **Usar `*ngIf` y `*ngFor` en el mismo elemento**: Angular prohíbe dos directivas estructurales en un mismo elemento. Usar `<ng-container>` como wrapper.
- **No importar `CommonModule` o `BrowserModule`**: Las directivas `*ngIf`, `*ngFor` y `ngSwitch` requieren que el módulo que las contiene esté importado.

## Recursos
- [Angular Docs — Built-in directives](https://angular.dev/guide/directives)
- [Angular Docs — Control flow](https://angular.dev/guide/templates/control-flow)
