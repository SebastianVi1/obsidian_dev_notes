---
title: "Servicios y Dependency Injection"
categoria: Angular
subcategoria: Servicios-y-DI
nivel: basico
fecha: 2026-06-03
tags: [angular, servicios, dependency-injection, injectable, inject, di]
---

# Servicios y Dependency Injection

## ¿Qué es?

Los servicios en Angular son clases TypeScript que encapsulan lógica de negocio, acceso a datos, o funcionalidades compartidas que no pertenecen a un componente específico. Se decoran con `@Injectable()` y se registran en el sistema de Inyección de Dependencias (DI), el cual se encarga de instanciarlos y proveerlos donde se necesiten bajo el patrón singleton (una única instancia por inyector).

El sistema de DI de Angular es jerárquico: existen inyectores a nivel de aplicación (root), a nivel de componente y a nivel de elemento. Esto permite controlar el ámbito y ciclo de vida de los servicios. Con `providedIn: 'root'`, el servicio es un singleton global accesible desde toda la aplicación y se elimina mediante tree-shaking si no se usa.

La forma moderna de consumir servicios es mediante la función `inject()` (Angular 14+), que reemplaza la inyección por constructor tradicional. Esta función es más concisa, evita boilerplate, y funciona mejor con funciones auxiliares y guards. Para servicios que deben estar disponibles en un ámbito limitado, se usa `providers` en el decorador del componente.

## Sintaxis

```typescript
// Servicio moderno con inject() y providedIn: 'root'
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private usuarioActual = signal<Usuario | null>(null);

  login(credenciales: Credenciales): Observable<Usuario> {
    return this.http.post<Usuario>('/api/auth/login', credenciales);
  }

  get usuario() { return this.usuarioActual.asReadonly(); }
}

// Consumo en un componente con inject()
import { Component, inject } from '@angular/core';

@Component({
  selector: 'app-perfil',
  standalone: true,
  template: `<p>{{ auth.usuario()?.nombre }}</p>`
})
export class PerfilComponent {
  readonly auth = inject(AuthService);
}
```

## Ejemplo práctico

```typescript
// Servicio de logs con jerarquía de inyectores
@Injectable()
export class LoggerService {
  log(msg: string) { console.log(`[LOG] ${msg}`); }
}

// Proveído a nivel componente (instancia única para ese árbol)
@Component({
  selector: 'app-reportes',
  standalone: true,
  providers: [LoggerService],
  template: `...`
})
export class ReportesComponent {
  private logger = inject(LoggerService);

  generarReporte() {
    this.logger.log('Reporte generado');
  }
}
```

## Errores comunes

- **Olvidar `@Injectable()`**: Si el servicio inyecta otros servicios y no tiene `@Injectable()`, Angular no puede resolver sus dependencias.
- **Proveer el mismo servicio en root y en componente**: Crean instancias separadas; los datos no se comparten entre ellas. Usar una u otra según el alcance deseado.
- **Inyectar servicios en clases no Angular**: `inject()` solo funciona dentro del contexto de inyección de Angular (componentes, directivas, pipes, guards y otros servicios).

## Recursos
- [Angular Docs — Dependency Injection](https://angular.dev/guide/di)
- [Angular Docs — Injectable](https://angular.dev/api/core/Injectable)
