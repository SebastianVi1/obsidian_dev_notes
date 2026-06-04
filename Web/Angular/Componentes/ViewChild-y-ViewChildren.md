---
title: "@ViewChild y @ViewChildren"
categoria: Angular
subcategoria: Componentes
nivel: intermedio
fecha: 2026-06-03
tags: [angular, viewchild, viewchildren, elementref, template-reference, query]
---

# @ViewChild y @ViewChildren

## ¿Qué es?

`@ViewChild` y `@ViewChildren` son decoradores que permiten acceder desde el código TypeScript del componente a elementos del DOM, componentes hijos o directivas presentes en la plantilla. Mientras que `@ViewChild` devuelve una única referencia (la primera coincidencia), `@ViewChildren` devuelve un `QueryList` que contiene todas las coincidencias y se actualiza dinámicamente.

Estas consultas pueden resolverse por tipo de componente, por template reference variable (sintaxis `#miRef` en el HTML) o por tokens de inyección de directivas. Son especialmente útiles para manipular directamente el DOM (aunque debería ser el último recurso), leer valores de formularios nativos, o comunicarse con componentes hijos cuando `@Input()`/`@Output()` no es práctico.

Desde Angular 17+, `@ViewChild` admite la opción `{ read: ElementRef }` y puede consultar señales (signal queries). Además, con `{ static: true }` se indica si el elemento existe desde el inicio del ciclo de vida; con `false` (por defecto) espera a `ngAfterViewInit` para estar disponible.

## Sintaxis

```typescript
import { Component, ViewChild, ViewChildren,
         ElementRef, QueryList, AfterViewInit } from '@angular/core';

@Component({
  selector: 'app-demo',
  standalone: true,
  template: `
    <input #inputRef type="text" />
    <p #parrafoRef *ngFor="let i of items">{{ i }}</p>
  `
})
export class DemoComponent implements AfterViewInit {
  @ViewChild('inputRef') input!: ElementRef<HTMLInputElement>;
  @ViewChildren('parrafoRef') parrafos!: QueryList<ElementRef>;

  items = ['A', 'B', 'C'];

  ngAfterViewInit(): void {
    this.input.nativeElement.focus();
    console.log('Cantidad de párrafos:', this.parrafos.length);
  }
}
```

## Ejemplo práctico

```typescript
// Componente padre que llama métodos de un hijo directamente
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { ModalComponent } from './modal.component';

@Component({
  selector: 'app-padre',
  standalone: true,
  imports: [ModalComponent],
  template: `
    <button (click)="abrirModal()">Abrir modal</button>
    <app-modal #modal />
  `
})
export class PadreComponent {
  @ViewChild('modal') modalHijo!: ModalComponent;

  abrirModal(): void {
    this.modalHijo.abrir();
  }
}

// ModalComponent
@Component({
  selector: 'app-modal',
  standalone: true,
  template: `
    @if (visible) {
      <div class="modal">Contenido del modal</div>
    }
  `
})
export class ModalComponent {
  visible = false;
  abrir() { this.visible = true; }
  cerrar() { this.visible = false; }
}
```

## Errores comunes

- **Acceder a `@ViewChild` en `ngOnInit`**: Con `static: false`, la referencia solo está disponible en `ngAfterViewInit`.
- **Olvidar el tipo en `ElementRef`**: Usar `ElementRef` sin genérico pierde type safety. Preferir `ElementRef<HTMLInputElement>`.
- **Confundir `@ViewChild` con `@ContentChild`**: ViewChild busca en la plantilla propia; ContentChild busca en el contenido proyectado con `ng-content`.

## Recursos
- [Angular Docs — ViewChild](https://angular.dev/api/core/ViewChild)
- [Angular Docs — ViewChildren](https://angular.dev/api/core/ViewChildren)
