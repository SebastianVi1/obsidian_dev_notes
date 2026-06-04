---
title: "Loops: for, for-each, while, do-while"
categoria: Java
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [java, loops, for, for-each, while, do-while, iteracion, bucles, fundamentos]
---

# Loops: for, for-each, while, do-while

## ¿Qué es?

Los bucles (o loops) en Java permiten ejecutar un bloque de código repetidamente mientras se cumpla una condición. Son fundamentales para procesar colecciones, generar secuencias y realizar tareas repetitivas sin duplicar código. Java ofrece cuatro construcciones principales: `for` clásico, `for-each` (enhanced for), `while` y `do-while`.

El bucle `for` clásico consta de tres partes: inicialización, condición y actualización. Es ideal cuando se conoce de antemano el número de iteraciones o se necesita un contador explícito. La variable de control declarada en el `for` tiene alcance limitado al bloque del bucle, lo que favorece el encapsulamiento.

El `for-each` (enhanced for loop), introducido en Java 5, simplifica la iteración sobre arrays y colecciones que implementan `Iterable`. No requiere índice ni contador, reduciendo errores de desbordamiento. `while` evalúa la condición al inicio: si es falsa desde el principio, el bloque nunca se ejecuta. `do-while` garantiza al menos una ejecución porque evalúa la condición al final. La elección entre `while` y `do-while` depende de si se necesita ejecutar el bloque al menos una vez antes de verificar la condición.

## Sintaxis

```java
// for clásico
for (int i = 0; i < 5; i++) {
    System.out.println("Iteración: " + i);
}

// for-each sobre array
String[] frutas = {"Manzana", "Pera", "Uva"};
for (String fruta : frutas) {
    System.out.println(fruta);
}

// while: se ejecuta 0 o más veces
int contador = 0;
while (contador < 3) {
    System.out.println("Contador: " + contador);
    contador++;
}

// do-while: se ejecuta 1 o más veces
int numero;
do {
    numero = new Random().nextInt(100);
    System.out.println("Número generado: " + numero);
} while (numero < 90);

// break y continue
for (int i = 1; i <= 10; i++) {
    if (i == 5) continue; // salta la iteración actual
    if (i == 8) break;    // termina el bucle
    System.out.print(i + " "); // 1 2 3 4 6 7
}
```

## Ejemplo práctico

```java
import java.util.*;

public class BuscadorContactos {
    public static void main(String[] args) {
        List<String> contactos = Arrays.asList("Ana", "Carlos", "Beatriz", "Diana");
        String busqueda = "Carlos";
        int indice = -1;

        for (int i = 0; i < contactos.size(); i++) {
            if (contactos.get(i).equals(busqueda)) {
                indice = i;
                break;
            }
        }
        System.out.println(busqueda + " encontrado en índice: " + indice);

        // do-while: menú interactivo simulado
        Scanner scanner = new Scanner(System.in);
        String opcion;
        do {
            System.out.println("Menú: [S]alir, [L]istar, [B]uscar");
            opcion = scanner.nextLine().toUpperCase();
            if (opcion.equals("L")) {
                for (String c : contactos) {
                    System.out.println(" - " + c);
                }
            }
        } while (!opcion.equals("S"));
        System.out.println("Programa finalizado.");
    }
}
```

## Errores comunes

- Bucle infinito por olvidar actualizar la variable de control en `while`.
- Condición off-by-one en `for`: usar `<=` en lugar de `<` con arrays (causa `ArrayIndexOutOfBoundsException`).
- Modificar la colección mientras se itera con `for-each`, lo que lanza `ConcurrentModificationException`. Usar `Iterator` con `remove()` o `removeIf()`.
- Confundir `do-while` con `while` en casos donde la condición debe evaluarse antes de la primera ejecución.

## Recursos
- [Baeldung - Java Loops](https://www.baeldung.com/java-loops)
- [Oracle Java Docs - The for Statement](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/for.html)
- [Baeldung - Guide to the Java for-each Loop](https://www.baeldung.com/foreach-java)
