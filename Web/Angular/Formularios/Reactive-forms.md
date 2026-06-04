---
title: "Reactive Forms"
categoria: Angular
subcategoria: Formularios
nivel: intermedio
fecha: 2026-06-03
tags: [angular, reactive-forms, formgroup, formcontrol, formarray, formbuilder]
---

# Reactive Forms

## ¿Qué es?

Los Reactive Forms (formularios reactivos) son el enfoque programático y robusto para manejar formularios en Angular. A diferencia de los template-driven forms, la estructura del formulario (FormGroup, FormControl, FormArray) se define explícitamente en la clase TypeScript, lo que ofrece control total sobre la lógica de validación, los valores y los cambios de estado mediante observables.

Este enfoque requiere importar `ReactiveFormsModule`. Los bloques fundamentales son: `FormControl` (un campo individual), `FormGroup` (un conjunto de controles agrupados con su estado de validez) y `FormArray` (un array de controles dinámicos). `FormBuilder` simplifica la creación de estas estructuras con métodos como `group()`, `control()` y `array()`.

Los formularios reactivos exponen propiedades como `valueChanges` y `statusChanges` (Observables), lo que permite reaccionar a cambios en tiempo real. Son la opción preferida para formularios complejos, con validaciones personalizadas, lógica condicional y campos dinámicos. Además, son más fáciles de testear al tener la lógica en la clase y no en el template.

## Sintaxis

```typescript
import { Component, inject } from '@angular/core';
import {
  FormBuilder, FormGroup, Validators,
  ReactiveFormsModule
} from '@angular/forms';

@Component({
  selector: 'app-registro',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <input formControlName="nombre" />
      @if (form.controls.nombre.invalid && form.controls.nombre.touched) {
        <small>Nombre es requerido</small>
      }

      <input formControlName="email" />

      <button type="submit" [disabled]="form.invalid">Enviar</button>
    </form>
  `
})
export class RegistroComponent {
  private fb = inject(FormBuilder);

  form: FormGroup = this.fb.group({
    nombre: ['', [Validators.required, Validators.minLength(3)]],
    email: ['', [Validators.required, Validators.email]]
  });

  onSubmit(): void {
    if (this.form.valid) {
      console.log('Datos:', this.form.value);
    }
  }
}
```

## Ejemplo práctico

```typescript
// Uso avanzado con valueChanges, disable y reset
@Component({
  selector: 'app-perfil',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="guardar()">
      <input formControlName="bio" />
      <p>Caracteres restantes: {{ caracteresRestantes() }}</p>
      <button>Guardar</button>
      <button type="button" (click)="form.reset()">Resetear</button>
    </form>
  `
})
export class PerfilComponent implements OnInit {
  form = new FormGroup({
    bio: new FormControl('', [Validators.maxLength(200)])
  });
  caracteresRestantes = signal(200);

  ngOnInit(): void {
    this.form.controls.bio.valueChanges.subscribe(valor => {
      this.caracteresRestantes.set(200 - (valor?.length ?? 0));
    });
  }

  guardar(): void {
    if (this.form.valid) {
      this.form.controls.bio.disable();
      // Llamar API... luego habilitar
      this.form.controls.bio.enable();
    }
  }
}
```

## Errores comunes

- **Confundir `setValue()` con `patchValue()`**: `setValue()` requiere proporcionar valores para TODOS los controles del FormGroup; `patchValue()` permite actualizar solo algunos campos.
- **No importar `ReactiveFormsModule`**: Angular lanza un error de `formGroup` no encontrado en el template si el módulo no está importado.
- **Mutación directa del FormControl**: Usar `form.controls.nombre.setValue()` en lugar de asignar directamente a la propiedad del modelo.

## Recursos
- [Angular Docs — Reactive forms](https://angular.dev/guide/forms/reactive-forms)
- [Angular Docs — FormBuilder](https://angular.dev/api/forms/FormBuilder)
