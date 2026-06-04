---
title: "File I/O Básico: Files y Path"
categoria: Java
subcategoria: IO-y-NIO
nivel: intermedio
fecha: 2026-06-03
tags: [java, io, nio, files, path, readstring, write, path-of]
---

# File I/O Básico: Files y Path

## ¿Qué es?

El paquete `java.nio.file`, introducido en Java 7 (NIO.2), modernizó completamente la API de entrada/salida de archivos en Java. Las clases centrales son **`Path`** y **`Files`**. `Path` reemplaza a `java.io.File` ofreciendo una representación más robusta de rutas en el sistema de archivos, con soporte nativo para enlaces simbólicos y operaciones específicas de cada sistema operativo. `Files` es una clase de utilidad con métodos estáticos para leer, escribir, copiar, mover, eliminar archivos y consultar metadatos.

La obtención de un `Path` se hace mediante `Path.of()` (Java 11+) o `Paths.get()` (Java 7+). `Path` es inmutable y proporciona métodos para manipular rutas: `resolve()` une rutas, `relativize()` obtiene la ruta relativa, `getParent()`, `getFileName()`, `normalize()` elimina redundancias como `.` y `..`. `Path` implementa `Iterable<Path>` para recorrer segmentos de la ruta.

La clase `Files` ofrece métodos modernos que simplifican drásticamente las operaciones de E/S: `readString(path)` y `writeString(path, content)` (Java 11+) leen y escriben archivos de texto completos; `readAllLines(path)` devuelve una `List<String>`; `lines(path)` devuelve un `Stream<String>` para procesamiento línea por línea; `newBufferedReader(path)` y `newBufferedWriter(path)` para acceso bufferizado; `copy()`, `move()`, `delete()` y `deleteIfExists()` para gestión de archivos; `createDirectory()` y `createDirectories()` (crea directorios intermedios); `walk()` y `list()` para recorrer árboles de directorios; `exists()`, `isDirectory()`, `isRegularFile()`, `size()` para consultas de metadatos. Todas estas operaciones lanzan `IOException` (checked) y deben manejarse adecuadamente.

## Sintaxis

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.*;
import java.util.stream.*;

// Creación de Path
Path ruta = Path.of("datos", "archivo.txt");
Path absoluta = Path.of(System.getProperty("user.home"), "documentos");
Path actual = Path.of(""); // directorio actual

// Manipulación de rutas
Path padre = ruta.getParent();        // datos
Path nombre = ruta.getFileName();     // archivo.txt
Path resuelta = ruta.resolve("sub");  // datos/archivo.txt/sub
Path normalizada = ruta.normalize();  // elimina . y ..

// Lectura de archivos
String contenido = Files.readString(ruta);                     // Java 11+
List<String> lineas = Files.readAllLines(ruta);                // Java 8+
Stream<String> streamLineas = Files.lines(ruta);               // procesar con Stream

// Escritura de archivos
Files.writeString(ruta, "Hola Mundo");                         // Java 11+
Files.write(ruta, List.of("linea1", "linea2"));               // Java 8+

// Verificación y metadatos
boolean existe = Files.exists(ruta);
boolean esDirectorio = Files.isDirectory(ruta);
long tamanio = Files.size(ruta);

// Creación y eliminación
Files.createDirectories(Path.of("carpeta", "subcarpeta"));
Files.deleteIfExists(ruta);                                   // no lanza si no existe

// Copiar y mover
Files.copy(origen, destino, StandardCopyOption.REPLACE_EXISTING);
Files.move(origen, destino, StandardCopyOption.ATOMIC_MOVE);

// Recorrer directorios
try (Stream<Path> walk = Files.walk(Path.of("src"))) {
    walk.filter(Files::isRegularFile)
        .forEach(System.out::println);
}
```

## Ejemplo práctico

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.*;
import java.util.stream.*;

public class GestorArchivos {
    private static final Path DIR_BASE = Path.of("temp", "java-demo");

    public static void main(String[] args) throws IOException {
        // Crear estructura de directorios
        Files.createDirectories(DIR_BASE.resolve("entrada"));
        Files.createDirectories(DIR_BASE.resolve("salida"));
        Files.createDirectories(DIR_BASE.resolve("backup"));

        // Escribir varios archivos de datos
        List<String> lineas = List.of(
            "id,nombre,edad",
            "1,Ana,25",
            "2,Carlos,30",
            "3,Beatriz,28"
        );
        Path archivoCSV = DIR_BASE.resolve("entrada").resolve("usuarios.csv");
        Files.write(archivoCSV, lineas);

        // Leer y procesar con Stream
        System.out.println("=== Procesando archivo con Stream ===");
        try (Stream<String> stream = Files.lines(archivoCSV)) {
            stream.skip(1)  // saltar cabecera
                .map(linea -> linea.split(","))
                .filter(datos -> Integer.parseInt(datos[2]) > 25)
                .forEach(datos ->
                    System.out.printf("Nombre: %s, Edad: %s%n", datos[1], datos[2]));
        }

        // Copia de seguridad
        Path backup = DIR_BASE.resolve("backup").resolve("usuarios_backup.csv");
        Files.copy(archivoCSV, backup, StandardCopyOption.REPLACE_EXISTING);

        // Leer archivo completo con readString
        String contenido = Files.readString(backup);
        System.out.println("\n=== Contenido del backup ===");
        System.out.println(contenido);

        // Listar todos los archivos en el árbol de directorios
        System.out.println("\n=== Estructura de archivos ===");
        try (Stream<Path> tree = Files.walk(DIR_BASE)) {
            tree.forEach(p -> {
                String tipo = Files.isDirectory(p) ? "[DIR]" : "[FILE]";
                System.out.printf("%s %s%n", tipo, DIR_BASE.relativize(p));
            });
        }

        // Escribir resultado de procesamiento
        Path resumen = DIR_BASE.resolve("salida").resolve("resumen.txt");
        Files.writeString(resumen,
            "Procesamiento completado. Archivos: " + Files.list(DIR_BASE).count());
        System.out.println("\nResumen guardado en: " + resumen);
    }
}
```

## Errores comunes

- Usar `File.separator` o concatenar strings manualmente en lugar de `Path.resolve()` o `Path.of()` con múltiples argumentos, lo cual es propenso a errores entre sistemas operativos.
- Olvidar manejar `IOException`: casi todos los métodos de `Files` la declaran. Usar try-with-resources para streams y manejar o propagar la excepción.
- Asumir que `Files.delete()` no lanza excepción si el archivo no existe. Lanza `NoSuchFileException`. Usar `Files.deleteIfExists()`.
- Usar `Files.list()` o `Files.walk()` sin cerrar el `Stream<Path>` resultante. Siempre usar try-with-resources.
- Usar `File` (java.io) en código nuevo. `Path` y `Files` son las APIs modernas preferidas desde Java 7.

## Recursos
- [Baeldung - Java NIO.2 Path](https://www.baeldung.com/java-nio-2-path)
- [Baeldung - Java Files Guide](https://www.baeldung.com/java-nio-2-file-api)
- [Oracle Java Docs - File I/O (NIO.2)](https://docs.oracle.com/javase/tutorial/essential/io/fileio.html)
