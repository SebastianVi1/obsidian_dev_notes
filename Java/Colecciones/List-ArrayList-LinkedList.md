---
title: "List: ArrayList y LinkedList"
categoria: Java
subcategoria: Colecciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, colecciones, list, arraylist, linkedlist, diferencias, rendimiento]
---

# List: ArrayList y LinkedList

## ¿Qué es?

La interfaz `List` en Java representa una colección ordenada que permite elementos duplicados y acceso posicional (por índice). Las dos implementaciones más comunes son `ArrayList` y `LinkedList`, cada una con características de rendimiento diferentes que determinan cuándo usar una u otra.

**`ArrayList`** usa internamente un array redimensionable. Ofrece acceso posicional en tiempo constante O(1) con `get(int index)`, ya que accede directamente a la posición del array interno. La inserción o eliminación al final también es O(1) amortizado, pero insertar o eliminar en posiciones intermedias es O(n) porque requiere desplazar elementos. Cuando el array interno se llena, `ArrayList` crece automáticamente (por defecto un 50%), lo cual puede especificarse con una capacidad inicial en el constructor para evitar redimensionamientos costosos.

**`LinkedList`** implementa una lista doblemente enlazada. El acceso posicional es O(n) porque debe recorrer los nodos desde el inicio o el final. Sin embargo, la inserción y eliminación al inicio o final es O(1) y en posiciones arbitrarias puede ser O(1) si ya se tiene una referencia al nodo. `LinkedList` también implementa las interfaces `Deque` y `Queue`, por lo que puede usarse como cola FIFO, pila LIFO o cola de doble extremo. Como regla general: usar `ArrayList` por defecto; usar `LinkedList` cuando haya inserciones/eliminaciones frecuentes al inicio y no se requiera acceso aleatorio frecuente.

## Sintaxis

```java
// Creación
List<String> arrayList = new ArrayList<>();
List<String> linkedList = new LinkedList<>();

// Operaciones comunes (misma API para ambas)
arrayList.add("Java");
arrayList.add(0, "Python");     // inserta al inicio (O(n) en ArrayList)
arrayList.get(1);               // acceso posicional (O(1) ArrayList, O(n) LinkedList)
arrayList.set(0, "Kotlin");     // reemplaza
arrayList.remove("Java");       // elimina por objeto
arrayList.remove(0);            // elimina por índice
arrayList.contains("Kotlin");   // true
arrayList.indexOf("Kotlin");    // índice o -1
arrayList.size();               // cantidad de elementos

// LinkedList como Deque
LinkedList<String> deque = new LinkedList<>();
deque.addFirst("Primero");
deque.addLast("Último");        // igual a add()
deque.removeFirst();            // como poll()
deque.removeLast();             // como pollLast()

// Arrays.asList y List.of (inmutables)
List<Integer> fija = Arrays.asList(1, 2, 3);  // tamaño fijo, valores mutables
List<Integer> inmutable = List.of(4, 5, 6);   // completamente inmutable
```

## Ejemplo práctico

```java
import java.util.*;

public class GestorTareas {
    public static void main(String[] args) {
        // ArrayList: acceso frecuente por índice
        List<String> tareas = new ArrayList<>(List.of(
            "Revisar correo", "Preparar informe", "Reunión equipo"));

        System.out.println("Primera tarea: " + tareas.get(0));
        System.out.println("Total tareas: " + tareas.size());

        // LinkedList: cola de procesamiento FIFO
        LinkedList<String> cola = new LinkedList<>(tareas);
        while (!cola.isEmpty()) {
            String tarea = cola.pollFirst(); // extrae y elimina
            System.out.println("Procesando: " + tarea);
        }

        // Comparación de rendimiento
        int N = 100_000;
        List<Integer> al = new ArrayList<>();
        List<Integer> ll = new LinkedList<>();

        long inicio = System.nanoTime();
        for (int i = 0; i < N; i++) al.add(0, i); // insertar al inicio
        long tiempoAL = System.nanoTime() - inicio;

        inicio = System.nanoTime();
        for (int i = 0; i < N; i++) ll.addFirst(i);
        long tiempoLL = System.nanoTime() - inicio;

        System.out.printf("ArrayList insertar inicio: %.2f ms%n", tiempoAL / 1e6);
        System.out.printf("LinkedList insertar inicio: %.2f ms%n", tiempoLL / 1e6);
    }
}
```

## Errores comunes

- Usar `LinkedList.get(int)` dentro de un bucle, causando rendimiento O(n²) en lugar de O(n) con `ArrayList`.
- Iterar y modificar una lista al mismo tiempo con `for-each`, lanzando `ConcurrentModificationException`. Usar `Iterator.remove()` o `removeIf()`.
- Asumir que `Arrays.asList()` produce una lista completamente funcional: el array subyacente tiene tamaño fijo (no permite `add`/`remove`).
- Usar `ArrayList` sin especificar capacidad inicial cuando se conoce el número aproximado de elementos, provocando múltiples redimensionamientos.

## Recursos
- [Baeldung - Java ArrayList Guide](https://www.baeldung.com/java-arraylist)
- [Baeldung - Java LinkedList Guide](https://www.baeldung.com/java-linkedlist)
- [Oracle Java Docs - List Interface](https://docs.oracle.com/javase/tutorial/collections/interfaces/list.html)
