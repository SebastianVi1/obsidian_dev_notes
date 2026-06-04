---
title: "Manejo de Excepciones REST"
categoria: SpringBoot
subcategoria: Web-y-REST
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, excepciones, controlleradvice, exceptionhandler, rest, error-handling]
---

# Manejo de Excepciones REST

## ¿Qué es?

El manejo de excepciones en APIs REST consiste en transformar errores de la aplicación en respuestas HTTP estructuradas, predecibles y útiles para el cliente. En lugar de devolver trazas de stack o respuestas inconsistentes, una buena estrategia de manejo de errores produce siempre un cuerpo JSON con un código de estado adecuado, un mensaje descriptivo y posiblemente metadatos adicionales como timestamp o path.

`@ControllerAdvice` es una anotación que permite definir lógica global de manejo de excepciones interceptando todos los controladores. Las clases anotadas con `@ControllerAdvice` pueden contener métodos anotados con `@ExceptionHandler` que capturan excepciones específicas lanzadas desde cualquier controlador. Spring Boot 3+ también ofrece `ProblemDetail` (basado en RFC 7807 - Problem Details for HTTP APIs) como estándar para respuestas de error.

`@ExceptionHandler` a nivel de controlador captura excepciones solo de ese controlador específico, mientras que `@ControllerAdvice` + `@ExceptionHandler` las captura globalmente. La jerarquía de excepciones de Spring incluye `ResponseStatusException` que te permite crear excepciones con un `HttpStatus` directamente, útil para casos simples sin necesidad de crear excepciones personalizadas.

## Sintaxis / Configuración

```java
// Excepción de negocio personalizada
public class RecursoNoEncontradoException extends RuntimeException {
    private final String recurso;
    private final String campo;
    private final Object valor;

    public RecursoNoEncontradoException(String recurso,
            String campo, Object valor) {
        super(String.format("%s no encontrado con %s: '%s'",
            recurso, campo, valor));
        this.recurso = recurso;
        this.campo = campo;
        this.valor = valor;
    }
}

// Excepción con HTTP status específico
public class NegocioException extends RuntimeException {
    public NegocioException(String mensaje) {
        super(mensaje);
    }
}
```

```java
// Manejador global de excepciones
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RecursoNoEncontradoException.class)
    public ResponseEntity<ErrorDTO> handleNotFound(
            RecursoNoEncontradoException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorDTO(404, ex.getMessage(),
                LocalDateTime.now()));
    }

    @ExceptionHandler(NegocioException.class)
    public ResponseEntity<ErrorDTO> handleNegocio(
            NegocioException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(new ErrorDTO(409, ex.getMessage(),
                LocalDateTime.now()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidation(
            MethodArgumentNotValidException ex) {
        Map<String, String> fieldErrors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(e ->
            fieldErrors.put(e.getField(), e.getDefaultMessage()));

        return ResponseEntity.badRequest()
            .body(Map.of("errores", fieldErrors));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorDTO> handleGeneral(Exception ex) {
        log.error("Error inesperado", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorDTO(500,
                "Error interno del servidor", LocalDateTime.now()));
    }
}

// DTO para errores (compatible con RFC 7807)
public record ErrorDTO(
    int status,
    String detail,
    LocalDateTime timestamp
) {}
```

## Ejemplo práctico

```java
@Service
public class ProductoService {

    public ProductoDTO obtener(Long id) {
        return productoRepository.findById(id)
            .map(ProductoDTO::from)
            .orElseThrow(() ->
                new RecursoNoEncontradoException(
                    "Producto", "id", id));
    }

    public ProductoDTO crear(CrearProductoDTO dto) {
        if (productoRepository.existsByCodigo(dto.codigo())) {
            throw new NegocioException(
                "Ya existe un producto con código: " + dto.codigo());
        }
        Producto producto = productoRepository.save(dto.toEntity());
        return ProductoDTO.from(producto);
    }
}
```

## Buenas prácticas

- Crea una jerarquía de excepciones de negocio con una clase base común que herede de `RuntimeException`. Esto permite capturar todas las excepciones de negocio en un solo `@ExceptionHandler` si es necesario, o manejarlas individualmente para códigos de estado diferentes.
- No expongas información sensible en los mensajes de error. En el catch genérico de `Exception`, loguea el stack trace completo internamente pero devuelve un mensaje genérico al cliente. Usa `spring.jackson.serialization.write-dates-as-timestamps=false` para fechas legibles en ISO 8601.
- Estandariza el formato de errores en toda tu API. Define un DTO de error consistente que todos los endpoints utilicen, con campos como `status`, `error`, `message`, `path`, `timestamp`. Esto facilita el manejo de errores en el frontend.

## Recursos
- [Baeldung - Error Handling for REST with Spring](https://www.baeldung.com/exception-handling-for-rest-with-spring)
- [Spring Docs - RFC 7807 Problem Details](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
