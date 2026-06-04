---
title: "Directivas personalizadas"
categoria: Angular
subcategoria: Directivas
nivel: intermedio
fecha: 2026-06-03
tags: [angular, directivas, directive, elementref, renderer2, personalizadas]
---

# Directivas personalizadas

## ¿Qué es?

Las directivas personalizadas permiten encapsular comportamientos reutilizables que modifican elementos del DOM. Se crean con el decorador `@Directive`, que acepta un `selector` (generalmente un atributo CSS entre corchetes, como `[appHighlight]`) para identificar qué elementos reciben el comportamiento. A diferencia de los componentes, las directivas no tienen template propio: trabajan sobre elementos existentes.

El acceso al DOM debe hacerse a través de `ElementRef` (referencia al elemento host) y `Renderer2` (API de Angular para manipular el DOM de forma segura, compatible con server-side rendering y web workers). Manipular `nativeElement` directamente puede romper en entornos sin DOM real (SSR).

Las directivas pueden aceptar inputs con `@Input()` usando el mismo nombre del selector para pasar valores directamente en el binding. Por ejemplo, una directiva `[appHighlight]="color"` puede recibir el color como input. Desde Angular 15+, también soportan signals para reactividad.

## Sintaxis

```typescript
import { Directive, ElementRef, Renderer2,
         Input, HostListener } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true
})
export class HighlightDirective {
  @Input('appHighlight') colorResaltado = 'yellow';

  constructor(
    private el: ElementRef,
    private renderer: Renderer2
  ) {}

  @HostListener('mouseenter') onMouseEnter() {
    this.resaltar(this.colorResaltado);
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.resaltar('');
  }

  private resaltar(color: string) {
    this.renderer.setStyle(
      this.el.nativeElement,
      'background-color',
      color
    );
  }
}

// Uso: <p [appHighlight]="'lightblue'">Texto con highlight</p>
```

## Ejemplo práctico

```typescript
// Directiva que corta texto largo con ellipsis y tooltip
@Directive({
  selector: '[appTruncate]',
  standalone: true
})
export class TruncateDirective {
  @Input() maxLength = 50;

  constructor(private el: ElementRef, private renderer: Renderer2) {}

  @HostListener('mouseenter') showTooltip() {
    const text = this.el.nativeElement.textContent;
    if (text.length > this.maxLength) {
      this.renderer.setAttribute(
        this.el.nativeElement, 'title', text
      );
    }
  }

  ngOnInit(): void {
    const text = this.el.nativeElement.textContent;
    if (text.length > this.maxLength) {
      this.renderer.setProperty(
        this.el.nativeElement,
        'textContent',
        text.substring(0, this.maxLength) + '...'
      );
    }
  }
}

// Uso: <p appTruncate [maxLength]="30">Texto muy largo...</p>
```

## Errores comunes

- **Manipular el DOM directamente con `nativeElement.style`**: Evita el sandbox de Angular y puede romper en SSR. Siempre usar `Renderer2`.
- **Olvidar `standalone: true`**: Sin standalone ni NgModule que la declare, la directiva no se reconoce y Angular lanza un error de plantilla.
- **Nombrar el input igual que el selector sin asignarle valor**: Angular asigna el atributo al input automáticamente si coinciden los nombres, lo cual puede causar confusiones con valores booleanos.

## Recursos
- [Angular Docs — Attribute Directives](https://angular.dev/guide/directives/attribute-directives)
- [Angular Docs — Renderer2](https://angular.dev/api/core/Renderer2)
