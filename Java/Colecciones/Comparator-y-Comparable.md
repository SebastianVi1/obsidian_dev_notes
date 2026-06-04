---
title: "Comparator y Comparable"
categoria: Java
subcategoria: Colecciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, colecciones, comparator, comparable, ordenamiento, compare, compareto, custom-sort]
---

# Comparator y Comparable

## ¿Qué es?

`Comparable<T>` y `Comparator<T>` son las dos interfaces de Java que definen cómo ordenar objetos. La diferencia fundamental es dónde se define la lógica de comparación: `Comparable` se implementa en la propia clase (`orden natural`) y define una única forma de ordenar; `Comparator` se implementa externamente y permite múltiples estrategias de ordenamiento.

**`Comparable<T>`** define el método `int compareTo(T otro)`. La clase que lo implementa establece su orden natural: `this.compareTo(otro)` devuelve negativo si this < otro, cero si son iguales, positivo si this > otro. Por convención, `compareTo` debe ser consistente con `equals` (si `a.equals(b)` es true, `a.compareTo(b)` debe devolver 0). Clases como `String`, `Integer`, `LocalDate` ya implementan `Comparable`.

**`Comparator<T>`** define el método `int compare(T a, T b)`. Los comparadores se crean como clases separadas, lambdas o mediante métodos de fábrica estáticos desde Java 8: `Comparator.comparing()`, `.thenComparing()`, `.reversed()`, `.nullsFirst()`, `.nullsLast()`, `.naturalOrder()`, `.reverseOrder()`. Esto permite encadenar múltiples criterios de ordenamiento de forma fluida y legible. Es la opción preferida cuando se necesita ordenar por diferentes campos según el contexto o cuando no se puede modificar la clase original.

## Sintaxis

```java
// 1. Comparable: orden natural definido en la clase
public class Producto implements Comparable<Producto> {
    private String nombre;
    private double precio;

    @Override
    public int compareTo(Producto otro) {
        return Double.compare(this.precio, otro.precio);
    }
}

// 2. Comparator como clase separada
class ComparadorPorNombre implements Comparator<Producto> {
    @Override
    public int compare(Producto a, Producto b) {
        return a.getNombre().compareTo(b.getNombre());
    }
}

// 3. Comparator con lambda
Comparator<Producto> porNombre = (a, b) -> a.getNombre().compareTo(b.getNombre());

// 4. Comparator con métodos estáticos (Java 8+) - enfoque recomendado
Comparator<Producto> comparador = Comparator
    .comparing(Producto::getCategoria)           // ordenar por categoría
    .thenComparing(Producto::getPrecio)          // luego por precio
    .reversed()                                   // invertir orden
    .thenComparing(Producto::getNombre);          // finalmente por nombre

// Manejo de nulls
Comparator<String> sinNulls = Comparator.nullsFirst(Comparator.naturalOrder());

// Aplicar
Collections.sort(listaProductos, comparador);
listaProductos.sort(comparador);                  // desde Java 8 en List
```

## Ejemplo práctico

```java
import java.util.*;

public class OrdenamientoEmpleados {
    record Empleado(String nombre, String depto, double salario, int antiguedad) {}

    public static void main(String[] args) {
        List<Empleado> empleados = Arrays.asList(
            new Empleado("Ana", "TI", 50000, 5),
            new Empleado("Carlos", "RRHH", 45000, 8),
            new Empleado("Bea", "TI", 50000, 3),
            new Empleado("Diana", "TI", 52000, 2)
        );

        // Ordenar por salario descendente, luego antigüedad descendente
        empleados.sort(Comparator
            .comparingDouble(Empleado::salario).reversed()
            .thenComparingInt(Empleado::antiguedad).reversed()
        );
        System.out.println("=== Por salario y antigüedad ===");
        empleados.forEach(System.out::println);

        // Ordenar por departamento, luego por nombre
        empleados.sort(Comparator
            .comparing(Empleado::depto)
            .thenComparing(Empleado::nombre)
        );
        System.out.println("\n=== Por depto y nombre ===");
        empleados.forEach(System.out::println);

        // Top 3 por salario en TI
        List<Empleado> ti = empleados.stream()
            .filter(e -> e.depto().equals("TI"))
            .sorted(Comparator.comparingDouble(Empleado::salario).reversed())
            .limit(3)
            .toList();
        System.out.println("\n=== Top 3 TI ===");
        ti.forEach(System.out::println);
    }
}
```

## Errores comunes

- Usar `a - b` para comparar enteros en lugar de `Integer.compare(a, b)`. La resta puede causar overflow (si `a = Integer.MAX_VALUE` y `b = -1`, el resultado es negativo por overflow, no positivo como debería).
- No ser consistente con `equals`: si `compareTo` devuelve 0 pero `equals` devuelve false, los `TreeSet` o `TreeMap` pueden perder elementos (los tratan como iguales aunque equals diga lo contrario).
- Comparar strings con `==` en lugar de `compareTo` o `equals` dentro de un `Comparator`.
- Olvidar que `Comparator.comparing()` requiere un getter que devuelva un tipo `Comparable`. Para primitivos usar `comparingInt`, `comparingDouble`, `comparingLong`.

## Recursos
- [Baeldung - Java Comparable vs Comparator](https://www.baeldung.com/java-comparator-comparable)
- [Baeldung - Java 8 Comparator Guide](https://www.baeldung.com/java-8-comparator-comparing)
- [Oracle Java Docs - Object Ordering](https://docs.oracle.com/javase/tutorial/collections/interfaces/order.html)
