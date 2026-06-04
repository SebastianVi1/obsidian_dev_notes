---
title: "ExecutorService y ThreadPool"
categoria: Java
subcategoria: Concurrencia
nivel: intermedio
fecha: 2026-06-03
tags: [java, concurrencia, executorservice, threadpool, executors, submit, shutdown, multithreading]
---

# ExecutorService y ThreadPool

## ¿Qué es?

`ExecutorService` es una interfaz del framework `java.util.concurrent` (Java 5) que proporciona un mecanismo de más alto nivel para manejar threads en comparación con crear `Thread` manualmente. En lugar de gestionar el ciclo de vida de cada hilo individual, `ExecutorService` desacopla la tarea a ejecutar (un `Runnable` o `Callable`) del mecanismo de ejecución (el pool de threads), delegando la gestión de recursos al executor.

Un **ThreadPool** es un conjunto de threads reutilizables gestionados por un `ExecutorService`. En lugar de crear y destruir hilos para cada tarea (lo cual es costoso), el pool mantiene un número configurable de hilos listos para ejecutar tareas. Esto reduce la latencia (los hilos ya existen), limita el consumo de recursos (evita crear demasiados hilos) y proporciona políticas de rechazo cuando el pool está saturado.

La clase `Executors` (factory) ofrece métodos para crear pools preconfigurados: `newFixedThreadPool(n)` crea un pool con n hilos fijos; `newCachedThreadPool()` crea hilos bajo demanda y los reutiliza si están disponibles; `newSingleThreadExecutor()` usa un solo hilo garantizando orden secuencial; `newScheduledThreadPool(n)` permite programar tareas con retraso o periodicidad. `submit()` acepta `Runnable` (sin retorno) o `Callable<T>` (devuelve `Future<T>`). Es crítico llamar a `shutdown()` para liberar recursos o `shutdownNow()` para interrupción inmediata. El pool no se recolecta por el GC si no se llama a shutdown.

## Sintaxis

```java
import java.util.concurrent.*;

// Creación de diferentes tipos de pools
ExecutorService poolFijo = Executors.newFixedThreadPool(4);
ExecutorService poolCache = Executors.newCachedThreadPool();
ExecutorService poolSimple = Executors.newSingleThreadExecutor();
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// submit con Runnable (sin resultado)
Future<?> future1 = poolFijo.submit(() -> {
    System.out.println("Tarea sin retorno");
});

// submit con Callable (con resultado)
Future<String> future2 = poolFijo.submit(() -> {
    Thread.sleep(1000);
    return "Resultado de la tarea";
});

// Obtener resultado (bloquea hasta que esté listo)
String resultado = future2.get();            // bloquea indefinidamente
String resultadoTimeout = future2.get(2, TimeUnit.SECONDS); // con timeout

// invokeAll: ejecuta todas las tareas y espera resultados
List<Callable<String>> tareas = List.of(
    () -> "Tarea 1",
    () -> "Tarea 2",
    () -> "Tarea 3"
);
List<Future<String>> resultados = poolFijo.invokeAll(tareas);

// invokeAny: ejecuta y devuelve el primer resultado exitoso
String primerResultado = poolFijo.invokeAny(tareas);

// Shutdown (IMPORTANTE: llamar siempre)
poolFijo.shutdown();                         // cierre ordenado
poolFijo.awaitTermination(10, TimeUnit.SECONDS); // espera a que terminen
// poolFijo.shutdownNow();                   // cierre inmediato (interrumpe)
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class ProcesadorLotes {
    private static final int NUM_HILOS = Runtime.getRuntime().availableProcessors();
    private static final AtomicInteger contadorExitos = new AtomicInteger(0);
    private static final AtomicInteger contadorFallos = new AtomicInteger(0);

    public static void main(String[] args) throws InterruptedException {
        ExecutorService executor = Executors.newFixedThreadPool(NUM_HILOS);

        // Crear 20 tareas simulando procesamiento de registros
        List<Callable<String>> tareas = new ArrayList<>();
        for (int i = 1; i <= 20; i++) {
            final int id = i;
            tareas.add(() -> {
                long tiempo = (long) (Math.random() * 2000 + 500);
                Thread.sleep(tiempo);
                if (Math.random() < 0.2) { // 20% de probabilidad de fallo
                    contadorFallos.incrementAndGet();
                    throw new RuntimeException("Fallo en registro " + id);
                }
                contadorExitos.incrementAndGet();
                return "Registro " + id + " procesado en " + tiempo + "ms";
            });
        }

        // Ejecutar todas y recolectar resultados con manejo de errores
        List<Future<String>> futures = executor.invokeAll(tareas);
        List<String> exitos = new ArrayList<>();

        for (int i = 0; i < futures.size(); i++) {
            try {
                exitos.add(futures.get(i).get());
            } catch (ExecutionException e) {
                System.err.println("Error: " + e.getCause().getMessage());
            }
        }

        executor.shutdown();
        if (executor.awaitTermination(10, TimeUnit.SECONDS)) {
            System.out.println("\n=== RESUMEN ===");
            System.out.println("Éxitos: " + contadorExitos.get());
            System.out.println("Fallos: " + contadorFallos.get());
            System.out.println("Tiempo total en pool con " + NUM_HILOS + " hilos");
        }
    }
}
```

## Errores comunes

- **No llamar a `shutdown()`**: el pool y sus threads permanecen activos indefinidamente, impidiendo que la JVM termine (memory leak).
- Olvidar manejar `InterruptedException` al usar `awaitTermination()` o `get()` con timeout.
- Usar `newCachedThreadPool()` en escenarios de alta carga sin límite: puede crear hilos ilimitadamente y agotar recursos del sistema.
- Ignorar `Future.get()` y no capturar `ExecutionException`, que envuelve la excepción real lanzada por la tarea.
- Usar `ExecutorService` para tareas CPU-bound en exceso de hilos disponibles: más hilos que núcleos causa overhead de context switching.

## Recursos
- [Baeldung - Java ExecutorService Guide](https://www.baeldung.com/java-executor-service-tutorial)
- [Oracle Java Docs - Executors](https://docs.oracle.com/javase/tutorial/essential/concurrency/executors.html)
- [Baeldung - Thread Pool in Java](https://www.baeldung.com/thread-pool-java-and-guava)
