---
title: "Pruebas Unitarias con JUnit y Mockito"
categoria: SpringBoot
subcategoria: Testing
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, testing, junit, mockito, pruebas-unitarias, mock, injectmocks]
---

# Pruebas Unitarias con JUnit y Mockito

## ¿Qué es?

Las pruebas unitarias validan el comportamiento de una unidad de código aislada (generalmente un método de una clase de servicio) verificando que, dadas ciertas entradas, produce las salidas esperadas, sin depender de infraestructura externa como bases de datos, APIs o sistemas de archivos. JUnit 5 (Jupiter) es el framework de testing estándar para Java, mientras que Mockito es la biblioteca de mocking que permite simular dependencias.

Mockito crea objetos simulados (mocks) de las dependencias reales de la clase bajo prueba. Un mock es un objeto que imita el comportamiento de una dependencia real pero devuelve exactamente lo que le programes, permitiendo aislar la unidad bajo prueba y controlar todos los escenarios, incluidos los casos de error. Las anotaciones `@Mock`, `@InjectMocks` y la extensión `MockitoExtension` simplifican la creación e inyección de mocks.

El patrón típico de una prueba unitaria con Mockito sigue tres pasos (Given-When-Then o Arrange-Act-Assert): (1) `when(dependencia.metodo()).thenReturn(valor)` configura el comportamiento esperado del mock, (2) se invoca el método bajo prueba, (3) `assertEquals`, `assertThrows`, `assertTrue` y `verify` comprueban que el resultado es correcto y que las interacciones con los mocks ocurrieron como se esperaba.

## Sintaxis / Configuración

```java
// Servicio a probar
@Service
public class ProductoService {

    private final ProductoRepository productoRepository;
    private final NotificacionService notificacionService;

    public ProductoService(ProductoRepository productoRepository,
                           NotificacionService notificacionService) {
        this.productoRepository = productoRepository;
        this.notificacionService = notificacionService;
    }

    public Producto crear(String nombre, BigDecimal precio) {
        if (precio.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException(
                "El precio debe ser positivo");
        }

        Producto producto = new Producto(nombre, precio);
        Producto guardado = productoRepository.save(producto);

        notificacionService.notificarCreacion(guardado);

        return guardado;
    }
}
```

```java
// Prueba unitaria con JUnit 5 + Mockito
@ExtendWith(MockitoExtension.class)
class ProductoServiceTest {

    @Mock
    private ProductoRepository productoRepository;

    @Mock
    private NotificacionService notificacionService;

    @InjectMocks
    private ProductoService productoService;

    @Test
    void crear_deberiaGuardarProductoYNotificar() {
        // Given (Arrange)
        String nombre = "Laptop";
        BigDecimal precio = new BigDecimal("999.99");

        Producto productoEsperado = new Producto(nombre, precio);
        when(productoRepository.save(any(Producto.class)))
            .thenReturn(productoEsperado);

        // When (Act)
        Producto resultado = productoService.crear(nombre, precio);

        // Then (Assert)
        assertNotNull(resultado);
        assertEquals(nombre, resultado.getNombre());
        assertEquals(precio, resultado.getPrecio());

        verify(productoRepository).save(any(Producto.class));
        verify(notificacionService)
            .notificarCreacion(any(Producto.class));
    }

    @Test
    void crear_conPrecioCero_deberiaLanzarExcepcion() {
        // Given
        String nombre = "Producto Gratis";
        BigDecimal precio = BigDecimal.ZERO;

        // When + Then
        IllegalArgumentException ex = assertThrows(
            IllegalArgumentException.class,
            () -> productoService.crear(nombre, precio));

        assertTrue(ex.getMessage()
            .contains("precio debe ser positivo"));

        // Verificar que NUNCA se llamó al repositorio
        verify(productoRepository, never())
            .save(any(Producto.class));
    }

    @Test
    void crear_deberiaCapturarArgumento() {
        // Given
        when(productoRepository.save(any(Producto.class)))
            .thenAnswer(invocation -> invocation.getArgument(0));

        // When
        productoService.crear("Monitor", new BigDecimal("299.99"));

        // Then: capturar y verificar el argumento exacto pasado
        ArgumentCaptor<Producto> captor =
            ArgumentCaptor.forClass(Producto.class);
        verify(productoRepository).save(captor.capture());

        Producto capturado = captor.getValue();
        assertEquals("Monitor", capturado.getNombre());
    }
}
```

## Ejemplo práctico

```java
@Service
public class PedidoService {
    private final PedidoRepository pedidoRepo;
    private final InventarioService inventarioService;

    public PedidoService(PedidoRepository pedidoRepo,
                         InventarioService inventarioService) {
        this.pedidoRepo = pedidoRepo;
        this.inventarioService = inventarioService;
    }

    public Pedido confirmar(Long pedidoId) {
        Pedido pedido = pedidoRepo.findById(pedidoId)
            .orElseThrow(() -> new RecursoNoEncontradoException(
                "Pedido", "id", pedidoId));

        if (!inventarioService.tieneStockSuficiente(
                pedido.getItems())) {
            throw new NegocioException("Stock insuficiente");
        }

        pedido.setEstado(EstadoPedido.CONFIRMADO);
        return pedidoRepo.save(pedido);
    }
}

@ExtendWith(MockitoExtension.class)
class PedidoServiceTest {

    @Mock PedidoRepository pedidoRepo;
    @Mock InventarioService inventarioService;
    @InjectMocks PedidoService pedidoService;

    @Test
    void confirmar_conStockSuficiente_deberiaConfirmar() {
        Long pedidoId = 1L;
        Pedido pedido = new Pedido();
        pedido.setId(pedidoId);
        pedido.setEstado(EstadoPedido.PENDIENTE);

        when(pedidoRepo.findById(pedidoId))
            .thenReturn(Optional.of(pedido));
        when(inventarioService.tieneStockSuficiente(any()))
            .thenReturn(true);
        when(pedidoRepo.save(any(Pedido.class)))
            .thenReturn(pedido);

        Pedido resultado = pedidoService.confirmar(pedidoId);

        assertEquals(EstadoPedido.CONFIRMADO,
            resultado.getEstado());
        verify(pedidoRepo).save(pedido);
    }

    @Test
    void confirmar_sinStock_deberiaLanzarExcepcion() {
        when(pedidoRepo.findById(1L))
            .thenReturn(Optional.of(new Pedido()));
        when(inventarioService.tieneStockSuficiente(any()))
            .thenReturn(false);

        assertThrows(NegocioException.class,
            () -> pedidoService.confirmar(1L));

        verify(pedidoRepo, never()).save(any());
    }
}
```

## Buenas prácticas

- Prueba el comportamiento, no la implementación. No hagas verify de cada llamada interna si no es relevante para el contrato del método. Una prueba que verifica 10 interacciones internas se romperá con cualquier refactor, incluso si el comportamiento visible no cambió.
- Cada prueba debe probar una sola cosa. Los nombres de los métodos de prueba deben describir el escenario y el resultado esperado: `crear_conPrecioCero_deberiaLanzarExcepcion()`. Usa `@DisplayName` para tests en español si tu equipo lo prefiere.
- No mockees objetos de valor (Value Objects), DTOs o clases de datos. Solo mockea dependencias que tienen comportamiento real (repositorios, servicios externos, clientes HTTP). Para objetos simples, crea instancias reales con datos de prueba.

## Recursos
- [Baeldung - JUnit 5 with Mockito](https://www.baeldung.com/junit-5-mockito)
- [Baeldung - Mockito ArgumentCaptor](https://www.baeldung.com/mockito-argumentcaptor)
- [Mockito Documentation](https://site.mockito.org/)
