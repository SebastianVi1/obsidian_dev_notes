---
title: "Try-catch-finally y Try-with-resources"
categoria: Java
subcategoria: Excepciones
nivel: basico
fecha: 2026-06-03
tags: [java, excepciones, try-catch, finally, try-with-resources, autoclosable, suppressed]
---

# Try-catch-finally y Try-with-resources

## ¿Qué es?

El bloque `try-catch` es el mecanismo fundamental de Java para manejar excepciones. El código que puede fallar se coloca en el bloque `try`, y cada bloque `catch` captura un tipo específico de excepción y ejecuta código de recuperación. Si ningún `catch` coincide con la excepción lanzada, esta se propaga hacia arriba en la pila de llamadas.

El bloque `finally` es opcional y se ejecuta siempre, independientemente de si se lanzó una excepción o no, o si se ejecutó un `return` dentro del `try`. Su propósito principal es liberar recursos (cerrar archivos, conexiones, etc.). Sin embargo, el manejo manual de recursos en `finally` es propenso a errores: si tanto el `try` como el `finally` lanzan excepciones, la segunda (del cierre) puede "pisotear" a la primera (la real), perdiendo información valiosa. Esto se conoce como **suppressed exceptions**.

El **try-with-resources**, introducido en Java 7, resuelve este problema. Permite declarar recursos que implementan `AutoCloseable` directamente en la declaración del `try`. El compilador genera automáticamente el código de cierre, manejando correctamente las suppressed exceptions (disponibles mediante `getSuppressed()`). Los recursos se cierran en orden inverso al de declaración. Java 9 simplificó aún más la sintaxis permitiendo usar variables efectivamente finales declaradas fuera del `try`.

## Sintaxis

```java
// try-catch básico
try {
    int resultado = 10 / 0;
} catch (ArithmeticException e) {
    System.err.println("Error: división por cero");
}

// try-catch con múltiples catch y finally
try {
    String texto = Files.readString(Path.of("archivo.txt"));
    int numero = Integer.parseInt(texto);
} catch (IOException e) {
    System.err.println("Error de lectura: " + e.getMessage());
} catch (NumberFormatException e) {
    System.err.println("Formato inválido: " + e.getMessage());
} finally {
    System.out.println("Este bloque siempre se ejecuta");
}

// Multicatch (Java 7+)
try {
    // ...
} catch (IOException | SQLException e) {
    System.err.println("Error de E/S: " + e.getMessage());
}

// Try-with-resources (Java 7+)
try (BufferedReader br = Files.newBufferedReader(Path.of("datos.txt"));
     BufferedWriter bw = Files.newBufferedWriter(Path.of("salida.txt"))) {
    String linea;
    while ((linea = br.readLine()) != null) {
        bw.write(linea.toUpperCase());
        bw.newLine();
    }
} // cierre automático: bw.close() luego br.close()

// Java 9+: variable efectivamente final fuera del try
BufferedReader reader = Files.newBufferedReader(Path.of("datos.txt"));
try (reader) {  // reader se cierra automáticamente
    String linea = reader.readLine();
}
```

## Ejemplo práctico

```java
import java.io.*;
import java.nio.file.*;
import java.sql.*;

public class GestorRecursos implements AutoCloseable {
    private String nombre;

    public GestorRecursos(String nombre) {
        this.nombre = nombre;
        System.out.println("Abierto: " + nombre);
    }

    public void operar() throws Exception {
        System.out.println("Operando con " + nombre);
        if (Math.random() > 0.5) throw new Exception("Fallo en " + nombre);
    }

    @Override
    public void close() {
        System.out.println("Cerrado: " + nombre);
    }

    public static void main(String[] args) {
        // Try-with-resources anidado: orden de cierre revertido
        try (var r1 = new GestorRecursos("Recurso1");
             var r2 = new GestorRecursos("Recurso2");
             var r3 = new GestorRecursos("Recurso3")) {

            r1.operar();
            r2.operar();
            // Si r2 falla, r3 y r1 se cierran automáticamente
            // Las excepciones de cierre quedan como suppressed

        } catch (Exception e) {
            System.err.println("Error principal: " + e.getMessage());
            // Inspeccionar excepciones suprimidas
            for (Throwable suprimida : e.getSuppressed()) {
                System.err.println("  Suprimida: " + suprimida.getMessage());
            }
        }

        // Comparación: finally manual (propenso a errores)
        BufferedReader br = null;
        try {
            br = Files.newBufferedReader(Path.of("test.txt"));
            System.out.println(br.readLine());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (br != null) {
                try {
                    br.close();
                } catch (IOException e) {
                    // Si close falla, la excepción original podría perderse
                    e.printStackTrace();
                }
            }
        }
    }
}
```

## Errores comunes

- No usar try-with-resources con recursos `AutoCloseable` y cerrarlos manualmente en `finally`. Además de verboso, las suppressed exceptions no se manejan correctamente.
- Capturar `Throwable` en `catch` y re-lanzar en `finally` sin preservar la causa original.
- Poner `return` dentro de un bloque `finally`: aunque es válido, sobrescribe cualquier valor de retorno del `try` o `catch`, y suprime excepciones.
- Olvidar que `try-with-resources` solo acepta recursos que implementen `AutoCloseable`.

## Recursos
- [Baeldung - Java Try-with-resources](https://www.baeldung.com/java-try-with-resources)
- [Oracle Java Docs - The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- [Baeldung - Suppressed Exceptions](https://www.baeldung.com/java-suppressed-exceptions)
