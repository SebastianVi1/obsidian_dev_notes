---
title: "Formularios dinámicos con FormArray"
categoria: Angular
subcategoria: Formularios
nivel: avanzado
fecha: 2026-06-03
tags: [angular, formarray, formularios-dinamicos, reactive-forms, addcontrol, removeat]
---

# Formularios dinámicos con FormArray

## ¿Qué es?

`FormArray` es una estructura de reactive forms que permite manejar colecciones dinámicas de controles. A diferencia de `FormGroup` (estructura fija de campos nombrados), `FormArray` contiene un array indexado de `AbstractControl` (pueden ser `FormControl`, `FormGroup` u otro `FormArray`) que pueden añadirse o eliminarse en tiempo de ejecución. Es la herramienta ideal para formularios donde el usuario puede agregar ítems dinámicamente: líneas de factura, habilidades, direcciones múltiples, etc.

`FormArray` expone métodos como `push()`, `removeAt()`, `insert()` y `clear()` para manipular la colección, así como `at()` para acceder a un control por índice. También hereda propiedades como `value`, `valid`, `length` y observables como `valueChanges`. Tiparlo correctamente con genéricos (`FormArray<FormGroup>`) mejora la experiencia de desarrollo y evita errores.

Para renderizar un `FormArray` en el template, se usa `formArrayName` en el contenedor y se itera sobre `controls` con `*ngFor` o `@for`. Cada índice se vincula con `[formGroupName]="i"` para enlazar el FormGroup hijo. El seguimiento de índices es crucial: al remover items, los índices se recalculan y los bindings deben reflejar los cambios correctamente.

## Sintaxis

```typescript
@Component({
  selector: 'app-habilidades',
  standalone: true,
  imports: [ReactiveFormsModule, FormsModule],
  template: `
    <form [formGroup]="form">
      <h3>Habilidades</h3>
      <div formArrayName="habilidades">
        @for (habilidad of habilidades.controls; track i; let i = $index) {
          <div [formGroupName]="i">
            <input formControlName="nombre" placeholder="Habilidad" />
            <input formControlName="nivel" type="number" />
            <button type="button" (click)="removerHabilidad(i)">X</button>
          </div>
        }
      </div>
      <button type="button" (click)="agregarHabilidad()">+ Añadir</button>
    </form>
  `
})
export class HabilidadesComponent {
  form = new FormGroup({
    habilidades: new FormArray<FormGroup>([])
  });

  get habilidades(): FormArray<FormGroup> {
    return this.form.get('habilidades') as FormArray<FormGroup>;
  }

  agregarHabilidad(): void {
    this.habilidades.push(this.fb.group({
      nombre: ['', Validators.required],
      nivel: [1, [Validators.min(1), Validators.max(10)]]
    }));
  }

  removerHabilidad(index: number): void {
    this.habilidades.removeAt(index);
  }
}
```

## Ejemplo práctico

```typescript
// Factura con líneas dinámicas y total calculado
@Component({
  selector: 'app-factura',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form">
      <div formArrayName="lineas">
        @for (linea of lineas.controls; track i; let i = $index) {
          <div [formGroupName]="i">
            <input formControlName="concepto" />
            <input formControlName="cantidad" type="number" />
            <input formControlName="precio" type="number" />
            <span>{{ calcularSubtotal(i) | currency }}</span>
            <button (click)="lineas.removeAt(i)">🗑</button>
          </div>
        }
      </div>
      <button type="button" (click)="agregarLinea()">+ Línea</button>
      <strong>Total: {{ total() | currency }}</strong>
    </form>
  `
})
export class FacturaComponent {
  form = this.fb.group({ lineas: this.fb.array<FormGroup>([]) });
  private fb = inject(FormBuilder);

  get lineas(): FormArray<FormGroup> { return this.form.controls.lineas; }

  agregarLinea(): void {
    this.lineas.push(this.fb.group({
      concepto: ['', Validators.required],
      cantidad: [1, [Validators.required, Validators.min(1)]],
      precio: [0, [Validators.required, Validators.min(0)]]
    }));
  }

  calcularSubtotal(i: number): number {
    const linea = this.lineas.at(i);
    return (linea.value.cantidad || 0) * (linea.value.precio || 0);
  }

  total = computed(() => {
    let t = 0;
    for (let i = 0; i < this.lineas.length; i++) {
      t += this.calcularSubtotal(i);
    }
    return t;
  });
}
```

## Errores comunes

- **Usar `*ngFor` sin `trackBy` en FormArray**: Al remover items, Angular puede reutilizar índices incorrectamente y causar errores de binding. Usar `trackBy: i` o `track i`.
- **Manipular FormArray sin actualizar valores del modelo**: `push()` y `removeAt()` actualizan el FormArray pero pueden no reflejarse si el componente no está correctamente enlazado.
- **Index desactualizado en validaciones cross-item**: Cuando un validador evalua items relativos, los índices pueden cambiar. Guardar referencias por ID, no por índice.

## Recursos
- [Angular Docs — FormArray](https://angular.dev/api/forms/FormArray)
- [Angular Docs — Dynamic forms](https://angular.dev/guide/forms/dynamic-forms)
