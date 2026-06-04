---
title: "Operadores y Expresiones"
categoria: Java
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [java, operadores, expresiones, aritmeticos, logicos, instanceof, ternario, fundamentos]
---

# Operadores y Expresiones

## ¿Qué es?

Los operadores en Java son símbolos que permiten realizar operaciones sobre uno o más operandos (variables, literales o expresiones) para producir un resultado. Java proporciona un amplio conjunto de operadores que se clasifican por su función: aritméticos, relacionales, lógicos, de asignación, a nivel de bits y especiales como `instanceof` y el operador ternario.

Los operadores aritméticos (`+`, `-`, `*`, `/`, `%`) realizan cálculos matemáticos básicos. Es importante recordar que la división entre enteros trunca el resultado (descarta decimales). Los operadores relacionales (`==`, `!=`, `<`, `>`, `<=`, `>=`) comparan valores y devuelven un booleano. Los operadores lógicos (`&&`, `||`, `!`) trabajan con booleanos y usan cortocircuito: `&&` no evalúa el segundo operando si el primero es `false`, y `||` no lo evalúa si el primero es `true`.

El operador `instanceof` verifica si un objeto es instancia de una clase o interfaz específica en tiempo de ejecución. Desde Java 16, la sintaxis de pattern matching con `instanceof` permite hacer el cast automáticamente. El operador ternario (`? :`) es una forma compacta de escribir una estructura if-else y siempre devuelve un valor. La precedencia de operadores determina el orden de evaluación: los paréntesis `()` tienen la máxima prioridad.

## Sintaxis

```java
// Aritméticos
int suma = 10 + 5;
int resto = 10 % 3;         // 1
double division = 10.0 / 4; // 2.5

// Incremento/Decremento
int x = 5;
int pre = ++x;   // x=6, pre=6 (incrementa antes)
int post = x++;  // post=6, x=7 (incrementa después)

// Lógicos con cortocircuito
boolean resultado = (5 > 3) && (10 < 20);  // true
boolean seguro = (obj != null) && (obj.getValor() > 0);

// instanceof clásico y pattern matching (Java 16+)
Object dato = "Hola";
if (dato instanceof String str && str.length() > 2) {
    System.out.println(str.toUpperCase());
}

// Ternario
String estado = (edad >= 18) ? "Mayor de edad" : "Menor de edad";
```

## Ejemplo práctico

```java
public class ValidadorAcceso {
    public static void main(String[] args) {
        int edad = 20;
        boolean tienePermiso = true;
        boolean esAdmin = false;

        // Combinación de lógicos y ternario
        String acceso = (edad >= 18 && tienePermiso) || esAdmin
                ? "Acceso concedido"
                : "Acceso denegado";
        System.out.println(acceso);

        // Pattern matching con instanceof
        Object respuesta = "42";
        if (respuesta instanceof String s) {
            int valor = Integer.parseInt(s);
            System.out.println("Valor numérico: " + (valor * 2));
        }

        // Cortocircuito para evitar división por cero
        int divisor = 0;
        if (divisor != 0 && (100 / divisor) > 10) {
            System.out.println("Cociente mayor a 10");
        } else {
            System.out.println("Operación segura, no se evaluó la división");
        }
    }
}
```

## Errores comunes

- Confundir `==` con `.equals()` al comparar objetos: `==` compara referencias, no contenido.
- Asignación `=` dentro de un `if` en lugar de comparación `==`. Java solo compila si la expresión es booleana, pero es un error lógico frecuente.
- Usar `&` y `|` en lugar de `&&` y `||`: los primeros NO usan cortocircuito y evalúan ambos operandos siempre.
- División entera inesperada: `5 / 2` da `2`, no `2.5`. Siempre usar al menos un operando con decimales para división real.

## Recursos
- [Baeldung - Java Operators](https://www.baeldung.com/java-operators)
- [Oracle Java Docs - Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)
- [Baeldung - Java instanceof Pattern Matching](https://www.baeldung.com/java-pattern-matching-instanceof)
