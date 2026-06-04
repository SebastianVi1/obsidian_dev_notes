---
title: "Type Erasure"
categoria: Java
subcategoria: Genericos
nivel: avanzado
fecha: 2026-06-03
tags: [java, genericos, type-erasure, erasure, limitaciones, puentes, bridge-methods, avanzado]
---

# Type Erasure

## ¿Qué es?

El **Type Erasure** (borrado de tipos) es el mecanismo mediante el cual el compilador de Java implementa los genéricos. Durante la compilación, toda la información de tipos genéricos se elimina y se reemplaza por sus tipos límite (bounds) o `Object` si no tienen restricción. El bytecode resultante no contiene información sobre los parámetros de tipo usados en tiempo de compilación. Esta decisión de diseño se tomó para mantener compatibilidad hacia atrás con código anterior a Java 5.

El proceso de erasure funciona así: (1) los parámetros de tipo sin bound (`<T>`) se reemplazan por `Object`; (2) los parámetros con bound (`<T extends Number>`) se reemplazan por el bound (`Number`); (3) se insertan casts implícitos donde sea necesario para mantener type-safety; (4) se generan **bridge methods** (métodos puente) para preservar el polimorfismo en clases genéricas.

Las limitaciones más importantes del type erasure son: no se puede usar `instanceof` con tipos parametrizados (`if (obj instanceof List<String>)` no compila); no se pueden crear instancias de tipos genéricos con `new T()`; no se pueden crear arrays genéricos (`new T[10]`); no se pueden sobrecargar métodos que difieran solo en el parámetro genérico tras el erasure (ambos se convierten al mismo tipo); no se puede usar tipos primitivos como parámetros de tipo (`List<int>` es inválido, debe ser `List<Integer>`). Estas limitaciones son consecuencias directas de cómo el type erasure borra la información de tipos y deben tenerse presentes al diseñar APIs genéricas.

## Sintaxis

```java
// Código fuente
public class Caja<T> {
    private T contenido;
    public void guardar(T contenido) { this.contenido = contenido; }
    public T obtener() { return contenido; }
}

// Después del erasure (equivalente aproximado)
public class Caja {
    private Object contenido;        // T -> Object
    public void guardar(Object contenido) { this.contenido = contenido; }
    public Object obtener() { return contenido; }  // caller recibe cast implícito
}

// Con bounded type
public class CajaNumerica<T extends Number> {
    private T valor;
    public T getValor() { return valor; }
    public void setValor(T valor) { this.valor = valor; }
}
// Erasure: T -> Number (el bound)
public class CajaNumerica {
    private Number valor;
    public Number getValor() { return valor; }
    public void setValor(Number valor) { this.valor = valor; }
}

// Bridge methods
class Nodo<T> {
    private T dato;
    public void setDato(T dato) { this.dato = dato; }
}
class NodoEntero extends Nodo<Integer> {
    @Override
    public void setDato(Integer dato) { super.setDato(dato); }
}
// El compilador genera un bridge method para mantener polimorfismo:
// @Override
// public void setDato(Object dato) { setDato((Integer) dato); }
```

## Ejemplo práctico

```java
import java.lang.reflect.*;
import java.util.*;

public class DemostracionErasure {

    // Métodos que parecen sobrecargarse pero tienen el mismo signature tras erasure
    // ERROR de compilación: ambos se borran a: void ordenar(List list)
    /*
    public void ordenar(List<String> lista) { }
    public void ordenar(List<Integer> lista) { }  // No compila: mismo erasure
    */

    public static void main(String[] args) throws Exception {
        // Demostración 1: instanceof no funciona con tipos parametrizados
        List<String> lista = new ArrayList<>();
        // if (lista instanceof List<String>) {} // NO compila
        if (lista instanceof List<?>) { // unbounded wildcard sí funciona
            System.out.println("Es una lista de algo");
        }

        // Demostración 2: sobrescribir después del erasure
        List<String> l1 = new ArrayList<>();
        List<Integer> l2 = new ArrayList<>();
        System.out.println(l1.getClass() == l2.getClass()); // true (ambas son ArrayList)

        // Demostración 3: no se puede crear array genérico
        // Caja<String>[] cajas = new Caja<String>[10]; // NO compila
        Caja<?>[] cajas = new Caja<?>[10]; // Unbounded wildcard sí

        // Demostración 4: info de tipos accesible vía reflection en campos parametrizados
        class Ejemplo {
            List<String> datos; // Campo con tipo parametrizado
        }

        Field campo = Ejemplo.class.getDeclaredField("datos");
        ParameterizedType tipoParametrizado = (ParameterizedType) campo.getGenericType();
        Type[] argsReales = tipoParametrizado.getActualTypeArguments();
        System.out.println("Tipo del parámetro: " + argsReales[0]); // class java.lang.String
    }

    static class Caja<T> {
        private T contenido;
        void guardar(T c) { contenido = c; }
        T obtener() { return contenido; }
    }
}
```

## Errores comunes

- Intentar crear arrays genéricos (`T[] array = new T[n]`). Alternativa: usar `(T[]) Array.newInstance(clase, n)` o colecciones.
- Esperar que el tipo genérico esté disponible en runtime para verificaciones. `instanceof`, `.class`, y la instanciación de tipos genéricos requieren workarounds.
- Sobrecargar métodos que solo difieren en parámetros genéricos: el erasure los convierte en métodos idénticos y no compila.
- Asumir que los parámetros de tipo existen en el bytecode para reflection. Solo están disponibles en firmas de clases, campos y métodos (vía `getGenericSuperclass()`, `getGenericParameterTypes()`, etc.), no en instancias.
- Crear excepciones genéricas (`class MiException<T> extends Exception`): no compila porque `Throwable` no puede tener parámetros de tipo.

## Recursos
- [Baeldung - Java Type Erasure Guide](https://www.baeldung.com/java-type-erasure)
- [Oracle Java Docs - Effects of Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
- [Baeldung - Java Bridge Methods](https://www.baeldung.com/java-bridge-methods)
