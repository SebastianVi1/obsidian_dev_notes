---
title: "Synchronized y Volatile"
categoria: Java
subcategoria: Concurrencia
nivel: avanzado
fecha: 2026-06-03
tags: [java, concurrencia, synchronized, volatile, race-conditions, visibility, atomicidad, multithreading]
---

# Synchronized y Volatile

## ¿Qué es?

En programación concurrente, dos problemas fundamentales aparecen cuando múltiples threads acceden a datos compartidos: **race conditions** (condiciones de carrera) y **visibility** (visibilidad de memoria). `synchronized` y `volatile` son los dos mecanismos básicos de Java para resolver estos problemas a bajo nivel.

**`synchronized`** garantiza atomicidad y visibilidad. Puede aplicarse a bloques de código (`synchronized(lock) { ... }`) o a métodos completos (`synchronized void metodo()`). Cuando un thread entra en un bloque `synchronized`, adquiere el monitor (lock) del objeto especificado. Solo un thread puede poseer el monitor a la vez, lo que serializa el acceso y garantiza que las operaciones dentro del bloque son atómicas respecto a otros bloques sincronizados sobre el mismo lock. Además, `synchronized` establece una relación happens-before: todos los cambios hechos por un thread antes de liberar el lock son visibles para el siguiente thread que adquiera el mismo lock. El synchronized en métodos de instancia usa `this` como lock; en métodos estáticos usa la clase (`MiClase.class`).

**`volatile`** es una palabra clave más ligera que solo garantiza visibilidad, no atomicidad. Cuando un campo se declara `volatile`, la JVM garantiza que las lecturas siempre ven el valor más reciente escrito por cualquier thread (se lee directamente de memoria principal, no del caché local del thread). También establece happens-before: una escritura volatile es visible para cualquier lectura volatile posterior del mismo campo. `volatile` es adecuado para flags de estado (`boolean running = true`), pero NO para operaciones compuestas como incremento (`count++` no es atómica aunque `count` sea volatile). Para contadores atómicos usar `AtomicInteger`, `AtomicLong` o `LongAdder` del paquete `java.util.concurrent.atomic`.

## Sintaxis

```java
// Synchronized en método de instancia (lock = this)
class Contador {
    private int valor = 0;

    public synchronized void incrementar() {
        valor++;  // operación read-modify-write atómica respecto a otros synchronized
    }

    public synchronized int getValor() {
        return valor;
    }
}

// Synchronized en bloque (lock explícito)
class ContadorBloque {
    private int valor = 0;
    private final Object lock = new Object();

    public void incrementar() {
        synchronized (lock) {
            valor++;
        }
    }
}

// Synchronized estático (lock = Contador.class)
class ContadorGlobal {
    private static int valor = 0;

    public static synchronized void incrementar() {
        valor++;
    }
}

// Volatile: solo visibilidad, no atomicidad
class BanderaControl {
    private volatile boolean ejecutando = true;

    public void detener() {
        ejecutando = false;  // escritura visible para todos los threads
    }

    public void ejecutar() {
        while (ejecutando) {  // lectura siempre ve valor actualizado
            // trabajo...
        }
    }
}

// AtomicInteger: alternativa moderna a volatile + sincronización
AtomicInteger contadorAtomico = new AtomicInteger(0);
contadorAtomico.incrementAndGet();   // atómico, sin synchronized
contadorAtomico.get();               // lectura atómica
contadorAtomico.compareAndSet(5, 10); // si es 5, lo pone a 10
```

## Ejemplo práctico

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class TransferenciaBancaria {
    // volatile: garantiza que los hilos vean el estado actual
    private static volatile boolean sistemaActivo = true;

    // synchronized: protege la operación compuesta (retirar + depositar)
    static class Cuenta {
        private double saldo;
        private final String id;

        Cuenta(String id, double saldoInicial) {
            this.id = id;
            this.saldo = saldoInicial;
        }

        synchronized boolean retirar(double monto) {
            if (saldo >= monto) {
                saldo -= monto;
                return true;
            }
            return false;
        }

        synchronized void depositar(double monto) {
            saldo += monto;
        }

        synchronized double getSaldo() {
            return saldo;
        }
    }

    static void transferir(Cuenta origen, Cuenta destino, double monto) {
        // Ordenar locks para evitar deadlock
        Cuenta primera = origen.id.compareTo(destino.id) < 0 ? origen : destino;
        Cuenta segunda = origen.id.compareTo(destino.id) < 0 ? destino : origen;

        synchronized (primera) {
            synchronized (segunda) {
                if (origen.retirar(monto)) {
                    destino.depositar(monto);
                }
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Cuenta cuentaA = new Cuenta("A", 1000);
        Cuenta cuentaB = new Cuenta("B", 500);

        ExecutorService executor = Executors.newFixedThreadPool(4);

        // 100 transferencias concurrentes
        for (int i = 0; i < 100; i++) {
            executor.submit(() -> transferir(cuentaA, cuentaB, 10));
        }

        executor.shutdown();
        executor.awaitTermination(5, TimeUnit.SECONDS);

        System.out.println("Cuenta A: $" + cuentaA.getSaldo()); // 0
        System.out.println("Cuenta B: $" + cuentaB.getSaldo()); // 1500
    }
}
```

## Errores comunes

- Usar `volatile` para operaciones compuestas como `count++`. Volatile solo garantiza visibilidad, no atomicidad. Usar `AtomicInteger` o `synchronized`.
- Olvidar sincronizar el getter de un campo modificado por un método synchronized: si el getter no está sincronizado, puede leer un valor inconsistente.
- Dormir dentro de un bloque `synchronized` con `Thread.sleep()`: el thread mantiene el lock mientras duerme, bloqueando a otros threads.
- Usar `String` o literales como objeto de lock (`synchronized("lock")`), ya que los literales están en el String Pool y otros módulos podrían usar el mismo lock accidentalmente.
- Bloquear un `synchronized` de instancia y uno estático simultáneamente como si fueran el mismo lock: `synchronized(this)` y `synchronized(Clase.class)` son locks diferentes.

## Recursos
- [Baeldung - Java synchronized Keyword](https://www.baeldung.com/java-synchronized)
- [Baeldung - Java volatile Keyword](https://www.baeldung.com/java-volatile)
- [Oracle Java Docs - Synchronized Methods](https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html)
- [Baeldung - Java Atomic Variables](https://www.baeldung.com/java-atomic-variables)
