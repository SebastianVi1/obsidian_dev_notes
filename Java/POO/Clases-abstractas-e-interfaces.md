---
title: "Clases Abstractas e Interfaces"
categoria: Java
subcategoria: POO
nivel: intermedio
fecha: 2026-06-03
tags: [java, poo, abstract, interfaces, implements, default-methods, clases-abstractas]
---

# Clases Abstractas e Interfaces

## ¿Qué es?

Las **clases abstractas** y las **interfaces** son los dos mecanismos de Java para definir contratos y abstracciones que otras clases deben implementar. Ambos no pueden instanciarse directamente y establecen qué métodos deben proveer las clases concretas, pero difieren en propósito, flexibilidad y capacidades.

Una **clase abstracta** se declara con `abstract` y puede contener tanto métodos abstractos (sin cuerpo, que las subclases deben implementar) como métodos concretos (con implementación). Permite definir constructores, atributos de instancia y métodos con visibilidad variada. Útil cuando existe una relación "es-un" fuerte entre las clases y se quiere compartir implementación y estado común. Una clase solo puede extender una clase abstracta.

Una **interfaz** se declara con `interface` y (antes de Java 8) solo podía contener métodos abstractos y constantes. Desde Java 8, soporta **default methods** (métodos con implementación por defecto) y **static methods**. Java 9 añadió **private methods** en interfaces. Las interfaces no pueden tener constructores ni atributos de instancia (solo constantes `public static final`). Una clase puede implementar múltiples interfaces, ofreciendo una forma de herencia múltiple de tipo. La elección entre clase abstracta e interfaz depende del diseño: usar interfaces para definir capacidades (comportamiento), clases abstractas para compartir código y estado común.

## Sintaxis

```java
// Clase abstracta
abstract class Animal {
    protected String nombre;

    public Animal(String nombre) {
        this.nombre = nombre;
    }

    public abstract String hacerSonido();  // sin cuerpo, obligatorio para subclases

    public void dormir() {                  // método concreto
        System.out.println(nombre + " está durmiendo");
    }
}

// Interfaz
interface Volador {
    void volar();                           // implícitamente public abstract

    default void aterrizar() {              // default method (Java 8+)
        System.out.println("Aterrizando suavemente...");
    }

    static boolean puedeVolarEnAltura(double altura) { // static method (Java 8+)
        return altura < 10000;
    }
}

// Implementación combinada
class Murcielago extends Animal implements Volador {
    public Murcielago(String nombre) {
        super(nombre);
    }

    @Override
    public String hacerSonido() {
        return "¡Ecolocalización!";
    }

    @Override
    public void volar() {
        System.out.println(nombre + " vuela en la oscuridad");
    }
}
```

## Ejemplo práctico

```java
interface Pago {
    boolean procesar(double monto);
    String obtenerMetodo();

    default void validarMonto(double monto) {
        if (monto <= 0) {
            throw new IllegalArgumentException("Monto debe ser positivo");
        }
    }
}

class PagoTarjeta implements Pago {
    private String numeroTarjeta;

    public PagoTarjeta(String numeroTarjeta) {
        this.numeroTarjeta = numeroTarjeta;
    }

    @Override
    public boolean procesar(double monto) {
        validarMonto(monto);
        System.out.printf("Procesando $%.2f con tarjeta %s%n",
                monto, numeroTarjeta.replaceAll("\\d(?=\\d{4})", "*"));
        return true;
    }

    @Override
    public String obtenerMetodo() {
        return "Tarjeta";
    }
}

abstract class Notificacion {
    protected String destinatario;

    public Notificacion(String destinatario) {
        this.destinatario = destinatario;
    }

    abstract String formatearMensaje();

    public void enviar() {
        System.out.println("Para: " + destinatario);
        System.out.println(formatearMensaje());
    }
}

public class SistemaPagos {
    public static void main(String[] args) {
        Pago pago = new PagoTarjeta("1234567890123456");
        pago.procesar(150.75);
        System.out.println("Método: " + pago.obtenerMetodo());
    }
}
```

## Errores comunes

- Usar una interfaz cuando se necesita compartir estado común entre subclases (atributos). Para eso es mejor clase abstracta.
- Intentar instanciar una clase abstracta o interfaz con `new` — no compila.
- Olvidar implementar todos los métodos abstractos en una subclase concreta, causando error de compilación.
- En interfaces, declarar métodos con modificadores redundantes (`public abstract`), que son implícitos y pueden omitirse.
- Conflicto de default methods: si dos interfaces definen el mismo default method, la clase que las implementa debe sobrescribirlo.

## Recursos
- [Baeldung - Abstract Classes in Java](https://www.baeldung.com/java-abstract-class)
- [Baeldung - Java Interfaces](https://www.baeldung.com/java-interfaces)
- [Oracle Java Docs - Abstract Methods and Classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)
- [Baeldung - Default Methods in Java](https://www.baeldung.com/java-static-default-methods)
