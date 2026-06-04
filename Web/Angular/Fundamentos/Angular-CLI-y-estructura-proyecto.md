---
title: "Angular CLI y estructura de proyecto"
categoria: Angular
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [angular, cli, typescript, ng-new, angular-json, estructura]
---

# Angular CLI y estructura de proyecto

## ¿Qué es?

Angular CLI (Command Line Interface) es la herramienta oficial de línea de comandos para crear, desarrollar y mantener aplicaciones Angular. Con comandos como `ng new`, `ng generate` y `ng serve`, permite crear la estructura base del proyecto, generar componentes, servicios, directivas, y ejecutar el servidor de desarrollo con un solo comando.

La estructura de un proyecto Angular generado con la CLI incluye archivos de configuración clave como `angular.json`, que define parámetros del workspace, configuraciones de build para distintos entornos (development, production), assets y estilos globales. La carpeta `src/` contiene el código fuente de la aplicación, organizada por defecto en componentes, pero escalable según las necesidades del proyecto.

El archivo `angular.json` es el centro de configuración: define builders (esbuild por defecto desde Angular 17), opciones de compilación, presupuestos de tamaño, y paths de assets. El CLI también gestiona la instalación de dependencias, schematics personalizados y la migración entre versiones con `ng update`.

## Sintaxis

```bash
# Crear un nuevo proyecto Angular
ng new mi-app --standalone --style=scss

# Generar componentes, servicios y directivas
ng generate component pages/home --standalone
ng generate service services/api
ng generate directive directives/highlight

# Servir la aplicación en modo desarrollo
ng serve --open

# Construir para producción
ng build --configuration=production
```

## Ejemplo práctico

```typescript
// Estructura típica de un proyecto Angular moderno
src/
├── app/
│   ├── pages/
│   │   └── home/
│   │       ├── home.component.ts
│   │       ├── home.component.html
│   │       └── home.component.scss
│   ├── services/
│   │   └── api.service.ts
│   ├── directives/
│   │   └── highlight.directive.ts
│   ├── app.component.ts
│   ├── app.config.ts
│   └── app.routes.ts
├── main.ts
├── index.html
└── styles.scss

// angular.json — Configuración relevante
{
  "projects": {
    "mi-app": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:application",
          "configurations": {
            "production": {
              "budgets": [{ "type": "initial", "maximumWarning": "500kb" }]
            }
          }
        }
      }
    }
  }
}
```

## Errores comunes

- **No usar `--standalone`**: Desde Angular 17, los nuevos proyectos son standalone por defecto. Si se omite, se genera un AppModule innecesario.
- **Modificar `angular.json` sin conocer la sintaxis**: Un error en este archivo puede romper el build. Siempre respetar la estructura de builders y configurations.
- **Ejecutar `ng generate` en la carpeta incorrecta**: El CLI genera archivos en la ruta actual o según el path especificado en el nombre del schematic.

## Recursos
- [Angular CLI — Documentación oficial](https://angular.dev/cli)
- [Angular Docs — File structure](https://angular.dev/reference/configs/workspace-config)
