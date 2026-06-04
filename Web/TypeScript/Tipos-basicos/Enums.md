---
title: "Enums"
categoria: TypeScript
subcategoria: Tipos-basicos
nivel: basico
fecha: 2026-06-03
tags: [typescript, enums, constantes, enumeraciones]
---

# Enums

## ¿Qué es?

Los enums (enumeraciones) son una característica de TypeScript que permite definir un conjunto de constantes con nombre. Facilitan documentar la intención del código y crear grupos de valores relacionados. Existen tres tipos principales: enums numéricos (por defecto), enums de string, y enums heterogéneos (mezcla de ambos, aunque no recomendados).

En los enums numéricos, el primer miembro recibe automáticamente el valor `0` y cada miembro subsiguiente se incrementa en 1, a menos que se especifique otro valor. Los enums de string requieren que cada miembro tenga un valor de cadena explícito, lo que los hace más legibles en logs y durante la depuración.

Los `const enums` son una variante especial que se elimina completamente durante la compilación: sus miembros se reemplazan por sus valores literales en el código generado. Esto reduce el tamaño del bundle pero impide el acceso dinámico a los miembros del enum en tiempo de ejecución.

## Sintaxis

```typescript
// Enum numérico (por defecto)
enum Direccion {
  Norte,     // 0
  Sur,       // 1
  Este,      // 2
  Oeste      // 3
}

// Enum numérico con valores personalizados
enum CodigoEstado {
  OK = 200,
  NoEncontrado = 404,
  ErrorServidor = 500
}

// Enum de string — cada miembro requiere valor explícito
enum Color {
  Rojo = "ROJO",
  Verde = "VERDE",
  Azul = "AZUL"
}

// Const enum — se elimina en compilación
const enum Roles {
  Admin = "ADMIN",
  Editor = "EDITOR",
  Lector = "LECTOR"
}
```

## Ejemplo práctico

```typescript
// Sistema de logs con niveles de severidad
enum NivelLog {
  Debug = 0,
  Info = 1,
  Advertencia = 2,
  Error = 3,
  Critico = 4
}

function registrar(mensaje: string, nivel: NivelLog): void {
  const prefijo = NivelLog[nivel]; // Acceso inverso: número -> nombre
  if (nivel >= NivelLog.Advertencia) {
    console.warn(`[${prefijo}] ${mensaje}`);
  } else {
    console.log(`[${prefijo}] ${mensaje}`);
  }
}

registrar("Sistema iniciado", NivelLog.Info);
registrar("Conexión perdida", NivelLog.Error);
// [Info] Sistema iniciado
// [Error] Conexión perdida
```

## Errores comunes (si aplica)

- **Usar const enums con consumidores externos**: Si tu librería exporta un const enum y se consume desde otro proyecto con `isolatedModules`, fallará. Prefiere enums de string para APIs públicas.
- **Enums numéricos con valores duplicados**: Si asignas valores manualmente, evita duplicados accidentales que causen comportamientos impredecibles.
- **Confiar en el mapeo inverso en enums de string**: Solo los enums numéricos generan mapeo inverso (de valor a nombre). Los enums de string no lo soportan.

## Recursos
- [TypeScript Handbook - Enums](https://www.typescriptlang.org/docs/handbook/enums.html)
- [TypeScript Handbook - Objects vs Enums](https://www.typescriptlang.org/docs/handbook/enums.html#objects-vs-enums)
