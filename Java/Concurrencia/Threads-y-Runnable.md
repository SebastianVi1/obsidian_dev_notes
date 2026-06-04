---
title: "Threads y Runnable"
categoria: Java
subcategoria: Concurrencia
nivel: intermedio
fecha: 2026-06-03
tags: [java, concurrencia, threads, runnable, start, run, multithreading]
---

# Threads y Runnable

## ¿Qué es?

Un **thread** (hilo) en Java es la unidad más pequeña de ejecución que puede ser gestionada por el sistema operativo dentro de un proceso. Java proporciona soporte nativo para programación multihilo mediante la clase `java.lang.Thread` y la interfaz `java.lang.Runnable`. La programación con threads permite ejecutar múltiples tareas concurrentemente, aprovechando CPUs multinúcleo y mejorando la capacidad de respuesta de aplicaciones que realizan operaciones bloqueantes.

Hay dos formas principales de crear un thread: (1) **extender `Thread`** y sobrescribir su método `run()`, luego llamar a `start()` para iniciar la ejecución en un nuevo hilo; (2) **implementar `Runnable`** y pasar una instancia al constructor de `Thread`. La segunda opción es generalmente preferida porque permite que la clase extienda otra clase y separa la tarea del mecanismo de ejecución. **Nunca llamar a `run()` directamente**: esto ejecuta el código en el hilo actual, no en uno nuevo. `start()` es quien solicita al sistema operativo un nuevo hilo y llama a `run()` dentro de él.

El ciclo de vida de un thread incluye los estados: NEW (creado pero no iniciado), RUNNABLE (ejecutándose o listo para ejecutarse), BLOCKED (esperando un monitor lock), WAITING (esperando indefinidamente que otro hilo realice una acción), TIMED_WAITING (esperando con tiempo límite), y TERMINATED (finalizado). Métodos clave: `join()` espera a que otro hilo termine, `sleep()` pausa el hilo actual, `interrupt()` solicita la interrupción del hilo, `isAlive()` verifica si sigue ejecutándose. Desde Java 19, `Thread.startVirtualThread()` permite crear virtual threads mucho más ligeros como preview.

## Sintaxis

```java
// Opción 1: Extender Thread
class MiHilo extends Thread {
    @Override
    public void run() {
        System.out.println("Ejecutando en: " + Thread.currentThread().getName());
    }
}
MiHilo hilo1 = new MiHilo();
hilo1.start(); // nuevo hilo - correcto
// hilo1.run(); // hilo actual - incorrecto

// Opción 2: Implementar Runnable (preferido)
class MiTarea implements Runnable {
    @Override
    public void run() {
        System.out.println("Tarea en: " + Thread.currentThread().getName());
    }
}
Thread hilo2 = new Thread(new MiTarea());
hilo2.start();

// Opción 3: Runnable con lambda (Java 8+)
Thread hilo3 = new Thread(() -> {
    System.out.println("Lambda en: " + Thread.currentThread().getName());
});
hilo3.start();

// join: esperar a que termine otro hilo
hilo3.join();                // bloquea hasta que hilo3 termine
hilo3.join(1000);            // espera como máximo 1 segundo

// sleep: pausar el hilo actual
Thread.sleep(500);           // duerme 500ms (checked: InterruptedException)

// interrupt: solicitar interrupción
hilo3.interrupt();
if (Thread.interrupted()) {  // limpia el flag de interrupción
    // manejar interrupción
}
```

## Ejemplo práctico

```java
public class DescargadorArchivos {
    public static void main(String[] args) {
        String[] archivos = {"foto.jpg", "documento.pdf", "musica.mp3", "video.mp4"};

        Thread[] hilos = new Thread[archivos.length];

        for (int i = 0; i < archivos.length; i++) {
            final String archivo = archivos[i];
            final int id = i + 1;

            hilos[i] = new Thread(() -> {
                try {
                    System.out.printf("[Hilo-%d] Iniciando descarga: %s%n", id, archivo);
                    // Simular trabajo
                    Thread.sleep((long) (Math.random() * 3000 + 1000));
                    System.out.printf("[Hilo-%d] Completada: %s%n", id, archivo);
                } catch (InterruptedException e) {
                    System.out.printf("[Hilo-%d] Descarga cancelada: %s%n", id, archivo);
                    Thread.currentThread().interrupt(); // restaurar flag
                }
            }, "Descargador-" + id);
            hilos[i].start();
        }

        // Esperar a que todos terminen
        for (Thread h : hilos) {
            try {
                h.join();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        System.out.println("Todas las descargas completadas.");
    }
}
```

## Errores comunes

- Llamar a `run()` en lugar de `start()`. El código se ejecuta, pero en el hilo actual, no creando uno nuevo.
- No manejar `InterruptedException` al usar `sleep()` o `join()`. Es una checked exception que no debe ignorarse.
- Olvidar que `Thread.stop()`, `suspend()` y `resume()` están deprecados. Usar `interrupt()` para cancelación cooperativa.
- Iniciar un thread más de una vez: lanza `IllegalThreadStateException`.
- Crear threads manualmente en lugar de usar `ExecutorService` para aplicaciones reales, lo que lleva a mala gestión de recursos.

## Recursos
- [Baeldung - Java Thread Basics](https://www.baeldung.com/java-thread-lifecycle)
- [Oracle Java Docs - Defining and Starting a Thread](https://docs.oracle.com/javase/tutorial/essential/concurrency/runthread.html)
- [Baeldung - Runnable vs Callable](https://www.baeldung.com/java-runnable-callable)
