---
title: "Parámetros de ruta"
categoria: Angular
subcategoria: Routing
nivel: intermedio
fecha: 2026-06-03
tags: [angular, routing, activatedroute, params, queryparams, snapshot, observable]
---

# Parámetros de ruta

## ¿Qué es?

Los parámetros de ruta permiten pasar datos dinámicos a través de la URL. Angular soporta dos tipos principales: **parámetros de ruta** (definidos en el path con `:parametro`, como `/productos/:id`) y **query parameters** (pares clave-valor después del `?`, como `/productos?categoria=ropa&orden=precio`). Ambos se acceden mediante el servicio `ActivatedRoute`.

`ActivatedRoute` proporciona dos formas de leer parámetros: mediante `snapshot` (valor estático en el momento de la navegación) y mediante observables (`params`, `queryParams`, `paramMap`, `queryParamMap`). Usar snapshot es adecuado cuando el componente se crea una sola vez; usar observables es necesario cuando el componente puede reutilizarse para diferentes valores de parámetros (por ejemplo, navegar de `/producto/1` a `/producto/2` sin destruir el componente).

La estrategia de reutilización de componentes (`RouteReuseStrategy`) determina si Angular destruye y recrea el componente al cambiar de parámetro. Con `withComponentInputBinding()` (Angular 16+), los parámetros de ruta y query params se pueden vincular directamente a `@Input()` del componente, simplificando el código.

## Sintaxis

```typescript
// app.routes.ts — Rutas con parámetros
export const routes: Routes = [
  { path: 'productos/:id', component: ProductoDetalleComponent },
  { path: 'buscar', component: BuscarComponent }
];

// ProductoDetalleComponent — Lectura con ActivatedRoute
@Component({
  selector: 'app-producto-detalle',
  standalone: true,
  template: `<p>Producto ID: {{ productoId() }}</p>`
})
export class ProductoDetalleComponent implements OnInit {
  private route = inject(ActivatedRoute);
  productoId = signal<string>('');

  ngOnInit(): void {
    // Usando observable (recomendado para navegación entre mismos componentes)
    this.route.paramMap.subscribe(params => {
      this.productoId.set(params.get('id') ?? '');
    });

    // Alternativa con snapshot (una sola lectura)
    // const id = this.route.snapshot.paramMap.get('id');
  }
}
```

## Ejemplo práctico

```typescript
// BuscarComponent — Lectura y escritura de query params
@Component({
  selector: 'app-buscar',
  standalone: true,
  template: `
    <input [ngModel]="query()" (ngModelChange)="buscar($event)" />
    <select [ngModel]="categoria()" (ngModelChange)="filtrar($event)">
      <option value="todos">Todos</option>
      <option value="ropa">Ropa</option>
    </select>
  `
})
export class BuscarComponent implements OnInit {
  private route = inject(ActivatedRoute);
  private router = inject(Router);

  query = signal('');
  categoria = signal('todos');

  ngOnInit(): void {
    this.route.queryParamMap.subscribe(params => {
      this.query.set(params.get('q') ?? '');
      this.categoria.set(params.get('cat') ?? 'todos');
    });
  }

  buscar(valor: string) {
    this.router.navigate([], {
      queryParams: { q: valor, cat: this.categoria() },
      queryParamsHandling: 'merge'
    });
  }
}
```

## Errores comunes

- **Solo usar `snapshot` en componentes reutilizados**: Si se navega de `/producto/1` a `/producto/2`, `ngOnInit` no se vuelve a ejecutar. Usar el observable `paramMap`.
- **No manejar valores nulos de parámetros**: `params.get('id')` puede devolver `null`. Siempre proveer un valor por defecto con `??` o validar.
- **Acumular query params sin `queryParamsHandling`**: `'merge'` mantiene params existentes; omitirlo los reemplaza todos.

## Recursos
- [Angular Docs — ActivatedRoute](https://angular.dev/api/router/ActivatedRoute)
- [Angular Docs — Router reference](https://angular.dev/guide/routing/router-reference)
