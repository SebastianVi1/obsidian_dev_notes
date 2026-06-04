---
title: "Lambdas y Functional Interfaces"
categoria: Java
subcategoria: Streams-y-Lambdas
nivel: intermedio
fecha: 2026-06-03
tags: [java, lambdas, functional-interfaces, consumer, supplier, function, predicate, programacion-funcional]
---

# Lambdas y Functional Interfaces

## ¿Qué es?

Una **lambda** en Java es una función anónima — una implementación concisa de una interfaz funcional (una interfaz con un único método abstracto, SAM) que puede ser pasada como argumento y tratada como un objeto. Las lambdas, introducidas en Java 8, representan el cambio más significativo hacia la programación funcional en Java, permitiendo escribir código más declarativo, expresivo y menos verboso.

La sintaxis básica es: `(parámetros) -> { cuerpo }`. Si el cuerpo es una sola expresión, se pueden omitir las llaves y la palabra `return`. Si hay un solo parámetro sin tipo declarado, los paréntesis son opcionales. Los parámetros pueden (o no) declarar su tipo explícitamente. Las lambdas capturan variables del entorno léxico siempre que sean efectivamente finales (no reasignadas).

Una **Functional Interface** es una interfaz que contiene exactamente un método abstracto. La anotación `@FunctionalInterface` (opcional pero recomendada) le indica al compilador que verifique esta restricción. Java 8 incluye un paquete completo de functional interfaces estándar en `java.util.function`, siendo las más importantes: `Predicate<T>` (test booleano, método `test()`), `Consumer<T>` (operación que consume pero no devuelve, método `accept()`), `Function<T, R>` (transformación de T a R, método `apply()`), `Supplier<T>` (proveedor que devuelve un valor, método `get()`), `UnaryOperator<T>` (extiende `Function<T,T>`), `BinaryOperator<T>` (extiende `BiFunction<T,T,T>`) y `BiFunction<T,U,R>` (función de dos argumentos). Existen variantes especializadas para primitivos como `IntConsumer`, `DoublePredicate`, `ToIntFunction<T>`, etc.

## Sintaxis

```java
// Formas de escribir lambdas
Runnable r1 = () -> System.out.println("Sin parámetros");
Consumer<String> c1 = s -> System.out.println(s);       // 1 param, sin tipo
Consumer<String> c2 = (String s) -> System.out.println(s); // con tipo
Function<Integer, Integer> f1 = x -> x * 2;            // expresión simple
Function<Integer, Integer> f2 = x -> {                 // bloque con return
    int resultado = x * 2;
    return resultado;
};
BinaryOperator<Integer> suma = (a, b) -> a + b;        // dos parámetros

// Principales functional interfaces
Predicate<String> esLargo = s -> s.length() > 10;
boolean resultado = esLargo.test("Hola Mundo");  // true

Consumer<String> imprimir = System.out::println;  // method reference
imprimir.accept("¡Hola!");

Function<String, Integer> longitud = String::length;  // method reference
int len = longitud.apply("Java");  // 4

Supplier<Double> aleatorio = Math::random;
double num = aleatorio.get();  // 0.0 - 1.0

UnaryOperator<String> mayusculas = String::toUpperCase;

// Composición de functions
Function<Integer, Integer> multiplicarPor2 = x -> x * 2;
Function<Integer, String> convertirAString = x -> "Valor: " + x;
Function<Integer, String> compuesta = multiplicarPor2.andThen(convertirAString);
String resultadoComp = compuesta.apply(5); // "Valor: 10"

// Predicate composition
Predicate<String> noVacio = s -> !s.isEmpty();
Predicate<String> empiezaConJ = s -> s.startsWith("J");
Predicate<String> valido = noVacio.and(empiezaConJ);  // composición lógica
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class ProcesadorDatos {
    public static void main(String[] args) {
        List<String> nombres = List.of("Ana", "Carlos", "Beatriz", "Diana", "Eduardo");

        // Predicate: filtrar nombres
        Predicate<String> empiezaConVocal = n -> "AEIOU".contains(
            n.substring(0, 1).toUpperCase());
        List<String> conVocal = nombres.stream()
            .filter(empiezaConVocal)
            .toList();
        System.out.println("Empiezan con vocal: " + conVocal);

        // Function: transformar nombres
        Function<String, String> formatear = n ->
            n.substring(0, 1).toUpperCase() + n.substring(1).toLowerCase();
        List<String> formateados = nombres.stream()
            .map(formatear)
            .toList();
        System.out.println("Formateados: " + formateados);

        // Consumer: imprimir con formato
        Consumer<String> imprimirConIndice = n ->
            System.out.println("  -> " + n);
        System.out.println("Lista de usuarios:");
        formateados.forEach(imprimirConIndice);

        // Supplier: generar valores por defecto
        Supplier<String> nombreDefault = () -> "Invitado_" + System.currentTimeMillis() % 1000;
        System.out.println("Nombre generado: " + nombreDefault.get());

        // BiFunction: combinar datos
        BiFunction<String, Integer, String> crearEtiqueta =
            (nombre, edad) -> String.format("%s (%d años)", nombre, edad);
        System.out.println(crearEtiqueta.apply("Carlos", 30));
    }
}
```

## Errores comunes

- Intentar modificar variables locales capturadas por una lambda: deben ser efectivamente finales. Si necesitas mutabilidad, usar un array de un elemento o `AtomicReference`.
- Usar lambdas donde un simple method reference (`String::length`) es más claro.
- Olvidar manejar checked exceptions dentro de lambdas: las functional interfaces estándar no declaran excepciones. Envolver en unchecked o crear interfaces funcionales propias que las declaren.
- Crear interfaces funcionales personalizadas cuando ya existe una equivalente en `java.util.function`.

## Recursos
- [Baeldung - Java Lambda Expressions](https://www.baeldung.com/java-8-lambda-expressions-tips)
- [Oracle Java Docs - Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [Baeldung - Java Functional Interfaces](https://www.baeldung.com/java-8-functional-interfaces)
