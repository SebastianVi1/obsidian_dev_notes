---
title: "CompletableFuture"
categoria: Java
subcategoria: Concurrencia
nivel: avanzado
fecha: 2026-06-03
tags: [java, concurrencia, completablefuture, asincrono, thenapply, thencombine, exceptionally, programacion-asincrona]
---

# CompletableFuture

## ¿Qué es?

`CompletableFuture<T>`, introducido en Java 8, es una implementación avanzada de `Future<T>` y `CompletionStage<T>` que permite programación asíncrona reactiva sin bloquear threads. A diferencia de `Future` tradicional (donde solo puedes llamar a `get()` bloqueante), `CompletableFuture` permite encadenar callbacks que se ejecutan automáticamente cuando la tarea completa, componer múltiples futuros, manejar errores declarativamente y controlar en qué thread pool se ejecuta cada etapa.

Los métodos principales se dividen en tres categorías de transformación: (1) **`thenApply`** / **`thenApplyAsync`**: transforma el resultado de un futuro en otro valor (como `map` en Streams); (2) **`thenCompose`** / **`thenComposeAsync`**: encadena otro futuro que depende del resultado (como `flatMap`); (3) **`thenCombine`** / **`thenCombineAsync`**: combina dos futuros independientes cuando ambos completan; (4) **`thenAccept`** / **`thenRun`**: ejecutan una acción sin devolver valor (consumo terminal).

El manejo de errores se realiza con **`exceptionally`** (provee un valor de recuperación), **`handle`** (maneja tanto éxito como error en un solo callback) y **`whenComplete`** (acción final similar a finally). Además, `CompletableFuture` proporciona métodos de fábrica como `supplyAsync()` (ejecuta un `Supplier<T>`), `runAsync()` (ejecuta un `Runnable`), `allOf()` (espera a que todos los futuros terminen) y `anyOf()` (espera al primero que termine). Por defecto usa `ForkJoinPool.commonPool()`, pero se puede pasar un `Executor` personalizado para tareas bloqueantes. `join()` obtiene el resultado lanzando unchecked exceptions, mientras que `get()` lanza checked.

## Sintaxis

```java
import java.util.concurrent.*;

// Creación básica
CompletableFuture<String> futuro = CompletableFuture.supplyAsync(() -> {
    // tarea costosa
    return "Hola";
});

// Encadenamiento de transformaciones
CompletableFuture<Integer> longitud = futuro
    .thenApply(String::toUpperCase)        // transforma resultado
    .thenApply(s -> s.length());           // transforma otra vez

// Composición (thenCompose = flatMap)
CompletableFuture<String> compuesto = CompletableFuture
    .supplyAsync(() -> "user_123")
    .thenCompose(id -> buscarUsuarioAsync(id)); // otro CompletableFuture

// Combinación (thenCombine)
CompletableFuture<Double> precioFuturo = CompletableFuture.supplyAsync(() -> 100.0);
CompletableFuture<Double> impuestoFuturo = CompletableFuture.supplyAsync(() -> 0.21);

CompletableFuture<Double> total = precioFuturo
    .thenCombine(impuestoFuturo, (precio, impuesto) -> precio * (1 + impuesto));

// Manejo de errores
CompletableFuture<String> seguro = CompletableFuture
    .supplyAsync(() -> { throw new RuntimeException("Fallo"); })
    .exceptionally(ex -> "Valor por defecto: " + ex.getMessage());

// handle: maneja éxito y error
CompletableFuture<String> manejado = CompletableFuture
    .supplyAsync(() -> "Éxito")
    .handle((resultado, error) -> {
        if (error != null) return "Error: " + error.getMessage();
        return "Resultado: " + resultado;
    });

// allOf: esperar a múltiples futures
CompletableFuture<Void> todos = CompletableFuture.allOf(
    CompletableFuture.supplyAsync(() -> "A"),
    CompletableFuture.supplyAsync(() -> "B"),
    CompletableFuture.supplyAsync(() -> "C")
);
todos.join(); // espera a que todos terminen

// Obtener resultado sin checked exception
String valor = seguro.join();
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.stream.*;

public class ApiGatewaySimulado {

    static class ServicioUsuario {
        static CompletableFuture<String> buscarNombre(long id) {
            return CompletableFuture.supplyAsync(() -> {
                sleep(800);
                return "Usuario_" + id;
            });
        }
    }

    static class ServicioPedidos {
        static CompletableFuture<List<String>> obtenerPedidos(String usuario) {
            return CompletableFuture.supplyAsync(() -> {
                sleep(1200);
                return List.of("Pedido-001", "Pedido-002", "Pedido-003");
            });
        }
    }

    static class ServicioPagos {
        static CompletableFuture<Double> obtenerSaldo(String usuario) {
            return CompletableFuture.supplyAsync(() -> {
                sleep(600);
                return 1500.75;
            });
        }
    }

    public static void main(String[] args) {
        long inicio = System.currentTimeMillis();

        // Pipeline: buscar usuario -> en paralelo: pedidos y saldo -> combinar
        String resultado = ServicioUsuario.buscarNombre(42)
            .thenCompose(usuario -> {
                // Ejecutar pedidos y saldo en paralelo
                CompletableFuture<List<String>> pedidosFut = ServicioPedidos.obtenerPedidos(usuario);
                CompletableFuture<Double> saldoFut = ServicioPagos.obtenerSaldo(usuario);

                return pedidosFut.thenCombine(saldoFut, (pedidos, saldo) ->
                    String.format("Usuario: %s | Pedidos: %d | Saldo: $%.2f",
                        usuario, pedidos.size(), saldo)
                );
            })
            .exceptionally(ex -> "Error en el pipeline: " + ex.getMessage())
            .join();

        long fin = System.currentTimeMillis();
        System.out.println(resultado);
        System.out.printf("Tiempo total: %d ms (secuencial sería ~2600 ms)%n", fin - inicio);
    }

    private static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

## Errores comunes

- Bloquear el `ForkJoinPool.commonPool()` usando `get()` o `join()` en exceso, lo que puede causar deadlocks en entornos con pocos threads.
- Olvidar manejar excepciones con `.exceptionally()` o `.handle()`. Si una etapa lanza excepción y no se maneja, las etapas subsiguientes no se ejecutan.
- Usar `thenApplyAsync()` sin pasar un `Executor` personalizado para tareas bloqueantes (I/O): estas saturan el `commonPool` diseñado para tareas CPU-bound.
- Llamar a `get()` que lanza `InterruptedException` y `ExecutionException` sin manejarlas adecuadamente.
- Asumir orden de ejecución en callbacks asíncronos sin sincronización explícita.

## Recursos
- [Baeldung - Java CompletableFuture Guide](https://www.baeldung.com/java-completablefuture)
- [Oracle Java Docs - CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html)
- [Baeldung - CompletableFuture Error Handling](https://www.baeldung.com/java-completablefuture-exception-handling)
