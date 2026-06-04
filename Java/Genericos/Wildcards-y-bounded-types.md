---
title: "Wildcards y Bounded Types"
categoria: Java
subcategoria: Genericos
nivel: avanzado
fecha: 2026-06-03
tags: [java, genericos, wildcards, bounded-types, extends, super, PECS, avanzado]
---

# Wildcards y Bounded Types

## ¿Qué es?

Los **wildcards** (comodines) y los **bounded types** (tipos acotados) son características avanzadas de los genéricos en Java que permiten mayor flexibilidad al trabajar con tipos parametrizados. Resuelven el problema de que los genéricos en Java son **invariantes**: `List<Dog>` no es un subtipo de `List<Animal>` aunque `Dog` extienda `Animal`. Los wildcards permiten expresar covarianza y contravarianza.

Los tres tipos de wildcards son:

1. **`?` (unbounded)**: acepta cualquier tipo. `List<?>` significa "lista de cualquier cosa". Solo permite operaciones de lectura (devuelven `Object`) y `null`. Útil cuando el código no depende del tipo específico.

2. **`? extends T` (upper bounded - covarianza)**: acepta `T` o cualquier subtipo de `T`. Permite leer elementos como `T` (o supertipo), pero NO permite escritura (salvo `null`). Ejemplo: `List<? extends Number>` puede contener `Integer`, `Double`, etc., y al leer obtienes `Number`.

3. **`? super T` (lower bounded - contravarianza)**: acepta `T` o cualquier supertipo de `T`. Permite escribir elementos de tipo `T` (o subtipo), pero al leer solo obtienes `Object`. Ejemplo: `List<? super Integer>` permite añadir `Integer` y leer como `Object`.

El principio **PECS** (Producer Extends, Consumer Super), acuñado por Joshua Bloch en Effective Java, es la regla mnemotécnica: si una estructura **produce** valores (los devuelve/lee), usar `? extends T`. Si **consume** valores (los recibe/escribe), usar `? super T`. Si hace ambas cosas, usar el tipo exacto `T` sin wildcard.

## Sintaxis

```java
// Unbounded wildcard
public static void imprimirLista(List<?> lista) {
    for (Object elem : lista) {
        System.out.println(elem);
    }
}

// Upper bounded (Producer - solo lectura)
public static double sumarNumeros(List<? extends Number> numeros) {
    double suma = 0;
    for (Number n : numeros) {  // se puede leer como Number
        suma += n.doubleValue();
    }
    // numeros.add(5);  // Error: no se puede escribir
    return suma;
}

// Lower bounded (Consumer - solo escritura)
public static void agregarEnteros(List<? super Integer> lista) {
    lista.add(42);
    lista.add(100);
    // Integer x = lista.get(0); // Error: solo devuelve Object
}

// Bounded type parameter en clase
public class Calculadora<T extends Number & Comparable<T>> {
    private T valor;

    public Calculadora(T valor) { this.valor = valor; }

    public boolean esMayorQue(T otro) {
        return valor.compareTo(otro) > 0;
    }
}

// PECS en acción
public static <T> void copiar(List<? extends T> origen, List<? super T> destino) {
    for (T elemento : origen) {
        destino.add(elemento);
    }
}
```

## Ejemplo práctico

```java
import java.util.*;

public class Zoologico {
    static class Animal {
        String nombre;
        Animal(String n) { nombre = n; }
        public String toString() { return nombre; }
    }
    static class Mamifero extends Animal {
        Mamifero(String n) { super(n); }
    }
    static class Ave extends Animal {
        Ave(String n) { super(n); }
    }

    // PECS: Producer Extends - solo lee de la lista
    public static void alimentarAnimales(List<? extends Animal> animales) {
        for (Animal a : animales) {
            System.out.println("Alimentando a: " + a);
        }
        // animales.add(new Animal("Nuevo")); // NO compila
    }

    // PECS: Consumer Super - solo escribe en la lista
    public static void agregarMamiferos(List<? super Mamifero> destino) {
        destino.add(new Mamifero("León"));
        destino.add(new Mamifero("Tigre"));
        // Mamifero m = destino.get(0); // Tipo: Object, necesita cast
    }

    public static void main(String[] args) {
        List<Mamifero> mamiferos = new ArrayList<>(
            List.of(new Mamifero("Elefante"), new Mamifero("Jirafa")));
        List<Ave> aves = new ArrayList<>(
            List.of(new Ave("Águila"), new Ave("Pingüino")));
        List<Animal> todos = new ArrayList<>();

        // Upper bounded: acepta List<Mamifero> y List<Ave>
        alimentarAnimales(mamiferos);
        alimentarAnimales(aves);

        // Lower bounded: acepta List<Mamifero> y List<Animal>
        agregarMamiferos(mamiferos);   // T = Mamifero, super = Mamifero
        agregarMamiferos(todos);        // T = Mamifero, super = Animal
        // agregarMamiferos(aves);      // Error: Ave no es super de Mamifero

        System.out.println("Mamíferos: " + mamiferos);
        System.out.println("Todos los animales: " + todos);
    }
}
```

## Errores comunes

- Usar `List<Animal>` cuando se necesita `List<? extends Animal>`: el primero solo acepta `List<Animal>` exacto, no `List<Mamifero>`.
- Intentar añadir a una lista con wildcard `? extends T`: el compilador lo rechaza porque no puede garantizar type-safety (podrías añadir un `Dog` a una `List<Cat>`).
- Olvidar PECS y usar `? super` para lectura (obtienes `Object`, necesitas cast) o `? extends` para escritura (no compila).
- Confundir bounded type parameters en definiciones (`class Foo<T extends Bar>`) con wildcards en uso (`List<? extends Bar>`). No son intercambiables.

## Recursos
- [Baeldung - Java Wildcards Guide](https://www.baeldung.com/java-generics-wildcards)
- [Oracle Java Docs - Wildcards](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html)
- [Baeldung - PECS Principle in Java](https://www.baeldung.com/java-pecs)
