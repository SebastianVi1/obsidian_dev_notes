---
title: "@HostBinding y @HostListener"
categoria: Angular
subcategoria: Componentes
nivel: intermedio
fecha: 2026-06-03
tags: [angular, hostbinding, hostlistener, host, decoradores, css]
---

# @HostBinding y @HostListener

## ¿Qué es?

`@HostBinding` y `@HostListener` son decoradores que permiten interactuar con el elemento host de un componente o directiva sin necesidad de usar `Renderer2` o manipular el DOM directamente. El elemento host es el elemento HTML que Angular crea para representar el componente (por ejemplo, `<app-mi-componente>`).

`@HostBinding` vincula una propiedad de la clase TypeScript con una propiedad, atributo o clase CSS del elemento host. `@HostListener` suscribe un método de la clase a un evento del elemento host (click, keydown, mouseenter, etc.). Ambos decoradores ofrecen una alternativa declarativa y más limpia a la manipulación imperativa del DOM con `ElementRef`.

Desde Angular 15+, se recomienda usar la propiedad `host` directamente en el decorador `@Component` o `@Directive` como alternativa más moderna y concisa. Esta aproximación agrupa los bindings del host en un solo lugar y es compatible con signals.

## Sintaxis

```typescript
// Enfoque con decoradores (tradicional)
import { Directive, HostBinding, HostListener } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true,
  host: {
    '[class.active]': 'isActive',
    '(mouseenter)': 'onMouseEnter()',
    '(mouseleave)': 'onMouseLeave()'
  }
})
export class HighlightDirective {
  // Propiedad que vincula la clase CSS 'active' al host
  @HostBinding('class.active') isActive = false;

  @HostListener('mouseenter') onMouseEnter() {
    this.isActive = true;
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.isActive = false;
  }
}
```

## Ejemplo práctico

```typescript
// Componente con host bindings modernos
import { Component, Input, HostBinding } from '@angular/core';

@Component({
  selector: 'app-boton',
  standalone: true,
  host: {
    '[class.deshabilitado]': 'disabled',
    '[attr.aria-disabled]': 'disabled',
    '(click)': 'onClick()',
    'role': 'button',
    '[style.cursor]': "disabled ? 'not-allowed' : 'pointer'"
  },
  template: `<ng-content />`
})
export class BotonComponent {
  @Input() disabled = false;

  onClick(): void {
    if (!this.disabled) {
      console.log('Botón clickeado');
    }
  }
}

// Uso: <app-boton [disabled]="true">Texto del botón</app-boton>
```

## Errores comunes

- **Confundir el ámbito de `@HostListener`**: El listener se aplica al elemento host, no a los elementos dentro del template. Para eventos internos, usar `(event)` en la plantilla.
- **`@HostBinding` compite con CSS `:host`**: Si defines `:host { background: red; }` en los estilos y también `@HostBinding('style.background')`, ambos se aplican y pueden generar conflictos.
- **Olvidar que los bindings del host afectan a todos los usos del componente**: El estilo o clase aplicada afecta al elemento `<app-boton>` en todos los lugares donde se use.

## Recursos
- [Angular Docs — HostBinding](https://angular.dev/api/core/HostBinding)
- [Angular Docs — Component host elements](https://angular.dev/guide/components/host-elements)
