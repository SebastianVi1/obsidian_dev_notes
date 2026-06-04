---
title: "Encapsulamiento y Access Modifiers"
categoria: Java
subcategoria: POO
nivel: basico
fecha: 2026-06-03
tags: [java, poo, encapsulamiento, private, public, protected, default, access-modifiers, getters, setters]
---

# Encapsulamiento y Access Modifiers

## ¿Qué es?

El **encapsulamiento** es uno de los cuatro pilares de la Programación Orientada a Objetos. Consiste en ocultar el estado interno de un objeto y exponer únicamente lo necesario a través de una interfaz controlada. En Java se implementa declarando los atributos como `private` y proporcionando métodos públicos (`getters` y `setters`) para acceder y modificar esos atributos de forma controlada.

Java define cuatro modificadores de acceso que determinan la visibilidad de clases, atributos y métodos:

- **`private`**: Visible solo dentro de la misma clase. Es el nivel más restrictivo y el ideal para atributos.
- **`default`** (package-private): Visible dentro del mismo paquete. Se usa cuando no se especifica ningún modificador. Útil para clases auxiliares internas.
- **`protected`**: Visible dentro del mismo paquete y también en subclases (incluso si están en otros paquetes). Común en herencia.
- **`public`**: Visible desde cualquier parte. Se usa en la API pública de una clase.

Las ventajas del encapsulamiento son múltiples: permite validar datos antes de asignarlos, ocultar la representación interna (puede cambiarse sin afectar a los consumidores), facilita el mantenimiento y la depuración, y protege la integridad del estado del objeto. El principio general es: hacer todo lo más privado posible y solo exponer lo estrictamente necesario.

## Sintaxis

```java
// Clase con diferentes niveles de acceso
public class Empleado {
    private String nombre;       // solo accesible dentro de Empleado
    private double salario;
    int idDepartamento;           // default: accesible en el mismo paquete
    protected String empresa;     // accesible en subclases y mismo paquete
    public static int contador;   // accesible desde cualquier lugar

    // Constructor público
    public Empleado(String nombre, double salario) {
        this.nombre = nombre;
        setSalario(salario);     // usa setter para validar
    }

    // Getter público
    public String getNombre() {
        return nombre;
    }

    // Setter con validación
    public void setSalario(double salario) {
        if (salario < 0) {
            throw new IllegalArgumentException("Salario no puede ser negativo");
        }
        this.salario = salario;
    }

    public double getSalario() {
        return salario;
    }

    // Método package-private
    void metodoInterno() {
        System.out.println("Método visible solo en el paquete");
    }
}

// Clase default (solo visible en el paquete)
class UtilidadPaquete {
    static String formatear(Empleado e) {
        return e.getNombre() + " - " + e.getSalario();
    }
}
```

## Ejemplo práctico

```java
public class SensorTemperatura {
    private double temperatura;
    private double minima;
    private double maxima;
    private int contadorLecturas;

    public SensorTemperatura(double minima, double maxima) {
        this.minima = minima;
        this.maxima = maxima;
        this.temperatura = (minima + maxima) / 2;
    }

    public double getTemperatura() {
        return temperatura;
    }

    public void setTemperatura(double temperatura) {
        if (temperatura < minima || temperatura > maxima) {
            throw new IllegalArgumentException(
                String.format("Temperatura %.1f fuera de rango [%.1f, %.1f]",
                    temperatura, minima, maxima));
        }
        this.temperatura = temperatura;
        this.contadorLecturas++;
    }

    public int getContadorLecturas() {
        return contadorLecturas;
    }

    // Sin setter: contadorLecturas es de solo lectura desde fuera

    public static void main(String[] args) {
        SensorTemperatura sensor = new SensorTemperatura(-20, 60);
        sensor.setTemperatura(22.5);
        System.out.println("Temperatura: " + sensor.getTemperatura());
        System.out.println("Lecturas realizadas: " + sensor.getContadorLecturas());
        // sensor.contadorLecturas = 999; // Error de compilación: private
    }
}
```

## Errores comunes

- Generar getters y setters automáticamente para todos los atributos sin considerar si realmente deben exponerse.
- Exponer referencias mutables directamente desde un getter. Si el atributo es una colección, devolver una copia defensiva o una vista no modificable.
- Usar `protected` en atributos por conveniencia para subclases, rompiendo el encapsulamiento. Es mejor usar `protected` solo en métodos diseñados para herencia.
- Confundir el alcance de `protected`: no es visible en otras clases del mismo paquete que no sean subclases, aunque el paquete sea diferente del que lo define.

## Recursos
- [Baeldung - Java Access Modifiers](https://www.baeldung.com/java-access-modifiers)
- [Oracle Java Docs - Controlling Access to Members](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)
- [Baeldung - Encapsulation in Java](https://www.baeldung.com/java-encapsulation)
