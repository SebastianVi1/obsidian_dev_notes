---
title: "Template-driven Forms"
categoria: Angular
subcategoria: Formularios
nivel: basico
fecha: 2026-06-03
tags: [angular, formularios, template-driven, ngmodel, formsmodule]
---

# Template-driven Forms

## ¿Qué es?

Los formularios template-driven son la forma más sencilla y declarativa de manejar formularios en Angular. La lógica del formulario se define principalmente en el template HTML usando directivas como `ngModel`, mientras que Angular infiere automáticamente la estructura del formulario (FormGroup, FormControl) a partir del DOM. Son ideales para formularios simples, prototipos rápidos y equipos con fuerte background en HTML.

Para usar template-driven forms, se debe importar `FormsModule`. La directiva `ngModel` establece un enlace bidireccional con una propiedad del componente y registra automáticamente el control en el FormGroup implícito. Las validaciones se aplican mediante atributos HTML5 (`required`, `minlength`, `pattern`) y con directivas de validación de Angular (`#campo="ngModel"` para acceder al estado de validez).

La referencia de template `#miForm="ngForm"` da acceso al objeto `NgForm`, que expone propiedades como `valid`, `invalid`, `pristine`, `dirty`, `touched`, `submitted` y `value`. Esto permite controlar el envío del formulario y mostrar mensajes de error condicionalmente sin escribir lógica TypeScript adicional.

## Sintaxis

```typescript
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #loginForm="ngForm" (ngSubmit)="onSubmit(loginForm)">
      <input
        type="email"
        name="email"
        [(ngModel)]="modelo.email"
        required
        email
        #emailCtrl="ngModel"
      />
      @if (emailCtrl.invalid && emailCtrl.touched) {
        <small>Email inválido</small>
      }

      <input
        type="password"
        name="password"
        [(ngModel)]="modelo.password"
        required
        minlength="6"
      />

      <button type="submit" [disabled]="loginForm.invalid">
        Iniciar sesión
      </button>
    </form>
  `
})
export class LoginComponent {
  modelo = { email: '', password: '' };

  onSubmit(form: NgForm) {
    if (form.valid) {
      console.log('Datos enviados:', this.modelo);
    }
  }
}
```

## Ejemplo práctico

```typescript
// Formulario con ngModelGroup para agrupar campos anidados
@Component({
  selector: 'app-registro',
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #form="ngForm" (ngSubmit)="onSubmit(form)">
      <div ngModelGroup="direccion">
        <input name="calle" [(ngModel)]="usuario.direccion.calle" required />
        <input name="ciudad" [(ngModel)]="usuario.direccion.ciudad" required />
      </div>
      <pre>{{ form.value | json }}</pre>
      <!-- Output: { direccion: { calle: '...', ciudad: '...' } } -->
    </form>
  `
})
export class RegistroComponent {
  usuario = { direccion: { calle: '', ciudad: '' } };
  onSubmit(form: NgForm) { /* ... */ }
}
```

## Errores comunes

- **Olvidar el atributo `name`**: Sin `name`, `ngModel` no puede registrar el control en el FormGroup y los valores no se incluyen en `form.value`.
- **Usar `[(ngModel)]` sin `FormsModule`**: Angular lanza un error de plantilla. Importar `FormsModule` en el componente standalone o en el NgModule correspondiente.
- **Validar solo en el submit**: La experiencia de usuario mejora mostrando errores cuando el campo es `touched` (el usuario interactuó) en lugar de esperar al submit.

## Recursos
- [Angular Docs — Template-driven forms](https://angular.dev/guide/forms/template-driven-forms)
- [Angular Docs — NgModel](https://angular.dev/api/forms/NgModel)
