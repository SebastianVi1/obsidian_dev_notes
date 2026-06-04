---
title: "Variables y Tipos Primitivos"
categoria: Java
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [java, variables, tipos-primitivos, wrappers, int, double, char, boolean, fundamentos]
---

# Variables y Tipos Primitivos

## ¿Qué es?

En Java, una variable es un espacio en memoria que almacena un valor de un tipo específico. Java es un lenguaje de tipado estático y fuerte, lo que significa que toda variable debe declarar su tipo en tiempo de compilación y ese tipo no puede cambiar durante la ejecución. Los tipos de datos en Java se dividen en dos categorías principales: tipos primitivos y tipos de referencia (objetos).

Los ocho tipos primitivos de Java son: `byte` (8 bits), `short` (16 bits), `int` (32 bits), `long` (64 bits), `float` (32 bits IEEE 754), `double` (64 bits IEEE 754), `char` (16 bits Unicode) y `boolean` (true/false). Cada tipo primitivo tiene un correspondiente Wrapper Class (clase envoltorio) que permite tratar valores primitivos como objetos: `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, `Character` y `Boolean`. Gracias al autoboxing y unboxing (desde Java 5), la conversión entre primitivo y wrapper es automática en la mayoría de contextos.

La elección entre tipos primitivos y wrappers importa: los primitivos son más eficientes en memoria y velocidad, mientras que los wrappers son necesarios cuando se trabaja con colecciones genéricas (como `List<Integer>`) o cuando se necesita representar la ausencia de valor con `null`. Es importante conocer el rango de cada tipo para evitar overflow: `int` soporta de -2,147,483,648 a 2,147,483,647, mientras que `long` extiende ese rango significativamente.

## Sintaxis

```java
// Declaración e inicialización de primitivos
int edad = 25;
double salario = 45000.50;
char inicial = 'S';
boolean activo = true;
long poblacionMundial = 8_000_000_000L;  // 'L' para long literals
float precio = 19.99f;                    // 'f' para float literals
byte b = 127;
short s = 32000;

// Wrappers y autoboxing
Integer edadWrapper = edad;      // autoboxing: int -> Integer
int edadPrimitiva = edadWrapper; // unboxing: Integer -> int

// Métodos útiles de wrappers
int parseado = Integer.parseInt("123");
double maximo = Double.MAX_VALUE;
boolean esDigito = Character.isDigit('5');

// Constantes
final double PI = 3.14159;
```

## Ejemplo práctico

```java
public class CalculadoraSalario {
    public static void main(String[] args) {
        double salarioBase = 50000.0;
        int aniosExperiencia = 5;
        double bonus = salarioBase * (aniosExperiencia * 0.02);
        double salarioTotal = salarioBase + bonus;
        boolean tieneBeneficio = aniosExperiencia > 3;

        System.out.printf("Salario total: $%.2f%n", salarioTotal);
        System.out.println("Beneficio adicional: " + tieneBeneficio);

        // Diferencia primitivo vs wrapper con null
        Integer posibleNull = null;
        // int valor = posibleNull;  // NullPointerException en tiempo de ejecución
        int valorSeguro = (posibleNull != null) ? posibleNull : 0;
        System.out.println("Valor seguro: " + valorSeguro);
    }
}
```

## Errores comunes

- Overflow silencioso: al sumar dos `int` cercanos a `Integer.MAX_VALUE`, el resultado se desborda sin excepción. Usar `Math.addExact()` para detectarlo.
- Usar `==` para comparar wrappers en lugar de `.equals()`. Para valores entre -128 y 127, `==` funciona por el Integer Cache, pero fuera de ese rango falla.
- Olvidar el sufijo `L` o `f` en literales `long` y `float`, provocando errores de compilación.
- Inicializar un `double` con un valor que requiere precisión exacta (como dinero). Para cálculos monetarios usar `BigDecimal`.

## Recursos
- [Baeldung - Java Primitives vs Objects](https://www.baeldung.com/java-primitives-vs-objects)
- [Oracle Java Docs - Primitive Data Types](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)
- [Baeldung - Java Wrapper Classes](https://www.baeldung.com/java-wrapper-classes)
