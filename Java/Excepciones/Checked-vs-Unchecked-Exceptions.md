---
title: "Checked vs Unchecked Exceptions"
categoria: Java
subcategoria: Excepciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, excepciones, checked, unchecked, error, runtimeexception, exception]
---

# Checked vs Unchecked Exceptions

## ¿Qué es?

En Java, las excepciones se dividen en dos grandes categorías según cómo las trata el compilador: **checked exceptions** (verificadas) y **unchecked exceptions** (no verificadas). Esta distinción es una decisión de diseño del lenguaje para forzar al programador a manejar ciertos errores previsibles mientras permite que otros errores de programación se propaguen libremente.

Las **checked exceptions** son aquellas que el compilador obliga a manejar. Si un método puede lanzar una checked exception, debe declararlo con `throws` en su firma, y el código que lo invoca debe capturarla con `try-catch` o propagarla declarándola también. Heredan de `Exception` (pero no de `RuntimeException`). Ejemplos: `IOException`, `SQLException`, `ParseException`. La filosofía es que representan condiciones excepcionales pero previsibles (archivo no encontrado, error de red), donde el programa puede —y debe— recuperarse.

Las **unchecked exceptions** no requieren declaración ni manejo obligatorio. Incluyen dos subcategorías: `RuntimeException` (errores de programación como `NullPointerException`, `IllegalArgumentException`, `IndexOutOfBoundsException`) y `Error` (fallos graves de la JVM como `OutOfMemoryError`, `StackOverflowError`). Las `RuntimeException` generalmente indican bugs en el código que deberían corregirse, no manejarse en runtime. Los `Error` son irrecuperables y no deben capturarse normalmente.

## Sintaxis

```java
// Checked exception
public void leerArchivo(String ruta) throws IOException {
    Files.readString(Path.of(ruta)); // puede lanzar IOException
}

// Método que maneja la checked exception
public String leerArchivoSeguro(String ruta) {
    try {
        return Files.readString(Path.of(ruta));
    } catch (IOException e) {
        System.err.println("Error al leer archivo: " + e.getMessage());
        return "";
    }
}

// Unchecked exception (no requiere throws)
public int dividir(int a, int b) {
    if (b == 0) {
        throw new IllegalArgumentException("Divisor no puede ser cero");
    }
    return a / b;
    // ArithmeticException sería RuntimeException también
}

// Error (no se debería capturar normalmente)
// OutOfMemoryError, StackOverflowError, etc.
```

## Ejemplo práctico

```java
import java.io.*;
import java.sql.*;

public class EjemploExcepciones {
    // Checked: debe declarar throws o manejar con try-catch
    public static Connection conectarBaseDatos(String url) throws SQLException {
        return DriverManager.getConnection(url);
    }

    // Método que propaga la excepción (throws)
    public static void procesarDatos(String archivo) throws IOException, SQLException {
        String contenido = Files.readString(Path.of(archivo)); // checked
        Connection conn = conectarBaseDatos("jdbc:h2:~/test"); // checked
        // ...
    }

    // Método que maneja las excepciones
    public static void ejecutar() {
        try {
            procesarDatos("datos.txt");
        } catch (IOException e) {
            System.err.println("Error de archivo: " + e.getMessage());
            // Plan B: usar archivo por defecto
        } catch (SQLException e) {
            System.err.println("Error de base de datos: " + e.getMessage());
            // Plan B: usar caché local
        }
    }

    // Unchecked: no necesita throws
    public static String obtenerInicial(String nombre) {
        if (nombre == null || nombre.isEmpty()) {
            throw new IllegalArgumentException("Nombre no puede ser vacío");
        }
        return nombre.substring(0, 1).toUpperCase();
    }

    public static void main(String[] args) {
        // Unchecked: se puede capturar, pero lo ideal es prevenir
        try {
            String inicial = obtenerInicial(null);
        } catch (IllegalArgumentException e) {
            System.out.println("Debe proporcionar un nombre válido");
        }
    }
}
```

## Errores comunes

- Capturar `Exception` genérica o `Throwable` y tragarla con un `catch` vacío. Esto oculta errores incluyendo `RuntimeException`s que deberían arreglarse.
- Declarar `throws Exception` en lugar de excepciones específicas, forzando a los callers a manejar excepciones demasiado genéricas.
- Lanzar checked exceptions para errores de programación (violación de precondiciones). En esos casos, usar unchecked (`IllegalArgumentException`, `IllegalStateException`).
- Capturar `Error`: casi nunca es apropiado porque indica problemas irrecuperables de la JVM.

## Recursos
- [Baeldung - Java Checked vs Unchecked Exceptions](https://www.baeldung.com/java-checked-unchecked-exceptions)
- [Oracle Java Docs - Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
- [Baeldung - Java Exception Handling Best Practices](https://www.baeldung.com/java-exceptions)
