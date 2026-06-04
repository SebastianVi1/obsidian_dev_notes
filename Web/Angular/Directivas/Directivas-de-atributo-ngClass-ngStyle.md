---
title: "Directivas de atributo: ngClass, ngStyle"
categoria: Angular
subcategoria: Directivas
nivel: basico
fecha: 2026-06-03
tags: [angular, directivas, ngclass, ngstyle, class-binding, style-binding]
---

# Directivas de atributo: ngClass, ngStyle

## ¿Qué es?

Las directivas de atributo modifican la apariencia o el comportamiento de un elemento existente sin alterar la estructura del DOM. `[ngClass]` y `[ngStyle]` son las dos directivas de atributo integradas más usadas: la primera permite agregar o quitar clases CSS dinámicamente, y la segunda aplica estilos inline de manera programática.

`[ngClass]` acepta una cadena, un array de cadenas o un objeto donde las claves son nombres de clase y los valores son booleanos que determinan si la clase se aplica. `[ngStyle]` acepta un objeto donde las claves son propiedades CSS (en camelCase o kebab-case entre comillas) y los valores son los estilos a aplicar.

Es importante distinguir `[ngClass]` del class binding simple `[class.miClase]="expresion"`, que es más conciso para una sola clase. `[ngClass]` brilla cuando se necesita aplicar múltiples clases condicionales simultáneamente. De igual forma, `[style.width.px]="valor"` es más eficiente que `[ngStyle]` para propiedades individuales.

## Sintaxis

```typescript
@Component({
  selector: 'app-estilos',
  standalone: true,
  imports: [CommonModule],
  template: `
    <!-- ngClass con objeto -->
    <div [ngClass]="{
      'activo': isActivo,
      'deshabilitado': isDeshabilitado,
      'tema-oscuro': tema === 'dark'
    }">
      Contenido dinámico
    </div>

    <!-- ngStyle con objeto -->
    <div [ngStyle]="{
      'background-color': colorFondo,
      'font-size.px': tamanoFuente,
      'opacity': isVisible ? 1 : 0.5
    }">
      Texto con estilos dinámicos
    </div>
  `
})
export class EstilosComponent {
  isActivo = true;
  isDeshabilitado = false;
  tema = 'dark';
  colorFondo = '#1976d2';
  tamanoFuente = 16;
  isVisible = true;
}
```

## Ejemplo práctico

```typescript
// Alternativa moderna con class binding y style binding
@Component({
  selector: 'app-alerta',
  standalone: true,
  template: `
    <div
      class="alerta-base"
      [class.alerta-exito]="tipo === 'exito'"
      [class.alerta-error]="tipo === 'error'"
      [class.alerta-info]="tipo === 'info'"
      [style.border-left]="tipo === 'error' ? '4px solid red' : '4px solid green'"
    >
      {{ mensaje }}
    </div>
  `
})
export class AlertaComponent {
  @Input() tipo: 'exito' | 'error' | 'info' = 'info';
  @Input() mensaje = '';
}
```

## Errores comunes

- **Sobrescribir ngClass con class binding**: `[ngClass]` y `[class]` en el mismo elemento pueden generar comportamientos inesperados. Usar uno u otro.
- **Unidades en ngStyle**: Propiedades como `font-size` requieren unidad. Se puede usar `'font-size.px': 16` o `'font-size': '16px'`.
- **Mutación de objetos en ngClass/ngStyle**: Como Angular compara por referencia, al mutar un objeto existente en lugar de crear uno nuevo, el cambio puede no detectarse. Usar spread operator: `{ ...objAnterior, nuevaClase: true }`.

## Recursos
- [Angular Docs — Attribute directives](https://angular.dev/guide/directives/attribute-directives)
- [Angular Docs — Class and style binding](https://angular.dev/guide/templates/class-binding)
