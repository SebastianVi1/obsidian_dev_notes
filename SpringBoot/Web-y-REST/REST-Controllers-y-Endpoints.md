---
title: "REST Controllers y Endpoints"
categoria: SpringBoot
subcategoria: Web-y-REST
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, rest, controller, endpoints, restcontroller, requestmapping]
---

# REST Controllers y Endpoints

## ¿Qué es?

`@RestController` es una anotación especializada de Spring MVC introducida en la versión 4.0 que combina `@Controller` y `@ResponseBody`. Esto significa que cada método del controlador retorna directamente datos serializados (generalmente JSON) como cuerpo de la respuesta HTTP, en lugar de un nombre de vista. Es la piedra angular para construir APIs RESTful en Spring Boot, eliminando la necesidad de anotar cada método individual con `@ResponseBody`.

`@RequestMapping` es la anotación base para mapear peticiones HTTP a métodos de controlador. Permite definir la URL, el método HTTP, los parámetros esperados, los headers y el tipo de contenido. Las anotaciones compuestas como `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` y `@PatchMapping` son atajos que hacen el código más legible y menos verboso.

Spring MVC, bajo el capó, utiliza el `DispatcherServlet` como front controller que intercepta todas las peticiones y las enruta al controlador adecuado según el mapeo definido. El proceso completo incluye negociación de contenido, conversión de mensajes (Jackson para JSON), validación y manejo de excepciones, todo configurado automáticamente por Spring Boot.

## Sintaxis / Configuración

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    @GetMapping
    public List<Producto> listar() {
        return productoService.obtenerTodos();
    }

    @GetMapping("/{id}")
    public Producto obtener(@PathVariable Long id) {
        return productoService.obtenerPorId(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Producto crear(@RequestBody @Valid ProductoDTO dto) {
        return productoService.crear(dto);
    }

    @PutMapping("/{id}")
    public Producto actualizar(@PathVariable Long id,
                                @RequestBody @Valid ProductoDTO dto) {
        return productoService.actualizar(id, dto);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable Long id) {
        productoService.eliminar(id);
    }
}
```

## Ejemplo práctico

```java
@RestController
@RequestMapping("/api/usuarios")
public class UsuarioController {

    private final UsuarioService usuarioService;

    public UsuarioController(UsuarioService usuarioService) {
        this.usuarioService = usuarioService;
    }

    @GetMapping
    public ResponseEntity<List<UsuarioDTO>> listarActivos() {
        return ResponseEntity.ok(usuarioService.obtenerActivos());
    }

    @GetMapping("/{username}")
    public ResponseEntity<UsuarioDTO> buscar(
            @PathVariable String username) {
        return usuarioService.buscar(username)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping("/registro")
    public ResponseEntity<UsuarioDTO> registrar(
            @RequestBody @Valid RegistroRequest request) {
        UsuarioDTO creado = usuarioService.registrar(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{username}")
            .buildAndExpand(creado.getUsername())
            .toUri();
        return ResponseEntity.created(location).body(creado);
    }
}
```

## Buenas prácticas

- Versiona tu API desde el día uno usando el path (`/api/v1/...`). Esto te permite evolucionar el contrato sin romper clientes existentes. Alternativas incluyen versionado por header (`Accept: application/vnd.empresa.v1+json`), pero el path es más visible y fácil de cachear.
- Nombra tus endpoints con sustantivos en plural (`/productos`, no `/getProductos`). La acción la define el método HTTP. Un endpoint debe representar un recurso, no una operación.
- Centraliza el prefijo común con `@RequestMapping` a nivel de clase para no repetir la URL base en cada método y facilitar cambios futuros.

## Recursos
- [Baeldung - Spring @RestController](https://www.baeldung.com/spring-controller-vs-restcontroller)
- [Spring Docs - Request Mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)
