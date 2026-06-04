---
title: "Ciclo de vida de componentes"
categoria: Angular
subcategoria: Fundamentos
nivel: intermedio
fecha: 2026-06-03
tags: [angular, lifecycle, ngOnInit, ngOnChanges, ngOnDestroy, hooks]
---

# Ciclo de vida de componentes

## ¿Qué es?

El ciclo de vida de un componente en Angular es el conjunto de etapas por las que pasa desde su creación hasta su destrucción. Angular proporciona hooks (métodos de interfaz) que permiten ejecutar código en momentos específicos del ciclo: inicialización, cambios en inputs, proyección de contenido, renderizado en el DOM, y destrucción.

Los hooks más utilizados son `ngOnInit` (inicialización tras recibir inputs), `ngOnChanges` (reacciona a cambios en `@Input()`), `ngAfterViewInit` (cuando la vista y sus hijos están renderizados) y `ngOnDestroy` (limpieza antes de destruir el componente). El orden de ejecución es determinista: constructor → ngOnChanges → ngOnInit → ngDoCheck → ngAfterContentInit → ngAfterContentChecked → ngAfterViewInit → ngAfterViewChecked → ngOnDestroy.

Con la introducción de signals en Angular 16+, `ngOnChanges` se vuelve menos necesario, ya que `computed()` y `effect()` reaccionan automáticamente a cambios de estado. Sin embargo, los hooks tradicionales siguen siendo fundamentales para integrar librerías externas y manejar tareas asíncronas.

## Sintaxis

```typescript
import {
  Component, Input, OnChanges, OnInit,
  AfterViewInit, OnDestroy, SimpleChanges, signal
} from '@angular/core';

@Component({
  selector: 'app-ciclo',
  standalone: true,
  template: `<p>{{ valor() }}</p>`
})
export class CicloComponent
  implements OnChanges, OnInit, AfterViewInit, OnDestroy {

  @Input() titulo = '';
  valor = signal(0);

  ngOnChanges(changes: SimpleChanges): void {
    console.log('Input cambió:', changes);
  }

  ngOnInit(): void {
    console.log('Componente inicializado');
    // Ideal para llamadas HTTP iniciales
  }

  ngAfterViewInit(): void {
    console.log('Vista renderizada, ideal para manipular DOM');
  }

  ngOnDestroy(): void {
    console.log('Componente destruido, limpiar suscripciones');
  }
}
```

## Ejemplo práctico

```typescript
// Componente que carga datos al inicializarse y limpia recursos
import { Component, OnInit, OnDestroy, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-usuarios',
  standalone: true,
  template: `
    <ul>
      @for (user of usuarios(); track user.id) {
        <li>{{ user.nombre }}</li>
      }
    </ul>
  `
})
export class UsuariosComponent implements OnInit, OnDestroy {
  private http = inject(HttpClient);
  private sub?: Subscription;
  usuarios = signal<{ id: number; nombre: string }[]>([]);

  ngOnInit(): void {
    this.sub = this.http
      .get<{ id: number; nombre: string }[]>('/api/usuarios')
      .subscribe(data => this.usuarios.set(data));
  }

  ngOnDestroy(): void {
    this.sub?.unsubscribe(); // Evitar memory leaks
  }
}
```

## Errores comunes

- **Hacer llamadas HTTP en el constructor**: El constructor se ejecuta antes de que los inputs estén disponibles. Usar `ngOnInit`.
- **No desuscribirse en `ngOnDestroy`**: Suscripciones vivas tras destruir el componente causan memory leaks.
- **Manipular el DOM en `ngOnInit`**: La vista aún no está renderizada; usar `ngAfterViewInit` para manipular HTML con `ElementRef`.

## Recursos
- [Angular Docs — Lifecycle hooks](https://angular.dev/guide/components/lifecycle)
- [Angular Docs — AfterViewInit](https://angular.dev/api/core/AfterViewInit)
