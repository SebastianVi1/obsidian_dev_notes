---
title: "Genéricos Básicos: Clases y Métodos"
categoria: Java
subcategoria: Genericos
nivel: intermedio
fecha: 2026-06-03
tags: [java, genericos, classes-genericas, metodos-genericos, T, E, tipos-parametrizados]
---

# Genéricos Básicos: Clases y Métodos

## ¿Qué es?

Los genéricos (generics), introducidos en Java 5, permiten que clases, interfaces y métodos operen sobre tipos parametrizados, proporcionando type-safety en tiempo de compilación sin necesidad de casts explícitos. En lugar de trabajar con `Object` y hacer downcasting manual, los genéricos permiten escribir código que funciona con cualquier tipo, donde el compilador verifica la corrección de tipos.

La sintaxis básica usa parámetros de tipo entre `< >`. Por convención, se usan letras mayúsculas: `T` para tipo genérico, `E` para elementos de colección, `K` y `V` para clave y valor en mapas, `N` para números, `S`, `U`, `V` para tipos adicionales. Una clase genérica se declara como `class Caja<T> { }` y un método genérico como `public <T> T metodo(T valor) { }`. Los parámetros de tipo pueden tener restricciones (bounds) como `<T extends Number>`.

Las ventajas de los genéricos sobre el uso de `Object` son: (1) detección de errores en compilación en lugar de `ClassCastException` en runtime; (2) eliminación de casts manuales; (3) código más legible y autodocumentado; (4) habilitan el diseño de estructuras reutilizables (como las colecciones del JDK). Es importante recordar que los genéricos en Java son invariantes: `List<String>` NO es subtipo de `List<Object>`, a diferencia de los arrays donde `String[]` SÍ es subtipo de `Object[]`. Java implementa los genéricos mediante type erasure, lo que significa que la información de tipo se elimina en tiempo de compilación.

## Sintaxis

```java
// Clase genérica
public class Caja<T> {
    private T contenido;

    public void guardar(T contenido) {
        this.contenido = contenido;
    }

    public T obtener() {
        return contenido;
    }

    public boolean estaVacia() {
        return contenido == null;
    }
}

// Uso
Caja<String> cajaTextos = new Caja<>();
cajaTextos.guardar("Hola Mundo");
String texto = cajaTextos.obtener(); // sin cast

Caja<Integer> cajaNumeros = new Caja<>();
cajaNumeros.guardar(42);
int numero = cajaNumeros.obtener(); // autounboxing

// Método genérico (fuera de clase genérica)
public static <T> void imprimir(T elemento) {
    System.out.println("Elemento: " + elemento);
}

// Método genérico con tipo de retorno
public static <T> T primero(List<T> lista) {
    return lista.isEmpty() ? null : lista.get(0);
}

// Clase con múltiples parámetros
public class Par<K, V> {
    private K clave;
    private V valor;

    public Par(K clave, V valor) {
        this.clave = clave;
        this.valor = valor;
    }

    public K getClave() { return clave; }
    public V getValor() { return valor; }
}
```

## Ejemplo práctico

```java
import java.util.*;

// Repositorio genérico simple
public class Repositorio<T, ID> {
    private Map<ID, T> almacenamiento = new HashMap<>();

    public void guardar(ID id, T entidad) {
        almacenamiento.put(id, entidad);
    }

    public Optional<T> buscarPorId(ID id) {
        return Optional.ofNullable(almacenamiento.get(id));
    }

    public List<T> listarTodos() {
        return new ArrayList<>(almacenamiento.values());
    }

    public boolean eliminar(ID id) {
        return almacenamiento.remove(id) != null;
    }

    public long contar() {
        return almacenamiento.size();
    }
}

public record Usuario(Long id, String nombre, String email) {}

public class AppRepositorio {
    public static void main(String[] args) {
        Repositorio<Usuario, Long> repoUsuarios = new Repositorio<>();

        repoUsuarios.guardar(1L, new Usuario(1L, "Ana", "ana@mail.com"));
        repoUsuarios.guardar(2L, new Usuario(2L, "Carlos", "carlos@mail.com"));

        repoUsuarios.buscarPorId(1L)
                .ifPresent(u -> System.out.println("Encontrado: " + u.nombre()));

        System.out.println("Total: " + repoUsuarios.contar());

        List<Usuario> todos = repoUsuarios.listarTodos();
        todos.forEach(System.out::println);
    }
}
```

## Errores comunes

- No parametrizar tipos en colecciones (`List` en lugar de `List<String>`), generando warnings de raw type y perdiendo type-safety.
- Intentar instanciar un tipo genérico con `new T()` — no es posible debido al type erasure. Solución: pasar `Supplier<T>` o `Class<T>` como parámetro.
- Crear arrays genéricos (`new T[10]`): no compila. Usar `(T[]) new Object[n]` o colecciones en su lugar.
- Asumir covarianza: `List<Integer>` no es asignable a `List<Number>` aunque `Integer extends Number`. Para covarianza usar wildcards (`? extends Number`).

## Recursos
- [Baeldung - Java Generics Guide](https://www.baeldung.com/java-generics)
- [Oracle Java Docs - Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html)
- [Baeldung - Generic Methods](https://www.baeldung.com/java-generics-methods)
