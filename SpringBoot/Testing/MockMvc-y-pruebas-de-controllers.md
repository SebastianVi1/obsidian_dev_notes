---
title: "MockMvc y Pruebas de Controllers"
categoria: SpringBoot
subcategoria: Testing
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, testing, mockmvc, controllers, perform, andexpect, jsonpath]
---

# MockMvc y Pruebas de Controllers

## ¿Qué es?

MockMvc es la herramienta principal de Spring para probar controladores REST sin necesidad de arrancar un servidor HTTP real. Simula el ciclo completo de procesamiento de una petición Spring MVC: desde el DispatchServlet hasta el handler method, pasando por filtros, interceptores, message converters, validación y manejo de excepciones, todo en memoria.

El flujo de una prueba con MockMvc usa un patrón fluido (builder pattern): `mockMvc.perform(MockMvcRequestBuilders.get("/api/productos"))` construye una petición, `.andExpect(MockMvcResultMatchers.status().isOk())` verifica el código de estado, `.andExpect(MockMvcResultMatchers.jsonPath("$[0].nombre").value("Teclado"))` inspecciona el cuerpo JSON, y `.andExpect(MockMvcResultMatchers.header().string("Location", containsString("/api/")))` valida headers. También puedes usar `.andDo(MockMvcResultHandlers.print())` para debuggear la respuesta completa.

`jsonPath` es una expresión basada en JSONPath (similar a XPath para XML) que permite navegar y verificar partes específicas del JSON de respuesta. Operadores comunes: `$` (raíz del documento), `$[0]` (primer elemento de array), `$.productos[*].nombre` (todos los nombres dentro de productos), `$[?(@.precio > 100)]` (filtrado con condiciones). Se integra nativamente con Hamcrest matchers para verificaciones expresivas.

En combinación con `@WebMvcTest`, MockMvc carga solo el controlador bajo prueba y sus beans relacionados (`@ControllerAdvice`, filtros, converters), mockeando todo lo demás con `@MockBean`. Esto resulta en pruebas de controlador que arrancan en milisegundos en lugar de segundos.

## Sintaxis / Configuración

```java
@WebMvcTest(ProductoController.class)
class ProductoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private ProductoService productoService;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void obtenerProductoExistente_deberiaRetornar200() throws Exception {
        ProductoDTO producto = new ProductoDTO(1L,
            "Teclado Mecánico", new BigDecimal("89.99"));

        when(productoService.obtenerPorId(1L))
            .thenReturn(Optional.of(producto));

        mockMvc.perform(get("/api/productos/{id}", 1L)
                .accept(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.nombre")
                .value("Teclado Mecánico"))
            .andExpect(jsonPath("$.precio").value(89.99));
    }

    @Test
    void obtenerProductoInexistente_deberiaRetornar404()
            throws Exception {

        when(productoService.obtenerPorId(999L))
            .thenReturn(Optional.empty());

        mockMvc.perform(get("/api/productos/{id}", 999L))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.status").value(404))
            .andExpect(jsonPath("$.detail")
                .value(containsString("no encontrado")));
    }

    @Test
    void crearProductoConDatosValidos_deberiaRetornar201()
            throws Exception {

        CrearProductoDTO request = new CrearProductoDTO(
            "Monitor", new BigDecimal("299.99"), "MON-001");

        ProductoDTO respuesta = new ProductoDTO(1L,
            "Monitor", new BigDecimal("299.99"));

        when(productoService.crear(any(CrearProductoDTO.class)))
            .thenReturn(respuesta);

        mockMvc.perform(post("/api/productos")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(header().exists("Location"))
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.nombre").value("Monitor"));
    }

    @Test
    void crearProductoConDatosInvalidos_deberiaRetornar400()
            throws Exception {

        // Enviar DTO sin nombre (viola @NotBlank)
        String jsonInvalido = """
            {"precio": 10.00, "codigo": "ABC-123"}
            """;

        mockMvc.perform(post("/api/productos")
                .contentType(MediaType.APPLICATION_JSON)
                .content(jsonInvalido))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.errores.nombre").exists());
    }
}
```

## Ejemplo práctico

```java
@WebMvcTest(PedidoController.class)
@Import(SecurityConfig.class)  // Incluye seguridad en el test
class PedidoControllerSecurityTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private PedidoService pedidoService;

    @Test
    @WithMockUser(roles = "USER")
    void listarPedidos_usuarioAutenticado_deberiaRetornar200()
            throws Exception {
        when(pedidoService.obtenerPedidosUsuario(any()))
            .thenReturn(List.of());

        mockMvc.perform(get("/api/pedidos"))
            .andExpect(status().isOk());
    }

    @Test
    void listarPedidos_sinAutenticacion_deberiaRetornar401()
            throws Exception {
        mockMvc.perform(get("/api/pedidos"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void eliminarPedido_admin_deberiaRetornar204()
            throws Exception {
        doNothing().when(pedidoService).eliminar(1L);

        mockMvc.perform(delete("/api/pedidos/{id}", 1L))
            .andExpect(status().isNoContent());
    }

    @Test
    @WithMockUser(roles = "USER")
    void eliminarPedido_usuarioNormal_deberiaRetornar403()
            throws Exception {
        mockMvc.perform(delete("/api/pedidos/{id}", 1L))
            .andExpect(status().isForbidden());
    }

    // Verificar toda la respuesta con jsonPath avanzado
    @Test
    @WithMockUser
    void obtenerPedido_deberiaRetornarEstructuraCompleta()
            throws Exception {

        PedidoDTO pedido = new PedidoDTO(1L, "PENDIENTE",
            List.of(new ItemDTO("Laptop", 1,
                    new BigDecimal("999.99"))),
            new BigDecimal("999.99"),
            LocalDateTime.of(2026, 6, 3, 10, 30));

        when(pedidoService.obtenerPorId(1L))
            .thenReturn(Optional.of(pedido));

        mockMvc.perform(get("/api/pedidos/{id}", 1L))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").isNumber())
            .andExpect(jsonPath("$.estado",
                is(oneOf("PENDIENTE", "CONFIRMADO", "CANCELADO"))))
            .andExpect(jsonPath("$.items.length()").value(1))
            .andExpect(jsonPath("$.items[0].nombre")
                .value("Laptop"))
            .andExpect(jsonPath("$.items[0].precio")
                .value(greaterThan(100.0)))
            .andExpect(jsonPath("$.total",
                comparesEqualTo(999.99)))
            .andDo(print());  // Imprime respuesta en consola
    }
}

// Helper para construir requests con headers comunes
class TestUtils {
    public static MockHttpServletRequestBuilder getJson(String uri) {
        return get(uri)
            .accept(MediaType.APPLICATION_JSON)
            .header("X-Request-Id", UUID.randomUUID().toString());
    }

    public static MockHttpServletRequestBuilder postJson(
            String uri, Object body, ObjectMapper mapper)
            throws Exception {
        return post(uri)
            .contentType(MediaType.APPLICATION_JSON)
            .accept(MediaType.APPLICATION_JSON)
            .content(mapper.writeValueAsString(body));
    }
}
```

## Buenas prácticas

- Prueba todos los caminos: éxito (2xx), error de validación (400), recurso no encontrado (404), conflicto (409), error de autenticación (401) y error de autorización (403). Una suite de pruebas de controlador completa debe cubrir cada uno de estos escenarios.
- Usa `@WithMockUser` para simular diferentes roles y permisos en pruebas de seguridad. Para casos más complejos, `@WithUserDetails` carga un `UserDetails` real desde tu servicio, y `@WithAnonymousUser` prueba endpoints públicos.
- No abuses de `andDo(print())` en pruebas definitivas. Es útil durante el desarrollo para debuggear, pero en CI genera ruido innecesario. Úsalo temporalmente y remuévelo al finalizar.

## Recursos
- [Baeldung - Testing with MockMvc](https://www.baeldung.com/integration-testing-in-spring)
- [Baeldung - JSONPath with Spring](https://www.baeldung.com/spring-boot-jsonpath)
- [Spring Docs - MockMvc](https://docs.spring.io/spring-framework/reference/testing/spring-mvc-test-framework/mock-mvc.html)
