---
title: "Relaciones JPA"
categoria: SpringBoot
subcategoria: JPA-y-Bases-de-datos
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, jpa, relaciones, onetomany, manytoone, manytomany, joincolumn, hibernate]
---

# Relaciones JPA

## ¿Qué es?

Las relaciones JPA modelan asociaciones entre entidades tal como existen en el modelo relacional, pero usando objetos y referencias en lugar de claves foráneas. Las anotaciones principales son `@OneToMany`, `@ManyToOne`, `@OneToOne` y `@ManyToMany`. Cada relación tiene un lado propietario (owner) y un lado inverso (mappedBy), donde el lado propietario es quien contiene la columna de clave foránea en la base de datos.

`@ManyToOne` es la relación más común y siempre es el lado propietario. Define que muchas instancias de una entidad A están asociadas a una instancia de B (ej: muchos Pedidos pertenecen a un Cliente). Internamente, la tabla de A contiene una columna `B_id` como foreign key. La anotación `@JoinColumn` personaliza el nombre y las restricciones de esa columna.

`@OneToMany` mapea el lado inverso de una `@ManyToOne`. Sin el atributo `mappedBy`, JPA crea una tabla intermedia innecesaria. Con `mappedBy`, JPA entiende que la relación ya está mapeada por el campo en la otra entidad y no genera tabla extra. La carga por defecto para `@OneToMany` es LAZY, lo cual es correcto para colecciones que pueden ser grandes.

`@ManyToMany` requiere una tabla intermedia en el modelo relacional, que JPA puede generar automáticamente con `@JoinTable` o puedes mapear manualmente si necesitas atributos adicionales en la tabla de unión. La carga por defecto es LAZY. Si la tabla intermedia tiene columnas extra (no solo las dos foreign keys), debes modelarla explícitamente con una entidad intermedia.

## Sintaxis / Configuración

```java
@Entity
public class Cliente {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;

    // Lado inverso: mappedBy apunta al campo en Pedido
    @OneToMany(mappedBy = "cliente", cascade = CascadeType.ALL,
               orphanRemoval = true)
    private List<Pedido> pedidos = new ArrayList<>();

    // Método helper para sincronización bidireccional
    public void agregarPedido(Pedido pedido) {
        pedidos.add(pedido);
        pedido.setCliente(this);
    }
}
```

```java
@Entity
public class Pedido {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private LocalDate fecha;

    // Lado propietario: contiene la FK
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "cliente_id", nullable = false,
                foreignKey = @ForeignKey(
                    name = "fk_pedido_cliente"))
    private Cliente cliente;

    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL,
               orphanRemoval = true)
    private List<ItemPedido> items = new ArrayList<>();
}
```

```java
@Entity
public class ItemPedido {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int cantidad;
    private BigDecimal precioUnitario;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "pedido_id")
    private Pedido pedido;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "producto_id")
    private Producto producto;
}
```

```java
// ManyToMany con tabla intermedia explícita
@Entity
public class Estudiante {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;

    @ManyToMany
    @JoinTable(
        name = "estudiante_curso",
        joinColumns = @JoinColumn(name = "estudiante_id"),
        inverseJoinColumns = @JoinColumn(name = "curso_id"),
        uniqueConstraints = @UniqueConstraint(
            columnNames = {"estudiante_id", "curso_id"})
    )
    private Set<Curso> cursos = new HashSet<>();
}
```

## Ejemplo práctico

```java
@Entity
public class Departamento {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;

    @OneToMany(mappedBy = "departamento",
               cascade = CascadeType.PERSIST)
    private List<Empleado> empleados = new ArrayList<>();
}

@Entity
public class Empleado {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "departamento_id")
    @JsonIgnore  // Evita recursión infinita en serialización JSON
    private Departamento departamento;
}

// DTO para romper la recursión
public record EmpleadoDTO(Long id, String nombre,
                          String departamento) {
    public static EmpleadoDTO from(Empleado e) {
        return new EmpleadoDTO(
            e.getId(), e.getNombre(),
            e.getDepartamento().getNombre());
    }
}
```

## Buenas prácticas

- Siempre usa `FetchType.LAZY` para relaciones `@ManyToOne` y `@OneToMany`. El eager loading puede desencadenar una cascada de SELECTs que arruine el rendimiento (problema N+1). Solo usa `EAGER` si tienes certeza absoluta de que siempre necesitarás la relación y siempre tendrá pocos elementos.
- Implementa métodos helper de sincronización (`agregarPedido()`) en el lado padre para mantener la consistencia bidireccional. Modificar solo un lado de la relación causa bugs difíciles de depurar donde la caché de Hibernate muestra datos diferentes a la base de datos.
- Usa `@JsonIgnore`, `@JsonManagedReference`/`@JsonBackReference`, o DTOs para evitar recursión infinita al serializar entidades con relaciones bidireccionales a JSON. La mejor opción es usar DTOs y nunca serializar entidades directamente.

## Recursos
- [Baeldung - JPA Relationships](https://www.baeldung.com/jpa-relationships)
- [Vlad Mihalcea - The best way to map a @OneToMany](https://vladmihalcea.com/the-best-way-to-map-a-onetomany-association-with-jpa-and-hibernate/)
- [Spring Docs - JPA Entity Mapping](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-mapping.html)
