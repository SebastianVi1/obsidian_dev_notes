---
title: "Optional"
categoria: Java
subcategoria: Streams-y-Lambdas
nivel: intermedio
fecha: 2026-06-03
tags: [java, optional, null, of, ofnullable, orelse, map, orelsethrow, programacion-funcional]
---

# Optional

## ¿Qué es?

`Optional<T>` es una clase contenedora introducida en Java 8 que representa un valor que puede estar presente o ausente, eliminando la necesidad de usar `null` como indicador de ausencia. Inspirada en `Maybe` de Haskell y `Option` de Scala, `Optional` obliga al programador a manejar explícitamente el caso de la ausencia de valor, reduciendo drásticamente los `NullPointerException` y haciendo las APIs más expresivas.

Los métodos principales se agrupan en tres categorías: (1) **creación**: `Optional.empty()` (contenedor vacío), `Optional.of(valor)` (lanza si es null), `Optional.ofNullable(valor)` (devuelve empty si es null); (2) **consulta**: `isPresent()` (booleano, preferir evitarlo), `isEmpty()` (Java 11+), `ifPresent(consumer)` (ejecuta si tiene valor), `ifPresentOrElse(consumer, runnable)` (Java 9+); (3) **obtención con fallback**: `get()` (lanza `NoSuchElementException` si vacío, evitar su uso directo), `orElse(otro)` (devuelve valor alternativo, evalúa siempre), `orElseGet(supplier)` (devuelve alternativo lazy, preferido), `orElseThrow()` (Java 10+, igual que `get()`), `orElseThrow(supplier)` (lanza excepción personalizada); (4) **transformación**: `map()` (transforma el valor si presente), `flatMap()` (transforma a otro Optional sin anidar), `filter()` (devuelve empty si el predicado no se cumple), `or()` (Java 9+, encadena con otro Optional supplier). Los streams de Optional pueden aplanarse con `flatMap(Optional::stream)` desde Java 9.

Buenas prácticas: nunca usar `Optional` como campo de clase (no es serializable, usar atributos con getters que devuelvan Optional); no usar `Optional` como parámetro de método; usar `Optional` solo como tipo de retorno para indicar que un método puede o no devolver un valor; preferir `orElseGet()` sobre `orElse()` cuando la construcción del valor alternativo es costosa; no usar `isPresent()` + `get()` cuando `map`, `flatMap`, `ifPresent` o `orElseGet` son más idiomáticos.

## Sintaxis

```java
import java.util.Optional;

// Creación
Optional<String> presente = Optional.of("Hola");           // lanza NPE si null
Optional<String> nullable = Optional.ofNullable(null);     // Optional.empty
Optional<String> vacio = Optional.empty();

// Verificación (evitar isPresent + get)
presente.isPresent();    // true
presente.isEmpty();      // false (Java 11+)

// Consumo
presente.ifPresent(valor -> System.out.println(valor));   // "Hola"
presente.ifPresentOrElse(
    v -> System.out.println(v),
    () -> System.out.println("Vacío")
);

// Obtención con fallback
String s1 = nullable.orElse("Default");                  // "Default" (siempre evalúa)
String s2 = nullable.orElseGet(() -> "Generado costoso"); // lazy evaluation
String s3 = presente.orElseThrow();                      // lanza si vacío (Java 10+)
String s4 = nullable.orElseThrow(() -> new IllegalStateException("No hay datos"));

// Transformaciones en cadena
Optional<String> resultado = Optional.of("  Java  ")
    .map(String::trim)           // "Java"
    .filter(s -> s.length() > 2) // queda "Java"
    .map(String::toUpperCase);   // "JAVA"

// flatMap: cuando el método devuelve Optional
Optional<String> anidado = Optional.of("clave")
    .flatMap(clave -> buscarEnCache(clave));  // Optional<String>, no Optional<Optional<>>

// or: encadenar fallbacks (Java 9+)
String valor = buscarEnBd(42)
    .or(() -> buscarEnCacheSecundaria(42))
    .orElse("No encontrado");

// Stream de Optional
Stream.of(Optional.of("A"), Optional.empty(), Optional.of("B"))
    .flatMap(Optional::stream)   // Java 9+
    .forEach(System.out::println); // A, B
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.stream.*;

public class ServicioUsuarios {
    private static Map<Long, String> db = Map.of(
        1L, "Ana García",
        2L, "Carlos López",
        3L, "Beatriz Martínez"
    );

    // API clara: Optional indica explícitamente que puede no encontrar
    public static Optional<String> buscarUsuario(long id) {
        return Optional.ofNullable(db.get(id));
    }

    public static void main(String[] args) {
        // Escenario 1: transformación segura en pipeline
        String saludo = buscarUsuario(1)
            .map(String::toUpperCase)
            .map(n -> "¡Hola " + n + "!")
            .orElse("Usuario no encontrado");
        System.out.println(saludo); // ¡Hola ANA GARCÍA!

        // Escenario 2: manejo de ausencia con acción alternativa
        buscarUsuario(99).ifPresentOrElse(
            nombre -> System.out.println("Encontrado: " + nombre),
            () -> System.out.println("Usuario 99 no existe, creando nuevo...")
        );

        // Escenario 3: encadenamiento de fallbacks
        String resultado = buscarUsuario(99)
            .or(() -> buscarUsuario(2))
            .map(n -> "Fallback a: " + n)
            .orElse("Ninguno encontrado");
        System.out.println(resultado); // Fallback a: Carlos López

        // Escenario 4: procesamiento con streams
        List<Long> ids = List.of(1L, 2L, 99L, 3L);
        List<String> nombresEncontrados = ids.stream()
            .map(ServicioUsuarios::buscarUsuario)
            .flatMap(Optional::stream)       // ignora empties
            .toList();
        System.out.println("Encontrados: " + nombresEncontrados);
    }
}
```

## Errores comunes

- Usar `Optional.get()` sin verificar `isPresent()`. Usa `orElse`, `orElseGet`, `orElseThrow` o `ifPresent` en su lugar.
- Pasar `null` a `Optional.of()` en lugar de `Optional.ofNullable()`. Lanza `NullPointerException`.
- Usar `Optional` como campo de clase o como tipo de parámetro. `Optional` está diseñado para ser tipo de retorno de métodos.
- Comparar `Optional` con `==`. Un `Optional` es un objeto; comparar con `equals()`.
- Anidar `Optional<Optional<T>>` por usar `map` en lugar de `flatMap` cuando el mapper devuelve un `Optional`.
- Encadenar `if (opt.isPresent()) { hacerAlgo(opt.get()); }` en lugar de `opt.ifPresent(this::hacerAlgo)`.

## Recursos
- [Baeldung - Java Optional Guide](https://www.baeldung.com/java-optional)
- [Oracle Java Docs - Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html)
- [Baeldung - Java Optional Best Practices](https://www.baeldung.com/java-optional-uses)
