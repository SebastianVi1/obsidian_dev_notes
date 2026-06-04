---
title: "Arrays Básicos"
categoria: Java
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [java, arrays, arreglos, declaracion, inicializacion, recorrido, fundamentos]
---

# Arrays Básicos

## ¿Qué es?

Un array en Java es una estructura de datos de tamaño fijo que almacena múltiples valores del mismo tipo en posiciones de memoria contiguas. Los arrays son objetos en Java, aunque almacenen tipos primitivos, y se accede a sus elementos mediante un índice entero que comienza en 0. El tamaño del array se establece en el momento de su creación y no puede modificarse después.

La declaración de un array separa la variable de referencia del objeto array en sí. Se puede declarar con `int[] numeros;` o `int numeros[];`, aunque la primera forma es la recomendada por convención. La inicialización puede hacerse en una línea con valores literales (`int[] nums = {1, 2, 3};`) o especificando el tamaño con `new` (`int[] nums = new int[10];`), en cuyo caso los elementos toman valores por defecto: `0` para numéricos, `false` para booleanos, `null` para objetos.

El recorrido de arrays se realiza típicamente con un bucle `for` clásico usando el índice, o con un `for-each` cuando no se necesita modificar el índice. Para arrays multidimensionales (matrices), se anidan corchetes: `int[][] matriz = new int[3][4];`. La propiedad `.length` devuelve el tamaño del array. Aunque son eficientes, los arrays tienen limitaciones: tamaño fijo, falta de métodos de utilidad y tipado rígido. Para casos más flexibles se prefieren las colecciones como `ArrayList`.

## Sintaxis

```java
// Declaración e inicialización
int[] edades = {18, 25, 42, 30, 19};
String[] nombres = new String[4];
nombres[0] = "Ana";
nombres[1] = "Luis";

// Array multidimensional
int[][] matriz = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

// Recorrido con for clásico
for (int i = 0; i < edades.length; i++) {
    System.out.println("Posición " + i + ": " + edades[i]);
}

// Recorrido con for-each
for (int edad : edades) {
    System.out.println("Edad: " + edad);
}

// Copia con System.arraycopy o Arrays.copyOf
int[] copia = Arrays.copyOf(edades, edades.length);
```

## Ejemplo práctico

```java
import java.util.Arrays;

public class EstadisticasNotas {
    public static void main(String[] args) {
        double[] notas = {8.5, 6.0, 9.2, 7.8, 5.5, 10.0};
        double suma = 0;
        double maxima = notas[0];
        double minima = notas[0];

        for (double nota : notas) {
            suma += nota;
            if (nota > maxima) maxima = nota;
            if (nota < minima) minima = nota;
        }

        double promedio = suma / notas.length;
        System.out.printf("Promedio: %.2f%n", promedio);
        System.out.printf("Nota máxima: %.2f%n", maxima);
        System.out.printf("Nota mínima: %.2f%n", minima);

        // Ordenar y mostrar
        Arrays.sort(notas);
        System.out.println("Notas ordenadas: " + Arrays.toString(notas));

        // Filtrar aprobados (>=7) en nuevo array
        double[] aprobadas = Arrays.stream(notas)
                .filter(n -> n >= 7.0)
                .toArray();
        System.out.println("Aprobados: " + Arrays.toString(aprobadas));
    }
}
```

## Errores comunes

- `ArrayIndexOutOfBoundsException`: acceder al índice `array.length` en lugar de `array.length - 1`.
- Intentar cambiar el tamaño de un array ya creado. Para arrays redimensionables usar `ArrayList`.
- Confundir `array.length` (propiedad, sin paréntesis) con `String.length()` (método, con paréntesis).
- Pasar un array como argumento y modificar sus elementos dentro del método: los cambios se reflejan fuera porque el array es un objeto pasado por copia de referencia.

## Recursos
- [Baeldung - Java Arrays](https://www.baeldung.com/java-arrays-guide)
- [Oracle Java Docs - Arrays](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)
- [Baeldung - Java Multi-Dimensional Arrays](https://www.baeldung.com/java-multi-dimensional-arrays)
