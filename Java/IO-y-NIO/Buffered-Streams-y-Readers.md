---
title: "Buffered Streams y Readers"
categoria: Java
subcategoria: IO-y-NIO
nivel: intermedio
fecha: 2026-06-03
tags: [java, io, nio, bufferedreader, bufferedwriter, buffered-streams, readers]
---

# Buffered Streams y Readers

## ¿Qué es?

Los **Buffered Streams** y **Readers/Writers** son componentes fundamentales de la API de I/O en Java que añaden un buffer en memoria para mejorar drásticamente el rendimiento de las operaciones de lectura y escritura. Sin buffering, cada llamada a `read()` o `write()` accede directamente al sistema operativo o al disco, lo cual es extremadamente ineficiente para operaciones frecuentes de pocos bytes.

La API de I/O de Java se divide en dos grandes familias: streams de bytes (para datos binarios) y readers/writers (para caracteres/texto con codificación). Las versiones bufferizadas principales son: **`BufferedInputStream`** y **`BufferedOutputStream`** (envuelven `InputStream`/`OutputStream`, leen/escriben bloques de bytes en un buffer interno, reduciendo llamadas al sistema); **`BufferedReader`** y **`BufferedWriter`** (envuelven `Reader`/`Writer`, añadiendo buffering específico para texto y el método práctico `readLine()`).

`BufferedReader` es especialmente útil por su método `readLine()`, que lee una línea completa de texto (hasta encontrar `\n`, `\r` o `\r\n`), retornando `null` al final del stream. `BufferedWriter` ofrece `newLine()` para escribir un separador de línea independiente de la plataforma. Con NIO.2, `Files.newBufferedReader(path)` y `Files.newBufferedWriter(path)` crean estas clases bufferizadas directamente desde un `Path`, con soporte para especificar el charset (por defecto UTF-8). Para archivos grandes, el buffering es esencial: por ejemplo, copiar un archivo byte a byte con `FileInputStream.read()` puede ser 1000x más lento que con buffers. Para operaciones masivas de texto, `Files.readAllLines()` carga todo en memoria (cómodo pero no apto para archivos enormes), mientras que `Files.lines()` con `BufferedReader` procesa línea por línea de forma eficiente.

## Sintaxis

```java
import java.io.*;
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

// BufferedReader desde Path (NIO.2, Java 8+)
Path ruta = Path.of("entrada.txt");
BufferedReader br = Files.newBufferedReader(ruta, StandardCharsets.UTF_8);
String linea;
while ((linea = br.readLine()) != null) {
    System.out.println(linea);
}
br.close();

// BufferedReader desde FileReader (IO clásico)
BufferedReader br2 = new BufferedReader(new FileReader("entrada.txt"));

// BufferedWriter desde Path
BufferedWriter bw = Files.newBufferedWriter(Path.of("salida.txt"), StandardCharsets.UTF_8);
bw.write("Primera línea");
bw.newLine();
bw.write("Segunda línea");
bw.close();

// BufferedInputStream para binarios
try (BufferedInputStream bis = new BufferedInputStream(
        new FileInputStream("imagen.png"))) {
    byte[] buffer = new byte[4096];
    int bytesLeidos;
    while ((bytesLeidos = bis.read(buffer)) != -1) {
        // procesar buffer[0..bytesLeidos-1]
    }
}

// BufferedOutputStream para escritura binaria eficiente
try (BufferedOutputStream bos = new BufferedOutputStream(
        new FileOutputStream("copia.png"))) {
    bos.write(datos);
    bos.flush(); // forzar escritura del buffer
}

// Try-with-resources (cierre automático, recomendado)
try (BufferedReader reader = Files.newBufferedReader(Path.of("datos.txt"));
     BufferedWriter writer = Files.newBufferedWriter(Path.of("resultado.txt"))) {
    String linea;
    while ((linea = reader.readLine()) != null) {
        writer.write(linea.toUpperCase());
        writer.newLine();
    }
} // cierre automático: writer.close() luego reader.close()
```

## Ejemplo práctico

```java
import java.io.*;
import java.nio.file.*;
import java.util.*;
import java.util.stream.*;

public class ProcesadorArchivos {

    public static long contarPalabras(Path archivo) throws IOException {
        long totalPalabras = 0;
        try (BufferedReader reader = Files.newBufferedReader(archivo)) {
            String linea;
            while ((linea = reader.readLine()) != null) {
                if (!linea.isBlank()) {
                    totalPalabras += linea.strip().split("\\s+").length;
                }
            }
        }
        return totalPalabras;
    }

    public static Map<String, Integer> frecuenciaPalabras(Path archivo) throws IOException {
        Map<String, Integer> frecuencia = new HashMap<>();
        try (BufferedReader reader = Files.newBufferedReader(archivo)) {
            String linea;
            while ((linea = reader.readLine()) != null) {
                for (String palabra : linea.toLowerCase().split("\\W+")) {
                    if (!palabra.isEmpty() && palabra.length() > 2) {
                        frecuencia.merge(palabra, 1, Integer::sum);
                    }
                }
            }
        }
        return frecuencia;
    }

    public static void filtrarLineas(Path origen, Path destino, String filtro)
            throws IOException {
        int lineasFiltradas = 0;
        try (BufferedReader reader = Files.newBufferedReader(origen);
             BufferedWriter writer = Files.newBufferedWriter(destino)) {
            String linea;
            while ((linea = reader.readLine()) != null) {
                if (linea.toLowerCase().contains(filtro.toLowerCase())) {
                    writer.write(linea);
                    writer.newLine();
                    lineasFiltradas++;
                }
            }
        }
        System.out.printf("Filtradas %d líneas con '%s'%n", lineasFiltradas, filtro);
    }

    public static void main(String[] args) throws IOException {
        Path archivo = Path.of("poema.txt");

        // Escribir archivo de ejemplo
        String poema = """
                En un lugar de la Mancha
                de cuyo nombre no quiero acordarme
                no ha mucho tiempo que vivía
                un hidalgo de los de lanza en astillero
                adarga antigua rocín flaco
                y galgo corredor""";
        Files.writeString(archivo, poema);

        long total = contarPalabras(archivo);
        System.out.println("Total palabras: " + total);

        Map<String, Integer> frec = frecuenciaPalabras(archivo);
        frec.entrySet().stream()
            .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
            .limit(5)
            .forEach(e -> System.out.printf("  %s: %d%n", e.getKey(), e.getValue()));

        filtrarLineas(archivo, Path.of("filtrado.txt"), "la");
    }
}
```

## Errores comunes

- No cerrar los recursos (Readers/Writers/Streams), causando fugas de memoria y file handles. Usar **try-with-resources** siempre.
- No especificar charset al leer/escribir texto. `FileReader` usa el charset por defecto del sistema, que puede variar. Usar `Files.newBufferedReader(path, charset)` para ser explícito.
- Usar `read()` byte a byte sin buffering. Envolver siempre con `BufferedInputStream`/`BufferedReader` para cualquier operación de más de unos pocos bytes.
- Olvidar llamar a `flush()` o `close()` al escribir con buffers: los datos pueden quedar en el buffer sin escribirse al archivo.
- Asumir que `readLine()` incluye el carácter de nueva línea. No lo incluye. Usar `newLine()` para escribir el separador.

## Recursos
- [Baeldung - Java BufferedReader Guide](https://www.baeldung.com/java-buffered-reader)
- [Baeldung - Java BufferedWriter Guide](https://www.baeldung.com/java-io-write-to-file)
- [Oracle Java Docs - Character and Byte Streams](https://docs.oracle.com/javase/tutorial/essential/io/streams.html)
