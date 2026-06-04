---
title: "HTTP Métodos y Status Codes"
categoria: SpringBoot
subcategoria: Web-y-REST
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, http, rest, get, post, put, delete, patch, status-codes]
---

# HTTP Métodos y Status Codes

## ¿Qué es?

Los métodos HTTP (o verbos) definen la acción que se quiere realizar sobre un recurso en una API RESTful. Cada método tiene una semántica específica y Spring MVC provee anotaciones dedicadas para cada uno. Los más usados son: `@GetMapping` (lectura), `@PostMapping` (creación), `@PutMapping` (actualización completa), `@DeleteMapping` (eliminación) y `@PatchMapping` (actualización parcial).

Los códigos de estado HTTP comunican el resultado de la operación al cliente. Se agrupan en familias: 2xx para éxito (`200 OK`, `201 Created`, `204 No Content`), 3xx para redirecciones (`301`, `302`), 4xx para errores del cliente (`400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`), y 5xx para errores del servidor (`500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`).

Spring provee la anotación `@ResponseStatus` para especificar el código de estado por defecto de un endpoint, y la clase `HttpStatus` como enumeración con todos los códigos definidos en la especificación HTTP. Para respuestas más complejas, `ResponseEntity` permite construir la respuesta completa con headers, cuerpo y código de estado.

## Sintaxis / Configuración

```java
@RestController
@RequestMapping("/api/libros")
public class LibroController {

    @GetMapping
    public List<LibroDTO> listar() {
        return libroService.todos();   // 200 OK implícito
    }

    @GetMapping("/{id}")
    public ResponseEntity<LibroDTO> obtener(@PathVariable Long id) {
        return libroService.buscar(id)
            .map(ResponseEntity::ok)           // 200 OK
            .orElse(ResponseEntity.notFound().build()); // 404
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)  // 201 Created
    public LibroDTO crear(@RequestBody @Valid LibroDTO dto) {
        return libroService.crear(dto);
    }

    @PutMapping("/{id}")
    public LibroDTO actualizar(@PathVariable Long id,
            @RequestBody @Valid LibroDTO dto) {
        return libroService.actualizar(id, dto); // 200 OK
    }

    @PatchMapping("/{id}/estado")
    public LibroDTO cambiarEstado(@PathVariable Long id,
            @RequestBody EstadoDTO estado) {
        return libroService.cambiarEstado(id, estado);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)  // 204 No Content
    public void eliminar(@PathVariable Long id) {
        libroService.eliminar(id);
    }
}
```

## Ejemplo práctico

```java
@RestController
@RequestMapping("/api/pedidos")
public class PedidoController {

    // POST: Crear un nuevo pedido
    @PostMapping
    public ResponseEntity<PedidoDTO> crear(
            @RequestBody @Valid PedidoDTO dto) {

        PedidoDTO creado = pedidoService.crear(dto);

        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(creado.getId())
            .toUri();

        return ResponseEntity
            .created(location)  // 201 + Location header
            .body(creado);
    }

    // PATCH: Cancelar parcialmente un pedido
    @PatchMapping("/{id}/cancelar")
    public ResponseEntity<PedidoDTO> cancelar(
            @PathVariable Long id,
            @RequestBody(required = false) MotivoCancelacionDTO motivo) {

        try {
            PedidoDTO cancelado = pedidoService.cancelar(id, motivo);
            return ResponseEntity.ok(cancelado);
        } catch (PedidoNoEncontradoException e) {
            throw new ResponseStatusException(
                HttpStatus.NOT_FOUND, e.getMessage());
        } catch (PedidoYaCanceladoException e) {
            throw new ResponseStatusException(
                HttpStatus.CONFLICT, e.getMessage());  // 409
        }
    }
}
```

## Buenas prácticas

- Usa `PUT` para reemplazos completos del recurso y `PATCH` para actualizaciones parciales. En la práctica, muchos equipos usan `PUT` también para actualizaciones parciales por simplicidad, pero REST puro distingue ambos.
- Siempre retorna `201 Created` en POST con el header `Location` apuntando al nuevo recurso. Esto permite al cliente saber dónde consultar el objeto recién creado sin tener que adivinar la URL.
- Responde con `204 No Content` en operaciones DELETE exitosas, no con `200`. Si el recurso ya fue eliminado previamente, un enfoque pragmático puede ser retornar `404` o también `204` (operación idempotente).

## Recursos
- [Baeldung - HTTP PUT vs PATCH](https://www.baeldung.com/http-put-patch-difference-spring)
- [Mozilla - HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
