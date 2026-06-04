---
title: "Herencia y super"
categoria: Java
subcategoria: POO
nivel: intermedio
fecha: 2026-06-03
tags: [java, poo, herencia, extends, super, overriding, programacion-orientada-objetos]
---

# Herencia y super

## ¿Qué es?

La **herencia** es un mecanismo fundamental de la POO que permite a una clase (subclase o clase hija) adquirir los atributos y métodos de otra clase (superclase o clase padre). En Java se implementa con la palabra clave `extends`. La herencia promueve la reutilización de código y establece relaciones jerárquicas del tipo "es-un" (is-a). Java soporta herencia simple de clases: una clase solo puede extender una única superclase, aunque puede implementar múltiples interfaces.

La palabra clave `super` cumple tres roles principales en la herencia: (1) `super()` invoca al constructor de la clase padre — es obligatorio que la primera línea de cada constructor de la subclase llame a `super()` o `this()`, y si no se especifica, el compilador inserta `super()` implícitamente; (2) `super.metodo()` permite acceder a la versión original de un método sobrescrito en la clase padre; (3) `super.atributo` accede a un campo de la superclase cuando está oculto por un campo del mismo nombre en la subclase.

El **overriding** (sobrescritura) ocurre cuando una subclase define un método con la misma firma (nombre, parámetros y tipo de retorno compatible) que un método de la superclase. La anotación `@Override` indica al compilador que intencionalmente se está sobrescribiendo, y ayuda a detectar errores (por ejemplo, si se escribe mal el nombre). Los métodos `final` o `private` no pueden sobrescribirse. A partir de la subclase, se puede acceder al comportamiento original mediante `super.metodo()`.

## Sintaxis

```java
// Superclase
public class Animal {
    protected String nombre;
    protected int edad;

    public Animal(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    public void hacerSonido() {
        System.out.println("El animal hace un sonido");
    }

    public String getInfo() {
        return nombre + " (" + edad + " años)";
    }
}

// Subclase
public class Perro extends Animal {
    private String raza;

    public Perro(String nombre, int edad, String raza) {
        super(nombre, edad);  // obligatorio: llama al constructor padre
        this.raza = raza;
    }

    @Override
    public void hacerSonido() {
        super.hacerSonido();           // opcional: invoca versión padre
        System.out.println("¡Guau Guau!");
    }

    @Override
    public String getInfo() {
        return super.getInfo() + " - Raza: " + raza;
    }
}
```

## Ejemplo práctico

```java
public class FigurasGeometricas {

    public static class Figura {
        protected String color;

        public Figura(String color) {
            this.color = color;
        }

        public double calcularArea() {
            return 0.0;
        }

        public String describir() {
            return "Figura de color " + color;
        }
    }

    public static class Circulo extends Figura {
        private double radio;

        public Circulo(String color, double radio) {
            super(color);
            this.radio = radio;
        }

        @Override
        public double calcularArea() {
            return Math.PI * radio * radio;
        }

        @Override
        public String describir() {
            return super.describir() + String.format(", radio=%.2f, área=%.2f",
                    radio, calcularArea());
        }
    }

    public static class Rectangulo extends Figura {
        private double ancho, alto;

        public Rectangulo(String color, double ancho, double alto) {
            super(color);
            this.ancho = ancho;
            this.alto = alto;
        }

        @Override
        public double calcularArea() {
            return ancho * alto;
        }

        @Override
        public String describir() {
            return super.describir() + String.format(", ancho=%.2f, alto=%.2f, área=%.2f",
                    ancho, alto, calcularArea());
        }
    }

    public static void main(String[] args) {
        Figura[] figuras = {
            new Circulo("Rojo", 5.0),
            new Rectangulo("Azul", 4.0, 6.0)
        };

        for (Figura f : figuras) {
            System.out.println(f.describir());
        }
    }
}
```

## Errores comunes

- Olvidar que si la superclase no tiene constructor sin argumentos, la subclase está obligada a invocar `super(...)` explícitamente con los parámetros correctos.
- Intentar herencia múltiple de clases (`class A extends B, C`) — esto no compila en Java.
- Usar `super.metodo()` fuera de una relación de herencia o desde contexto estático.
- No declarar el constructor de la superclase como `protected` o `public` cuando se necesita acceder desde subclases en otros paquetes.

## Recursos
- [Baeldung - Java Inheritance Guide](https://www.baeldung.com/java-inheritance)
- [Oracle Java Docs - Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html)
- [Baeldung - Java super Keyword](https://www.baeldung.com/java-super)
