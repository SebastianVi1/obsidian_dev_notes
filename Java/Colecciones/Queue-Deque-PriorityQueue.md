---
title: "Queue, Deque y PriorityQueue"
categoria: Java
subcategoria: Colecciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, colecciones, queue, deque, priorityqueue, fifo, lifo, cola-prioridad]
---

# Queue, Deque y PriorityQueue

## ¿Qué es?

La interfaz `Queue<E>` en Java modela una colección diseñada para mantener elementos antes de procesarlos, típicamente en orden FIFO (First-In First-Out). Proporciona métodos de inserción, extracción e inspección que vienen en dos versiones: una que lanza excepción al fallar (`add`, `remove`, `element`) y otra que devuelve un valor especial (`offer` → false, `poll` → null, `peek` → null).

**`Deque<E>`** (Double Ended Queue, cola de doble extremo) extiende `Queue` y permite insertar y extraer elementos tanto al inicio como al final. Esto la hace útil como cola FIFO (usando `offerLast`/`pollFirst`), pila LIFO (usando `push`/`pop`, mejor que la obsoleta `Stack`), o cola de doble extremo. Las implementaciones principales son `ArrayDeque` (más rápida que `LinkedList` para estos usos, sin overhead de nodos) y `LinkedList` (que implementa tanto `List` como `Deque`).

**`PriorityQueue`** es una cola donde los elementos se ordenan según su prioridad (orden natural o `Comparator`), no por orden de inserción. El elemento con mayor prioridad (menor valor según el orden) es el primero en salir. Internamente usa un heap binario (montículo), ofreciendo O(log n) para inserciones y extracciones, y O(1) para inspección. No permite elementos `null` ni elementos no comparables. No es thread-safe; para concurrencia usar `PriorityBlockingQueue`. La iteración sobre `PriorityQueue` no garantiza ningún orden; solo `poll()`/`peek()` reflejan la prioridad.

## Sintaxis

```java
// Queue con LinkedList
Queue<String> cola = new LinkedList<>();
cola.offer("Tarea 1");   // preferred: no lanza excepción
cola.offer("Tarea 2");
cola.offer("Tarea 3");
cola.peek();             // "Tarea 1" - inspecciona sin eliminar
cola.poll();             // "Tarea 1" - extrae y elimina
cola.size();             // 2

// Deque como pila (LIFO) - preferido sobre Stack
Deque<String> pila = new ArrayDeque<>();
pila.push("Inicio");     // inserta al frente
pila.push("Medio");
pila.push("Fin");
pila.pop();              // "Fin" (último en entrar, primero en salir)
pila.peek();             // "Medio" - inspecciona sin eliminar

// Deque como cola doble
Deque<Integer> deque = new ArrayDeque<>();
deque.addFirst(1);
deque.addLast(2);
deque.addLast(3);
deque.removeFirst();     // 1
deque.removeLast();      // 3
deque.getFirst();        // 2 (lanza si vacío)
deque.peekLast();        // 2 (null si vacío)

// PriorityQueue con orden natural
Queue<Integer> pq = new PriorityQueue<>();
pq.offer(5);
pq.offer(1);
pq.offer(3);
pq.poll();               // 1 (el menor)
pq.poll();               // 3

// PriorityQueue con Comparator inverso
Queue<Integer> pqMax = new PriorityQueue<>(Comparator.reverseOrder());
pqMax.addAll(List.of(5, 1, 3));
pqMax.poll();            // 5 (el mayor)
```

## Ejemplo práctico

```java
import java.util.*;

public record Ticket(String cliente, int prioridad, String descripcion) {
    // Constructor compacto no necesario aquí
}

public class SistemaSoporte {
    public static void main(String[] args) {
        // PriorityQueue: ordenar tickets por prioridad (menor número = más urgente)
        var colaTickets = new PriorityQueue<Ticket>(
            Comparator.comparingInt(Ticket::prioridad)
                .thenComparing(Ticket::cliente)
        );

        colaTickets.offer(new Ticket("Ana", 2, "Error de login"));
        colaTickets.offer(new Ticket("Carlos", 1, "Servidor caído"));
        colaTickets.offer(new Ticket("Beatriz", 3, "Consulta general"));
        colaTickets.offer(new Ticket("Diana", 1, "Pérdida de datos"));

        System.out.println("=== Procesando tickets por prioridad ===");
        while (!colaTickets.isEmpty()) {
            Ticket t = colaTickets.poll();
            System.out.printf("P%d: %s - %s%n", t.prioridad(), t.cliente(), t.descripcion());
        }

        // ArrayDeque como historial de navegación (atrás/adelante)
        Deque<String> historial = new ArrayDeque<>();
        historial.push("/home");
        historial.push("/productos");
        historial.push("/productos/42");
        System.out.println("Página actual: " + historial.peek()); // /productos/42
        System.out.println("Atrás: " + historial.pop());          // vuelve a /productos

        // Deque como cola de mensajes FIFO
        Deque<String> mensajes = new ArrayDeque<>();
        mensajes.offer("msg1");
        mensajes.offer("msg2");
        mensajes.offer("msg3");
        while (!mensajes.isEmpty()) {
            System.out.println("Procesando: " + mensajes.poll());
        }
    }
}
```

## Errores comunes

- Usar la clase obsoleta `Stack` en lugar de `Deque`/`ArrayDeque`. `Stack` extiende `Vector`, lo que rompe el principio de sustitución y tiene overhead de sincronización.
- Iterar sobre `PriorityQueue` con `for-each` esperando orden: la iteración no respeta el orden de prioridad. Solo `poll()` garantiza el orden correcto.
- Usar `add()`/`remove()` en escenarios donde es mejor `offer()`/`poll()` para evitar excepciones en colas con límite de capacidad.
- Insertar elementos no comparables en `PriorityQueue` sin `Comparator`: lanza `ClassCastException` en tiempo de ejecución.
- Asumir que `PriorityQueue` es thread-safe. Para concurrencia usar `PriorityBlockingQueue`.

## Recursos
- [Baeldung - Java Queue Guide](https://www.baeldung.com/java-queue)
- [Baeldung - Java PriorityQueue Guide](https://www.baeldung.com/java-priority-queue)
- [Oracle Java Docs - Queue Interface](https://docs.oracle.com/javase/tutorial/collections/interfaces/queue.html)
- [Baeldung - Java Deque vs Stack](https://www.baeldung.com/java-deque-vs-stack)
