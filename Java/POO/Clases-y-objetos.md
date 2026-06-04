---
title: "Clases y Objetos"
categoria: Java
subcategoria: POO
nivel: basico
fecha: 2026-06-03
tags: [java, poo, clases, objetos, constructores, this, new, programacion-orientada-objetos]
---

# Clases y Objetos

## ¿Qué es?

En Java, una **clase** es un plano o plantilla que define la estructura y el comportamiento de un tipo de dato. Describe qué atributos (campos o variables de instancia) y qué métodos (comportamientos) tendrán los objetos creados a partir de ella. Un **objeto** es una instancia concreta de una clase: ocupa memoria en el heap, posee un estado propio (valores de sus atributos) y puede ejecutar los métodos definidos en la clase.

La palabra clave `new` es el mecanismo para crear objetos en Java. Al invocar `new Clase()`, la JVM reserva memoria en el heap, inicializa los atributos a sus valores por defecto y ejecuta el **constructor** correspondiente. El constructor es un método especial sin tipo de retorno que lleva el mismo nombre de la clase y puede estar sobrecargado para ofrecer diferentes formas de inicialización.

La palabra clave `this` actúa como una referencia al objeto actual dentro de un método o constructor. Es útil para desambiguar entre parámetros y atributos con el mismo nombre (`this.nombre = nombre`), para invocar un constructor desde otro constructor en la misma clase (`this()` — llamado telescoping de constructores) y para pasar la instancia actual como argumento a otros métodos. Sin `this`, los métodos simplemente acceden a los atributos de instancia de forma implícita, pero usar `this` explícito mejora la legibilidad.

## Sintaxis

```java
public class Persona {
    // Atributos (campos)
    private String nombre;
    private int edad;

    // Constructor por defecto
    public Persona() {
        this("Sin nombre", 0);  // llama al constructor principal
    }

    // Constructor parametrizado
    public Persona(String nombre, int edad) {
        this.nombre = nombre;   // this.nombre = atributo, nombre = parámetro
        this.edad = edad;
    }

    // Métodos de comportamiento
    public void saludar() {
        System.out.println("Hola, soy " + this.nombre);
    }

    public void cumplirAnios() {
        this.edad++;
    }
}

// Uso
Persona p1 = new Persona("Ana", 25);
Persona p2 = new Persona();     // "Sin nombre", 0
p1.saludar();
```

## Ejemplo práctico

```java
public class CuentaBancaria {
    private String titular;
    private String numeroCuenta;
    private double saldo;

    public CuentaBancaria(String titular, String numeroCuenta) {
        this.titular = titular;
        this.numeroCuenta = numeroCuenta;
        this.saldo = 0.0;
    }

    public CuentaBancaria(String titular, String numeroCuenta, double saldoInicial) {
        this(titular, numeroCuenta); // reutiliza el otro constructor
        this.saldo = Math.max(saldoInicial, 0);
    }

    public void depositar(double monto) {
        if (monto > 0) this.saldo += monto;
    }

    public boolean retirar(double monto) {
        if (monto > 0 && this.saldo >= monto) {
            this.saldo -= monto;
            return true;
        }
        return false;
    }

    @Override
    public String toString() {
        return String.format("Cuenta[%s] %s - Saldo: $%.2f",
                numeroCuenta, titular, saldo);
    }

    public static void main(String[] args) {
        CuentaBancaria cb = new CuentaBancaria("Carlos", "ES123", 1000);
        cb.depositar(500);
        cb.retirar(200);
        System.out.println(cb);
    }
}
```

## Errores comunes

- Olvidar que Java no tiene destructores como C++. La limpieza la maneja el Garbage Collector cuando un objeto deja de ser referenciado.
- No inicializar campos de referencia (quedan en `null`), provocando `NullPointerException` al intentar usarlos.
- Crear un constructor con tipo de retorno (`public void Persona()`), convirtiéndolo accidentalmente en un método normal.
- Confundir `==` con `.equals()` al comparar objetos. Por defecto `equals()` heredado de `Object` compara referencias.

## Recursos
- [Baeldung - Java Classes and Objects](https://www.baeldung.com/java-classes-objects)
- [Oracle Java Docs - Classes and Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/index.html)
- [Baeldung - Java Constructors](https://www.baeldung.com/java-constructors)
