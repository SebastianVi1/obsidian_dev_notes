---
title: "String y StringBuilder"
categoria: Java
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [java, string, stringbuilder, string-pool, inmutable, metodos, fundamentos]
---

# String y StringBuilder

## ¿Qué es?

`String` es la clase que representa cadenas de caracteres en Java. A diferencia de los tipos primitivos, `String` es un objeto inmutable: una vez creado, su valor no puede modificarse. Cualquier operación que parezca modificar un `String` (como `toUpperCase()` o `concat()`) en realidad crea y devuelve un nuevo objeto `String`, dejando el original intacto. Esta inmutabilidad ofrece seguridad en hilos, permite el caching del hash code y habilita el String Pool.

El **String Pool** (o String Intern Pool) es un área especial en el heap donde Java almacena literales de cadena. Cuando se crea un `String` usando comillas dobles (`String s = "hola";`), la JVM busca en el pool si ya existe una cadena idéntica. Si existe, reutiliza la referencia en lugar de crear un nuevo objeto. Esto ahorra memoria pero solo aplica a literales; los `String` creados con `new String()` van al heap normal. Se puede forzar la inclusión en el pool con el método `intern()`.

Cuando se necesita concatenar muchas cadenas, usar `+` repetidamente es ineficiente porque cada concatenación crea un nuevo objeto. Para estos casos se usa **StringBuilder** (no sincronizado, más rápido) o **StringBuffer** (sincronizado, thread-safe). Ambas clases proporcionan un buffer mutable con métodos como `append()`, `insert()`, `delete()` y `reverse()`. Desde Java 5, el compilador optimiza las concatenaciones simples con `+` transformándolas internamente a `StringBuilder`, pero en bucles la optimización no aplica.

## Sintaxis

```java
// Creación de Strings
String a = "Hola";               // desde String Pool
String b = new String("Hola");   // nuevo objeto en heap
String c = a + " Mundo";         // concatenación

// Principales métodos
String texto = "  Java es Genial  ";
texto.trim();                    // elimina espacios extremos
texto.toUpperCase();             // JAVA ES GENIAL
texto.toLowerCase();             // java es genial
texto.length();                  // 20 (incluye espacios)
texto.charAt(1);                 // ' '
texto.substring(2, 6);           // "Java"
texto.contains("Genial");        // true
texto.replace("Genial", "Poderoso");
texto.split(" ");                // ["", "", "Java", "es", "Genial", "", ""]
String.join("-", "A", "B", "C"); // "A-B-C"
texto.isBlank();                 // false (hay contenido no blanco)
texto.indent(2);                 // añade 2 espacios al inicio

// StringBuilder
StringBuilder sb = new StringBuilder("Hola");
sb.append(" Mundo");
sb.insert(0, "¡");
sb.delete(5, 11);
sb.reverse();
String resultado = sb.toString();
```

## Ejemplo práctico

```java
public class ProcesadorTexto {
    public static void main(String[] args) {
        // Construcción eficiente con StringBuilder
        String[] palabras = {"Java", "es", "un", "lenguaje", "versátil"};
        StringBuilder sb = new StringBuilder();
        for (String p : palabras) {
            sb.append(p).append(" ");
        }
        String frase = sb.toString().trim();
        System.out.println(frase);

        // String Pool: literal vs new
        String s1 = "Hola";
        String s2 = "Hola";
        String s3 = new String("Hola");
        System.out.println(s1 == s2);       // true (misma referencia en pool)
        System.out.println(s1 == s3);       // false (diferente objeto)
        System.out.println(s1.equals(s3));  // true (mismo contenido)

        // Procesamiento con métodos String
        String csv = "Ana,25,Madrid;Luis,30,Barcelona;Marta,28,Sevilla";
        for (String registro : csv.split(";")) {
            String[] campos = registro.split(",");
            System.out.printf("Nombre: %s, Edad: %s, Ciudad: %s%n",
                    campos[0], campos[1], campos[2]);
        }
    }
}
```

## Errores comunes

- Usar `==` para comparar contenido de Strings en lugar de `.equals()` o `.equalsIgnoreCase()`.
- Concatenar en bucle con `+`: cada iteración crea un nuevo `StringBuilder` interno. Usar un único `StringBuilder` fuera del bucle.
- Olvidar que `String` es inmutable y esperar que métodos como `trim()` modifiquen el original. Siempre asignar el resultado: `s = s.trim();`.
- Asumir que `substring()` en Java 6 o anterior no retiene la referencia al array original (memory leak). Resuelto desde Java 7.
- Usar `StringBuffer` en código single-thread cuando `StringBuilder` es suficiente y más rápido.

## Recursos
- [Baeldung - Java String Guide](https://www.baeldung.com/java-string)
- [Oracle Java Docs - Strings](https://docs.oracle.com/javase/tutorial/java/data/strings.html)
- [Baeldung - String Pool](https://www.baeldung.com/java-string-pool)
- [Baeldung - StringBuilder vs StringBuffer](https://www.baeldung.com/java-string-builder-string-buffer)
