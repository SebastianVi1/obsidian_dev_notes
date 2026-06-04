---
title: "Set: HashSet y TreeSet"
categoria: Java
subcategoria: Colecciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, colecciones, set, hashset, treeset, hashcode, equals, orden-natural]
---

# Set: HashSet y TreeSet

## ¿Qué es?

La interfaz `Set` en Java representa una colección que no permite elementos duplicados, modelando el concepto matemático de conjunto. A diferencia de `List`, `Set` no mantiene un orden predecible en sus iteraciones (salvo implementaciones específicas) y el acceso por índice no existe. Las dos implementaciones principales son `HashSet` y `TreeSet`.

**`HashSet`** se basa en una tabla hash interna (`HashMap`). Ofrece rendimiento promedio O(1) para las operaciones `add`, `remove`, `contains`. No garantiza ningún orden en la iteración. Para su correcto funcionamiento, los elementos deben implementar correctamente `hashCode()` y `equals()`. El contrato entre ambos métodos es: si `a.equals(b)` es `true`, entonces `a.hashCode() == b.hashCode()` (la implicación inversa no es obligatoria pero sí deseable para minimizar colisiones). `LinkedHashSet` es una variante que mantiene el orden de inserción mediante una lista doblemente enlazada.

**`TreeSet`** implementa `SortedSet` y almacena elementos ordenados según su orden natural (definido por `Comparable`) o mediante un `Comparator` proporcionado en el constructor. Internamente usa un árbol rojo-negro (`TreeMap`), con rendimiento O(log n) para operaciones básicas. Permite operaciones de rango como `headSet()`, `tailSet()`, `subSet()`, y obtener el primer/último elemento. Los elementos deben ser mutuamente comparables o se debe proveer un `Comparator`.

## Sintaxis

```java
// HashSet básico
Set<String> hashSet = new HashSet<>();
hashSet.add("Java");
hashSet.add("Python");
hashSet.add("Java");          // ignorado (duplicado)
hashSet.contains("Java");     // true
hashSet.remove("Python");
hashSet.size();               // 1

// TreeSet con orden natural
Set<Integer> treeSet = new TreeSet<>(List.of(5, 2, 8, 1, 9));
System.out.println(treeSet);  // [1, 2, 5, 8, 9] - ordenado

// TreeSet con Comparator personalizado
Set<String> porLongitud = new TreeSet<>(
    (a, b) -> Integer.compare(a.length(), b.length())
);
porLongitud.addAll(List.of("aaa", "b", "cc"));
System.out.println(porLongitud); // [b, cc, aaa]

// Operaciones de rango con TreeSet (SortedSet)
TreeSet<Integer> numeros = new TreeSet<>(List.of(1, 2, 3, 4, 5, 6, 7));
SortedSet<Integer> sub = numeros.subSet(2, 5); // [2, 3, 4]
System.out.println(numeros.first());  // 1
System.out.println(numeros.last());   // 7

// Evitar duplicados con clase propia (debe implementar hashCode/equals)
class Persona {
    String dni;
    // equals() y hashCode() basados en dni
}
```

## Ejemplo práctico

```java
import java.util.*;

public class GestorUsuariosUnicos {
    public static void main(String[] args) {
        // HashSet: detección rápida de duplicados
        Set<String> usuariosConectados = new HashSet<>();
        usuariosConectados.add("ana123");
        usuariosConectados.add("carlos_dev");
        usuariosConectados.add("ana123"); // descartado silenciosamente

        System.out.println("Usuarios únicos conectados: " + usuariosConectados.size());

        // TreeSet: ranking ordenado
        record Puntuacion(String jugador, int puntos) {}

        TreeSet<Puntuacion> ranking = new TreeSet<>(
            Comparator.comparingInt(Puntuacion::puntos).reversed()
                .thenComparing(Puntuacion::jugador)
        );

        ranking.add(new Puntuacion("Ana", 850));
        ranking.add(new Puntuacion("Carlos", 920));
        ranking.add(new Puntuacion("Beatriz", 850));

        System.out.println("=== RANKING ===");
        int pos = 1;
        for (Puntuacion p : ranking) {
            System.out.printf("%d. %s - %d pts%n", pos++, p.jugador(), p.puntos());
        }

        // Intersección de conjuntos
        Set<String> grupoA = Set.of("Ana", "Carlos", "Diana");
        Set<String> grupoB = Set.of("Carlos", "Diana", "Esteban");
        Set<String> interseccion = new HashSet<>(grupoA);
        interseccion.retainAll(grupoB);
        System.out.println("Comunes: " + interseccion); // [Carlos, Diana]
    }
}
```

## Errores comunes

- No sobrescribir `hashCode()` al sobrescribir `equals()`: elementos "iguales" terminan en buckets diferentes del `HashSet`, permitiendo duplicados.
- Usar objetos mutables como elementos de un `HashSet` y luego modificarlos. Si el `hashCode()` cambia, el elemento se "pierde" en el conjunto (no se encuentra ni se puede eliminar correctamente).
- Insertar elementos en un `TreeSet` que no son comparables y no pasaron un `Comparator`. Lanza `ClassCastException` en tiempo de ejecución.
- Asumir orden en `HashSet`: la iteración es impredecible. Si se necesita orden, usar `TreeSet` (orden natural) o `LinkedHashSet` (orden de inserción).

## Recursos
- [Baeldung - Java HashSet Guide](https://www.baeldung.com/java-hashset)
- [Baeldung - Java TreeSet Guide](https://www.baeldung.com/java-tree-set)
- [Oracle Java Docs - Set Interface](https://docs.oracle.com/javase/tutorial/collections/interfaces/set.html)
