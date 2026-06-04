---
title: "Genéricos con Funciones"
categoria: TypeScript
subcategoria: Interfaces-y-Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [typescript, genericos, funciones, inferencia, callbacks]
---

# Genéricos con Funciones

## ¿Qué es?

Las funciones genéricas son el uso más común y poderoso de los genéricos en TypeScript. Permiten escribir una sola implementación que funciona con múltiples tipos, preservando la relación entre los tipos de entrada y salida. TypeScript infiere los parámetros de tipo automáticamente a partir de los argumentos, aunque también pueden especificarse manualmente con la notación `funcion<Tipo>(...)`.

La inferencia en funciones genéricas es especialmente inteligente con callbacks y funciones de orden superior. Si pasas `[1, 2, 3].map(x => x * 2)`, TypeScript sabe que `x` es `number`, que el callback retorna `number`, y que el resultado es `number[]`. Esto escala a funciones con múltiples parámetros de tipo interdependientes, donde uno sirve como restricción de otro.

Las firmas de sobrecarga también pueden combinarse con genéricos para proporcionar tipos de retorno condicionales basados en los argumentos de entrada, permitiendo APIs que devuelven tipos diferentes según el valor de un parámetro literal.

## Sintaxis

```typescript
// Función genérica con callback tipado
function mapear<T, U>(arr: T[], transformar: (item: T, indice: number) => U): U[] {
  const resultado: U[] = [];
  for (let i = 0; i < arr.length; i++) {
    resultado.push(transformar(arr[i], i));
  }
  return resultado;
}

const textos = mapear([1, 2, 3], n => `Número ${n}`); // string[]
const dobles = mapear([1, 2, 3], n => n * 2);          // number[]

// Función con tipo de retorno condicional mediante sobrecargas
function obtenerDato<T>(fuente: T[], indice: number): T | undefined;
function obtenerDato<T>(fuente: T, clave: keyof T): T[typeof clave];
function obtenerDato<T>(fuente: T[] | T, indiceOCclave: number | keyof T) {
  if (Array.isArray(fuente)) {
    return fuente[indiceOCclave as number];
  }
  return fuente[indiceOCclave as keyof T];
}

// Inferencia en cadena — compose genérico
function compose<A, B, C>(f: (x: A) => B, g: (y: B) => C): (x: A) => C {
  return (x) => g(f(x));
}
```

## Ejemplo práctico

```typescript
// Builder de consultas SQL con tipos seguros
type Operador = "=" | "!=" | ">" | "<" | ">=" | "<=" | "LIKE";

interface Condicion<T, K extends keyof T> {
  campo: K;
  operador: Operador;
  valor: T[K];
}

class ConstructorConsulta<T> {
  private condiciones: Condicion<T, keyof T>[] = [];
  private camposSeleccionados: (keyof T)[] = [];
  private tablaNombre: string;

  constructor(tabla: string) {
    this.tablaNombre = tabla;
  }

  select<K extends keyof T>(...campos: K[]): ConstructorConsulta<Pick<T, K>> {
    const consulta = new ConstructorConsulta<Pick<T, K>>(this.tablaNombre);
    consulta.camposSeleccionados = campos;
    return consulta;
  }

  where<K extends keyof T>(campo: K, operador: Operador, valor: T[K]): this {
    this.condiciones.push({ campo, operador, valor });
    return this;
  }

  build(): string {
    const campos = this.camposSeleccionados.length > 0
      ? this.camposSeleccionados.join(", ")
      : "*";
    let sql = `SELECT ${campos} FROM ${this.tablaNombre}`;

    if (this.condiciones.length > 0) {
      const clausulas = this.condiciones.map(
        c => `${String(c.campo)} ${c.operador} ${JSON.stringify(c.valor)}`
      );
      sql += ` WHERE ${clausulas.join(" AND ")}`;
    }

    return sql;
  }
}

interface UsuarioTabla {
  id: number;
  nombre: string;
  email: string;
  edad: number;
}

const consulta = new ConstructorConsulta<UsuarioTabla>("usuarios")
  .select("nombre", "email")
  .where("edad", ">", 18)
  .where("nombre", "LIKE", "%Ana%")
  .build();

console.log(consulta);
// SELECT nombre, email FROM usuarios WHERE edad > 18 AND nombre LIKE "%Ana%"
```

## Errores comunes (si aplica)

- **Anidar demasiados genéricos en callbacks**: `Array<T>.map<U>(callback: (value: T, index: number, array: T[]) => U): U[]` ya es complejo. Si tu función supera 3 parámetros de tipo, considera simplificarla.
- **Inferencia fallida por falta de contexto**: Si TypeScript no puede inferir `T`, fuerza al usuario a escribirlo explícitamente. Proporciona valores por defecto con `= tipo` (ej: `<T = string>`) para mejorar la ergonomía.
- **Olvidar que las arrow functions no tienen sobrecargas**: Solo las funciones declaradas con `function` soportan firmas de sobrecarga. Para arrow functions, usa tipos condicionales o uniones en su lugar.

## Recursos
- [TypeScript Handbook - Generic Functions](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-functions)
- [TypeScript Handbook - Function Overloads](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-overloads)
