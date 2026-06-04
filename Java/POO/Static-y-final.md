---
title: "Static y Final"
categoria: Java
subcategoria: POO
nivel: basico
fecha: 2026-06-03
tags: [java, poo, static, final, constantes, campos-estaticos, metodos-estaticos]
---

# Static y Final

## ¿Qué es?

Las palabras clave `static` y `final` son modificadores fundamentales en Java que alteran el comportamiento de campos, métodos y clases. Aunque son conceptos independientes, frecuentemente se combinan para definir constantes a nivel de clase.

El modificador **`static`** indica que un miembro (campo o método) pertenece a la clase en sí, no a instancias individuales. Un campo `static` existe una única vez en memoria, compartido por todas las instancias de la clase. Se accede mediante `NombreClase.campo` en lugar de `objeto.campo`. Los métodos `static` solo pueden acceder directamente a otros miembros `static` de la clase; para usar miembros de instancia necesitan una referencia a un objeto. Los bloques `static { }` son inicializadores estáticos que se ejecutan una sola vez cuando la clase se carga en memoria.

El modificador **`final`** impide modificaciones posteriores y se aplica en tres contextos: (1) en variables, impide reasignación (la variable se vuelve constante); para tipos primitivos el valor no puede cambiar, para referencias no puede apuntar a otro objeto pero el objeto referenciado sí puede mutar; (2) en métodos, impide que las subclases sobrescriban el método; (3) en clases, impide que se pueda extender (heredar). La combinación `static final` es la forma idiomática de definir constantes en Java, por convención en `UPPER_SNAKE_CASE`.

## Sintaxis

```java
public class Configuracion {
    // Constante de clase (static final)
    public static final String NOMBRE_APP = "MiAplicacion";
    public static final int VERSION_MAYOR = 1;
    public static final double PI = 3.14159265359;

    // Campo static (contador compartido)
    private static int instanciasCreadas = 0;

    // Campo final de instancia (inmutable después del constructor)
    private final String id;

    // Bloque static para inicialización compleja
    static {
        System.out.println("Clase Configuracion cargada");
        // instanciasCreadas = cargarDeArchivo();
    }

    public Configuracion(String id) {
        this.id = id;  // campo final puede asignarse en constructor
        instanciasCreadas++;
    }

    // Método static
    public static int getInstanciasCreadas() {
        return instanciasCreadas;
    }

    // Método final (no puede sobrescribirse)
    public final String getId() {
        return id;
    }
}

// Clase final (no puede extenderse)
public final class ConstantesMatematicas {
    public static final double E = 2.71828182846;
    private ConstantesMatematicas() {} // previene instanciación
}
```

## Ejemplo práctico

```java
public class Logger {
    private static Logger instancia; // Singleton con static
    private final String nombre;
    private int mensajesRegistrados = 0;

    private Logger(String nombre) {
        this.nombre = nombre;
    }

    public static Logger getInstancia(String nombre) {
        if (instancia == null) {
            instancia = new Logger(nombre);
        }
        return instancia;
    }

    public static void logEstatico(String mensaje) {
        System.out.println("[LOG] " + mensaje);
    }

    public void log(String mensaje) {
        mensajesRegistrados++;
        System.out.printf("[%s] %s%n", nombre, mensaje);
    }

    public static void main(String[] args) {
        // Constantes
        final double TASA_IMPUESTO = 0.21;
        // TASA_IMPUESTO = 0.22;  // Error: variable final no puede reasignarse

        // Uso de static
        Logger.logEstatico("Iniciando sistema");
        Logger appLogger = Logger.getInstancia("App");
        appLogger.log("Usuario conectado");

        // Math: todos sus métodos son static
        double raiz = Math.sqrt(16);       // 4.0
        int maximo = Math.max(10, 20);     // 20
    }
}
```

## Errores comunes

- Intentar acceder a un campo de instancia desde un método static sin referencia a un objeto. El compilador indicará "non-static variable cannot be referenced from a static context".
- Modificar una referencia `final` que apunta a un objeto mutable (ej. `final List<String> lista = new ArrayList<>()`): la referencia no cambia pero el contenido de la lista sí puede modificarse.
- Abusar de `static` para compartir estado global, lo que dificulta el testing unitario y crea acoplamiento.
- Sobrescribir un método `final`: error de compilación.

## Recursos
- [Baeldung - Java static Keyword](https://www.baeldung.com/java-static)
- [Baeldung - Java final Keyword](https://www.baeldung.com/java-final)
- [Oracle Java Docs - Understanding Class Members](https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html)
