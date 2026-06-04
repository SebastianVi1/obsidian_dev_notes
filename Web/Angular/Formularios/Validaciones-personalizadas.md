---
title: "Validaciones personalizadas en formularios"
categoria: Angular
subcategoria: Formularios
nivel: intermedio
fecha: 2026-06-03
tags: [angular, validaciones, forms, validatorfn, abstractcontrol, async-validators]
---

# Validaciones personalizadas en formularios

## ¿Qué es?

Además de los validadores incorporados (`Validators.required`, `minLength`, `pattern`, `email`), Angular permite crear validadores personalizados para reglas de negocio específicas. Un validador es una función que recibe un `AbstractControl` y retorna un objeto de errores de validación (`{ [key: string]: any }`) o `null` si el valor es válido.

Los validadores pueden ser **síncronos** (`ValidatorFn`) o **asíncronos** (`AsyncValidatorFn`). Los asíncronos retornan `Promise<ValidationErrors | null>` o `Observable<ValidationErrors | null>` y son útiles para validaciones que requieren consultar un servidor (unicidad de email, username disponible, etc.). Se ejecutan solo si todas las validaciones síncronas pasan primero.

Los validadores pueden aplicarse a FormControl (un solo campo) o FormGroup (validación entre varios campos). Un caso común de cross-field validation es "confirmar contraseña", donde el valor de dos campos debe coincidir. Para ello, el validador se define a nivel de FormGroup y recibe el grupo completo para comparar sus controles.

## Sintaxis

```typescript
// Validador síncrono personalizado
import { ValidatorFn, AbstractControl, ValidationErrors } from '@angular/forms';

export function forbiddenNameValidator(forbiddenNames: string[]): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const forbidden = forbiddenNames.includes(control.value?.toLowerCase());
    return forbidden ? { forbiddenName: { value: control.value } } : null;
  };
}

// Validador cross-field: contraseñas coincidentes
export const passwordMatchValidator: ValidatorFn = (
  group: AbstractControl
): ValidationErrors | null => {
  const password = group.get('password')?.value;
  const confirm = group.get('confirmPassword')?.value;
  return password === confirm ? null : { passwordMismatch: true };
};

// Uso en FormBuilder
this.form = this.fb.group({
  username: ['', [
    Validators.required,
    forbiddenNameValidator(['admin', 'root'])
  ]],
  password: ['', [Validators.required, Validators.minLength(8)]],
  confirmPassword: ['', Validators.required]
}, { validators: passwordMatchValidator });
```

## Ejemplo práctico

```typescript
// Validador asíncrono: verificar email único
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import {
  AbstractControl, AsyncValidatorFn, ValidationErrors
} from '@angular/forms';
import { Observable, of } from 'rxjs';
import { map, catchError, debounceTime, switchMap, first } from 'rxjs/operators';

export function emailUnicoValidator(): AsyncValidatorFn {
  const http = inject(HttpClient);

  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) return of(null);

    return of(control.value).pipe(
      debounceTime(400),
      switchMap(email =>
        http.post<{ exists: boolean }>('/api/check-email', { email }).pipe(
          map(res => res.exists ? { emailTaken: true } : null),
          catchError(() => of(null))
        )
      ),
      first()
    );
  };
}

// Uso: se pasa como tercer argumento en FormBuilder
this.form = this.fb.group({
  email: ['', [Validators.required, Validators.email], [emailUnicoValidator()]]
});
```

## Errores comunes

- **El validador no retorna `null` en caso válido**: Si retorna `undefined` o no retorna, el control puede quedar en estado inválido.
- **Validaciones asíncronas que se ejecutan en cada keystroke**: Combinar con `debounceTime()` y verificar que el control tenga valor antes de llamar a la API.
- **Validadores a nivel de FormGroup que no se actualizan**: El validador de grupo se ejecuta cuando cualquier control hijo cambia. Si se modifica un control programáticamente, llamar a `form.updateValueAndValidity()` para forzar la reevaluación.

## Recursos
- [Angular Docs — Validators](https://angular.dev/guide/forms/reactive-forms#validating-form-inputs)
- [Angular Docs — AsyncValidatorFn](https://angular.dev/api/forms/AsyncValidator)
