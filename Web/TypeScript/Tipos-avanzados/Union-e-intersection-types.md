---
title: "Union e Intersection Types"
categoria: TypeScript
subcategoria: Tipos-avanzados
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, union-types, intersection-types, tipos-compuestos]
---

# Union e Intersection Types

## ¿Qué es?

Los union types (`|`) permiten que un valor sea de uno entre varios tipos posibles. Es como un "o" lógico: un parámetro puede ser `string` o `number`. TypeScript solo permite acceder a propiedades que existen en todos los miembros de la unión, a menos que se aplique type narrowing para acotar el tipo específico en tiempo de ejecución.

Los intersection types (`&`) combinan múltiples tipos en uno solo. Es como un "y" lógico: un valor debe cumplir todos los tipos simultáneamente. Son especialmente útiles para mezclar interfaces o type aliases y crear tipos enriquecidos que hereden propiedades de múltiples fuentes, un patrón similar a los mixins.

Ambos operadores pueden combinarse para expresar requisitos complejos. Las uniones son ideales para modelar estados mutuamente excluyentes (éxito o error, tipo A o tipo B), mientras que las intersecciones brillan al componer comportamientos (entidad con timestamps, conauditoría, con soft-delete).

## Sintaxis

```typescript
// Union type — acepta varios tipos
type ID = string | number;

function obtenerPorId(id: ID): string {
  // Type narrowing necesario para usar métodos específicos
  if (typeof id === "string") {
    return id.toUpperCase();
  }
  return id.toString();
}

// Intersection type — combina propiedades
type ConTimestamp = { creado: Date; actualizado: Date };
type ConID = { id: string };

type Entidad = ConTimestamp & ConID & {
  nombre: string;
};

// Uso — debe incluir todas las propiedades
const producto: Entidad = {
  id: "abc-123",
  nombre: "Laptop",
  creado: new Date(),
  actualizado: new Date(),
};

// Unión de tipos de objeto
type Exito = { ok: true; datos: unknown };
type Error = { ok: false; mensaje: string };
type Resultado = Exito | Error;
```

## Ejemplo práctico

```typescript
// Sistema de notificaciones con canales mutuamente excluyentes
type NotificacionEmail = {
  canal: "email";
  destinatario: string;
  asunto: string;
  cuerpo: string;
};

type NotificacionPush = {
  canal: "push";
  tokenDispositivo: string;
  titulo: string;
  mensaje: string;
};

type NotificacionSMS = {
  canal: "sms";
  telefono: string;
  texto: string;
};

type Notificacion = NotificacionEmail | NotificacionPush | NotificacionSMS;

function enviarNotificacion(notif: Notificacion): void {
  switch (notif.canal) {
    case "email":
      console.log(`Enviando email a ${notif.destinatario}: ${notif.asunto}`);
      break;
    case "push":
      console.log(`Push a ${notif.tokenDispositivo}: ${notif.titulo}`);
      break;
    case "sms":
      console.log(`SMS a ${notif.telefono}`);
      break;
  }
}
```

## Errores comunes (si aplica)

- **No aplicar type narrowing antes de acceder a propiedades de una unión**: Solo puedes acceder a propiedades comunes a todos los miembros. Usa `typeof`, `instanceof`, `in`, o discriminadores.
- **Confundir intersección de primitivos**: `string & number` resulta en `never` porque ningún valor puede ser ambos simultáneamente.
- **Sobrecargar uniones con demasiados miembros**: Las uniones con más de 15-20 miembros ralentizan el compilador. Considera refactorizar si llegas a ese punto.

## Recursos
- [TypeScript Handbook - Union Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)
- [TypeScript Handbook - Intersection Types](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types)
- [TypeScript Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
