---
title: "Inyectores y providers"
categoria: Angular
subcategoria: Servicios-y-DI
nivel: intermedio
fecha: 2026-06-03
tags: [angular, inyectores, providers, useclass, usevalue, usefactory, injectiontoken]
---

# Inyectores y providers

## ¿Qué es?

El sistema de DI de Angular se organiza en una jerarquía de inyectores: el inyector raíz (`root`), los inyectores de módulo (NgModule), de componente y de elemento (con `@Attribute` o `viewProviders`). Cada inyector puede proveer tokens (identificadores) mapeados a implementaciones concretas mediante configuraciones de `provider`.

Existen varias estrategias de provider: `useClass` (crea una instancia de la clase especificada), `useValue` (provee un valor estático, útil para constantes y configuraciones), `useFactory` (ejecuta una función factory, ideal para lógica condicional en la creación), y `useExisting` (crea un alias hacia otro token existente). El token puede ser una clase TypeScript o un `InjectionToken` para valores que no son clases (strings, config objects, funciones).

Los `InjectionToken` son fundamentales cuando el valor a inyectar no está representado por una clase (por ejemplo, `APP_CONFIG`, `API_URL`, o una función de logging). Proveen un sistema de tipado fuerte incluso para valores primitivos, y pueden usar `useFactory` con `deps` para construir configuraciones complejas que dependen de otros servicios.

## Sintaxis

```typescript
// Definir un InjectionToken para configuración
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
  entorno: 'dev' | 'prod';
}

export const APP_CONFIG = new InjectionToken<AppConfig>('app.config');

// app.config.ts — Proveer el token
export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        apiUrl: 'https://api.mi-app.com',
        entorno: 'prod'
      }
    },
    // useFactory para lógica condicional
    {
      provide: LoggerService,
      useFactory: (config: AppConfig) =>
        config.entorno === 'prod'
          ? new LoggerProdService()
          : new LoggerDevService(),
      deps: [APP_CONFIG]
    },
    // Alias con useExisting
    { provide: ApiV1Service, useExisting: ApiV2Service }
  ]
};
```

## Ejemplo práctico

```typescript
// Servicio abstracto con implementaciones intercambiables
export abstract class StorageService {
  abstract get(key: string): string | null;
  abstract set(key: string, value: string): void;
}

@Injectable()
export class LocalStorageService extends StorageService {
  get(key: string) { return localStorage.getItem(key); }
  set(key: string, value: string) { localStorage.setItem(key, value); }
}

@Injectable()
export class SessionStorageService extends StorageService {
  get(key: string) { return sessionStorage.getItem(key); }
  set(key: string, value: string) { sessionStorage.setItem(key, value); }
}

// Proveer según contexto
export const provideStorage = (): Provider => ({
  provide: StorageService,
  useClass: LocalStorageService
});

// Uso en componente
@Component({
  selector: 'app-datos',
  standalone: true,
  template: `{{ storage.get('nombre') }}`
})
export class DatosComponent {
  storage = inject(StorageService);
}
```

## Errores comunes

- **Usar `useValue` con objetos mutables**: El valor se crea una sola vez; si se modifica internamente, puede generar efectos colaterales difíciles de rastrear.
- **Dependencias circulares en `useFactory`**: Si dos servicios se dependen mutuamente, Angular lanza un error. Reestructurar la lógica o usar `forwardRef`.
- **Olvidar tipar el `InjectionToken`**: Sin genérico, el tipo inferido es `any`, perdiendo el type safety que justifica usar tokens.

## Recursos
- [Angular Docs — Injection Token](https://angular.dev/api/core/InjectionToken)
- [Angular Docs — Hierarchical injectors](https://angular.dev/guide/di/hierarchical-dependency-injection)
