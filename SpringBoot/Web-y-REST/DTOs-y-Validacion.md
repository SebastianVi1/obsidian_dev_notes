---
title: "DTOs y Validación"
categoria: SpringBoot
subcategoria: Web-y-REST
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, dtos, validacion, bean-validation, valid, notnull]
---

# DTOs y Validación

## ¿Qué es?

Los DTOs (Data Transfer Objects) son objetos planos cuya única responsabilidad es transportar datos entre capas de la aplicación, típicamente entre el controlador REST y la capa de servicio. Actúan como un contrato explícito de la API, desacoplando la estructura interna de las entidades JPA de lo que se expone al exterior. Un DTO bien diseñado contiene solo los campos necesarios para la operación específica, anotaciones de validación y posiblemente métodos de mapeo hacia/desde entidades.

Bean Validation (Jakarta Bean Validation, antes javax.validation) es la especificación estándar para validar restricciones sobre objetos Java mediante anotaciones. Spring Boot integra Hibernate Validator como implementación por defecto. Las anotaciones más comunes incluyen `@NotNull`, `@NotEmpty`, `@NotBlank`, `@Size`, `@Min`, `@Max`, `@Email`, `@Pattern` y `@Positive`. Spring invoca automáticamente la validación cuando un parámetro está anotado con `@Valid` o `@Validated`.

La validación ocurre antes de que el método del controlador se ejecute. Si alguna restricción falla, Spring lanza una `MethodArgumentNotValidException`, que puedes capturar globalmente con un `@ControllerAdvice` para devolver errores estructurados con campos específicos y mensajes descriptivos. También puedes definir validaciones personalizadas implementando la interfaz `ConstraintValidator`.

## Sintaxis / Configuración

```java
// DTO de entrada para creación de usuario
public class CrearUsuarioDTO {

    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 3, max = 100, message = "El nombre debe tener entre 3 y 100 caracteres")
    private String nombre;

    @NotBlank
    @Email(message = "El email debe tener formato válido")
    private String email;

    @NotNull(message = "La edad es obligatoria")
    @Min(value = 18, message = "Debe ser mayor de edad")
    @Max(value = 120, message = "Edad fuera de rango")
    private Integer edad;

    @NotEmpty(message = "Debe seleccionar al menos un rol")
    private List<@Valid RolDTO> roles;

    // getters y setters
}
```

```java
// DTO de respuesta (solo lo necesario para el cliente)
public class UsuarioDTO {
    private Long id;
    private String nombre;
    private String email;
    private LocalDateTime fechaRegistro;

    // Constructor estático de mapeo desde entidad
    public static UsuarioDTO from(Usuario usuario) {
        UsuarioDTO dto = new UsuarioDTO();
        dto.setId(usuario.getId());
        dto.setNombre(usuario.getNombre());
        dto.setEmail(usuario.getEmail());
        dto.setFechaRegistro(usuario.getFechaRegistro());
        return dto;
    }
}
```

```java
// Validador personalizado
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = RucValidator.class)
public @interface RucValido {
    String message() default "RUC inválido";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class RucValidator implements ConstraintValidator<RucValido, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && value.matches("^\\d{11}$");
    }
}
```

## Ejemplo práctico

```java
@RestController
@RequestMapping("/api/usuarios")
public class UsuarioController {

    @PostMapping
    public ResponseEntity<UsuarioDTO> crear(
            @RequestBody @Valid CrearUsuarioDTO dto) {
        UsuarioDTO creado = usuarioService.crear(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(creado);
    }
}

@ControllerAdvice
class ValidationExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handle(
            MethodArgumentNotValidException ex) {
        Map<String, List<String>> errores = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errores.computeIfAbsent(error.getField(),
                k -> new ArrayList<>())
                .add(error.getDefaultMessage())
        );
        return ResponseEntity.badRequest()
            .body(Map.of("errores", errores));
    }
}
```

## Buenas prácticas

- Crea DTOs separados para cada operación: `CrearUsuarioDTO`, `ActualizarUsuarioDTO` (con campos opcionales), `UsuarioResponseDTO`. No reutilices el mismo DTO para entrada y salida: la validación y los campos necesarios suelen ser diferentes.
- Nombra los validadores personalizados con claridad (`@RucValido`, no `@Valid1`) y documenta qué validan exactamente. Proporciona un mensaje `message()` descriptivo que pueda mostrarse al usuario final.
- Centraliza el manejo de errores de validación en un `@ControllerAdvice` global. Cada controlador no debería preocuparse de cómo formatear los mensajes de error; eso es una responsabilidad transversal.

## Recursos
- [Baeldung - Validation in Spring Boot](https://www.baeldung.com/spring-boot-bean-validation)
- [Baeldung - Custom Validator in Spring](https://www.baeldung.com/spring-mvc-custom-validator)
- [Spring Docs - Bean Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
