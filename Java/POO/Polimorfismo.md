---
title: "Polimorfismo"
categoria: Java
subcategoria: POO
nivel: intermedio
fecha: 2026-06-03
tags: [java, poo, polimorfismo, upcasting, dynamic-method-dispatch, overriding, programacion-orientada-objetos]
---

# Polimorfismo

## ¿Qué es?

El **polimorfismo** (del griego "muchas formas") es la capacidad de una referencia de un tipo padre de comportarse como cualquiera de sus subtipos. En Java, el polimorfismo se manifiesta principalmente a través del **dynamic method dispatch** (despacho dinámico de métodos): cuando se invoca un método sobrescrito mediante una referencia de la superclase, la JVM determina en tiempo de ejecución qué versión del método ejecutar basándose en el tipo real del objeto, no en el tipo de la referencia.

El **upcasting** es la conversión implícita de una referencia de subclase a una referencia de superclase. Por ejemplo, `Animal a = new Perro();` es un upcasting automático y seguro. A través de `a`, solo son visibles los miembros definidos en `Animal`, aunque en tiempo de ejecución se invocarán las versiones sobrescritas por `Perro`. El **downcasting** (conversión de superclase a subclase) debe hacerse explícitamente con un cast y puede lanzar `ClassCastException` si el objeto no es realmente del tipo destino.

El polimorfismo permite diseñar sistemas extensibles y desacoplados. El código que programa contra una interfaz o superclase puede recibir cualquier implementación concreta sin modificarse. Esto habilita patrones como Strategy, Factory Method y principios como Open/Closed (abierto a extensión, cerrado a modificación). `instanceof` y el pattern matching moderno permiten verificar el tipo antes de hacer downcasting de forma segura.

## Sintaxis

```java
// Jerarquía polimórfica
class Vehiculo {
    public void acelerar() {
        System.out.println("El vehículo acelera");
    }
}

class Coche extends Vehiculo {
    @Override
    public void acelerar() {
        System.out.println("El coche acelera a 150 km/h");
    }
    public void abrirMaletero() {
        System.out.println("Maletero abierto");
    }
}

class Moto extends Vehiculo {
    @Override
    public void acelerar() {
        System.out.println("La moto acelera a 200 km/h");
    }
}

// Uso polimórfico
Vehiculo v1 = new Coche();          // upcasting implícito
Vehiculo v2 = new Moto();
v1.acelerar();                      // "El coche acelera a 150 km/h"
v2.acelerar();                      // "La moto acelera a 200 km/h"

// Downcasting seguro
if (v1 instanceof Coche c) {        // pattern matching (Java 16+)
    c.abrirMaletero();
}
```

## Ejemplo práctico

```java
interface Notificable {
    void enviar(String mensaje);
}

class EmailNotificador implements Notificable {
    @Override
    public void enviar(String mensaje) {
        System.out.println("Enviando Email: " + mensaje);
    }
}

class SMSNotificador implements Notificable {
    @Override
    public void enviar(String mensaje) {
        System.out.println("Enviando SMS: " + mensaje);
    }
}

class PushNotificador implements Notificable {
    @Override
    public void enviar(String mensaje) {
        System.out.println("Enviando Push: " + mensaje);
    }
}

public class CentroNotificaciones {
    private List<Notificable> canales = new ArrayList<>();

    public void registrarCanal(Notificable canal) {
        canales.add(canal);
    }

    public void notificarATodos(String mensaje) {
        for (Notificable canal : canales) {
            canal.enviar(mensaje);  // polimorfismo: no sabemos qué implementación
        }
    }

    public static void main(String[] args) {
        CentroNotificaciones centro = new CentroNotificaciones();
        centro.registrarCanal(new EmailNotificador());
        centro.registrarCanal(new SMSNotificador());
        centro.registrarCanal(new PushNotificador());
        centro.notificarATodos("¡Oferta especial!");
    }
}
```

## Errores comunes

- Usar `instanceof` excesivamente para tomar decisiones en lugar de aprovechar el polimorfismo. Esto rompe el principio Open/Closed y hace el código frágil.
- Confundir overloading (sobrecarga, resuelta en compilación) con overriding (sobrescritura, resuelta en tiempo de ejecución). El overloading NO es polimorfismo.
- Hacer downcasting sin verificar con `instanceof` antes, arriesgando `ClassCastException`.
- Esperar que campos ocultos (shadowing de atributos) se comporten polimórficamente: los campos NO son polimórficos, solo los métodos de instancia.

## Recursos
- [Baeldung - Polymorphism in Java](https://www.baeldung.com/java-polymorphism)
- [Oracle Java Docs - Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)
- [Baeldung - Java instanceof Operator](https://www.baeldung.com/java-instanceof)
