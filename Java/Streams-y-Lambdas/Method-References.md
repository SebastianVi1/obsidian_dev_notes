---
title: "Method References"
categoria: Java
subcategoria: Streams-y-Lambdas
nivel: intermedio
fecha: 2026-06-03
tags: [java, method-references, lambdas, Class-method, sintaxis, programacion-funcional]
---

# Method References

## ¿Qué es?

Los **Method References** (referencias a métodos), introducidos en Java 8, son una sintaxis abreviada para lambdas que simplemente delegan en un método existente. Cuando una lambda no hace más que llamar a un método con los mismos parámetros que recibe, la method reference es más concisa y a menudo más legible. Usan el operador `::` (doble dos puntos).

Existen cuatro tipos de method references: (1) **Referencia a método estático**: `Clase::metodoEstatico`, equivalente a `(args) -> Clase.metodoEstatico(args)`; (2) **Referencia a método de instancia de un objeto específico**: `instancia::metodo`, equivalente a `(args) -> instancia.metodo(args)`; (3) **Referencia a método de instancia de un objeto arbitrario del tipo**: `Clase::metodoInstancia`, equivalente a `(obj, args) -> obj.metodo(args)` — el objeto se convierte en el primer parámetro; (4) **Referencia a constructor**: `Clase::new`, equivalente a `(args) -> new Clase(args)`.

Las method references funcionan siempre que la firma del método referenciado sea compatible con el método abstracto de la functional interface esperada. El compilador infiere automáticamente la correspondencia de parámetros. Son especialmente potentes con la API de Streams porque permiten componer pipelines de transformación muy expresivos: `lista.stream().map(String::toUpperCase).filter(String::isBlank)...`. Aunque las method references son elegantes, no siempre son preferibles: si el método tiene efectos secundarios no obvios, si se necesita lógica adicional, o si la lambda equivalente es más clara por ser autoexplicativa, la lambda puede ser mejor opción.

## Sintaxis

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

// 1. Método estático
Function<String, Integer> parser = Integer::parseInt;
// equivalente a: s -> Integer.parseInt(s)
Integer num = parser.apply("42");

// 2. Método de instancia de objeto específico
String prefijo = "Hola ";
UnaryOperator<String> concatenador = prefijo::concat;
// equivalente a: s -> prefijo.concat(s)
String saludo = concatenador.apply("Mundo"); // "Hola Mundo"

// 3. Método de instancia de objeto arbitrario
Function<String, Integer> longitud = String::length;
// equivalente a: s -> s.length()
Comparator<String> comparador = String::compareToIgnoreCase;
// equivalente a: (a, b) -> a.compareToIgnoreCase(b)

// 4. Constructor
Supplier<List<String>> creadorLista = ArrayList::new;
// equivalente a: () -> new ArrayList<>()
Function<Integer, ArrayList<String>> creadorConCapacidad = ArrayList::new;
// equivalente a: n -> new ArrayList<>(n)

// Uso práctico en Streams
List<String> nombres = List.of("ana", "carlos", "beatriz");
List<String> capitalizados = nombres.stream()
    .map(String::trim)              // método de instancia arbitrario
    .map(PalabrasUtils::capitalizar) // método estático propio
    .sorted(String::compareTo)       // método de instancia arbitrario
    .collect(Collectors.toCollection(ArrayList::new)); // constructor

// BiFunction con referencia a constructor
BiFunction<String, Integer, Usuario> factory = Usuario::new;
Usuario u = factory.apply("Ana", 25);
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class TransformadorDatos {

    // Métodos estáticos de utilidad
    public static String sanitizar(String s) {
        return s == null ? "" : s.strip().toLowerCase();
    }

    public static boolean esValido(String s) {
        return s != null && s.length() >= 3;
    }

    // Método de instancia para referencia de objeto específico
    static class Validador {
        private final int longitudMinima;

        Validador(int longitudMinima) {
            this.longitudMinima = longitudMinima;
        }

        boolean validar(String s) {
            return s != null && s.length() >= longitudMinima;
        }
    }

    public static void main(String[] args) {
        List<String> entradas = Arrays.asList(
            "  Java  ", "Py", null, "  spring  ", "", "  HIBERNATE  "
        );

        // Pipeline con method references
        Validador validador = new Validador(3);

        List<String> procesados = entradas.stream()
            .filter(Objects::nonNull)           // método estático
            .map(TransformadorDatos::sanitizar) // método estático propio
            .filter(validador::validar)          // método de instancia específica
            .map(String::toUpperCase)            // método de instancia arbitrario
            .sorted(Comparator.reverseOrder())   // método estático
            .toList();

        System.out.println("Resultados: " + procesados);

        // Creators con constructores
        Map<String, List<String>> agrupados = procesados.stream()
            .collect(Collectors.toMap(
                s -> s.substring(0, 1),          // lambda necesaria (lógica)
                List::of,                         // constructor: método de fábrica
                (a, b) -> {                       // lambda necesaria (merge lógica)
                    List<String> merged = new ArrayList<>(a);
                    merged.addAll(b);
                    return merged;
                },
                TreeMap::new                     // constructor: implementación específica
            ));
        System.out.println("Agrupados: " + agrupados);

        // Ejemplo: ordenar por longitud con Comparator.comparing + method reference
        List<String> ordenados = procesados.stream()
            .sorted(Comparator.comparing(String::length)) // method reference
            .toList();
        System.out.println("Por longitud: " + ordenados);
    }
}
```

## Errores comunes

- Intentar usar method reference con métodos que lanzan checked exceptions y no coinciden con la functional interface esperada.
- Asumir que `Clase::metodoInstancia` invoca el método sin objeto. Es `(obj, args) -> obj.metodo(args)`, no `() -> new Clase().metodo()`.
- Usar method references cuando la lambda es más clara. Ejemplo: `list.forEach(x -> System.out.println("Valor: " + x))` es más legible que un workaround con method reference.
- Referenciar un método sobrecargado ambiguo: el compilador puede no resolver qué overload usar. En ese caso, usar lambda explícita.
- Olvidar que `this::metodo` y `super::metodo` también son method references válidas dentro de clases.

## Recursos
- [Baeldung - Java Method References](https://www.baeldung.com/java-method-references)
- [Oracle Java Docs - Method References](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)
- [Baeldung - Java 8 Double Colon Operator](https://www.baeldung.com/java-8-double-colon-operator)
