---
title: "Request y Response"
categoria: SpringBoot
subcategoria: Web-y-REST
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, request, response, requestbody, requestparam, pathvariable, responseentity]
---

# Request y Response

## ¿Qué es?

En Spring MVC, el procesamiento de peticiones HTTP se gestiona mediante anotaciones que extraen datos de distintas partes del request. `@RequestBody` deserializa el cuerpo de la petición (generalmente JSON) a un objeto Java usando `HttpMessageConverter`. `@RequestParam` captura parámetros de la query string (`?page=0&size=10`). `@PathVariable` extrae segmentos dinámicos de la URL (`/usuarios/{id}`). `@RequestHeader` y `@CookieValue` completan el conjunto de anotaciones de extracción.

`ResponseEntity<T>` es un wrapper que representa la respuesta HTTP completa: cuerpo, headers y código de estado. A diferencia de retornar un objeto simple (que siempre produce 200 OK), `ResponseEntity` te da control granular sobre cada aspecto de la respuesta. Métodos estáticos como `ResponseEntity.ok()`, `.created()`, `.noContent()`, `.badRequest()` y `.notFound()` proveen una API fluida para construir respuestas.

Jackson es el serializador/deserializador JSON por defecto en Spring Boot (vía `spring-boot-starter-web`). Utiliza `ObjectMapper` internamente y se configura a través de propiedades como `spring.jackson.serialization.write-dates-as-timestamps=false` o registrando módulos como `JavaTimeModule` para manejar `LocalDateTime` correctamente.

## Sintaxis / Configuración

```java
@RestController
@RequestMapping("/api/usuarios")
public class UsuarioController {

    // @PathVariable: segmento de URL
    @GetMapping("/{id}")
    public Usuario buscar(@PathVariable Long id) {
        return usuarioService.findById(id);
    }

    // @RequestParam: query string ?nombre=Juan&edad=30
    @GetMapping("/buscar")
    public List<Usuario> buscarPorNombre(
            @RequestParam String nombre,
            @RequestParam(defaultValue = "18") int edadMinima) {
        return usuarioService.buscar(nombre, edadMinima);
    }

    // @RequestBody: cuerpo JSON de la petición
    @PostMapping
    public ResponseEntity<Usuario> crear(
            @RequestBody @Valid UsuarioDTO dto) {

        Usuario creado = usuarioService.crear(dto);
        URI location = URI.create("/api/usuarios/" + creado.getId());
        return ResponseEntity.created(location).body(creado);
    }
}
```

## Ejemplo práctico

```java
@RestController
@RequestMapping("/api/empleados")
public class EmpleadoController {

    private final EmpleadoService service;
    public EmpleadoController(EmpleadoService service) {
        this.service = service;
    }

    // GET /api/empleados?departamento=IT&pagina=0&tamano=20
    @GetMapping
    public ResponseEntity<List<EmpleadoDTO>> filtrar(
            @RequestParam(required = false) String departamento,
            @RequestParam(defaultValue = "0") int pagina,
            @RequestParam(defaultValue = "20") int tamano) {

        List<EmpleadoDTO> resultados = service
            .filtrar(departamento, pagina, tamano);

        HttpHeaders headers = new HttpHeaders();
        headers.add("X-Total-Count",
            String.valueOf(service.contar(departamento)));

        return ResponseEntity.ok().headers(headers).body(resultados);
    }
}
```

## Buenas prácticas

- Siempre usa `defaultValue` en `@RequestParam` para parámetros no obligatorios. Evita manualmente verificar `null` y proporciona valores por defecto sensatos que documenten el comportamiento esperado.
- Retorna `ResponseEntity` en métodos POST/PUT para incluir el header `Location` con la URI del recurso creado. Esto cumple con el estándar REST nivel 2 del modelo de madurez de Richardson.
- Usa DTOs (Data Transfer Objects) como parámetros de `@RequestBody`, nunca tus entidades JPA directamente. Esto evita exponer la estructura interna de tu base de datos en la API y previene vulnerabilidades de mass assignment.

## Recursos
- [Baeldung - Spring @RequestParam vs @PathVariable](https://www.baeldung.com/spring-requestparam-vs-pathvariable)
- [Spring Docs - ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responseentity.html)
