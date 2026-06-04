---
title: "Map: HashMap y TreeMap"
categoria: Java
subcategoria: Colecciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, colecciones, map, hashmap, treemap, put, get, entryset, computeifabsent]
---

# Map: HashMap y TreeMap

## ¿Qué es?

La interfaz `Map<K, V>` en Java representa una estructura de datos que asocia claves únicas con valores, funcionando como un diccionario. A diferencia de las colecciones que extienden `Collection`, `Map` es una jerarquía independiente. Cada clave puede mapear a un solo valor y no se permiten claves duplicadas. Las implementaciones principales son `HashMap`, `LinkedHashMap` y `TreeMap`.

**`HashMap`** es la implementación más usada. Internamente usa una tabla hash donde cada bucket contiene una lista enlazada o un árbol (desde Java 8, cuando hay muchas colisiones). Ofrece O(1) promedio para `put`, `get`, `remove` y `containsKey`. No garantiza orden de iteración. Permite una clave `null` y múltiples valores `null`. El rendimiento depende del factor de carga (por defecto 0.75) y la capacidad inicial. `LinkedHashMap` extiende `HashMap` manteniendo el orden de inserción o acceso (modo LRU para caches).

**`TreeMap`** implementa `SortedMap` y almacena las claves ordenadas según su orden natural o un `Comparator`. Internamente es un árbol rojo-negro con O(log n). No permite claves `null` (porque necesita compararlas). Métodos específicos de `SortedMap`/`NavigableMap`: `firstKey()`, `lastKey()`, `headMap()`, `tailMap()`, `subMap()`, `ceilingKey()`, `floorKey()`, etc. La elección entre `HashMap` y `TreeMap` depende de si se necesita ordenamiento: `HashMap` es más rápido para operaciones básicas, `TreeMap` para búsquedas por rango.

## Sintaxis

```java
// HashMap básico
Map<String, Integer> edades = new HashMap<>();
edades.put("Ana", 25);
edades.put("Carlos", 30);
edades.put("Ana", 26);       // sobrescribe el valor anterior
edades.get("Ana");           // 26
edades.getOrDefault("X", -1); // -1 (valor por defecto si no existe)
edades.containsKey("Carlos"); // true
edades.containsValue(30);     // true (O(n))
edades.remove("Carlos");
edades.size();                // 1

// Iteración eficiente
for (Map.Entry<String, Integer> entry : edades.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}

// Java 8+: computeIfAbsent y computeIfPresent
Map<String, List<String>> grupos = new HashMap<>();
grupos.computeIfAbsent("Java", k -> new ArrayList<>()).add("Ana");
// si "Java" no existe, crea la lista y luego agrega "Ana"

edades.computeIfPresent("Ana", (k, v) -> v + 1); // incrementa edad si existe

// TreeMap con orden natural
Map<String, Integer> ordenado = new TreeMap<>(edades);
// itera en orden alfabético de claves
```

## Ejemplo práctico

```java
import java.util.*;

public class ContadorPalabras {
    public static void main(String[] args) {
        String texto = "java es genial y java es poderoso";
        String[] palabras = texto.split(" ");

        // HashMap para contar frecuencia
        Map<String, Integer> frecuencia = new HashMap<>();
        for (String palabra : palabras) {
            frecuencia.merge(palabra, 1, Integer::sum);
            // equivalente a:
            // frecuencia.put(palabra, frecuencia.getOrDefault(palabra, 0) + 1);
        }
        System.out.println("Frecuencias: " + frecuencia);

        // Agrupar palabras por longitud (computeIfAbsent)
        Map<Integer, Set<String>> porLongitud = new TreeMap<>();
        for (String p : frecuencia.keySet()) {
            porLongitud.computeIfAbsent(p.length(), k -> new TreeSet<>()).add(p);
        }
        porLongitud.forEach((longitud, conjunto) ->
            System.out.println(longitud + " letras: " + conjunto));

        // TreeMap para ranking ordenado
        record Pais(String nombre, int poblacion) {}
        List<Pais> paises = List.of(
            new Pais("México", 128), new Pais("España", 47),
            new Pais("Argentina", 45));

        TreeMap<Integer, String> ranking = new TreeMap<>(Comparator.reverseOrder());
        for (Pais p : paises) {
            ranking.put(p.poblacion(), p.nombre());
        }
        ranking.forEach((pob, nom) ->
            System.out.printf("%s: %d millones%n", nom, pob));
    }
}
```

## Errores comunes

- Usar objetos mutables como claves de `HashMap` y luego modificarlos. Si el `hashCode()` cambia, la entrada se "pierde" irreversiblemente en la tabla hash.
- No sobrescribir `hashCode()` y `equals()` en las claves de `HashMap`. Dos objetos lógicamente iguales se tratarán como claves distintas.
- Iterar sobre `keySet()` y hacer `get()` para cada clave (O(n) extra), en lugar de iterar directamente sobre `entrySet()`.
- Usar `containsValue()` dentro de un bucle: es O(n) cada vez. Para búsquedas bidireccionales considerar `BiMap` de Guava.
- Insertar claves `null` en `TreeMap`: lanza `NullPointerException` porque intenta llamar a `compareTo()` sobre `null`.
- Modificar un `Map` mientras se itera sin usar el `Iterator` (excepto con `remove` que sí es seguro en `entrySet().iterator()`). Usar `removeIf()` (Java 8+).

## Recursos
- [Baeldung - Java HashMap Guide](https://www.baeldung.com/java-hashmap)
- [Baeldung - Java TreeMap Guide](https://www.baeldung.com/java-treemap)
- [Oracle Java Docs - Map Interface](https://docs.oracle.com/javase/tutorial/collections/interfaces/map.html)
