---
title: "Repositorios y Queries Personalizadas"
categoria: SpringBoot
subcategoria: JPA-y-Bases-de-datos
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, jpa, repository, query, jpql, native-queries, spring-data]
---

# Repositorios y Queries Personalizadas

## ¿Qué es?

Spring Data JPA ofrece tres mecanismos principales para definir consultas personalizadas con niveles crecientes de control. El primero y más conveniente son las **consultas derivadas** (query methods): nombras el método del repositorio siguiendo una convención (`findByNombreAndActivoTrue`) y Spring Data genera la consulta JPQL automáticamente. Perfecto para filtros simples y operaciones CRUD extendidas.

El segundo mecanismo es la anotación `@Query` con **JPQL** (Jakarta Persistence Query Language). JPQL es un lenguaje de consultas orientado a objetos que opera sobre entidades y sus atributos, no sobre tablas. Es similar a SQL pero trabaja contra el modelo de dominio Java. JPQL es portable entre bases de datos, mientras que SQL nativo te ata al motor específico.

El tercer mecanismo son las **native queries** (SQL nativo) usando `@Query(nativeQuery = true)`. Te dan control total sobre el SQL generado, permitiendo usar funciones específicas del motor de base de datos, optimizaciones avanzadas, joins complejos y consultas que JPQL no soporta. La desventaja es que pierdes la portabilidad entre bases de datos y la verificación en tiempo de compilación que ofrece JPQL.

## Sintaxis / Configuración

```java
public interface PedidoRepository
        extends JpaRepository<Pedido, Long> {

    // 1. Consulta derivada del nombre del método
    List<Pedido> findByEstadoAndFechaCreacionAfter(
        EstadoPedido estado, LocalDateTime fecha);

    List<Pedido> findTop10ByOrderByTotalDesc();

    // 2. JPQL con @Query
    @Query("SELECT p FROM Pedido p " +
           "JOIN FETCH p.items i " +
           "JOIN FETCH i.producto " +
           "WHERE p.cliente.id = :clienteId")
    List<Pedido> findPedidosConItems(@Param("clienteId") Long clienteId);

    // 3. JPQL con DTO directo en el constructor
    @Query("SELECT new com.ejemplo.dto.PedidoResumenDTO(" +
           "p.id, p.cliente.nombre, COUNT(i), SUM(i.subtotal)) " +
           "FROM Pedido p JOIN p.items i " +
           "GROUP BY p.id, p.cliente.nombre")
    List<PedidoResumenDTO> resumenPedidos();

    // 4. Native query para funciones específicas del motor
    @Query(value = """
        SELECT * FROM pedidos p
        WHERE p.fecha_creacion >= CURRENT_DATE - INTERVAL '30 days'
        AND p.total > :minimo
        ORDER BY p.total DESC
        """, nativeQuery = true)
    List<Pedido> pedidosRecientesCaros(
        @Param("minimo") BigDecimal minimo);

    // 5. @Modifying para UPDATE/DELETE masivos
    @Modifying
    @Query("UPDATE Pedido p SET p.estado = :nuevoEstado " +
           "WHERE p.estado = :estadoActual " +
           "AND p.fechaCreacion < :fechaLimite")
    int actualizarEstadosMasivo(
        @Param("estadoActual") EstadoPedido actual,
        @Param("nuevoEstado") EstadoPedido nuevo,
        @Param("fechaLimite") LocalDateTime limite);
}
```

## Ejemplo práctico

```java
// Repositorio con Specification para filtros dinámicos
@Repository
public interface ProductoRepository
        extends JpaRepository<Producto, Long>,
                JpaSpecificationExecutor<Producto> {
}

// Specification: construye predicados dinámicamente
public class ProductoSpecifications {

    public static Specification<Producto> conNombre(String nombre) {
        return (root, query, cb) ->
            nombre == null ? null :
                cb.like(cb.lower(root.get("nombre")),
                        "%" + nombre.toLowerCase() + "%");
    }

    public static Specification<Producto> enRangoPrecio(
            BigDecimal min, BigDecimal max) {
        return (root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();
            if (min != null) predicates.add(
                cb.ge(root.get("precio"), min));
            if (max != null) predicates.add(
                cb.le(root.get("precio"), max));
            return cb.and(predicates.toArray(new Predicate[0]));
        };
    }
}

@Service
public class ProductoService {

    public Page<Producto> buscarAvanzado(
            String nombre, BigDecimal precioMin,
            BigDecimal precioMax, Pageable pageable) {

        Specification<Producto> spec = Specification
            .where(ProductoSpecifications.conNombre(nombre))
            .and(ProductoSpecifications.enRangoPrecio(
                precioMin, precioMax));

        return productoRepository.findAll(spec, pageable);
    }
}
```

## Buenas prácticas

- Prefiere consultas derivadas para filtros simples (1-3 parámetros) y `@Query` JPQL para queries más complejas. Evita native queries a menos que realmente necesites una función específica de tu motor de BD.
- Siempre usa `JOIN FETCH` en consultas que necesitan acceder a relaciones lazy para evitar el problema N+1. Pero ten cuidado: múltiples `JOIN FETCH` sobre colecciones pueden generar productos cartesianos.
- Para `@Modifying` queries, recuerda anotar el método del servicio que las llama con `@Transactional`, ya que `@Modifying` no abre una transacción por sí mismo. Sin transacción activa, la operación lanzará `TransactionRequiredException`.

## Recursos
- [Baeldung - Spring Data JPA Query Methods](https://www.baeldung.com/spring-data-jpa-query)
- [Baeldung - Spring Data JPA Specifications](https://www.baeldung.com/spring-data-jpa-specifications)
- [Spring Docs - JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
