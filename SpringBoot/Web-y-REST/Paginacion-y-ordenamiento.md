---
title: "Paginación y Ordenamiento"
categoria: SpringBoot
subcategoria: Web-y-REST
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, paginacion, ordenamiento, pageable, page, sort, pageabledefault]
---

# Paginación y Ordenamiento

## ¿Qué es?

La paginación es la técnica de dividir grandes conjuntos de resultados en fragmentos más pequeños (páginas) para no sobrecargar la base de datos, la memoria del servidor ni la red. Spring Data provee la abstracción `Pageable` que encapsula información de página (número, tamaño y ordenamiento) y se integra directamente con los repositorios JPA para generar consultas SQL con `LIMIT` y `OFFSET` de forma transparente.

La interfaz `Page<T>` representa una página de resultados e incluye no solo el contenido, sino también metadatos como el número total de elementos, el total de páginas, y si hay página siguiente o anterior. Su hermana `Slice<T>` es más ligera porque no ejecuta un `SELECT COUNT(*)` adicional; solo sabe si hay más páginas, ideal para scroll infinito donde el total exacto no es relevante.

`Sort` define criterios de ordenamiento sobre uno o más campos. Se puede construir programáticamente con `Sort.by("nombre").ascending().and(Sort.by("fecha").descending())` o declarativamente desde el cliente enviando parámetros como `?sort=nombre,asc&sort=fecha,desc`. La anotación `@PageableDefault` permite configurar valores por defecto para página, tamaño y ordenamiento sin necesidad de código repetitivo en cada método.

## Sintaxis / Configuración

```java
// Repositorio que retorna Page
public interface ProductoRepository extends JpaRepository<Producto, Long> {

    Page<Producto> findByCategoria(String categoria, Pageable pageable);

    @Query("SELECT p FROM Producto p WHERE p.precio > :minimo")
    Page<Producto> buscarCaros(@Param("minimo") BigDecimal minimo,
                                Pageable pageable);
}
```

```java
@RestController
@RequestMapping("/api/productos")
public class ProductoController {

    @GetMapping
    public ResponseEntity<Page<ProductoDTO>> listar(
            @PageableDefault(size = 20, sort = "nombre",
                direction = Sort.Direction.ASC) Pageable pageable) {

        Page<Producto> pagina = productoRepository.findAll(pageable);
        Page<ProductoDTO> dtoPage = pagina.map(ProductoDTO::from);
        return ResponseEntity.ok(dtoPage);
    }

    @GetMapping("/categoria/{categoria}")
    public Page<ProductoDTO> porCategoria(
            @PathVariable String categoria,
            @PageableDefault(size = 10) Pageable pageable) {
        return productoRepository
            .findByCategoria(categoria, pageable)
            .map(ProductoDTO::from);
    }
}
```

## Ejemplo práctico

```java
// DTO de respuesta con metadatos de paginación
public record PaginaResponse<T>(
    List<T> contenido,
    int pagina,
    int tamano,
    long totalElementos,
    int totalPaginas,
    boolean ultima
) {
    public static <T> PaginaResponse<T> from(Page<T> page) {
        return new PaginaResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isLast()
        );
    }
}

@RestController
@RequestMapping("/api/empleados")
public class EmpleadoController {

    @GetMapping
    public PaginaResponse<EmpleadoDTO> listar(
            @PageableDefault(size = 15)
            @SortDefault(sort = "apellido", direction = Sort.Direction.ASC)
            Pageable pageable) {

        Page<Empleado> pagina = empleadoRepository.findAll(pageable);
        Page<EmpleadoDTO> dtoPage = pagina.map(EmpleadoDTO::from);
        return PaginaResponse.from(dtoPage);
    }

    @GetMapping("/buscar")
    public Page<EmpleadoDTO> buscar(
            @RequestParam String q,
            Pageable pageable) {
        return empleadoRepository
            .findByNombreContainingIgnoreCase(q, pageable)
            .map(EmpleadoDTO::from);
    }
}
```

```yaml
# Configuración global de paginación
spring:
  data:
    web:
      pageable:
        default-page-size: 20
        max-page-size: 100
        one-indexed-parameters: false  # página 0 es la primera
      sort:
        sort-parameter: ordenar
```

## Buenas prácticas

- Limpia y estandariza la respuesta de paginación. No expongas directamente `Page` de Spring Data a tus clientes REST: envuélvelo en un DTO propio como `PaginaResponse` para desacoplarte de la implementación interna.
- Configura un `max-page-size` razonable (por ejemplo 100) para evitar que un cliente malicioso o un bug solicite `?size=9999999` y sobrecargue tu base de datos. En `application.yml` define `spring.data.web.pageable.max-page-size=100`.
- Usa `Slice<T>` en lugar de `Page<T>` cuando no necesites el conteo total (por ejemplo, en feeds de scroll infinito). Evitar el `COUNT(*)` adicional puede ser una optimización significativa en tablas grandes.

## Recursos
- [Baeldung - Pagination and Sorting with Spring Data JPA](https://www.baeldung.com/spring-data-jpa-pagination-sorting)
- [Spring Docs - Pagination and Sorting](https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html#core.web.paging-and-sorting)
