---
title: "Control de Flujo"
categoria: Java
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [java, control-flujo, if, else, switch, switch-expressions, fundamentos]
---

# Control de Flujo

## ¿Qué es?

El control de flujo en Java determina el orden en que se ejecutan las instrucciones de un programa. En lugar de ejecutar línea por línea secuencialmente, las estructuras de control permiten tomar decisiones (condicionales) y ramificar la ejecución según condiciones evaluadas en tiempo de ejecución. Las estructuras condicionales principales son `if`, `if-else`, `if-else if-else`, y `switch`.

La sentencia `if` evalúa una expresión booleana. Si el resultado es `true`, ejecuta el bloque asociado; si es `false`, puede ejecutar un bloque `else` opcional o continuar con el código siguiente. Se pueden encadenar múltiples condiciones con `else if`. Una práctica recomendada es usar llaves `{}` siempre, incluso para bloques de una sola línea, ya que previene bugs sutiles cuando se añade código posteriormente.

El `switch` tradicional evalúa una expresión de tipo entero, `String`, `enum` o tipos wrappers y salta al caso correspondiente. Requiere `break` explícito para evitar la caída (fall-through) al siguiente caso. Desde Java 14, las **switch expressions** permiten una sintaxis más concisa usando flechas `->`, eliminando la necesidad de `break`, y pueden devolver un valor directamente. Además, el compilador exige exhaustividad con `enum` y pattern matching en versiones modernas.

## Sintaxis

```java
// if-else clásico
if (puntaje >= 90) {
    calificacion = "A";
} else if (puntaje >= 80) {
    calificacion = "B";
} else if (puntaje >= 70) {
    calificacion = "C";
} else {
    calificacion = "F";
}

// Switch tradicional
switch (dia) {
    case "LUNES":
        System.out.println("Inicio de semana");
        break;
    case "VIERNES":
        System.out.println("Casi fin de semana");
        break;
    default:
        System.out.println("Día normal");
}

// Switch expression (Java 14+)
String tipoDia = switch (dia) {
    case "SABADO", "DOMINGO" -> "Fin de semana";
    case "LUNES" -> "Inicio de semana";
    default -> "Día laboral";
};

// Switch con bloques (Java 14+)
int resultado = switch (operacion) {
    case "SUMA" -> {
        System.out.println("Sumando...");
        yield a + b;
    }
    case "RESTA" -> a - b;
    default -> throw new IllegalArgumentException("Operación no soportada");
};
```

## Ejemplo práctico

```java
public class CalculadoraNotas {
    public static void main(String[] args) {
        double nota = 67.5;

        String letra = switch ((int) nota / 10) {
            case 10, 9 -> "A";
            case 8 -> "B";
            case 7 -> "C";
            case 6 -> "D";
            default -> {
                if (nota >= 0) yield "F";
                else throw new IllegalArgumentException("Nota inválida: " + nota);
            }
        };

        // if equivalente con múltiples condiciones
        if (nota >= 60) {
            System.out.println("Aprobado con " + letra);
            if (nota >= 90) {
                System.out.println("¡Excelente rendimiento!");
            }
        } else {
            System.out.println("Reprobado con " + letra);
        }
    }
}
```

## Errores comunes

- Olvidar `break` en un `switch` tradicional, provocando fall-through no deseado.
- Usar `if (x = 5)` en lugar de `if (x == 5)`. Java no compila esto porque `x = 5` devuelve `int`, no `boolean`, a diferencia de C/C++.
- No manejar casos por defecto en `switch expressions` que no cubren todas las posibilidades (el compilador lo detectará, pero es buena práctica incluir `default`).
- Anidar excesivamente `if-else` cuando un `switch` o un `Map` de estrategias sería más legible.

## Recursos
- [Baeldung - Java Switch Statement](https://www.baeldung.com/java-switch)
- [Oracle Java Docs - Control Flow Statements](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/flow.html)
- [Baeldung - Java Switch Expressions](https://www.baeldung.com/java-switch-expression)
