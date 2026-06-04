---
title: "Collections Utility Class"
categoria: Java
subcategoria: Colecciones
nivel: basico
fecha: 2026-06-03
tags: [java, colecciones, collections, sort, binarysearch, reverse, unmodifiable, utilidad]
---

# Collections Utility Class

## ¿Qué es?

La clase `java.util.Collections` es una clase de utilidad que contiene exclusivamente métodos estáticos para operar sobre colecciones (`List`, `Set`, `Map`) o devolver colecciones especiales. No debe confundirse con la interfaz `Collection`. Es una de las clases más útiles del JDK para manipular colecciones de forma eficiente sin escribir bucles manuales.

Entre sus métodos más importantes: `sort()` ordena listas usando el orden natural o un `Comparator`; `binarySearch()` busca en listas previamente ordenadas en O(log n); `reverse()` invierte el orden; `shuffle()` mezcla aleatoriamente; `fill()` reemplaza todos los elementos con un valor; `copy()` copia elementos de una lista a otra; `frequency()` cuenta ocurrencias; `disjoint()` verifica si dos colecciones no tienen elementos en común; `min()` y `max()` encuentran el mínimo y máximo.

La clase también proporciona fábricas para crear colecciones especiales: `unmodifiableList/Set/Map()` crean vistas de solo lectura (cualquier intento de modificación lanza `UnsupportedOperationException`); `synchronizedList/Set/Map()` envuelven colecciones con sincronización thread-safe; `checkedList/Set/Map()` añaden verificación de tipos en tiempo de ejecución (type-safe). Desde Java 9, muchos de estos casos de uso están cubiertos por métodos de fábrica como `List.of()`, `Set.of()`, `Map.of()`.

## Sintaxis

```java
import java.util.*;

List<Integer> numeros = new ArrayList<>(List.of(3, 1, 4, 1, 5, 9, 2, 6));

// Ordenamiento
Collections.sort(numeros);                  // [1, 1, 2, 3, 4, 5, 6, 9]
Collections.sort(numeros, Comparator.reverseOrder()); // descendente

// Búsqueda (requiere lista ordenada)
int indice = Collections.binarySearch(numeros, 4);  // índice de 4

// Modificación
Collections.reverse(numeros);              // invierte el orden
Collections.shuffle(numeros);              // orden aleatorio
Collections.fill(numeros, 0);              // todos a 0
Collections.copy(destino, origen);         // copia (destino debe tener mismo size)

// Estadísticas
int frec = Collections.frequency(numeros, 1); // cuántas veces aparece 1
int min = Collections.min(numeros);
int max = Collections.max(numeros);

// Vistas no modificables
List<String> original = new ArrayList<>(List.of("A", "B", "C"));
List<String> soloLectura = Collections.unmodifiableList(original);
// soloLectura.add("D"); // UnsupportedOperationException

// Vistas sincronizadas
List<String> sincronizada = Collections.synchronizedList(new ArrayList<>());

// Colección vacía
List<String> vacia = Collections.emptyList();
```

## Ejemplo práctico

```java
import java.util.*;

public class BarajaCartas {
    public static void main(String[] args) {
        // Crear lista de cartas
        List<String> baraja = new ArrayList<>();
        String[] palos = {"♠", "♥", "♦", "♣"};
        String[] valores = {"As", "2", "3", "4", "5", "6", "7",
                             "8", "9", "10", "J", "Q", "K"};
        for (String palo : palos) {
            for (String valor : valores) {
                baraja.add(valor + palo);
            }
        }

        // Barajar
        Collections.shuffle(baraja);
        System.out.println("Cartas barajadas: " + baraja.subList(0, 5) + "...");

        // Repartir 5 cartas y ordenarlas
        List<String> mano = new ArrayList<>(baraja.subList(0, 5));
        Collections.sort(mano);
        System.out.println("Mano ordenada: " + mano);

        // Encontrar cartas al azar y verificar
        String buscada = mano.get(2);
        int pos = Collections.binarySearch(mano, buscada);
        System.out.printf("'%s' encontrada en posición %d%n", buscada, pos);

        // Colección inmutable para configuración
        List<String> palosInmutables = Collections.unmodifiableList(Arrays.asList(palos));
        System.out.println("Palos disponibles: " + palosInmutables);

        // Encontrar carta de mayor "valor"
        String mayor = Collections.max(mano);
        System.out.println("Carta mayor: " + mayor);
    }
}
```

## Errores comunes

- Usar `binarySearch()` en una lista no ordenada: el resultado es impredecible (no necesariamente -1). Siempre ordenar primero con `sort()`.
- Intentar modificar una vista `unmodifiable`: lanza `UnsupportedOperationException` en tiempo de ejecución.
- Al iterar una `synchronizedList`, es necesario sincronizar manualmente el bloque de iteración, ya que la vista solo sincroniza operaciones individuales.
- Confundir `Collections` (clase de utilidad, con 's') con `Collection` (interfaz raíz, sin 's').

## Recursos
- [Baeldung - Java Collections Utility Class](https://www.baeldung.com/java-collections)
- [Oracle Java Docs - Collections Class](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html)
- [Baeldung - Java Unmodifiable Collections](https://www.baeldung.com/java-unmodifiable-collections)
