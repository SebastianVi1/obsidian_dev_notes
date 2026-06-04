---
title: "Pruebas de Integración Spring Boot"
categoria: SpringBoot
subcategoria: Testing
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, testing, integracion, springboottest, datajpatest, webmvctest, testcontainers]
---

# Pruebas de Integración Spring Boot

## ¿Qué es?

Las pruebas de integración verifican la interacción entre múltiples componentes reales del sistema, incluyendo el contenedor Spring, la base de datos y los servicios, pero típicamente mockeando dependencias externas como APIs de terceros. Spring Boot ofrece un rico ecosistema de anotaciones de testing que cargan solo las partes necesarias del contexto, reduciendo el tiempo de arranque de las pruebas.

`@SpringBootTest` carga el contexto completo de la aplicación, incluyendo todos los beans, controladores, servicios y repositorios. Es la prueba más completa pero también la más lenta. Debería usarse con moderación, típicamente para pruebas end-to-end que verifican que todas las piezas funcionan juntas. Puedes configurarlo con `webEnvironment` para elegir entre un puerto aleatorio, un puerto definido, o modo mock (sin servidor).

`@DataJpaTest` carga solo los beans relacionados con JPA (repositorios, EntityManager, DataSource). Por defecto usa una base de datos en memoria (H2) y es transaccional (rollback al final de cada prueba). Ideal para probar consultas JPQL complejas, relaciones, y la interacción real entre tus repositorios y el motor SQL.

`@WebMvcTest` carga únicamente la capa web (controladores, filtros, `@ControllerAdvice`) sin el contexto completo. Los servicios y repositorios deben ser mockeados explícitamente con `@MockBean`. Es la opción más ligera y rápida para probar controladores REST. Se combina con `MockMvc` para simular peticiones HTTP sin arrancar un servidor real.

## Sintaxis / Configuración

```java
// @DataJpaTest: prueba de repositorios con BD real o en memoria
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
// ^ usa tu BD real en lugar de H2 si lo necesitas
class ProductoRepositoryTest {

    @Autowired
    private ProductoRepository productoRepository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    void findByPrecioGreaterThan_deberiaRetornarProductosCaros() {
        // Given
        Producto barato = new Producto("Lápiz",
            new BigDecimal("1.50"));
        Producto caro = new Producto("Laptop",
            new BigDecimal("1200.00"));
        entityManager.persist(barato);
        entityManager.persist(caro);
        entityManager.flush();

        // When
        List<Producto> resultado = productoRepository
            .findByPrecioGreaterThan(new BigDecimal("100.00"));

        // Then
        assertEquals(1, resultado.size());
        assertEquals("Laptop", resultado.get(0).getNombre());
    }
}
```

```java
// @WebMvcTest: prueba de controladores con MockMvc
@WebMvcTest(ProductoController.class)
class ProductoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private ProductoService productoService;

    @Test
    void listar_deberiaRetornarListaDeProductos() throws Exception {
        List<ProductoDTO> productos = List.of(
            new ProductoDTO(1L, "Teclado", new BigDecimal("49.99")),
            new ProductoDTO(2L, "Mouse", new BigDecimal("25.00"))
        );

        when(productoService.obtenerTodos())
            .thenReturn(productos);

        mockMvc.perform(get("/api/productos"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.length()").value(2))
            .andExpect(jsonPath("$[0].nombre").value("Teclado"));
    }
}
```

```java
// @SpringBootTest con TestRestTemplate para pruebas E2E
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ProductoIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void flujoCreacionYConsultaProducto() {
        // Crear
        ProductoDTO request = new ProductoDTO(null,
            "Monitor 4K", new BigDecimal("599.99"));

        ResponseEntity<ProductoDTO> crearResponse = restTemplate
            .postForEntity("/api/productos", request,
                ProductoDTO.class);

        assertEquals(HttpStatus.CREATED,
            crearResponse.getStatusCode());
        assertNotNull(crearResponse.getBody());
        assertNotNull(crearResponse.getBody().id());

        // Consultar
        ResponseEntity<ProductoDTO> getResponse = restTemplate
            .getForEntity("/api/productos/{id}",
                ProductoDTO.class,
                crearResponse.getBody().id());

        assertEquals(HttpStatus.OK, getResponse.getStatusCode());
        assertEquals("Monitor 4K",
            getResponse.getBody().nombre());
    }
}
```

## Ejemplo práctico

```java
// Prueba de integración con Testcontainers para PostgreSQL real
@SpringBootTest
@Testcontainers
class UsuarioServiceIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(
            DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url",
            postgres::getJdbcUrl);
        registry.add("spring.datasource.username",
            postgres::getUsername);
        registry.add("spring.datasource.password",
            postgres::getPassword);
    }

    @Autowired
    private UsuarioService usuarioService;

    @Autowired
    private UsuarioRepository usuarioRepository;

    @BeforeEach
    void setUp() {
        usuarioRepository.deleteAll();
    }

    @Test
    void registrar_deberiaPersistirUsuarioEnPostgres() {
        // Given
        CrearUsuarioDTO dto = new CrearUsuarioDTO();
        dto.setNombre("María García");
        dto.setEmail("maria@ejemplo.com");
        dto.setEdad(28);

        // When
        UsuarioDTO creado = usuarioService.crear(dto);

        // Then: verificar que se persistió en BD real
        assertNotNull(creado.getId());
        Usuario encontrado = usuarioRepository
            .findById(creado.getId()).orElseThrow();
        assertEquals("maria@ejemplo.com",
            encontrado.getEmail());
    }
}
```

## Buenas prácticas

- Usa `@DataJpaTest` para probar repositorios, `@WebMvcTest` para controladores, y `@SpringBootTest` solo para pruebas end-to-end o cuando necesites verificar integración completa. Elegir la anotación correcta acelera drásticamente la suite de pruebas.
- Prefiere Testcontainers sobre H2 para pruebas de integración con base de datos. H2 no es compatible 100% con PostgreSQL, MySQL u Oracle. Una query que funciona en H2 puede fallar en producción. Testcontainers te da el motor real en un contenedor Docker.
- Usa `@Transactional` en pruebas de integración para que cada prueba haga rollback automático y no contamine las siguientes. Esto también evita tener que limpiar manualmente en `@BeforeEach`.

## Recursos
- [Baeldung - Spring Boot Testing](https://www.baeldung.com/spring-boot-testing)
- [Baeldung - Testcontainers with Spring Boot](https://www.baeldung.com/spring-boot-testcontainers)
- [Spring Docs - Testing](https://docs.spring.io/spring-boot/reference/testing/index.html)
