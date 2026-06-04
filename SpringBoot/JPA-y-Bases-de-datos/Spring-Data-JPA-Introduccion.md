---
title: "Spring Data JPA - Introducción"
categoria: SpringBoot
subcategoria: JPA-y-Bases-de-datos
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, jpa, spring-data, entity, hibernate, repository]
---

# Spring Data JPA - Introducción

## ¿Qué es?

Spring Data JPA es una capa de abstracción sobre JPA (Jakarta Persistence API) que elimina la necesidad de escribir implementaciones DAO repetitivas. El principio es simple: defines una interfaz que extiende `JpaRepository<T, ID>` y Spring Data genera automáticamente la implementación en tiempo de ejecución con métodos CRUD completos, paginación, ordenamiento y consultas derivadas del nombre del método.

`@Entity` marca una clase Java como una entidad persistente que se mapea a una tabla en la base de datos. Cada instancia de la entidad corresponde a una fila. Por convención, el nombre de la clase mapea al nombre de la tabla (aunque puedes sobrescribirlo con `@Table`). `@Id` identifica la clave primaria y `@GeneratedValue` delega la generación de IDs a la base de datos o a una secuencia, con estrategias como `IDENTITY`, `SEQUENCE`, `TABLE` o `AUTO`.

Hibernate es el proveedor JPA por defecto en Spring Boot. Cuando agregas `spring-boot-starter-data-jpa`, obtienes Hibernate, el pool de conexiones HikariCP (el más rápido del ecosistema Java), y Spring Data JPA. Hibernate maneja el mapeo objeto-relacional (ORM), la generación de SQL, el caching de primer nivel (Session) y segundo nivel, y el dirty checking para detectar cambios automáticamente.

## Sintaxis / Configuración

```java
@Entity
@Table(name = "productos")
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 150)
    private String nombre;

    @Column(precision = 10, scale = 2)
    private BigDecimal precio;

    @Column(name = "fecha_creacion", updatable = false)
    private LocalDateTime fechaCreacion = LocalDateTime.now();

    // Constructor sin argumentos requerido por JPA
    public Producto() {}

    // getters y setters...
}
```

```java
// Repositorio con CRUD automático
public interface ProductoRepository
        extends JpaRepository<Producto, Long> {

    // Spring Data genera la implementación desde el nombre del método
    List<Producto> findByNombreContainingIgnoreCase(String nombre);

    Optional<Producto> findByNombre(String nombre);

    boolean existsByNombre(String nombre);

    long countByPrecioGreaterThan(BigDecimal precioMinimo);
}
```

## Ejemplo práctico

```java
@Entity
@Table(name = "clientes")
public class Cliente {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE,
                    generator = "cliente_seq")
    @SequenceGenerator(name = "cliente_seq",
                       sequenceName = "cliente_id_seq",
                       allocationSize = 1)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    private String nombre;
    private Boolean activo = true;

    public Cliente() {}
}

public interface ClienteRepository
        extends JpaRepository<Cliente, Long> {

    Optional<Cliente> findByEmail(String email);

    @Modifying
    @Query("UPDATE Cliente c SET c.activo = false WHERE c.id = :id")
    void desactivar(@Param("id") Long id);
}

@Service
@Transactional
public class ClienteService {

    private final ClienteRepository repo;
    public ClienteService(ClienteRepository repo) { this.repo = repo; }

    public Cliente registrar(String nombre, String email) {
        if (repo.existsByEmail(email)) {
            throw new NegocioException("Email ya registrado");
        }
        Cliente cliente = new Cliente();
        cliente.setNombre(nombre);
        cliente.setEmail(email);
        return repo.save(cliente);
    }
}
```

## Buenas prácticas

- No uses `GenerationType.AUTO` en producción con PostgreSQL u Oracle. Hibernate puede seleccionar `TABLE` como estrategia, lo cual es ineficiente. Usa explícitamente `SEQUENCE` con su respectivo `@SequenceGenerator` y configura `allocationSize` para que coincida con el `INCREMENT BY` de la secuencia en BD.
- Siempre define un constructor sin argumentos (aunque sea `protected`) en tus entidades; JPA lo requiere internamente para instanciar proxies. Si tu entidad usa `@Builder` de Lombok, agrega `@NoArgsConstructor(access = AccessLevel.PROTECTED)`.
- No expongas entidades JPA en tus controladores REST. Usa DTOs. Las entidades pueden tener relaciones lazy que lancen `LazyInitializationException` fuera de una transacción, además de exponer información sensible y acoplar tu API al esquema de base de datos.

## Recursos
- [Baeldung - Introduction to Spring Data JPA](https://www.baeldung.com/the-persistence-layer-with-spring-data-jpa)
- [Spring Docs - Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
- [Vlad Mihalcea - PostgreSQL sequences and allocationSize](https://vladmihalcea.com/postgresql-serial-sequence-columns/)
