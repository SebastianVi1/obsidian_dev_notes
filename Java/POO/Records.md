---
title: "Records"
categoria: Java
subcategoria: POO
nivel: intermedio
fecha: 2026-06-03
tags: [java, poo, records, java14, inmutabilidad, data-classes, record-classes]
---

# Records

## ¿Qué es?

Los **Records**, introducidos como preview en Java 14 (JDK 14) y estabilizados en Java 16, son un tipo especial de clase diseñado para modelar datos inmutables de forma concisa. Un record es una clase `final` (no puede extenderse) cuyos campos son `private final` por defecto y que genera automáticamente: constructor canónico (con todos los campos), getters (con el nombre del campo sin prefijo `get`), `equals()`, `hashCode()` y `toString()`.

La sintaxis de un record es mínima: `public record Persona(String nombre, int edad) {}`. Esta sola línea equivale a decenas de líneas de una clase tradicional con todos los métodos boilerplate. Los records son ideales para DTOs (Data Transfer Objects), value objects, claves compuestas, tuplas y cualquier estructura que represente un valor inmutable. Reducen drásticamente el código repetitivo y eliminan errores comunes en la implementación manual de `equals`/`hashCode`.

Aunque los records son principalmente contenedores de datos, admiten personalización: se puede definir un constructor compacto (sin parámetros, donde `this` está implícito) para validaciones, añadir métodos de instancia, campos `static` y métodos `static`, e implementar interfaces. Lo que NO se puede hacer: heredar de otra clase (ya extienden implícitamente `java.lang.Record`), declarar campos de instancia adicionales no listados en el encabezado, o hacer setters (los campos son `final`).

## Sintaxis

```java
// Definición básica
public record Punto(int x, int y) { }

// Con validación en constructor compacto
public record Persona(String nombre, int edad) {
    public Persona {  // constructor compacto (sin parámetros)
        if (edad < 0) {
            throw new IllegalArgumentException("Edad no puede ser negativa");
        }
        if (nombre == null || nombre.isBlank()) {
            throw new IllegalArgumentException("Nombre requerido");
        }
    }

    // Método adicional
    public boolean esMayorDeEdad() {
        return edad >= 18;
    }

    // Campo static permitido
    public static final String ESPECIE = "Humano";
}

// Implementando interfaz
public record Producto(String nombre, double precio) implements Comparable<Producto> {
    @Override
    public int compareTo(Producto otro) {
        return Double.compare(this.precio, otro.precio);
    }
}

// Uso
Persona p = new Persona("Ana", 25);
System.out.println(p.nombre());  // getter: nombre() sin "get"
System.out.println(p.edad());    // 25
System.out.println(p);           // Persona[nombre=Ana, edad=25]
```

## Ejemplo práctico

```java
import java.util.*;
import java.util.stream.Collectors;

public record Direccion(String calle, String ciudad, String codigoPostal) {
    public Direccion {
        Objects.requireNonNull(calle, "Calle no puede ser null");
        Objects.requireNonNull(ciudad, "Ciudad no puede ser null");
    }

    public String formatoCompleto() {
        return String.format("%s, %s (%s)", calle, ciudad, codigoPostal);
    }
}

public record EmpleadoRecord(String nombre, String departamento, double salario) {
    // Constructor adicional con salario por defecto
    public EmpleadoRecord(String nombre, String departamento) {
        this(nombre, departamento, 30000.0);
    }
}

public class NominaService {
    public static void main(String[] args) {
        List<EmpleadoRecord> empleados = List.of(
            new EmpleadoRecord("Ana", "TI", 45000),
            new EmpleadoRecord("Carlos", "RRHH", 38000),
            new EmpleadoRecord("Beatriz", "TI", 52000)
        );

        // Filtrar con streams
        double salarioPromedioTI = empleados.stream()
                .filter(e -> e.departamento().equals("TI"))
                .mapToDouble(EmpleadoRecord::salario)
                .average()
                .orElse(0);
        System.out.printf("Salario promedio TI: $%.2f%n", salarioPromedioTI);

        // Agrupar por departamento
        Map<String, List<EmpleadoRecord>> porDepto = empleados.stream()
                .collect(Collectors.groupingBy(EmpleadoRecord::departamento));
        porDepto.forEach((depto, lista) -> {
            System.out.println(depto + ": " + lista.size() + " empleados");
        });
    }
}
```

## Errores comunes

- Intentar extender un record manualmente: `class A extends MiRecord {}` no compila porque los records son `final` implícitamente.
- Declarar campos de instancia adicionales en el cuerpo del record. Todos los campos deben estar en el encabezado.
- Esperar que los getters de un record usen el prefijo `get` (como `getNombre()`). En records, el getter es simplemente `nombre()`.
- Usar records para entidades JPA/Hibernate que requieren setters y mutabilidad. Los records no son compatibles con ORMs tradicionales.
- Crear records con colecciones mutables como campos. Aunque el record es inmutable, la colección contenida puede modificarse externamente. Hacer copias defensivas en el constructor.

## Recursos
- [Baeldung - Java Record Classes](https://www.baeldung.com/java-record-keyword)
- [Oracle Java Docs - Record Classes](https://docs.oracle.com/en/java/javase/16/language/records.html)
- [Baeldung - Java Records vs Lombok](https://www.baeldung.com/java-records-vs-lombok)
