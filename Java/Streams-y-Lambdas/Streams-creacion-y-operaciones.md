---
title: "Streams: Creación y Operaciones"
categoria: Java
subcategoria: Streams-y-Lambdas
nivel: intermedio
fecha: 2026-06-03
tags: [java, streams, filter, map, collect, terminal, intermediate, programacion-funcional]
---

# Streams: Creación y Operaciones

## ¿Qué es?

La API de **Streams**, introducida en Java 8, proporciona una forma declarativa de procesar secuencias de datos en un estilo funcional. Un `Stream<T>` no es una estructura de datos (no almacena elementos), sino una secuencia de elementos de una fuente (colección, array, archivo, generador) que permite realizar operaciones agregadas de forma pipeline. La API favorece el qué sobre el cómo: describes la operación deseada y el stream se encarga de la iteración interna.

Las operaciones de Stream se dividen en dos categorías: **intermediate** (intermedias) y **terminal**. Las operaciones intermedias (`filter`, `map`, `sorted`, `distinct`, `limit`, `skip`, `flatMap`, `peek`) son lazy (perezosas): no se ejecutan hasta que se invoca una operación terminal. Devuelven otro `Stream`, permitiendo el encadenamiento. Las operaciones terminales (`collect`, `forEach`, `reduce`, `count`, `anyMatch`, `allMatch`, `noneMatch`, `findFirst`, `findAny`, `min`, `max`) consumen el stream y producen un resultado o efecto secundario. Un stream solo puede ser consumido una vez; intentar reutilizarlo lanza `IllegalStateException`.

La creación de streams puede hacerse desde colecciones (`.stream()` o `.parallelStream()`), desde arrays (`Arrays.stream()`), desde valores individuales (`Stream.of()`), desde rangos numéricos (`IntStream.range()`), desde archivos (`Files.lines()`), o desde generadores infinitos (`Stream.generate()`, `Stream.iterate()`). Los streams especializados para primitivos (`IntStream`, `LongStream`, `DoubleStream`) evitan el overhead de autoboxing y ofrecen métodos adicionales como `sum()`, `average()`, `summaryStatistics()`. `parallelStream()` divide el trabajo entre múltiples threads, pero debe usarse con cuidado (operaciones sin estado y sin efectos secundarios).

## Sintaxis

```java
import java.util.*;
import java.util.stream.*;

// --- CREACIÓN ---
// Desde colección
List<String> lista = Arrays.asList("a", "b", "c");
Stream<String> s1 = lista.stream();

// Desde array
String[] arr = {"x", "y", "z"};
Stream<String> s2 = Arrays.stream(arr);

// Stream de valores
Stream<String> s3 = Stream.of("uno", "dos", "tres");

// Streams especializados
IntStream intStream = IntStream.range(1, 10);     // 1..9
DoubleStream doubleStream = DoubleStream.of(1.5, 2.5, 3.5);

// Streams infinitos
Stream<Double> aleatorios = Stream.generate(Math::random);
Stream<Integer> iterado = Stream.iterate(0, n -> n + 2); // 0, 2, 4, 6...

// --- OPERACIONES ---
List<String> resultado = lista.stream()
    .filter(s -> s.length() > 1)       // intermediate: filtrar
    .map(String::toUpperCase)           // intermediate: transformar
    .sorted()                           // intermediate: ordenar
    .distinct()                         // intermediate: eliminar duplicados
    .limit(10)                          // intermediate: limitar
    .collect(Collectors.toList());      // terminal: recolectar en lista

// Otras terminales
long count = lista.stream().count();
boolean existe = lista.stream().anyMatch(s -> s.startsWith("a"));
Optional<String> primero = lista.stream().findFirst();
String concatenado = lista.stream().collect(Collectors.joining(", "));

// Reduce: combinar elementos
int suma = IntStream.range(1, 6).reduce(0, (a, b) -> a + b); // 15
OptionalInt maximo = IntStream.range(1, 6).reduce(Integer::max);
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.stream.*;

public record Producto(String nombre, String categoria, double precio, int stock) {}

public class AnalisisVentas {
    public static void main(String[] args) {
        List<Producto> productos = Arrays.asList(
            new Producto("Laptop", "Electrónica", 1200, 5),
            new Producto("Mouse", "Electrónica", 25, 50),
            new Producto("Teclado", "Electrónica", 80, 30),
            new Producto("Libro Java", "Libros", 45, 100),
            new Producto("Libro Python", "Libros", 40, 80),
            new Producto("Silla", "Muebles", 150, 10),
            new Producto("Escritorio", "Muebles", 300, 3)
        );

        // 1. Productos de Electrónica con precio > 50, ordenados por precio desc
        List<Producto> electronicosCaros = productos.stream()
            .filter(p -> p.categoria().equals("Electrónica"))
            .filter(p -> p.precio() > 50)
            .sorted(Comparator.comparingDouble(Producto::precio).reversed())
            .toList();
        System.out.println("Electrónicos caros: " + electronicosCaros);

        // 2. Agrupar por categoría y calcular valor de inventario total
        Map<String, Double> valorPorCategoria = productos.stream()
            .collect(Collectors.groupingBy(
                Producto::categoria,
                Collectors.summingDouble(p -> p.precio() * p.stock())
            ));
        System.out.println("\nValor inventario por categoría:");
        valorPorCategoria.forEach((cat, val) ->
            System.out.printf("  %s: $%.2f%n", cat, val));

        // 3. Estadísticas de precios con IntSummaryStatistics
        DoubleSummaryStatistics stats = productos.stream()
            .mapToDouble(Producto::precio)
            .summaryStatistics();
        System.out.printf("%nPrecios - Min: %.2f, Max: %.2f, Prom: %.2f%n",
            stats.getMin(), stats.getMax(), stats.getAverage());

        // 4. Top 3 productos con mayor margen de inventario
        List<Producto> topInventario = productos.stream()
            .sorted(Comparator.comparingInt(Producto::stock).reversed())
            .limit(3)
            .toList();
        System.out.println("\nTop 3 por stock: " + topInventario);
    }
}
```

## Errores comunes

- Reutilizar un stream después de una operación terminal: lanza `IllegalStateException`. Cada stream se consume una sola vez.
- Usar `parallelStream()` sin evaluar si las operaciones son thread-safe y stateless.
- Olvidar que `filter` puede dejar el stream vacío. Usar `findFirst()` o `findAny()` que devuelven `Optional` para manejar el caso.
- Usar `forEach` con efectos secundarios en lugar de `collect` o `reduce`. `forEach` debe reservarse para operaciones de reporte (imprimir, loggear), no para acumular resultados.
- Abusar de `peek()` para depuración en producción (no es una operación garantizada en streams paralelos).

## Recursos
- [Baeldung - Java 8 Streams Guide](https://www.baeldung.com/java-8-streams)
- [Oracle Java Docs - Stream API](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)
- [Baeldung - Java Collectors Guide](https://www.baeldung.com/java-8-collectors)
